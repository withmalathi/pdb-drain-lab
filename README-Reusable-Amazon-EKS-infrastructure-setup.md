
# Building an Amazon EKS Cluster from Scratch: A Complete Hands-on AWS Guide

This repository documents a hands-on journey of building and working with an Amazon Elastic Kubernetes Service (Amazon EKS) cluster on AWS.

The objective is to understand not just how to create an EKS cluster, but also why each infrastructure component is required, how the components work together, and how to verify that the cluster is functioning correctly.

The guide is written from actual implementation experience, with AWS Console configurations, AWS CLI commands, Kubernetes commands, explanations, troubleshooting steps and verification results.

## Project Structure

This repository is organised into two parts.

### Part 1 — Amazon EKS Infrastructure Setup

Build the Kubernetes infrastructure on AWS from the beginning.

Topics covered:

- Local environment and prerequisites
- AWS CLI installation and named profiles
- IAM user, group and permissions
- IAM roles for the EKS control plane and worker nodes
- VPC and subnet selection
- Amazon EKS cluster creation
- EKS add-ons
- Managed node group creation
- EKS authentication and cluster access
- Connecting kubectl to EKS
- Cluster health and resource verification
- Troubleshooting and infrastructure cleanup

This section focuses on reusable EKS infrastructure concepts. It does not depend on any particular Kubernetes application or experiment.

### Part 2 — Kubernetes Experiments

Use the EKS infrastructure to explore Kubernetes workloads and node maintenance.

Topics include:

- NGINX application deployment
- Kubernetes configuration and manifests
- Pod Disruption Budgets
- Node draining and workload availability
- Application behaviour during node maintenance

Each experiment will include the objective, configuration, commands, expected behaviour and verification.

---

## Part 1 — Building the Amazon EKS Infrastructure

## 1. Understanding the Architecture

Amazon EKS is a managed Kubernetes service provided by AWS.

A Kubernetes cluster consists of two major parts:

1. **Control plane:** Manages the Kubernetes cluster. It handles API requests, scheduling and cluster state.
2. **Worker nodes:** Run the application Pods and Kubernetes workloads.

AWS manages the EKS control plane. In this project, we use an Amazon EKS managed node group to provision and manage the worker nodes.

### Infrastructure Used in This Project

| Component | Configuration |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Kubernetes service | Amazon EKS |
| AWS region | us-west-2 (Oregon) |
| Cluster name | pdb-drain-lab |
| Kubernetes version | 1.37 |
| Node group | pdb-drain-workers |
| Node instance type | t3.small |
| Number of worker nodes | 2 |
| Capacity type | On-Demand |
| Node operating system | Amazon Linux 2023 |
| Container runtime | containerd |
| VPC | Existing default VPC |
| IP address family | IPv4 |

### EKS Add-ons

The following EKS add-ons were installed:

| Add-on | Version |
|---|---|
| Amazon VPC CNI | v1.23.3-eksbuild.2 |
| CoreDNS | v1.14.7-eksbuild.42 |
| kube-proxy | v1.37.0-eksbuild.45 |
| Metrics Server | v0.9.2-eksbuild.1 |

All four add-ons were verified with the status `ACTIVE`.

---

## 2. Local Environment

The infrastructure was created and accessed from Ubuntu running under Windows Subsystem for Linux (WSL2).

| Component | Environment |
|---|---|
| Operating system | Ubuntu 24.04 |
| Environment | WSL2 |
| AWS CLI | 2.35.3 |
| Kubernetes client | kubectl |
| Shell | Bash |

The AWS CLI version was verified using:

```bash
aws --version
```

To check the Kubernetes client version:

```bash
kubectl version --client
```

To check the Docker version:

```bash
docker --version
```

**Note:** These commands help verify the local tools before connecting to AWS. The AWS CLI version above is the version recorded during this project setup.


---

## 3. AWS CLI Configuration

### 3.1 Why use an AWS CLI named profile?

The AWS CLI allows us to communicate with AWS services from the terminal.

For example, instead of opening the AWS Console every time we want to check an EKS cluster, we can use commands such as:

```bash
aws eks describe-cluster
```

AWS CLI profiles allow us to maintain separate configurations for different AWS accounts or IAM identities.

For this project, we created a named profile called `eks-lab`.

This keeps the project configuration separate from the default AWS CLI profile.

### 3.2 Configure the AWS CLI profile

Run:

```bash
aws configure --profile eks-lab
```

The AWS CLI prompts for:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format

For this project, the region is:

```text
us-west-2
```

The output format can be set to:

```text
json
```

**Security note:** Never commit AWS access keys or secret access keys to GitHub. They are credentials and must remain private.

### 3.3 List configured AWS profiles

To see the available named profiles:

```bash
aws configure list-profiles
```

The project uses:

```text
eks-lab
```

### 3.4 Verify the AWS CLI identity

Before creating AWS resources, verify which IAM identity the CLI is using.

```bash
aws sts get-caller-identity --profile eks-lab
```

This command calls AWS Security Token Service (STS) and returns details about the identity associated with the supplied credentials.

The response includes:

- `UserId`: Unique identifier of the IAM identity.
- `Account`: AWS account ID.
- `Arn`: Amazon Resource Name identifying the IAM user or role.

For this project, the verified identity was the IAM user `eks-lab-user`.

**Why is this verification important?**

Imagine having access to two AWS accounts. If you accidentally use the wrong profile, you might create resources in the wrong account and incur unexpected costs.

Checking the identity before running infrastructure commands helps prevent this mistake.

### 3.5 Set project environment variables

To avoid repeatedly typing the profile, region and cluster names, we used shell environment variables.

```bash
export AWS_PROFILE=eks-lab
export AWS_REGION=us-west-2
export CLUSTER_NAME=pdb-drain-lab
export NODEGROUP_NAME=pdb-drain-workers
```

Verify the values:

```bash
echo "$AWS_PROFILE"
echo "$AWS_REGION"
echo "$CLUSTER_NAME"
echo "$NODEGROUP_NAME"
```

Expected output:

```text
eks-lab
us-west-2
pdb-drain-lab
pdb-drain-workers
```

These variables are available in the current terminal session. They are not automatically permanent across new terminal sessions.
