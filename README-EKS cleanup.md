# Cleaning Up an Amazon EKS Cluster and Its AWS Resources

## Complete Hands-on Guide

## Introduction

Creating an Amazon EKS cluster is only one part of working with Kubernetes on AWS. Once a lab is complete, we also need to understand how to clean up the resources created for it.

Deleting an EKS cluster does not automatically remove every AWS resource associated with the lab. IAM roles, instance profiles, OIDC providers, networking resources, storage volumes and other supporting resources may need separate inspection and cleanup.

In this guide, we'll clean up the infrastructure used for our **Kubernetes PodDisruptionBudget (PDB) and Node Drain lab**.

We'll follow the actual cleanup progress, including the IAM permission issue we encountered and the resources that still need verification.

Our approach is:

1. Understand the architecture.
2. Identify the resources belonging to this lab.
3. Inspect resources before deleting them.
4. Delete resources in a safe order.
5. Verify each deletion.
6. Confirm that unrelated resources are preserved.

**Our rule throughout this guide: Inspect first. Delete second. Verify third.**

---

# Part 1 — Understand What We Are Cleaning Up

Before deleting anything, let's understand what our EKS lab contains.

## 1.1 Understand the lab architecture

Think of an EKS cluster as a group of connected components.

- **Amazon EKS** provides the managed Kubernetes control plane.
- **Amazon EC2** provides the worker-node compute capacity.
- **IAM roles** provide permissions to EKS and the worker nodes.
- **An instance profile** allows an EC2 instance to use an IAM role.
- **VPC networking** allows the components to communicate.

Our simplified architecture:

```text
                       AWS ACCOUNT
                            |
                       AWS REGION
                         us-west-2
                            |
                           IAM
                  ---------------------
                  |                   |
            Cluster Role          Node Role
                  |                   |
                  |              Instance Profile
                  |                   |
                  -----------         |
                           |           |
                      EKS CLUSTER     EC2
                     pdb-drain-lab    Workers
                           |           |
                           |      pdb-drain-workers
                           |           |
                           ------ VPC NETWORK
                                   |
                            Kubernetes Pods
                                   |
                                 NGINX
```

This diagram helps us understand why deleting only the EKS cluster may not be enough.

Some supporting resources are managed separately by other AWS services.

## 1.2 Identify the resources used by our lab

| Resource | Recorded name or value |
|---|---|
| EKS cluster | `pdb-drain-lab` |
| AWS Region | `us-west-2` |
| Managed node group | `pdb-drain-workers` |
| Kubernetes namespace | `pdb-demo` |
| Cluster IAM role | `pdb-drain-lab-cluster-role` |
| Node IAM role | `pdb-drain-lab-node-role` |
| Node instance profile | `pdb-drain-lab-node-role` |
| Temporary inline IAM policy | `PDBDrainEKSDescribeCluster` |
| VPC | `vpc-0307ce67a0df86851` |
| VPC CIDR | `172.31.0.0/16` |

The cluster had two managed worker nodes.

Inside Kubernetes, we deployed an NGINX application and practised:

- PodDisruptionBudgets.
- Node cordon and drain.
- Pod eviction.
- Pod anti-affinity.
- Replacement Pod scheduling.
- Application recovery.

## 1.3 Understand what must be preserved

Not every resource in the AWS account belongs to this lab.

We must preserve:

- The existing AWS CLI profile and credentials.
- The Ansible EC2 instance.
- The existing Minikube environment.
- Other AWS resources belonging to separate projects.
- Shared VPC and networking resources unless their ownership and dependencies have been fully verified.

**Important:** We are cleaning up `pdb-drain-lab`, not resetting the entire AWS account.

## 1.4 Understand the cleanup order

AWS resources can depend on one another. For example, an EC2 instance may use an instance profile, and that instance profile may contain an IAM role.

Our simplified cleanup order is:

```text
Kubernetes namespace
        |
        v
EKS managed node group
        |
        v
EKS cluster
        |
        v
Node instance profile
        |
        v
IAM role policies
        |
        v
Lab-specific IAM roles
        |
        v
OIDC provider and temporary IAM policy
        |
        v
Inspect remaining AWS resources
```

