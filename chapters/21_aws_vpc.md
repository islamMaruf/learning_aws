## AWS Virtual Private Cloud (VPC)

### 1. Concept Overview

AWS Virtual Private Cloud (VPC) is a foundational networking service that allows you to create an isolated, private network within the AWS cloud infrastructure. VPC provides you with complete control over your virtual networking environment, including IP address ranges, subnets, route tables, and network gateways.

**The Problem VPC Solves:**
- Shared network infrastructure exposes resources to potential security risks
- Limited control over network configuration in default environments
- Need for isolation between different applications and workloads
- Compliance requirements demanding private network segmentation
- Complex multi-tier application architectures requiring network-level separation

**Why VPC Exists:**
Without VPC, all AWS resources would exist on shared network infrastructure where multiple customers' resources coexist on the same network plane. This creates security concerns, limits customization, and makes it difficult to implement enterprise-grade network architectures. VPC provides the isolation, security, and control necessary for production workloads by giving you your own private network space within AWS cloud infrastructure.

**Universal Concept:**
While this chapter focuses on AWS VPC, the concept exists across all major cloud platforms with different names:
- AWS: Virtual Private Cloud (VPC)
- Azure: Virtual Network (VNet)
- Google Cloud: Virtual Private Cloud (VPC)

The core concepts remain consistent across platforms, making this knowledge transferable.

### 2. Core Theory

#### 2.1 VPC Fundamentals

**Definition:**
A VPC is a logically isolated section of the AWS cloud where you launch AWS resources in a virtual network that you define. You have complete control over your virtual networking environment.

**Key Characteristics:**
- Region-specific: Each VPC exists within a single AWS region
- Logically isolated: Your VPC is isolated from other VPCs and AWS accounts
- Customizable: Full control over IP addressing, routing, and security
- Scalable: Can be expanded or modified as requirements change

#### 2.2 AWS Regions and Availability Zones

Understanding the AWS infrastructure hierarchy is crucial for VPC design:

**Regions:**
- Geographic locations where AWS operates data centers (e.g., Mumbai, Stockholm, Virginia)
- Each region is completely independent and isolated
- Denoted as: ap-south-1 (Mumbai), eu-north-1 (Stockholm), us-east-1 (Virginia)
- Resources are deployed to specific regions

**Availability Zones (AZs):**
- Physically separate data centers within a region
- Provides redundancy and fault tolerance
- Named with region code + letter: ap-south-1a, ap-south-1b, ap-south-1c
- Connected via low-latency links within the region
- Protection against single point of failure

**Example Hierarchy:**
```
Mumbai Region (ap-south-1)
├── Availability Zone A (ap-south-1a) - Data Center 1
├── Availability Zone B (ap-south-1b) - Data Center 2
└── Availability Zone C (ap-south-1c) - Data Center 3
```

**Purpose of Multiple AZs:**
- Eliminate single points of failure
- Protect against power outages
- Provide disaster recovery capability
- Enable high availability architectures

#### 2.3 CIDR Blocks and IP Addressing

**CIDR (Classless Inter-Domain Routing):**
A method for allocating IP addresses and routing IP packets. CIDR notation specifies an IP address range using a base IP and prefix length.

**CIDR Format:**
```
10.0.0.0/16
│      │  └─ Prefix length (number of fixed network bits)
│      └──── IP address
└─────────── Network portion
```

**How CIDR Works:**
- IPv4 addresses are 32 bits total (4 octets of 8 bits each)
- Prefix length (/16, /24, /28) indicates how many bits are fixed (network portion)
- Remaining bits are available for host addresses

**Common CIDR Blocks:**

| CIDR Block | Prefix | Available IPs | Use Case |
|------------|--------|---------------|----------|
| 10.0.0.0/16 | /16 | 65,536 | Large VPC |
| 10.0.0.0/20 | /20 | 4,096 | Medium subnet |
| 10.0.0.0/24 | /24 | 256 | Small subnet |
| 10.0.0.0/28 | /28 | 16 | Minimal subnet |

**VPC CIDR Constraints:**
- Minimum: /28 (16 IP addresses)
- Maximum: /16 (65,536 IP addresses)
- Cannot be changed after VPC creation (but can add secondary CIDR blocks)

