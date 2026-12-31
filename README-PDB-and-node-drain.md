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

We will use an actual scheduling problem encountered during this lab to understand the relationship between PDB, node maintenance, and Kubernetes scheduling.

---

## Visualising What Happens During a Node Drain

Before running any Kubernetes commands, let's understand what we are trying to achieve.

Imagine two worker nodes. Each node is running one copy of our NGINX application.

### Before the drain

Both worker nodes are healthy, and both NGINX Pods are running.

```text
                 KUBERNETES CLUSTER

 Worker Node 1                 Worker Node 2
+----------------+            +----------------+
|                |            |                |
|   NGINX Pod    |            |   NGINX Pod    |
|    Running     |            |    Running     |
|                |            |                |
+----------------+            +----------------+

          2 healthy application Pods
```

### During the first drain attempt

We ask Kubernetes to safely remove workloads from Worker Node 1.

But our initial PodDisruptionBudget requires both Pods to remain available.

Evicting either Pod would violate this requirement, so the PDB blocks the eviction.

```text
                 KUBERNETES CLUSTER

 Worker Node 1                 Worker Node 2
+----------------+            +----------------+
|   CORDONED     |            |                |
|                |            |   NGINX Pod    |
|   NGINX Pod    |            |    Running     |
|   Still        |            |                |
|   Running      |            +----------------+
|                |
+----------------+

       Drain attempted
             |
             v
       PDB blocks eviction
       minAvailable = 2
```

Cordon prevents new Pods from being scheduled on that node. It does not stop existing Pods.

### After changing the PDB

We change the PDB from `minAvailable: 2` to `maxUnavailable: 1`.

Now the PDB permits one voluntary disruption, assuming both replicas are healthy.

```text
                 KUBERNETES CLUSTER

 Worker Node 1                 Worker Node 2
+----------------+            +----------------+
|   CORDONED     |            |                |
|                |            |   NGINX Pod    |
|   Pod          |            |    Running     |
|   EVICTED      |            |                |
|                |            +----------------+
+----------------+

       Replacement Pod requested
```

However, allowing an eviction does not guarantee that a replacement Pod can be scheduled.

In our lab:

- Required Pod anti-affinity prevents the replacement from running on the remaining worker node.
- The original worker node is still cordoned.

The replacement Pod therefore remains Pending.

### After uncordoning Worker Node 1

We make Worker Node 1 schedulable again.

The scheduler can now consider it when placing the replacement Pod.

```text
                 KUBERNETES CLUSTER

 Worker Node 1                 Worker Node 2
+----------------+            +----------------+
|                |            |                |
|  Replacement   |            |  Original      |
|  NGINX Pod     |            |  NGINX Pod     |
|   Running      |            |   Running      |
|                |            |                |
+----------------+            +----------------+

          2 healthy application Pods
```

### What should we understand from this experiment?

| Stage | What happened | Why it happened |
|---|---|---|
| Before drain | Both Pods were Running | Both worker nodes had an application Pod |
| First drain attempt | Eviction was blocked | PDB required both Pods to remain available |
| PDB changed | Eviction was permitted | `maxUnavailable: 1` allowed one disruption |
| Replacement created | Pod remained Pending | Anti-affinity and the cordoned node prevented scheduling |
| Node uncordoned | Replacement could be scheduled | Worker Node 1 became schedulable again |

**Three things to remember:**

1. A PDB controls whether a supported voluntary disruption is allowed.
2. The scheduler decides where a replacement Pod can run.
3. Uncordoning makes a node schedulable; it does not directly move or start a Pod.

This is the difference between allowing a Pod to be evicted and successfully running its replacement.

---

## Lab Architecture

We already created the Amazon EKS infrastructure in Guide 1.

For this lab, we will use that existing EKS cluster and its two worker nodes. We will create the Kubernetes resources required to understand PodDisruptionBudgets, node draining, and Pod scheduling.

### EKS Infrastructure

These AWS resources provide the Kubernetes environment for our experiment.

| Item | Value |
|---|---|
| EKS cluster | `pdb-drain-lab` |
| AWS Region | `us-west-2` |
| Managed node group | `pdb-drain-workers` |
| Worker nodes | 2 |

### Kubernetes Resources

The following resources are created inside the EKS cluster during this guide.

| Item | Value |
|---|---|
| Namespace | `pdb-demo` |
| Deployment | `nginx-demo` |
| Container image | `nginx:1.27-alpine` |
| Replicas | 2 |
| Pod label | `app: nginx-demo` |
| ConfigMap | `pdb-demo-web` |
| PodDisruptionBudget | `nginx-pdb` |

The namespace, ConfigMap, and Deployment are created in Part 3. The PodDisruptionBudget is created in Part 4.

