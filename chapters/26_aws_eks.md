<!--
COPILOT TASK: KNOWLEDGE EXTRACTION

ROLE:
You are a senior software engineer and technical author.

GOAL:
Convert the transcript below into a highly detailed technical tutorial chapter in english.

RULES:
- Do NOT summarize
- Extract ALL concepts, definitions, explanations, and reasoning
- Expand informal or spoken explanations into formal technical writing
- Make implicit assumptions explicit
- Preserve full technical depth
- Convert it to english

STRUCTURE (MANDATORY):

## <Chapter Title>

### 1. Concept Overview
- What problem this solves
- Why this concept exists

### 2. Core Theory
- Definitions
- Internal mechanics
- How it works step-by-step

### 3. Practical Examples
- Real-world usage scenarios
- Pseudo-code or examples if implied

### 4. Trade-offs & Pitfalls
- Performance implications
- Scalability limits
- Common mistakes

### 5. Mental Models
- Analogies
- How to reason about this concept

### 6. Key Takeaways

OUTPUT:
Production-quality Markdown documentation
-->

## AWS EKS - Elastic Kubernetes Service for Enterprise Container Orchestration

### 1. Concept Overview

#### What Problem This Solves

AWS EKS (Elastic Kubernetes Service) addresses several critical challenges in enterprise container orchestration:

1. **Kubernetes Control Plane Management**: Running Kubernetes manually requires managing master nodes, etcd databases, API servers, and ensuring high availability—complex and error-prone.

2. **Integration with AWS Services**: Native Kubernetes doesn't integrate seamlessly with AWS services like IAM, VPC, EBS, EFS, and Load Balancers.

3. **Security and Compliance**: Ensuring Kubernetes clusters meet security standards (patching, encryption, access control) requires significant expertise and ongoing maintenance.

4. **Operational Complexity**: Managing Kubernetes infrastructure (upgrades, scaling, monitoring, disaster recovery) is resource-intensive and requires specialized knowledge.

5. **Multi-AZ High Availability**: Implementing production-grade Kubernetes HA across multiple availability zones is complex.

6. **Enterprise Scale**: Running large-scale Kubernetes deployments with thousands of nodes and pods requires robust infrastructure and automation.

7. **Vendor Lock-In with ECS**: While ECS is AWS-specific, Kubernetes provides portability across cloud providers and on-premises.

#### Why This Concept Exists

EKS exists to provide:

- **Managed Kubernetes Control Plane**: AWS operates, maintains, and scales the Kubernetes control plane
- **AWS Integration**: Native integration with AWS services (IAM, VPC, EBS, EFS, ALB/NLB, CloudWatch)
- **Security and Compliance**: Automated patching, encryption at rest/transit, compliance certifications (PCI-DSS, HIPAA, SOC)
- **High Availability**: Multi-AZ control plane with automatic failover
- **Reduced Operational Burden**: Focus on applications instead of infrastructure
- **Kubernetes Ecosystem**: Access to the entire Kubernetes ecosystem (Helm, Operators, CNCF tools)
- **Hybrid and Multi-Cloud**: Run Kubernetes workloads on AWS, on-premises (EKS Anywhere), or other clouds

### 2. Core Theory

#### What is Kubernetes?

Before understanding EKS, we must understand Kubernetes.

**Kubernetes** (K8s) is an open-source container orchestration platform that:

1. **Schedules Containers**: Decides which node should run which container
2. **Manages Lifecycle**: Starts, stops, restarts containers automatically
3. **Scales Applications**: Automatically increases/decreases replicas based on load
4. **Load Balancing**: Distributes traffic across container replicas
5. **Self-Healing**: Detects and replaces failed containers
6. **Service Discovery**: Enables containers to find and communicate with each other
7. **Configuration Management**: Manages secrets and configuration
8. **Rolling Updates**: Deploy new versions without downtime

**Key Kubernetes Concepts:**

- **Cluster**: A set of machines (nodes) running containerized applications
- **Node**: A machine (physical or virtual) that runs containers
- **Pod**: Smallest deployable unit; contains one or more containers
- **Deployment**: Describes desired state for Pods (replicas, image, etc.)
- **Service**: Stable endpoint for accessing Pods (load balancing)
- **Namespace**: Virtual cluster for isolation

#### What is AWS EKS?

**AWS EKS** is a managed Kubernetes service where:

1. **AWS Manages Control Plane**:
   - API Server (kube-apiserver)
   - Scheduler (kube-scheduler)
   - Controller Manager (kube-controller-manager)
   - etcd (distributed key-value store for cluster state)

2. **You Manage Worker Nodes** (with options):
   - **Managed Node Groups**: AWS manages EC2 instances
   - **Fargate**: Serverless compute (AWS manages everything)
   - **Self-Managed Nodes**: You manage EC2 instances directly

#### Kubernetes Architecture

```
Kubernetes Cluster
│
├── Control Plane (Master Nodes) - MANAGED BY AWS IN EKS
│   ├── API Server
│   │   └── Entry point for all operations (kubectl, applications)
│   │
│   ├── Scheduler
│   │   └── Assigns Pods to Nodes based on resource requirements
│   │
│   ├── Controller Manager
│   │   └── Maintains desired state (replicas, health checks)
│   │
│   └── etcd
│       └── Stores all cluster data (configuration, state)
│
└── Worker Nodes - YOU MANAGE (or use Fargate)
    ├── Node 1
    │   ├── kubelet (manages Pods on this node)
    │   ├── kube-proxy (networking)
    │   ├── Container Runtime (Docker, containerd)
    │   └── Pods
    │       ├── Pod 1 (App Container)
    │       └── Pod 2 (App Container)
    │
    ├── Node 2
    │   └── Pods
    │       ├── Pod 3
    │       └── Pod 4
    │
    └── Node 3
        └── Pods
            └── Pod 5
```