Some resources can be inspected independently. The important thing is to check dependencies before removing anything.

---

# Part 2 — Understand Our Cleanup Progress

We should not repeat operations that have already been completed.

Based on the cleanup record:

| Resource or operation | Recorded progress |
|---|---|
| `pdb-demo` namespace | Reported deleted |
| `pdb-drain-workers` node group | Deletion completed; later returned `ResourceNotFoundException` |
| `pdb-drain-lab` cluster | Reported deleted; final verification should be retained |
| Temporary inline policy | Updated to support cleanup |
| Node instance profile | Reported deleted |
| AWS-managed role policies | Reported detached |
| Cluster IAM role | Deletion needs verification |
| Node IAM role | Deletion needs verification |
| OIDC provider | Needs inspection |
| Temporary inline user policy | Needs review and removal if lab-specific |
| VPC and related networking | Needs inspection |
| Ansible EC2 instance | Preserve |
| Minikube | Preserve |

The remaining steps begin with verification, not deletion.

A useful habit is to distinguish between three states:

- **Completed:** We have confirmation that the operation finished.
- **Reported:** The cleanup record says it happened, but we should retain or repeat a final verification.
- **Needs inspection:** We do not yet have enough evidence to delete the resource.

---

# Part 3 — Prepare the AWS CLI Environment

Before interacting with AWS, confirm which identity our terminal is using.

An AWS CLI profile is a local configuration that tells the AWS CLI which credentials and settings to use.

It is not an AWS resource like an IAM role or an EKS cluster.

## 3.1 Select the correct profile and Region

For this cleanup, use:

```bash
export AWS_PROFILE=eks-lab
export AWS_REGION=us-west-2
export CLUSTER_NAME=pdb-drain-lab
export NODEGROUP_NAME=pdb-drain-workers
```

The previous `vpc-alb-asg-lab` profile was deleted. Do not use it or recreate it for this cleanup.

## 3.2 List configured profiles

```bash
aws configure list-profiles
```

Check that `eks-lab` is listed.

## 3.3 Check the current AWS identity

```bash
aws sts get-caller-identity \
  --profile "$AWS_PROFILE"
```

This returns information about:

- The AWS account.
- The IAM identity.
- The ARN associated with the current credentials.

Example structure:

```json
{
  "UserId": "EXAMPLEUSERID",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/example-user"
}
```

These values are illustrative, not the actual account details.

**Stop if the account or identity is unexpected.**

## 3.4 Verify the selected Region

```bash
aws configure get region \
  --profile "$AWS_PROFILE"
```

Our cleanup Region is:

```text
us-west-2
```

For clarity, we'll explicitly pass the profile and Region in the AWS commands throughout this guide.

---

# Part 4 — Clean Up Kubernetes Resources

Kubernetes resources and AWS infrastructure are two different layers.

Deleting a Kubernetes namespace removes namespaced Kubernetes objects. It does not delete the entire Minikube cluster or the AWS infrastructure.

## 4.1 Understand what we are deleting

Our Kubernetes resources were inside:

```text
Namespace: pdb-demo
```

The namespace contained the application resources and PDB.

```text
Kubernetes Cluster
       |
       +---- Namespace: pdb-demo
       |          |
       |          +---- NGINX Deployment
       |          |
       |          +---- NGINX Pods
       |          |
       |          +---- PodDisruptionBudget
       |
       +---- Other namespaces
```

We only want to remove `pdb-demo`.

## 4.2 Check the current Kubernetes context

```bash
kubectl config current-context
```

This is important because your machine may have both Minikube and EKS contexts.

Do not assume that the current context is the one you intend to use.

If you need to switch to the EKS context, first identify its exact name:

```bash
kubectl config get-contexts
```

Then select the correct context:

```bash
kubectl config use-context <your-eks-context-name>
```

Replace the placeholder with the actual context name.

## 4.3 Inspect the namespace

```bash
kubectl get all -n pdb-demo
```

Check the PDB separately:

```bash
kubectl get pdb -n pdb-demo
```

