# Building an Amazon EKS Cluster from Scratch — Complete Hands-on Guide

## Introduction

Creating a Kubernetes cluster in the cloud involves much more than clicking a button and waiting for it to become active.

We need to understand the AWS identity creating the infrastructure, the IAM roles used by EKS and its worker nodes, the network in which the cluster operates, how Kubernetes access is configured, and how worker nodes join the cluster.

In this guide, we'll build an Amazon Elastic Kubernetes Service (Amazon EKS) cluster and understand each part of the process.

We'll use our hands-on lab as the reference. The cluster was created to practise Kubernetes PodDisruptionBudgets (PDBs), node draining, Pod eviction, scheduling and workload recovery.

We'll use three tools:

- **AWS Management Console:** To create and configure AWS resources.
- **AWS CLI:** To inspect resources, perform operations and verify AWS configuration.
- **kubectl:** To communicate with the Kubernetes API and inspect the cluster.

The objective is not simply to create a cluster. It is to understand what AWS creates, what we configure, how the resources communicate and how to verify that everything is working.

---

# Part 1 — Understand Amazon EKS and our architecture

## 1.1 What is Amazon EKS?

Amazon Elastic Kubernetes Service (Amazon EKS) is a managed Kubernetes service provided by AWS.

Kubernetes is a container orchestration platform. It helps us deploy, manage, scale and maintain containerised applications.

For example, suppose we have an NGINX application and want to run two copies of it.

Kubernetes helps us:

- Schedule the application on available worker nodes.
- Restart containers when necessary.
- Maintain the desired number of replicas.
- Expose applications through Kubernetes Services.
- Manage application configuration.
- Perform controlled maintenance operations.

We can run Kubernetes locally using Minikube, but in a cloud environment we need infrastructure to support it.

This is where Amazon EKS comes in.

AWS manages the Kubernetes control plane, while we configure the surrounding infrastructure and provide worker capacity.

## 1.2 Understand the Kubernetes control plane

A Kubernetes cluster has two important parts.

**Control plane**

The control plane manages the cluster and maintains its desired state.

| Component | Responsibility |
|---|---|
| kube-apiserver | Provides the Kubernetes API |
| kube-scheduler | Selects suitable worker nodes for Pods |
| kube-controller-manager | Runs controllers that maintain the desired state |
| etcd | Stores Kubernetes cluster state |

In Amazon EKS, AWS operates the managed control plane. We don't manually create the control-plane EC2 instances or manage the underlying etcd infrastructure.

**Worker nodes**

Worker nodes provide the computing capacity where application Pods run.

In our lab, we used EC2 instances through an EKS managed node group.

Worker nodes run components such as:

- kubelet, which communicates with the Kubernetes API and manages Pods on the node.
- A container runtime, which runs containers.
- Networking components that allow Pods and Services to communicate.

## 1.3 Understand our architecture

Our simplified architecture looks like this:

```text
                         AWS Account
                              |
                         AWS Region
                          us-west-2
                              |
                         Amazon VPC
                              |
                     Public / Private Subnets
                              |
                     Amazon EKS Cluster
                       Managed Control Plane
                              |
                      Managed Node Group
                       pdb-drain-workers
                              |
                  -------------------------
                  |                       |
               EC2 Node 1              EC2 Node 2
                t3.small                t3.small
                  |                       |
                  -------- Kubernetes --------
                              |
                        Application Pods
                              |
                            NGINX
```

The control plane is managed by AWS. The worker nodes are EC2 instances managed through the node group.

Our `kubectl` client communicates with the EKS API endpoint. It does not connect directly to the worker nodes to create Kubernetes resources.

## 1.4 Understand the resources we need

| Resource | Why it is needed |
|---|---|
| AWS identity | Authenticates us to AWS |
| IAM policies | Define the actions our identity can perform |
| IAM group and user | Organise the identities used in our lab |
| EKS cluster role | Gives the EKS service required AWS permissions |
| Worker node role | Gives EC2 worker nodes required AWS permissions |
| VPC | Provides the network boundary |
| Subnets | Provide IP address ranges for AWS resources |
| Route tables | Determine where network traffic is sent |
| Internet and NAT gateways, where required | Provide appropriate network connectivity |
| Security groups | Control network traffic |
| EKS cluster | Provides the managed Kubernetes control plane |
| EKS access configuration | Controls which IAM identities can access Kubernetes |
| EKS add-ons | Provide important Kubernetes integrations |
| Managed node group | Manages the worker nodes |
| EC2 instances | Run Kubernetes workloads |
| kubeconfig | Provides kubectl with cluster connection information |

## 1.5 Our actual lab configuration

These are the recorded configuration values from our original EKS lab.

| Setting | Value |
|---|---|
| Cluster name | `pdb-drain-lab` |
| AWS Region | `us-west-2` |
| Kubernetes version | `1.37.4` |
| VPC | `vpc-0307ce67a0df86851` |
| VPC CIDR | `172.31.0.0/16` |
| Node group | `pdb-drain-workers` |
| Instance type | `t3.small` |
| Capacity type | On-Demand |
| Operating system | Amazon Linux 2023 |
| Architecture | x86_64 |
| Root volume | 20 GiB |
| Initial minimum nodes | 2 |
| Initial desired nodes | 2 |
| Initial maximum nodes | 2 |
| Endpoint access | Public and private |
| Service CIDR | `10.100.0.0/16` |
| Cluster logging | Disabled |
| Public endpoint CIDR | `106.222.206.250/32` |

The VPC was an existing default VPC. We did not create a separate VPC exclusively for this cluster.

**Important:** These are historical lab values. For a fresh deployment, check which Kubernetes versions and instance types are currently supported in the selected AWS Region. Do not assume that the original version remains available.

---

# Part 2 — Prepare the AWS CLI environment

Before creating resources, we need to understand which AWS account and identity our terminal is using.

This is important because the AWS CLI can be configured with multiple profiles. A command may succeed under one profile and fail under another because the identities have different permissions.

## 2.1 Understand an AWS CLI profile

An AWS CLI profile is a named configuration that tells the AWS CLI which credentials and settings to use.

For example:

```text
default
eks-lab
vpc-alb-asg-lab
```

These names represent separate local profiles. They are not AWS IAM roles.

A profile can use:

- IAM user access keys.
- Temporary credentials.
- An assumed IAM role.
- IAM Identity Center credentials.

The authentication method depends on how the profile was configured.

## 2.2 Check whether AWS CLI is installed

Open Ubuntu WSL.

Run:

```bash
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x.x Linux/... exe/x86_64
```

The exact version may differ.

If the command is not found, install and configure AWS CLI v2 using the official AWS installation instructions.

![Verify AWS CLI installation](screenshots/part-1-eks-creating/6-13-aws-cli-is-installed-and-working.png)

## 2.3 List configured profiles

Run:

```bash
aws configure list-profiles
```

This lists the profile names configured on the machine.

## 2.4 Understand where profile configuration is stored

The AWS CLI commonly uses two files:

```text
~/.aws/credentials
~/.aws/config
```

The credentials file contains credential information, while the config file contains settings such as region and output format.

Inspect the configuration without exposing secrets:

```bash
aws configure list --profile eks-lab
```

Do not publish or share access keys, secret keys, session tokens or unredacted credential files.

## 2.5 Verify the AWS identity

For our EKS setup, we used the `eks-lab` profile.

Run:

```bash
aws sts get-caller-identity --profile eks-lab
```

Example response:

```json
{
    "UserId": "EXAMPLEUSERID",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/example-user"
}
```

The account ID and ARN above are illustrative, not our actual account details.

This command tells us:

- Which AWS account is being accessed.
- Which IAM identity is being used.
- Whether the credentials are valid.

Never proceed if the account or identity is unexpected.

![Verify the AWS identity using STS](screenshots/part-1-eks-creating/2-aws-sts-get-caller-identity-profile-eks-lab.png)

## 2.6 Set the profile and region

For this lab, we'll use:

```bash
export AWS_PROFILE=eks-lab
export AWS_REGION=us-west-2
export CLUSTER_NAME=pdb-drain-lab
export NODEGROUP_NAME=pdb-drain-workers
```

Verify:

```bash
aws sts get-caller-identity
```

Check the configured region:

```bash
aws configure get region
```

The AWS CLI now uses the selected profile for commands that do not specify another profile.

**Profile reminder:** The cleanup history also references `vpc-alb-asg-lab`. That is a separate profile name. Do not assume it represents the same identity as `eks-lab`. Always verify the active identity before performing operations.

![Configure the eks-lab AWS CLI profile](screenshots/part-1-eks-creating/1-aws-configure-profile-eks-lab.png)

---

# Part 3 — Understand IAM before creating EKS

IAM stands for Identity and Access Management.

IAM controls who can access AWS resources and what actions they can perform.

EKS setup involves different identities because our own AWS identity, the EKS service and the worker nodes have different responsibilities.

Before creating roles, let's understand the IAM building blocks used in our lab.

## 3.1 Understand an IAM user

An IAM user represents an identity in an AWS account.

For our lab, we created a dedicated IAM user for command-line access.

An IAM user can have:

- Console access, if enabled.
- Programmatic access through access keys.
- Permissions attached directly.
- Permissions inherited through IAM groups.

For this walkthrough, the user creation screenshots show the option to disable console access for a CLI-only user. If you want to demonstrate both console and CLI workflows, enable console access as appropriate.

**Important:** For production environments, prefer federated access and temporary credentials rather than creating long-lived IAM user access keys.

## 3.2 Understand IAM groups

An IAM group is a collection of IAM users.

Instead of attaching identical permissions to several users individually, we can attach a policy to a group.

For example:

```text
IAM Group: eks-lab-admins
          |
          |---- IAM User A
          |
          |---- IAM User B
          |
          |---- IAM User C
```

The group can have policies attached to it.

A user receives permissions through its group membership, in addition to any permissions attached directly to the user or inherited through other applicable mechanisms.

This makes permission management easier when multiple users need similar access.

## 3.3 Understand IAM policies