The Deployment uses required Pod anti-affinity based on the worker node hostname. This ensures that the two matching application Pods are scheduled on different worker nodes.

These Kubernetes resources run inside our existing EKS cluster. They are not separate AWS infrastructure created by Guide 1.

---

# Part 1: Understand the Problem Before Using Commands

## What is a PodDisruptionBudget?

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

## Voluntary and Involuntary Disruptions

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

## What is the Difference Between minAvailable and maxUnavailable?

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

## Check Your Kubernetes Context

Before running any Kubernetes commands, confirm that `kubectl` is connected to the intended Amazon EKS cluster.

**Check the current context:**

```bash
kubectl config current-context
```

Expected output will look similar to:

```text
arn:aws:eks:us-west-2:<AWS-ACCOUNT-ID>:cluster/pdb-drain-lab
```

This confirms that your current Kubernetes context points to the `pdb-drain-lab` EKS cluster in the `us-west-2` region.

**Check cluster information:**

```bash
kubectl cluster-info
```

The output should show that the Kubernetes control plane is running and that CoreDNS is accessible.

![Intended EKS cluster](screenshots/part-2-pdb/1-current%20context%20points%20to%20our%20intended%20EKS%20cluster.png)


For this lab, verify that your context points to:

- **Cluster:** `pdb-drain-lab`
- **AWS Region:** `us-west-2`

**Important:** Always check your Kubernetes context before running commands, especially when working with multiple clusters. This helps prevent accidentally creating, modifying, or deleting resources in the wrong cluster.

## Verify EKS Cluster Health Before Starting the Lab

Before deploying our application, let's verify that the Kubernetes environment is healthy.

**Check worker nodes:**

```bash
kubectl get nodes -o wide
```

Both worker nodes should show `Ready`.

**Check node resource utilisation:**

```bash
kubectl top nodes
```

This command displays CPU and memory usage. It also confirms that Metrics Server is providing resource metrics.

**Check Pods across all namespaces:**

```bash
kubectl get pods -A
```

Check that the Kubernetes system Pods are running, especially:

- CoreDNS
- Metrics Server
- AWS VPC CNI (`aws-node`)
- kube-proxy

**Check existing PodDisruptionBudgets:**

```bash
kubectl get pdb -A
```

This displays PDBs across all namespaces.

You may see system PDBs in `kube-system`. These are separate from the application PDB we will create in this lab.

![Verify EKS Cluster Health Before Starting the Lab](screenshots/part-2-pdb/2-Verify%20EKS%20Cluster%20Health%20Before%20Starting%20the%20Lab.png)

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

## Create a Dedicated Namespace

A namespace provides logical separation for Kubernetes resources.

For this lab, we will create a dedicated namespace named `pdb-demo`. Our application and PodDisruptionBudget will be created inside this namespace.

**Create the namespace:**

```bash
kubectl create namespace pdb-demo
```

Expected output:

```text
namespace/pdb-demo created
```

**Verify the namespace:**

```bash
kubectl get namespaces
```

Check that `pdb-demo` appears with the status `Active`.

**Set the namespace as the current context namespace:**

```bash
kubectl config set-context --current --namespace=pdb-demo
```

This tells `kubectl` to use `pdb-demo` by default when running commands in the current context.

Although we have set `pdb-demo` as the current namespace, we will explicitly use `-n pdb-demo` in our namespaced commands. This makes the commands easier to follow and reproduce, regardless of the reader's current namespace.

**Verify the current namespace:**

```bash
kubectl config view --minify
```

Look for the following entry under `contexts`:

```yaml
namespace: pdb-demo
```

This confirms that our current Kubernetes context is configured to use the `pdb-demo` namespace.

We use this namespace to keep the resources for this experiment separate from other Kubernetes resources.

![Create a Dedicated Namespace](screenshots/part-2-pdb/3-Create%20a%20Dedicated%20Namespace.png)

## Prepare the Application Configuration

Before creating the final Deployment, let's understand the two versions of the Deployment manifest in this repository.

### Earlier Deployment

The file `before-html-nginx-deployment.yaml` contains the basic NGINX Deployment.

```bash
cat before-html-nginx-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  namespace: pdb-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: nginx-demo
              topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
```          

It creates two NGINX replicas using the image:

```yaml
image: nginx:1.27-alpine
```

It also includes required Pod anti-affinity so that the two replicas run on different worker nodes.

This version does not mount our custom HTML page or NGINX configuration.

### Why Do We Need a ConfigMap?

For this experiment, we want a web page that shows which Pod is serving the request.

We have two application files:

- `app/index.html` — the custom web page.
- `app/default.conf` — the NGINX server configuration.