#### EKS Control Plane Details

AWS EKS Control Plane:

1. **Multi-AZ Deployment**:
   ```
   Availability Zone 1: Control Plane Instance
   Availability Zone 2: Control Plane Instance
   Availability Zone 3: Control Plane Instance
   
   (Automatic failover if one AZ fails)
   ```

2. **Managed by AWS**:
   - Automatic version upgrades (with your approval)
   - Automatic patching for security vulnerabilities
   - Automatic backups of etcd
   - High availability and monitoring
   - Automatic scaling based on load

3. **Fully Compatible**:
   - Runs upstream Kubernetes (not a fork)
   - Compatible with standard Kubernetes tools (kubectl, Helm, etc.)
   - CNCF certified conformant

#### EKS Worker Node Options

**1. Managed Node Groups** (Recommended for Most Use Cases)

```
AWS handles:
├── EC2 instance provisioning
├── Automatic updates and patching
├── Auto Scaling configuration
├── Joining nodes to cluster
└── Terminating and replacing unhealthy nodes

You configure:
├── Instance type (t3.medium, m5.large, etc.)
├── Desired, min, max number of nodes
├── AMI type (Amazon Linux 2, Bottlerocket, Ubuntu)
└── SSH key for access (optional)
```

**Benefits:**
- ✅ Simplified operations
- ✅ Automatic security patches
- ✅ One-click updates
- ✅ Auto Scaling integration

**2. Fargate** (Serverless)

```
AWS handles:
├── Infrastructure provisioning
├── All server management
├── Automatic scaling
├── Patching and updates
└── Resource isolation

You configure:
├── Pod specifications (CPU, memory)
└── Fargate profile (which Pods run on Fargate)
```

**Benefits:**
- ✅ No servers to manage
- ✅ Pay only for Pod resources
- ✅ Improved security (isolated compute)

**Limitations:**
- ⚠️ Not all Kubernetes features supported (e.g., DaemonSets)
- ⚠️ Higher cost per resource unit
- ⚠️ Startup time slightly longer than EC2

**3. Self-Managed Nodes**

You provision and manage EC2 instances completely.

**Use Cases:**
- Custom AMIs with specific tools
- GPU instances with custom drivers
- Specific OS requirements
- Maximum control

#### Kubernetes Workflow in EKS

```
1. Developer writes application code

2. Create Dockerfile
   └── Defines container image

3. Build and push to ECR
   docker build -t myapp:v1 .
   docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:v1

4. Write Kubernetes manifest (YAML)
   └── Defines Deployment, Service, etc.

5. Apply manifest to EKS cluster
   kubectl apply -f deployment.yaml
   
   ↓
   
6. Kubernetes Control Plane processes request
   ├── Scheduler assigns Pods to Nodes
   ├── Nodes pull container images
   ├── Containers start running
   └── Service creates load balancer endpoint

7. Application accessible via Load Balancer

8. Kubernetes monitors health
   ├── Restarts failed Pods
   ├── Scales based on metrics
   └── Maintains desired state
```

#### Key Kubernetes Resources

**1. Pod**

Smallest deployable unit; one or more containers that share resources.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

**Characteristics:**
- Ephemeral (can be deleted/recreated anytime)
- Share network namespace (localhost communication)
- Share storage volumes
- Scheduled together on same node

**2. Deployment**

Manages a set of identical Pods with desired state.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3  # Desired number of Pods
  selector:
    matchLabels:
      app: nginx
  template:  # Pod template
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

**Responsibilities:**
- Maintains desired number of Pod replicas
- Performs rolling updates (gradual replacement)
- Enables rollback to previous versions
- Self-healing (replaces failed Pods)

**3. Service**

Stable network endpoint for accessing Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer  # Creates AWS ELB
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Service Types:**

- **ClusterIP** (default): Internal only, accessible within cluster
- **NodePort**: Exposes on a port on each node (30000-32767)
- **LoadBalancer**: Creates AWS Load Balancer (ALB or NLB)
- **ExternalName**: Maps to external DNS name

**4. Namespace**

Virtual cluster for resource isolation.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

**Use Cases:**
- Separate environments (dev, staging, prod)
- Multi-tenancy (different teams/projects)
- Resource quotas and access control

**5. ConfigMap and Secret**

**ConfigMap**: Store non-sensitive configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db.example.com:5432"
  log_level: "info"
```

**Secret**: Store sensitive data (base64 encoded)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64 encoded
```

#### EKS Networking

**VPC Integration:**

```
AWS VPC
├── Public Subnet (AZ-1)
│   └── Load Balancer
│
├── Private Subnet (AZ-1)
│   └── Worker Node 1
│       └── Pods
│
├── Private Subnet (AZ-2)
│   └── Worker Node 2
│       └── Pods
│
└── Private Subnet (AZ-3)
    └── Worker Node 3
        └── Pods
```

