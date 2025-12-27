## AWS EBS Service - Elastic Block Store

### 1. Concept Overview

**What Problem Does EBS Solve?**

AWS Elastic Block Store (EBS) addresses the critical challenge of persistent data storage in cloud computing environments. When EC2 instances are terminated or stopped, their local instance store data is lost. EBS solves this by providing durable, independent storage volumes that persist beyond the lifecycle of individual EC2 instances.

**Why This Concept Exists**

In traditional computing, hard drives store data independently of the operating system. Similarly, cloud environments need a mechanism to:
- Store application data that survives instance failures or terminations
- Enable data portability across different compute instances
- Provide flexible storage configurations that can grow with application needs
- Ensure high-performance storage for database workloads and I/O-intensive applications

EBS functions like a virtual hard drive or portable storage device (similar to a pen drive or external hard disk) that can be attached to, detached from, and moved between EC2 instances within the same Availability Zone.

### 2. Core Theory

**Definition**

AWS EBS is a cloud-based block storage service that provides durable, high-performance storage volumes for use with Amazon EC2 instances. Each EBS volume is automatically replicated within its Availability Zone to protect against hardware failures.

**How EBS Works: Step-by-Step**

1. **Volume Creation**: An EBS volume is created in a specific Availability Zone with defined characteristics (size, type, IOPS)

2. **Attachment**: The volume is attached to an EC2 instance running in the same Availability Zone, appearing as a block device (e.g., `/dev/sdf` on Linux)

3. **Formatting & Mounting**: The attached volume is formatted with a file system and mounted to make it accessible

4. **Data Operations**: Applications read from and write to the volume just like a physical disk

5. **Persistence**: When the EC2 instance is stopped or terminated, the EBS volume retains all data (unless "Delete on Termination" is enabled)

6. **Detachment & Reattachment**: The volume can be detached from one instance and attached to another instance in the same AZ

**Region and Availability Zone Specificity**

EBS volumes are bound to specific Availability Zones. For example:
- If you create an EBS volume in Mumbai Region, AZ-a
- It can only be attached to EC2 instances running in AZ-a
- An EC2 instance in AZ-b cannot use this EBS volume directly
- To use the volume in a different AZ, you must create a snapshot and restore it in the target AZ

**Built-in Redundancy**

EBS volumes are automatically replicated within their Availability Zone to prevent data loss from hardware failures. This means:
- Multiple copies of data exist on different storage blocks within the same AZ
- If one storage block fails, data remains accessible from replica blocks
- **Important Limitation**: If the entire Availability Zone fails, data could be lost (this is why snapshots to S3 are crucial for disaster recovery)

**Multiple Volumes per Instance**

Similar to attaching multiple external hard drives to a laptop, you can attach multiple EBS volumes to a single EC2 instance:
- Root volume for operating system
- Additional volumes for application data, databases, logs, etc.
- Each volume can have different performance characteristics

### 3. Practical Examples

**Use Case: Database Hosting**

When hosting MySQL or PostgreSQL databases, EBS provides:
- **Persistent Storage**: Data survives instance restarts and terminations
- **High Performance**: Fast read/write operations for frequent transactions
- **Reliability**: Built-in redundancy protects against hardware failures
- **Snapshots**: Regular backups for disaster recovery

**Example Scenario: Instance Migration**

```
Initial Setup:
- EC2 Instance (ec1) in AZ-a with 8GB EBS volume
- Running a web application with user data

Scenario:
1. Instance ec1 encounters issues and needs to be terminated
2. EBS volume remains intact with all user data
3. Launch new EC2 instance (ec2) in the same AZ-a
4. Attach the existing EBS volume to ec2
5. Application continues running with all previous data intact
```

**Creating and Attaching EBS Volumes**

```bash
# Step 1: Create an EBS volume via AWS Console
# Navigate to EC2 Console > Volumes > Create Volume
# Specify: Size (e.g., 20GB), Type (e.g., gp3), Availability Zone

# Step 2: Attach volume to running instance
# Select volume > Actions > Attach Volume > Select instance

# Step 3: On the EC2 instance, format and mount the volume
# List available disks
lsblk

# Format the volume (first time only)
sudo mkfs -t ext4 /dev/xvdf

# Create mount point
sudo mkdir /data

# Mount the volume
sudo mount /dev/xvdf /data

# Make mount persistent across reboots
echo "/dev/xvdf /data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
```

**Resizing EBS Volumes**

