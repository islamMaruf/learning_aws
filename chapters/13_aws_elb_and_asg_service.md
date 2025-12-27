## AWS ELB & ASG Service - Elastic Load Balancing and Auto Scaling Groups

### 1. Concept Overview

**What Problems Do ELB and ASG Solve?**

Elastic Load Balancing (ELB) and Auto Scaling Groups (ASG) address critical challenges in modern cloud infrastructure:

**ELB Solves**:
- **Traffic Distribution**: Prevents server overload by distributing requests across multiple instances
- **High Availability**: Ensures application remains accessible even when instances fail
- **Single Access Point**: Provides one DNS endpoint while managing multiple backend servers
- **Health Monitoring**: Automatically detects and routes around unhealthy instances

**ASG Solves**:
- **Dynamic Scaling**: Automatically adjusts instance count based on actual demand
- **Cost Optimization**: Reduces infrastructure costs during low-traffic periods
- **Self-Healing**: Automatically replaces failed or unhealthy instances
- **Predictable Performance**: Maintains consistent application performance under varying loads

**Why These Concepts Exist**

Traditional infrastructure faces several limitations:
- Fixed capacity leads to either over-provisioning (wasted money) or under-provisioning (poor performance)
- Manual intervention required to handle traffic spikes
- Single points of failure reduce reliability
- Geographic distribution challenges for global applications

ELB and ASG together enable **elastic infrastructure** that grows and shrinks with demand while maintaining reliability and performance.

### 2. Core Theory

**Foundational Concepts**

Before diving into ELB and ASG, understanding these core principles is essential:

**Scalability**

Scalability is the ability to handle increased load by adding resources to your system.

**Vertical Scalability (Scaling Up)**:
- **Definition**: Adding more power (CPU, RAM, storage) to existing servers
- **Example**: Upgrading EC2 instance from t2.micro (1 vCPU, 1GB RAM) to m5.large (2 vCPU, 8GB RAM)
- **Limitations**: 
  - Hardware limits (maximum instance size)
  - Downtime required for upgrade
  - Single point of failure remains
  - Cost increases exponentially with size

**Horizontal Scalability (Scaling Out)**:
- **Definition**: Adding more instances (servers) to distribute the load
- **Example**: Running 10 t2.micro instances behind a load balancer instead of 1 large instance
- **Advantages**:
  - No practical limit to scaling
  - No downtime required
  - Fault tolerance through redundancy
  - Linear cost scaling
- **Implementation**: Requires load balancer and stateless application design

**High Availability (HA)**

High Availability means designing systems to remain operational with minimal downtime, ensuring continuous accessibility to users.

**Key Strategies**:
- **Multi-AZ Deployment**: Running resources in multiple Availability Zones within a region
- **Redundancy**: Multiple instances serve the same application
- **Failover**: Automatic redirection of traffic when instances fail
- **Health Checks**: Continuous monitoring to detect issues proactively

**Example**:
```
Mumbai Region:
├── AZ-a: 2 web servers
├── AZ-b: 2 web servers  
└── AZ-c: 2 web servers

If AZ-a fails entirely:
- Applications in AZ-b and AZ-c continue serving traffic
- No user-facing downtime
- Automatic healing replaces failed instances
```

**Elasticity**

Elasticity is the ability to automatically adjust resources as demand changes—adding capacity when needed and removing it when no longer necessary.

**Characteristics**:
- **Automatic**: No manual intervention required
- **Bidirectional**: Scales both up (add instances) and down (remove instances)
- **Metric-Based**: Triggered by actual usage patterns (CPU, memory, requests)
- **Cost-Efficient**: Pay only for what you use

**Example**: E-commerce site during Black Friday sale:
```
Normal Day:     5 instances handle 1,000 requests/sec
Black Friday:   ASG scales to 50 instances handling 20,000 requests/sec
Post-Sale:      ASG scales back to 5 instances
```

### 3. Elastic Load Balancer (ELB) - Deep Dive

**What is Load Balancing?**

Load balancing is the process of distributing incoming network traffic across multiple servers to ensure no single server becomes overwhelmed, improving responsiveness and availability.

**How ELB Works**

```
Internet Request Flow:

User Request
    ↓
Load Balancer (Single DNS Endpoint)
    ↓
┌────────────┬────────────┬────────────┐
│  Server 1  │  Server 2  │  Server 3  │
│   AZ-a     │   AZ-b     │   AZ-c     │
└────────────┴────────────┴────────────┘
```