**Pod Networking:**

Each Pod gets its own IP address from VPC CIDR range.

```
VPC CIDR: 10.0.0.0/16

Node 1 (10.0.1.50):
├── Pod 1 (10.0.1.100)
├── Pod 2 (10.0.1.101)
└── Pod 3 (10.0.1.102)

Node 2 (10.0.2.50):
├── Pod 4 (10.0.2.100)
└── Pod 5 (10.0.2.101)
```

**AWS VPC CNI Plugin:**
- Each Pod gets an ENI (Elastic Network Interface) or secondary IP
- Pods can directly communicate with AWS services
- Security groups can be applied to Pods
- Native VPC networking (no overlay network)

#### kubectl: Kubernetes Command-Line Tool

`kubectl` is the primary interface for interacting with Kubernetes clusters.

**Common Commands:**

```bash
# View cluster info
kubectl cluster-info
kubectl get nodes

# Deploy application
kubectl apply -f deployment.yaml

# View resources
kubectl get pods
kubectl get deployments
kubectl get services

# Describe resource (detailed info)
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Execute command in container
kubectl exec -it <pod-name> -- /bin/bash

# Delete resources
kubectl delete deployment <deployment-name>

# Scale deployment
kubectl scale deployment <name> --replicas=5

# Update image
kubectl set image deployment/<name> container=image:v2
```

#### eksctl: EKS Cluster Management Tool

`eksctl` is a CLI tool that simplifies EKS cluster creation and management.

**Features:**
- Create/delete clusters with simple commands
- Managed node group provisioning
- Fargate profile creation
- IAM OIDC provider setup
- Add-on installation

**Basic Usage:**

```bash
# Create cluster
eksctl create cluster --name my-cluster

# Create with specific config
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name standard-nodes \
  --node-type t3.medium \
  --nodes 3

# Delete cluster
eksctl delete cluster --name my-cluster
```

### 3. Practical Examples

#### Example 1: Setting Up EKS Cluster with eksctl

**Scenario**: Create a production-ready EKS cluster from scratch.

**Prerequisites:**

1. AWS CLI installed and configured
2. kubectl installed
3. eksctl installed

**Step 1: Install Required Tools**

```bash
# Install AWS CLI (if not installed)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version

# Configure AWS credentials
aws configure
# Enter: Access Key ID, Secret Access Key, Region, Output format

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Verify
kubectl version --client

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify
eksctl version
```

**Step 2: Create EKS Cluster**

```bash
# Method 1: Simple (Auto mode - eksctl decides everything)
eksctl create cluster --name demo-cluster --region us-east-1

# eksctl automatically:
# - Creates VPC with public/private subnets across 3 AZs
# - Creates EKS control plane
# - Creates managed node group (2 m5.large instances)
# - Configures kubectl context
# - Sets up IAM roles and security groups

# This takes 15-20 minutes
```

**Method 2: Custom Configuration (Recommended)**

```bash
# Create cluster config file
cat > cluster-config.yaml <<EOF
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: us-east-1
  version: "1.28"

vpc:
  cidr: 10.0.0.0/16

managedNodeGroups:
  - name: ng-1
    instanceType: t3.medium
    desiredCapacity: 3
    minSize: 2
    maxSize: 5
    volumeSize: 20
    ssh:
      allow: true
      publicKeyName: my-key-pair
    labels:
      role: worker
    tags:
      Environment: production

cloudWatch:
  clusterLogging:
    enableTypes: ["all"]
EOF

# Create cluster from config
eksctl create cluster -f cluster-config.yaml
```

**Step 3: Verify Cluster**

```bash
# Check cluster status
eksctl get cluster --name production-cluster

# View nodes
kubectl get nodes

# Output:
NAME                          STATUS   ROLES    AGE   VERSION
ip-10-0-1-50.ec2.internal     Ready    <none>   5m    v1.28.1-eks-123456
ip-10-0-2-50.ec2.internal     Ready    <none>   5m    v1.28.1-eks-123456
ip-10-0-3-50.ec2.internal     Ready    <none>   5m    v1.28.1-eks-123456

# View cluster info
kubectl cluster-info

# Output:
Kubernetes control plane is running at https://ABCD1234.gr7.us-east-1.eks.amazonaws.com
CoreDNS is running at https://ABCD1234.gr7.us-east-1.eks.amazonaws.com/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

**Step 4: Verify AWS Resources Created**

```bash
# EKS Cluster
aws eks list-clusters
aws eks describe-cluster --name production-cluster

# VPC
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=eksctl-production-cluster-cluster/VPC"

# Node Group
aws eks list-nodegroups --cluster-name production-cluster
aws eks describe-nodegroup --cluster-name production-cluster --nodegroup-name ng-1

# EC2 Instances (nodes)
aws ec2 describe-instances --filters "Name=tag:eks:cluster-name,Values=production-cluster"
```

**What Was Created:**

```
AWS Resources:
├── EKS Control Plane (Multi-AZ)
├── VPC (10.0.0.0/16)
│   ├── Public Subnets (3 AZs)
│   ├── Private Subnets (3 AZs)
│   ├── Internet Gateway
│   ├── NAT Gateways (3)
│   └── Route Tables
├── Managed Node Group
│   ├── EC2 Auto Scaling Group
│   ├── 3 x t3.medium instances
│   └── EBS volumes (20 GB each)
├── Security Groups
│   ├── Control plane security group
│   └── Node security group
├── IAM Roles
│   ├── EKS Cluster Role
│   ├── Node Instance Role
│   └── Policies attached
└── CloudWatch Log Groups
```

#### Example 2: Deploying Application with LoadBalancer Service

**Scenario**: Deploy a web application and expose it to the internet via AWS Load Balancer.

**Step 1: Create Deployment Manifest**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment
  labels:
    app: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginxdemos/hello:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
```

