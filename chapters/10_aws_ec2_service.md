## AWS EC2 Service (Elastic Compute Cloud)

### 1. Concept Overview

Amazon EC2 (Elastic Compute Cloud) is one of the most fundamental and widely-used AWS services. It provides resizable virtual servers, called instances, in the cloud. EC2 allows you to rent computing power on-demand without investing in physical hardware.

**What Problem This Solves:**

Traditional server infrastructure presents several challenges:

1. **High Upfront Costs**: Purchasing physical servers requires significant capital investment
2. **Capacity Planning Challenges**: Difficult to predict future resource needs accurately
3. **Maintenance Overhead**: Physical hardware requires space, power, cooling, and maintenance
4. **Scalability Limitations**: Adding capacity takes time (ordering, shipping, installation, configuration)
5. **Underutilization**: Servers often run below capacity, wasting money
6. **Geographic Limitations**: Physical servers are bound to one location

EC2 solves these problems by providing:
- Virtual servers available in minutes
- Pay-only-for-what-you-use pricing model
- Easy scalability (scale up or down as needed)
- Global availability across multiple regions
- No hardware maintenance responsibilities

**Why This Concept Exists:**

EC2 embodies the core principle of cloud computing: **treating infrastructure as code**. Instead of physical machines, you work with virtualized computing resources that can be:

- Provisioned instantly
- Configured programmatically
- Replicated across regions
- Terminated when no longer needed
- Managed through APIs and automation tools

This fundamental shift enables modern DevOps practices, continuous deployment, auto-scaling, and disaster recovery strategies that would be impossible or prohibitively expensive with traditional infrastructure.

### 2. Core Theory

**What is a Virtual Server?**

An EC2 instance is a virtual computer running on AWS's physical hardware. Think of it as a complete computer system with:
- Operating System (Linux, Windows, macOS)
- CPU (processor)
- Memory (RAM)
- Storage (hard drive)
- Network interface (for internet connectivity)

However, instead of a physical machine sitting in your office or data center, this computer exists as software running on AWS's powerful servers. You access it remotely over the internet.

**The Elastic in Elastic Compute Cloud:**

"Elastic" refers to the flexibility to:
- **Scale Vertically**: Change instance type (upgrade/downgrade CPU, RAM)
- **Scale Horizontally**: Launch multiple instances or terminate unused ones
- **Scale Geographically**: Deploy instances in different regions worldwide
- **Scale Storage**: Attach, resize, or detach storage volumes on demand

**EC2 Instance Lifecycle:**

An EC2 instance goes through several states:

1. **Pending**: Instance is being launched (allocating resources, booting OS)
2. **Running**: Instance is fully operational and accessible
3. **Stopping**: Shutting down gracefully (like pressing shutdown on a computer)
4. **Stopped**: Instance is powered off but preserved (you don't pay for compute, only storage)
5. **Terminated**: Instance is permanently deleted (all data on instance storage is lost)
6. **Rebooting**: Restarting the instance (similar to restarting your computer)

**Key Components of EC2:**

**1. Amazon Machine Image (AMI)**

An AMI is like a template or snapshot containing:
- Operating system (e.g., Amazon Linux, Ubuntu, Windows Server, Red Hat)
- Pre-installed software and configurations
- Permissions and settings

When you launch an instance, you choose an AMI that determines what operating system and software your virtual server will have.

Common AMI Options:
- Amazon Linux 2023 (AWS's optimized Linux distribution)
- Ubuntu Server
- Windows Server
- Red Hat Enterprise Linux
- Custom AMIs (you can create your own)

**2. Instance Types**

Instance types define the hardware specifications of your virtual server. AWS organizes them into families based on use cases:

**General Purpose (T, M series)**
- Balanced CPU, memory, and networking
- Suitable for: web servers, small databases, development environments
- Examples: t3.micro, t3.small, m5.large

**Compute Optimized (C series)**
- High-performance processors
- Suitable for: batch processing, media transcoding, high-traffic web servers
- Examples: c5.large, c6i.xlarge

**Memory Optimized (R, X series)**
- Large amounts of RAM
- Suitable for: in-memory databases, real-time analytics, caching
- Examples: r6g.16xlarge, x2idn.32xlarge

**Accelerated Computing (P, G series)**
- GPU-enabled for parallel processing
- Suitable for: machine learning, video rendering, graphics-intensive applications
- Examples: g5.12xlarge, p4d.24xlarge

**Storage Optimized (I, D series)**
- High sequential read/write to local storage
- Suitable for: data warehousing, distributed file systems
- Examples: i3.large, d3.xlarge

**Instance Type Naming Convention:**

Example: `t3.xlarge`
- **t**: Instance family (General Purpose, burstable performance)
- **3**: Generation number (newer = better performance/cost ratio)
- **xlarge**: Size (micro < small < medium < large < xlarge < 2xlarge < 4xlarge, etc.)

**3. Storage Options (EBS - Elastic Block Store)**

EC2 instances require storage for the operating system and data. AWS provides EBS volumes - virtual hard drives that attach to your instances.

Storage Types:
- **General Purpose SSD (gp3)**: Balanced performance for most workloads
- **Provisioned IOPS SSD (io2)**: High-performance for databases
- **Throughput Optimized HDD (st1)**: Low-cost for frequently accessed data
- **Cold HDD (sc1)**: Lowest cost for infrequently accessed data

Free Tier: 30GB of EBS General Purpose SSD storage per month

**4. Security Groups**

Security groups act as virtual firewalls controlling network traffic to/from your instances. They operate at the instance level and use **allow rules only** (no deny rules).

Key Concepts:
- **Inbound Rules**: Control incoming traffic (e.g., who can access your web server)
- **Outbound Rules**: Control outgoing traffic (e.g., your server accessing external APIs)
- **Stateful**: If you allow incoming traffic, the response is automatically allowed
- **Default Behavior**: All inbound traffic blocked, all outbound traffic allowed

Example Rules:
- Allow HTTP (Port 80) from anywhere (0.0.0.0/0) - for public website
- Allow SSH (Port 22) from specific IP - for remote management
- Allow HTTPS (Port 443) from anywhere - for secure web traffic

**5. Key Pairs**

Key pairs provide secure SSH access to Linux instances or decrypt Windows administrator passwords. They consist of:
- **Public Key**: Stored by AWS and placed on the instance
- **Private Key**: Downloaded once during creation (stored as .pem file)

You must keep the private key secure - it's like a password. If lost, you cannot recover it and must create new key pairs.

### 3. Practical Examples

**Launching Your First EC2 Instance:**

**Step 1: Navigate to EC2 Dashboard**

1. Log into AWS Console
2. Search for "EC2" in the services search bar
3. Click "EC2" (Virtual servers in the cloud)

**Step 2: Launch Instance**

Click the "Launch Instance" button to begin the configuration wizard.

**Step 3: Name and Tags**

Give your instance a meaningful name (e.g., "my-web-server")

**Step 4: Choose AMI**

Select an operating system:
- **Amazon Linux 2023**: AWS's optimized Linux distribution (Recommended for learning)
- **Ubuntu Server**: Popular Linux distribution
- **Windows Server**: For Windows-based applications
- **Red Hat Enterprise Linux**: Enterprise-grade Linux

Note: Look for the "Free tier eligible" label to avoid charges while learning.

**Step 5: Choose Instance Type**

Select hardware specifications:
- **t2.micro** or **t3.micro**: Free tier eligible
  - 1 vCPU (virtual CPU)
  - 1 GB RAM
  - Sufficient for learning, small websites, development

For production:
- **t3.small**: Small websites, blogs (2 vCPU, 2GB RAM)
- **m5.large**: E-commerce applications (2 vCPU, 8GB RAM)
- **g5.12xlarge**: Video rendering, ML training (48 vCPU, 192GB RAM, 4 GPUs)
- **r6g.16xlarge**: Real-time analytics, in-memory databases (64 vCPU, 512GB RAM)

**Step 6: Create/Select Key Pair**

1. Click "Create new key pair"
2. Name: Use instance name for consistency (e.g., "my-web-server-key")
3. Type: RSA (default)
4. Format:
   - **.pem** for Mac/Linux
   - **.ppk** for Windows (PuTTY)
5. Click "Create key pair"
6. File downloads automatically - **save it securely**

**Step 7: Network Settings (Security Group)**

Configure firewall rules:

**Default includes:**
- SSH (Port 22) - For remote access to your instance

**Add rules based on your use case:**
- HTTP (Port 80) - For hosting websites
- HTTPS (Port 443) - For secure websites
- Custom ports for specific applications

Example Configuration for Web Server:
```
Inbound Rules:
- Type: SSH, Protocol: TCP, Port: 22, Source: My IP (your IP address)
- Type: HTTP, Protocol: TCP, Port: 80, Source: Anywhere (0.0.0.0/0)
```

Security Warning: Allowing traffic from "Anywhere" (0.0.0.0/0) means the entire internet can attempt connections. This is acceptable for public web servers but risky for management ports like SSH.

**Step 8: Configure Storage**

Default: 8GB General Purpose SSD (gp3)
Free Tier: Up to 30GB allowed

You can increase this based on your needs:
- Operating system: ~3-5GB
- Application files: Varies
- Database storage: Varies
- Logs and temporary files: Plan accordingly

**Step 9: Advanced Details (Optional - User Data)**

User Data allows you to run scripts automatically when the instance starts. This is powerful for automation.

Example - Install Apache Web Server:

```bash
#!/bin/bash
# Update all packages
sudo yum update -y

# Install Apache web server
sudo yum install -y httpd

# Start Apache service
sudo systemctl start httpd

# Enable Apache to start on boot
sudo systemctl enable httpd

# Create a simple webpage
echo "<html><h1>Welcome to Apache Web Server on Amazon Linux 2!</h1></html>" > /var/www/html/index.html
```

This script:
1. Updates system packages
2. Installs Apache HTTP Server
3. Starts the web server
4. Configures it to start automatically on reboot
5. Creates a simple homepage

**Step 10: Launch Instance**

Review your configuration in the summary panel on the right, then click "Launch Instance"

Within seconds, your instance will be in "Pending" state, then transition to "Running"

**Step 11: Access Your Instance**

**Find Your Instance's IP Address:**

1. Go to EC2 Dashboard
2. Click "Instances (running)"
3. Select your instance
4. Find "Public IPv4 address" in the details panel

**Test the Web Server:**

If you included the User Data script:
1. Copy the public IP address
2. Open a web browser
3. Navigate to `http://[your-public-ip]`
4. You should see: "Welcome to Apache Web Server on Amazon Linux 2!"

**Connecting to Your Instance:**

**Method 1: EC2 Instance Connect (Browser-Based)**

Easiest method - no configuration required:

1. Select your instance in EC2 Dashboard
2. Click "Connect" button
3. Choose "EC2 Instance Connect" tab
4. Username: `ec2-user` (for Amazon Linux)
5. Click "Connect"

A new browser tab opens with terminal access to your instance.

**Method 2: SSH from Mac/Linux Terminal**

```bash
# Navigate to directory containing your key pair
cd ~/Downloads

# Set restrictive permissions on key file (required)
chmod 400 my-web-server-key.pem

# Connect to instance
ssh -i "my-web-server-key.pem" ec2-user@[your-public-ip]
```

Example:
```bash
ssh -i "my-web-server-key.pem" ec2-user@13.53.123.45
```

**Method 3: PuTTY on Windows**

1. Convert .pem to .ppk using PuTTYgen:
   - Open PuTTYgen
   - Click "Load" and select your .pem file
   - Click "Save private key"
   - Save as .ppk file

2. Configure PuTTY:
   - Host Name: `ec2-user@[your-public-ip]`
   - Port: 22
   - Connection → SSH → Auth: Browse and select your .ppk file
   - Optionally save this configuration for reuse

3. Click "Open" to connect

**Practical Example - Making Changes:**

Once connected via SSH, you can manage your instance like any Linux server:

```bash
# Check web server status
sudo systemctl status httpd

# Edit the homepage
sudo vi /var/www/html/index.html

# Restart Apache to apply changes
sudo systemctl restart httpd

# View system resources
htop

# Check disk usage
df -h

# View running processes
ps aux
```

### 4. Trade-offs & Pitfalls

**Cost Management:**

**Free Tier Limits:**
- 750 hours per month of t2.micro or t3.micro instances
- One instance running 24/7 = 720 hours (within free tier)
- Two instances running simultaneously = 1,440 hours (690 hours charged)

**Common Cost Pitfalls:**

1. **Forgetting to Stop/Terminate Instances**: Even stopped instances incur EBS storage charges
2. **Using Non-Free-Tier Instance Types**: Accidentally selecting t3.small instead of t3.micro
3. **Data Transfer Charges**: Transferring data out of AWS incurs charges
4. **Multiple Regions**: Running instances in multiple regions counts separately

**Best Practice:** Always terminate instances when done learning/testing. Set up billing alerts in AWS Billing Dashboard.

**Monitoring Costs:**

1. Navigate to "Billing and Cost Management" in AWS Console
2. Enable "Free Tier Usage Alerts"
3. View "Month-to-Date Costs" and "Forecast"
4. Download detailed cost reports

**Region-Specific Nature:**

EC2 is region-specific, meaning:
- Instances in `us-east-1` won't appear in `eu-north-1`
- AMIs, security groups, and key pairs are region-specific
- Switching regions in the console changes what you see

**Tip:** Use "Global View" in EC2 Dashboard to see resources across all regions at once.

**Security Group Considerations:**

**Common Mistakes:**

1. **Opening Port 22 (SSH) to 0.0.0.0/0**: Allows anyone to attempt SSH login
   - **Better:** Restrict to your IP address
   - **Best:** Use bastion hosts or AWS Systems Manager Session Manager

2. **Forgetting to Add Required Ports**: Website won't be accessible if you forget HTTP/HTTPS rules

3. **Confusing Inbound vs Outbound Rules**:
   - **Inbound**: Traffic TO your instance (e.g., users accessing your website)
   - **Outbound**: Traffic FROM your instance (e.g., your instance downloading updates)

**Security Group Limitations:**

- Only allow rules (no deny rules)
- Cannot block specific IPs directly (use Network ACLs for that)
- Changes apply immediately to all associated instances

**Instance State Management:**

**Stop vs Terminate:**

- **Stop**: Like shutting down your computer
  - Preserves instance configuration
  - Keeps attached EBS volumes
  - No compute charges (only storage charges)
  - Can start again later
  - Public IP address may change (use Elastic IP to prevent this)

- **Terminate**: Like deleting your computer
  - Permanently destroys the instance
  - Deletes instance store data
  - EBS volumes deleted unless configured to persist
  - Cannot be undone

**Performance Considerations:**

**T-Series Burstable Performance:**

T-series instances (t2, t3) use a credit system:
- Earn CPU credits when running below baseline
- Spend credits when CPU usage exceeds baseline
- Suitable for workloads with variable CPU usage
- Can exhaust credits under sustained high CPU load

For consistent high performance, use other instance families (M, C, R series).

**Network Performance:**

- Instance type determines network bandwidth
- Larger instances = better network performance
- Consider Enhanced Networking for high-throughput applications

### 5. Mental Models

**EC2 Instance as a Rental Computer:**

Think of launching an EC2 instance like renting a laptop:

- **AMI**: Choosing the laptop model and pre-installed software (Mac vs Windows, with Office vs without)
- **Instance Type**: Selecting specifications (processor speed, RAM amount, screen size)
- **Storage**: Choosing hard drive size
- **Security Group**: Setting up a password and firewall
- **Key Pair**: The physical key to unlock and access the laptop

When you terminate the instance, it's like returning the laptop - everything you didn't save elsewhere is gone.

**Security Groups as Bouncers:**

Imagine your EC2 instance is a nightclub:

- **Security Group**: The bouncer at the door
- **Inbound Rules**: The guest list (who can enter)
- **Outbound Rules**: Exit permissions (who can leave)
- **Stateful Nature**: If the bouncer lets someone in, they automatically get permission to leave

The bouncer (security group) checks every person (network packet) trying to enter or exit against the rules you've defined.

**Regions and Availability:**

Think of AWS regions like different cities:

- Your EC2 instance (nightclub) exists in one specific city (region)
- You can't see it when looking at a different city (region)
- To serve customers in multiple cities, you need to set up nightclubs in each city (launch instances in multiple regions)

**Vertical vs Horizontal Scaling:**

- **Vertical Scaling (Scale Up)**: Upgrading your single computer
  - Like upgrading from t3.micro to m5.large
  - More powerful, but limited by maximum instance size
  - Requires stopping and restarting the instance

- **Horizontal Scaling (Scale Out)**: Adding more computers
  - Launching multiple instances
  - Distributing traffic with load balancer
  - Unlimited scaling potential
  - No downtime during scaling

**Instance Lifecycle as Employee States:**

- **Pending**: New employee in onboarding
- **Running**: Active employee working
- **Stopping**: Employee giving two weeks' notice
- **Stopped**: Employee on unpaid leave (can return)
- **Terminated**: Employee permanently left the company

### 6. Key Takeaways

**Fundamental Concepts:**

1. **EC2 Provides Virtual Servers**: You're renting computing power, not buying physical hardware

2. **Pay-As-You-Go Pricing**: You only pay for what you use (typically per hour or per second)

3. **Quick Provisioning**: Launch instances in minutes vs. weeks for physical servers

4. **Flexibility**: Change instance types, add storage, modify security - all programmatically

**Instance Configuration:**

5. **AMI Selection Matters**: Choose the right operating system and pre-installed software for your use case

6. **Instance Type Determines Performance and Cost**: 
   - T-series: General purpose, burstable (good for learning and small websites)
   - M-series: Balanced performance (good for most applications)
   - C-series: Compute-intensive workloads
   - R-series: Memory-intensive applications
   - G/P-series: GPU-accelerated workloads

7. **Storage is Separate from Compute**: EBS volumes persist even when instances are stopped/terminated (if configured)

**Security Best Practices:**

8. **Security Groups are Firewalls**: 
   - Only allow rules (no deny)
   - All inbound blocked by default
   - All outbound allowed by default
   - Changes apply immediately

9. **Never Lose Your Private Key**: Downloaded only once during creation, cannot be retrieved later

10. **Principle of Least Privilege**: Only open ports that are absolutely necessary

11. **Restrict SSH Access**: Never allow SSH (port 22) from 0.0.0.0/0 in production

**Common Ports to Remember:**

- **22**: SSH (Linux remote access)
- **80**: HTTP (web traffic)
- **443**: HTTPS (secure web traffic)
- **3389**: RDP (Windows remote access)
- **3306**: MySQL database
- **5432**: PostgreSQL database

**Cost Optimization:**

12. **Use Free Tier Wisely**: 750 hours/month of t2.micro or t3.micro instances

13. **Stop Instances When Not in Use**: Stopped instances only incur storage charges

14. **Terminate Test Instances**: Don't forget about instances created for learning

15. **Consider Reserved Instances for Production**: Save up to 75% for long-term, predictable workloads

16. **Spot Instances for Flexible Workloads**: Save up to 90% for interruptible workloads

**Purchasing Options Comparison:**

- **On-Demand**: Pay by the hour, no commitment (most expensive, most flexible)
- **Reserved**: 1-3 year commitment (up to 75% discount)
- **Savings Plans**: Flexible commitment across instance families (similar discounts)
- **Spot**: Bid on unused capacity (up to 90% discount, can be interrupted)
- **Dedicated Hosts**: Physical server isolation (for compliance, licensing)

**Operational Excellence:**

17. **Automate with User Data**: Use startup scripts to configure instances automatically

18. **Use Tags for Organization**: Tag instances by project, environment, owner for better management

19. **Monitor with CloudWatch**: Track CPU, memory, disk, and network metrics

20. **Regular Backups**: Create AMIs of configured instances for quick recovery

21. **Region Selection**: Choose regions close to your users for lower latency

**Instance Management:**

22. **Access Methods**:
    - EC2 Instance Connect (browser-based, easiest)
    - SSH with key pair (traditional, flexible)
    - Systems Manager Session Manager (no open ports required)

23. **State Management**: Understand stop, start, reboot, and terminate actions

24. **Public IP Changes on Stop/Start**: Use Elastic IP if you need a consistent public IP address

**Use Case Selection Guide:**

- **Small Website/Blog**: t3.micro or t3.small
- **E-commerce Application**: m5.large or m5.xlarge  
- **Video Rendering**: g5.12xlarge or g5.24xlarge
- **Real-time Analytics**: r6g.16xlarge or x2idn.32xlarge
- **Development/Testing**: t3.micro or t3.small

**Pro Tips:**

25. **Global View**: Use EC2 Global View to see instances across all regions

26. **Multiple Instances from Same AMI**: Create custom AMIs to replicate configurations

27. **Elastic Load Balancing**: Distribute traffic across multiple instances for high availability

28. **Auto Scaling**: Automatically adjust instance count based on demand

29. **Instance Metadata**: Access instance information from within the instance itself

30. **CloudFormation/Terraform**: Use Infrastructure as Code to manage EC2 instances at scale

**Learning Path:**

- **Beginner**: Launch instances through console, understand basic concepts
- **Intermediate**: Use CLI, implement security groups, configure User Data
- **Advanced**: Auto Scaling, Load Balancing, Infrastructure as Code, monitoring and optimization

AWS EC2 is the foundation of cloud computing infrastructure. Mastering EC2 prepares you for understanding other AWS services, as many build upon these fundamental concepts of virtual computing, networking, and storage. Whether you're hosting a simple website or building a complex distributed application, EC2 provides the flexible, scalable computing power you need.