The NGINX configuration includes a `/pod-info` endpoint that returns the hostname of the Pod serving the request.

Instead of building a new container image just to add these files, we can store them in a Kubernetes ConfigMap and mount them into the NGINX container.

A ConfigMap stores non-sensitive configuration data as key-value pairs.

### Create the ConfigMap

Run the following command from the project directory:

```bash
kubectl create configmap pdb-demo-web \
  --from-file=app/index.html \
  --from-file=app/default.conf \
  -n pdb-demo
```

The command creates a ConfigMap named `pdb-demo-web`.

The filenames become the ConfigMap keys:

- `index.html`
- `default.conf`

**Verify the ConfigMap:**

```bash
kubectl get configmap pdb-demo-web -n pdb-demo
```

Inspect its contents and keys:

```bash
kubectl describe configmap pdb-demo-web -n pdb-demo
```



Confirm that both `index.html` and `default.conf` appear.

![Verify the ConfigMap](screenshots/part-2-pdb/4-Verify%20the%20ConfigMap.png)


Before applying the Deployment, let's validate that the YAML manifest is correctly structured.
```bash
kubectl apply --dry-run=client -f nginx-deployment.yaml
```

![Validate the Final Deployment Manifest](screenshots/part-2-pdb/5-final%20Deployment%20can%20use%20this%20ConfigMap.png)


If you have already created this ConfigMap, verify it with `kubectl get configmap pdb-demo-web -n pdb-demo` instead of running the create command again.

The ConfigMap must exist before we create the Deployment because the Deployment references it through a volume.

## Understand the Final Deployment Configuration

We will now use `nginx-deployment.yaml`.

```bash
cat nginx-deployment.yaml
```

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  namespace: pdb-demo
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: nginx-demo
              topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
              readOnly: true
            - name: web-content
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
      volumes:
        - name: web-content
          configMap:
            name: pdb-demo-web
```

This is the final Deployment manifest used for our PDB and node-drain experiment.

The important configurations are:

| Configuration | Purpose |
|---|---|
| `replicas: 2` | Requests two application Pods |
| `app: nginx-demo` | Identifies the application Pods |
| `nginx:1.27-alpine` | Specifies the container image |
| `requiredDuringSchedulingIgnoredDuringExecution` | Requires the Pod placement rule during scheduling |
| `topologyKey: kubernetes.io/hostname` | Uses the worker node hostname to determine Pod separation |
| `volumeMounts` | Mounts the ConfigMap files into the container |
| `subPath` | Mounts an individual ConfigMap file at the specified file path |


> Important: Two different maxUnavailable settings
> - spec.strategy.rollingUpdate.maxUnavailable belongs to the Deployment. It controls how many replicas can be unavailable during an application rolling update.
> - spec.maxUnavailable in the PodDisruptionBudget belongs to the PDB. It controls how many selected Pods can be unavailable during supported voluntary disruptions, such as a node drain.
These settings serve different purposes. The Deployment setting does not replace the PDB.

### Understand the ConfigMap Volume Mounts

The Deployment mounts the two ConfigMap files into the NGINX container:

```yaml
volumeMounts:
  - name: web-content
    mountPath: /usr/share/nginx/html/index.html
    subPath: index.html
    readOnly: true
  - name: web-content
    mountPath: /etc/nginx/conf.d/default.conf
    subPath: default.conf
    readOnly: true
```

This allows NGINX to serve our custom HTML page and use our custom server configuration.

The volume references the ConfigMap:

```yaml
volumes:
  - name: web-content
    configMap:
      name: pdb-demo-web
```

### Understand the Pod Anti-Affinity Rule

Our Deployment also uses:

```yaml
requiredDuringSchedulingIgnoredDuringExecution:
```

This rule tells Kubernetes that the matching Pods must not be placed on the same hostname during scheduling.

The topology key is:

```yaml
topologyKey: kubernetes.io/hostname
```

Kubernetes uses the hostname label of each worker node to evaluate this rule.

In our two-worker-node lab, this rule ensures that the two NGINX replicas are scheduled on separate worker nodes, provided both nodes are eligible for scheduling.

## Apply the Deployment

Make sure the ConfigMap was created successfully before proceeding.

Apply the final Deployment:

```bash
kubectl apply -f nginx-deployment.yaml
```

**Verify the Deployment:**

```bash
kubectl get deployments -n pdb-demo
```

**Check the Pods and their assigned worker nodes:**

```bash
kubectl get pods -n pdb-demo -o wide
```

Both Pods should reach the `Running` state, with one Pod scheduled on each worker node.

![Apply the Deployment](screenshots/part-2-pdb/6-Apply%20the%20Deployment.png)

### Verify Both Application Replicas

Our Deployment has two NGINX replicas running on separate worker nodes.

We want to verify that both Pods can independently serve our custom application page and identify themselves.

**Step 1: Identify the two Pods**

Run:

```bash
kubectl get pods -n pdb-demo -o wide
```

Example output:

```text
NAME                          READY   STATUS    RESTARTS   AGE   IP             NODE
nginx-demo-67bb678998-5tgtx   1/1     Running   0          49m   172.31.45.93   ip-172-31-34-239.us-west-2.compute.internal
nginx-demo-67bb678998-7jdll   1/1     Running   0          49m   172.31.20.6    ip-172-31-28-66.us-west-2.compute.internal
```

Note the names of both Running Pods.

Your Pod names, IP addresses and AGE values may be different.

![Pods](screenshots/part-2-pdb/7-pods.png)

**Step 2: Start port-forwarding to the first Pod**

Open a terminal and run:

```bash
kubectl port-forward -n pdb-demo \
  pod/<first-pod-name> 8081:80