**CIDR Block Example:**
```
VPC: 10.0.0.0/16 (65,536 total IPs)
├── Public Subnet:  10.0.1.0/24 (256 IPs)
├── Private Subnet: 10.0.2.0/24 (256 IPs)
└── Remaining: ~65,000 IPs available
```

**Practical Tool:**
Use CIDR calculators like cidr.xyz to visualize:
- Total IP addresses in range
- First usable IP
- Last usable IP
- Network and broadcast addresses

#### 2.4 Subnets

**Definition:**
A subnet is a smaller segmented portion of a larger network (VPC). Subnets divide your VPC's IP address range into manageable sections.

**Key Concepts:**
- Subnets exist within a single Availability Zone
- Resources (EC2 instances) are launched into subnets, not directly into VPCs
- Each subnet has its own CIDR block (subset of VPC CIDR)
- Subnets cannot span multiple AZs

**Subnet Types:**

**Public Subnet:**
- Has a route to the Internet Gateway
- Resources can communicate directly with the internet
- Typically receives public IP addresses
- Use cases: Web servers, load balancers, bastion hosts

**Private Subnet:**
- No direct route to the Internet Gateway
- Resources cannot be accessed directly from internet
- Can access internet via NAT Gateway (outbound only)
- Use cases: Application servers, databases, backend services

**Subnet Architecture Example:**
```
VPC: 10.0.0.0/16

Availability Zone A:
├── Public Subnet:  10.0.1.0/24 (Frontend servers)
└── Private Subnet: 10.0.2.0/24 (Databases)

Availability Zone B:
├── Public Subnet:  10.0.3.0/24 (Frontend servers)
└── Private Subnet: 10.0.4.0/24 (Databases)
```

**Why Multiple Subnets?**
- **Security segregation:** Separate public-facing resources from sensitive data
- **Organizational clarity:** Different application tiers in different subnets
- **Network policies:** Apply different routing and security rules per subnet
- **High availability:** Distribute across multiple AZs for redundancy

#### 2.5 Route Tables

**Definition:**
A route table is a set of rules (routes) that determine where network traffic is directed within your VPC and beyond.

**How Route Tables Work:**
- Each subnet must be associated with a route table
- Route table controls traffic leaving the subnet
- Routes are evaluated from most specific to least specific
- Default local route allows communication within VPC

**Route Table Structure:**
```
Destination          Target
10.0.0.0/16         local           (VPC local traffic)
0.0.0.0/0           igw-xxxxx       (Internet traffic)
```

**Route Interpretation:**
- **Destination:** The IP range this route applies to
- **Target:** Where to send matching traffic
- **local:** Internal VPC communication
- **0.0.0.0/0:** All other traffic (default route)

**Main vs Custom Route Tables:**

**Main Route Table:**
- Automatically created with VPC
- Applied to subnets without explicit association
- Cannot be deleted
- Should remain minimal (only local routes)

**Custom Route Tables:**
- Created explicitly for specific purposes
- Associated with specific subnets
- Can be modified and deleted
- Use for public subnet internet routing

**Best Practice Pattern:**
```
Main Route Table:
├── Destination: 10.0.0.0/16 → Target: local
└── (Private subnets use this by default)

Public Route Table:
├── Destination: 10.0.0.0/16 → Target: local
├── Destination: 0.0.0.0/0 → Target: Internet Gateway
└── (Explicitly associate with public subnets)
```

#### 2.6 Internet Gateway (IGW)

**Definition:**
An Internet Gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet.

**Key Characteristics:**
- One IGW per VPC
- Provides NAT (network address translation) for instances with public IPs
- No bandwidth constraints
- Free (no charges for IGW itself)
- Managed by AWS (no maintenance required)

**How IGW Works:**
1. Resource in public subnet initiates outbound connection
2. Traffic flows through subnet's route table
3. Route table directs internet-bound traffic to IGW
4. IGW performs NAT (private IP ↔ public IP translation)
5. Traffic flows to/from internet
6. Response returns via IGW to resource

**IGW Requirements for Public Subnet:**
1. Internet Gateway attached to VPC
2. Route table with route to IGW (0.0.0.0/0 → igw-xxxxx)
3. Subnet associated with that route table
4. Resources must have public IP or Elastic IP

#### 2.7 NAT Gateway

**Definition:**
NAT (Network Address Translation) Gateway enables instances in private subnets to access the internet for outbound connections while remaining inaccessible from the internet.

