# Cleaning Up an Amazon EKS Cluster and Its AWS Resources

## PDB and Node Drain Lab — Cleanup Guide

## 1. Introduction

Creating an Amazon EKS cluster is only one part of working with Kubernetes on AWS. Once a lab is complete, we also need to understand how to clean up the AWS resources created for it.

Deleting an EKS cluster does not automatically delete every supporting resource. IAM roles, instance profiles, networking resources, storage volumes and load balancers may need separate inspection.

In this guide, we'll clean up the infrastructure used for our **Kubernetes PodDisruptionBudget (PDB) and Node Drain lab**.

We'll use the actual resources and commands from this lab. We'll also record the issues encountered during cleanup instead of pretending every operation succeeded.

Our approach is simple:

**Inspect → Delete → Verify**

Never delete a resource just because its name looks related to the lab.

---

## 2. Understand the Lab Architecture

Our lab used Amazon EKS to run Kubernetes worker nodes and an NGINX application.

The simplified architecture was:

```text
AWS Account
    |
    +---- Region: us-west-2
              |
              +---- EKS Cluster
              |       |
              |       +---- Managed Node Group
              |                 |
              |                 +---- EC2 Worker Nodes
              |                           |
              |                           +---- Kubernetes Pods
              |
              +---- IAM
              |       |
              |       +---- Cluster IAM Role
              |       |
              |       +---- Node IAM Role
              |                 |
              |                 +---- Instance Profile
              |
              +---- VPC and Networking
```

The important components were:

| Resource | Name |
|---|---|
| EKS cluster | `pdb-drain-lab` |
| Region | `us-west-2` |
| Managed node group | `pdb-drain-workers` |
| Kubernetes namespace | `pdb-demo` |
| Cluster IAM role | `pdb-drain-lab-cluster-role` |
| Node IAM role | `pdb-drain-lab-node-role` |
| Node instance profile | `pdb-drain-lab-node-role` |
| VPC | `vpc-0307ce67a0df86851` |
| VPC CIDR | `172.31.0.0/16` |

The Kubernetes lab covered:

- PodDisruptionBudgets
- Node cordon and drain
- Pod eviction
- Pod anti-affinity
- Replacement Pod scheduling
- Application recovery

---

## 3. Protect Resources Belonging to Other Projects

We are cleaning up only the PDB lab.

Do not delete or modify:

- The `eks-lab` AWS CLI profile or its credentials.
- The Ansible EC2 instance.
- The Minikube environment.
- Other AWS projects and their resources.
- The existing shared/default VPC and its networking resources.

The VPC used by this lab was an existing VPC, not a dedicated VPC created exclusively for this exercise.

**Do not delete the VPC, its subnets or shared networking resources as part of this cleanup.**

---

## 4. Prepare the AWS CLI

### 4.1 Select the profile and Region

Run:

```bash
export AWS_PROFILE=eks-lab
export AWS_REGION=us-west-2
export CLUSTER_NAME=pdb-drain-lab
export NODEGROUP_NAME=pdb-drain-workers
```

These variables make the commands easier to reuse.

### 4.2 Check configured profiles

```bash
aws configure list-profiles
```

Confirm that `eks-lab` is present.

The profile `vpc-alb-asg-lab` also appeared in the recorded profile list. Do not assume it has been deleted.

### 4.3 Confirm the AWS identity

```bash
aws sts get-caller-identity \
  --profile "$AWS_PROFILE"
```

The identity used during this cleanup was:

```text
Account: 430986758686
IAM user: eks-lab-user
```

Always check the account before running destructive commands.

---

## 5. Check the Kubernetes Resources

The Kubernetes namespace used by our application was:

```text
pdb-demo
```

A namespace contains Kubernetes objects such as Deployments, Pods and PodDisruptionBudgets.

### 5.1 Check the Kubernetes context

```bash
kubectl config get-contexts
```

This machine has multiple Kubernetes contexts, including Minikube and EKS.

Do not accidentally run a cleanup command against Minikube.

### 5.2 Check the namespace

If the EKS cluster still exists and is reachable, select its exact context and run:

```bash
kubectl get all -n pdb-demo
kubectl get pdb -n pdb-demo
```

### 5.3 Delete the namespace if it still exists

Only if the correct EKS context is active and the namespace still exists:

```bash
kubectl delete namespace pdb-demo
```

Verify:

```bash
kubectl get namespace pdb-demo
```