```

For example, using the Pod name from our output:

```bash
kubectl port-forward -n pdb-demo \
  pod/nginx-demo-67bb678998-5tgtx 8081:80
```

Keep this terminal running.

**Step 3: Start port-forwarding to the second Pod**

Open another terminal and run:

```bash
kubectl port-forward -n pdb-demo \
  pod/<second-pod-name> 8082:80
```

For example:

```bash
kubectl port-forward -n pdb-demo \
  pod/nginx-demo-67bb678998-7jdll 8082:80
```

Keep this terminal running too.

**Important:** These are direct Pod port-forwards, not load-balanced connections through a Kubernetes Service. Each local port connects to one specific Pod. If that Pod is evicted during node maintenance, its port-forward connection can stop working.

**Step 4: Verify the Pod information from the terminal**

You can also query the `/pod-info` endpoint from inside each Pod.

Using the Pod-name placeholders:

```bash
kubectl exec -n pdb-demo <first-pod-name> -- \
  wget -qO- http://127.0.0.1/pod-info

kubectl exec -n pdb-demo <second-pod-name> -- \
  wget -qO- http://127.0.0.1/pod-info
```

Using our example Pod names:

```bash
kubectl exec -n pdb-demo nginx-demo-67bb678998-5tgtx -- \
  wget -qO- http://127.0.0.1/pod-info

kubectl exec -n pdb-demo nginx-demo-67bb678998-7jdll -- \
  wget -qO- http://127.0.0.1/pod-info
```

```text
Expected output:

nginx-demo-67bb678998-5tgtx
nginx-demo-67bb678998-7jdll
```
> Each command returns the hostname of its respective Pod.

**Step 5: Open both application pages**

Open these addresses in your browser.

First Pod:

```text
http://localhost:8081
```

![Port Forwarding 8081](screenshots/part-2-pdb/8-port%20forwarding%208081.png)

Second Pod:

```text
http://localhost:8082
```

![Port Forwarding 8082](screenshots/part-2-pdb/8-port%20forwarding%208082.png)

Both pages should display the Kubernetes PDB Demo application.

Notice the Pod names displayed on each page. They should be different because each port-forward connects directly to a different Pod.

## Verify the Deployment and Pods

Let's perform one final verification before starting the PodDisruptionBudget experiment.

**Check the Deployment:**

```bash
kubectl get deployment nginx-demo -n pdb-demo
```

**Check the Pods and their worker nodes:**

```bash
kubectl get pods -n pdb-demo -o wide
```

**Inspect the Deployment configuration:**

```bash
kubectl describe deployment nginx-demo -n pdb-demo
```

![Verify the Deployment and Pods](screenshots/part-2-pdb/9-Verify%20the%20Deployment%20and%20Pods.png)

At this stage, we should have:

- One Deployment named `nginx-demo`.
- Two healthy NGINX replicas.
- One replica on each worker node.
- A ConfigMap containing the custom HTML and NGINX configuration.
- Both application replicas independently serving the custom web page.

Our application is now ready for the PodDisruptionBudget experiment.

### Deployment Rolling Updates and PodDisruptionBudgets

Before creating our PDB, let's understand one important distinction.

Our Deployment uses the following rolling-update strategy:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
```

These settings control how the Deployment replaces Pods when its configuration or Pod template changes.

- `maxSurge: 0` means the Deployment cannot create additional Pods above the desired replica count during the rolling update.
- `maxUnavailable: 1` allows one replica to be unavailable during the rolling update.

**Does the PodDisruptionBudget control this update?**

No. A normal Deployment rolling update is managed by the Deployment controller. It does not use the PDB-protected eviction mechanism used by `kubectl drain`.

This means a PDB does not prevent the Deployment controller from replacing Pods during a normal rolling update.

