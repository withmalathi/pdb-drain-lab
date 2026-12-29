# Kubernetes PodDisruptionBudget (PDB) and Node Drain — Hands-on EKS Lab

## Introduction

What happens when a Kubernetes worker node needs maintenance, but an application running on that node must remain available?

Kubernetes provides a mechanism called **PodDisruptionBudget (PDB)** to help protect applications during supported voluntary disruptions.

In this hands-on lab, we use Amazon EKS to understand:

- What a PodDisruptionBudget is and why we need it.
- The difference between `minAvailable` and `maxUnavailable`.
- How `kubectl cordon` and `kubectl drain` work.
- How a PDB protects application Pods during node maintenance.
- Why a replacement Pod can remain Pending even after an eviction is permitted.
- How Pod anti-affinity affects scheduling.
- How to recover the application by uncordoning a worker node.

We will use an actual scheduling problem encountered during this lab to understand the relationship between PDB, node maintenance and Kubernetes scheduling.

---

## Visualising What Happens During a Node Drain

Before running any Kubernetes commands, let's understand what we are trying to achieve.

Imagine two worker nodes. Each node is running one copy of our NGINX application.

### 1. Before the drain

Both worker nodes are healthy, and both NGINX Pods are running.

```text
             KUBERNETES CLUSTER

 Worker Node 1              Worker Node 2
 +-------------+            +-------------+
 |             |            |             |
 |  NGINX Pod  |            |  NGINX Pod  |
 |   Running   |            |   Running   |
 |             |            |             |
 +-------------+            +-------------+

        2 healthy application Pods
```

### 2. During the drain

We ask Kubernetes to safely remove workloads from Worker Node 1.

But our PodDisruptionBudget initially requires both Pods to remain available.

Evicting either Pod would violate this requirement, so the PDB blocks the eviction.

```text
             KUBERNETES CLUSTER

 Worker Node 1              Worker Node 2
 +-------------+            +-------------+
 |  CORDONED   |            |             |
 |             |            |  NGINX Pod  |
 |  NGINX Pod  |            |   Running   |
 |  Still      |            |             |
 |  Running    |            +-------------+
 |             |
 +-------------+

     Drain attempted
           |
           v
     PDB blocks eviction
     minAvailable = 2
```

Cordon prevents new Pods from being scheduled on that node. It does not stop existing Pods.

### 3. After changing the PDB

We change the PDB from `minAvailable: 2` to `maxUnavailable: 1`.

Now Kubernetes is allowed to evict one Pod while respecting the updated disruption budget.

```text
             KUBERNETES CLUSTER

 Worker Node 1              Worker Node 2
 +-------------+            +-------------+
 |  CORDONED   |            |             |
 |             |            |  NGINX Pod  |
 |  Pod        |            |   Running   |
 |  EVICTED    |            |             |
 |             |            +-------------+
 +-------------+

     Replacement Pod requested
```

However, allowing eviction does not guarantee that a replacement Pod can be scheduled.

In our lab:

- Required Pod anti-affinity prevented the replacement from running on the remaining worker node.
- The original worker node was still cordoned.

The replacement Pod therefore remained Pending.

### 4. After uncordoning Worker Node 1

We make Worker Node 1 schedulable again.

The scheduler can now consider it when placing the replacement Pod.

```text
             KUBERNETES CLUSTER

 Worker Node 1              Worker Node 2
 +-------------+            +-------------+
 |             |            |             |
 | Replacement |            | Original    |
 | NGINX Pod   |            | NGINX Pod   |
 |  Running    |            |  Running    |
 |             |            |             |
 +-------------+            +-------------+

        2 healthy application Pods
```

### What should we understand from this experiment?

| Stage | What happened | Why it happened |
|---|---|---|
| Before drain | Both Pods were Running | Both worker nodes had an application Pod |
| First drain attempt | Eviction was blocked | PDB required both Pods to remain available |
| PDB changed | Eviction was permitted | `maxUnavailable: 1` allowed one disruption |
| Replacement created | Pod remained Pending | Anti-affinity and the cordoned node prevented scheduling |
| Node uncordoned | Replacement Pod could be scheduled | Worker Node 1 became schedulable again |