## 4.4 Delete the namespace

Only if it still exists and you have confirmed the intended Kubernetes context:

```bash
kubectl delete namespace pdb-demo
```

Deleting the namespace removes its namespaced resources, including the Deployment, Pods and PDB.

## 4.5 Verify deletion

```bash
kubectl get namespace pdb-demo
```

Expected result when the namespace is absent:

```text
Error from server (NotFound): namespaces "pdb-demo" not found
```

This confirms that the namespace is no longer present.

**Do not delete the entire Minikube cluster.** Our cleanup is limited to the PDB lab namespace.

---

# Part 5 — Verify the EKS Cluster and Managed Node Group

Before deleting AWS infrastructure, inspect the cluster and node group.

## 5.1 Understand the relationship

```text
Amazon EKS
    |
    +---- Cluster: pdb-drain-lab
                |
                +---- Managed Node Group
                            |
                            +---- Worker EC2 1
                            |
                            +---- Worker EC2 2
```

The node group manages the worker nodes. We delete the node group before deleting the EKS cluster.

## 5.2 Check the cluster

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'cluster.status'
```

If the cluster is still active, the result is:

```text
"ACTIVE"
```

If AWS returns `ResourceNotFoundException`, the cluster is already absent.

## 5.3 List the managed node groups

```bash
aws eks list-nodegroups \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Our recorded node group was:

```text
pdb-drain-workers
```

If the cluster is already absent, this command will not return its node groups.

Do not try to delete a node group that has already disappeared.

---

# Part 6 — Understand and Resolve the IAM Permission Issue

During our actual cleanup, we encountered an IAM permission problem.

This is an important lesson: an AWS identity may have permission to perform some EKS operations but not others.

## 6.1 What happened?

We inspected an existing inline IAM policy named:

```text
PDBDrainEKSDescribeCluster
```

The policy name suggested that it allowed cluster inspection.

However, its actual permissions were:

```text
eks:DescribeNodegroup
eks:UpdateNodegroupConfig
eks:DescribeUpdate
```

It was missing the permissions needed for the cluster and node group cleanup operations.

The missing actions identified in our cleanup were:

```text
eks:DescribeCluster
eks:ListNodegroups
eks:DeleteCluster
eks:DeleteNodegroup
```

**A policy name does not determine its permissions. The policy document does.**

## 6.2 Identify the IAM user

Check the current identity:

```bash
aws sts get-caller-identity \
  --profile "$AWS_PROFILE"
```

The earlier cleanup record identified the IAM user as:

```bash
export IAM_USER_NAME=vpc-alb-asg-lab-user
```

Use this only after confirming that the current identity and account match the user you intend to inspect.

Retrieve the account ID:

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
  --profile "$AWS_PROFILE" \
  --query Account \
  --output text)
```

## 6.3 Inspect the existing inline policy

```bash
aws iam get-user-policy \
  --user-name "$IAM_USER_NAME" \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

Read the policy document before modifying it.

## 6.4 Understand the temporary cleanup policy

We updated the existing lab-specific inline policy instead of creating another policy with the same name.

The local policy document was:

```text
pdb-drain-cleanup-policy.json
```

The recorded policy document was:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster",
        "eks:ListNodegroups",
        "eks:DeleteCluster"
      ],
      "Resource": "arn:aws:eks:us-west-2:ACCOUNT_ID:cluster/pdb-drain-lab"
    },
    {
      "Effect": "Allow",
      "Action": [
        "eks:DescribeNodegroup",
        "eks:DeleteNodegroup"
      ],
      "Resource": "arn:aws:eks:us-west-2:ACCOUNT_ID:nodegroup/pdb-drain-lab/pdb-drain-workers/*"
    }
  ]
}
```

Replace `ACCOUNT_ID` with the actual account ID when preparing the policy.

**Important IAM note:** This is the policy structure recorded during the lab, not a guarantee that every statement will pass IAM validation. Some actions may require a different resource scope. In particular, check the supported resource types for `eks:ListNodegroups` in the current Amazon EKS service authorization reference before applying the policy.

## 6.5 Update the existing inline policy

The command used was:

```bash
aws iam put-user-policy \
  --user-name "$IAM_USER_NAME" \
  --policy-name PDBDrainEKSDescribeCluster \
  --policy-document file://pdb-drain-cleanup-policy.json \
  --profile "$AWS_PROFILE"