There are two separate configurations in our lab:

| Configuration | What it controls |
|---|---|
| Deployment `maxUnavailable: 1` | Pod availability during a Deployment rolling update |
| PDB `maxUnavailable: 1` | Allowed unavailable Pods during supported voluntary disruptions |

Although both use the same field name, they serve different purposes.

We will observe this distinction during the node-drain experiment.

---

# Part 4: Create the PodDisruptionBudget

## Create a PDB with minAvailable: 2

Now that our application is running with two replicas, we can create a PodDisruptionBudget to protect them during supported voluntary disruptions.

We will begin by requiring both application Pods to remain available.

Create the initial PDB manifest in the project directory:

```bash
cat > nginx-pdb-initial.yaml <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
  namespace: pdb-demo
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx-demo
EOF
```

This creates the file `nginx-pdb-initial.yaml`.

### Understand the Selector

Notice the selector:

```yaml
selector:
  matchLabels:
    app: nginx-demo
```

This tells the PDB which Pods it should protect.

It matches the labels assigned to the Pods by our Deployment.

### Apply the PDB

```bash
kubectl apply -f nginx-pdb-initial.yaml
```

Verify:

```bash
kubectl get pdb -n pdb-demo
```

Inspect the PDB:

```bash
kubectl describe pdb nginx-pdb -n pdb-demo
```

### Understand the Result

We have two healthy Pods and `minAvailable: 2`.

Therefore, Kubernetes cannot voluntarily evict either Pod through a PDB-protected eviction while both are the only two healthy replicas.

Pay attention to these fields:

- `Allowed disruptions`
- `Current`
- `Desired`
- `Expected Pods`

With both Pods available and a minimum of two required, the allowed disruptions should be zero.

![Create the PodDisruptionBudget](screenshots/part-2-pdb/9-3-create-a-poddisruptionbudget.png)

---

# Part 5: Cordon and Drain a Worker Node

## Understand Cordon and Drain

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

> Note: The output below is an example from my lab. Your worker node name, Pod name and other generated values may differ.

## Identify and Cordon a Worker Node

First, list the worker nodes and application Pods:

```bash
kubectl get nodes
kubectl get pods -n pdb-demo -o wide
```

Example output:
```text

kubectl get nodes

NAME                                          STATUS   ROLES    AGE   VERSION
ip-172-31-28-66.us-west-2.compute.internal    Ready    <none>   11h   v1.37.4-eks-8332631
ip-172-31-34-239.us-west-2.compute.internal   Ready    <none>   11h   v1.37.4-eks-8332631
```

Look at the `NODE` column in the Pod output. Each NGINX Pod should be running on a different worker node.

Choose one of the worker nodes that currently hosts an NGINX Pod.

Copy its exact node name and assign it to the variable below:

```bash
NODE="<paste-the-worker-node-name-here>"
echo "$NODE"
```

Example:

```text
NODE="ip-172-31-34-239.us-west-2.compute.internal"
```

Check that the printed name is the worker node you intend to drain.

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

![Cordon Nodes](screenshots/part-2-pdb/11-cordon%20nodes.png)

## Attempt to Drain the Cordoned Node

Now attempt to drain the same node:

```bash
kubectl drain "$NODE" \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=30s
```

Example output:
```text
node/ip-172-31-34-239.us-west-2.compute.internal already cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/aws-node-mgspt, kube-system/kube-proxy-jkm9b
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
There are pending pods in node "ip-172-31-34-239.us-west-2.compute.internal" when an error occurred: error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo": global timeout reached: 30s
pod/nginx-demo-67bb678998-5tgtx
error: unable to drain node "ip-172-31-34-239.us-west-2.compute.internal" due to error: error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo": global timeout reached: 30s, continuing command...
There are pending nodes to be drained:
 ip-172-31-34-239.us-west-2.compute.internal
error when evicting pods/"nginx-demo-67bb678998-5tgtx" -n "pdb-demo": global timeout reached: 30s
```

> The timeout controls how long the drain operation waits. It does not override the PodDisruptionBudget or force the Pod to be evicted.

### What Happened in Our Lab?

The drain operation was blocked by the PDB because both application replicas were required to remain available.

```bash
kubectl get pdb -n pdb-demo
```

Example output:
```text
NAME        MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
nginx-pdb   2               N/A               0                     136m
```

```bash
kubectl get pods -n pdb-demo -o wide
```

Example output:
```text
NAME                          READY   STATUS    RESTARTS   AGE    IP             NODE                                          NOMINATED NODE   READINESS GATES
nginx-demo-67bb678998-5tgtx   1/1     Running   0          4h9m   172.31.45.93   ip-172-31-34-239.us-west-2.compute.internal   <none>           <none>
nginx-demo-67bb678998-7jdll   1/1     Running   0          4h9m   172.31.20.6    ip-172-31-28-66.us-west-2.compute.internal    <none>           <none>
```