An IAM policy is a JSON document that defines permissions.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "eks:DescribeCluster",
      "Resource": "*"
    }
  ]
}
```

Let's understand the important fields.

| Field | Meaning |
|---|---|
| Version | Policy language version |
| Effect | Allows or denies an action |
| Action | AWS API operation |
| Resource | Resource to which the permission applies |

Here, the policy allows the identity to describe EKS clusters.

It does not automatically allow the identity to create or delete clusters.

AWS evaluates all applicable permissions, including explicit denies, permissions boundaries and organization-level restrictions. An Allow statement alone does not guarantee access.

## 3.4 Understand an access key

An access key allows an application or command-line tool to authenticate programmatically to AWS.

An access key has two parts:

| Component | Purpose |
|---|---|
| Access key ID | Identifies the access key |
| Secret access key | Used to sign requests and authenticate |

The secret access key is shown only when the key is created. Store it securely.

Never:

- Commit access keys to GitHub.
- Paste secret keys into screenshots or blogs.
- Share them in chat or public documents.
- Store them in application source code.
- Upload your `~/.aws/credentials` file.

If a key is exposed, deactivate or delete it and replace it through an authorised process.

## 3.5 Understand MFA

Multi-factor authentication (MFA) adds another verification step when signing in.

Instead of relying only on a password, MFA requires an additional factor, such as a code generated by an authenticator application.

For our IAM user workflow, we assigned an MFA device using an authenticator application.

MFA improves account security. It does not replace IAM permissions, and it does not automatically grant access to AWS resources.

## 3.6 Understand the three identities used by EKS

| Identity | Who uses it? | Responsibility |
|---|---|---|
| AWS IAM user or other AWS identity | Us | Creates and manages AWS resources |
| EKS cluster role | EKS service | Performs required control-plane operations |
| Worker node role | EC2 worker instances | Performs required node-level AWS operations |

Do not mix up these identities.

Our AWS CLI identity creates the cluster. The EKS service assumes the cluster role. The EC2 instances use the worker node role.

---

# Part 4 — Create the IAM group, user, policy and EKS roles

In this part, we'll create the IAM resources shown in our lab screenshots.

There are two different categories of IAM configuration here:

1. The identity we use to operate AWS.
2. The service roles used by EKS and EC2.

They serve different purposes.

## 4.1 Create an IAM group

Navigate to:

**AWS Console → IAM → User groups → Create group**

Create the group:

```text
eks-lab-admins
```

The group will hold the permissions required by our lab identity.

Why use a group?

Suppose three people need similar permissions. Instead of attaching the same policy to each user individually, we can attach the policy to the group and add the users to it.

The group itself does not log in to AWS. IAM users become members of the group.

![Create the IAM group](screenshots/part-1-eks-creating/iam/1-iam-groups/1-1-create-user-group-iam-global.png)

After creating the group, verify that it appears in the IAM user groups list.

![IAM group created](screenshots/part-1-eks-creating/iam/1-iam-groups/1-2-created-user-group-iam-global.png)

## 4.2 Create an IAM user

Navigate to:

**AWS Console → IAM → Users → Create user**

Create a dedicated user for the lab.

Choose the username according to your naming convention. Do not assume the name of a user from another AWS account.

For the CLI-only workflow, disable console access.

If you want to demonstrate both console and CLI access, enable console access and configure it securely.

Review the user details and create the user.

![Choose IAM user creation options](screenshots/part-1-eks-creating/iam/2-iam-users/1-1-create-user-iam-global-disable-console-access.png)

![Alternative user setup with console access](screenshots/part-1-eks-creating/iam/2-iam-users/1-2-create-user-iam-global-if-you-want-to-demonstrate-both-console-and-cli-workflows,-enable-console-access.png)

![Review IAM user details](screenshots/part-1-eks-creating/iam/2-iam-users/1-3-create-user-iam-global.png)

![Complete IAM user creation](screenshots/part-1-eks-creating/iam/2-iam-users/1-4-create-user-iam-global.png)

![IAM user created](screenshots/part-1-eks-creating/iam/2-iam-users/1-5-created-user-iam-global.png)

## 4.3 Add the IAM user to the group

Open the newly created IAM user.

Navigate to its group membership settings and add it to:

```text
eks-lab-admins
```

Verify that the user appears as a member of the group.

The user can now receive permissions through the policies attached to the group.

![Select the IAM user for group membership](screenshots/part-1-eks-creating/iam/2-iam-users/1-6-select-the-user-to-the-group.png)

![Add the IAM user to groups](screenshots/part-1-eks-creating/iam/2-iam-users/1-7-add-user-to-groups.png)

![Verify group membership](screenshots/part-1-eks-creating/iam/2-iam-users/1-8-added-user-to-groups.png)

## 4.4 Create an access key for CLI access

An IAM user needs programmatic credentials if we are going to use it with AWS CLI access keys.

Open the IAM user.

Navigate to:

**Security credentials → Access keys → Create access key**

Select the use case:

```text
Command Line Interface (CLI)
```

Add an appropriate description tag.

Create the access key.

AWS displays:

- Access key ID.
- Secret access key.

Save both securely.

The secret access key cannot be retrieved again after leaving the creation screen. If it is lost, create a replacement key and deactivate the old one when appropriate.

![Create the access key](screenshots/part-1-eks-creating/iam/2-iam-users/1-9-create-the-access-key.png)

![Select CLI as the access key use case](screenshots/part-1-eks-creating/iam/2-iam-users/1-10-create-the-access-key-select-command-line-interface-(cli).png)

![Add an access key description](screenshots/part-1-eks-creating/iam/2-iam-users/1-10-create-the-access-key-description-tag.png)

![Save the access key ID and secret access key securely](screenshots/part-1-eks-creating/iam/2-iam-users/1-10-create-the-access-key-save-the-access-key-id-and-secret-access-key-securely.png)

## 4.5 Configure MFA for the IAM user

Open the IAM user's security credentials.

Choose **Assign MFA device**.

Select an authenticator application.

Follow the console instructions:

1. Enter a device name.
2. Open your authenticator application.
3. Scan the QR code.
4. Enter the verification codes requested by AWS.
5. Complete the MFA assignment.

MFA adds another layer of protection to the IAM user.

![Start MFA assignment](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-assign-mfa.png)

![Select an authenticator application](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-assign-mfa-select-authenticator-app.png)

![Scan the MFA QR code](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-assign-mfa-show-the-qr-code.png)

![Enter the MFA passcode](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-assign-mfa-passcode.png)

![Verify the authenticator device](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-1-assign-mfa-authenticator.png)

![Complete MFA passcode verification](screenshots/part-1-eks-creating/iam/2-iam-users/1-11-1-assign-mfa-passcode.png)

![MFA assignment completed](screenshots/part-1-eks-creating/iam/2-iam-users/1-12-mfa-done-via-passcode.png)

![Verify MFA with authenticator application](screenshots/part-1-eks-creating/iam/2-iam-users/1-12-mfa-done-via-passcode-and-authenticator-app.png)

## 4.6 Create a custom IAM policy for the lab

Now we need to define what our lab identity is allowed to do.

Navigate to:

**IAM → Policies → Create policy**

Choose the JSON editor.

Create a policy containing the permissions required for the intended lab operations.

In our screenshots, the custom policy is named:

```text
eks-lab-admin-policy
```

The exact policy JSON must match the permissions you intend to grant. Do not copy a broad policy from another lab without understanding its actions and resources.

For example, a policy statement that allows:

```json
{
  "Effect": "Allow",
  "Action": "eks:DescribeCluster",
  "Resource": "*"
}
```

only allows the identity to describe EKS clusters. It does not grant full EKS administration.

For a complete cluster-creation workflow, the identity may need permissions across EKS, EC2 networking, IAM role inspection and passing roles, and other related AWS services.

The permissions should be reviewed against the actual operations being performed.

![Create the custom IAM policy](screenshots/part-1-eks-creating/iam/3-iam-policy/1-create-the-custom-iam-policy.png)

![Review the eks-lab-admin-policy](screenshots/part-1-eks-creating/iam/3-iam-policy/2-eks-lab-admin-policy.png)

![Review and create the policy](screenshots/part-1-eks-creating/iam/3-iam-policy/3-policy-review-create-policy-iam-global.png)

![Verify the policy was created](screenshots/part-1-eks-creating/iam/3-iam-policy/4-created-policies-iam-global.png)

## 4.7 Attach the custom policy to the IAM group

Open:

**IAM → User groups → eks-lab-admins**

Choose the permissions section and attach:

```text
eks-lab-admin-policy
```

The user receives the group's permissions through its group membership.

Verify that the policy appears under the group's attached permissions.

![Open the IAM group permissions](screenshots/part-1-eks-creating/iam/3-iam-policy/5-attach-policies-to-eks-lab-admins-iam-group.png)

![Select the custom EKS lab policy](screenshots/part-1-eks-creating/iam/3-iam-policy/6-search-for-eks-lab-admin-policy-select-it-and-attach-it.png)

![Verify the policy attached to the group](screenshots/part-1-eks-creating/iam/3-iam-policy/7-policies-attached-to-the-user-group.png)

## 4.8 Understand the difference between IAM permissions and iam:PassRole

There is an important detail when creating an EKS cluster.

Our AWS identity may have permission to create an EKS cluster, but EKS also needs to use an IAM role.

The identity creating the cluster must have permission to pass the intended role to the AWS service. This is controlled through:

```text
iam:PassRole
```

Think of it this way:

- `eks:CreateCluster` allows the identity to request cluster creation.
- `iam:PassRole` allows the identity to pass a specified IAM role to the service.
- The role's trust policy determines which service can assume that role.

These are different permissions and serve different purposes.

Do not solve an `iam:PassRole` error by granting unrestricted access to every IAM role.

## 4.9 Create the EKS cluster IAM role

Navigate to:

**IAM → Roles → Create role**

Choose:

- Trusted entity type: AWS service.
- Service or use case: EKS.
- Use case: EKS Cluster, where available.

Create the role:

```text
pdb-drain-lab-cluster-role
```

The role's trust relationship must allow the EKS service to assume it.

The standard EKS service principal is:

```text
eks.amazonaws.com
```

An illustrative trust relationship:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "eks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Use the EKS console's recommended role creation flow rather than manually replacing a generated trust policy without understanding it.

![Navigate to IAM roles and create a role](screenshots/part-1-eks-creating/5-iam-to-roles-to-create-role.png)

![Choose the EKS cluster role](screenshots/part-1-eks-creating/6-1-eks-cluster-role.png)

![Create the cluster role](screenshots/part-1-eks-creating/6-2-create-role-iam.png)

![Review the cluster role](screenshots/part-1-eks-creating/6-3-create-role-iam.png)

![Cluster role created](screenshots/part-1-eks-creating/6-4-pdb-drain-lab-cluster-role-created.png)

## 4.10 Attach the cluster role permissions

Our original cluster role had these policies attached:

```text
AmazonEKSClusterPolicy
AmazonEKSBlockStoragePolicyV2
AmazonEKSNetworkingPolicy
AmazonEKSComputePolicy
AmazonEKSLoadBalancingPolicy
```

The exact permissions required depend on the EKS configuration and AWS features being used.

Check the current EKS documentation and the role requirements presented by the console.

Do not assume that every listed policy is universally required for every cluster.

## 4.11 Create the worker node IAM role

Navigate to:

**IAM → Roles → Create role**

Choose:

- Trusted entity type: AWS service.
- Service: EC2.

Create:

```text
pdb-drain-lab-node-role
```

The role's trust relationship must allow EC2 to assume it.

The standard EC2 service principal is:

```text
ec2.amazonaws.com
```

An illustrative trust relationship:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

![Start worker node IAM role creation](screenshots/part-1-eks-creating/6-5-worker-node-iam-role.png)

## 4.12 Attach worker node permissions

Our original node role had:

```text
AmazonEKS_CNI_Policy
AmazonEKSWorkerNodePolicy
AmazonEC2ContainerRegistryPullOnly
```

These policies support worker node operations.

The VPC CNI policy is particularly important when the CNI is using IAM permissions through the node role. If the CNI is configured with a separate IAM role for its service account, the permissions arrangement may differ.

![Attach the worker node policies](screenshots/part-1-eks-creating/6-6-attach-these-two-policies-along-with-amazoneks_cni_policy.png)

![Review the worker node policies](screenshots/part-1-eks-creating/6-6-attach-these-two-policies.png)

![Attach the Amazon EKS CNI policy](screenshots/part-1-eks-creating/6-6-attaching-amazoneks_cni_policy.png)

![Verify the third policy](screenshots/part-1-eks-creating/6-7-attached-3rd-policy.png)

![Review the worker node role](screenshots/part-1-eks-creating/6-7-review-for-pdb-drain-lab-node-role.png)

## 4.13 Verify both IAM roles

Before creating the cluster, verify that both roles exist.

```bash
aws iam get-role \
  --role-name pdb-drain-lab-cluster-role