```

`put-user-policy` replaces the document of the existing inline policy.

It does not create another policy with the same name.

It does not delete the IAM user or AWS CLI profile.

If the command returns `AccessDenied`, stop. An authorized administrator must grant the necessary permission or perform the policy update.

Do not work around a permission denial by granting yourself broad administrator permissions.

## 6.6 Verify the policy

```bash
aws iam get-user-policy \
  --user-name "$IAM_USER_NAME" \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

Then retry the EKS inspection commands from Part 5, if the cluster still exists.

---

# Part 7 — Delete the Managed Node Group

The managed node group contains the EC2 worker nodes that provide Kubernetes workload capacity.

We must wait for its deletion to finish before deleting the EKS cluster.

## 7.1 Request node group deletion

Only if the cluster and node group still exist:

```bash
aws eks delete-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

AWS returns an update ID.

An update ID means AWS accepted the deletion request. It does not mean deletion has finished.

## 7.2 Monitor the deletion

```bash
aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'nodegroup.status'
```

During deletion, the status may be:

```text
"DELETING"
```

Continue checking until AWS reports:

```text
ResourceNotFoundException
```

This indicates that the node group can no longer be found.

## 7.3 Understand what changed

Before deletion:

```text
EKS Cluster
    |
    +---- pdb-drain-workers
               |
               +---- Worker 1
               |
               +---- Worker 2
```

After deletion:

```text
EKS Cluster
    |
    +---- No managed node group
```

Our recorded cleanup indicates that the node group was observed in `DELETING` state and subsequently returned `ResourceNotFoundException`.

Do not repeat the deletion if it is already absent.

---

# Part 8 — Delete the EKS Cluster

Once the managed node group has disappeared, we can delete the EKS cluster.

## 8.1 Understand what is being removed

The EKS cluster provides the managed Kubernetes control plane.

It is separate from the IAM roles and other AWS resources that supported it.

## 8.2 Request cluster deletion

Only if the cluster still exists:

```bash
aws eks delete-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

## 8.3 Verify deletion

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'cluster.status'
```

Continue checking until AWS returns:

```text
ResourceNotFoundException
```

## 8.4 List remaining clusters

```bash
aws eks list-clusters \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Confirm that:

```text
pdb-drain-lab
```

is no longer listed.

The recorded cleanup reports that the cluster was deleted. Retain this final verification in the lab record.

**Important:** The cluster is now gone, but the supporting IAM and networking resources still need inspection.

---

# Part 9 — Inspect and Delete the Node Instance Profile

An IAM instance profile is a container that allows an EC2 instance to receive permissions through an IAM role.

An IAM role and an instance profile are two different resources.

## 9.1 Understand the relationship

```text
EC2 Worker Instance
        |
        v
   Instance Profile
        |
        v
     IAM Role
        |
        v
   IAM Permissions
```

Our node role and instance profile used the same name:

```text
pdb-drain-lab-node-role
```

Deleting the EKS cluster does not automatically mean the instance profile has been deleted.

## 9.2 Check the instance profile

```bash
aws iam get-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

If AWS returns `NoSuchEntity`, it is already absent.

## 9.3 Check which instance profiles contain the role

```bash
aws iam list-instance-profiles-for-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

## 9.4 Check EC2 associations

Inspect EC2 instances and their IAM instance profiles:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Profile:IamInstanceProfile.Arn,Name:Tags[?Key==`Name`]|[0].Value}'
```

In our actual cleanup, no EC2 attachment using the lab node role's instance profile was found. The separate Ansible instance was not using it.

Do not delete an instance profile just because its name looks lab-specific. Verify its usage first.

## 9.5 Remove the role from the instance profile

Only if the profile still exists and is no longer used:

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

## 9.6 Delete the instance profile

Only after the role has been removed from the profile:

```bash
aws iam delete-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

## 9.7 Verify deletion

