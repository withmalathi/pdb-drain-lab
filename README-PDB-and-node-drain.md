# Kubernetes PodDisruptionBudget (PDB) and Node Drain — Hands-on EKS Lab

## Introduction

What happens when a Kubernetes worker node needs maintenance, but an application running on that node must remain available?

Kubernetes provides a mechanism called **PodDisruptionBudget (PDB)** to help protect applications during voluntary disruptions.

In this hands-on lab, we use Amazon EKS to understand:

- What a PodDisruptionBudget is and why we need it.
- The difference between `minAvailable` and `maxUnavailable`.
- How `kubectl cordon` and `kubectl drain` work.
- How a PDB protects application Pods during node maintenance.
- Why a replacement Pod can remain Pending even after an eviction is permitted.
- How pod anti-affinity affects scheduling.
- How to recover the application by uncordoning a worker node.

We will use the actual issue encountered during this lab to understand the relationship between PDB, node maintenance, and Kubernetes scheduling.

## Lab architecture

We already created the Amazon EKS infrastructure in Guide 1.

This guide does not recreate the EKS cluster. It uses the existing cluster and its two worker nodes.

| Component | Configuration |
|---|---|
| EKS cluster | `pdb-drain-lab` |
| AWS Region | `us-west-2` |
| Managed node group | `pdb-drain-workers` |
| Worker nodes | 2 |
| Namespace | `pdb-demo` |
| Deployment | `nginx-app` |
| Container image | `nginx:1.27-alpine` |
| Replicas | 2 |
| Pod label | `app: nginx` |
| PDB | `nginx-pdb` |

The Deployment uses required pod anti-affinity based on the worker node hostname. This means the two application Pods must run on different worker nodes.

## Part 1: Understand the problem before using commands

### 1. What is a PodDisruptionBudget?

Imagine an application has two running copies:

- Pod A
- Pod B

Both Pods are serving users.

Suppose an administrator needs to maintain a worker node. If Kubernetes removes one Pod, the application should still have enough healthy replicas to serve requests.

A PodDisruptionBudget defines how many application Pods must remain available, or how many may be unavailable, during supported voluntary disruptions.

A PDB is not a Deployment replica setting. It does not create additional Pods or guarantee that a replacement Pod can be scheduled.

### 2. Voluntary and involuntary disruptions

**Voluntary disruption**

An action initiated by an administrator or automation, such as:

- Draining a worker node.
- Performing node maintenance.
- Moving workloads during planned maintenance.

**Involuntary disruption**

An unexpected event, such as:

- A hardware failure.
- A sudden node crash.
- A power failure.

A PDB primarily controls supported voluntary eviction operations. It cannot prevent every involuntary disruption.

### 3. What is the difference between minAvailable and maxUnavailable?

`minAvailable` specifies the minimum number of healthy Pods that must remain available.

`maxUnavailable` specifies the maximum number of Pods that may be unavailable.

For our two-replica application:

| Setting | Meaning | Allowed disruption initially |
|---|---|---|
| `minAvailable: 2` | Both Pods must remain available | 0 |
| `maxUnavailable: 1` | One Pod may be unavailable | 1 |

These are alternative ways to express the budget. Do not configure both in the same PDB.

## Part 2: Connect to the existing EKS cluster

### 4. Check your Kubernetes context

Before running any commands, confirm that kubectl is connected to the intended EKS cluster.

```bash
kubectl config current-context
```

Check the cluster information:

```bash
kubectl cluster-info
```

Check the worker nodes:

```bash
kubectl get nodes -o wide
```

Expected result:

You should see two worker nodes in the `Ready` state.

Check existing Pods:

```bash
kubectl get pods -A
```

Why are we checking?

We need to make sure we are working with the intended cluster and that its worker nodes are available before deploying the application.

**Screenshot:** `screenshots/part-2-pdb/1-check-your-kubernetes-context.png`

### 5. Verify the worker nodes

```bash
kubectl get nodes
```

Check their conditions:

```bash
kubectl describe nodes
```

We need two worker nodes because the application uses required pod anti-affinity. Each application replica must be scheduled on a different hostname.

**Screenshot:** `screenshots/part-2-pdb/2-check-your-nodes.png`

## Part 3: Create the application

### 6. Create a dedicated namespace

A namespace provides a logical separation for Kubernetes resources.

Create the namespace:

```bash
kubectl create namespace pdb-demo
```

Verify:

```bash
kubectl get namespaces
```

Set the namespace as the current context namespace:

```bash
kubectl config set-context --current --namespace=pdb-demo
```

Verify:

```bash
kubectl config view --minify
```

**Screenshot:** `screenshots/part-2-pdb/8-7-7-create-a-dedicated-namespace.png`

### 7. Understand the Deployment configuration

We need two replicas of an NGINX application.

The important configuration is:

- `replicas: 2` requests two Pods.
- `app: nginx` identifies the application Pods.
- `nginx:1.27-alpine` is the container image.
- Required pod anti-affinity prevents the two matching Pods from sharing the same hostname.