**Three things to remember:**

1. A PDB controls whether a supported voluntary disruption is allowed.
2. The scheduler decides where a replacement Pod can run.
3. Uncordoning makes a node schedulable; it does not directly move or start a Pod.

This is the difference between allowing a Pod to be evicted and successfully running its replacement.

---

## Lab Architecture

We already created the Amazon EKS infrastructure in Guide 1.

For this lab, we use the existing EKS infrastructure created in Guide 1.

We then connect to the cluster and create the Kubernetes resources required for this experiment. These resources are created in the following sections of this guide.

### 1. EKS Infrastructure

These are the AWS resources used by our lab. They provide the Kubernetes environment and worker machines.

| Item | Value |
|---|---|
| EKS cluster | `pdb-drain-lab` |
| AWS Region | `us-west-2` |
| Managed node group | `pdb-drain-workers` |
| Worker nodes | 2 |

### 2. Kubernetes Resources

The following Kubernetes resources are created during this guide:

| Item | Value |
|---|---|
| Namespace | `pdb-demo` |
| Deployment | `nginx-app` |
| Container image | `nginx:1.27-alpine` |
| Replicas | 2 |
| Pod label | `app: nginx` |
| PodDisruptionBudget | `nginx-pdb` |

- The namespace and Deployment are created in Part 3.
- The Deployment creates the two NGINX Pods.
- The PodDisruptionBudget is created in Part 4.

These resources run inside our existing EKS cluster. They are not AWS infrastructure created by Guide 1.


---

# Part 1: Understand the Problem Before Using Commands

## 1. What is a PodDisruptionBudget?

Imagine an application has two running copies:

- Pod A
- Pod B

Both Pods are serving users.

Suppose an administrator needs to maintain a worker node. If Kubernetes removes one Pod, the application should still have enough healthy replicas to serve requests.

A **PodDisruptionBudget (PDB)** defines how many application Pods must remain available, or how many may be unavailable, during supported voluntary disruptions.

A PDB is not a Deployment replica setting.

It does not create additional Pods or guarantee that a replacement Pod can be scheduled.

Think of a PDB as an availability rule:

**Before Kubernetes voluntarily removes a protected Pod, it checks whether that removal is allowed by the budget.**

## 2. Voluntary and Involuntary Disruptions

### Voluntary disruption

A voluntary disruption is initiated by an administrator or automation.

Examples include:

- Draining a worker node.
- Performing planned node maintenance.
- Moving workloads during maintenance.

### Involuntary disruption

An involuntary disruption is caused by an unexpected event.

Examples include:

- Hardware failure.
- A sudden node crash.
- A power failure.

A PDB primarily controls supported voluntary eviction operations.

It cannot prevent every involuntary disruption. For example, it cannot keep a Pod running if its worker node suddenly loses power.

## 3. What is the Difference Between minAvailable and maxUnavailable?

These are two ways to express a PodDisruptionBudget.

`minAvailable` specifies the minimum number of healthy Pods that must remain available.

`maxUnavailable` specifies the maximum number of Pods that may be unavailable.

For our two-replica application:

| Setting | Meaning | Allowed disruption initially |
|---|---|---:|
| `minAvailable: 2` | Both Pods must remain available | 0 |
| `maxUnavailable: 1` | One Pod may be unavailable | 1 |

These are alternative ways to express the budget. Do not configure both in the same PDB.

We will first use `minAvailable: 2` and observe what happens when we try to drain a worker node.

Then we will change it to `maxUnavailable: 1` and try again.

---

# Part 2: Connect to the Existing EKS Cluster

## 4. Check Your Kubernetes Context

Before running any Kubernetes commands, confirm that `kubectl` is connected to the intended Amazon EKS cluster.