**Step 2: Create Service Manifest**

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: LoadBalancer
  selector:
    app: webapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Step 3: Apply Manifests**

```bash
# Deploy application
kubectl apply -f deployment.yaml

# Output:
deployment.apps/webapp-deployment created

# Check deployment
kubectl get deployments

# Output:
NAME                READY   UP-TO-DATE   AVAILABLE   AGE
webapp-deployment   3/3     3            3           30s

# Check pods
kubectl get pods

# Output:
NAME                                 READY   STATUS    RESTARTS   AGE
webapp-deployment-abc123-x1y2z       1/1     Running   0          30s
webapp-deployment-abc123-a2b3c       1/1     Running   0          30s
webapp-deployment-abc123-c3d4e       1/1     Running   0          30s

# Create service
kubectl apply -f service.yaml

# Output:
service/webapp-service created
```

**Step 4: Get Load Balancer URL**

```bash
# Check service
kubectl get service webapp-service

# Output:
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)        AGE
webapp-service   LoadBalancer   10.100.50.123   a1234567890abcdef-123456789.us-east-1.elb.amazonaws.com   80:32567/TCP   2m

# Wait for EXTERNAL-IP to change from <pending> to actual URL (2-3 minutes)

# Test application
curl http://a1234567890abcdef-123456789.us-east-1.elb.amazonaws.com

# Output:
Server address: 10.0.1.100:80
Server name: webapp-deployment-abc123-x1y2z
Date: 01/Jan/2024:12:00:00 +0000
URI: /
Request ID: abc123def456
```

**What Happened:**

```
1. Kubernetes created 3 Pod replicas on worker nodes

2. Kubernetes created a Service of type LoadBalancer

3. AWS Cloud Controller Manager detected Service

4. AWS provisioned a Classic Load Balancer (CLB)

5. Load Balancer registered worker node instances as targets

6. Traffic flow:
   Internet → Load Balancer → NodePort → kube-proxy → Pod
```

**Step 5: Test Load Balancing**

```bash
# Make multiple requests
for i in {1..10}; do
  curl -s http://<LB-URL> | grep "Server name"
done

# Output (round-robin):
Server name: webapp-deployment-abc123-x1y2z
Server name: webapp-deployment-abc123-a2b3c
Server name: webapp-deployment-abc123-c3d4e
Server name: webapp-deployment-abc123-x1y2z
...
```

#### Example 3: Deploying 2048 Game (Real AWS Demo)

**Scenario**: Deploy the popular 2048 game application with Application Load Balancer using AWS Load Balancer Controller.

**Step 1: Install AWS Load Balancer Controller**

```bash
# Create IAM policy
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.6.0/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

# Create IAM role for service account
eksctl create iamserviceaccount \
  --cluster=production-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT-ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# Install controller using Helm
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=production-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

# Verify installation
kubectl get deployment -n kube-system aws-load-balancer-controller
```

**Step 2: Deploy 2048 Game**

```yaml
# 2048-deployment.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: game-2048
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: game-2048
  name: deployment-2048
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-2048
  template:
    metadata:
      labels:
        app: app-2048
    spec:
      containers:
      - name: app-2048
        image: alexwhen/docker-2048
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  namespace: game-2048
  name: service-2048
spec:
  type: NodePort
  selector:
    app: app-2048
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  namespace: game-2048
  name: ingress-2048
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-2048
            port:
              number: 80
```

```bash
# Apply manifest
kubectl apply -f 2048-deployment.yaml

# Output:
namespace/game-2048 created
deployment.apps/deployment-2048 created
service/service-2048 created
ingress.networking.k8s.io/ingress-2048 created

# Check deployment
kubectl get all -n game-2048

# Output:
NAME                                   READY   STATUS    RESTARTS   AGE
pod/deployment-2048-abc123-x1y2z       1/1     Running   0          1m
pod/deployment-2048-abc123-a2b3c       1/1     Running   0          1m
pod/deployment-2048-abc123-c3d4e       1/1     Running   0          1m

NAME                   TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/service-2048   NodePort   10.100.10.50    <none>        80:30123/TCP   1m

NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/deployment-2048   3/3     3            3           1m

# Check Ingress (ALB creation takes 2-3 minutes)
kubectl get ingress -n game-2048

# Output:
NAME           CLASS   HOSTS   ADDRESS                                                                  PORTS   AGE
ingress-2048   alb     *       k8s-game2048-ingress2-abc123-456789.us-east-1.elb.amazonaws.com   80      3m
```

**Step 3: Access Application**

```bash
# Get ALB URL
ALB_URL=$(kubectl get ingress -n game-2048 ingress-2048 -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

echo "Application URL: http://$ALB_URL"

# Open in browser or curl
curl http://$ALB_URL
```

**Result**: 2048 game accessible via Application Load Balancer.

**Architecture Created:**