```

```bash
aws iam get-role \
  --role-name pdb-drain-lab-node-role
```

List attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-cluster-role
```

```bash
aws iam list-attached-role-policies \
  --role-name pdb-drain-lab-node-role
```

Verify:

- Role name.
- Trusted entity.
- Attached permissions.
- Role ARN.

The role ARN will be needed during EKS configuration.

![Verify both IAM roles before cluster creation](screenshots/part-1-eks-creating/6-8-both-iam-roles-before-moving-on-to-the-eks-cluster-setup.png)

![Verify that the CLI profile can see both roles](screenshots/part-1-eks-creating/6-9-cli-profile-can-see-both-roles.png)

![Verify attached role permissions](screenshots/part-1-eks-creating/6-10-verify-the-attached-permissions.png)

---

# Part 5 — Understand the EKS networking prerequisites

EKS needs a network to connect its control plane, worker nodes and Kubernetes workloads.

Our cluster used an existing default VPC.

Let's understand the networking components before selecting subnets.

## 5.1 What is a VPC?

A Virtual Private Cloud (VPC) is a logically isolated network in AWS.

Think of it as the main network boundary for our AWS resources.

A VPC defines an IP address range and contains resources such as:

- Subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Network interfaces.
- Security groups.

Our original VPC:

```text
VPC ID: vpc-0307ce67a0df86851
CIDR:   172.31.0.0/16
```

## 5.2 What is a subnet?

A subnet is a smaller IP address range within a VPC.

For example, if a VPC has:

```text
172.31.0.0/16
```

It can contain multiple smaller subnets.

Each subnet belongs to one Availability Zone.

An Availability Zone is an isolated location within an AWS Region.

Using multiple Availability Zones helps provide availability and resilience.

EKS requires suitable subnet networking across Availability Zones.

## 5.3 Public and private subnets

A public subnet typically has a route to an Internet Gateway.

A private subnet generally does not provide direct inbound internet access through an Internet Gateway.

A private subnet may use a NAT Gateway for outbound internet connectivity.

For EKS, the control plane needs suitable subnet placement, and worker nodes need appropriate connectivity to the EKS API endpoint and other required AWS services.

The subnet's route table and security configuration matter. A subnet name alone does not tell us whether it is suitable.

## 5.4 What is an Internet Gateway?

An Internet Gateway (IGW) provides connectivity between a VPC and the internet when routing and security rules permit it.

A public subnet generally has a route similar to:

```text
Destination       Target
0.0.0.0/0         igw-xxxxxxxx
```

This route directs internet-bound IPv4 traffic to the Internet Gateway.

## 5.5 What is a NAT Gateway?

A NAT Gateway allows resources in a private subnet to initiate outbound IPv4 connections without allowing unsolicited inbound internet connections.

For example, a worker node in a private subnet may need to download a container image.

It may use a NAT Gateway or suitable VPC endpoints, depending on the architecture.

NAT Gateways have ongoing costs. Do not create one without understanding the requirement.

## 5.6 What are route tables?

A route table controls where network traffic is sent.

Each subnet is associated with a route table, either explicitly or through the VPC's main route table.

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --region "$AWS_REGION" \
  --query 'RouteTables[].{ID:RouteTableId,VPC:VpcId,Routes:Routes}'
```

Look for:

- Local VPC routes.
- Internet Gateway routes.
- NAT Gateway routes.
- Associations with the intended subnets.

## 5.7 Inspect VPCs

Run:

```bash
aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --query 'Vpcs[].{VpcId:VpcId,CIDR:CidrBlock,State:State,IsDefault:IsDefault}'
```

Identify the intended VPC.

For our historical lab, the VPC ID was:

```text
vpc-0307ce67a0df86851
```

## 5.8 Inspect subnets

Run:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --query 'Subnets[].{SubnetId:SubnetId,VpcId:VpcId,AZ:AvailabilityZone,CIDR:CidrBlock,AvailableIPs:AvailableIpAddressCount,PublicIP:MapPublicIpOnLaunch}'
```

Check:

- VPC ID.
- Availability Zone.
- CIDR range.
- Available IP addresses.
- Public IP assignment setting.

A subnet does not become public merely because `MapPublicIpOnLaunch` is true. Its routing must also be checked.

## 5.9 Inspect security groups

Security groups act as virtual firewalls for network interfaces.

They control permitted inbound and outbound traffic.

List security groups:

```bash
aws ec2 describe-security-groups \
  --region "$AWS_REGION" \
  --query 'SecurityGroups[].{ID:GroupId,Name:GroupName,VPC:VpcId,Inbound:IpPermissions,Outbound:IpPermissionsEgress}'
```

For EKS, security group configuration must permit the necessary communication between the control plane and worker nodes.

Do not open all ports to the internet as a troubleshooting shortcut.

## 5.10 Record the network information

Before creating the cluster, record:

- VPC ID.
- VPC CIDR.
- Subnet IDs.
- Availability Zones.
- Route table associations.
- Internet Gateway and NAT Gateway relationships.
- Security groups.
- Available subnet IP addresses.

Our original cluster used an existing default VPC with subnets across several Availability Zones in `us-west-2`.

We must verify the exact subnet IDs from the account before selecting them. They should not be guessed or copied from another AWS account.

Before proceeding, verify the VPC and subnet information in the AWS environment.

![Verify the existing VPC and subnets](screenshots/part-1-eks-creating/6-11-verify-your-existing-vpc-and-subnets.png)

![Check Availability Zones and t3.small availability](screenshots/part-1-eks-creating/6-12-need-at-least-two-availability-zones-offering-t3.small.png)

Check which EKS Kubernetes versions are available in the selected Region.

![Check available EKS Kubernetes versions](screenshots/part-1-eks-creating/6-14-aws-confirms-these-available-eks-kubernetes-versions-in-us-west-2.png)

---

# Part 6 — Create the Amazon EKS cluster

Now that we understand the identities and network prerequisites, we can create the cluster.

We used the AWS Management Console for this part.

## 6.1 Open Amazon EKS

1. Sign in to the AWS Management Console.
2. Select the correct AWS account.
3. Select the Region `us-west-2`.
4. Search for **Elastic Kubernetes Service**.
5. Open Amazon EKS.
6. Navigate to Clusters.
7. Select **Create cluster**.

Before proceeding, verify the account and Region again.