```bash
# Step 1: Modify volume size in AWS Console
# Select volume > Actions > Modify Volume > Change size (e.g., 8GB to 20GB)

# Step 2: Extend the file system on the instance
# For ext4 file system
sudo resize2fs /dev/xvdf

# For XFS file system
sudo xfs_growfs /data

# Verify new size
df -h
```

**Important Notes on Resizing**:
- No data loss occurs during the resizing process
- No need to restart the EC2 instance
- You can only increase volume size, not decrease it
- Performance modifications may require brief downtime

### 4. Trade-offs & Pitfalls

**EBS Volume Types: Performance vs. Cost**

| Volume Type | Use Case | Performance | Cost |
|-------------|----------|-------------|------|
| **gp3** (General Purpose SSD) | Boot volumes, development/test | Balanced price and performance, 3,000-16,000 IOPS | Most cost-effective |
| **gp2** (General Purpose SSD) | Legacy general purpose | 3 IOPS per GB, burstable | Moderate |
| **io2** (Provisioned IOPS SSD) | Mission-critical databases, high-performance applications | Up to 64,000 IOPS, 99.999% durability | Most expensive |
| **io1** (Provisioned IOPS SSD) | Legacy provisioned IOPS | Up to 64,000 IOPS | Expensive |
| **st1** (Throughput Optimized HDD) | Big data, data warehouses, log processing | High throughput, 500 IOPS | Lower cost per GB |
| **sc1** (Cold HDD) | Infrequently accessed data, archival | Lowest cost, 250 IOPS | Cheapest option |

**Common Mistakes**

1. **Cross-AZ Attachment Attempts**
   - **Problem**: Trying to attach an EBS volume from AZ-a to an instance in AZ-b
   - **Solution**: Use snapshots to copy volumes across AZs

2. **Delete on Termination**
   - **Problem**: Forgetting to disable "Delete on Termination" flag, losing data when instance terminates
   - **Solution**: Always review this setting for data volumes (root volume default is enabled)

3. **Insufficient IOPS for Workload**
   - **Problem**: Using gp3 for high-transactional database workloads
   - **Solution**: Use io2 for applications requiring consistent high IOPS

4. **No Backup Strategy**
   - **Problem**: Relying only on EBS redundancy without snapshots
   - **Solution**: Implement regular snapshot schedules for disaster recovery

5. **Volume Size vs. Performance Relationship**
   - **Problem**: Not understanding that gp2 performance scales with volume size
   - **Solution**: For gp2, larger volumes provide better baseline performance; consider gp3 for independent performance scaling

**Scalability Limits**

- Maximum volume size: 64 TiB (tebibytes)
- Maximum IOPS per volume: 64,000 (io1/io2)
- Maximum throughput per volume: 1,000 MB/s (io1/io2)
- Maximum volumes per instance: Varies by instance type (typically 28-40)

**Performance Implications**

- **Network-Attached Storage**: EBS uses network connectivity, so network performance of the EC2 instance type affects storage performance
- **EBS-Optimized Instances**: Provide dedicated bandwidth for EBS, preventing network contention
- **Provisioned IOPS**: Only achievable on EBS-optimized instances with sufficient network bandwidth

### 5. Mental Models

**The Portable Hard Drive Analogy**

Think of EBS volumes like external USB hard drives:
- **Portability**: You can disconnect from one computer and connect to another
- **Persistence**: Data remains even when disconnected from the computer
- **Multiple Drives**: You can connect several drives to one computer
- **Zone Limitation**: However, unlike physical drives, EBS volumes are "zone-locked" and need special handling (snapshots) to move between zones

**The Safety Deposit Box Model**

- **Data Protection**: Your data is stored securely with redundancy (multiple copies within the zone)
- **Access Control**: Only instances in the same zone can directly access the box
- **Insurance (Snapshots)**: Creating snapshots is like having insurance - if something catastrophic happens to the zone, you can recover from the snapshot

**The LEGO Building Blocks Concept**

EBS volumes are like LEGO blocks that you can:
- **Stack**: Attach multiple volumes to build complex storage architectures
- **Resize**: Make bigger by modifying volume size
- **Reconfigure**: Change performance characteristics
- **Duplicate**: Create copies via snapshots
- **Rebuild**: Restore from snapshots in different locations

### 6. EBS Snapshots: Backup and Disaster Recovery

**What Are Snapshots?**

