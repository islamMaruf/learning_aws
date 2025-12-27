## AWS AMI - Amazon Machine Image

### 1. Concept Overview

**What Problem Does AMI Solve?**

Amazon Machine Images (AMIs) solve the challenge of rapidly deploying consistent, pre-configured EC2 instances. Instead of manually installing and configuring operating systems, applications, and dependencies every time you launch an instance, AMIs provide ready-to-use templates that contain all necessary software and settings.

**Why This Concept Exists**

In modern cloud infrastructure, several critical needs arise:
- **Rapid Deployment**: Launch multiple identical instances quickly for scaling
- **Configuration Consistency**: Ensure all instances have the same software versions and settings
- **Disaster Recovery**: Quickly recreate failed instances with exact configurations
- **Environment Replication**: Clone production environments for testing and development
- **Golden Image Strategy**: Maintain standardized, pre-hardened server configurations

AMIs act as snapshots or blueprints of fully configured systems, enabling infrastructure as code principles and eliminating "configuration drift" where servers diverge from their intended state over time.

### 2. Core Theory

**Definition**

An Amazon Machine Image (AMI) is a pre-configured template that provides all information required to launch an EC2 instance in AWS. It serves as the starting point for creating virtual servers in the cloud.

**Components of an AMI**

An AMI includes:

1. **Root Volume Template**: Contains the operating system, application server, and applications
2. **Launch Permissions**: Controls which AWS accounts can use the AMI
3. **Block Device Mapping**: Specifies volumes to attach to the instance at launch time
4. **Architecture**: x86_64 or ARM64 processor architecture
5. **Virtualization Type**: HVM (Hardware Virtual Machine) or PV (Paravirtual)

**How AMIs Work: Step-by-Step**

1. **Base Configuration**: Start with a running EC2 instance or select an existing AMI

2. **Customization**: Install applications, configure settings, apply security patches, add custom scripts

3. **Image Creation**: Create an AMI from the configured instance, capturing all:
   - Operating system state
   - Application installations
   - System configurations
   - File system contents
   - Attached EBS volume snapshots

4. **Storage**: AMI metadata and EBS snapshots are stored in S3

5. **Launch**: Use the AMI to launch new instances with identical configuration

6. **Replication**: AMI can be copied to other regions for geographic distribution

**Types of AWS AMIs**

**1. Public AMIs**
- **Availability**: Accessible to all AWS users
- **Use Cases**: 
  - Development and testing with standard operating systems
  - Learning and experimentation
  - Quick proof-of-concept deployments
- **Examples**: 
  - Amazon Linux 2023
  - Ubuntu Server 22.04
  - Red Hat Enterprise Linux
  - Windows Server 2022
- **Considerations**: Verify publisher and check for security hardening before production use

**2. Private AMIs**
- **Availability**: Only visible to the creating AWS account or specifically shared accounts
- **Use Cases**:
  - Production workloads with proprietary software
  - Custom security configurations
  - Company-specific standardized builds
  - Sensitive applications not suitable for public sharing
- **Benefits**:
  - Full control over distribution
  - Intellectual property protection
  - Compliance with security policies

**3. AWS Marketplace AMIs (Paid AMIs)**
- **Availability**: Third-party vendors provide pre-configured solutions
- **Use Cases**:
  - Enterprise software (databases, monitoring tools)
  - Pre-built application stacks (LAMP, MEAN, WordPress)
  - Security and compliance solutions (firewalls, vulnerability scanners)
  - Specialized software (SAP, Oracle databases)
- **Pricing Models**:
  - Hourly usage fees (on top of EC2 instance costs)
  - Annual subscriptions
  - BYOL (Bring Your Own License)

**4. Community AMIs**
- **Availability**: Shared by AWS community members
- **Use Cases**: Open-source projects, community-maintained configurations
- **Caution**: Thoroughly vet these AMIs for security before use

### 3. Practical Examples

**Use Case 1: LAMP Stack Deployment via Marketplace AMI**

**Scenario**: Deploying a PHP-based web application requiring Apache, MySQL, and PHP

**Traditional Approach**:
```bash
# Manual installation (time-consuming and error-prone)
sudo yum update -y
sudo yum install httpd -y
sudo yum install mysql-server -y
sudo yum install php php-mysql -y
# Configure Apache
# Configure MySQL
# Set up security settings
# Total time: 2-3 hours
```

**Using Marketplace AMI**:
```
1. Navigate to EC2 Console > AMIs > AWS Marketplace
2. Search "LAMP Stack"
3. Select certified LAMP Stack AMI
4. Launch instance
5. Application ready in 5 minutes
```