**Check the current context:**

```bash
kubectl config current-context
```

Expected output:

```text
arn:aws:eks:us-west-2:<AWS-ACCOUNT-ID>:cluster/pdb-drain-lab
```

This confirms that your current Kubernetes context points to the `pdb-drain-lab` EKS cluster in the `us-west-2` region.

**Check cluster information:**

```bash
kubectl cluster-info
```

<img width="1425" height="162" alt="image" src="https://github.com/user-attachments/assets/be3b1b03-6d02-404e-bb16-8d44585988ca" />

The output should show that the Kubernetes control plane is running and that CoreDNS is accessible.

For this lab, verify that your context points to the following cluster:

- **Cluster:** `pdb-drain-lab`
- **AWS Region:** `us-west-2`

**Important:** Always check your Kubernetes context before running commands, especially when working with multiple clusters. This helps prevent accidentally creating, modifying or deleting resources in the wrong cluster.




## 5. Verify EKS Cluster Health Before Starting the Lab

Before deploying our application, let's verify that the Kubernetes environment is healthy.

**1. Check worker nodes**

```bash
kubectl get nodes -o wide
```

Both worker nodes should show `Ready`.

**2. Check node resource utilisation**

```bash
kubectl top nodes
```

This command displays CPU and memory usage.

It also confirms that Metrics Server is providing resource metrics.

**3. Check Pods across all namespaces**

```bash
kubectl get pods -A
```

Check that the Kubernetes system Pods are running, especially:

- CoreDNS
- Metrics Server
- AWS VPC CNI (`aws-node`)
- kube-proxy

**4. Check existing PodDisruptionBudgets**

```bash
kubectl get pdb -A
```

This displays PDBs across all namespaces.

You may see system PDBs in `kube-system`. These are separate from the application PDB we will create in this lab.

<img width="2147" height="520" alt="image" src="https://github.com/user-attachments/assets/3eba30c3-5060-4ef9-b8e1-e811bd066a59" />


**Why are we checking all these resources?**

We need to confirm that:

- The intended EKS cluster is accessible.
- Both worker nodes are Ready.
- Node metrics are available.
- Kubernetes system Pods are running.
- The cluster is healthy before we introduce our application and disruption experiment.

We need two worker nodes because our application uses required Pod anti-affinity. Each application replica must run on a different worker node.




---

# Part 3: Create the Application

## 6. Create a Dedicated Namespace

A namespace provides logical separation for Kubernetes resources.

For this lab, we will create a dedicated namespace named `pdb-demo`. Our application and PodDisruptionBudget will be created inside this namespace.

**1. Create the namespace**

```bash
kubectl create namespace pdb-demo
```

Expected output:

```text
namespace/pdb-demo created
```

**2. Verify the namespace**

```bash
kubectl get namespaces
```

Check that `pdb-demo` appears with the status `Active`.

**3. Set the namespace as the current context namespace**

```bash
kubectl config set-context --current --namespace=pdb-demo
```

Expected output:

```text
Context "arn:aws:eks:..." modified.
```

This tells `kubectl` to use `pdb-demo` by default when running commands in the current context. We won't need to specify `-n pdb-demo` with every command.

**4. Verify the current namespace**

```bash
kubectl config view --minify
```

Look for the following entry under `contexts`:

```yaml
namespace: pdb-demo
```

This confirms that our current Kubernetes context is configured to use the `pdb-demo` namespace.

We use this namespace to keep the application and PDB resources for this lab separate from other Kubernetes resources.

<img width="1057" height="1022" alt="image" src="https://github.com/user-attachments/assets/29f0c5e8-50c5-4600-abe0-679ba1743df1" />


## 7. Understand the Deployment Configuration

We need two replicas of an NGINX application.

The important configuration is:

- `replicas: 2` requests two Pods.
- `app: nginx` identifies the application Pods.
- `nginx:1.27-alpine` is the container image.
- Required Pod anti-affinity prevents the two matching Pods from sharing the same hostname.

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

