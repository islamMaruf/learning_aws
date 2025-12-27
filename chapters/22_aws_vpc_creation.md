## AWS VPC Creation - Hands-On Tutorial

### 1. Concept Overview

This chapter provides a practical, step-by-step guide to creating a complete VPC environment in AWS. While the previous chapter covered theoretical concepts, this tutorial demonstrates the actual implementation process, configuration options, and best practices for setting up a functional VPC with public and private subnets, routing, and internet connectivity.

**What You'll Build:**
A production-ready VPC architecture including:
- Custom VPC with appropriate CIDR block
- Public and private subnets in a single availability zone
- Internet Gateway for public internet access
- Custom route tables with proper routing rules
- NAT Gateway for private subnet outbound connectivity
- Security groups for network security
- EC2 instances to verify connectivity

**Why This Practical Guide Matters:**
Understanding VPC concepts theoretically is important, but hands-on experience reveals:
- The actual configuration steps and their sequence
- Dependencies between components (e.g., IGW before routes)
- Default behaviors and automatic configurations
- Resource relationships and associations
- Verification and troubleshooting techniques
- Real-world decision points during setup

### 2. Core Theory

#### 2.1 VPC Creation Workflow

**Component Creation Order:**
The sequence matters because of dependencies:

1. **VPC** (Foundation)
   - Creates the isolated network space
   - Automatically creates main route table

2. **Subnets** (Network Segments)
   - Requires existing VPC
   - Tied to specific availability zones

3. **Internet Gateway** (Public Access)
   - Created independently
   - Must be attached to VPC

4. **Route Tables** (Traffic Direction)
   - Created within VPC context
   - Associated with specific subnets

5. **NAT Gateway** (Private Outbound)
   - Created in public subnet
   - Requires Elastic IP

6. **Security Groups** (Instance Firewall)
   - VPC-scoped resource
   - Applied to instances

7. **Resources** (EC2, RDS, etc.)
   - Launched into specific subnets
   - Use configured security groups

#### 2.2 Default vs Custom Resources

**Automatically Created Resources:**
When you create a VPC, AWS automatically creates:
- Main route table (default route table for VPC)
- Default security group (allows all outbound, denies all inbound)
- Default Network ACL (allows all inbound and outbound)

**What You Must Create:**
- Subnets (VPC has no subnets by default)
- Internet Gateway (separate resource)
- Custom route tables (for specific routing needs)
- NAT Gateway (if private subnets need internet access)
- Additional security groups (for granular control)

#### 2.3 Route Table Association Logic

**Main Route Table Behavior:**
- Any subnet without explicit route table association uses main route table
- Best practice: Keep main route table minimal (only local routes)
- Used by default for private subnets

**Custom Route Table Pattern:**
- Create custom route table for public subnets
- Add route to Internet Gateway
- Explicitly associate with public subnets
- Never modify main route table for public access

**Why This Matters:**
- New subnets automatically use main route table
- If main route table has IGW route, new subnets are accidentally public
- Explicit associations prevent unintended public exposure

#### 2.4 IP Address Assignment Concepts

**Automatic IP Assignment:**
When launching EC2 instances:
- Private IP: Always assigned from subnet CIDR
- Public IP: Optional, depends on subnet settings and instance configuration

**Public IP Options:**
- Auto-assign public IP (subnet setting): Temporary, changes on stop/start
- Elastic IP: Static, persists across instance lifecycle
- Neither: Instance has no public connectivity

**Private Subnet Instances:**
- Should disable auto-assign public IP
- Use NAT Gateway for outbound internet access
- Never directly accessible from internet

### 3. Practical Examples

#### 3.1 Step-by-Step VPC Creation

**Step 1: Create VPC**

Navigate to VPC console and create VPC:

```
Configuration:
- VPC name: myVPC
- IPv4 CIDR block: 10.0.0.0/16
- IPv6 CIDR block: No IPv6
- Tenancy: Default

Result:
- VPC created with 65,536 IP addresses
- Main route table automatically created
- VPC ID: vpc-xxxxx
```

**Visual Verification:**
```
Resource Map shows:
VPC: myVPC (10.0.0.0/16)
├── Subnets: 0
├── Route Tables: 1 (main)
└── Internet Gateways: 0
```