![Open Amazon EKS and create a cluster](screenshots/part-1-eks-creating/eks/1-aws-console-to-amazon-elastic-kubernetes-service-to-clusters-to-create-cluster.png)

## 6.2 Configure cluster details

Enter the cluster name:

```text
pdb-drain-lab
```

Choose a Kubernetes version that is currently supported in the Region.

Our original cluster used:

```text
1.37.4
```

If that exact version is not offered for a new deployment, select an available supported version and record the difference.

Select the cluster IAM role:

```text
pdb-drain-lab-cluster-role
```

The role must already exist and must have the appropriate trust relationship and permissions.

![Configure EKS cluster details](screenshots/part-1-eks-creating/eks/2-configure-cluster-elastic-kubernetes-service.png)

## 6.3 Configure cluster access

EKS access configuration determines how IAM identities authenticate to the Kubernetes API.

Depending on the console workflow and cluster version, the available authentication modes can include:

- EKS API.
- EKS API and ConfigMap.
- ConfigMap.

For a new cluster, prefer the EKS access entry mechanism where appropriate.

Choose an authentication mode that supports the intended access configuration.

Do not confuse AWS IAM permissions with Kubernetes permissions.

An IAM identity may be able to describe an EKS cluster through AWS APIs without having permission to create Kubernetes Deployments.

We'll configure and verify Kubernetes access separately.

## 6.4 Configure the Kubernetes API endpoint

Our original cluster had both public and private endpoint access enabled.

**Public endpoint**

Allows clients to reach the Kubernetes API endpoint over the internet, subject to configured CIDR restrictions and authentication.

**Private endpoint**

Allows clients with suitable network connectivity inside the VPC to reach the private API endpoint.

For our original lab, the public access CIDR was:

```text
106.222.206.250/32
```

This is an example of a single IPv4 address expressed as a CIDR range.

For a fresh deployment, obtain the current public IP address of the machine that will access the cluster.

Do not copy the historical IP if your public IP has changed.

Restrict public endpoint access to trusted addresses. Avoid `0.0.0.0/0` unless there is a deliberate, temporary and properly controlled reason.

![Find the public IP from Ubuntu WSL](screenshots/part-1-eks-creating/eks/3-1-find-public-ip-from-your-ubuntu-wsl-terminal.png)

## 6.5 Configure networking

Select the intended VPC.

Our original VPC was:

```text
vpc-0307ce67a0df86851
```

Select suitable subnets belonging to that VPC.

Verify that:

- The subnets are in the intended Availability Zones.
- There are sufficient available IP addresses.
- The subnet routing is appropriate.
- The necessary security group communication is allowed.

Do not select every subnet automatically without understanding its routing and dependencies.

![Configure EKS cluster networking](screenshots/part-1-eks-creating/eks/3-2-create-network-eks-cluster-elastic-kubernetes-service.png)

## 6.6 Understand the Kubernetes service CIDR

Our original cluster used:

```text
10.100.0.0/16
```

The Kubernetes service CIDR is the IP range used for Kubernetes Service virtual IP addresses.

For example, a ClusterIP Service receives an address from the service network.

This network must not overlap with the VPC network or other networks that need to communicate with the cluster.

The service CIDR is an important design decision because changing it after cluster creation is not a simple routine operation.

## 6.7 Configure cluster logging

Our original cluster had cluster logging disabled.

EKS supports control-plane log types such as:

- API server.
- Audit.
- Authenticator.
- Controller manager.
- Scheduler.

Enabling these logs sends selected control-plane logs to CloudWatch Logs.

Logging is useful when troubleshooting authentication, API activity and control-plane behaviour.

However, CloudWatch Logs can generate charges.

For a learning lab, choose logging deliberately and understand the cost.

![Configure EKS observability](screenshots/part-1-eks-creating/eks/4-create-observability-eks-cluster-elastic-kubernetes-service.png)

## 6.8 Configure add-ons

Review the add-ons offered during cluster creation.

Our lab used four add-ons, which we'll verify separately after cluster creation.

![Review the EKS add-on selection](screenshots/part-1-eks-creating/eks/5-create-add-ons-eks-cluster-elastic-kubernetes-service.png)

![Configure selected EKS add-ons](screenshots/part-1-eks-creating/eks/6-configure-selected-add-ons-eks-cluster-elastic-kubernetes-service.png)

## 6.9 Review and create

Before selecting Create, review:

- Cluster name.
- Kubernetes version.
- Cluster IAM role.
- Authentication mode.
- Endpoint access.
- Public access CIDRs.
- VPC.
- Subnets.
- Security groups.
- Service CIDR.
- Logging.
- Encryption.

Select **Create**.

AWS now provisions the managed control plane.

The cluster may initially show:

```text
CREATING
```

Wait until the status becomes:

```text
ACTIVE
```

Creating the control plane does not automatically mean the worker nodes have been created.

We will create the managed node group separately.

![Review the EKS cluster configuration](screenshots/part-1-eks-creating/eks/7-review-eks-cluster.png)

![EKS cluster creation started](screenshots/part-1-eks-creating/eks/8-creating-elastic-kubernetes-service-cluster.png)

![EKS cluster created](screenshots/part-1-eks-creating/eks/9-created-elastic-kubernetes-service-cluster.png)

---

# Part 7 — Verify the EKS cluster

Once the cluster is active, verify it through AWS CLI.

## 7.1 Describe the cluster

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.{Name:name,Status:status,Version:version,Endpoint:endpoint,PlatformVersion:platformVersion}'
```

The cluster should report:

```text
Status: ACTIVE
```

The version and endpoint should match the cluster configuration.

![Verify the current cluster status](screenshots/part-1-eks-creating/7-1-clusters-current-status.png)

## 7.2 Inspect cluster networking

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig'
```

Review:

- VPC ID.
- Subnet IDs.
- Security group IDs.
- Public endpoint setting.
- Private endpoint setting.
- Public access CIDRs.

## 7.3 Understand the cluster ARN

The cluster has an Amazon Resource Name (ARN).

An ARN uniquely identifies an AWS resource.

The cluster ARN has a structure similar to:

```text
arn:aws:eks:us-west-2:ACCOUNT_ID:cluster/pdb-drain-lab
```

The account ID above is a placeholder.

Retrieve the actual ARN:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.arn' \
  --output text
```

---

# Part 8 — Configure EKS access for our IAM identity

Creating an EKS cluster does not automatically grant every AWS IAM identity Kubernetes administrator access.

We need to understand three separate permission layers.

## 8.1 AWS permissions versus Kubernetes permissions

Suppose an IAM identity can execute:

```bash
aws eks describe-cluster --name pdb-drain-lab
```

That proves it can describe the EKS resource using the AWS API.

It does not necessarily prove that the identity can execute:

```bash
kubectl get pods -A
```

These are different authorization paths.

| Permission type | Controls |
|---|---|
| AWS IAM permissions | Access to AWS APIs and resources |
| EKS authentication | Recognition of an IAM identity by the cluster |
| Kubernetes authorization | Which Kubernetes operations the identity can perform |

## 8.2 Understand EKS access entries

An EKS access entry associates an IAM principal with an EKS cluster.

The principal may be an IAM user or role.

For a cluster using EKS access entries, we can create an access entry for the IAM identity that needs Kubernetes access.

Inspect existing entries:

```bash
aws eks list-access-entries \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