Let's understand the anti-affinity rule before applying it.

### What does requiredDuringSchedulingIgnoredDuringExecution mean?

- `required`: Kubernetes must follow this rule when scheduling the Pod.
- `DuringScheduling`: The rule is evaluated when Kubernetes selects a node for the Pod.
- `IgnoredDuringExecution`: Kubernetes does not evict an already-running Pod just because the rule becomes violated later.

### What does topologyKey: kubernetes.io/hostname mean?

Kubernetes evaluates the rule using the worker node hostname.

In our lab, this forces the two NGINX replicas to run on separate worker nodes.

Apply the Deployment:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify the Deployment:

```bash
kubectl get deployments
```

Check the Pods and their assigned nodes:

```bash
kubectl get pods -o wide
```

Two NGINX Pods should reach `Running`, with one Pod on each worker node.

![Create the two-replica application](screenshots/part-2-pdb/9-1-create-a-two-replica-application.png)

![Apply the application and check the Pods](screenshots/part-2-pdb/9-2-apply-application-and-get-pod.png)

## 8. Verify the Application

Check the Deployment:

```bash
kubectl get deployment nginx-app
```

Check the Pods and their assigned nodes:

```bash
kubectl get pods -o wide
```

Check the Deployment details:

```bash
kubectl describe deployment nginx-app
```

At this stage, both replicas should be healthy and running on separate worker nodes.

---

# Part 4: Create the PodDisruptionBudget

## 9. Create a PDB with minAvailable: 2

Now that our application is running with two replicas, we can create a PDB to protect them during supported voluntary disruptions.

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

Notice the selector:

```yaml
selector:
  matchLabels:
    app: nginx
```

This tells the PDB which Pods it should protect.

It matches the labels defined in our Deployment.

Apply the PDB:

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

### Understand the Result

We have two healthy Pods and `minAvailable: 2`.

Therefore, Kubernetes cannot voluntarily evict either Pod through a PDB-protected eviction while both are the only two healthy replicas.

The PDB protects the application's availability by preventing an eviction that would take the number of available Pods below the configured minimum.

Pay attention to these fields in the output:

- `Allowed disruptions`
- `Current`
- `Desired`
- `Expected Pods`

With both Pods available and a minimum of two required, the allowed disruptions should be zero.

![Create the PodDisruptionBudget](screenshots/part-2-pdb/9-3-create-a-poddisruptionbudget.png)

---

# Part 5: Cordon and Drain a Worker Node

## 10. Understand Cordon and Drain

These two commands are related, but they do different jobs.

### Cordon

```bash
kubectl cordon <node-name>
```

Cordon marks a node as unschedulable.

This means:

- New Pods will not be scheduled on that node through normal scheduling.
- Existing Pods continue running.
- Cordon does not evict or delete existing Pods.

### Drain

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

Drain evicts eligible Pods from a node so that it can be maintained.

For supported workloads, drain uses the Kubernetes eviction mechanism, which checks applicable PodDisruptionBudgets.

Understand the two options:

- `--ignore-daemonsets`: Allows drain to proceed without attempting to delete DaemonSet-managed Pods.
- `--delete-emptydir-data`: Permits deletion of Pods using `emptyDir` volumes, with the associated loss of their temporary data.

Do not use these options blindly on production workloads. Check workload and storage requirements first.

## 11. Cordon the First Worker Node

First, list the worker nodes:

```bash
kubectl get nodes
```