**CIDR Calculator Check:**
- 10.0.0.0/16 = 65,536 total IPs
- First usable: 10.0.0.1
- Last usable: 10.0.255.254
- Broadcast: 10.0.255.255

**Step 2: Create Subnets**

Create public subnet:

```
Configuration:
- VPC: myVPC
- Subnet name: Public Subnet
- Availability Zone: eu-north-1a (or your chosen AZ)
- IPv4 CIDR block: 10.0.1.0/24

Result:
- 256 IP addresses allocated (251 usable)
- Subnet exists in single AZ
- Currently uses main route table
- Subnet ID: subnet-xxxxx1
```

Create private subnet:

```
Configuration:
- VPC: myVPC
- Subnet name: Private Subnet
- Availability Zone: eu-north-1a (can be same or different)
- IPv4 CIDR block: 10.0.2.0/24

Result:
- 256 IP addresses allocated (251 usable)
- Independent from public subnet
- Also uses main route table initially
- Subnet ID: subnet-xxxxx2
```

**Visual Verification:**
```
VPC Resource Map now shows:
VPC: myVPC
├── Public Subnet (10.0.1.0/24)
└── Private Subnet (10.0.2.0/24)
```

**Subnet CIDR Verification:**
```
Public Subnet (10.0.1.0/24):
- Network: 10.0.1.0
- AWS Reserved: 10.0.1.0, 10.0.1.1, 10.0.1.2, 10.0.1.3
- Usable: 10.0.1.4 - 10.0.1.254
- Broadcast: 10.0.1.255
- Total usable: 251 IPs

Private Subnet (10.0.2.0/24):
- Network: 10.0.2.0
- AWS Reserved: 10.0.2.0, 10.0.2.1, 10.0.2.2, 10.0.2.3
- Usable: 10.0.2.4 - 10.0.2.254
- Broadcast: 10.0.2.255
- Total usable: 251 IPs
```

**Step 3: Create and Attach Internet Gateway**

Create Internet Gateway:

```
Configuration:
- Name: myIGW

Result:
- IGW created but detached (state: detached)
- IGW ID: igw-xxxxx
```

Attach to VPC:

```
Action: Attach to VPC
- Select VPC: myVPC

Result:
- IGW state changes to: attached
- IGW now associated with myVPC
- One VPC can have only one IGW
```

**Step 4: Create Custom Route Table**

Create route table for public subnet:

```
Configuration:
- Name: myRouteTable
- VPC: myVPC

Result:
- Custom route table created
- Initially contains only local route (10.0.0.0/16 → local)
- Not yet associated with any subnet
- Route Table ID: rtb-xxxxx
```

**Step 5: Configure Routes**

Add internet route to custom route table:

```
Action: Edit routes
Add route:
- Destination: 0.0.0.0/0
- Target: Internet Gateway → myIGW

Result:
Route Table now contains:
┌─────────────┬──────────┐
│ Destination │ Target   │
├─────────────┼──────────┤
│ 10.0.0.0/16 │ local    │
│ 0.0.0.0/0   │ igw-xxx  │
└─────────────┴──────────┘
```

**Route Interpretation:**
```
Traffic to 10.0.0.0/16:
- Stays within VPC (local)
- EC2 in public subnet can reach EC2 in private subnet

Traffic to 0.0.0.0/0 (everything else):
- Routes to Internet Gateway
- Enables public internet access
```

**Step 6: Associate Route Table with Subnet**

Associate custom route table with public subnet:

```
Action: Edit subnet associations
- Select: Public Subnet

Result:
- Public Subnet now uses myRouteTable
- Private Subnet still uses main route table
- Public Subnet has internet connectivity
```

**Visual Verification:**
```
VPC Resource Map shows:
VPC: myVPC
├── Public Subnet
│   └── myRouteTable → Internet Gateway
└── Private Subnet
    └── Main Route Table (local only)
```

**Step 7: Create NAT Gateway (Optional for Private Subnet Internet)**

Allocate Elastic IP:

```
Action: Allocate Elastic IP
Result:
- Elastic IP: 52.xxx.xxx.xxx
- Allocation ID: eipalloc-xxxxx
```