**ELB Functions**:

1. **Traffic Distribution**: Intelligently routes requests using various algorithms:
   - Round Robin: Sequential distribution
   - Least Connections: Routes to server with fewest active connections
   - Least Response Time: Routes to fastest-responding server

2. **Health Checks**: Continuously monitors target instances
   ```
   Health Check Configuration:
   - Protocol: HTTP/HTTPS
   - Path: /health or /
   - Interval: Every 30 seconds
   - Timeout: 5 seconds
   - Healthy Threshold: 2 consecutive successes
   - Unhealthy Threshold: 3 consecutive failures
   ```

3. **SSL/TLS Termination**: Handles encryption/decryption, offloading this work from backend servers

4. **Session Persistence (Sticky Sessions)**: Routes requests from the same user to the same instance

5. **Cross-Zone Load Balancing**: Distributes traffic evenly across all instances in all enabled AZs

**Important ELB Characteristics**

- **Single Point of Access**: Only the load balancer's DNS name needs to be exposed publicly
- **High Availability Across AZs**: Load balancer itself runs in multiple AZs for redundancy
- **Automatic Scaling**: ELB automatically scales its capacity based on incoming traffic
- **Managed Service**: AWS handles infrastructure, patching, and scaling

### 4. Types of AWS Load Balancers

AWS offers three types of load balancers, each optimized for different use cases:

**Application Load Balancer (ALB) - Layer 7**

**Best For**: Modern web applications, microservices, HTTP/HTTPS traffic

**Key Features**:
- **Content-Based Routing**: Routes based on URL path, hostname, headers, query parameters
  ```
  example.com/api/*     → API Server Target Group
  example.com/images/*  → Image Server Target Group
  example.com/*         → Web Server Target Group
  ```
- **Host-Based Routing**: Routes based on domain name
  ```
  api.example.com   → API servers
  www.example.com   → Web servers
  ```
- **WebSocket Support**: Maintains persistent connections for real-time applications
- **HTTP/2 Support**: Efficient multiplexing of requests
- **Native IPv6 Support**: Handles both IPv4 and IPv6 traffic
- **Container Support**: Perfect for ECS, EKS, Docker workloads

**Use Cases**:
- Microservices architectures
- Container-based applications
- Web applications requiring advanced routing
- Applications needing WebSocket connections

**Network Load Balancer (NLB) - Layer 4**

**Best For**: High-performance TCP/UDP traffic, ultra-low latency requirements

**Key Features**:
- **Extreme Performance**: Handles millions of requests per second
- **Ultra-Low Latency**: Sub-millisecond response times
- **Static IP Addresses**: Provides fixed IP addresses (can associate Elastic IPs)
- **Protocol Support**: TCP, UDP, TLS
- **Preserves Source IP**: Backend servers see client's actual IP address
- **PrivateLink Support**: Enable service connectivity via AWS PrivateLink

**Use Cases**:
- Gaming applications requiring minimal latency
- Financial trading systems
- IoT device communication
- Video streaming platforms
- Applications requiring static IPs for firewall rules

**Performance Comparison**:
```
ALB: ~100ms latency, handles up to 50,000 req/sec
NLB: <1ms latency, handles millions of req/sec
```

**Gateway Load Balancer (GWLB) - Layer 3**

**Best For**: Third-party virtual appliances (firewalls, intrusion detection)

**Key Features**:
- **Transparent Network Gateway**: Combines load balancing with gateway functionality
- **Single Entry/Exit Point**: For traffic inspection
- **GENEVE Protocol**: Encapsulation for appliance communication
- **Scalable Security**: Distributes traffic across security appliances

**Use Cases**:
- Deploying third-party firewalls (Palo Alto, Fortinet)
- Intrusion Detection/Prevention Systems (IDS/IPS)
- Deep Packet Inspection (DPI) solutions
- Network monitoring and analytics

**Load Balancer Selection Guide**:

| Requirement | Choose |
|-------------|--------|
| Web application with URL-based routing | ALB |
| Need extreme performance (gaming, trading) | NLB |
| TCP/UDP traffic with static IPs | NLB |
| Microservices with container orchestration | ALB |
| Third-party security appliances | GWLB |
| WebSocket or HTTP/2 support | ALB |
| Sub-millisecond latency required | NLB |