Choose the first worker node and store its name:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo "$NODE"
```

Check the node name printed by the command before proceeding.

Cordon the selected node:

```bash
kubectl cordon "$NODE"
```

Verify:

```bash
kubectl get nodes
```

The selected node should show `SchedulingDisabled`.

Remember: cordon does not terminate existing Pods. It only prevents new Pods from being scheduled on that node.

![Cordon the first worker node and check the nodes](screenshots/part-2-pdb/9-4-cordon-the-first-worker-node-and-get-nodes.png)

## 12. Attempt to Drain the Cordoned Node

Now attempt to drain the same node:

```bash
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
```

### What Happened in Our Lab?

The drain operation was blocked by the PDB because both application replicas were required to remain available.

Our PDB was configured with:

```yaml
minAvailable: 2
```

There were only two healthy replicas.

Evicting either one would reduce the available replicas below the required minimum.

Therefore, the allowed disruptions were zero.

The PDB prevented the voluntary eviction.

![Attempt to drain the cordoned node](screenshots/part-2-pdb/9-5-attempt-to-drain-the-cordoned-node.png)

![Verify that the Pod is still protected](screenshots/part-2-pdb/9-6-verify-that-the-pod-is-still-protected.png)

## 13. Verify the PDB Status

Check the PDB:

```bash
kubectl get pdb
```

Inspect its details:

```bash
kubectl describe pdb nginx-pdb
```

Pay attention to:

- `Allowed disruptions`
- `Current`
- `Desired`
- `Expected Pods`

The important observation is that the PDB does not allow a disruption while both Pods must remain available.

Also remember that the drain attempt did not automatically uncordon the node.

The node remains cordoned until we explicitly uncordon it.

---

# Part 6: Change the PDB

## 14. Replace minAvailable with maxUnavailable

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

We have replaced `minAvailable` with `maxUnavailable`.

We are not configuring both fields.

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

This does not mean Kubernetes has created another Pod.

It only changes the disruption allowance.

![Change the PDB to maxUnavailable: 1](screenshots/part-2-pdb/9-7-change-the-pdb-to-maxunavailable-1.png)

---

# Part 7: Retry the Node Drain

## 15. Retry Draining the Same Node

The node is still cordoned from our earlier attempt.

Now run the drain command again:

```bash
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
```

This time, the PDB allows one application Pod to be evicted.

The drain can proceed past the PDB protection that blocked the first attempt.

![Retry draining the same node](screenshots/part-2-pdb/9-8-retry-draining-the-same-node.png)

## 16. Inspect the Pods and Worker Nodes

Check the Pods:

```bash
kubectl get pods -o wide
```

Check the nodes:

```bash
kubectl get nodes
```

The evicted Pod needs to be replaced because the Deployment still desires two replicas.

Here is what happens behind the scenes:

1. The drain operation evicts the original Pod.
2. The Deployment controller notices that only one replica remains.
3. The Deployment controller creates a replacement Pod.
4. The scheduler tries to find a suitable worker node for the replacement.

However, the replacement Pod may not be scheduled immediately.

### Why?

Look at the placement rules we configured earlier.

- The remaining worker node already has the other NGINX Pod.
- Required Pod anti-affinity prevents the replacement from sharing that node.
- The original worker node is still cordoned, so the scheduler cannot place the replacement there either.

This is the key scheduling problem we wanted to observe.

The PDB allowed the eviction, but that does not guarantee that a replacement Pod can be scheduled.

![Inspect the Pods and nodes](screenshots/part-2-pdb/9-9-inspect-the-pods-and-nodes.png)

---

# Part 8: Understand Why the Replacement Pod Is Pending

## 17. Find the Replacement Pod

List the Pods:

```bash
kubectl get pods -o wide
```

Look for the Pod in `Pending` state.

Inspect it:

```bash
kubectl describe pod <replacement-pod-name>
```

Replace `<replacement-pod-name>` with the actual name of the Pending Pod.

Look at the `Events` section near the end of the output.

In our lab, the scheduler reported:

```text
0/2 nodes are available:
1 node(s) didn't match pod anti-affinity rules,
1 node(s) were unschedulable.
```

Let's understand both reasons.

### Reason 1: The Remaining Worker Node

The remaining node already hosts the other NGINX Pod.

Our required Pod anti-affinity rule prevents the replacement from being scheduled on the same hostname.

### Reason 2: The Drained Worker Node

The original worker node is still cordoned.

It is marked `SchedulingDisabled`, so the scheduler cannot place the replacement there.

This explains why the replacement remains Pending.

The PDB allowed the eviction, but the scheduler could not find a suitable node.

**Disruption permission and scheduling permission are not the same thing.**

![Find out why the replacement Pod is Pending](screenshots/part-2-pdb/9-10-find-out-why-the-replacement-is-pending.png)

---

# Part 9: Recover the Application

## 18. Uncordon the Drained Worker Node

We want to make the original worker node schedulable again.

Run:

```bash
kubectl uncordon "$NODE"
```

Verify:

```bash
kubectl get nodes
```

The node should show `Ready` without the `SchedulingDisabled` scheduling status.

### What Does Uncordon Actually Do?

Uncordon makes a node eligible for new scheduling again.

It does not directly start a Pending Pod or move existing Pods.

The scheduler can now consider this node when placing the replacement Pod.

In our lab, the replacement can be scheduled on this node because it no longer conflicts with the other NGINX Pod's hostname.

![Uncordon the drained worker node](screenshots/part-2-pdb/9-11-uncordon-the-drained-node.png)

## 19. Verify Application Recovery

Check the Pods:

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

![Verify the recovered application and PDB](screenshots/part-2-pdb/9-12-verify-the-recovered-application-and-pdb.png)

---

# Part 10: Important Lessons from the Lab

## 20. What Did We Learn?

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

## 21. The Most Important Distinction

A PDB answers:

**How many Pods may be disrupted?**

Pod scheduling answers:

**Where can the replacement Pod run?**

These are two different questions.

Our lab demonstrated that a PDB can permit an eviction while the replacement Pod remains Pending because scheduling constraints prevent it from running.

A successful node maintenance operation therefore requires us to understand both disruption protection and scheduling rules.

---

# Part 11: Cleanup of the Kubernetes Lab Resources

## 22. Delete the Application Resources

This section removes only the application resources created for this exercise.

It does not delete the EKS cluster or its worker nodes.

First, check the resources in the lab namespace:

```bash
kubectl get all -n pdb-demo
kubectl get pdb -n pdb-demo
```

Delete the namespace:

```bash
kubectl delete namespace pdb-demo
```

Verify that it has been deleted:

```bash
kubectl get namespace pdb-demo
```

Expected result:

```text
Error from server (NotFound): namespaces "pdb-demo" not found
```

Deleting the namespace also deletes the Deployment, Pods, and PDB created inside it.

## 23. Reset the Current Kubernetes Namespace

Earlier, we changed our current Kubernetes context namespace to `pdb-demo`.

Now that the namespace has been deleted, reset the context namespace to `default`.

```bash
kubectl config set-context --current --namespace=default
```

Verify:

```bash
kubectl config view --minify
```

Confirm that the output contains:

```yaml
namespace: default
```

This prevents future Kubernetes commands from accidentally targeting the deleted `pdb-demo` namespace.

**Important:** This cleanup removes only the Kubernetes application resources. The EKS cluster and managed worker nodes remain running.

The EKS infrastructure cleanup is covered separately in Guide 3.

---

## Conclusion

In this lab, we created a two-replica NGINX application, protected it with a PodDisruptionBudget, and attempted to drain a worker node.

Initially, `minAvailable: 2` prevented the eviction because both replicas were required to remain available.

After changing the budget to `maxUnavailable: 1`, the eviction was permitted.

However, the replacement Pod became Pending because required Pod anti-affinity prevented it from running on the remaining worker node, while the original node was cordoned.

Uncordoning the original node allowed the scheduler to place the replacement Pod and the application to recover.

This is why understanding PDB alone is not enough.

We also need to understand the Kubernetes scheduler, node conditions and Pod placement rules.

**Next guide:** EKS Cleanup — safely removing the managed node group, cluster and lab-specific IAM resources.