**Use Cases:**
- Software updates for private instances
- Downloading dependencies or patches
- Accessing external APIs
- Outbound-only internet connectivity

**NAT Gateway vs Internet Gateway:**

| Feature | Internet Gateway | NAT Gateway |
|---------|------------------|-------------|
| Direction | Bidirectional | Outbound only |
| Placement | VPC level | Subnet level (public) |
| Use case | Public resources | Private resources |
| Inbound access | Allowed | Blocked |
| Cost | Free | Hourly + data charges |

**NAT Gateway Architecture:**
```
Private Subnet (10.0.2.0/24)
    │
    ├── Private EC2 instance (no public IP)
    │
    └── Route Table
        └── 0.0.0.0/0 → NAT Gateway (in public subnet)
                           │
                           └── Internet Gateway
                                   │
                                   └── Internet
```

**NAT Gateway Characteristics:**
- Resides in public subnet
- Requires Elastic IP address
- Managed by AWS (automatic scaling)
- Availability Zone specific (create one per AZ for HA)
- Charges: hourly rate + data processing charges

#### 2.8 Security Groups

**Definition:**
Security Groups act as virtual firewalls controlling inbound and outbound traffic at the instance level.

**Key Characteristics:**
- Stateful: Return traffic automatically allowed
- Applied to individual instances (ENI - Elastic Network Interface)
- Default deny: All inbound traffic blocked unless explicitly allowed
- Allow rules only: Cannot create deny rules
- Multiple security groups per instance

**How Security Groups Work:**

**Inbound Rules:**
```
Type        Protocol    Port Range    Source
HTTP        TCP         80           0.0.0.0/0
HTTPS       TCP         443          0.0.0.0/0
SSH         TCP         22           203.0.113.0/24
```

**Outbound Rules:**
```
Type        Protocol    Port Range    Destination
All traffic All         All          0.0.0.0/0
```

**Stateful Behavior Example:**
1. Inbound rule allows HTTP (port 80) from 0.0.0.0/0
2. Instance receives HTTP request on port 80
3. Response automatically allowed out (no explicit outbound rule needed)
4. Connection tracking maintains state

**Common Patterns:**

**Web Server Security Group:**
```
Inbound:
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0
- SSH (22) from admin IP range
```

**Database Security Group:**
```
Inbound:
- MySQL (3306) from web server security group
- PostgreSQL (5432) from app server security group
```

#### 2.9 Network Access Control Lists (NACLs)

**Definition:**
NACLs are stateless firewalls that control traffic at the subnet level.

**Security Groups vs NACLs:**

| Feature | Security Groups | NACLs |
|---------|----------------|-------|
| Level | Instance (ENI) | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules | Rules in order |
| Default | Deny inbound | Allow all |

**NACL Characteristics:**
- Stateless: Must explicitly allow return traffic
- Rule numbers determine evaluation order (lowest first)
- Can create explicit deny rules
- Applied to entire subnet
- Default NACL allows all traffic

**NACL Rule Structure:**
```
Rule #    Type        Protocol    Port    Source/Dest    Allow/Deny
100       HTTP        TCP         80      0.0.0.0/0     ALLOW
200       HTTPS       TCP         443     0.0.0.0/0     ALLOW
*         All         All         All     0.0.0.0/0     DENY
```

**Stateless Example:**
```
Inbound NACL:
- Rule 100: Allow TCP port 80 from 0.0.0.0/0

Outbound NACL:
- Rule 100: Allow TCP ports 1024-65535 to 0.0.0.0/0
  (ephemeral ports for response traffic)
```

#### 2.10 VPC Peering

**Definition:**
VPC Peering connection enables routing between two VPCs using private IP addresses as if they were on the same network.

**Characteristics:**
- Non-transitive: VPC A ↔ VPC B and VPC B ↔ VPC C doesn't mean A ↔ C
- Can peer across regions (Inter-region VPC peering)
- Can peer across AWS accounts
- No single point of failure
- No bandwidth bottleneck

**Use Cases:**
- Connect different environments (dev, staging, production)
- Share resources between projects
- Connect different AWS accounts
- Multi-region architectures

**Requirements:**
- Non-overlapping CIDR blocks
- Update route tables in both VPCs
- Modify security groups to allow traffic from peer VPC