If Kubernetes reports `NotFound`, the namespace is absent.

**Cleanup note:** The current EKS cluster has already been deleted. We cannot use that deleted cluster to inspect or delete Kubernetes resources now. The namespace's final deletion status should be recorded from the earlier cleanup evidence, not inferred from Minikube output.

---

## 6. Verify the EKS Cluster and Node Group

The managed node group should be deleted before the EKS cluster.

### 6.1 Check the node group

```bash
aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

The recorded result was:

```text
ResourceNotFoundException
```

This confirms that the managed node group was no longer found.

### 6.2 Check the cluster

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

The recorded result was:

```text
ResourceNotFoundException
```

### 6.3 List remaining clusters

```bash
aws eks list-clusters \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

The actual result was:

```json
{
    "clusters": []
}
```

**Status: EKS cluster deletion verified.**

There is no need to run `delete-cluster` or `delete-nodegroup` again.

---

## 7. Understand the IAM Resources

Deleting an EKS cluster does not automatically mean its IAM resources have disappeared.

Our lab used two IAM roles.

### Cluster role

```text
pdb-drain-lab-cluster-role
```

This role was assumed by the Amazon EKS service.

### Node role

```text
pdb-drain-lab-node-role
```

This role was assumed by EC2 worker nodes.

The node role was also associated with an instance profile of the same name.

An instance profile is the container through which an EC2 instance receives an IAM role.

```text
EC2 Worker
    |
    v
Instance Profile
    |
    v
Node IAM Role
    |
    v
Attached IAM Policies
```

The role and instance profile are separate IAM resources. They must be checked separately.

---

## 8. Inspect the Node Instance Profile

### 8.1 Check whether the profile exists

```bash
aws iam get-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Our actual result showed:

```text
Instance profile: pdb-drain-lab-node-role
Role inside it:   pdb-drain-lab-node-role
```

**Status: Instance profile still exists.**

Do not mark it as deleted.

### 8.2 Check EC2 instances using this profile

We checked all enabled AWS Regions using the exact instance profile ARN:

```text
arn:aws:iam::430986758686:instance-profile/pdb-drain-lab-node-role
```

The command used was:

```bash
for REGION in $(aws ec2 describe-regions \
  --profile "$AWS_PROFILE" \
  --query 'Regions[].RegionName' \
  --output text); do

  echo "Checking region: $REGION"

  aws ec2 describe-instances \
    --region "$REGION" \
    --profile "$AWS_PROFILE" \
    --query "Reservations[].Instances[?IamInstanceProfile.Arn=='arn:aws:iam::430986758686:instance-profile/pdb-drain-lab-node-role'].{Instance:InstanceId,State:State.Name,Name:Tags[?Key=='Name']|[0].Value}" \
    --output table

done
```

No matching EC2 instances were displayed in the recorded output.

This is evidence that no matching instance was found in the checked Regions. It does not prove that the instance profile is unused by every possible AWS service.

### 8.3 Check the instance profile's role association

```bash
aws iam list-instance-profiles-for-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

This command returned `AccessDenied`.

We therefore still need to verify the role-to-profile association using an authorized IAM inspection method.

### 8.4 Remove and delete the profile

Only after confirming that it is no longer needed and checking its associations:

Remove the role from the profile:

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Then delete the instance profile:

```bash
aws iam delete-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Verify:

```bash
aws iam get-instance-profile \
  --instance-profile-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Expected after successful deletion:

```text
NoSuchEntity
```

Do not run the removal or deletion commands until the association and dependencies have been verified.

---

## 9. Inspect the IAM Roles and Their Policies

### 9.1 Check the cluster role

```bash
aws iam get-role \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

The role exists.

Its trust relationship allows:

```text
eks.amazonaws.com
```

### 9.2 Check the node role

```bash
aws iam get-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

The role exists.

Its trust relationship allows:

```text
ec2.amazonaws.com
```

### 9.3 List attached policies on the cluster role

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

The actual recorded result showed:

```text
AmazonEKSClusterPolicy
```

### 9.4 List attached policies on the node role

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

The actual recorded result showed:

```text
AmazonEKS_CNI_Policy
AmazonEKSWorkerNodePolicy
AmazonEC2ContainerRegistryPullOnly
```

These are AWS-managed policies attached to our lab roles.

Detaching one from a role does not delete the AWS-managed policy from AWS.

### 9.5 Inspect inline policies

Managed policies and inline policies are different.

