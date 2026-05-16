# Execution Plan: EKS GPU Cluster Setup

## Phase 1: Cluster Infrastructure (~15 min)

### Step 1: Create EKS Cluster (eksctl)
- Generate eksctl ClusterConfig YAML with:
  - Single AZ constraint (availabilityZones)
  - Auto VPC creation (no vpc.id specified)
  - Private API endpoint
  - EKS managed addons: vpc-cni, kube-proxy, coredns, metrics-server, eks-pod-identity-agent
- Run `eksctl create cluster -f cluster-config.yaml`
- Wait for ACTIVE status

### Step 2: Create System Node Group
- Create IAM Role (EKSNodeRole) with required policies
- Get latest EKS-optimized AMI (AL2023, arm64 for Graviton)
- Create Launch Template with:
  - LVM user-data (EBS data volume → /var/lib/containerd)
  - nodeadm NodeConfig for bootstrap
- Create managed node group via eksctl (3× m8g.xlarge)
- Wait for nodes Ready

### Step 3: Install Addons
- Cluster Autoscaler (Pod Identity + RBAC + Deployment)
- AWS Load Balancer Controller (Pod Identity + Helm chart)
- Verify all pods running in kube-system

## Phase 2: GPU Node Group (~10 min)

### Step 4: Create GPU Node Group
- Create GPU security group (EFA full-mesh + NVMe)
- Get latest EKS GPU AMI from SSM (AL2023, x86_64, nvidia)
- Create Launch Template with:
  - EFA network interfaces (16 for p5en.48xlarge)
  - Local NVMe Instance Store → LVM → /data
  - Root volume 500GB, data volume 200GB
  - Spot or OnDemand pricing
- Create managed node group (4× p5en.48xlarge)
- Wait for nodes Ready

### Step 5: Install Device Plugins
- NVIDIA device plugin DaemonSet (v0.15.0)
- EFA device plugin DaemonSet (v0.5.17)
- Verify `nvidia.com/gpu` and `vpc.amazonaws.com/efa` resources advertised

## Phase 3: Validation (~2 min)

### Step 6: Validate
- All nodes Ready
- GPU resources: `kubectl get nodes -o json | jq '.items[].status.allocatable["nvidia.com/gpu"]'`
- EFA resources: `kubectl get nodes -o json | jq '.items[].status.allocatable["vpc.amazonaws.com/efa"]'`
- System pods all Running
- NVMe mount verified at /data on GPU nodes

## Estimated Total Time: ~30 minutes

## Rollback
- Each step is idempotent (re-runnable)
- GPU nodegroup can be deleted independently
- Full teardown: `eksctl delete cluster`