Create NAT Gateway:

```
Configuration:
- Name: myNATGW
- Subnet: Public Subnet (must be public)
- Elastic IP: Select allocated EIP

Result:
- NAT Gateway created in public subnet
- State: pending → available (takes 2-3 minutes)
- NAT Gateway ID: nat-xxxxx
```

Update private subnet route table:

```
Action: Edit main route table (used by private subnet)
Add route:
- Destination: 0.0.0.0/0
- Target: NAT Gateway → myNATGW

Result:
Main Route Table now contains:
┌─────────────┬──────────┐
│ Destination │ Target   │
├─────────────┼──────────┤
│ 10.0.0.0/16 │ local    │
│ 0.0.0.0/0   │ nat-xxx  │
└─────────────┴──────────┘
```

**Complete Architecture:**
```
Internet
    │
Internet Gateway (myIGW)
    │
┌───┴────────────────────────────┐
│ VPC: myVPC (10.0.0.0/16)       │
│                                 │
│  ┌─────────────────────────┐   │
│  │ Public Subnet           │   │
│  │ 10.0.1.0/24            │   │
│  │                         │   │
│  │  ┌──────────────┐      │   │
│  │  │ NAT Gateway  │      │   │
│  │  └──────────────┘      │   │
│  │         │               │   │
│  │  Route: 0.0.0.0/0→IGW  │   │
│  └─────────┼───────────────┘   │
│            │                    │
│  ┌─────────┴───────────────┐   │
│  │ Private Subnet          │   │
│  │ 10.0.2.0/24            │   │
│  │                         │   │
│  │  ┌──────────────┐      │   │
│  │  │ EC2 Instance │      │   │
│  │  └──────────────┘      │   │
│  │                         │   │
│  │  Route: 0.0.0.0/0→NAT  │   │
│  └─────────────────────────┘   │
└─────────────────────────────────┘
```

#### 3.2 Launching EC2 Instance in Custom VPC

**Step 1: Launch Instance**

Navigate to EC2 and launch instance:

```
Configuration:
- Name: myWebServer
- AMI: Amazon Linux 2023
- Instance Type: t2.micro
- Key Pair: Select or create
```

**Step 2: Network Settings**

Critical configuration:

```
Network Settings:
- VPC: myVPC (not default VPC)
- Subnet: Private Subnet
- Auto-assign public IP: Disable
- Security Group: Create or select
```

**Why Private Subnet for Web Server in This Example:**
This demonstrates:
- Instance gets private IP from subnet CIDR (10.0.2.x)
- No public IP assigned
- Can access internet via NAT Gateway (outbound only)
- Not directly accessible from internet
- Suitable for application/database servers

**For Actual Web Server:**
Would use:
- Subnet: Public Subnet
- Auto-assign public IP: Enable
- Security Group: Allow HTTP/HTTPS from 0.0.0.0/0

**Step 3: Verify IP Assignment**

After launch:

```
Instance Details:
- Private IP: 10.0.2.xxx (from private subnet CIDR)
- Public IP: None (as configured)
- VPC: myVPC
- Subnet: Private Subnet
```

**IP Assignment Logic:**
```
Instance launched in subnet 10.0.2.0/24
AWS assigns IP from usable range:
- Usable range: 10.0.2.4 - 10.0.2.254
- Assigned: 10.0.2.47 (example)
- Sequential assignment from available IPs
```

#### 3.3 Verification and Testing

**Test 1: Verify VPC Local Communication**

Launch second instance in public subnet:

```
Instance 2 Configuration:
- Name: myPublicInstance
- VPC: myVPC
- Subnet: Public Subnet
- Public IP: Enabled
```

Test connectivity:

```bash
# From public instance, ping private instance
ping 10.0.2.47

# Result: Success (both in same VPC)
# Route: 10.0.2.47 matches 10.0.0.0/16 → local
```

**Test 2: Verify Internet Access from Public Subnet**

```bash
# SSH into public instance
ssh -i key.pem ec2-user@public-ip

# Test internet connectivity
curl https://www.google.com

# Result: Success
# Route: 0.0.0.0/0 → Internet Gateway
```

**Test 3: Verify Private Subnet Internet Access via NAT**