```bash
kubectl get nodes
```

Example output:
```text
NAME                                          STATUS                     ROLES    AGE   VERSION
ip-172-31-28-66.us-west-2.compute.internal    Ready                      <none>   11h   v1.37.4-eks-8332631
ip-172-31-34-239.us-west-2.compute.internal   Ready,SchedulingDisabled   <none>   11h   v1.37.4-eks-8332631
```

Our PDB was configured with:

```yaml
minAvailable: 2
```

There were only two healthy replicas.

Evicting either one would reduce the available replicas below the required minimum.

Therefore, the allowed disruptions were zero.

The PDB prevented the voluntary eviction.

![Cannot Evict Pod as It Would Violate the Pod's Disruption Budget](screenshots/part-2-pdb/12-Cannot%20evict%20pod%20as%20it%20would%20violate%20the%20pod's%20disruption%20budget.png)

## Verify the PDB Status

Check the PDB:

```bash
kubectl get pdb -n pdb-demo
```

Inspect its details:

```bash
kubectl describe pdb nginx-pdb -n pdb-demo
```

Pay attention to:

- `Allowed disruptions`
- `Current`
- `Desired`
- `Expected Pods`

The important observation is that the PDB does not allow a disruption while both Pods must remain available.

Also remember that the drain attempt did not automatically uncordon the node.

The node remains cordoned until we explicitly uncordon it.

![Verify the PDB Status](screenshots/part-2-pdb/13-Verify%20the%20PDB%20Status.png)

---

# Part 6: Change the PDB

## Replace minAvailable with maxUnavailable

We now want to allow one Pod to be unavailable during maintenance.

Our initial PDB used:

```yaml
minAvailable: 2
```

We will replace it with the alternative configuration:

```yaml
maxUnavailable: 1
```

The repository file `nginx-pdb.yaml` contains the final configuration:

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
      app: nginx-demo
```

<img width="632" height="250" alt="image" src="https://github.com/user-attachments/assets/fd1d1914-251b-43b5-b63a-0f663d6e4a98" />


Notice that the selector still matches the application Pods:

```yaml
selector:
  matchLabels:
    app: nginx-demo
```

We have replaced `minAvailable` with `maxUnavailable`. We are not configuring both fields in the same PDB.

Apply the updated configuration:

```bash
kubectl apply -f nginx-pdb.yaml
```

Verify:

```bash
kubectl get pdb -n pdb-demo
```

Inspect:

```bash
kubectl describe pdb nginx-pdb -n pdb-demo
```

![Change the PDB to maxUnavailable: 1](screenshots/part-2-pdb/9-7-change-the-pdb-to-maxunavailable-1.png)

With two healthy replicas and `maxUnavailable: 1`, one disruption is now permitted.

This does not mean Kubernetes has created another Pod. It only changes the disruption allowance.


![Comparing Min and Max](screenshots/part-2-pdb/14-comparing%20min%20and%20max.png)

---

# Part 7: Retry the Node Drain

The node is still cordoned from our earlier attempt.

Now run the drain command again:

```bash
kubectl drain "$NODE" \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=30s
```

Expected:
```text
node/ip-172-31-34-239.us-west-2.compute.internal already cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/aws-node-mgspt, kube-system/kube-proxy-jkm9b
evicting pod pdb-demo/nginx-demo-67bb678998-5tgtx
pod/nginx-demo-67bb678998-5tgtx evicted
node/ip-172-31-34-239.us-west-2.compute.internal drained
```

![Drained](screenshots/part-2-pdb/15-drained.png)

This time, the PDB permits one application Pod to be evicted, assuming both replicas are healthy and the budget allows the disruption.

The drain can proceed past the PDB protection that blocked the first attempt.

## Inspect the Pods and Worker Nodes

Check the Pods:

```bash
kubectl get pods -n pdb-demo -o wide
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
- The original worker node is still cordoned.

The replacement Pod therefore remains Pending.

The PDB allowed the eviction, but that does not guarantee that a replacement Pod can be scheduled.

![Inspect the Pods and nodes](screenshots/part-2-pdb/9-9-inspect-the-pods-and-nodes.png)

---

# Part 8: Understand Why the Replacement Pod Is Pending

## Find the Replacement Pod

List the Pods:

```bash
kubectl get pods -n pdb-demo -o wide
```

Look for the Pod in the `Pending` state.

Inspect it:

```bash
kubectl describe pod <replacement-pod-name> -n pdb-demo
```

Replace `<replacement-pod-name>` with the actual name of the Pending Pod.