### 5. Practical Examples - Creating Application Load Balancer

**Scenario**: Deploy a high-availability web application across multiple AZs

**Step 1: Set Up EC2 Instances**

```bash
# Launch 3 EC2 instances in different AZs with this user data script
#!/bin/bash
# Update system
sudo yum update -y

# Install Apache web server
sudo yum install -y httpd

# Start and enable Apache
sudo systemctl start httpd
sudo systemctl enable httpd

# Create custom index page showing hostname
echo "<html>
<head><title>Web Server</title></head>
<body>
<h1>Welcome to Apache Web Server</h1>
<h2>Running on: $(hostname)</h2>
<p>Availability Zone: $(ec2-metadata --availability-zone | cut -d ' ' -f 2)</p>
</body>
</html>" | sudo tee /var/www/html/index.html

# Create health check endpoint
echo "OK" | sudo tee /var/www/html/health
```

**Instance Configuration**:
```
Instance 1: Name: web-server-1, AZ: ap-south-1a
Instance 2: Name: web-server-2, AZ: ap-south-1b
Instance 3: Name: web-server-3, AZ: ap-south-1c

All instances:
- Instance Type: t2.micro
- Security Group: web-sg (allow HTTP 80, SSH 22)
- Tags: Environment=Production, Application=WebApp
```

**Step 2: Configure Security Groups**

```
Load Balancer Security Group (lb-sg):
Inbound Rules:
- Type: HTTP, Port: 80, Source: 0.0.0.0/0 (Internet)
- Type: HTTPS, Port: 443, Source: 0.0.0.0/0

Instance Security Group (web-sg):
Inbound Rules:
- Type: HTTP, Port: 80, Source: lb-sg (only from load balancer)
- Type: SSH, Port: 22, Source: Your IP (for management)
```

**Step 3: Create Application Load Balancer**

```
AWS Console Steps:

1. Navigate to EC2 > Load Balancers > Create Load Balancer
2. Select "Application Load Balancer"
3. Configure Load Balancer:
   - Name: prod-web-alb
   - Scheme: Internet-facing
   - IP address type: IPv4
   - VPC: Select your VPC
   - Availability Zones: Select at least 2 AZs (ap-south-1a, ap-south-1b, ap-south-1c)
   - Subnets: Select public subnets

4. Security Settings:
   - Security Groups: Select lb-sg

5. Configure Routing:
   - Target Group: Create new target group
     - Name: web-servers-tg
     - Target type: Instances
     - Protocol: HTTP
     - Port: 80
     - Health check path: /health
     - Health check interval: 30 seconds
     - Healthy threshold: 2
     - Unhealthy threshold: 3
     - Timeout: 5 seconds

6. Register Targets:
   - Add web-server-1, web-server-2, web-server-3
   - Port: 80

7. Review and Create
```

**Step 4: Test Load Balancer**

```bash
# Get load balancer DNS name from console
# Example: prod-web-alb-1234567890.ap-south-1.elb.amazonaws.com

# Test from local machine
curl http://prod-web-alb-1234567890.ap-south-1.elb.amazonaws.com

# Output will show different hostnames as requests are distributed:
# Request 1: Running on: ip-10-0-1-100 (web-server-1)
# Request 2: Running on: ip-10-0-2-200 (web-server-2)
# Request 3: Running on: ip-10-0-3-300 (web-server-3)

# Test continuous requests to observe load balancing
for i in {1..10}; do
  curl -s http://prod-web-alb-1234567890.ap-south-1.elb.amazonaws.com | grep "Running on"
  sleep 1
done
```

**Step 5: Verify Health Checks**

```
1. Navigate to Target Groups > web-servers-tg
2. Targets tab shows health status:
   - web-server-1: Healthy ✓
   - web-server-2: Healthy ✓
   - web-server-3: Healthy ✓

3. Test failover: Stop one instance
   - web-server-1: Stopped
   - Status changes to "Unhealthy"
   - Load balancer automatically stops sending traffic to web-server-1
   - All traffic distributed between web-server-2 and web-server-3

4. Restart instance
   - After 2 consecutive successful health checks, web-server-1 marked "Healthy"
   - Load balancer resumes sending traffic to all 3 instances
```

### 6. Auto Scaling Groups (ASG) - Deep Dive

