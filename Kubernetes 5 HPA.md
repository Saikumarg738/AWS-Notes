# Kubernetes 5 — Metrics Server, HPA, Resource Quota, Persistent Volumes

> **What's in here**
> 1. [Metrics Server](#1-metrics-server) — where CPU/memory numbers come from
> 2. [Autoscaling (HPA / VPA)](#2-autoscaling-hpa--vpa) — scale pods on load
> 3. [Resource Quota](#3-resource-quota) — cap what a namespace can use
> 4. [Persistent Volumes (PV / PVC)](#4-persistent-volumes-pv--pvc) — data that survives pod deletion

---

## 1. Metrics Server

### What it is
A lightweight cluster add-on that collects **CPU and memory usage** for every node and pod.
It is the modern replacement for the deprecated **Heapster**.

### Why you need it
| Consumer | What it uses metrics for |
|---|---|
| **HPA** | Decides when to scale pods out/in |
| **`kubectl top`** | Shows live CPU/memory |
| **Kubernetes Dashboard** | Shows resource usage graphs |

### How it works
```
kubelet (on each node)  ──►  Metrics Server (in memory)  ──►  HPA / kubectl top / Dashboard
   collects usage             scrapes every ~15s              reads the aggregated data
```

- One Deployment, works on most clusters.
- Data is kept **in memory only** (no history).

### Install

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/high-availability-1.21+.yaml
```

### Verify

```bash
kubectl top nodes      # wait ~2 min after install
kubectl top pods
```

> Before install, `kubectl top` fails with *"Metrics API not available"*. That is expected.

### Remove

```bash
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/high-availability-1.21+.yaml
```

---

## 2. Autoscaling (HPA / VPA)

| | **HPA** | **VPA** |
|---|---|---|
| Full name | Horizontal Pod Autoscaler | Vertical Pod Autoscaler |
| Changes | **Number** of pods | **CPU/memory requests & limits** of a pod |
| Built in? | Yes (needs Metrics Server) | No — install VPA components + CRDs separately |

### How HPA decides
- You set a **target**, e.g. 70% CPU.
  - Above target → **scale out** (more pods)
  - Below target → **scale in** (fewer pods)
- Works only on scalable objects: **Deployment, ReplicaSet, ReplicationController**.
- **Cooldown:** before scaling in, HPA waits a few minutes so in-flight traffic can finish.
  This is the *stabilization window* (default **5 min** for scale-down). It stops pods flapping up and down.

> **Side note — ReplicationController (RC):** the older way to keep N replicas running. Replaced by ReplicaSet.

> **Requirement:** HPA utilization is a % of the pod's CPU **request**. Containers must have `resources.requests.cpu` set, otherwise `kubectl get hpa` shows `<unknown>/20%`.
> (The demo below uses no requests, so check this if your HPA shows `<unknown>`.)

### Method A — imperative (`kubectl autoscale`)

**1. Create a Deployment** — `auto.yml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mb-deployment
  labels:
    app: bank
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bank
  template:
    metadata:
      labels:
        app: bank
    spec:
      containers:
      - name: cont1
        image: reyadocker/mobilebankingrepo:latest
```

```bash
kubectl create -f auto.yml
kubectl get pods
kubectl top pods
```

**2. Create the HPA** — scale out above 20% CPU, min 1, max 10 pods

```bash
kubectl autoscale deployment mb-deployment --cpu-percent=20 --min=1 --max=10
kubectl get hpa          # shows e.g. cpu: 1%/20% — may take a minute to populate
```

**3. Generate load** — exec into a pod and run `stress`

```bash
kubectl get pods
kubectl exec -it mb-deployment-8585b755c5-c6fb7 -- /bin/bash
```

Inside the pod:

```bash
apt update
apt install stress
stress --cpu 8 --io 4 --vm 2 --vm-bytes 128M --timeout 60s
exit
```

| Flag | Meaning |
|---|---|
| `--cpu 8` | 8 workers, each pinning a CPU at 100% |
| `--io 4` | 4 workers generating disk/filesystem I/O |
| `--vm 2` | 2 workers allocating/freeing memory repeatedly |
| `--vm-bytes 128M` | each `--vm` worker uses 128 MB |
| `--timeout 60s` | stop after 60 seconds |

**4. Watch it scale** — use a second terminal

```bash
# Terminal 2
kubectl get po --watch
```

```bash
# Terminal 1
kubectl top pods
kubectl get hpa
kubectl get pods
kubectl describe hpa mb-deployment     # scaling events / reasons
kubectl get events                     # same events, cluster-wide
kubectl logs <pod-name>                # pod logs
```

After a few minutes with no load, HPA **scales in** automatically.

**5. Clean up**

```bash
kubectl delete -f auto.yml
```

### Method B — declarative (HPA manifest)

Create the Deployment first, then the HPA pointing at it.

**Deployment** — `auto.yml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ib-deployment
  labels:
    app: bank
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bank
  template:
    metadata:
      labels:
        app: bank
    spec:
      containers:
      - name: cont1
        image: reyadocker/internetbankingrepo:latest
```

```bash
kubectl apply -f auto.yml
```

**HPA** — `hpa.yml`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ib-hpa
spec:
  scaleTargetRef:            # which workload to scale
    apiVersion: apps/v1
    kind: Deployment
    name: ib-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 20
```

```bash
kubectl apply -f hpa.yml
```

**Test it** (same stress steps as Method A)

```bash
kubectl get pods --watch           # second tab
kubectl get hpa
kubectl get pods
kubectl exec -it <ib-deployment-pod> -- /bin/bash
#   apt update && apt install stress
#   stress --cpu 8 --io 4 --vm 2 --vm-bytes 128M --timeout 60s
#   exit
kubectl get hpa
```

> **Note:** the original notes exec into an `mb-deployment` pod here. For this example use an **`ib-deployment`** pod.

### Quick troubleshooting

| Symptom | Likely cause |
|---|---|
| `kubectl top` → *Metrics API not available* | Metrics Server not installed / not ready yet |
| HPA shows `<unknown>/20%` | No CPU **requests** on the container, or Metrics Server not ready |
| HPA not scaling in | Still inside the 5-min stabilization window |

---

## 3. Resource Quota

### Concepts
- A cluster is divided into **namespaces**.
- By default pods have **no CPU/memory limit** (the default limit is 0 = unlimited).
- A **ResourceQuota** caps the **total** resources and/or **object counts** in one namespace.
- Can cap CPU, memory, storage, and number of objects (pods, PVCs, ...).
- The scheduler on the control plane checks worker-node CPU/memory before placing a pod.

| Unit | Note |
|---|---|
| CPU | Measured in cores. **1 CPU = 1000 millicores (`1000m`)**. `0.3` = `300m` |
| Memory | Measured in bytes (`Mi`, `Gi`) |

| Term | Meaning |
|---|---|
| **Request** | How much the pod *wants* (used for scheduling) |
| **Limit** | The max the pod is *allowed* |

### Request / limit defaulting rules

| You set | Result |
|---|---|
| Request **and** limit | Used as given |
| Limit only | Request = Limit |
| Neither | No guarantee, no cap (pod can take all CPU on the node) |

> **Important:** once a quota covers `limits.cpu` / `limits.memory`, **every pod in that namespace must declare those limits**, or the pod is rejected.
> The total across all pods must stay within the quota.

### Hands-on

**1. Create a namespace and switch to it**

```bash
kubectl create ns dev
kubectl config set-context --current --namespace=dev
kubectl config view --minify | grep namespace     # confirm current namespace
```

**2. Create the quota** — `dev-quota.yml`

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "5"
    limits.cpu: "1"
    limits.memory: 1Gi
```

| Field | Effect |
|---|---|
| `pods: "5"` | Max 5 pods in `dev` |
| `limits.cpu: "1"` | Sum of all CPU limits ≤ 1 core |
| `limits.memory: 1Gi` | Sum of all memory limits ≤ 1 GiB |

```bash
kubectl create -f dev-quota.yml
kubectl get quota
```

```
NAME        AGE   REQUEST     LIMIT
dev-quota   69s   pods: 0/5   limits.cpu: 0/1, limits.memory: 0/1Gi
```

**3. Try a pod with no limits — rejected**

```bash
kubectl run pod1 --image=nginx
```

It fails because the namespace has a quota on limits and this pod declares none.
Fix: set limits in a manifest (or pass `--limits` on the command line).

**4. Deployment that exceeds the quota** — `deploy.yml`

Each pod asks for 1 CPU / 512Mi, so only **one** fits in the 1-CPU quota.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ib-deployment
  labels:
    app: bank
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bank
  template:
    metadata:
      labels:
        app: bank
    spec:
      containers:
        - name: cont1
          image: reyadocker/internetbankingrepo:latest
          resources:
            limits:
              cpu: "1"
              memory: 512Mi
```

```bash
kubectl create -f deploy.yml
kubectl get pods          # only 1 of 3 pods created (quota reached)
kubectl delete -f deploy.yml
```

**5. Shrink the per-pod limits so all 3 fit**

`3 × 0.3 CPU = 0.9 CPU` and `3 × 300Mi = 900Mi` — both under the quota.
Change the `resources` block in `deploy.yml`:

```yaml
          resources:
            limits:
              cpu: "0.3"
              memory: 300Mi
```

```bash
kubectl create -f deploy.yml
kubectl get po            # 3 pods Running
kubectl get quota         # shows usage vs. limit
kubectl delete -f deploy.yml
```

> **Tip:** if a Deployment creates fewer pods than `replicas`, run `kubectl describe rs <replicaset>` or `kubectl get events` and look for `exceeded quota`.

---

## 4. Persistent Volumes (PV / PVC)

### Stateless vs stateful
| | Data location | Delete pod → data? |
|---|---|---|
| **Stateless** | Local to the pod/node | **Lost** |
| **Stateful** | External storage (e.g. **AWS EBS**) | **Kept** |

### The three objects
```
Pod  ──asks──►  PVC (claim)  ──binds to──►  PV (actual storage)  ──backed by──►  EBS / disk
```

| Object | Role |
|---|---|
| **PV** (PersistentVolume) | The storage itself. Exists independently of pods. Created by an admin, or dynamically by a **StorageClass**. |
| **PVC** (PersistentVolumeClaim) | A *request* for storage (size, access mode, speed). The pod mounts the PVC. |
| **Pod** | References the PVC as a `volume` and mounts it. |

**Binding flow**
1. Pod asks for storage via a PVC.
2. Kubernetes finds a PV that satisfies the PVC (size, access mode, ...) and **binds** them.
3. If none is found: a new PV is created dynamically (if the StorageClass supports it), otherwise the PVC stays **Pending**.
4. When finished, the PV is **released** and can be reclaimed/recycled according to its reclaim policy.

> **Why EBS?** Storage created *inside* the cluster is deleted with the cluster. Use an external volume (AWS EBS) so data outlives the cluster.
> **Gotcha:** an EBS volume can only be attached to nodes in the **same Availability Zone**.

### Hands-on (AWS EBS)

**0. Prep** — create an **EBS volume** in the EC2 console (same AZ as your nodes), and note its volume ID.
Then leave the `dev` namespace from the quota lab:

```bash
kubectl delete ns dev
kubectl config set-context --current --namespace=default
```

**1. Create the PV** — `pv.yml`

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-0771f0561f66408c9     # replace with your EBS volume ID
    fsType: ext4
```

```bash
kubectl create -f pv.yml
kubectl get pv
```

> **Keep sizes consistent:** `capacity.storage` should match the real EBS volume size. The original note created a 10 GB EBS volume but declared `20Gi` in the PV.

**2. Create the PVC** — `pvc.yml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
```

```bash
kubectl create -f pvc.yml
kubectl get pv            # STATUS / CLAIM columns show the binding
kubectl get pvc
```

> If `kubectl get pvc` shows **Pending**, check `kubectl get events`. With some storage setups the claim only binds once a pod uses it.

**3. Run a stateful app that mounts the PVC** — `deploy.yml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pvdeploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: bank
  template:
    metadata:
      labels:
        app: bank
    spec:
      containers:
      - name: cont1
        image: centos
        command: ["/bin/bash", "-c", "sleep 10000"]
        volumeMounts:
        - name: my-pv
          mountPath: "/tmp/persistent"
      volumes:
        - name: my-pv
          persistentVolumeClaim:
            claimName: my-pvc
```

```bash
kubectl create -f deploy.yml
kubectl get pods
```

**4. Write data into the volume**

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

Inside the pod:

```bash
cd /tmp/persistent
touch file{1..5}
echo "this is from pod-1 pv" > file1
exit
```

**5. Prove persistence — delete the pod**

```bash
kubectl get pods
kubectl delete pod <old-pod-name>
kubectl get pods                       # Deployment creates a new pod automatically
kubectl exec -it <new-pod-name> -- ls /tmp/persistent
```

The files are still there, so the data lives in the PV, not the pod. **That is stateful.**

**6. Clean up**

```bash
kubectl delete -f .        # removes everything defined in this folder
```

### Resizing a volume
1. Increase the **EBS volume** size in AWS.
2. Update `capacity.storage` in `pv.yml`.
3. Apply and verify:

```bash
kubectl apply -f pv.yml
kubectl describe pv        # check Capacity
```

> A PV's capacity field is only metadata. The real size comes from the EBS volume.
> For PVC-level expansion, the StorageClass needs `allowVolumeExpansion: true`.

### Access modes

| Mode | Short | Meaning |
|---|---|---|
| **ReadWriteOnce** | RWO | Read-write by **one node** (multiple pods on that node can share it) |
| **ReadOnlyMany** | ROX | Read-only by **many nodes** |
| **ReadWriteMany** | RWX | Read-write by **many nodes** at once |

> EBS only supports **RWO**. For RWX use a shared filesystem such as EFS.

---

## Cheat sheet

```bash
# Metrics
kubectl top nodes
kubectl top pods

# HPA
kubectl autoscale deployment <name> --cpu-percent=20 --min=1 --max=10
kubectl get hpa
kubectl describe hpa <name>

# Quota / namespace
kubectl create ns dev
kubectl config set-context --current --namespace=dev
kubectl get quota

# Storage
kubectl get pv
kubectl get pvc
kubectl describe pv <name>
kubectl get events
```