An inline policy is embedded directly in an IAM user, group or role.

Try:

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Both commands returned `AccessDenied` for `eks-lab-user`.

Therefore, the inline policies attached to these roles have not yet been verified.

Do not assume that no inline policies exist.

### 9.6 What permissions were missing?

The CLI reported that the current IAM user was not authorized for:

```text
iam:ListRolePolicies
iam:ListInstanceProfilesForRole
```

These are inspection permissions.

The corresponding policy-reading operation is:

```text
iam:GetRolePolicy
```

We also attempted to inspect the policies attached to the IAM user and its group memberships. Those commands returned `AccessDenied` for:

```text
iam:ListAttachedUserPolicies
iam:ListUserPolicies
iam:ListGroupsForUser
```

This means the current CLI identity does not have unrestricted IAM inspection access, even though it belongs to the AWS account owner.

**Important:** Having access to an AWS account does not automatically mean every IAM user in that account has permission to perform every IAM action.

We should inspect the current identity's permissions before changing them. We do not need to grant broad AdministratorAccess just to complete this cleanup.

---

## 10. Inspect and Remove IAM Role Policies

This section should be completed only after the necessary inspection permissions are available.

### 10.1 Inspect inline policies

For each role:

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

```bash
aws iam list-role-policies \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

If a policy is listed, inspect its complete document:

```bash
aws iam get-role-policy \
  --role-name ROLE_NAME \
  --policy-name POLICY_NAME \
  --profile "$AWS_PROFILE"
```

Replace `ROLE_NAME` and `POLICY_NAME` with the actual returned values.

### 10.2 Detach managed policies

Only detach policies that are actually attached and whose role is confirmed to be exclusive to this lab.

Cluster role:

```bash
aws iam detach-role-policy \
  --role-name pdb-drain-lab-cluster-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy \
  --profile "$AWS_PROFILE"
```

Node role:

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

If an inline policy exists and is confirmed to be lab-specific, it must also be removed before deleting the role:

```bash
aws iam delete-role-policy \
  --role-name ROLE_NAME \
  --policy-name POLICY_NAME \
  --profile "$AWS_PROFILE"
```

### 10.3 Verify managed policies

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

Continue only when all remaining dependencies have been reviewed.

---

## 11. Delete the IAM Roles

Do not delete an IAM role while it still has attached policies, inline policies or instance profile associations.

Once all dependencies have been checked and removed, delete the cluster role:

```bash
aws iam delete-role \
  --role-name pdb-drain-lab-cluster-role \
  --profile "$AWS_PROFILE"
```

Then delete the node role:

```bash
aws iam delete-role \
  --role-name pdb-drain-lab-node-role \
  --profile "$AWS_PROFILE"
```

Verify each role:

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

Expected after deletion:

```text
NoSuchEntity
```

Do not mark a role as deleted until this verification succeeds.

---

## 12. Inspect the OIDC Provider

An OIDC identity provider can allow Kubernetes service accounts to assume IAM roles.

List the IAM OIDC providers:

```bash
aws iam list-open-id-connect-providers \
  --profile "$AWS_PROFILE"
```

The actual result was:

```json
{
    "OpenIDConnectProviderList": []
}
```

**Status: No IAM OIDC providers were listed in the account.**

There is no OIDC provider to delete based on this result.

---

## 13. Review the Temporary IAM Cleanup Policy

During the lab, an inline IAM policy named:

```text
PDBDrainEKSDescribeCluster
```

was used for EKS-related operations.

Before removing it, identify the IAM user to which it was attached.

Do not assume the IAM user name from an old README or another AWS project.

The current CLI identity is:

```text
eks-lab-user
```

However, we have not yet verified which inline policies are attached to this user because the relevant inspection command returned `AccessDenied`.

Once authorized, inspect the policy:

```bash
aws iam get-user-policy \
  --user-name eks-lab-user \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

If it exists and is confirmed to be exclusive to this lab, remove it:

```bash
aws iam delete-user-policy \
  --user-name eks-lab-user \
  --policy-name PDBDrainEKSDescribeCluster \
  --profile "$AWS_PROFILE"
```

Do not delete the IAM user, its credentials or the local AWS CLI profile.

---

## 14. Inspect Remaining AWS Infrastructure

Deleting an EKS cluster does not guarantee that every related AWS resource has disappeared.

Inspect the following resources in `us-west-2`.