**Benefits**:
- **Rapid Deployment**: Pre-configured stack ready immediately
- **Scalability**: Quickly launch multiple instances for load balancing
- **Cost Efficiency**: Pay only for infrastructure usage plus software licensing
- **Maintenance**: Vendor provides updated AMIs with security patches

**Use Case 2: Creating Custom AMI for Production Web Server**

**Scenario**: Standardizing web server configuration across development, staging, and production

```bash
# Step 1: Launch base EC2 instance (Amazon Linux 2023)
# Step 2: Install and configure application

# Update system
sudo yum update -y

# Install web server
sudo yum install nginx -y

# Install application dependencies
sudo yum install nodejs npm -y

# Install monitoring agent
wget https://inspector-agent.amazonaws.com/linux/latest/install
sudo bash install

# Configure application
sudo cp /path/to/app/config /etc/myapp/config.json
sudo systemctl enable nginx
sudo systemctl enable myapp

# Security hardening
sudo yum install fail2ban -y
sudo systemctl enable fail2ban

# Step 3: Clean up before AMI creation (CRITICAL)
sudo rm -rf ~/.bash_history
sudo rm -rf ~/.ssh/authorized_keys
sudo rm -rf /var/log/*
sudo rm -rf /tmp/*
sudo history -c
```

**Cleanup Script for AMI Preparation**:
```bash
#!/bin/bash
# cleanup_for_ami.sh
# Remove sensitive information before creating AMI

echo "Starting AMI cleanup process..."

# Remove SSH keys
rm -rf ~/.ssh/authorized_keys
echo "SSH keys removed"

# Clear user credentials and history
rm -rf ~/.aws/credentials
rm -rf ~/.git-credentials
rm -rf ~/.bash_history
echo "User credentials cleared"

# Clean system logs
sudo rm -rf /var/log/*
echo "System logs cleaned"

# Remove temporary files
sudo rm -rf /tmp/*
sudo rm -rf /var/tmp/*
echo "Temporary files removed"

# Remove user accounts (if created during setup)
sudo deluser tempuser --remove-home
echo "Temporary user accounts removed"

# Lock root account (security best practice)
sudo passwd -l root
echo "Root account locked"

# Clear command history
history -c
echo "Command history cleared"

echo "Cleanup complete! Ready for AMI creation"
```

**Create AMI via AWS Console**:
```
1. Select configured EC2 instance
2. Actions > Image and templates > Create Image
3. Provide image name: "prod-web-server-v1.0"
4. Add description: "Production web server with Node.js, Nginx, monitoring"
5. Enable "No reboot" (optional, for zero-downtime)
6. Add tags for organization
7. Create image
```

**Use Case 3: Blue-Green Deployment with AMIs**

```
Current Production (Green):
- AMI: prod-app-v1.5
- Instances: 10 in Auto Scaling Group

New Version (Blue):
1. Launch new instance from prod-app-v1.5
2. Deploy v2.0 application code
3. Test thoroughly
4. Create new AMI: prod-app-v2.0
5. Launch parallel Auto Scaling Group with v2.0 AMI
6. Switch load balancer traffic to blue environment
7. Monitor for issues
8. Decommission green environment or keep for rollback
```

### 4. Trade-offs & Pitfalls

**AMI Creation: Launch Template vs. Create Image**

| Aspect | Create Image (AMI) | Launch Template |
|--------|-------------------|-----------------|
| **Purpose** | Captures full instance state | Defines launch parameters |
| **Contains** | OS, apps, data, configurations | Instance type, AMI ID, security groups, user data |
| **Use Case** | Replicate exact server state | Standardize launch configurations |
| **Flexibility** | Fixed configuration | Can specify multiple AMI choices |
| **Versioning** | New AMI for each version | Template versions for different configs |

**When to Use Each**:
- **Create Image**: You need to preserve the exact state of a configured server
- **Launch Template**: You want to standardize launch parameters but may use different AMIs

**Common Mistakes**

1. **Forgetting to Clean Sensitive Data**
   - **Problem**: AMI contains SSH keys, credentials, personal information
   - **Risk**: Security breach if AMI is shared or made public
   - **Solution**: Always run cleanup script before creating AMI

2. **Creating AMI from Instance with Mounted EBS Volumes**
   - **Problem**: Additional EBS volumes are snapshotted, increasing AMI size and cost
   - **Solution**: Unmount unnecessary volumes before creating AMI

3. **No Naming Convention**
   - **Problem**: Hundreds of AMIs with unclear purposes
   - **Solution**: Use consistent naming: `{app}-{environment}-{version}-{date}`
     - Example: `webapp-prod-v2.1-20250115`