**What is Auto Scaling?**

An Auto Scaling Group (ASG) is a service that automatically adjusts the number of EC2 instances based on demand, ensuring your application always has the right amount of capacity.

**Core ASG Functions**

1. **Automatic Scaling**: Scale instance count up or down based on demand metrics

2. **Maintain Instance Health**: Automatically replace unhealthy instances to ensure reliability

3. **Use Scaling Policies**: Define rules based on metrics like CPU usage, memory, request count

4. **Ensure Availability**: Always maintain a defined minimum number of running instances

5. **Schedule Scaling**: Pre-configure scaling for predictable traffic patterns

6. **Distribute Instances**: Deploy across multiple Availability Zones for high availability

7. **Integrate with ELB**: Automatically register new instances with load balancer

8. **Optimize Costs**: Scale down during low demand to save infrastructure costs

**How ASG Works**

```
Auto Scaling Group Configuration:

Minimum Instances: 2  (Always run at least 2)
Desired Capacity: 4   (Target state)
Maximum Instances: 10 (Never exceed 10)

Current State:           Scale Out Trigger:       Scale In Trigger:
4 instances running  →   CPU > 70% for 5 min  →   CPU < 30% for 5 min
                         Add 2 instances          Remove 1 instance
```

**ASG Components**

1. **Launch Template/Configuration**: Defines what to launch (AMI, instance type, security groups, user data)

2. **Scaling Policies**: Rules that determine when to scale
   - **Target Tracking**: Maintain specific metric value (e.g., 50% CPU)
   - **Step Scaling**: Add/remove instances based on threshold breaches
   - **Scheduled Scaling**: Scale at specific times
   - **Predictive Scaling**: Uses ML to predict future traffic

3. **Health Checks**: Monitor instance health
   - EC2 Status Checks: Instance reachability
   - ELB Health Checks: Application-level health

4. **Cooldown Periods**: Prevent rapid scaling oscillations (default: 300 seconds)

### 7. Practical Examples - Creating Auto Scaling Group

**Scenario**: Create ASG for web application that scales based on CPU utilization

**Step 1: Create Launch Template**

```
AWS Console Steps:

1. Navigate to EC2 > Launch Templates > Create Launch Template

2. Configure Template:
   - Name: web-app-launch-template
   - Description: Template for web application servers
   - AMI: Select Amazon Linux 2023 or custom AMI
   - Instance Type: t2.micro
   - Key Pair: Select your key pair
   - Network Settings:
     - Security Group: web-sg
   
3. Advanced Details:
   - IAM Instance Profile: (if needed for AWS service access)
   - User Data:
     #!/bin/bash
     sudo yum update -y
     sudo yum install -y httpd
     sudo systemctl start httpd
     sudo systemctl enable httpd
     echo "<h1>Auto Scaled Server: $(hostname)</h1>" > /var/www/html/index.html

4. Create Launch Template
```

**Step 2: Create Auto Scaling Group**

```
1. Navigate to EC2 > Auto Scaling Groups > Create Auto Scaling Group

2. Choose Launch Template:
   - Name: web-app-asg
   - Launch Template: web-app-launch-template
   - Version: Latest

3. Configure Settings:
   - VPC: Select your VPC
   - Availability Zones: Select multiple AZs (ap-south-1a, ap-south-1b, ap-south-1c)
   - Subnets: Select private subnets in each AZ

4. Load Balancing (Optional but Recommended):
   - Attach to existing load balancer
   - Choose target group: web-servers-tg
   - Health Check Type: ELB
   - Health Check Grace Period: 300 seconds

5. Group Size and Scaling:
   - Desired Capacity: 2
   - Minimum Capacity: 1
   - Maximum Capacity: 6

6. Automatic Scaling (Optional - configure later):
   - Skip for now, will add scaling policies next

7. Add Notifications (Optional):
   - SNS Topic: Create or select topic for scaling events

8. Add Tags:
   - Key: Environment, Value: Production
   - Key: Application, Value: WebApp

9. Review and Create
```

**Step 3: Configure Scaling Policies**

**Target Tracking Scaling Policy** (Recommended):