```bash
aws iam get-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Expected if deleted:

```text
NoSuchEntity
```

Our cleanup record reports that the instance profile was deleted.

---

# Part 10 — Inspect and Detach Policies from the IAM Roles

Our EKS lab used two IAM roles.

| Role | Responsibility |
|---|---|
| `pdb-drain-lab-cluster-role` | Permissions used by the EKS service |
| `pdb-drain-lab-node-role` | Permissions used by worker nodes |

Once the cluster and node group have been deleted, we can inspect these roles.

## 10.1 Inspect the cluster role

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

The recorded attached AWS-managed policies were:

```text
AmazonEKSClusterPolicy
AmazonEKSBlockStoragePolicyV2
AmazonEKSNetworkingPolicy
AmazonEKSComputePolicy
AmazonEKSLoadBalancingPolicy
```

Detach a policy only if it is actually attached and the role is confirmed to belong exclusively to this lab.

For example:

```bash
aws iam detach-role-policy \
  --role-name pdb-drain-lab-cluster-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy \
  --profile "$AWS_PROFILE"
```

Use the same pattern for each remaining attached policy, with its exact policy ARN.

## 10.2 Inspect the node role

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

The recorded attached AWS-managed policies were:

```text
AmazonEKS_CNI_Policy
AmazonEKSWorkerNodePolicy
AmazonEC2ContainerRegistryPullOnly
```

Detach them only if they are still attached and the role is no longer in use.

```bash
aws iam detach-role-policy \
  --role-name pdb-drain-lab-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy \
  --profile "$AWS_PROFILE"
```

```bash
aws iam detach-role-policy \
  --role-name pdb-drain-lab-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy \
  --profile "$AWS_PROFILE"
```

```bash
aws iam detach-role-policy \
  --role-name pdb-drain-lab-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPullOnly \
  --profile "$AWS_PROFILE"
```

These commands detach policies from the lab roles. They do not delete the AWS-managed policies themselves.

## 10.3 Verify attached policies

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

If the roles still exist and no managed policies are attached, the response should contain:

```json
{
  "AttachedPolicies": []
}
```

Our cleanup record reports that the AWS-managed policies were detached.

## 10.4 Check inline policies too

An IAM role can have inline policies in addition to attached managed policies.

Check the cluster role:

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

Check the node role:

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

If inline policies remain, inspect their contents and dependencies before removing them.

**No attached managed policies does not necessarily mean no inline policies.**

---

# Part 11 — Verify and Delete the Lab-Specific IAM Roles

The recorded cleanup commands attempted to delete the roles, but the available cleanup record did not include confirmation of successful deletion.

Therefore, we must verify their current status first.

## 11.1 Check the cluster role

```bash
aws iam get-role \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

## 11.2 Check the node role

```bash
aws iam get-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

If AWS returns:

```text
NoSuchEntity
```

the role is already deleted.

If a role still exists, inspect:

- Attached policies.
- Inline policies.
- Instance profiles.
- Trust relationship.
- Any remaining AWS resources that might depend on it.

## 11.3 Delete only after checking dependencies

Once the EKS cluster and node group are absent, the instance profile has been removed, and all policies and dependencies have been reviewed, the lab-specific roles can be deleted.

```bash
aws iam delete-role \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

```bash
aws iam delete-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

## 11.4 Verify deletion

```bash
aws iam get-role \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

```bash
aws iam get-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Expected if deleted:

```text
NoSuchEntity
```

Do not treat a previously issued deletion command as proof that deletion succeeded.

---

# Part 12 — Inspect the EKS OIDC Provider

EKS can use an IAM OIDC identity provider to allow Kubernetes service accounts to assume IAM roles.

This is commonly used with IAM Roles for Service Accounts (IRSA).

## 12.1 Understand the connection

```text
Kubernetes Pod
      |
      v
Kubernetes Service Account
      |
      v
OIDC Identity Token
      |
      v
IAM OIDC Provider
      |
      v
IAM Role Trust Policy
      |
      v