```bash
# From public instance, connect to private instance
ssh 10.0.2.47

# From private instance, test outbound internet
curl https://www.google.com

# Result: Success (outbound only)
# Route: 0.0.0.0/0 → NAT Gateway → Internet Gateway

# Try to reach private instance from internet
# Result: Failure (no inbound route)
```

**Test 4: Verify Route Table Associations**

```
VPC Resource Map Visual Verification:

Public Subnet:
- Associated Route Table: myRouteTable
- Routes: local + Internet Gateway
- Instances have public IPs
- Internet accessible

Private Subnet:
- Associated Route Table: Main Route Table
- Routes: local + NAT Gateway
- Instances have private IPs only
- Outbound internet only
```

#### 3.4 Common Configuration Patterns

**Pattern 1: Development Environment (Single AZ, Cost-Optimized)**

```
VPC: dev-vpc (10.0.0.0/16)
├── Public Subnet: 10.0.1.0/24 (eu-north-1a)
│   ├── Bastion host (single t2.micro)
│   └── NAT Gateway (optional, or use NAT instance)
└── Private Subnet: 10.0.2.0/24 (eu-north-1a)
    ├── Application servers
    └── Development database

Cost Considerations:
- Single AZ: No redundancy needed for dev
- NAT Instance instead of NAT Gateway: ~$80/month savings
- Smaller instance types: t2.micro/small
```

**Pattern 2: Production Environment (Multi-AZ, High Availability)**

```
VPC: prod-vpc (10.0.0.0/16)

Availability Zone A:
├── Public Subnet: 10.0.1.0/24
│   ├── ALB (Application Load Balancer)
│   ├── NAT Gateway A
│   └── Bastion host (optional)
└── Private Subnet: 10.0.3.0/24
    ├── Application servers (auto-scaling group)
    └── RDS Primary

Availability Zone B:
├── Public Subnet: 10.0.2.0/24
│   ├── ALB (spans both AZs)
│   └── NAT Gateway B
└── Private Subnet: 10.0.4.0/24
    ├── Application servers (auto-scaling group)
    └── RDS Standby

Redundancy Features:
- ALB distributes across both AZs
- Each AZ has own NAT Gateway (no single point of failure)
- RDS Multi-AZ for database redundancy
- Auto-scaling across AZs
```

**Pattern 3: Three-Tier Architecture**

```
VPC: app-vpc (10.0.0.0/16)

Availability Zone A:
├── Public Subnet (10.0.1.0/24) - Web Tier
│   └── Nginx/Apache web servers
├── Private Subnet 1 (10.0.10.0/24) - App Tier
│   └── Application servers
└── Private Subnet 2 (10.0.20.0/24) - Data Tier
    └── Database servers

Security Groups:
Web Tier SG:
- Inbound: HTTP/HTTPS from 0.0.0.0/0
- Outbound: To App Tier SG

App Tier SG:
- Inbound: From Web Tier SG only
- Outbound: To Data Tier SG

Data Tier SG:
- Inbound: From App Tier SG only
- Outbound: Deny all
```

### 4. Trade-offs & Pitfalls

#### 4.1 Route Table Modification Mistakes

**Pitfall: Modifying Main Route Table**

```
❌ Wrong Approach:
- Modify main route table to add IGW route
- All current and future subnets become public
- Unintended exposure of private resources

✓ Correct Approach:
- Create custom route table for public subnets
- Leave main route table with only local routes
- Explicitly associate custom route table
```

**Real-World Scenario:**
```
Developer creates new private subnet for database
Main route table has IGW route (someone modified it)
New subnet automatically uses main route table
Database accidentally exposed to internet
Security breach occurs
```

**Prevention:**
- Never modify main route table for public access
- Document route table purposes
- Regular audits of route table associations

#### 4.2 Subnet CIDR Exhaustion

**Problem:**
```
Created VPC: 10.0.0.0/16 (65,536 IPs)
Created 100 subnets with /24 (256 IPs each)
Result: 25,600 IPs allocated, 40,000 remaining

But: Cannot create subnet in desired AZ range
Reason: Poor CIDR planning, fragmented allocation
```