Snapshots are point-in-time backups of EBS volumes stored in Amazon S3. They are:
- **Incremental**: Only changed blocks since the last snapshot are saved
- **Cross-AZ Compatible**: Can be used to create volumes in any AZ within the region
- **Cross-Region Compatible**: Can be copied to other AWS regions
- **Space-Efficient**: Compressed and deduplicated automatically

**Creating and Using Snapshots**

```bash
# Via AWS Console:
# 1. Select EBS volume > Actions > Create Snapshot
# 2. Provide description (e.g., "MySQL backup before upgrade")
# 3. Snapshot creation begins (volume remains usable)

# To restore in a different AZ:
# 1. Navigate to Snapshots
# 2. Select snapshot > Actions > Create Volume
# 3. Choose different Availability Zone
# 4. Attach to instance in that AZ

# To copy to another region:
# 1. Select snapshot > Actions > Copy Snapshot
# 2. Select destination region
# 3. Create volume in destination region from copied snapshot
```

**Snapshot Use Cases**

1. **Disaster Recovery**: Recover from AZ failures
2. **Data Migration**: Move data across AZs or regions
3. **Development/Testing**: Create dev environments from production snapshots
4. **Compliance**: Maintain historical records of data states
5. **Pre-Deployment Backups**: Snapshot before major application changes

**Snapshot Best Practices**

- **Consistent Snapshots**: For databases, flush data to disk or stop writes during snapshot creation
- **Automated Schedules**: Use AWS Data Lifecycle Manager for automatic snapshot creation
- **Retention Policies**: Define how long to keep snapshots (balance cost vs. recovery needs)
- **Cross-Region Copies**: Store critical snapshots in multiple regions for geographic redundancy
- **Encryption**: Encrypt snapshots for sensitive data

### 7. Encryption and Security

**EBS Encryption Features**

- **At-Rest Encryption**: Data is encrypted on the volume
- **In-Transit Encryption**: Data moving between instance and volume is encrypted
- **Key Management**: Uses AWS Key Management Service (KMS)
- **Transparent**: No application changes required
- **Snapshot Encryption**: Snapshots of encrypted volumes are automatically encrypted

**Enabling Encryption**

```
During Volume Creation:
1. Navigate to EC2 > Volumes > Create Volume
2. Expand "Advanced" settings
3. Check "Encrypted"
4. Select KMS key (default or custom)

For Existing Unencrypted Volumes:
1. Create snapshot of unencrypted volume
2. Copy snapshot with encryption enabled
3. Create new encrypted volume from encrypted snapshot
4. Attach encrypted volume to instance
```

**Termination Protection**

The "Delete on Termination" attribute controls whether volumes are deleted when instances terminate:
- **Root Volume**: Default is "true" (volume deleted with instance)
- **Data Volumes**: Default is "false" (volume persists)
- **Best Practice**: Always disable for important data volumes to prevent accidental data loss

### 8. Key Takeaways

1. **Persistence**: EBS volumes provide durable storage that persists independently of EC2 instance lifecycle

2. **AZ-Bound**: Volumes exist in specific Availability Zones and can only be directly attached to instances in the same AZ

3. **Volume Types**: Choose appropriate volume type based on workload requirements:
   - gp3 for general purpose
   - io2 for high-performance databases
   - st1 for throughput-intensive big data
   - sc1 for cold storage

4. **Redundancy**: Built-in replication within AZ protects against hardware failures but not zone-wide failures

5. **Snapshots**: Essential for disaster recovery, cross-AZ/region data transfer, and backups

6. **Scalability**: Volumes can be resized without data loss or instance downtime

7. **Multiple Volumes**: Attach multiple EBS volumes to a single instance for flexible storage architectures

8. **Encryption**: Enable encryption for sensitive data with transparent integration via AWS KMS

9. **Performance Factors**: Instance type, EBS optimization, and network bandwidth affect storage performance

10. **Cost Optimization**: Balance performance requirements with cost by selecting appropriate volume types and implementing lifecycle policies

**Production Checklist**:
- ✅ Disable "Delete on Termination" for data volumes
- ✅ Enable encryption for sensitive data
- ✅ Implement automated snapshot schedules
- ✅ Store critical snapshots in multiple regions
- ✅ Choose appropriate volume types for workloads
- ✅ Monitor IOPS and throughput metrics
- ✅ Use EBS-optimized instances for consistent performance
- ✅ Tag volumes for easy identification and cost tracking