AWS Permissions
```

This is a separate identity integration from the IAM role used by the worker node.

## 12.2 List OIDC providers

```bash
aws iam list-open-id-connect-providers \
  --profile "$AWS_PROFILE"
```

Deleting an EKS cluster does not necessarily remove its IAM OIDC provider.

## 12.3 Inspect before deleting

Identify the OIDC provider associated with the deleted cluster.

Before removing it:

1. Inspect the provider URL.
2. Inspect IAM roles whose trust policies reference it.
3. Check whether another cluster or application uses it.
4. Confirm that it is exclusively associated with this lab.

Do not delete an OIDC provider simply because its URL looks related to EKS.

If another IAM role depends on it, deleting it can break that role's ability to authenticate.

Only remove it after confirming that no other workload depends on it.

---

# Part 13 — Remove the Temporary IAM Cleanup Policy

During the cleanup, we updated the existing inline policy:

```text
PDBDrainEKSDescribeCluster
```

This was done to provide the EKS permissions needed for the cleanup operations.

Once cleanup is complete, we should review and remove this temporary policy if it was created exclusively for this lab.

## 13.1 Inspect the policy

```bash
aws iam get-user-policy \
  --user-name "$IAM_USER_NAME" \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

## 13.2 Delete only if it is lab-specific

```bash
aws iam delete-user-policy \
  --user-name "$IAM_USER_NAME" \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

## 13.3 Verify

```bash
aws iam list-user-policies \
  --user-name "$IAM_USER_NAME" \
  --profile "$AWS_PROFILE"
```

Do not delete:

- Other inline policies.
- The IAM user.
- The AWS CLI profile.
- The credentials used by the profile.

Remember:

```text
AWS CLI profile
       |
       v
Local credentials and settings
       |
       v
AWS identity
```

The profile is local configuration. It is not the EKS cluster or an IAM role.

---

# Part 14 — Inspect Remaining AWS Resources

Even after deleting the EKS cluster and managed node group, other AWS resources may remain.

We must inspect them before deciding whether they can be removed.

## 14.1 Inspect EC2 instances

List instances:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Name:Tags[?Key==`Name`]|[0].Value}'
```

Look for instances belonging to the EKS lab.

**Do not terminate the Ansible EC2 instance or instances belonging to other projects.**

## 14.2 Inspect NAT Gateways

A NAT Gateway allows resources in a private subnet to initiate outbound internet connections.

NAT Gateways can continue generating charges even after the EKS cluster has been deleted.

Inspect them:

```bash
aws ec2 describe-nat-gateways \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'NatGateways[].{ID:NatGatewayId,State:State,Subnet:SubnetId}'
```

Check the associated subnet, route tables and dependent resources before considering deletion.

## 14.3 Inspect load balancers

Inspect Application and Network Load Balancers:

```bash
aws elbv2 describe-load-balancers \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Inspect Classic Load Balancers separately:

```bash
aws elb describe-load-balancers \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Only remove load balancers confirmed to belong to this lab.

## 14.4 Inspect EBS volumes

EBS volumes provide persistent block storage to EC2 instances.

Inspect them:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'Volumes[].{ID:VolumeId,State:State,Size:Size,AttachedTo:Attachments[].InstanceId}'
```

Pay particular attention to unattached volumes.

An unattached volume can continue generating storage charges.

Do not delete a volume until its ownership and data requirements have been checked.

## 14.5 Inspect network interfaces

A network interface connects an AWS resource to a VPC.

Inspect them:

```bash
aws ec2 describe-network-interfaces \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'NetworkInterfaces[].{ID:NetworkInterfaceId,Status:Status,Description:Description,Subnet:SubnetId}'
```

Check:

- Description.
- Attachment.
- Owning resource.
- Subnet.
- Security groups.

Some network interfaces are managed by AWS services and cannot be safely removed independently.

## 14.6 Inspect security groups

Security groups act as virtual firewalls for network interfaces.

Inspect them:

```bash
aws ec2 describe-security-groups \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'SecurityGroups[].{ID:GroupId,Name:GroupName,VPC:VpcId}'
```

Do not delete a security group merely because its name contains `eks`.

Check whether other network interfaces or resources still depend on it.

## 14.7 Inspect VPCs and subnets

Our original EKS lab used an existing default VPC:

```text
VPC ID: vpc-0307ce67a0df86851
CIDR:   172.31.0.0/16
```

We did not create a separate VPC exclusively for this cluster.

Inspect VPCs:

```bash
aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Inspect subnets:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