```
Internet
  ↓
Application Load Balancer (ALB)
  ↓
Target Group (IP targets)
  ├── Pod 1 (10.0.1.100:80)
  ├── Pod 2 (10.0.2.100:80)
  └── Pod 3 (10.0.3.100:80)
```

**Benefits of ALB vs Classic LB:**
- ✅ Path-based routing
- ✅ Host-based routing
- ✅ Better health checks
- ✅ Native AWS WAF integration
- ✅ Lower cost (no NodePort overhead)

#### Example 4: Scaling and Auto-Scaling

**Scenario**: Manually scale deployment and configure auto-scaling based on CPU.

**Manual Scaling:**

```bash
# Scale to 5 replicas
kubectl scale deployment deployment-2048 -n game-2048 --replicas=5

# Verify
kubectl get pods -n game-2048

# Output:
NAME                               READY   STATUS    RESTARTS   AGE
deployment-2048-abc123-x1y2z       1/1     Running   0          5m
deployment-2048-abc123-a2b3c       1/1     Running   0          5m
deployment-2048-abc123-c3d4e       1/1     Running   0          5m
deployment-2048-abc123-d4e5f       1/1     Running   0          10s
deployment-2048-abc123-e5f6g       1/1     Running   0          10s
```

**Horizontal Pod Autoscaler (HPA):**

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-2048
  namespace: game-2048
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: deployment-2048
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

```bash
# Apply HPA
kubectl apply -f hpa.yaml

# Check HPA status
kubectl get hpa -n game-2048

# Output:
NAME       REFERENCE                    TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
hpa-2048   Deployment/deployment-2048   45%/70%   2         10        3          1m

# Generate load (simulate traffic)
kubectl run -it --rm load-generator \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c "while true; do wget -q -O- http://service-2048.game-2048.svc.cluster.local; done"

# Watch HPA scale up
kubectl get hpa -n game-2048 --watch

# Output (over time):
NAME       REFERENCE                    TARGETS   MINPODS   MAXPODS   REPLICAS
hpa-2048   Deployment/deployment-2048   45%/70%   2         10        3
hpa-2048   Deployment/deployment-2048   85%/70%   2         10        3
hpa-2048   Deployment/deployment-2048   85%/70%   2         10        4
hpa-2048   Deployment/deployment-2048   75%/70%   2         10        5
hpa-2048   Deployment/deployment-2048   68%/70%   2         10        5
hpa-2048   Deployment/deployment-2048   55%/70%   2         10        5

# Stop load generator (Ctrl+C)
# Watch scale down (takes 5 minutes by default)
```

**Cluster Autoscaler (Node Level):**

```bash
# Install Cluster Autoscaler
kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml

# Edit to add cluster name
kubectl -n kube-system edit deployment cluster-autoscaler

# Add under command:
- --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/production-cluster
- --balance-similar-node-groups
- --skip-nodes-with-system-pods=false

# When Pods can't be scheduled (insufficient node resources):
# Cluster Autoscaler adds nodes to node group
# When nodes are under-utilized:
# Cluster Autoscaler removes nodes
```

#### Example 5: Storage with EBS

**Scenario**: Deploy database with persistent storage using EBS.

**Step 1: Install EBS CSI Driver**

```bash
# Create IAM policy
curl -o ebs-csi-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/master/docs/example-iam-policy.json

aws iam create-policy \
  --policy-name AmazonEKS_EBS_CSI_Driver_Policy \
  --policy-document file://ebs-csi-policy.json

# Create IAM service account
eksctl create iamserviceaccount \
  --cluster=production-cluster \
  --namespace=kube-system \
  --name=ebs-csi-controller-sa \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT-ID>:policy/AmazonEKS_EBS_CSI_Driver_Policy \
  --approve

# Install EBS CSI driver
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=master"
```

**Step 2: Create Storage Class**

```yaml
# storage-class.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
```

```bash
kubectl apply -f storage-class.yaml
```

**Step 3: Deploy MySQL with Persistent Volume**

```yaml
# mysql-deployment.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: ebs-sc
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "mypassword"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
```

```bash
# Deploy
kubectl apply -f mysql-deployment.yaml

# Check PVC
kubectl get pvc

# Output:
NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mysql-pvc   Bound    pvc-abc123-def456-ghi789                   20Gi       RWO            ebs-sc         1m

# Check PV
kubectl get pv

# Output:
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS   AGE
pvc-abc123-def456-ghi789                   20Gi       RWO            Delete           Bound    default/mysql-pvc   ebs-sc         1m
```

**What Happened:**
1. PersistentVolumeClaim requested 20GB storage
2. EBS CSI driver provisioned EBS volume in AWS
3. PersistentVolume created and bound to PVC
4. Pod started and mounted EBS volume
5. MySQL data persists even if Pod is deleted/restarted

### 4. Trade-offs & Pitfalls

#### Performance Implications

**Advantages:**

- ✅ **Control Plane Performance**: AWS-managed, automatically scaled
- ✅ **Native VPC Networking**: No overlay network overhead
- ✅ **Multi-AZ HA**: Automatic failover for control plane
- ✅ **Optimized AMIs**: AWS-optimized EKS AMIs for better performance

**Limitations:**