4. **Not Deregistering Old AMIs**
   - **Problem**: Accumulating AMI storage costs (snapshots remain in S3)
   - **Solution**: Implement AMI lifecycle policy, deregister outdated AMIs

5. **Sharing AMIs Without Encryption**
   - **Problem**: Cannot share encrypted AMIs directly across accounts (without key sharing)
   - **Solution**: For cross-account sharing, either:
     - Share KMS key permissions
     - Create unencrypted copy for sharing
     - Use AWS Marketplace private offerings

6. **Ignoring AMI Region Limitations**
   - **Problem**: AMIs are region-specific and cannot be used in other regions
   - **Solution**: Copy AMIs to all required regions for multi-region deployments

**Scalability Considerations**

- **AMI Size**: Large AMIs (>50GB) increase launch time
- **EBS Snapshot Costs**: Each AMI has underlying snapshots that incur storage costs
- **Copy Time**: Copying AMIs across regions takes time proportional to size
- **Version Management**: Many AMI versions can become difficult to track

**Performance Implications**

- **Launch Time**: Larger AMIs take longer to instantiate
- **EBS-Optimized**: AMIs should be created from EBS-optimized instances for consistent performance
- **Instance Store vs. EBS-Backed**: EBS-backed AMIs (most common) have slightly slower launch times but better durability

### 5. Mental Models

**The Photography Analogy**

Think of AMIs like photographs:
- **Snapshot in Time**: Captures exact state at a moment
- **Copies**: Can create unlimited instances from one AMI
- **Albums (Regions)**: Photos in one album (region) need to be copied to another album (region) to be available there
- **Negative (Snapshot)**: The underlying EBS snapshot is like a photographic negative that produces the image

**The Cookie Cutter Model**

- **Template**: AMI is the cookie cutter shape
- **Dough**: AWS infrastructure provides the resources
- **Cookies**: Each EC2 instance is a cookie created from the template
- **Customization**: Before cutting, you prepare the perfect dough (configure instance); then cut many identical cookies (launch instances)

**The Software Installation Disc Concept**

- **Installation Media**: AMI is like a bootable USB or DVD
- **Install Process**: Launching an instance is like installing OS from disc
- **Custom Disc**: Creating custom AMI is like creating a customized installation disc with pre-installed software
- **Distribution**: Sharing AMI is like distributing installation media

### 6. Advanced AMI Strategies

**EC2 Image Builder: Automated AMI Creation**

EC2 Image Builder automates the creation, testing, and deployment of AMIs with:

**Key Features**:
- **Automated Pipelines**: Schedule AMI builds (daily, weekly, monthly)
- **Compliance Testing**: Run automated tests before finalizing AMI
- **Security Patching**: Automatically apply security updates
- **Cross-Region Distribution**: Automatically copy to specified regions
- **Version Control**: Maintain multiple AMI versions with metadata
- **Zero Cost**: Free service (only pay for underlying resources)

**Image Builder Pipeline Example**:
```
1. Source Image: Amazon Linux 2023 base AMI
2. Build Components:
   - Install security patches
   - Install application dependencies (Node.js, Nginx)
   - Configure system settings
   - Install monitoring agents
   - Run security hardening scripts
3. Test Components:
   - Verify software versions
   - Check security configurations
   - Run application smoke tests
4. Distribution:
   - Create AMI in primary region (us-east-1)
   - Copy to secondary regions (eu-west-1, ap-south-1)
   - Tag with version and build date
5. Schedule: Run every Monday at 2:00 AM UTC
```

**Creating Image Builder Pipeline**:
```
1. Navigate to EC2 Console > Image Builder > Create Image Pipeline
2. Define pipeline name: "prod-webserver-pipeline"
3. Select base image: Amazon Linux 2023
4. Add build components:
   - AWS managed: "update-linux" (security patches)
   - Custom: "install-app-dependencies"
5. Define build instance type: t3.medium
6. Add test components:
   - Custom: "test-application-startup"
7. Configure distribution:
   - Regions: us-east-1, eu-west-1
   - Launch permissions: Private (your account only)
8. Set schedule: Rate - every 7 days
9. Configure SNS notifications for build status
10. Review and create pipeline
```

**Golden AMI Strategy**

Organizations maintain "Golden AMIs" as approved, hardened base images:

```
Golden AMI Hierarchy:
├── Base Golden AMI (OS + Security Hardening)
│   ├── Web Server Golden AMI (Base + Nginx/Apache)
│   │   └── Application AMI (Web Server + App Code)
│   ├── Database Golden AMI (Base + DB Software)
│   └── API Server Golden AMI (Base + API Framework)
```

**AMI Sharing Strategies**