#### 2.11 VPC Endpoints

**Definition:**
VPC Endpoints enable private connections between your VPC and AWS services without using the internet, NAT, VPN, or AWS Direct Connect.

**Endpoint Types:**

**Interface Endpoints (AWS PrivateLink):**
- Creates ENI in your subnet
- Uses private IP from your VPC
- Supports many AWS services
- Charges apply (hourly + data processing)

**Gateway Endpoints:**
- Route table target for S3 and DynamoDB
- No additional charges
- Highly available

**Benefits:**
- Improved security (traffic doesn't traverse internet)
- Better performance (private AWS network)
- Reduced NAT Gateway costs
- Compliance with data locality requirements

#### 2.12 VPN and Direct Connect

**AWS Site-to-Site VPN:**
- Encrypted connection between on-premises network and AWS
- Uses Internet for connectivity
- Quick to set up
- Lower cost option
- Variable bandwidth and latency

**AWS Direct Connect:**
- Dedicated physical network connection to AWS
- Bypasses internet
- More consistent performance
- Higher bandwidth options
- More expensive
- Longer setup time

**VPN Client (AWS Client VPN):**
- Remote access VPN for individual users
- OpenVPN-based client
- Connect to VPC resources from anywhere
- Useful for remote workforce

### 3. Practical Examples

#### 3.1 Basic VPC Architecture

**Scenario:** Create a simple two-tier application with web servers in public subnet and databases in private subnet.

**Architecture:**
```
VPC: 10.0.0.0/16 (myVPC)
├── Internet Gateway (myIGW)
├── Public Subnet: 10.0.1.0/24 (ap-south-1a)
│   ├── Web Server EC2 instances
│   └── Route Table → 0.0.0.0/0 → Internet Gateway
└── Private Subnet: 10.0.2.0/24 (ap-south-1a)
    ├── Database EC2 instances
    └── Route Table → 0.0.0.0/0 → NAT Gateway (in public subnet)
```

**IP Address Allocation:**
- VPC: 65,536 total IPs (10.0.0.0/16)
- Public Subnet: 256 IPs (10.0.1.0/24)
- Private Subnet: 256 IPs (10.0.2.0/24)
- Available for expansion: ~65,000 IPs

**Security Configuration:**

**Web Server Security Group:**
```
Inbound:
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0
- SSH (22) from admin IP

Outbound:
- All traffic to 0.0.0.0/0
```

**Database Security Group:**
```
Inbound:
- PostgreSQL (5432) from Web Server Security Group
- No direct internet access

Outbound:
- All traffic to 0.0.0.0/0 (for updates via NAT)
```

#### 3.2 High Availability Multi-AZ Architecture

**Scenario:** Production-ready architecture with redundancy across availability zones.

**Architecture:**
```
VPC: 10.0.0.0/16

Availability Zone A (ap-south-1a):
├── Public Subnet A: 10.0.1.0/24
│   ├── Web Server 1
│   ├── NAT Gateway A
│   └── Public Route Table → IGW
└── Private Subnet A: 10.0.3.0/24
    ├── App Server 1
    ├── Database Primary
    └── Private Route Table → NAT Gateway A

Availability Zone B (ap-south-1b):
├── Public Subnet B: 10.0.2.0/24
│   ├── Web Server 2
│   ├── NAT Gateway B
│   └── Public Route Table → IGW
└── Private Subnet B: 10.0.4.0/24
    ├── App Server 2
    ├── Database Standby
    └── Private Route Table → NAT Gateway B

Application Load Balancer (spans both AZs)
```

**Redundancy Benefits:**
- If AZ-A fails, AZ-B continues serving traffic
- Load balancer distributes traffic across healthy instances
- Each AZ has its own NAT Gateway (no cross-AZ dependency)
- Database replication between AZs for data durability

#### 3.3 VPC with VPN Access

**Scenario:** Corporate network needs secure access to AWS resources.

**Architecture:**
```
Corporate Network (192.168.0.0/16)
    │
    └── VPN Connection (encrypted)
            │
            ├── Virtual Private Gateway (VPG)
            │
            └── VPC: 10.0.0.0/16
                ├── Private Subnet: 10.0.1.0/24
                │   └── Internal applications
                └── Route Table
                    ├── 10.0.0.0/16 → local
                    └── 192.168.0.0/16 → VPG
```

**Configuration:**
1. Create Virtual Private Gateway and attach to VPC
2. Create Customer Gateway (your on-premises router)
3. Create VPN Connection
4. Update route tables with corporate network CIDR
5. Configure on-premises router with VPN settings

### 4. Trade-offs & Pitfalls

#### 4.1 CIDR Block Planning

**Problem:**
CIDR blocks cannot be changed after VPC creation. Poor initial planning leads to:
- Running out of IP addresses
- Complex workarounds with multiple CIDR blocks
- Potential need to migrate to new VPC

**Best Practices:**
- Overestimate IP requirements (use /16 for large deployments)
- Plan for growth and future subnets
- Reserve address space for different environments
- Document CIDR allocation strategy
- Avoid overlapping with on-premises networks

#### 4.2 Subnet Sizing Mistakes

**Problem:**
AWS reserves 5 IP addresses per subnet:
- First IP: Network address
- Second IP: VPC router
- Third IP: DNS server
- Fourth IP: Reserved for future use
- Last IP: Broadcast address

**Impact:**
- /28 subnet (16 IPs) only has 11 usable IPs
- /24 subnet (256 IPs) only has 251 usable IPs
- Undersized subnets run out of IPs quickly

**Solution:**
- Always account for 5 reserved IPs
- Use /24 or larger for production subnets
- Monitor available IP addresses per subnet

#### 4.3 NAT Gateway Costs

**Problem:**
NAT Gateways incur significant costs:
- Hourly charge (~$0.045/hour = ~$33/month per NAT Gateway)
- Data processing charge (~$0.045/GB)
- Costs multiply with multiple AZs

**Cost Optimization:**
```
Single AZ (development):
- 1 NAT Gateway = $33/month + data

Multi-AZ (production):
- 3 NAT Gateways = $99/month + data

Alternative for low traffic:
- NAT Instance on small EC2 (~$4-10/month)
- Trade-off: Manual management, lower availability
```

**When to Use:**
- Production environments: NAT Gateway (reliability)
- Development/testing: NAT Instance or VPC Endpoints (cost)
- No internet needed: Skip NAT entirely

#### 4.4 Security Group Complexity

**Problem:**
Security group rules accumulate over time:
- Hundreds of rules become hard to audit
- Overlapping or contradictory rules
- Unknown rule purposes
- Security vulnerabilities hidden in complexity

**Best Practices:**
- Use descriptive names and descriptions
- Reference other security groups instead of CIDR blocks
- Regular audits and cleanup
- Document business justification for rules
- Use tagging for rule management

#### 4.5 Default VPC Dependency

**Problem:**
Many users rely on default VPC without understanding:
- Limited customization
- Shared with other AWS services (defaults)
- Not suitable for production
- Difficult to retrofit security

**Recommendation:**
- Create custom VPCs for all environments
- Delete default VPC if not needed
- Never use default VPC for production
- Design VPC architecture before deploying resources

#### 4.6 Cross-AZ Traffic Costs

**Problem:**
Data transfer between availability zones incurs charges:
- $0.01 - $0.02 per GB
- Can add up significantly for data-intensive applications
- NAT Gateway in different AZ doubles costs

**Mitigation:**
- Deploy resources in same AZ where possible
- Use VPC Endpoints to avoid cross-AZ traffic to S3/DynamoDB
- Deploy NAT Gateway in same AZ as private resources
- Monitor and optimize data transfer patterns

#### 4.7 VPC Peering Limitations

**Pitfalls:**
- Non-transitive: Must create full mesh for multiple VPCs
- Cannot route through intermediary VPC
- Overlapping CIDR blocks prevent peering
- Managing many peering connections becomes complex

**When to Use Alternatives:**
- AWS Transit Gateway: Hub-and-spoke model for multiple VPCs
- Centralized egress VPC: Single point for internet access
- Shared Services VPC: Common resources accessed by all VPCs

### 5. Mental Models

#### 5.1 VPC as Your Private Data Center

Think of VPC like building your own data center within AWS:

**Physical Data Center:**
- Physical building (isolated location)
- Network equipment (routers, switches)
- Firewalls and security systems
- Different floors/rooms for different purposes
- Connection to outside world (ISP)

**Virtual Private Cloud:**
- VPC boundary (isolated network space)
- Route tables (virtual routers)
- Security groups/NACLs (virtual firewalls)
- Subnets (different network segments)
- Internet Gateway (ISP connection)

Both provide:
- Complete control over network configuration
- Isolation from other organizations
- Security at multiple layers
- Ability to segment resources
- Controlled access to public internet

#### 5.2 Subnets as Floors in a Building

Imagine a VPC as a building with multiple floors:

**Ground Floor (Public Subnet):**
- Reception area (web servers)
- Public entrance (Internet Gateway)
- Accessible to visitors from outside
- Security checkpoint at entrance

**Underground Floors (Private Subnets):**
- Server rooms (application servers)
- Database vaults (databases)
- No direct external access
- Emergency exit only (NAT Gateway for outbound)

**Elevators and Stairways:**
- Route tables connecting floors
- Internal communication paths
- Controlled access between floors

#### 5.3 Security Layers as Airport Security

Multiple security layers in VPC work like airport security:

**NACL (Subnet Level):**
- Airport perimeter security
- Checks all vehicles entering/leaving
- Stateless: Checks both directions independently
- Broad security rules

**Security Group (Instance Level):**
- Individual gate security
- Checks passengers for specific flights
- Stateful: Remembers who entered, allows exit
- Granular security rules

**Layered Approach:**
- Must pass both checkpoints
- Defense in depth principle
- Redundancy in security

#### 5.4 Route Tables as GPS Navigation

Route tables function like GPS directing traffic:

**Route Entry:**
- Destination: Where you want to go
- Target: Which road to take

**Routing Logic:**
```
"Going to 10.0.1.5?" → Use local (stay in VPC)
"Going to 8.8.8.8?" → Use igw-xxxxx (exit to internet)
"Going to 192.168.1.10?" → Use vgw-xxxxx (VPN to office)
```

**Most Specific Route Wins:**
- Like GPS choosing fastest route
- More specific routes (longer prefix) take precedence
- Allows fine-grained traffic control

### 6. Key Takeaways

1. **VPC provides isolated private networks** within AWS cloud, giving you complete control over IP addressing, routing, and security configurations.

2. **Region and Availability Zone hierarchy** is fundamental - VPCs span a region, subnets exist in a single AZ, enabling high availability architectures.

3. **CIDR block planning is critical** - Choose appropriate address ranges at VPC creation (cannot be changed later), typically /16 for large deployments.

4. **Subnets segment your VPC** into smaller networks, each existing in one AZ with its own CIDR block (subset of VPC CIDR).

5. **Public vs Private subnets** differ in routing - public subnets route to Internet Gateway, private subnets have no direct internet access.

6. **Resources launch into subnets** not directly into VPCs - EC2 instances and other resources are deployed within subnets.

7. **Route tables control traffic flow** - Each subnet associates with a route table that determines where network traffic is directed.

8. **Internet Gateway enables public access** - Attach IGW to VPC and add route to make subnets public (0.0.0.0/0 → IGW).

9. **NAT Gateway provides outbound-only internet** for private subnets - enables updates and external API calls without inbound access.

10. **Security Groups are stateful firewalls** at instance level - allow rules only, automatically permit return traffic.

11. **NACLs are stateless firewalls** at subnet level - support both allow and deny rules, must explicitly allow return traffic.

12. **Defense in depth** - Use both security groups and NACLs for layered security approach.

13. **VPC Peering connects VPCs** - Enable private communication between VPCs in same or different regions/accounts with non-overlapping CIDRs.

14. **VPC Endpoints reduce costs** - Private connections to AWS services bypass internet and NAT Gateway, improving security and reducing data transfer charges.

15. **NAT Gateway costs accumulate** - Consider alternatives like VPC Endpoints or NAT instances for cost-sensitive environments.

16. **Default VPC exists** automatically but should not be used for production - create custom VPCs with proper architecture.

17. **High availability requires multi-AZ** design - Distribute resources across multiple availability zones with redundant networking components.

18. **VPN and Direct Connect** enable hybrid cloud architectures - Connect on-premises networks to AWS VPCs securely.

19. **The 5 reserved IPs** per subnet reduce usable addresses - always account for this in capacity planning.

20. **Concept is universal** - VPC concepts apply across cloud providers (AWS VPC, Azure VNet, GCP VPC) making skills transferable.