Look at the `Events` section near the end of the output.

In our lab, the scheduler reported:

```text
0/2 nodes are available:
1 node(s) didn't match pod anti-affinity rules,
1 node(s) were unschedulable.
```

![Find the Replacement Pod](screenshots/part-2-pdb/16-Find%20the%20Replacement%20Pod.png)

Let's understand both reasons.

### Reason 1: The Remaining Worker Node

The remaining node already hosts the other NGINX Pod.

Our required Pod anti-affinity rule prevents the replacement from being scheduled on the same hostname.

### Reason 2: The Drained Worker Node

The original worker node is still cordoned (`SchedulingDisabled`), so the scheduler cannot place the replacement Pod there.

This explains why the replacement remains Pending.

The PDB allowed the eviction, but the scheduler could not find a suitable node.

**Disruption permission and scheduling permission are not the same thing.**

---

# Part 9: Recover the Application

## Uncordon the Drained Worker Node

Before uncordoning the worker node, let's check the current state of the Pods and nodes.

### Check the Pods

Run:

```bash
kubectl get pods -n pdb-demo -o wide
```

```text
NAME                          READY   STATUS    RESTARTS   AGE     IP            NODE                                         NOMINATED NODE   READINESS GATES
nginx-demo-67bb678998-2mx97   0/1     Pending   0          16m     <none>        <none>                                       <none>           <none>
nginx-demo-67bb678998-7jdll   1/1     Running   0          4h53m   172.31.20.6   ip-172-31-28-66.us-west-2.compute.internal   <none>           <none>
```

The replacement Pod is still Pending because:

- The other worker node already has an NGINX Pod.
- Required Pod anti-affinity prevents both NGINX Pods from running on the same worker node.
- The original worker node is still cordoned, so the scheduler cannot place the replacement Pod there.

> What happens to the PDB after eviction?

> Although `maxUnavailable: 1` initially allowed one disruption, Kubernetes recalculates the allowed disruptions based on the current health of the selected Pods. While the replacement Pod is unavailable, another eviction may not be permitted.

> The PDB considers the current health of the selected Pods. Once the replacement becomes healthy and both replicas are available again, the allowed disruption count can return to 1.

### Check the Node Status

Run:

```bash
kubectl get nodes
```

```text
NAME                                          STATUS                     ROLES    AGE   VERSION
ip-172-31-28-66.us-west-2.compute.internal    Ready                      <none>   12h   v1.37.4-eks-8332631
ip-172-31-34-239.us-west-2.compute.internal   Ready,SchedulingDisabled   <none>   12h   v1.37.4-eks-8332631
```

Notice that the original worker node shows `SchedulingDisabled`. This means it is not accepting new Pods.

### Uncordon the Worker Node

Now, make the original worker node schedulable again.

Run:

```bash
kubectl uncordon "$NODE"
```

Example output:

```text
node/ip-172-31-34-239.us-west-2.compute.internal uncordoned
```

### Verify Pod Scheduling

Watch the Pods:

```bash
kubectl get pods -n pdb-demo -o wide -w
```

After a short time, the replacement Pod should reach the `Running` state.

```text
NAME                          READY   STATUS    RESTARTS   AGE     IP              NODE                                          NOMINATED NODE   READINESS GATES
nginx-demo-67bb678998-2mx97   1/1     Running   0          17m     172.31.41.135   ip-172-31-34-239.us-west-2.compute.internal   <none>           <none>
nginx-demo-67bb678998-7jdll   1/1     Running   0          4h54m   172.31.20.6     ip-172-31-28-66.us-west-2.compute.internal    <none>           <none>
```

Both NGINX Pods are now Running on separate worker nodes.

Press `Ctrl+C` to stop watching the Pods.

### Verify Node Status Again

Run:

```bash
kubectl get nodes
```

```text
NAME                                          STATUS   ROLES    AGE   VERSION
ip-172-31-28-66.us-west-2.compute.internal    Ready    <none>   12h   v1.37.4-eks-8332631
ip-172-31-34-239.us-west-2.compute.internal   Ready    <none>   12h   v1.37.4-eks-8332631
```

The drained node should now show `Ready` in the STATUS column, without `SchedulingDisabled`.

![Uncordon the Drained Worker Node](screenshots/part-2-pdb/17-Uncordon%20the%20Drained%20Worker%20Node.png)

### What Does Uncordon Actually Do?

Uncordon makes a node eligible for new Pod scheduling again.

It does not directly start a Pending Pod or move existing Pods.

The scheduler can now consider this node when placing the replacement Pod.

In our lab, the replacement Pod can be scheduled on this node because it no longer conflicts with the other NGINX Pod's hostname.

## Verify Application Recovery