**Better Planning:**
```
VPC: 10.0.0.0/16

Regional allocation strategy:
- 10.0.0.0/20 → AZ-A subnets (4,096 IPs)
- 10.0.16.0/20 → AZ-B subnets (4,096 IPs)
- 10.0.32.0/20 → AZ-C subnets (4,096 IPs)
- 10.0.48.0/20 → Reserved for expansion

Within each AZ:
- 10.0.0.0/24 → Public subnet
- 10.0.1.0/24 → Private app subnet
- 10.0.2.0/24 → Private data subnet
- 10.0.3.0/22 → Reserved (1,024 IPs)
```

#### 4.3 NAT Gateway Single Point of Failure

**Problem:**
```
Architecture:
- Public Subnet A (NAT Gateway)
- Private Subnet A → Routes to NAT Gateway in Public A
- Private Subnet B → Routes to NAT Gateway in Public A

Failure Scenario:
- AZ-A becomes unavailable
- NAT Gateway in AZ-A fails
- Private Subnet B loses internet access
- Cross-AZ dependency creates vulnerability
```

**Solution:**
```
High Availability Design:
- Public Subnet A: NAT Gateway A
- Private Subnet A → NAT Gateway A
- Public Subnet B: NAT Gateway B
- Private Subnet B → NAT Gateway B

Each private subnet uses NAT Gateway in same AZ
No cross-AZ dependencies
Higher cost but eliminates single point of failure
```

#### 4.4 Elastic IP Limit Exhaustion

**Problem:**
```
AWS Account Limit: 5 Elastic IPs per region (default)
NAT Gateways created: 3 (uses 3 EIPs)
Bastion hosts: 2 (uses 2 EIPs)
Total: 5 EIPs (at limit)

Need to create another NAT Gateway: ❌ Fails
Need to assign EIP to new resource: ❌ Fails
```

**Solutions:**
1. **Request limit increase:** AWS Support → Service Quotas
2. **Release unused EIPs:** Regular cleanup
3. **Share NAT Gateways:** Use fewer NAT Gateways (trade-off: availability)
4. **Alternative architectures:** VPC Endpoints, NAT instances

#### 4.5 Security Group vs NACL Confusion

**Pitfall: Forgetting Stateless Nature of NACLs**

```
Scenario: Custom NACL for subnet

NACL Configuration (❌ Wrong):
Inbound Rules:
- Rule 100: Allow TCP 80 from 0.0.0.0/0
- Rule 200: Allow TCP 443 from 0.0.0.0/0

Outbound Rules:
- Rule 100: Allow TCP 80 to 0.0.0.0/0
- Rule 200: Allow TCP 443 to 0.0.0.0/0

Result: HTTP requests work, but responses blocked!
Reason: Response traffic uses ephemeral ports (1024-65535)
```

**Correct NACL Configuration:**
```
Inbound Rules:
- Rule 100: Allow TCP 80 from 0.0.0.0/0
- Rule 200: Allow TCP 443 from 0.0.0.0/0
- Rule 300: Allow TCP 1024-65535 from 0.0.0.0/0 (ephemeral ports)

Outbound Rules:
- Rule 100: Allow TCP 80 to 0.0.0.0/0
- Rule 200: Allow TCP 443 to 0.0.0.0/0
- Rule 300: Allow TCP 1024-65535 to 0.0.0.0/0 (ephemeral ports)
```

**When to Use:**
- **Security Groups:** Primary instance-level security (use always)
- **NACLs:** Additional subnet-level security (use sparingly)
- **Both:** Defense in depth, but adds complexity

#### 4.6 Accidental Resource in Wrong Subnet

**Problem:**
```
Intended: Launch RDS database in private subnet
Actual: Launched in public subnet (wrong selection)
Result: Database has public IP, exposed to internet
Security Risk: Critical
```

**Prevention:**
- Clear naming conventions (public-subnet, private-subnet)
- Tag-based identification (Environment:prod, Tier:database)
- AWS Config rules to detect public databases
- Regular security audits
- Automation with Infrastructure as Code (IaC)

### 5. Mental Models

#### 5.1 VPC Setup as Building Construction

Think of VPC setup like building construction:

**Foundation (VPC):**
- First step: Lay foundation (create VPC)
- Defines total area available (CIDR block)
- Can't change foundation after construction begins