```
1. Select ASG > Automatic Scaling > Create Dynamic Scaling Policy

2. Policy Type: Target Tracking Scaling

3. Configure:
   - Policy Name: cpu-target-tracking
   - Metric Type: Average CPU Utilization
   - Target Value: 50
   - Instance Warmup: 300 seconds

This policy maintains average CPU at 50%:
- If CPU > 50%: Add instances
- If CPU < 50%: Remove instances (respecting cooldown)
```

**Step Scaling Policy** (More Control):

```
1. Create CloudWatch Alarms first:

High CPU Alarm:
- Metric: EC2 > By Auto Scaling Group > CPUUtilization
- Condition: CPU > 70% for 2 consecutive periods (5 minutes)
- Action: Trigger scale out policy

Low CPU Alarm:
- Metric: CPUUtilization
- Condition: CPU < 30% for 2 consecutive periods (5 minutes)
- Action: Trigger scale in policy

2. Create Step Scaling Policy:

Scale Out Policy:
- Policy Name: scale-out-cpu-high
- Alarm: high-cpu-alarm
- Action: Add 2 instances when CPU > 70%
           Add 4 instances when CPU > 90%

Scale In Policy:
- Policy Name: scale-in-cpu-low
- Alarm: low-cpu-alarm
- Action: Remove 1 instance when CPU < 30%
```

**Scheduled Scaling Policy**:

```
For predictable traffic patterns:

1. Select ASG > Automatic Scaling > Create Scheduled Action

Morning Traffic Increase:
- Name: morning-scale-out
- Desired Capacity: 6
- Recurrence: 0 8 * * MON-FRI (8 AM weekdays)

Evening Scale Down:
- Name: evening-scale-in
- Desired Capacity: 2
- Recurrence: 0 20 * * * (8 PM daily)

Weekend Traffic:
- Name: weekend-scale
- Desired Capacity: 3
- Recurrence: 0 9 * * SAT,SUN
```

**Step 4: Test Auto Scaling**

**Test Scale Out**:

```bash
# SSH into one of the instances
ssh -i your-key.pem ec2-user@instance-ip

# Generate CPU load
sudo yum install -y stress
stress --cpu 8 --timeout 600

# Monitor ASG:
# 1. Watch CloudWatch metrics show CPU increasing
# 2. After 5 minutes of CPU > 70%, scaling activity triggers
# 3. New instances launch automatically
# 4. New instances register with load balancer after health checks pass
# 5. Load distributed across more instances, CPU decreases
```

**Test Scale In**:

```bash
# Stop stress test
# CPU utilization drops below 30%
# After cooldown period (5 minutes) and consistent low CPU:
# ASG terminates excess instances
# Minimum capacity maintained (never goes below minimum)
```

**Test Instance Failure (Self-Healing)**:

```bash
# Manually terminate one instance in ASG
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0

# ASG detects unhealthy instance
# Automatically launches replacement instance
# Desired capacity maintained
# New instance registers with load balancer after passing health checks
```

### 8. Trade-offs & Pitfalls

**ELB Considerations**

**Advantages**:
- Fully managed service (no infrastructure maintenance)
- Automatic scaling of load balancer capacity
- Integrated with AWS services (ACM for SSL, WAF for security)
- High availability by design

**Limitations**:
- Cannot assign static IP to ALB (use NLB for static IPs)
- ALB incurs per-hour and per-LCU (Load Balancer Capacity Unit) costs
- Cross-zone load balancing incurs data transfer charges
- Session persistence may cause uneven distribution

**Common ELB Mistakes**

1. **Security Group Misconfiguration**
   - **Problem**: Load balancer allows traffic, but instances block it
   - **Solution**: Instance security group must allow traffic from load balancer security group

2. **Health Check Endpoint Issues**
   - **Problem**: Health check path returns 404, all targets marked unhealthy
   - **Solution**: Ensure health check path exists and returns 200 status code

3. **Insufficient AZ Coverage**
   - **Problem**: Load balancer in only one AZ (single point of failure)
   - **Solution**: Always enable load balancer in at least 2 AZs

4. **Cross-Zone Load Balancing Disabled**
   - **Problem**: Uneven distribution when instances are not evenly distributed across AZs
   - **Solution**: Enable cross-zone load balancing (default for ALB, optional for NLB)

**ASG Considerations**

**Advantages**:
- Automatic cost optimization through scaling
- Self-healing infrastructure
- Predictable performance under variable load
- Integration with ELB for seamless traffic management