- ⚠️ **Fargate Cold Start**: 30-60 seconds for new Pods (vs 5-10s on EC2 nodes)
- ⚠️ **Network Latency**: Pod-to-Pod across AZs incurs inter-AZ data transfer latency
- ⚠️ **EBS Volume Attach Time**: 5-15 seconds (impacts Pod startup for stateful apps)
- ⚠️ **API Rate Limits**: Kubernetes API has rate limits (rare but possible under extreme load)

#### Scalability Limits

**Strong Scalability:**

- ✅ Supports 1000s of nodes per cluster
- ✅ 10s of thousands of Pods
- ✅ Automatic control plane scaling
- ✅ Multi-cluster strategies for even larger deployments

**Constraints:**

- ⚠️ **Max Pods per Node**: Depends on instance type (typically 29-250)
  - Determined by ENI limits
  - Example: t3.medium = 17 ENIs = ~29 Pods
  - Example: m5.large = 29 ENIs = ~58 Pods
  
- ⚠️ **Control Plane Limits**:
  - Max 5000 nodes per cluster (soft limit, can be increased)
  - API request rate limits
  
- ⚠️ **EBS Volume Limits**:
  - Max 39 EBS volumes per EC2 instance
  - Limits number of stateful Pods per node
  
- ⚠️ **Load Balancer Limits**:
  - AWS account limits on number of ALBs/NLBs

#### Common Mistakes

**1. Not Setting Resource Requests and Limits**

❌ **Wrong:**
```yaml
containers:
- name: app
  image: myapp:v1
  # No resources specified
```

**Problems:**
- Pods can consume unlimited resources (starving other Pods)
- Scheduler can't make informed placement decisions
- No protection against memory leaks

✅ **Correct:**
```yaml
containers:
- name: app
  image: myapp:v1
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi
```

**2. Running Pods in default Namespace**

❌ **Wrong:** Everything in `default` namespace

**Problems:**
- Hard to manage and organize
- Can't apply different RBAC policies
- No resource quotas per environment

✅ **Correct:** Use namespaces
```bash
kubectl create namespace production
kubectl create namespace staging
kubectl create namespace monitoring
```

**3. No Liveness and Readiness Probes**

❌ **Wrong:** No health checks

**Problems:**
- Kubernetes doesn't know if app is healthy
- Traffic sent to unhealthy Pods
- Crashed apps not restarted automatically

✅ **Correct:**
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

**4. Not Using Config Maps and Secrets**

❌ **Wrong:** Hardcoded configuration
```yaml
env:
- name: DATABASE_URL
  value: "postgres://admin:password@db.example.com:5432/mydb"
```

✅ **Correct:**
```yaml
env:
- name: DATABASE_URL
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: url
```

**5. Exposing Every Service as LoadBalancer**

❌ **Wrong:** Creating AWS LB for every service

**Problems:**
- High cost (each LB costs ~$16/month)
- Complex networking
- Many public IPs

✅ **Correct:**
- Use ClusterIP for internal services
- Use one ALB with Ingress for multiple services
- Use Service type LoadBalancer only for entry points

**6. Forgetting IAM Roles for Service Accounts (IRSA)**

When Pods need AWS permissions:

❌ **Wrong:** Use node IAM role (affects all Pods on node)

✅ **Correct:** Use IRSA (Pod-specific IAM role)
```bash
eksctl create iamserviceaccount \
  --name my-service-account \
  --namespace default \
  --cluster production-cluster \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve
```

**7. Not Cleaning Up Resources**

Unused resources cost money:
- Stopped Pods still on nodes (consuming resources)
- PersistentVolumes not deleted with PVC (if retention policy is Retain)
- Old container images in ECR
- Unused Load Balancers

**8. Single Availability Zone Deployments**

❌ **Wrong:** All nodes in one AZ

**Problem:** AZ failure takes down entire cluster

✅ **Correct:** Multi-AZ node groups
```bash
eksctl create nodegroup \
  --cluster production-cluster \
  --name multi-az-nodes \
  --node-zones us-east-1a,us-east-1b,us-east-1c \
  --nodes-min 3 \
  --nodes-max 9
```

#### Cost Pitfalls

**EKS Costs:**

1. **Control Plane**: $0.10/hour (~$73/month per cluster)
2. **Worker Nodes**: EC2 instance costs
3. **Data Transfer**: Inter-AZ, internet egress
4. **Load Balancers**: $16-20/month each
5. **EBS Volumes**: $0.08-0.10/GB/month

**Optimization Strategies:**

1. **Right-Size Nodes**: Use appropriate instance types
2. **Spot Instances**: Up to 90% savings for fault-tolerant workloads
3. **Savings Plans**: Commit for 1-3 years (up to 72% savings)
4. **Delete Idle Clusters**: Don't leave test/dev clusters running
5. **Use Fargate Selectively**: Only for variable workloads
6. **Share Clusters**: Multiple environments in one cluster (using namespaces)
7. **Use Ingress**: One ALB for multiple services
8. **Delete Unused PVs**: Set reclaim policy to Delete
9. **Enable Container Insights Selectively**: Only for production
10. **Delete Old Container Images**: Clean up ECR regularly

### 5. Mental Models

#### Kubernetes as an Operating System for Containers

Think of Kubernetes like an **operating system** for distributed applications:

- **Control Plane**: Kernel (manages processes, memory, I/O)
- **Nodes**: RAM/CPU (actual compute resources)
- **Pods**: Processes (running applications)
- **Services**: Sockets (network communication)
- **Deployments**: Process managers (ensure processes stay running)
- **ConfigMaps/Secrets**: Environment variables and config files
- **Namespaces**: User accounts (isolation)
- **kubectl**: Shell (command-line interface)

Just as an OS abstracts hardware and provides APIs for applications, Kubernetes abstracts infrastructure and provides APIs for deploying applications.

#### Desired State vs Current State

Kubernetes uses **declarative** configuration:

```
You Define Desired State:
"I want 3 replicas of my app running"

Kubernetes Control Loop:
Loop forever:
  1. Check current state (2 replicas running)
  2. Compare to desired state (3 replicas wanted)
  3. Take action (start 1 more replica)
  4. Wait
  5. Repeat
```

**Mental Model**: You tell Kubernetes **what you want**, not **how to do it**. Kubernetes figures out the steps.

#### Pods as Cattle, Not Pets

**Traditional Servers (Pets)**:
- Named individually (server-01, server-02)
- Carefully maintained
- When sick, you nurse them back to health
- Long-lived

**Pods (Cattle)**:
- Numbered generically (pod-abc123)
- Disposable and replaceable
- When unhealthy, delete and replace
- Short-lived (ephemeral)

**Implication**: Don't try to "fix" a broken Pod. Let Kubernetes replace it.

#### Services as Stable Facades

Think of a **Service** like a restaurant's phone number:

- **Pods**: Individual chefs (come and go, get replaced)
- **Service**: Restaurant's phone number (never changes)
- **Customers**: Call the restaurant number (service)
- **Restaurant**: Routes calls to available chefs (pods)

Even when chefs change, customers use the same phone number. Similarly, Pods change IPs frequently, but Services provide stable endpoints.

#### EKS Control Plane as Managed Infrastructure

```
Self-Managed Kubernetes:
You are a car owner
├── Buy car (provision servers)
├── Maintenance (patches, updates)
├── Repairs (troubleshoot failures)
└── Upgrades (version updates)

AWS EKS:
You use a ride-sharing service
├── Request ride (create cluster)
├── Driver handles maintenance (AWS manages control plane)
├── No repairs needed (AWS handles failures)
└── Get newer cars automatically (AWS offers upgrades)
```

Focus on the destination (your application), not the vehicle (infrastructure).

### 6. Key Takeaways

#### Core Concepts

1. **EKS = Managed Kubernetes**: AWS operates control plane; you manage worker nodes
2. **Kubernetes Components**:
   - **Cluster**: Collection of nodes
   - **Node**: Machine running containers
   - **Pod**: Smallest unit (one or more containers)
   - **Deployment**: Manages Pod replicas
   - **Service**: Stable endpoint for Pods
   - **Namespace**: Virtual cluster for isolation

#### EKS Architecture

```
AWS EKS Cluster
├── Control Plane (Managed by AWS)
│   ├── API Server
│   ├── Scheduler
│   ├── Controller Manager
│   └── etcd
│
└── Worker Nodes (Managed by You)
    ├── Managed Node Groups (Recommended)
    ├── Fargate (Serverless)
    └── Self-Managed Nodes
```

#### Essential Tools

1. **kubectl**: Interact with Kubernetes cluster
2. **eksctl**: Create and manage EKS clusters
3. **AWS CLI**: Manage AWS resources
4. **Helm**: Package manager for Kubernetes
5. **lens/k9s**: GUI/TUI for cluster management

#### Deployment Workflow

```bash
# 1. Create cluster
eksctl create cluster --name my-cluster

# 2. Write manifests (YAML)
# deployment.yaml, service.yaml

# 3. Apply manifests
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# 4. Verify
kubectl get all

# 5. Update application
kubectl set image deployment/my-app container=myapp:v2

# 6. Scale
kubectl scale deployment/my-app --replicas=5

# 7. Monitor
kubectl logs deployment/my-app
kubectl get events

# 8. Cleanup
kubectl delete -f deployment.yaml
eksctl delete cluster --name my-cluster
```

#### Networking

- **Pod Networking**: Each Pod gets VPC IP via AWS VPC CNI
- **Services**:
  - ClusterIP: Internal only
  - NodePort: Exposes on node ports
  - LoadBalancer: Creates AWS ELB
- **Ingress**: Layer 7 routing (uses ALB with AWS Load Balancer Controller)

#### Storage

- **EmptyDir**: Temporary, deleted with Pod
- **ConfigMap/Secret**: Configuration data
- **PersistentVolume**: Durable storage
  - EBS: Block storage (single AZ)
  - EFS: File storage (multi-AZ)

#### Scaling

1. **Horizontal Pod Autoscaler (HPA)**: Scale Pods based on CPU/memory/custom metrics
2. **Vertical Pod Autoscaler (VPA)**: Adjust Pod resource requests/limits
3. **Cluster Autoscaler**: Scale worker nodes based on Pod scheduling needs

#### Security Best Practices

1. **IAM Roles for Service Accounts (IRSA)**: Pod-specific AWS permissions
2. **Network Policies**: Control Pod-to-Pod traffic
3. **Pod Security Standards**: Enforce security best practices
4. **Secrets Management**: Use AWS Secrets Manager or external-secrets
5. **Image Scanning**: Scan container images for vulnerabilities (ECR)
6. **RBAC**: Role-Based Access Control for Kubernetes resources
7. **Private Subnets**: Run Pods in private subnets with NAT Gateway
8. **Encrypt etcd**: Enable encryption for secrets at rest