**Do not delete the VPC or its subnets as part of this cleanup.**

The VPC was an existing shared/default network. It may support other AWS resources.

Only consider deleting a network resource when its ownership, dependencies and purpose have been established.

---

# Part 15 — Final Verification

Cleanup is not complete just because the EKS cluster has disappeared.

We need to verify each layer.

## 15.1 Kubernetes

- [ ] `pdb-demo` namespace is absent.
- [ ] Other Minikube namespaces are preserved.
- [ ] Minikube cluster is preserved.

## 15.2 Amazon EKS

- [ ] `pdb-drain-workers` node group is absent.
- [ ] `pdb-drain-lab` cluster is absent.
- [ ] `pdb-drain-lab` does not appear in `list-clusters`.

## 15.3 IAM

- [ ] Node instance profile is absent.
- [ ] Cluster role is absent or explicitly recorded as still requiring cleanup.
- [ ] Node role is absent or explicitly recorded as still requiring cleanup.
- [ ] Attached and inline policies have been reviewed.
- [ ] OIDC provider has been inspected.
- [ ] Temporary cleanup policy has been reviewed and removed if lab-specific.
- [ ] No unrelated IAM resources have been deleted.

## 15.4 AWS infrastructure

- [ ] EC2 instances inspected.
- [ ] NAT Gateways inspected.
- [ ] Load balancers inspected.
- [ ] EBS volumes inspected.
- [ ] Network interfaces inspected.
- [ ] Security groups inspected.
- [ ] VPCs and subnets inspected.

## 15.5 Resources to preserve

- [ ] `eks-lab` AWS CLI profile and credentials preserved.
- [ ] Ansible EC2 instance preserved.
- [ ] Minikube environment preserved.
- [ ] Other lab infrastructure preserved.

---

# Part 16 — What We Learned

This cleanup exercise taught us that an EKS cluster is not a single resource.

It depends on multiple AWS services working together.

| Component | What it does |
|---|---|
| Amazon EKS | Provides the managed Kubernetes control plane |
| Amazon EC2 | Provides worker-node compute capacity |
| IAM | Controls AWS permissions |
| Instance profile | Connects an IAM role to an EC2 instance |
| VPC | Provides the network boundary |
| Subnets | Divide the VPC IP address range |
| Security groups | Control network traffic |
| OIDC provider | Connects Kubernetes identity with IAM authentication |
| EBS | Provides persistent block storage |
| Load balancers | Distribute network traffic |

We also learned:

1. An AWS CLI profile is not an IAM role.
2. IAM policy names do not tell us which actions are actually permitted.
3. Attached managed policies and inline policies are different.
4. An IAM role and an instance profile are separate resources.
5. Deleting an EKS cluster does not guarantee that every supporting AWS resource is removed.
6. Shared networking must not be deleted without checking dependencies.
7. A deletion request is not proof of successful deletion.
8. Every destructive operation needs a verification step.

Most importantly, infrastructure cleanup should be deliberate.

We should understand what a resource does, what depends on it and who owns it before deleting it.

**Don't just delete infrastructure. Understand what you're deleting, why you're deleting it and what will be affected.**

---

## Our Learning Approach

For every new DevOps and Cloud topic, we'll make visualization part of the learning process.

- **Architecture first:** Understand the complete picture before running commands.
- **Component connections:** See how resources communicate.
- **Before-and-after diagrams:** Understand what changes when a command runs.
- **Live observation:** Watch actual resource states change.
- **Configuration editing:** Open YAML and configuration files, understand them, edit them and apply them.
- **Explain the outcome:** Connect terminal output back to the architecture.

We'll distinguish three things in every practical exercise:

1. What we expect to happen.
2. What the system actually does.
3. Why it behaves that way.

**Don't just run infrastructure. Understand it visually.**