**Limitations**:
- Requires stateless application design or external session storage
- Scaling activities take time (instance launch: 2-5 minutes)
- Potential for oscillation if cooldown periods too short
- Maximum instance limits per region (soft limit, can be increased)

**Common ASG Mistakes**

1. **Incorrect Health Check Grace Period**
   - **Problem**: Instances terminated before application fully starts
   - **Solution**: Set grace period longer than application startup time (typically 300-600 seconds)

2. **Aggressive Scaling Policies**
   - **Problem**: Rapid scale out/in causing instability and cost spikes
   - **Solution**: Use appropriate thresholds and cooldown periods (minimum 300 seconds)

3. **No Minimum Capacity**
   - **Problem**: Setting minimum to 0 causes complete shutdown during low traffic
   - **Solution**: Always maintain minimum 1-2 instances for availability

4. **Ignoring Desired Capacity**
   - **Problem**: Manually changing desired capacity interferes with scaling policies
   - **Solution**: Let scaling policies manage desired capacity, only set min/max

5. **Single AZ Deployment**
   - **Problem**: No redundancy if AZ fails
   - **Solution**: Always distribute instances across at least 2 AZs

6. **Stateful Applications Without Session Management**
   - **Problem**: User sessions lost when instances scale in or fail
   - **Solution**: Use ElastiCache, DynamoDB, or RDS for session storage

### 9. Mental Models

**The Restaurant Analogy**

**Load Balancer = Host/Hostess**:
- Greets customers (incoming requests)
- Distributes customers evenly across tables (servers)
- Monitors table status (health checks)
- Redirects customers if a table is unavailable (unhealthy instance)

**Auto Scaling = Restaurant Staff Management**:
- **Slow Evening**: 2 waiters (minimum capacity)
- **Busy Lunch**: Automatically call in 5 more waiters (scale out)
- **After Rush**: Send extra staff home (scale in)
- **Predicted Rush**: Schedule extra staff for Friday nights (scheduled scaling)

**The Traffic Management System**

**Load Balancer = Traffic Police Officer**:
- Directs vehicles to different lanes/routes
- Monitors road conditions
- Blocks closed routes (unhealthy instances)
- Ensures smooth flow without congestion

**Auto Scaling = Dynamic Lane System**:
- Opens additional lanes during rush hour
- Closes lanes during low traffic
- Responds to accidents by rerouting
- Predicts traffic patterns and prepares accordingly

**The Water Distribution Network**

**Load Balancer = Water Distribution Valve**:
- Distributes water pressure across multiple pipes
- Detects pipe blockages
- Redirects flow to functioning pipes
- Maintains consistent pressure

**Auto Scaling = Reservoir System**:
- Adds pumps during high demand
- Reduces pumps during low demand
- Maintains minimum water supply always
- Responds to consumption patterns

### 10. Advanced Strategies

**Blue-Green Deployment with ALB**

```
Traditional Deployment (Risky):
1. Update instances in place
2. If issues arise, difficult to rollback

Blue-Green with ALB (Safe):
1. Current production: "Green" target group with v1.0
2. Create new "Blue" target group with v2.0
3. Test Blue target group thoroughly
4. ALB routes 100% traffic to Green
5. Gradually shift traffic: 10% Blue, 90% Green
6. Monitor metrics and errors
7. If successful: 100% Blue
8. If issues: Instant rollback to Green
9. Decommission Green after validation period
```

**Multi-Region Architecture**

```
Global Application Setup:

Region 1 (US-East):
- ALB: us-east-alb
- ASG: 3-10 instances
- Route 53: Primary region

Region 2 (EU-West):
- ALB: eu-west-alb
- ASG: 2-8 instances
- Route 53: Secondary region

Route 53 Health Checks:
- Monitors both ALBs
- Routes users to nearest healthy region
- Automatic failover if region unavailable
```

**Cost Optimization Strategies**

1. **Use Spot Instances in ASG**:
```
Launch Template:
- 50% On-Demand instances (baseline)
- 50% Spot instances (cost savings)
- Multiple instance types for spot diversity
- Spot instance interruption handling
```

2. **Right-Sizing**:
```
Monitor CloudWatch metrics:
- If CPU consistently < 30%, downsize instance type
- If CPU frequently > 80%, upsize instance type
- Update launch template with optimal instance type
```