Create `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  namespace: pdb-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - nginx
              topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
```

Understand the anti-affinity rule:

`requiredDuringSchedulingIgnoredDuringExecution` means:

- `required`: Kubernetes must follow this rule when scheduling the Pod.
- `DuringScheduling`: The rule is evaluated when Kubernetes selects a node for the Pod.
- `IgnoredDuringExecution`: Kubernetes does not evict an already-running Pod just because the rule becomes violated later.

`topologyKey: kubernetes.io/hostname` means Kubernetes evaluates the rule using the worker node hostname.

In our lab, this forces the two NGINX replicas to run on separate worker nodes.

Apply the Deployment:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods -o wide
```

Expected result:

Two NGINX Pods should reach `Running`, with one Pod on each worker node.

**Screenshots:**

- `screenshots/part-2-pdb/9-1-create-a-two-replica-application.png`
- `screenshots/part-2-pdb/9-2-apply-application-and-get-pod.png`

### 8. Verify the application

Check the Deployment:

```bash
kubectl get deployment nginx-app
```

Check Pods and their assigned nodes:

```bash
kubectl get pods -o wide
```

Check the Deployment details:

```bash
kubectl describe deployment nginx-app
```

At this stage, both replicas should be healthy.

## Part 4: Create the PodDisruptionBudget

### 9. Create a PDB with minAvailable: 2

Create `nginx-pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
  namespace: pdb-demo
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx
```

Apply:

```bash
kubectl apply -f nginx-pdb.yaml
```

Verify:

```bash
kubectl get pdb
```

Inspect the PDB:

```bash
kubectl describe pdb nginx-pdb
```

Understand the result:

We have two healthy Pods and `minAvailable: 2`.

Therefore, Kubernetes cannot voluntarily evict either Pod through a PDB-protected eviction while both are the only two healthy replicas.

The PDB protects the application's availability.

**Screenshot:** `screenshots/part-2-pdb/9-3-create-a-poddisruptionbudget.png`

## Part 5: Cordon and drain a worker node

### 10. Understand cordon and drain

These two commands do different jobs.

**Cordon**

```bash
kubectl cordon <node-name>
```

Marks a node as unschedulable.

New Pods will not be scheduled on that node through normal scheduling.

Existing Pods continue running.

**Drain**

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

Evicts eligible Pods from a node so that it can be maintained.

Drain respects PDBs when using the supported eviction mechanism.

`--ignore-daemonsets` allows drain to proceed without attempting to delete DaemonSet-managed Pods.

`--delete-emptydir-data` permits deletion of Pods using `emptyDir` volumes, with the associated loss of their temporary data.

Do not use these options blindly on production workloads. Check workload and storage requirements first.

### 11. Cordon the first worker node

First, list the worker nodes:

```bash
kubectl get nodes
```

Choose the first worker node and store its name:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo "$NODE"
```

Cordon it:

```bash
kubectl cordon "$NODE"
```

Verify:

```bash
kubectl get nodes
```

The selected node should show `SchedulingDisabled`.

Remember: cordon does not terminate existing Pods.

**Screenshot:** `screenshots/part-2-pdb/9-4-cordon-the-first-worker-node-and-get-nodes.png`

### 12. Attempt to drain the cordoned node

Run:

```bash
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
```

What happened in our lab?

The drain operation was blocked by the PDB because both application replicas were required to remain available.

With `minAvailable: 2`, the allowed disruptions were zero.

The PDB prevented the voluntary eviction.

**Screenshots:**

- `screenshots/part-2-pdb/9-5-attempt-to-drain-the-cordoned-node.png`
- `screenshots/part-2-pdb/9-6-verify-that-the-pod-is-still-protected.png`

### 13. Verify the PDB status

```bash
kubectl get pdb
```

Inspect:

```bash
kubectl describe pdb nginx-pdb
```

Pay attention to:

- `Allowed disruptions`
- `Current`
- `Desired`
- `Expected Pods`

The important observation is that the PDB does not allow a disruption while both Pods must remain available.

## Part 6: Change the PDB

### 14. Replace minAvailable with maxUnavailable

We now want to allow one Pod to be unavailable during maintenance.

Update `nginx-pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
  namespace: pdb-demo
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx
```

Apply the updated configuration:

```bash
kubectl apply -f nginx-pdb.yaml
```

Verify:

```bash
kubectl get pdb
```

Inspect:

```bash
kubectl describe pdb nginx-pdb
```

With two healthy replicas and `maxUnavailable: 1`, one disruption is now permitted.

This does not mean Kubernetes has created another Pod. It only changes the disruption allowance.

**Screenshot:** `screenshots/part-2-pdb/9-7-change-the-pdb-to-maxunavailable-1.png`

## Part 7: Retry the node drain

### 15. Retry draining the same node

Use the same node variable:

```bash
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
```

This time, the PDB allows one application Pod to be evicted.

The drain can proceed past the PDB protection that blocked the first attempt.

**Screenshot:** `screenshots/part-2-pdb/9-8-retry-draining-the-same-node.png`

### 16. Inspect the Pods and worker nodes