Check the Pods:

```bash
kubectl get pods -n pdb-demo -o wide
```

Check the Deployment:

```bash
kubectl get deployment nginx-demo -n pdb-demo
```

Check the PDB:

```bash
kubectl get pdb -n pdb-demo
```

Check the nodes:

```bash
kubectl get nodes
```

![Verify Application Recovery](screenshots/part-2-pdb/18-Verify%20Application%20Recovery.png)

Expected result:

- Two NGINX replicas are Running and Ready.
- The Deployment reports two available replicas.
- The PDB should show `ALLOWED DISRUPTIONS: 1` when both replicas are healthy and the `maxUnavailable: 1` policy is in effect.
- Both worker nodes are Ready and schedulable.

### Verify the Replacement Pod in the Browser

During the node drain, the original Pod was evicted. Its port-forward connection to the old Pod may have stopped working.

The Deployment controller created a replacement Pod to maintain the desired replica count.

**Step 1: Identify the replacement Pod**

```bash
kubectl get pods -n pdb-demo -o wide
```

Find the newly created Pod and note its name.

**Step 2: Start a new port-forward connection**

Open a terminal and run:

```bash
kubectl port-forward -n pdb-demo \
  pod/<replacement-pod-name> 8081:80
```

Keep the terminal running.

**Step 3: Open the application in your browser**

```text
http://localhost:8081
```

![Start a New Port-Forward Connection](screenshots/part-2-pdb/19-Start%20a%20new%20port-forward%20connection.png)

The custom application page should load and display the replacement Pod's hostname.

**Step 4: Verify the hostname from another terminal**

```bash
curl http://localhost:8081/pod-info
```

![Verify the Hostname from Another Terminal](screenshots/part-2-pdb/20-Verify%20the%20hostname%20from%20another%20terminal.png)

The command should return the replacement Pod's hostname.

**What did we observe?**

- The original Pod was evicted during node maintenance.
- Its previous port-forward connection could no longer reach that Pod.
- The Deployment controller created a replacement Pod.
- After uncordoning the original worker node, the replacement Pod could be scheduled.
- We established a new port-forward connection to access the replacement Pod.

This confirms that the Deployment restored the desired replica count and the replacement Pod was serving the application.

---

# Part 10: Important Lessons from the Lab

## What Did We Learn?

| Kubernetes feature | What it does |
|---|---|
| Deployment | Maintains the desired number of application replicas |
| ConfigMap | Stores non-sensitive application configuration |
| PodDisruptionBudget | Limits supported voluntary disruptions |
| `minAvailable` | Defines the minimum number of available Pods |
| `maxUnavailable` | Defines the maximum number of unavailable Pods |
| `cordon` | Prevents new scheduling on a node |
| `drain` | Evicts eligible Pods for node maintenance |
| Pod anti-affinity | Controls where matching Pods can be scheduled |
| `uncordon` | Makes a node schedulable again |

## The Most Important Distinction

A PDB answers:

**How many Pods may be disrupted?**

Pod scheduling answers:

**Where can the replacement Pod run?**

These are two different questions.

Our lab demonstrated that a PDB can permit an eviction while the replacement Pod remains Pending because scheduling constraints prevent it from running.

A successful node maintenance operation therefore requires us to understand both disruption protection and scheduling rules.

---

# Part 11: Cleanup of the Kubernetes Lab Resources

## Delete the Application Resources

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

Deleting the namespace also deletes the Deployment, Pods, ConfigMap, and PDB created inside it.

## Reset the Current Kubernetes Namespace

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

![Cleanup](screenshots/part-2-pdb/21-Cleanup%20.png)

This prevents future Kubernetes commands from accidentally targeting the deleted `pdb-demo` namespace.

**Important:** This cleanup removes only the Kubernetes application resources. The EKS cluster and managed worker nodes remain running.

The EKS infrastructure cleanup is covered separately in Guide 3.

---

# Conclusion

In this lab, we created a two-replica NGINX application using a ConfigMap for its custom HTML page and NGINX configuration.

We protected the application with a PodDisruptionBudget and attempted to drain a worker node.

Initially, `minAvailable: 2` prevented the eviction because both replicas were required to remain available.

After changing the budget to `maxUnavailable: 1`, the eviction was permitted.

However, the replacement Pod became Pending because required Pod anti-affinity prevented it from running on the remaining worker node, while the original node was cordoned.

Uncordoning the original node allowed the scheduler to place the replacement Pod and the application to recover.

This is why understanding a PDB alone is not enough.

We also need to understand the Deployment controller, the Kubernetes scheduler, node conditions, and Pod placement rules.

**Next guide:** EKS Cleanup — safely removing the managed node group, cluster, and lab-specific IAM resources.