If the intended identity is missing, an authorised AWS identity can create an entry.

Example for an IAM user:

```bash
aws eks create-access-entry \
  --cluster-name "$CLUSTER_NAME" \
  --principal-arn arn:aws:iam::ACCOUNT_ID:user/YOUR_IAM_USER \
  --type STANDARD \
  --region "$AWS_REGION"
```

Replace `ACCOUNT_ID` and `YOUR_IAM_USER` with the actual values.

If the entry already exists, inspect it instead of creating a duplicate.

![Create an EKS access entry](screenshots/part-1-eks-creating/eks/10-create-an-eks-access-entry.png)

## 8.3 Associate an EKS access policy

An access entry alone does not necessarily grant the desired Kubernetes permissions.

We can associate an EKS access policy.

For example, an administrator access policy may be used for a dedicated lab administrator when full cluster administration is genuinely required.

Example:

```bash
aws eks associate-access-policy \
  --cluster-name "$CLUSTER_NAME" \
  --principal-arn arn:aws:iam::ACCOUNT_ID:user/YOUR_IAM_USER \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region "$AWS_REGION"
```

Replace the account ID and principal with the actual values.

This is an example, not a recommendation to grant cluster-admin permissions to every user.

For production, use the least privileges needed.

![Grant cluster administrator access](screenshots/part-1-eks-creating/eks/11-grant-cluster-administrator-access.png)

## 8.4 Verify the access policy

```bash
aws eks list-associated-access-policies \
  --cluster-name "$CLUSTER_NAME" \
  --principal-arn arn:aws:iam::ACCOUNT_ID:user/YOUR_IAM_USER \
  --region "$AWS_REGION"
```

Inspect the returned policy and access scope.

If the cluster uses a different authentication mode, the access procedure may differ. Check the cluster authentication configuration before changing it.

![Verify the access policy association](screenshots/part-1-eks-creating/eks/12-check-the-access-policy-association.png)

---

# Part 9 — Understand and configure EKS add-ons

An EKS cluster needs supporting components for networking, DNS and other functions.

EKS add-ons provide AWS-managed ways to install and manage supported Kubernetes components.

Our lab verified four add-ons.

## 9.1 Amazon VPC CNI

The Amazon VPC CNI plugin provides networking for Kubernetes Pods using AWS VPC networking.

It helps assign IP addresses to Pods and supports communication within the VPC.

Without a functioning Pod networking implementation, application Pods cannot operate correctly.

## 9.2 CoreDNS

CoreDNS provides DNS-based service discovery inside Kubernetes.

For example, when one application needs to communicate with a Kubernetes Service by its name, cluster DNS helps resolve that name.

## 9.3 kube-proxy

kube-proxy implements Kubernetes Service networking rules on worker nodes.

It helps direct network traffic to the appropriate Pods.

## 9.4 EBS CSI driver

The Amazon Elastic Block Store Container Storage Interface (EBS CSI) driver enables Kubernetes to provision and manage Amazon EBS volumes for persistent storage.

It is useful when applications need persistent block storage.

The driver may need an IAM role or service-account permissions depending on its installation and configuration.

## 9.5 List installed add-ons

Do not assume that every cluster has the same add-ons installed.

List the add-ons:

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Describe a specific add-on:

```bash
aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name ADDON_NAME \
  --region "$AWS_REGION"
```

Replace `ADDON_NAME` with a name returned by the list command.

Check the add-on status.

For an operational add-on, the expected status is generally:

```text
ACTIVE
```

![Verify all four EKS add-ons](screenshots/part-1-eks-creating/7-2-verify-all-four-add-ons.png)

## 9.6 Inspect add-ons through kubectl

Once Kubernetes access is working:

```bash
kubectl get pods -n kube-system -o wide
```

You can also inspect:

```bash
kubectl get deployments -n kube-system
```

```bash
kubectl get daemonsets -n kube-system
```

Not every add-on appears as a Deployment. For example, networking and node-level components may run as DaemonSets.

![Verify EKS worker nodes](screenshots/part-1-eks-creating/eks/13-two-eks-worker-nodes-with-ready-status.png)

![Verify Kubernetes system components](screenshots/part-1-eks-creating/eks/14-verify-system-components.png)

![Check add-on status through AWS](screenshots/part-1-eks-creating/eks/15-check-the-add-on-status-directly-through-aws.png)

![Verify node role policies through AWS CLI](screenshots/part-1-eks-creating/7-3-aws-iam-list-attached-role-3-policies-role-name-pdb-drain-lab-node-role.png)

---

# Part 10 — Create the EKS managed node group

Our EKS control plane is active, but we still need worker nodes.

A managed node group is an EKS feature that manages a group of EC2 worker instances.

AWS helps manage the EC2 instances, scaling configuration and integration with the EKS cluster.

## 10.1 Open the cluster

In the AWS Console:

1. Open Amazon EKS.
2. Select Clusters.
3. Open `pdb-drain-lab`.
4. Navigate to the Compute tab.
5. Select **Add node group**.

## 10.2 Configure the node group name

Enter:

```text
pdb-drain-workers
```

This is the node group name from our original lab.

## 10.3 Select the node IAM role

Choose:

```text
pdb-drain-lab-node-role
```

The role must have the EC2 trust relationship and the required worker node permissions.

Do not select the cluster IAM role here.

## 10.4 Select the AMI and operating system

Our original node group used:

```text
Amazon Linux 2023
Architecture: x86_64
```

The AMI is the machine image used to launch EC2 instances.

It contains the operating system and required components for the worker nodes.

Use an EKS-supported AMI and verify compatibility with the Kubernetes version.

## 10.5 Select the instance type

Our original instance type was:

```text
t3.small
```

An instance type determines the CPU, memory and other hardware resources available to a worker node.

The `t3.small` instance has 2 vCPUs and 2 GiB of memory.

This is a relatively small instance suitable for a modest learning lab, but remember that the operating system and Kubernetes components also consume resources.

Choose a larger instance if the workload requires more memory or CPU.

## 10.6 Select capacity type

Our original capacity type was:

```text
On-Demand
```

On-Demand instances are billed according to their usage without requiring a long-term commitment.

Other purchasing options may be available, such as Spot capacity, depending on the workload and availability requirements.

For this beginner lab, On-Demand keeps the capacity configuration straightforward.

## 10.7 Configure disk size

Our original worker nodes used a 20 GiB root volume.

The root volume stores the operating system and node-level data.

Check the console's storage configuration and choose an appropriate volume size.

Remember that EBS volumes can generate charges independently of the cluster control plane.

## 10.8 Select the subnets

Select suitable subnets in the VPC.

Verify that the selected subnets:

- Belong to the intended VPC.
- Have adequate available IP addresses.
- Have appropriate routing.
- Allow the required worker-node communication.

The worker nodes do not have to use every subnet selected for the EKS control plane.

Choose the intended subnets based on the network design.

## 10.9 Configure scaling

Our original node group used:

| Setting | Initial value |
|---|---:|
| Minimum size | 2 |
| Desired size | 2 |
| Maximum size | 2 |

Understand the difference:

**Minimum size:** The lowest number of nodes the node group's scaling configuration allows.

**Desired size:** The number of nodes the node group aims to maintain.

**Maximum size:** The upper limit for the node group's scaling configuration.

Because all three values were 2, our lab initially started with two worker nodes and did not have room for scaling above two through this configuration.