#### Cost Optimization

| Component | Cost | Optimization |
|-----------|------|--------------|
| Control Plane | $73/month | Share clusters across environments |
| Worker Nodes | EC2 pricing | Use Spot Instances, Savings Plans |
| Load Balancers | $16/month each | Use Ingress (one ALB for multiple services) |
| Data Transfer | $0.09/GB | Minimize cross-AZ traffic |
| EBS Volumes | $0.10/GB/month | Delete unused volumes, use gp3 |

#### Troubleshooting Common Issues

**Pods Not Starting:**
```bash
kubectl describe pod <pod-name>
# Check Events section for errors
```

Common causes:
- Image pull errors (check image name, registry auth)
- Insufficient resources (increase node capacity)
- Missing secrets/configmaps
- Failed health checks

**Cannot Access Service:**
```bash
kubectl get svc
kubectl get endpoints <service-name>
```

Common causes:
- Service selector doesn't match Pod labels
- Pod not ready (failing health checks)
- Security group blocking traffic
- Wrong port configuration

**High Costs:**
```bash
# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces

# Look for:
# - Over-provisioned resources
# - Idle nodes
# - Unused load balancers
# - Old PVs not deleted
```

#### Monitoring and Observability

1. **CloudWatch Container Insights**: Metrics and logs
2. **Prometheus + Grafana**: Open-source monitoring stack
3. **AWS X-Ray**: Distributed tracing
4. **Fluentd/Fluent Bit**: Log aggregation
5. **kubectl logs**: View Pod logs
6. **kubectl get events**: Cluster events

#### CI/CD Integration

- **AWS CodePipeline**: Native AWS CI/CD
- **GitHub Actions**: Popular for open source
- **GitLab CI/CD**: Integrated git and CI/CD
- **ArgoCD**: GitOps continuous delivery
- **Flux**: GitOps Toolkit for Kubernetes

**Pattern**:
```
Code Push → Build Image → Push to ECR → Update K8s manifest → kubectl apply
```

#### When to Use EKS

**✅ Perfect For:**
- Microservices architectures
- Multi-cloud/hybrid cloud strategies (Kubernetes portability)
- Complex applications with many services
- Teams with Kubernetes expertise
- Need for Kubernetes ecosystem tools
- Large-scale container deployments
- Applications requiring advanced scheduling

**❌ Consider Alternatives:**
- **Simple apps**: Use ECS, Elastic Beanstalk, or Amplify
- **Small team, no K8s knowledge**: ECS is simpler
- **Serverless-first**: Lambda might be better
- **Cost-sensitive, small scale**: ECS with Fargate
- **Windows-only workloads**: ECS has better Windows support

#### EKS vs ECS Comparison

| Feature | EKS | ECS |
|---------|-----|-----|
| Complexity | Higher | Lower |
| Learning Curve | Steep | Moderate |
| Portability | High (standard K8s) | AWS-only |
| Ecosystem | Vast (CNCF) | AWS services |
| Cost | $73/month + nodes | Nodes only (no control plane cost) |
| Use Case | Complex, large-scale | Simpler, AWS-native |

#### Learning Path Recommendations

1. **Start**: Learn Docker basics
2. **Next**: Understand Kubernetes concepts (Pods, Deployments, Services)
3. **Practice**: Deploy simple apps locally (Minikube, Kind)
4. **Then**: Create EKS cluster with eksctl
5. **Deploy**: Run sample applications
6. **Advance**: Learn Helm, autoscaling, monitoring
7. **Master**: Service mesh, GitOps, multi-cluster

#### Essential Commands Cheat Sheet

```bash
# Cluster management
eksctl create cluster --name my-cluster
eksctl delete cluster --name my-cluster
kubectl cluster-info

# Resource operations
kubectl apply -f manifest.yaml
kubectl get pods/deployments/services
kubectl describe pod <name>
kubectl logs <pod-name>
kubectl delete -f manifest.yaml

# Debugging
kubectl exec -it <pod> -- /bin/bash
kubectl port-forward <pod> 8080:80
kubectl top nodes/pods

# Scaling
kubectl scale deployment <name> --replicas=5
kubectl autoscale deployment <name> --min=2 --max=10 --cpu-percent=70

# Namespace operations
kubectl create namespace <name>
kubectl get all -n <namespace>
kubectl config set-context --current --namespace=<name>
```

#### Final Recommendations

1. **Start with Managed Node Groups**: Easier than self-managed
2. **Use Infrastructure as Code**: Terraform, CloudFormation, or eksctl manifests
3. **Implement GitOps**: Treat K8s manifests as code (version control, PR reviews)
4. **Enable Logging and Monitoring**: From day 1
5. **Use Namespaces**: Separate environments, teams, applications
6. **Apply Resource Quotas**: Prevent resource exhaustion
7. **Implement Network Policies**: Secure Pod-to-Pod communication
8. **Regular Backups**: Backup etcd, PVs, and manifests
9. **Stay Updated**: Kubernetes evolves rapidly; follow release notes
10. **Community Resources**: Join Kubernetes Slack, attend meetups, read blogs

EKS provides enterprise-grade Kubernetes with reduced operational overhead, making it ideal for organizations ready to embrace containerization at scale.