```bash
kubectl get pods -o wide
```

```bash
kubectl get nodes
```

The evicted Pod needs to be replaced because the Deployment still desires two replicas.

The replacement Pod is created, but it may not be scheduled.

Why?

Because the remaining worker node already has the other NGINX Pod.

Our required pod anti-affinity rule prevents the replacement from sharing that node.

The original node is cordoned, so the scheduler cannot place the replacement there either.

This is the key scheduling problem we wanted to observe.

**Screenshot:** `screenshots/part-2-pdb/9-9-inspect-the-pods-and-nodes.png`

## Part 8: Understand why the replacement Pod is Pending

### 17. Find the replacement Pod

```bash
kubectl get pods -o wide
```

Look for the Pod in `Pending` state.

Inspect it:

```bash
kubectl describe pod <replacement-pod-name>
```

Replace the placeholder with the actual Pod name.

Look at the Events section.

In our lab, the scheduler reported:

```text
0/2 nodes are available:
1 node(s) didn't match pod anti-affinity rules,
1 node(s) were unschedulable.
```

Let's understand both reasons.

**Reason 1: The remaining worker node**

The remaining node already hosts the other NGINX Pod.

Required pod anti-affinity prevents the replacement from being scheduled on the same hostname.

**Reason 2: The drained worker node**

The original worker node is still cordoned.

It is marked `SchedulingDisabled`, so the scheduler cannot place the replacement there.

This explains why the replacement remains Pending.

The PDB allowed the eviction, but the scheduler could not find a suitable node.

**Screenshot:** `screenshots/part-2-pdb/9-10-find-out-why-the-replacement-is-pending.png`

## Part 9: Recover the application

### 18. Uncordon the drained worker node

We want to make the original worker node schedulable again.

Run:

```bash
kubectl uncordon "$NODE"
```

Verify:

```bash
kubectl get nodes
```

The node should return to `Ready` without `SchedulingDisabled`.

Uncordon does not automatically move existing Pods. It makes the node eligible for new scheduling.

The pending replacement Pod can now be scheduled on this node because it no longer conflicts with the other NGINX Pod's hostname.

**Screenshot:** `screenshots/part-2-pdb/9-11-uncordon-the-drained-node.png`

### 19. Verify application recovery

Check Pods:

```bash
kubectl get pods -o wide
```

Check the Deployment:

```bash
kubectl get deployment nginx-app
```

Check the PDB:

```bash
kubectl get pdb
```

Check the nodes:

```bash
kubectl get nodes
```

Expected result:

- Two NGINX replicas are Running.
- The Deployment reports two available replicas.
- The PDB reflects the current healthy replicas and disruption allowance.
- Both worker nodes are Ready and schedulable.

**Screenshot:** `screenshots/part-2-pdb/9-12-verify-the-recovered-application-and-pdb.png`

## Part 10: Important lessons from the lab

### 20. What did we learn?

| Kubernetes feature | What it does |
|---|---|
| Deployment | Maintains the desired number of application replicas |
| PodDisruptionBudget | Limits supported voluntary disruptions |
| `minAvailable` | Defines the minimum number of available Pods |
| `maxUnavailable` | Defines the maximum number of unavailable Pods |
| `cordon` | Prevents new scheduling on a node |
| `drain` | Evicts eligible Pods for node maintenance |
| Pod anti-affinity | Controls where matching Pods can be scheduled |
| `uncordon` | Makes a node schedulable again |

### 21. The most important distinction

A PDB answers:

**How many Pods may be disrupted?**

Pod scheduling answers:

**Where can the replacement Pod run?**

These are two different questions.

Our lab demonstrated that a PDB can permit an eviction while the replacement Pod remains Pending because scheduling constraints prevent it from running.

A successful node maintenance operation therefore requires us to understand both disruption protection and scheduling rules.

## Part 11: Cleanup of the Kubernetes lab resources

This section removes only the application resources created for this exercise. It does not delete the EKS cluster or its worker nodes.

First, check the namespace:

```bash
kubectl get all -n pdb-demo
```

Delete the namespace:

```bash
kubectl delete namespace pdb-demo
```

Verify:

```bash
kubectl get namespace pdb-demo
```

Expected result:

```text
Error from server (NotFound): namespaces "pdb-demo" not found
```

The EKS infrastructure cleanup is covered separately in Guide 3.

## Conclusion

In this lab, we created a two-replica NGINX application, protected it with a PodDisruptionBudget, and attempted to drain a worker node.

Initially, `minAvailable: 2` prevented the eviction.

After changing the budget to `maxUnavailable: 1`, the eviction was permitted. However, the replacement Pod became Pending because required pod anti-affinity prevented it from running on the remaining worker node, while the original node was cordoned.

Uncordoning the original node allowed the replacement Pod to be scheduled and the application to recover.

This is why understanding PDB alone is not enough. We also need to understand the Kubernetes scheduler, node conditions, and Pod placement rules.

**Next guide:** EKS Cleanup — safely removing the managed node group, cluster, and lab-specific IAM resources.