### 14.1 EC2 instances

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Name:Tags[?Key==`Name`]|[0].Value}'
```

Preserve the Ansible EC2 instance and instances belonging to other projects.

### 14.2 NAT Gateways

```bash
aws ec2 describe-nat-gateways \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'NatGateways[].{ID:NatGatewayId,State:State,Subnet:SubnetId}'
```

NAT Gateways can generate charges even after an EKS cluster is deleted.

Do not delete one without checking its dependencies.

### 14.3 Load balancers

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

Remove only confirmed lab-specific load balancers.

### 14.4 EBS volumes

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'Volumes[].{ID:VolumeId,State:State,Size:Size,AttachedTo:Attachments[].InstanceId}'
```

Check unattached volumes carefully before deleting them.

### 14.5 Network interfaces

```bash
aws ec2 describe-network-interfaces \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'NetworkInterfaces[].{ID:NetworkInterfaceId,Status:Status,Description:Description,Subnet:SubnetId}'
```

Some interfaces are managed by AWS services. Do not attempt to remove them without checking their owner and dependencies.

### 14.6 Security groups

```bash
aws ec2 describe-security-groups \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE" \
  --query 'SecurityGroups[].{ID:GroupId,Name:GroupName,VPC:VpcId}'
```

Check which network interfaces and resources use a security group before considering deletion.

### 14.7 VPCs and subnets

```bash
aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --profile "$AWS_PROFILE"
```

Our lab used an existing VPC:

```text
vpc-0307ce67a0df86851
```

Preserve this VPC and its shared networking resources.

---

## 15. Actual Cleanup Status

This table records what the commands have actually confirmed.

| Resource | Latest verified status |
|---|---|
| EKS cluster `pdb-drain-lab` | Deleted |
| Managed node group `pdb-drain-workers` | Not found |
| Node instance profile | Still exists |
| Cluster IAM role | Still exists |
| Node IAM role | Still exists |
| Cluster role attached policies | `AmazonEKSClusterPolicy` listed |
| Node role attached policies | Three AWS-managed policies listed |
| Inline role policies | Not verified — AccessDenied |
| Instance profile role associations | Not verified — AccessDenied |
| OIDC providers | None listed |
| EC2 instances using node profile | No matching instances found in checked Regions |
| IAM user attached policies | Not verified — AccessDenied |
| IAM user inline policies | Not verified — AccessDenied |
| IAM user group membership | Not verified — AccessDenied |
| VPC and networking | Preserve; further inspection required |

This is an important distinction: a resource being absent from one service's output does not prove that all related resources are absent.

---

## 16. Final Cleanup Checklist

### Kubernetes and EKS

- [x] EKS cluster deletion verified.
- [x] Managed node group no longer found.
- [ ] Confirm earlier `pdb-demo` namespace deletion evidence.
- [ ] Preserve Minikube.

### IAM

- [ ] Remove node role from instance profile after verifying its associations.
- [ ] Delete node instance profile.
- [ ] Inspect inline policies on both roles.
- [ ] Confirm attached policies are detached.
- [ ] Delete cluster IAM role.
- [ ] Delete node IAM role.
- [ ] Inspect the temporary user policy.
- [x] Check OIDC providers; none were listed.

### Other AWS resources

- [x] Check EC2 instances using the node instance profile across enabled Regions; no matching instances were found.
- [ ] Inspect NAT Gateways.
- [ ] Inspect load balancers.
- [ ] Inspect EBS volumes.
- [ ] Inspect network interfaces.
- [ ] Inspect security groups.
- [ ] Preserve the shared VPC and subnets.

### Resources to preserve

- [x] Keep the `eks-lab` AWS CLI profile.
- [ ] Preserve the Ansible EC2 instance.
- [ ] Preserve Minikube.
- [ ] Preserve other project resources.

---

## 17. What We Learned

This lab taught us that EKS cleanup involves more than deleting a Kubernetes cluster.

We learned:

1. EKS clusters and managed node groups are separate resources.
2. IAM roles and instance profiles are separate resources.
3. Attached managed policies and inline policies are different.
4. AWS CLI profiles are local configuration, not AWS infrastructure.
5. IAM permissions are action-specific.
6. Deleting an EKS cluster does not automatically remove all supporting resources.
7. Shared networking must be protected.
8. A deletion request is not proof of successful deletion.
9. Every destructive operation needs a verification step.

**The most important lesson: understand a resource and its dependencies before deleting it.**

Inspect first. Delete only what belongs to the lab. Verify afterwards.