3. **Scheduled Scaling for Predictable Patterns**:
```
Development Environment:
- Scale to 0 instances at 6 PM weekdays
- Scale to 2 instances at 8 AM weekdays
- Zero instances all weekend
- Save ~60% on compute costs
```

### 11. Integration Patterns

**ELB + ASG + RDS Architecture**

```
Internet
   ↓
Route 53 (DNS)
   ↓
Application Load Balancer
   ↓
┌──────────────────────────────────┐
│   Auto Scaling Group             │
│  ┌────┬────┬────┬────┬────┐      │
│  │EC2 │EC2 │EC2 │EC2 │EC2 │      │
│  └────┴────┴────┴────┴────┘      │
└──────────────────────────────────┘
   ↓
Amazon RDS (Database)
   ↓
ElastiCache (Session Storage)
```

**Microservices with Multiple Target Groups**

```
ALB Path-Based Routing:

/api/users/*    → User Service ASG (target-group-users)
/api/orders/*   → Order Service ASG (target-group-orders)
/api/products/* → Product Service ASG (target-group-products)
/*              → Frontend ASG (target-group-frontend)

Each microservice:
- Independent ASG with service-specific scaling policies
- Separate scaling based on service-specific metrics
```

### 12. Key Takeaways

**Elastic Load Balancer (ELB)**:

1. **Traffic Distribution**: Splits incoming traffic across multiple instances to prevent overload

2. **Three Types**:
   - **ALB**: Layer 7, HTTP/HTTPS, content-based routing, microservices
   - **NLB**: Layer 4, TCP/UDP, extreme performance, static IPs
   - **GWLB**: Layer 3, third-party security appliances

3. **High Availability**: Runs in multiple AZs, automatically handles failover

4. **Health Checks**: Continuously monitors instance health, routes only to healthy targets

5. **Single Access Point**: Provides one DNS endpoint for entire application infrastructure

**Auto Scaling Groups (ASG)**:

1. **Dynamic Scaling**: Automatically adjusts instance count based on demand metrics

2. **Cost Optimization**: Scales down during low traffic to reduce costs

3. **Self-Healing**: Automatically replaces failed or unhealthy instances

4. **Scaling Policies**:
   - **Target Tracking**: Maintain specific metric value (easiest)
   - **Step Scaling**: Add/remove specific counts at thresholds
   - **Scheduled**: Scale at predetermined times
   - **Predictive**: ML-based future demand prediction

5. **Integration**: Works seamlessly with ELB for traffic management

**Core Concepts**:

1. **Scalability**: Ability to handle increased load
   - Vertical: Bigger servers (limited)
   - Horizontal: More servers (unlimited)

2. **High Availability**: Minimize downtime through redundancy and multi-AZ deployment

3. **Elasticity**: Automatically adjust resources based on demand (ASG's superpower)

**Best Practices**:

1. **Always Multi-AZ**: Deploy load balancers and instances in at least 2 AZs

2. **Health Check Configuration**: Set appropriate intervals, timeouts, and thresholds

3. **Security Groups**: Load balancer → instances traffic flow properly configured

4. **Grace Periods**: Allow sufficient time for application startup before health checks

5. **Cooldown Periods**: Prevent scaling oscillations (minimum 300 seconds)

6. **Minimum Capacity**: Always maintain at least 1-2 instances for availability

7. **Stateless Design**: Store sessions externally (ElastiCache, DynamoDB) for scalability

8. **Monitoring**: Set up CloudWatch alarms for scaling events and target health

9. **Cost Management**: Use Spot instances, scheduled scaling, and right-sizing

10. **Testing**: Regularly test scaling policies and failover scenarios

**Production Checklist**:

- ✅ Load balancer enabled in at least 2 AZs
- ✅ Instances distributed across multiple AZs
- ✅ Health checks properly configured with correct paths
- ✅ Security groups allow load balancer → instance traffic
- ✅ ASG minimum capacity set appropriately (never 0 for production)
- ✅ Scaling policies configured with reasonable thresholds
- ✅ Cooldown periods prevent rapid scaling oscillations
- ✅ Health check grace period matches application startup time
- ✅ CloudWatch alarms set for critical metrics
- ✅ SNS notifications configured for scaling events
- ✅ Session storage externalized (not on instances)
- ✅ Regular testing of scaling behavior and failover
- ✅ Cost monitoring and optimization strategies in place