**Within Organization**:
```
1. Central IT creates Golden AMIs in master account
2. Share AMIs with member accounts:
   - Select AMI > Actions > Edit AMI Permissions
   - Add AWS account IDs
   - Grant launch permissions
3. Member accounts can launch instances but not modify AMI
```

**Cross-Account with Launch Permissions**:
```
# Share AMI with specific account
aws ec2 modify-image-attribute \
    --image-id ami-1234567890abcdef0 \
    --launch-permission "Add=[{UserId=123456789012}]"

# Make AMI public (use with extreme caution)
aws ec2 modify-image-attribute \
    --image-id ami-1234567890abcdef0 \
    --launch-permission "Add=[{Group=all}]"
```

**AMI Lifecycle Management**

```bash
# Automated AMI cleanup script
#!/bin/bash
# Delete AMIs older than 90 days

RETENTION_DAYS=90
CUTOFF_DATE=$(date -d "$RETENTION_DAYS days ago" +%Y-%m-%d)

# List all owned AMIs
aws ec2 describe-images --owners self --query 'Images[*].[ImageId,Name,CreationDate]' --output text | \
while read ami_id ami_name creation_date; do
    if [[ "$creation_date" < "$CUTOFF_DATE" ]]; then
        echo "Deregistering old AMI: $ami_id ($ami_name) created on $creation_date"
        
        # Deregister AMI
        aws ec2 deregister-image --image-id $ami_id
        
        # Delete associated snapshots
        snapshot_ids=$(aws ec2 describe-snapshots --owner-ids self \
            --filters "Name=description,Values=*$ami_id*" \
            --query 'Snapshots[*].SnapshotId' --output text)
        
        for snapshot_id in $snapshot_ids; do
            echo "Deleting snapshot: $snapshot_id"
            aws ec2 delete-snapshot --snapshot-id $snapshot_id
        done
    fi
done
```

### 7. AMI Security Best Practices

**Before Creating AMI**:
1. ✅ Remove all SSH private keys
2. ✅ Delete bash history and command logs
3. ✅ Clear temporary files and caches
4. ✅ Remove AWS credentials and access keys
5. ✅ Delete application logs containing sensitive data
6. ✅ Reset configuration files with sensitive information
7. ✅ Remove temporary user accounts
8. ✅ Lock or disable root account
9. ✅ Verify no sensitive data in home directories
10. ✅ Scan for accidentally committed secrets

**After Creating AMI**:
1. ✅ Test AMI by launching instance and verifying functionality
2. ✅ Scan launched instance for security vulnerabilities
3. ✅ Apply appropriate tags (environment, version, owner)
4. ✅ Set proper launch permissions
5. ✅ Document AMI contents and configuration
6. ✅ Enable encryption for sensitive workloads

**Encryption Considerations**:
- Encrypted AMIs provide data-at-rest protection
- Can only share encrypted AMIs with accounts that have access to encryption key
- Copy operation can add encryption to previously unencrypted AMI

### 8. Key Takeaways

1. **Template-Based Deployment**: AMIs provide pre-configured templates for rapid, consistent EC2 instance launches

2. **Three Main Types**: 
   - Public AMIs for standard configurations
   - Private AMIs for proprietary setups
   - Marketplace AMIs for third-party solutions

3. **Components**: AMIs include OS, applications, configurations, and EBS volume snapshots

4. **Creation Process**: Install software → Configure system → Clean sensitive data → Create image

5. **Security Critical**: Always remove sensitive information before creating AMIs, especially if sharing

6. **Region-Specific**: AMIs exist in specific regions and must be copied for multi-region use

7. **Cleanup Script**: Mandatory step to remove credentials, logs, and personal data before AMI creation

8. **Launch Template vs. AMI**: 
   - AMI captures system state
   - Launch Template defines launch parameters

9. **EC2 Image Builder**: Automate AMI creation, testing, and distribution with scheduled pipelines

10. **Lifecycle Management**: Implement policies to deregister old AMIs and delete associated snapshots to control costs

11. **Golden AMI Strategy**: Maintain approved, hardened base images for organizational standards

12. **Use Cases**: Blue-green deployments, disaster recovery, environment replication, auto-scaling

**Production Checklist**:
- ✅ Establish AMI naming convention
- ✅ Create and run cleanup script before AMI creation
- ✅ Tag AMIs with metadata (version, date, purpose)
- ✅ Implement automated AMI creation with Image Builder
- ✅ Set up AMI lifecycle management for cost control
- ✅ Test AMIs thoroughly before production use
- ✅ Document AMI contents and configurations
- ✅ Enable encryption for sensitive workloads
- ✅ Copy critical AMIs to multiple regions
- ✅ Regularly update AMIs with security patches