**Rooms (Subnets):**
- Divide foundation into rooms (create subnets)
- Each room has specific purpose (public/private)
- Room sizes planned during design (subnet CIDR)

**Doors and Hallways (Route Tables):**
- Connect rooms and outside world (configure routes)
- Some doors lead outside (IGW route)
- Some doors lead to other rooms (local route)
- Emergency exit (NAT Gateway)

**Security System (Security Groups & NACLs):**
- Building perimeter security (NACLs)
- Individual room locks (Security Groups)
- Multiple layers of protection

#### 5.2 Route Table Association as Traffic Cops

Route tables are like traffic cops directing traffic:

**Main Route Table:**
- Default traffic cop for all intersections (subnets)
- Conservative instructions: "Stay in neighborhood (local only)"
- New intersections automatically get this cop

**Custom Route Table:**
- Special traffic cop with different instructions
- Says: "Highway exit is that way (IGW route)"
- Assigned to specific intersections (subnet association)

**Why This Matters:**
- Want different traffic rules for different areas
- Explicit assignment ensures correct routing
- Prevents accidental misdirection

#### 5.3 Public IP as Phone Number

Think of IP addresses like phone numbers:

**Private IP (10.0.x.x):**
- Extension number within office (VPC)
- Everyone in office can reach you (local route)
- Outside world can't call directly
- Always assigned, never changes

**Public IP (Auto-assigned):**
- Temporary phone number
- Changes when you restart phone (stop/start instance)
- Outside world can reach you
- Provided by phone company (AWS)

**Elastic IP:**
- Personal phone number you own
- Doesn't change even if you switch phones
- You pay monthly fee (AWS charges)
- Can transfer between phones (reassign to instances)

**NAT Gateway:**
- Receptionist forwarding outbound calls
- Private extensions can make outside calls
- Outside world can't call in directly
- One-way communication

### 6. Key Takeaways

1. **Component creation order matters** - VPC first, then subnets, then networking components (IGW, NAT), following dependency chain.

2. **Main route table is automatic** - Created with VPC, used by default for subnets without explicit route table association.

3. **Never modify main route table for public access** - Create custom route tables for public subnets to prevent accidental exposure.

4. **Internet Gateway must be attached** - Creating IGW is not enough; must explicitly attach to VPC before use.

5. **Subnet associations are explicit** - Subnets must be explicitly associated with custom route tables; otherwise use main route table.

6. **NAT Gateway requires Elastic IP** - Must allocate EIP before creating NAT Gateway; EIP is assigned to NAT Gateway.

7. **NAT Gateway lives in public subnet** - Despite serving private subnets, NAT Gateway must be placed in public subnet with IGW route.

8. **Each subnet is in one AZ** - Cannot span availability zones; plan multi-AZ architectures with multiple subnets.

9. **5 IPs reserved per subnet** - Always account for AWS reserved addresses when sizing subnets (network, router, DNS, reserved, broadcast).

10. **Visual resource map is invaluable** - AWS VPC console resource map shows entire architecture and relationships at a glance.

11. **Instance subnet determines network behavior** - Resources inherit network characteristics from their subnet (public/private access).

12. **Auto-assign public IP is subnet-level setting** - Can be overridden at instance launch, but subnet setting is default.

13. **Security groups must allow traffic** - Even with proper routing, security groups must permit traffic for connectivity.

14. **CIDR blocks must be planned carefully** - Cannot change VPC CIDR after creation; overestimate requirements for growth.

15. **Test connectivity systematically** - Verify local (VPC), outbound (NAT/IGW), and inbound (IGW) connectivity separately.

16. **High availability requires redundancy** - Multi-AZ design with multiple NAT Gateways and subnets prevents single points of failure.

17. **Cost optimization possible** - Development environments can use single AZ and NAT instances instead of NAT Gateways.

18. **Route table precedence matters** - Most specific route wins; understand CIDR matching for troubleshooting.

19. **Documentation prevents mistakes** - Clear naming, tagging, and documentation reduce configuration errors.

20. **Infrastructure as Code recommended** - Manual setup teaches concepts, but IaC (Terraform, CloudFormation) ensures consistency and repeatability for production.