We later changed the scaling configuration during cleanup. That is a separate operation and is covered in the cleanup guide.

## 10.10 Configure node group updates

Review the update and repair settings offered by the console.

These settings influence how AWS handles node group updates and node health.

For a beginner lab, retain the appropriate defaults unless you understand the consequences of changing them.

## 10.11 Review and create

Before creating the node group, verify:

- Node group name.
- Node IAM role.
- AMI type.
- Kubernetes compatibility.
- Instance type.
- Capacity type.
- Root volume.
- Subnets.
- Scaling values.

Select **Create**.

The node group initially enters a provisioning state.

AWS creates the EC2 instances and configures them to join the EKS cluster.

Wait until the node group becomes:

```text
ACTIVE
```

![Configure the managed node group](screenshots/part-1-eks-creating/eks/create-eks-managed-node-group/1-set-the-configuration.png)

![Create the managed node group](screenshots/part-1-eks-creating/eks/create-eks-managed-node-group/2-create-the-managed-node-group.png)

![Check node group status](screenshots/part-1-eks-creating/eks/create-eks-managed-node-group/3-check-node-group-status.png)

![Wait for node group creation](screenshots/part-1-eks-creating/eks/create-eks-managed-node-group/4-wait-for-node-group-creation.png)

![Verify Kubernetes worker nodes](screenshots/part-1-eks-creating/eks/create-eks-managed-node-group/5-verify-kubernetes-worker-nodes.png)

---

# Part 11 — Verify the managed node group and EC2 instances

We should verify the node group through AWS CLI.

## 11.1 List node groups

```bash
aws eks list-nodegroups \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Expected node group:

```text
pdb-drain-workers
```

## 11.2 Describe the node group

```bash
aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --query 'nodegroup.{Status:status,InstanceTypes:instanceTypes,CapacityType:capacityType,Scaling:scalingConfig,Subnets:subnets,AMI:amiType,DiskSize:diskSize}'
```

Check the returned values against the configuration we selected.

The expected status is:

```text
ACTIVE
```

## 11.3 Understand the EC2 instances

A managed node group provisions EC2 instances.

These instances become Kubernetes worker nodes.

List EC2 instances:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --query 'Reservations[].Instances[].{Instance:InstanceId,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone,PrivateIP:PrivateIpAddress}'
```

Identify the two instances associated with our node group.

Do not assume every EC2 instance in the account belongs to this cluster.

---

# Part 12 — Configure kubectl to connect to EKS

Now we need to connect our local terminal to the EKS Kubernetes API.

We use `kubectl` for this.

## 12.1 What is kubeconfig?

kubeconfig is a configuration file used by kubectl.

It contains information about:

- Kubernetes clusters.
- User authentication configuration.
- Contexts.
- The default namespace, where configured.

A context connects a cluster, user and optional namespace.

Our local kubeconfig is normally stored at:

```text
~/.kube/config
```

This file may already contain Minikube or other Kubernetes contexts.

Updating kubeconfig for EKS should not require deleting existing contexts.

## 12.2 Check kubectl

Run:

```bash
kubectl version --client
```

This checks the kubectl client version.

Use a kubectl version compatible with the EKS Kubernetes version. Kubernetes clients should generally be within the supported version-skew range of the API server.

## 12.3 Update kubeconfig

Run:

```bash
aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name "$CLUSTER_NAME"
```

The AWS CLI retrieves the cluster connection information and updates the kubeconfig file.

Example output:

```text
Added new context arn:aws:eks:us-west-2:ACCOUNT_ID:cluster/pdb-drain-lab to /home/user/.kube/config
```

The account ID and path are illustrative.

## 12.4 Inspect the current context

Run:

```bash
kubectl config current-context
```

The context should identify the EKS cluster.

## 12.5 List available contexts

```bash
kubectl config get-contexts
```

You may see:

- Minikube.
- EKS.
- Other Kubernetes clusters.

This is important because the same kubectl command can affect different clusters depending on the active context.

## 12.6 Switch to the EKS context

If needed, use the context returned by the previous command:

```bash
kubectl config use-context CONTEXT_NAME
```

Replace `CONTEXT_NAME` with the exact EKS context.

Verify:

```bash
kubectl config current-context
```

Never assume that kubectl is connected to EKS just because the command exists.

---

# Part 13 — Verify Kubernetes access and worker nodes

We now have the cluster, node group and kubeconfig.

Let's verify everything from Kubernetes.

## 13.1 Check API access

Run:

```bash
kubectl cluster-info
```

This displays the Kubernetes control-plane endpoint information.

## 13.2 List nodes

Run:

```bash
kubectl get nodes
```

Expected result: two worker nodes.

Their status should eventually become:

```text
Ready
```

The exact node names will be generated by AWS and may differ.

## 13.3 Inspect node details

```bash
kubectl get nodes -o wide
```

This displays additional information, including:

- Internal IP.
- External IP, where available.
- Operating system.
- Kernel version.
- Container runtime.

## 13.4 Describe a worker node

```bash
kubectl describe node NODE_NAME
```

Replace `NODE_NAME` with an actual node name.

Inspect:

- Conditions.
- Capacity.
- Allocatable resources.
- Labels.
- Taints.
- Allocated resources.
- Events.

This helps us understand whether the node is healthy and schedulable.

## 13.5 Inspect system Pods

Run:

```bash
kubectl get pods -n kube-system -o wide
```

Look for the system components running in the cluster.

Some examples include:

- CoreDNS.
- kube-proxy.
- Amazon VPC CNI components.

Their exact names and deployment forms depend on the installed add-ons.

Check whether the Pods are healthy.

## 13.6 Inspect namespaces

```bash
kubectl get namespaces
```

The cluster should contain the standard Kubernetes namespaces, including:

```text
default
kube-node-lease
kube-public
kube-system
```

Additional namespaces may exist depending on the installed components.

## 13.7 Check cluster resource capacity

Run:

```bash
kubectl describe nodes
```

Look at the Capacity and Allocatable sections.

Capacity is the total resource capacity reported by the node.

Allocatable is the amount Kubernetes makes available for Pods after reserving resources for node-level operation.

This distinction is important when scheduling applications on small worker nodes.

---

# Part 14 — Perform a simple application verification

Before using the cluster for our PDB lab, let's test whether Kubernetes can schedule a basic application.

We'll deploy NGINX.

This is a simple validation workload, not the full PDB experiment.

## 14.1 Create a namespace

```bash
kubectl create namespace eks-smoke-test
```

A namespace provides a logical boundary for Kubernetes resources.

## 14.2 Create an NGINX Deployment

```bash
kubectl create deployment nginx-test \
  --image=nginx:1.27-alpine \
  --replicas=2 \
  -n eks-smoke-test
```

This asks Kubernetes to maintain two NGINX Pods.

## 14.3 Verify the Deployment

```bash
kubectl get deployments -n eks-smoke-test
```

Check the Pods:

```bash
kubectl get pods -n eks-smoke-test -o wide
```

Wait until both Pods are Ready.

## 14.4 Inspect the application

```bash
kubectl describe deployment nginx-test \
  -n eks-smoke-test
```

Review:

- Desired replicas.
- Available replicas.
- Image.
- Events.

## 14.5 Clean up the smoke test

We don't need this temporary namespace for the later PDB experiment.

Delete it:

```bash
kubectl delete namespace eks-smoke-test
```

Verify:

```bash
kubectl get namespace eks-smoke-test
```

Expected result:

```text
Error from server (NotFound): namespaces "eks-smoke-test" not found
```

This confirms that the temporary test resources have been removed.

**Note:** The screenshot filenames currently available do not clearly identify separate screenshots for the kubeconfig commands and NGINX smoke-test workflow. The commands remain part of the guide, but don't add a screenshot reference unless you have the corresponding image.

---

# Part 15 — Troubleshooting common EKS setup problems

Creating an EKS cluster involves several AWS services. A failure in one layer can affect the entire setup.

Instead of repeating commands blindly, identify which layer is failing.

## 15.1 AWS CLI returns AccessDenied

Example:

```text
AccessDenied
```

Possible causes:

- Wrong AWS profile.
- Missing IAM permission.
- Explicit deny in an IAM policy.
- Missing permission boundary allowance.
- Service control policy restriction.
- Missing `iam:PassRole` permission.

First check:

```bash
aws sts get-caller-identity
```

Then inspect the actual policy documents attached to the identity.

Do not assume a policy name tells you which actions it allows.

## 15.2 EKS cluster remains in CREATING

Check:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Inspect the status and any returned health issues.

Also verify:

- Cluster IAM role.
- Role trust relationship.
- Subnet configuration.
- Security group configuration.
- IAM permissions.

## 15.3 Node group fails to become ACTIVE

Check:

```bash
aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION"
```

Inspect the health issues.

Possible areas to investigate:

- Worker node IAM role.
- EC2 capacity availability.
- Subnet IP availability.
- Security group communication.
- AMI compatibility.
- Node bootstrap and API endpoint connectivity.

## 15.4 kubectl returns Unauthorized

Check:

```bash
aws sts get-caller-identity
```

Verify that the active AWS identity is the one associated with the cluster's access configuration.

Inspect:

```bash
aws eks list-access-entries \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Check whether the identity has the necessary access policy or Kubernetes permissions.

## 15.5 kubectl cannot reach the API endpoint

Check:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig'
```

Inspect:

- Public endpoint access.
- Private endpoint access.
- Public access CIDRs.
- Client network connectivity.
- DNS resolution.
- Security group rules.

If public access is restricted to a specific IP address, verify that the client's current public IP matches the configured range.

## 15.6 Worker nodes remain NotReady

Run:

```bash
kubectl describe nodes
```

Inspect the node conditions and events.

Then check:

```bash
kubectl get pods -n kube-system -o wide
```

Pay particular attention to networking components and node-level system Pods.

Also inspect the node group health information using AWS CLI.

---

# Part 16 — Understand EKS costs before leaving the cluster running

An EKS cluster is not free simply because we are using it for learning.

Different AWS resources have different billing mechanisms.

| Resource | Cost consideration |
|---|---|
| EKS control plane | Cluster-hour charge, depending on cluster support tier |
| EC2 worker nodes | Instance running time |
| EBS volumes | Provisioned storage |
| NAT Gateway | Gateway running time and data processing |
| Load balancers | Hourly and usage-related charges |
| Public IPv4 addresses | Applicable public IPv4 charges |
| CloudWatch Logs | Ingestion and storage |
| Data transfer | Charges may apply depending on traffic |

For a learning lab:

- Check the EKS cluster pricing before creation.
- Select an appropriate worker instance type.
- Avoid leaving unnecessary EC2 instances running.
- Check whether a NAT Gateway is needed.
- Inspect EBS volumes after deleting workloads.
- Monitor CloudWatch usage.
- Review the AWS Billing console and Cost Explorer.

A particularly important point: deleting the EKS cluster does not guarantee that every supporting resource has been deleted.

We will cover the actual cleanup process in Guide 3.

---

# Part 17 — Final verification checklist

Before considering our EKS infrastructure ready, verify each layer.

## AWS identity and IAM

- [ ] Correct AWS account selected.
- [ ] Correct AWS CLI profile selected.
- [ ] AWS CLI identity verified.
- [ ] IAM group created.
- [ ] IAM user created.
- [ ] IAM user added to the intended group.
- [ ] Access key created and stored securely, if using access keys.
- [ ] MFA configured where applicable.
- [ ] Custom IAM policy reviewed.
- [ ] Custom policy attached to the intended group.
- [ ] EKS cluster role created and verified.
- [ ] Worker node role created and verified.
- [ ] Trust relationships verified.
- [ ] Required policies attached.
- [ ] `iam:PassRole` requirements understood.

## Networking

- [ ] Intended VPC identified.
- [ ] Subnets belong to the correct VPC.
- [ ] Availability Zones checked.
- [ ] Available IP addresses checked.
- [ ] Route tables inspected.
- [ ] Security groups inspected.
- [ ] Public/private routing understood.

## EKS cluster

- [ ] Cluster created.
- [ ] Cluster status is ACTIVE.
- [ ] Kubernetes version verified.
- [ ] Endpoint access verified.
- [ ] Service CIDR verified.
- [ ] Cluster IAM role verified.

## Access and add-ons

- [ ] EKS access entry verified.
- [ ] Required access policy associated.
- [ ] kubeconfig updated.
- [ ] kubectl context verified.
- [ ] EKS add-ons listed.
- [ ] Add-on health checked.

## Managed node group

- [ ] Node group created.
- [ ] Node group status ACTIVE.
- [ ] Correct node IAM role selected.
- [ ] Correct instance type selected.
- [ ] Scaling configuration verified.
- [ ] Two EC2 worker nodes provisioned.

## Kubernetes

- [ ] `kubectl cluster-info` succeeds.
- [ ] Two nodes appear in `kubectl get nodes`.
- [ ] Both nodes become Ready.
- [ ] System Pods are healthy.
- [ ] Temporary NGINX smoke test succeeds.
- [ ] Smoke-test namespace removed.

---

# Part 18 — What we have built and what comes next

We started with an AWS account and an understanding of the infrastructure required for EKS.

We then worked through the different layers:

1. AWS identity and IAM permissions.
2. IAM groups, users, access keys and MFA.
3. EKS and worker node IAM roles.
4. VPC and subnet networking.
5. EKS control-plane creation.
6. Kubernetes API access.
7. EKS add-ons.
8. Managed EC2 worker nodes.
9. kubeconfig and kubectl.
10. Kubernetes verification.

The important lesson is that an EKS cluster is not a single AWS resource.

It is a collection of connected services and configurations.

EKS provides the managed Kubernetes control plane. IAM controls access. VPC networking connects the infrastructure. Managed node groups provide worker capacity. Add-ons provide important integrations. kubectl allows us to interact with Kubernetes.

Once all these layers work together, we have a functioning Kubernetes environment in AWS.

## Our next step: Kubernetes PDB and Node Drain Lab

Now that the EKS infrastructure is ready, we can move to our second guide.

In that guide, we'll use the cluster to deploy an NGINX application with two replicas and explore:

- Kubernetes Deployments.
- PodDisruptionBudgets.
- `minAvailable` and `maxUnavailable`.
- Node cordon and drain.
- Pod eviction.
- Pod anti-affinity.
- Scheduling failures.
- Node recovery and workload restoration.

The objective will be to understand what happens to an application when a worker node is taken out of service for maintenance.

**Guide 1 builds the infrastructure. Guide 2 experiments with Kubernetes behaviour. Guide 3 cleans up the infrastructure safely.**