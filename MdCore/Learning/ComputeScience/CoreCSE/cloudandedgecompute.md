

# 22 · CLOUD & EDGE COMPUTING

## 22.1 Cloud Computing Fundamentals

### Cloud Computing

**Definition:** Cloud computing is the on-demand delivery of computing resources—including compute, storage, networking, databases, platforms, and software—over a network, typically with usage-based pricing.

Cloud computing transforms infrastructure from a resource an organization must independently purchase and operate into a service that can be provisioned, scaled, and managed programmatically.

### Essential Characteristics

The NIST cloud computing model identifies five essential characteristics:

1. **On-demand self-service:** Users provision resources without requiring direct provider interaction.
2. **Broad network access:** Services are accessible through standard network mechanisms.
3. **Resource pooling:** Provider resources serve multiple customers through logical isolation.
4. **Rapid elasticity:** Resources can scale according to demand.
5. **Measured service:** Resource consumption is monitored and billed.

### Cloud Service Models

| Model | Customer responsibility | Provider responsibility | Examples |
|---|---|---|---|
| IaaS | OS, applications, data, runtime | Physical infrastructure, virtualization | EC2, Azure VMs |
| PaaS | Application and data | Infrastructure, OS, runtime | App Engine, Azure App Service |
| SaaS | Configuration and usage | Complete application stack | Gmail, Salesforce |
| FaaS | Function logic and triggers | Runtime, scaling, infrastructure | Lambda, Cloud Functions |

**Important:** FaaS is commonly considered a serverless compute model rather than one of the original three NIST service models.

### Deployment Models

| Model | Description | Example |
|---|---|---|
| Public cloud | Provider-operated shared infrastructure | AWS, Azure, GCP |
| Private cloud | Infrastructure dedicated to one organization | OpenStack |
| Hybrid cloud | Integrated private and public infrastructure | On-premises + AWS |
| Community cloud | Shared by organizations with common requirements | Sector-specific shared cloud |

### Cloud Economics

Traditional infrastructure often requires capital expenditure:

- Hardware procurement.
- Data center construction.
- Power and cooling.
- Network equipment.
- Maintenance.
- Capacity planning.

Cloud shifts much of this spending toward operational expenditure.

However, cloud is not automatically cheaper. Costs can increase through:

- Unused provisioned resources.
- Excessive data transfer.
- Overprovisioned databases.
- Uncontrolled logs.
- Expensive managed services.
- Idle development environments.
- Poor storage lifecycle management.

### Cloud Architecture Principles

- Design for failure.
- Automate provisioning.
- Separate application and infrastructure concerns.
- Prefer elastic capacity.
- Apply least privilege.
- Measure resource consumption.
- Make workloads observable.
- Avoid unnecessary provider dependencies.

**Recall:** *Cloud computing = on-demand, network-accessible, pooled, elastic, measured computing.*

---

## 22.2 Major Cloud Providers

### Amazon Web Services (AWS)

<text> </text>

AWS provides infrastructure and managed services across compute, storage, networking, databases, analytics, AI, and security.

| Service | Purpose |
|---|---|
| EC2 | Virtual machines |
| S3 | Object storage |
| EBS | Block storage |
| EFS | Managed file storage |
| RDS | Managed relational databases |
| DynamoDB | Managed NoSQL database |
| Lambda | Serverless functions |
| ECS | Container orchestration |
| EKS | Managed Kubernetes |
| CloudFront | Content delivery network |
| VPC | Virtual networking |
| IAM | Identity and access management |
| CloudWatch | Monitoring and logs |
| SageMaker | Machine learning platform |

### Microsoft Azure

Azure is strongly integrated with Microsoft enterprise technologies and hybrid infrastructure.

| Service | Purpose |
|---|---|
| Azure Virtual Machines | Virtual machines |
| Blob Storage | Object storage |
| Azure Disk Storage | Block storage |
| Azure Files | Managed file shares |
| Azure SQL Database | Managed relational database |
| Cosmos DB | Distributed NoSQL database |
| Azure Functions | Serverless execution |
| AKS | Managed Kubernetes |
| Azure Virtual Network | Cloud networking |
| Microsoft Entra ID | Identity management |
| Azure Monitor | Monitoring |
| Azure Machine Learning | ML platform |
| Azure Arc | Hybrid and multi-cloud management |

### Google Cloud Platform (GCP)

GCP is known for its data analytics, Kubernetes ecosystem, and machine learning services.

| Service | Purpose |
|---|---|
| Compute Engine | Virtual machines |
| Cloud Storage | Object storage |
| Persistent Disk | Block storage |
| Cloud SQL | Managed relational database |
| Bigtable | Wide-column database |
| Firestore | Document database |
| BigQuery | Data analytics warehouse |
| Cloud Run | Managed container execution |
| Google Kubernetes Engine | Kubernetes |
| Cloud Functions | Event-driven functions |
| Vertex AI | Machine learning platform |
| Cloud CDN | Content delivery |

### Other Providers

- Oracle Cloud Infrastructure.
- IBM Cloud.
- Alibaba Cloud.
- DigitalOcean.
- Akamai Cloud Computing.
- OVHcloud.
- Hetzner Cloud.
- Cloudflare.

### Choosing a Provider

Evaluate:

1. Regional availability and latency.
2. Regulatory and data residency requirements.
3. Service maturity.
4. Pricing and total cost.
5. Existing engineering skills.
6. Integration with existing systems.
7. Security and compliance requirements.
8. Portability and exit strategy.

**Recall:** *AWS, Azure, and GCP provide overlapping capabilities; architecture and operational requirements determine the best fit.*

---

## 22.3 Cloud Regions, Availability Zones and Edge Locations

### Geographic Organization

Cloud providers organize infrastructure geographically.

```text
                 CLOUD PROVIDER
                       |
          +------------+------------+
          |            |            |
        REGION A     REGION B     REGION C
          |            |            |
       +--+--+      +--+--+      +--+--+
       |     |      |     |      |     |
      AZ-1  AZ-2   AZ-1  AZ-2   AZ-1  AZ-2
       |     |      |     |      |     |
      DC    DC     DC    DC     DC    DC
```

**Region:** A geographic area containing provider infrastructure.

**Availability Zone (AZ):** An isolated infrastructure grouping within a region, designed to reduce correlated failures.

**Edge location:** A distributed point of presence used for services such as content delivery, DNS, and edge execution.

### High Availability

High availability attempts to keep a service operational despite component failures.

A basic architecture:

```text
                  USERS
                    |
                    v
               LOAD BALANCER
                    |
           +--------+--------+
           |                 |
           v                 v
        APP AZ-1           APP AZ-2
           |                 |
           +--------+--------+
                    |
                    v
             DATABASE TIER
                    |
           +--------+--------+
           |                 |
           v                 v
        PRIMARY            REPLICA
```

High availability requires more than multiple instances. It also requires:

- Failure detection.
- Health checks.
- Traffic redirection.
- Data replication.
- Recovery procedures.
- Dependency resilience.
- Testing under failure conditions.

### Fault Domains

A fault domain is a group of infrastructure components that may fail together.

Examples:

- Physical rack.
- Data center.
- Availability Zone.
- Region.
- Network provider.
- Identity provider.

Distributing replicas across independent fault domains reduces correlated failure risk.

### Disaster Recovery

Key metrics:

**RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.

**RTO (Recovery Time Objective):** Target time to restore service.

| Strategy | Characteristics |
|---|---|
| Backup and restore | Lower cost, longer recovery |
| Pilot light | Minimal critical infrastructure running |
| Warm standby | Reduced-capacity operational environment |
| Multi-site active-passive | Standby site ready for failover |
| Active-active | Multiple sites serve production traffic |

**Recall:** *High availability prevents or minimizes interruptions; disaster recovery restores service after major failures.*

---

## 22.4 Virtualization and Compute Infrastructure

### Virtualization

Virtualization abstracts physical resources into logical computing environments.

A hypervisor creates and manages virtual machines.

### Type 1 Hypervisor

Runs directly on physical hardware.

Examples:

- KVM.
- Xen.
- VMware ESXi.
- Microsoft Hyper-V.

### Type 2 Hypervisor

Runs as an application on a host operating system.

Examples:

- VirtualBox.
- VMware Workstation.

### Virtual Machine Architecture

```text
+----------------------------------+
|       APPLICATIONS               |
+----------------------------------+
|       GUEST OPERATING SYSTEM     |
+----------------------------------+
|       VIRTUAL HARDWARE           |
+----------------------------------+
|       HYPERVISOR                 |
+----------------------------------+
|       PHYSICAL HARDWARE         |
+----------------------------------+
```

### Containers

Containers package applications with their dependencies while sharing the host kernel.

```text
+----------------+----------------+
| Container A    | Container B    |
| Application A  | Application B  |
| Libraries      | Libraries      |
+----------------+----------------+
|       Container Runtime         |
+---------------------------------+
|          Host Kernel            |
+---------------------------------+
|         Physical Hardware       |
+---------------------------------+
```

Containers commonly use:

- Linux namespaces for isolation.
- Control groups (cgroups) for resource accounting and limits.
- Layered filesystems.
- Container runtimes.
- Image registries.

### VM vs Container

| Dimension | VM | Container |
|---|---|---|
| Isolation | Virtual hardware and guest OS | OS-level isolation |
| Kernel | Separate guest kernel | Shared host kernel |
| Startup | Usually slower | Usually faster |
| Footprint | Generally larger | Generally smaller |
| Density | Lower | Higher |
| Portability | VM image portability | Container image portability |
| Security boundary | Usually stronger separation | Requires careful host-kernel isolation |

Containers are not inherently secure simply because they are isolated. Privileges, namespaces, capabilities, kernel vulnerabilities, and runtime configuration matter.

### Container Image Layers

Container images are commonly composed of reusable filesystem layers.

```text
+--------------------------+
| Application Layer        |
+--------------------------+
| Runtime Dependencies     |
+--------------------------+
| Base Image               |
+--------------------------+
| Image Metadata           |
+--------------------------+
```

Image management practices:

- Use minimal base images.
- Pin dependency versions.
- Scan for vulnerabilities.
- Avoid embedding secrets.
- Sign and verify images.
- Rebuild regularly.
- Prefer reproducible builds.

### Hardware Virtualization and Isolation

Advanced concepts:

- CPU virtualization extensions.
- Memory virtualization.
- IOMMU.
- SR-IOV.
- GPU passthrough.
- Confidential computing.
- Secure enclaves.

**Recall:** *VMs virtualize machines; containers isolate processes and their environments.*

---

## 22.5 Cloud Compute and Serverless

### Compute Models

| Model | Description |
|---|---|
| Virtual machines | General-purpose virtualized servers |
| Containers | Packaged application execution |
| Managed containers | Provider-managed container execution |
| Serverless functions | Event-driven function execution |
| Batch compute | Scheduled or queued large workloads |
| HPC | High-performance parallel computing |
| GPU compute | Accelerated workloads |
| Bare metal | Dedicated physical servers |

### Serverless Computing

Serverless means the provider manages much of the infrastructure lifecycle.

It does not mean that servers do not exist.

Characteristics:

- Event-driven execution.
- Automatic scaling.
- Managed runtime.
- Usage-based billing.
- Limited execution environment.
- Potential scale-to-zero behavior.

### Function as a Service

Examples:

- AWS Lambda.
- Azure Functions.
- Google Cloud Functions.
- Cloudflare Workers.

Typical workflow:

```text
EVENT
  |
  v
EVENT SOURCE
  |
  v
FUNCTION INVOCATION
  |
  v
FUNCTION EXECUTION
  |
  v
OUTPUT / SIDE EFFECT
  |
  v
NEXT SERVICE
```

Event sources may include:

- HTTP requests.
- Message queues.
- Object storage changes.
- Database events.
- Scheduled triggers.
- Stream events.

### Serverless Challenges

**Cold start:** Additional startup latency when an execution environment must be initialized.

**Execution limits:** Time, memory, CPU, payload, and concurrency constraints.

**State management:** Functions should not assume that local memory persists between invocations.

**Observability:** Distributed execution requires correlation IDs, tracing, and structured logs.

**Vendor coupling:** Provider-specific triggers, permissions, and runtimes can complicate migration.

### Backend as a Service

BaaS provides managed backend capabilities such as:

- Authentication.
- Databases.
- File storage.
- Notifications.
- Realtime synchronization.
- API services.

Examples include Firebase and Supabase.

### When to Use Serverless

Good candidates:

- Sporadic workloads.
- Event-driven processing.
- Scheduled jobs.
- Webhooks.
- Lightweight API handlers.
- File transformation pipelines.

Less suitable without additional design:

- Long-running stateful workloads.
- Highly latency-sensitive execution with cold-start constraints.
- Workloads needing specialized hardware.
- Applications with sustained heavy compute where other models may be cheaper.

**Recall:** *Serverless shifts infrastructure operations to the provider, not application responsibility.*

---

## 22.6 Cloud Storage and Data Services

### Storage Types

Three foundational storage categories:

1. Object storage.
2. Block storage.
3. File storage.

### Object Storage

Stores objects consisting of data, metadata, and an identifier within a bucket or container.

Examples:

- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.

Typical applications:

- Images.
- Videos.
- Backups.
- Logs.
- Data lakes.
- Static assets.
- Document archives.

Features:

- Versioning.
- Lifecycle rules.
- Replication.
- Access policies.
- Object locking.
- Event notifications.

Object storage is not generally a conventional POSIX filesystem, even when gateways or mount tools provide filesystem-like interfaces.

### Block Storage

Provides addressable storage volumes that can be attached to compute instances.

Examples:

- AWS EBS.
- Google Persistent Disk.
- Azure Managed Disks.

Typical applications:

- Operating system volumes.
- Relational databases.
- Transaction logs.
- Low-latency random I/O.

### File Storage

Provides shared filesystem access.

Examples:

- AWS EFS.
- Google Filestore.
- Azure Files.

Typical applications:

- Shared application files.
- Network home directories.
- Legacy application migration.
- Shared content repositories.

### Comparison

| Property | Object | Block | File |
|---|---|---|---|
| Access model | API/object key | Storage blocks | File and directory |
| Metadata | Rich | Limited at block layer | Filesystem metadata |
| Typical use | Media, backup, data lake | Database, VM disk | Shared files |
| Scaling | Very large | Volume-based | Filesystem-based |
| Modification | Object operations | Block updates | File operations |

### Storage Lifecycle

```text
HOT
Frequently accessed
  |
  v
WARM
Occasionally accessed
  |
  v
COLD
Rarely accessed
  |
  v
ARCHIVE
Long-term retention
  |
  v
EXPIRATION / DELETION
```

Lifecycle transitions must account for retrieval latency, minimum retention periods, and access costs.

### Cloud Databases

**Relational databases:**

- PostgreSQL.
- MySQL.
- SQL Server.
- Oracle Database.

Managed examples:

- Amazon RDS.
- Amazon Aurora.
- Azure SQL Database.
- Cloud SQL.

**NoSQL databases:**

- DynamoDB.
- Cosmos DB.
- Firestore.
- MongoDB Atlas.

**Analytical databases and warehouses:**

- BigQuery.
- Snowflake.
- Redshift.
- Synapse Analytics.

### Data Lake vs Data Warehouse

| Data lake | Data warehouse |
|---|---|
| Stores varied raw data | Stores structured analytical data |
| Supports schema-on-read patterns | Often uses schema-on-write |
| Useful for exploration and ML | Useful for reporting and BI |
| May contain files, events, and datasets | Optimized for analytical queries |

### Data Lakehouse

A lakehouse combines data-lake storage flexibility with warehouse-like management and analytical capabilities.

Examples of technologies in this ecosystem include Delta Lake, Apache Iceberg, and Apache Hudi.

**Recall:** *Object stores objects; block stores addressable blocks; file storage exposes files and directories.*

---

## 22.7 Cloud Networking

### Virtual Private Cloud

A VPC is a logically isolated network environment within a cloud provider.

Typical components:

- CIDR address range.
- Subnets.
- Route tables.
- Gateways.
- Network interfaces.
- Security controls.
- Peering.
- Private endpoints.

### VPC Architecture

```text
                  INTERNET
                     |
                     v
              INTERNET GATEWAY
                     |
              +------+------+
              |     VPC     |
              |             |
        +-----+-----+  +----+------+
        | PUBLIC    |  | PRIVATE   |
        | SUBNET    |  | SUBNET    |
        |           |  |           |
        | Load      |  | App       |
        | Balancer  |  | Servers   |
        +-----------+  +-----+-----+
                            |
                      +-----+-----+
                      | DATABASE   |
                      | SUBNET     |
                      +------------+
```

### Public vs Private Subnets

**Public subnet:** Contains a route to an internet gateway or equivalent public connectivity mechanism.

**Private subnet:** Does not expose resources directly through a public route.

Private resources may still access external services through NAT gateways, proxies, or controlled egress mechanisms.

### Security Groups and Network ACLs

**Security group:**

- Commonly stateful.
- Applied to network interfaces or resources.
- Controls allowed inbound and outbound traffic.

**Network ACL:**

- Commonly stateless.
- Applied at subnet boundaries.
- Can control inbound and outbound traffic separately.

Provider implementations vary, so the precise behavior must be checked for the relevant platform.

### Load Balancing

Load balancers distribute traffic among multiple targets.

Types:

- Layer 4 load balancing.
- Layer 7 load balancing.
- Global load balancing.
- Internal load balancing.
- External load balancing.

Algorithms:

- Round robin.
- Weighted round robin.
- Least connections.
- Consistent hashing.
- Latency-based routing.

### DNS

Domain Name System translates names into network records.

Important record types:

- A.
- AAAA.
- CNAME.
- MX.
- TXT.
- NS.
- SRV.
- PTR.

Cloud DNS services include:

- Amazon Route 53.
- Azure DNS.
- Google Cloud DNS.
- Cloudflare DNS.

### Content Delivery Networks

A CDN distributes cached content through geographically distributed points of presence.

Examples:

- CloudFront.
- Cloudflare.
- Akamai.
- Fastly.

### Network Connectivity

Cloud environments may connect to external infrastructure through:

- Site-to-site VPN.
- Client VPN.
- Dedicated private circuits.
- Direct peering.
- Transit gateways.
- SD-WAN.
- Private service endpoints.

### Zero Trust Networking

Zero Trust is based on the principle that network location alone does not establish trust.

Core ideas:

- Verify explicitly.
- Apply least privilege.
- Assume breach.
- Continuously evaluate access.
- Segment sensitive resources.

**Recall:** *VPC defines network boundaries; subnets organize resources; routes control paths; security rules control access.*

---

## 22.8 Cloud-Native Architecture

### Cloud-Native

Cloud-native systems are designed to exploit automation, elastic infrastructure, distributed deployment, and managed platform capabilities.

Common characteristics:

- Containerized workloads.
- Declarative configuration.
- Automated deployment.
- Resilience.
- Observability.
- API-driven infrastructure.
- Independent service deployment.

### Twelve-Factor Application Principles

The Twelve-Factor methodology provides guidance for building portable, maintainable cloud applications.

Key principles include:

1. Codebase.
2. Dependencies.
3. Config.
4. Backing services.
5. Build, release, run.
6. Processes.
7. Port binding.
8. Concurrency.
9. Disposability.
10. Development and production parity.
11. Logs.
12. Administrative processes.

### Microservices

Microservices divide an application into independently deployable services organized around business capabilities.

```text
              API GATEWAY
                   |
        +----------+----------+
        |          |          |
        v          v          v
     USER       PAYMENT    INVENTORY
    SERVICE     SERVICE     SERVICE
        |          |          |
        v          v          v
      USER       PAYMENT    INVENTORY
       DB          DB          DB
```

Benefits:

- Independent deployment.
- Team autonomy.
- Technology flexibility.
- Independent scaling.

Challenges:

- Network failures.
- Distributed transactions.
- Data consistency.
- Observability complexity.
- Service discovery.
- Version compatibility.
- Operational overhead.

Microservices are not automatically better than a modular monolith. System boundaries and operational capacity matter.

### API Gateway

An API gateway provides a controlled entry point to backend services.

Responsibilities:

- Routing.
- Authentication.
- Rate limiting.
- Request validation.
- API versioning.
- Logging.
- Response transformation.

### Service Discovery

Service discovery allows services to locate other services dynamically.

Approaches:

- DNS-based discovery.
- Registry-based discovery.
- Kubernetes service discovery.
- Client-side discovery.
- Server-side discovery.

### Event-Driven Architecture

Services communicate through events rather than relying exclusively on synchronous requests.

```text
ORDER SERVICE
     |
     v
EVENT BROKER
     |
     +----------+----------+
     |          |          |
     v          v          v
 PAYMENT    INVENTORY   NOTIFICATION
 SERVICE     SERVICE      SERVICE
```

Benefits:

- Loose coupling.
- Asynchronous processing.
- Independent consumers.
- Improved integration flexibility.

Challenges:

- Duplicate delivery.
- Event ordering.
- Eventual consistency.
- Poison messages.
- Schema evolution.
- Replay management.

**Recall:** *Cloud-native architecture prioritizes automation, resilience, portability, and operational visibility.*

---

## 22.9 Containers and Kubernetes

### Docker

Docker is a popular ecosystem for building, distributing, and running containers.

Core concepts:

| Concept | Meaning |
|---|---|
| Image | Immutable application package |
| Container | Running instance of an image |
| Dockerfile | Image build instructions |
| Registry | Image storage and distribution |
| Volume | Persistent or shared data |
| Network | Container communication |
| Compose | Multi-container application definition |

### Kubernetes

Kubernetes orchestrates containerized applications across a cluster of machines.

### Kubernetes Architecture

```text
                   CONTROL PLANE
             +-----------------------+
             | API Server            |
             | Scheduler             |
             | Controller Manager    |
             | etcd                  |
             +-----------+-----------+
                         |
               +---------+---------+
               |                   |
               v                   v
             NODE 1              NODE 2
          +----------+        +----------+
          | Kubelet  |        | Kubelet  |
          | Runtime  |        | Runtime  |
          | Pods     |        | Pods     |
          +----------+        +----------+
```

### Control Plane Components

**API Server:** Main interface to the cluster.

**Scheduler:** Assigns pending Pods to suitable nodes.

**Controller Manager:** Runs controllers that reconcile actual and desired state.

**etcd:** Distributed key-value store holding cluster state.

### Worker Node Components

**Kubelet:** Ensures Pods are running as specified.

**Container Runtime:** Runs containers.

**Networking components:** Enable Pod and Service connectivity.

### Kubernetes Objects

| Object | Purpose |
|---|---|
| Pod | Smallest deployable unit |
| Deployment | Manages stateless application replicas |
| StatefulSet | Manages stateful workloads with stable identity |
| DaemonSet | Runs a Pod on selected nodes |
| Service | Stable network endpoint |
| Ingress | HTTP/HTTPS routing into a cluster |
| Gateway API | More expressive traffic-management API |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration data |
| PersistentVolume | Storage resource |
| PersistentVolumeClaim | Storage request |
| Namespace | Logical cluster separation |
| Job | Runs a task to completion |
| CronJob | Schedules Jobs |

Kubernetes Secrets are not automatically safe merely because they are named Secrets. Encryption at rest, access controls, external secret management, and rotation are important.

### Desired State Reconciliation

Kubernetes uses controllers to compare desired and actual states.

```text
DECLARED DESIRED STATE
          |
          v
    CONTROL LOOP
          |
          v
  COMPARE ACTUAL STATE
          |
     +----+----+
     |         |
   MATCH    DIFFERENT
     |         |
     v         v
   WAIT     RECONCILE
               |
               v
        RECHECK STATE
```

### Scaling

**Horizontal scaling:** Increase or decrease the number of replicas.

**Vertical scaling:** Increase or decrease resources assigned to an instance.

Kubernetes autoscaling mechanisms include:

- Horizontal Pod Autoscaler.
- Vertical Pod Autoscaler.
- Cluster Autoscaler.
- Event-driven autoscaling integrations such as KEDA.

### Kubernetes Networking

Important concepts:

- Pod IP.
- Service IP.
- Cluster DNS.
- Network policies.
- CNI plugins.
- Ingress controllers.
- Gateway API.
- Service mesh integration.

### Helm

Helm packages Kubernetes applications into reusable charts.

Benefits:

- Parameterized deployments.
- Versioned releases.
- Dependency management.
- Repeatable installation.

### Kubernetes Security

- RBAC.
- Pod Security Standards.
- Network Policies.
- Image scanning.
- Admission control.
- Secrets management.
- Workload identity.
- Resource quotas.
- Runtime monitoring.

**Recall:** *Kubernetes continuously reconciles actual infrastructure toward declared desired state.*

---

## 22.10 Infrastructure as Code and Configuration Management

### Infrastructure as Code

IaC defines infrastructure through machine-readable configuration rather than manual console operations.

Benefits:

- Reproducibility.
- Version control.
- Reviewable changes.
- Automated provisioning.
- Environment consistency.
- Disaster recovery.
- Auditability.

### Declarative vs Imperative

**Declarative:** Describe the desired state.

**Imperative:** Describe the operations needed to achieve a result.

Example:

```text
DECLARATIVE:
"Create three application instances."

IMPERATIVE:
"Create an instance, wait for it,
create another, then create a third."
```

### Terraform

Terraform is an IaC tool that uses declarative configuration and a provider ecosystem.

Important concepts:

- Providers.
- Resources.
- Data sources.
- Variables.
- Outputs.
- Modules.
- State.
- Plans.
- Workspaces.

**Terraform state** tracks relationships between declared configuration and managed infrastructure.

State files may contain sensitive values and must be protected through secure remote storage, access control, encryption, and locking.

### Other IaC Tools

| Tool | Focus |
|---|---|
| Terraform | Multi-provider infrastructure provisioning |
| OpenTofu | Open-source Terraform-compatible IaC |
| Pulumi | Infrastructure definitions using general-purpose languages |
| AWS CloudFormation | AWS-native provisioning |
| Azure Bicep | Azure-native declarative infrastructure |
| Ansible | Configuration management and automation |
| Chef | Configuration management |
| Puppet | Infrastructure configuration |
| Salt | Configuration and remote execution |

### Configuration Management vs Provisioning

**Provisioning:** Creates infrastructure resources.

**Configuration management:** Configures operating systems and applications.

These responsibilities may overlap, but they are conceptually distinct.

### GitOps

GitOps uses version-controlled declarations as the source of truth for infrastructure and application deployment.

```text
DEVELOPER
    |
    v
GIT REPOSITORY
    |
    v
GITOPS CONTROLLER
    |
    v
COMPARE DESIRED / ACTUAL
    |
    v
APPLY CHANGES
    |
    v
RUNNING ENVIRONMENT
```

Examples:

- Argo CD.
- Flux.

**Recall:** *IaC defines infrastructure; configuration management configures systems; GitOps continuously reconciles declared state.*

---

## 22.11 Service Mesh and Distributed Communication

### Service Mesh

A service mesh manages service-to-service communication in a distributed application.

Common features:

- Traffic routing.
- Mutual TLS.
- Service identity.
- Retries.
- Timeouts.
- Circuit breaking.
- Telemetry.
- Policy enforcement.

### Sidecar Architecture

```text
+---------------------+
| APPLICATION POD     |
|                     |
|  +---------------+  |
|  | Application   |  |
|  +---------------+  |
|         |           |
|  +---------------+  |
|  | Proxy         |  |
|  +---------------+  |
+---------------------+
```

A sidecar proxy handles network communication on behalf of the application.

### Control Plane and Data Plane

**Control plane:** Distributes configuration and policies.

**Data plane:** Handles actual service traffic.

Examples:

- Istio.
- Linkerd.
- Envoy.

Modern service meshes may use sidecarless or ambient approaches rather than a proxy beside every workload.

### Communication Resilience Patterns

**Timeout:** Limits how long a caller waits.

**Retry:** Attempts an operation again under defined conditions.

**Circuit breaker:** Stops requests to a failing dependency temporarily.

**Bulkhead:** Isolates resources to prevent one failure from exhausting the whole system.

**Rate limiting:** Controls request frequency.

**Backpressure:** Prevents overloaded components from accepting more work than they can process.

### Retry Safety

Retries can make a system less reliable if they amplify load.

Use:

- Exponential backoff.
- Jitter.
- Retry budgets.
- Deadline propagation.
- Idempotency.
- Appropriate error classification.

Not every failed operation should be retried.

**Recall:** *A service mesh manages communication; resilience patterns manage the consequences of failure.*

---

## 22.12 Cloud Security and Identity

### Shared Responsibility Model

Cloud security responsibilities are divided between the provider and customer.

```text
          CLOUD SECURITY
                |
       +--------+--------+
       |                 |
       v                 v
    PROVIDER           CUSTOMER
       |                 |
 Physical facilities   Identities
 Hardware              Data
 Core infrastructure   Configurations
 Managed platform      Application logic
 Provider services     Access policies
```

The exact boundary depends on the service model.

For example, with IaaS the customer manages more of the guest operating system and application stack than with SaaS.

### Identity and Access Management

IAM manages:

- Users.
- Groups.
- Roles.
- Policies.
- Service accounts.
- Workload identities.
- Authentication.
- Authorization.

### Authentication vs Authorization

**Authentication:** Establishes who or what is requesting access.

**Authorization:** Determines what that identity may do.

### Least Privilege

Grant only the minimum permissions necessary for a task.

Avoid:

- Permanent administrator access.
- Shared human accounts.
- Long-lived access keys.
- Unrestricted service roles.
- Broad wildcard permissions.

### Workload Identity

Workloads should use short-lived credentials or provider-managed identity mechanisms where available instead of embedding permanent credentials in code.

### Encryption

**At rest:**

- Database encryption.
- Disk encryption.
- Object-storage encryption.
- Backup encryption.

**In transit:**

- TLS.
- Mutual TLS.
- Secure VPN tunnels.
- Authenticated service communication.

### Key Management

Key management systems support:

- Key generation.
- Secure storage.
- Rotation.
- Access policies.
- Audit logging.
- Cryptographic operations.

Examples:

- AWS KMS.
- Azure Key Vault.
- Google Cloud KMS.
- HashiCorp Vault.

An HSM provides hardware-backed protection for cryptographic keys and operations.

### Cloud Security Posture

Important security areas:

- Misconfiguration detection.
- Vulnerability management.
- Workload protection.
- Identity governance.
- Data classification.
- Secrets management.
- Network segmentation.
- Audit logging.
- Threat detection.

### Compliance Frameworks

Examples:

- ISO/IEC 27001.
- SOC 2.
- PCI DSS.
- GDPR.
- HIPAA, where applicable.
- Local financial-sector regulations.

A cloud provider's certification does not automatically make a customer's workload compliant. The customer's architecture, configuration, processes, and evidence still matter.

**Recall:** *The provider secures the cloud infrastructure; customers remain responsible for their use and configuration of cloud services.*

---

## 22.13 Cloud Observability and Reliability Engineering

### Observability

Observability is the ability to understand a system's internal condition from its outputs.

The three foundational telemetry types are:

**Metrics:** Numeric measurements over time.

**Logs:** Timestamped records of events.

**Traces:** The path of a request across distributed components.

```text
              USER REQUEST
                   |
                   v
               API GATEWAY
                   |
            +------+------+
            |             |
            v             v
        SERVICE A      SERVICE B
            |             |
            +------+------+
                   |
                   v
                DATABASE
```

A distributed trace connects the operations into a single request journey.

### Metrics

Examples:

- CPU utilization.
- Memory usage.
- Request rate.
- Error rate.
- Latency.
- Queue depth.
- Database connection count.
- Cache hit ratio.

### Logs

Good structured logs include:

- Timestamp.
- Severity.
- Service.
- Environment.
- Event.
- Message.
- Trace ID.
- Correlation ID.

Avoid logging secrets, passwords, private keys, complete payment credentials, and unnecessary personal data.

### Distributed Tracing

Tracing helps identify:

- Slow dependencies.
- Cross-service failures.
- Retry loops.
- Database bottlenecks.
- Latency distribution.

OpenTelemetry provides vendor-neutral instrumentation and collection standards.

### Service-Level Indicators and Objectives

**SLI:** A measured indicator of service behavior.

**SLO:** A target value for an SLI over a defined period.

**SLA:** A formal service-level agreement, often with contractual consequences.

Example:

- SLI: Successful API requests.
- SLO: 99.9% success over a rolling measurement period.
- SLA: Contractual availability commitment.

### Error Budgets

An error budget represents the allowed unreliability implied by an SLO.

If the target availability is 99.9%, the corresponding permitted unavailability is 0.1% over the measurement window.

Error budgets help balance reliability work and feature delivery.

### Reliability Metrics

**MTTR:** Mean Time to Repair or Recover, depending on organizational definition.

**MTBF:** Mean Time Between Failures.

**MTTD:** Mean Time to Detect.

**MTTA:** Mean Time to Acknowledge.

### Monitoring Tools

- Prometheus.
- Grafana.
- OpenTelemetry.
- Loki.
- Elasticsearch.
- OpenSearch.
- Jaeger.
- Tempo.
- CloudWatch.
- Azure Monitor.
- Google Cloud Operations.

**Recall:** *Metrics show trends; logs explain events; traces explain request paths.*

---

## 22.14 FinOps and Cloud Cost Optimization

### FinOps

FinOps is an operational and cultural practice that connects engineering, finance, and business teams to manage cloud spending.

### Cost Categories

- Compute.
- Storage.
- Network egress.
- Managed databases.
- Load balancing.
- Logging and monitoring.
- Licensing.
- Support plans.
- Backup and disaster recovery.

### Optimization Strategies

**Right-sizing:** Match resource capacity to workload needs.

**Autoscaling:** Adjust capacity dynamically.

**Reserved capacity:** Commit to usage for potential discounts.

**Spot capacity:** Use interruptible spare capacity for fault-tolerant workloads.

**Storage tiering:** Move infrequently accessed data to cheaper storage classes.

**Caching:** Reduce repeated expensive operations.

**Data locality:** Avoid unnecessary cross-region traffic.

**Scheduling:** Stop non-production resources outside working hours.

### Cost Optimization Tools

- AWS Cost Explorer.
- AWS Budgets.
- Azure Cost Management.
- Google Cloud Billing.
- Kubecost.
- OpenCost.
- CloudHealth.

### Unit Economics

Cloud costs should be related to business outcomes.

Examples:

\[
CostPerRequest =
\frac{TotalInfrastructureCost}{SuccessfulRequests}
\]

\[
CostPerCustomer =
\frac{TotalServiceCost}{ActiveCustomers}
\]

Other useful measures:

- Cost per transaction.
- Cost per GB processed.
- Cost per inference.
- Cost per tenant.
- Cost per deployed service.

**Recall:** *FinOps optimizes cloud cost against business value, not merely the lowest infrastructure bill.*

---

## 22.15 Edge Computing Fundamentals

### Edge Computing

**Definition:** Edge computing moves compute, storage, and decision-making closer to the physical or network source of data.

Rather than sending every event to a centralized cloud, edge systems can process relevant data locally or regionally.

### Edge Architecture

```text
       DEVICES / SENSORS
               |
               v
          EDGE GATEWAY
               |
               v
         LOCAL PROCESSING
               |
               v
        REGIONAL EDGE NODE
               |
               v
        CENTRAL CLOUD
               |
               v
     ANALYTICS / MANAGEMENT
```

### Why Edge Computing?

| Driver | Benefit |
|---|---|
| Latency | Faster local response |
| Bandwidth | Less data sent upstream |
| Privacy | Sensitive data can remain local |
| Reliability | Some operations continue offline |
| Cost | Reduced data transfer |
| Autonomy | Local decision-making |

### Edge Deployment Models

**Device edge:** Compute runs directly on the device.

**Gateway edge:** A nearby gateway aggregates and processes device data.

**Local edge data center:** Compute runs within a facility or enterprise network.

**Regional edge:** Compute runs in a nearby provider or telecom facility.

### Cloud vs Edge

| Dimension | Cloud | Edge |
|---|---|---|
| Location | Centralized regions | Near data source |
| Compute | Large shared capacity | Constrained or distributed |
| Latency | Network-dependent | Often lower |
| Connectivity | Usually network-dependent | Can support offline operation |
| Management | Centralized tooling | Distributed fleet management |
| Data | Centralized processing | Local preprocessing |

### Edge Challenges

- Device heterogeneity.
- Limited power and memory.
- Physical tampering.
- Intermittent connectivity.
- Remote updates.
- Local storage constraints.
- Fleet observability.
- Clock synchronization.
- Certificate and key management.

**Recall:** *Cloud centralizes scale; edge localizes computation.*

---

## 22.16 IoT and Edge Infrastructure

### Internet of Things

IoT describes interconnected devices that collect, exchange, and sometimes act on data.

Examples:

- Industrial sensors.
- Smart meters.
- POS terminals.
- Vehicle telematics.
- Medical monitoring equipment.
- Building automation.

### IoT Architecture

```text
SENSORS / ACTUATORS
        |
        v
DEVICE FIRMWARE
        |
        v
COMMUNICATION NETWORK
        |
        v
EDGE GATEWAY
        |
        v
IOT PLATFORM / BROKER
        |
        v
APPLICATION SERVICES
        |
        v
DATABASE / ANALYTICS
```

### IoT Communication Protocols

| Protocol | Purpose |
|---|---|
| MQTT | Lightweight publish/subscribe messaging |
| CoAP | Lightweight REST-like protocol |
| HTTP/HTTPS | Web-based communication |
| AMQP | Message-oriented middleware |
| WebSocket | Full-duplex application communication |
| OPC UA | Industrial interoperability |
| Modbus | Industrial device communication |
| BLE | Short-range low-power communication |
| Zigbee | Low-power mesh networking |
| LoRaWAN | Long-range low-power IoT networking |

### MQTT

MQTT is a lightweight publish/subscribe messaging protocol.

Core concepts:

- Broker.
- Publisher.
- Subscriber.
- Topic.
- QoS.
- Retained messages.
- Last Will and Testament.
- Persistent sessions.

```text
DEVICE A
  |
  | PUBLISH: sensors/temperature
  v
MQTT BROKER
  |
  +--------------------+
  |                    |
  v                    v
DASHBOARD          ANALYTICS
SUBSCRIBER         SUBSCRIBER
```

### MQTT QoS

| Level | Meaning |
|---|---|
| QoS 0 | At most once |
| QoS 1 | At least once |
| QoS 2 | Exactly once delivery within MQTT protocol semantics |

QoS 2 does not guarantee that an entire business operation happens exactly once. Application-level idempotency and transaction design are still required.

### IoT Security

- Device identity.
- Secure boot.
- Firmware signing.
- TLS.
- Certificate provisioning.
- Key rotation.
- Secure OTA updates.
- Device attestation.
- Network segmentation.
- Physical tamper resistance.
- Secure decommissioning.

### Edge Gateway Responsibilities

- Protocol translation.
- Data filtering.
- Local caching.
- Device authentication.
- Aggregation.
- Offline operation.
- Local automation.
- Secure upstream communication.

**Recall:** *IoT generates data; edge processes nearby; cloud coordinates and analyzes at scale.*

---

## 22.17 Edge AI and TinyML

### Edge AI

Edge AI executes machine-learning inference or training near the data source.

Applications:

- Industrial anomaly detection.
- Object detection.
- Voice recognition.
- Predictive maintenance.
- Smart cameras.
- Medical device analytics.
- Robotics.

### TinyML

TinyML focuses on machine learning on highly constrained microcontrollers and embedded systems.

Typical constraints:

- Small RAM.
- Limited flash.
- Low clock frequency.
- Limited battery.
- No operating system or a lightweight RTOS.
- Strict real-time requirements.

### Model Optimization

**Quantization:** Reduces numerical precision.

Example:

\[
FP32 \rightarrow INT8
\]

Benefits:

- Smaller model.
- Lower memory bandwidth.
- Potentially faster inference.
- Lower power consumption.

**Pruning:** Removes less useful model parameters or structures.

**Knowledge distillation:** Trains a smaller student model to approximate a larger teacher model.

**Architecture optimization:** Uses efficient neural network structures.

**Operator optimization:** Uses hardware-specific implementations.

### Edge AI Pipeline

```text
DATA COLLECTION
      |
      v
PREPROCESSING
      |
      v
MODEL TRAINING
      |
      v
MODEL OPTIMIZATION
      |
      v
MODEL CONVERSION
      |
      v
DEVICE DEPLOYMENT
      |
      v
LOCAL INFERENCE
      |
      v
MONITORING / UPDATE
```

### Hardware Accelerators

- CPU.
- GPU.
- DSP.
- NPU.
- FPGA.
- Dedicated AI accelerator.

### Frameworks and Runtime Systems

- TensorFlow Lite / LiteRT.
- ONNX Runtime.
- ExecuTorch.
- Core ML.
- TensorRT.
- OpenVINO.
- TensorFlow Micro.
- CMSIS-NN.
- TVM.

Framework suitability depends on target hardware, supported operators, model format, licensing, and deployment constraints.

### Edge AI Challenges

- Model drift.
- Data distribution changes.
- Limited labeled data.
- Adversarial inputs.
- Hardware fragmentation.
- Secure model distribution.
- Privacy and consent.
- Model update rollback.

### Federated Learning

Federated learning trains models across multiple devices without centralizing their raw training datasets.

```text
               GLOBAL MODEL
                    |
          +---------+---------+
          |         |         |
          v         v         v
       DEVICE A  DEVICE B  DEVICE C
          |         |         |
       LOCAL     LOCAL     LOCAL
       TRAIN     TRAIN     TRAIN
          |         |         |
          +---------+---------+
                    |
                    v
             MODEL UPDATES
                    |
                    v
             AGGREGATION
                    |
                    v
              NEW MODEL
```

FedAvg is a widely known aggregation algorithm that averages locally trained model parameters or updates, with weighting based on local data volume.

### Federated Learning Risks

- Non-IID data.
- Communication overhead.
- Poisoned updates.
- Model inversion.
- Membership inference.
- Device dropout.
- Unbalanced participation.

Federated learning does not automatically guarantee privacy. Secure aggregation and differential privacy can provide additional protections.

**Recall:** *Edge AI runs inference locally; TinyML targets constrained devices; federated learning coordinates distributed training.*

---

## 22.18 Content Delivery Networks and Edge Platforms

### CDN

A Content Delivery Network distributes content through geographically distributed servers.

Typical content:

- Images.
- Videos.
- CSS and JavaScript.
- Downloads.
- Static websites.
- API responses, where appropriate.

### CDN Architecture

```text
                USER
                  |
                  v
              DNS / ROUTING
                  |
                  v
            NEAREST EDGE POP
                  |
             +----+----+
             |         |
           CACHE     MISS
             |         |
             v         v
           SERVE     ORIGIN
                       |
                       v
                    CACHE
                       |
                       v
                     USER
```

### Cache Concepts

**Cache hit:** Requested object exists in cache.

**Cache miss:** Requested object must be retrieved from origin or another upstream cache.

**TTL:** Time to live, controlling cache freshness.

**Cache invalidation:** Removing or refreshing stale cached content.

### Cache Strategies

- Cache-aside.
- Read-through.
- Write-through.
- Write-behind.
- Time-based expiration.
- Versioned asset URLs.

### CDN Security

- DDoS mitigation.
- Web application firewall.
- Bot management.
- TLS termination.
- Origin access restrictions.
- Rate limiting.
- Signed URLs.
- Cache poisoning prevention.

### Edge Compute

Some CDN platforms can execute code close to users.

Examples:

- Cloudflare Workers.
- AWS Lambda@Edge.
- CloudFront Functions.
- Fastly Compute.

Applications:

- Authentication checks.
- Request routing.
- Header transformation.
- Personalization.
- Lightweight API processing.
- Security policy enforcement.

**Recall:** *A CDN caches content near users; edge compute runs application logic near users.*

---

## 22.19 5G and Multi-Access Edge Computing

### Multi-Access Edge Computing

MEC brings cloud-like compute capabilities closer to users and devices within access networks.

It is often associated with 5G infrastructure but is not limited conceptually to one radio technology.

### MEC Architecture

```text
             USER EQUIPMENT
                    |
                    v
                 5G RAN
                    |
                    v
             EDGE PLATFORM
                    |
           +--------+--------+
           |        |        |
           v        v        v
        MEC APP  MEC APP  MEC APP
           |        |        |
           +--------+--------+
                    |
                    v
              CORE NETWORK
                    |
                    v
               CENTRAL CLOUD
```

### 5G Capabilities

- Enhanced mobile broadband.
- Massive machine-type communications.
- Ultra-reliable low-latency communications as a target service category.

Actual latency and reliability depend on network deployment, device, radio conditions, application architecture, and end-to-end transport.

### Network Slicing

Network slicing creates logically separated network environments over shared physical infrastructure.

Potential applications:

- Industrial automation.
- Public safety.
- IoT.
- Enterprise networking.
- Connected vehicles.

### MEC Use Cases

- Industrial control.
- AR/VR.
- Video analytics.
- Connected vehicles.
- Smart city systems.
- Real-time monitoring.

**Recall:** *MEC brings cloud-like application execution into the access network.*

---

## 22.20 Distributed Systems at the Edge

### Edge Distribution Challenges

Edge deployments are more distributed and less predictable than centralized data centers.

Common conditions:

- Intermittent connectivity.
- High latency.
- Partial network partitions.
- Device failures.
- Clock drift.
- Data duplication.
- Delayed synchronization.
- Physical compromise.

### Store-and-Forward

Devices temporarily store events locally and forward them when connectivity returns.

```text
DEVICE
  |
  v
LOCAL QUEUE
  |
  +---- ONLINE ----> SEND TO CLOUD
  |
  +---- OFFLINE ---> STORE LOCALLY
                         |
                         v
                  CONNECTIVITY RETURNS
                         |
                         v
                    SYNC EVENTS
```

### Eventual Consistency

In distributed systems, replicas may temporarily contain different values but converge when updates propagate and no new conflicting changes occur.

This is common in intermittently connected edge systems.

### Conflict Resolution

Approaches include:

- Last-write-wins.
- Version vectors.
- Conflict-free replicated data types.
- Application-specific reconciliation.
- Manual conflict resolution.

Last-write-wins is simple but may silently discard meaningful updates.

### Time Synchronization

Distributed edge systems need reliable time handling.

Challenges:

- Clock drift.
- Time zone differences.
- Offline devices.
- Incorrect RTC.
- Delayed message delivery.

Important concepts:

- UTC timestamps.
- NTP.
- PTP.
- Monotonic clocks.
- Event time vs processing time.
- Clock uncertainty.

### Exactly-Once Processing

End-to-end exactly-once processing is difficult in distributed systems.

A more practical design often combines:

- At-least-once delivery.
- Unique event identifiers.
- Idempotent processing.
- Durable checkpoints.
- Deduplication.
- Transactional state updates.

**Recall:** *Edge systems must assume disconnection, delayed messages, duplicates, and clock uncertainty.*

---

## 22.21 Cloud and Edge Data Engineering

### Data Ingestion

Data ingestion moves information from devices and services into processing systems.

Sources:

- IoT devices.
- Application events.
- Databases.
- Logs.
- Sensors.
- External APIs.
- Business transactions.

### Streaming vs Batch

| Batch | Streaming |
|---|---|
| Processes collected data periodically | Processes events continuously |
| Higher processing delay | Lower processing delay |
| Useful for historical analysis | Useful for immediate response |
| Often cost-efficient for bulk work | Requires ongoing infrastructure |

### Streaming Platforms

- Apache Kafka.
- Apache Pulsar.
- RabbitMQ.
- NATS.
- MQTT brokers.
- Redpanda.

### Stream Processing

Common operations:

- Filtering.
- Aggregation.
- Windowing.
- Joins.
- Enrichment.
- Deduplication.
- Event-time processing.

### Edge-to-Cloud Data Pipeline

```text
SENSORS
   |
   v
EDGE FILTERING
   |
   v
LOCAL MESSAGE QUEUE
   |
   v
MQTT / HTTPS
   |
   v
CLOUD MESSAGE BROKER
   |
   v
STREAM PROCESSING
   |
   +----------+-----------+
   |          |           |
   v          v           v
DATABASE   DATA LAKE   ALERTING
   |          |           |
   +----------+-----------+
              |
              v
          ANALYTICS
```

### Data Governance

- Data classification.
- Retention.
- Access control.
- Encryption.
- Data lineage.
- Quality checks.
- Residency.
- Consent.
- Deletion policies.

**Recall:** *Edge filters and reacts locally; cloud aggregates and analyzes globally.*

---

## 22.22 Hybrid, Multi-Cloud and Cloud Portability

### Hybrid Cloud

Hybrid cloud combines private or on-premises infrastructure with public cloud services.

Typical reasons:

- Legacy integration.
- Data residency.
- Latency.
- Regulatory requirements.
- Existing hardware investments.
- Gradual migration.

### Multi-Cloud

Multi-cloud uses services from multiple cloud providers.

Benefits:

- Provider choice.
- Geographic coverage.
- Specialized services.
- Business continuity options.

Challenges:

- Operational complexity.
- Identity integration.
- Networking.
- Cost management.
- Monitoring consistency.
- Skill requirements.

### Cloud Portability

Portability is the ability to move workloads between environments.

Factors affecting portability:

- Application architecture.
- Containerization.
- Database dependencies.
- Provider-specific APIs.
- Identity mechanisms.
- Storage interfaces.
- Network configuration.
- Managed-service dependencies.

### Avoiding Unnecessary Abstraction

Abstracting every provider-specific service may add complexity and remove useful capabilities.

A good strategy is to abstract genuine portability requirements while using managed services where they provide meaningful value.

### Cloud Exit Strategy

A cloud exit plan should consider:

- Data export.
- Data format compatibility.
- Application deployment.
- Identity migration.
- DNS migration.
- Network redesign.
- Key and secret migration.
- Backup restoration.
- Contractual exit conditions.
- Data deletion verification.

**Recall:** *Multi-cloud is an architectural choice, not an automatic reliability improvement.*

---

## 22.23 Cloud Migration and Modernization

### Migration Strategies

Common migration strategies are often described using the "6 Rs":

| Strategy | Description |
|---|---|
| Rehost | Move with minimal changes |
| Replatform | Make limited platform optimizations |
| Refactor / Re-architect | Redesign application architecture |
| Repurchase | Replace with a SaaS product |
| Retain | Keep the system where it is |
| Retire | Decommission unnecessary systems |

Some frameworks use expanded versions with additional categories.

### Migration Lifecycle

```text
ASSESS
  |
  v
DISCOVER DEPENDENCIES
  |
  v
SELECT MIGRATION STRATEGY
  |
  v
DESIGN TARGET ARCHITECTURE
  |
  v
MIGRATE DATA / APPLICATIONS
  |
  v
TEST AND VALIDATE
  |
  v
CUTOVER
  |
  v
OPTIMIZE AND OPERATE
```

### Migration Risks

- Data loss.
- Downtime.
- Network incompatibility.
- Legacy software constraints.
- Identity integration failure.
- Unexpected cost.
- Performance regression.
- Regulatory non-compliance.

### Database Migration

Important concerns:

- Schema compatibility.
- Data consistency.
- Replication lag.
- Change data capture.
- Data validation.
- Rollback strategy.
- Downtime tolerance.

### Modernization Approaches

- Monolith to modular monolith.
- Monolith to microservices.
- VM to container.
- Self-managed database to managed database.
- Batch processing to streaming.
- Centralized processing to edge architecture.

**Recall:** *Migration moves workloads; modernization changes how workloads are designed and operated.*

---

## 22.24 Cloud-Native Security and DevSecOps

### DevSecOps

DevSecOps integrates security into development, deployment, and operations.

Security activities include:

- Secure design.
- Code review.
- Dependency analysis.
- Static application security testing.
- Dynamic application security testing.
- Container scanning.
- Infrastructure-as-code scanning.
- Secret detection.
- Runtime protection.

### CI/CD Pipeline

```text
SOURCE CODE
     |
     v
BUILD
     |
     v
UNIT TESTS
     |
     v
SECURITY SCANNING
     |
     v
PACKAGE / SIGN
     |
     v
DEPLOY TO STAGING
     |
     v
INTEGRATION TESTS
     |
     v
PRODUCTION RELEASE
     |
     v
MONITOR / ROLLBACK
```

### Supply Chain Security

Important controls:

- Dependency pinning.
- Software Bill of Materials (SBOM).
- Artifact signing.
- Provenance verification.
- Trusted build systems.
- Protected branches.
- Least-privilege CI credentials.
- Dependency vulnerability scanning.

### Software Supply Chain Standards and Tools

- SLSA framework.
- Sigstore.
- Cosign.
- in-toto.
- Syft.
- Grype.
- Trivy.
- OWASP Dependency-Check.

### Policy as Code

Security and compliance policies can be expressed as executable rules.

Examples:

- Open Policy Agent.
- Kyverno.
- HashiCorp Sentinel.
- Cloud-native policy engines.

### Runtime Security

- Process monitoring.
- Network monitoring.
- Container behavior detection.
- File integrity monitoring.
- Workload identity verification.
- Anomaly detection.
- Audit events.

**Recall:** *DevSecOps makes security continuous, automated, measurable, and integrated into delivery.*

---

## 22.25 Cloud and Edge Reliability Engineering

### Reliability Design

Reliable cloud and edge systems should anticipate component failure.

Common patterns:

- Redundancy.
- Replication.
- Failover.
- Load balancing.
- Queue-based decoupling.
- Circuit breakers.
- Bulkheads.
- Graceful degradation.
- Health checks.
- Backpressure.

### Graceful Degradation

A service continues providing essential functionality when optional components fail.

Example:

```text
FULL SERVICE
     |
     v
OPTIONAL ANALYTICS UNAVAILABLE
     |
     v
DISABLE ANALYTICS
     |
     v
PAYMENT PROCESSING CONTINUES
```

For critical financial systems, essential transaction integrity should be prioritized over non-essential analytics or presentation features.

### Queue-Based Load Leveling

Queues absorb traffic spikes and allow consumers to process messages at a controlled rate.

```text
PRODUCERS
    |
    v
MESSAGE QUEUE
    |
    +-----+-----+
    |     |     |
    v     v     v
 CONSUMER CONSUMER CONSUMER
```

### Backup and Recovery

A backup strategy must define:

- Frequency.
- Retention.
- Encryption.
- Immutability.
- Geographic separation.
- Restore procedures.
- Recovery testing.

A successful backup job does not prove that restoration will work. Recovery tests are essential.

### Edge Fleet Resilience

Edge deployments require:

- Offline operating modes.
- Local queues.
- Watchdogs.
- Secure boot.
- OTA rollback.
- Health reporting.
- Remote diagnostics.
- Local recovery mechanisms.

**Recall:** *Reliability is designed through failure isolation, controlled recovery, and continuous validation.*

---

## 22.26 Emerging Technologies and Research Directions

### WebAssembly at the Edge

WebAssembly (Wasm) provides a portable execution format for sandboxed applications.

Potential uses:

- Edge functions.
- Plugin systems.
- Portable compute modules.
- Lightweight application runtimes.
- Embedded and IoT workloads.

Wasm does not automatically guarantee security. Runtime configuration, capabilities, host interfaces, and sandbox boundaries remain important.

### Confidential Computing

Confidential computing protects data while it is being processed using hardware-supported isolation.

Technologies include:

- Trusted Execution Environments.
- Secure enclaves.
- Confidential VMs.
- Remote attestation.

Applications:

- Sensitive data processing.
- Multi-party analytics.
- Financial workloads.
- Confidential AI inference.

### Serverless Edge

Combines event-driven execution with distributed edge deployment.

### Distributed AI Infrastructure

Emerging systems combine:

- Centralized training.
- Distributed inference.
- Edge model execution.
- Federated learning.
- Model registries.
- Hardware accelerators.
- Model monitoring.

### Digital Twins

A digital twin is a digital representation of a physical asset, process, or system, updated using real-world data.

```text
PHYSICAL SYSTEM
      |
      v
SENSORS / TELEMETRY
      |
      v
DIGITAL TWIN MODEL
      |
      v
SIMULATION / ANALYSIS
      |
      v
PREDICTION / OPTIMIZATION
      |
      v
CONTROL / FEEDBACK
```

Applications:

- Industrial manufacturing.
- Energy management.
- Smart buildings.
- Transport.
- Infrastructure monitoring.

### Green Computing

Focus areas:

- Energy-efficient compute.
- Carbon-aware scheduling.
- Workload consolidation.
- Efficient cooling.
- Hardware lifecycle management.
- Renewable energy integration.
- Edge-vs-cloud energy optimization.

**Recall:** *The future combines distributed compute, confidential execution, edge AI, and energy-aware infrastructure.*

---

## 22.27 Tools and Ecosystem

### Cloud and Infrastructure

- AWS.
- Microsoft Azure.
- Google Cloud.
- OpenStack.
- Cloudflare.
- DigitalOcean.

### Virtualization and Containers

- KVM.
- Xen.
- VMware.
- VirtualBox.
- Docker.
- Podman.
- containerd.

### Orchestration

- Kubernetes.
- K3s.
- MicroK8s.
- Nomad.
- Docker Swarm.

### IaC and Configuration

- Terraform.
- OpenTofu.
- Pulumi.
- Ansible.
- OpenStack Heat.
- CloudFormation.
- Bicep.

### Networking and Service Mesh

- Envoy.
- Istio.
- Linkerd.
- Cilium.
- Calico.
- CoreDNS.
- WireGuard.

### Messaging and Streaming

- MQTT.
- Mosquitto.
- EMQX.
- Kafka.
- Pulsar.
- RabbitMQ.
- NATS.

### Observability

- Prometheus.
- Grafana.
- OpenTelemetry.
- Loki.
- Jaeger.
- Tempo.
- OpenSearch.

### Edge and IoT

- K3s.
- EdgeX Foundry.
- Eclipse Mosquitto.
- Eclipse Kura.
- AWS IoT Greengrass.
- Azure IoT Operations.
- ThingsBoard.

### Edge AI

- LiteRT.
- ONNX Runtime.
- OpenVINO.
- TensorRT.
- CMSIS-NN.
- TVM.
- ExecuTorch.

**Tool selection principle:** Choose tools according to deployment constraints, hardware, operational maturity, security requirements, and team expertise—not popularity alone.

---

## 22.28 Practical Labs and Project Portfolio

Use local virtual machines, containers, emulators, free-tier services, or low-cost cloud environments. Set budgets and spending alerts before provisioning paid infrastructure.

### Lab 1 — Virtualization Environment

**Goal:** Understand virtualization.

Tasks:
- Install VirtualBox or KVM.
- Create a Linux VM.
- Configure virtual networking.
- Allocate CPU and memory.
- Snapshot and restore the VM.

Deliverable: Local virtualization environment.

### Lab 2 — Dockerized Application

**Goal:** Package an application.

Tasks:
- Create a minimal application.
- Write a Dockerfile.
- Build an image.
- Run a container.
- Configure environment variables.
- Add persistent storage.
- Inspect container logs.

Deliverable: Containerized application.

### Lab 3 — Cloud Object Storage

**Goal:** Understand object storage.

Tasks:
- Create a test bucket.
- Upload files.
- Configure versioning.
- Test access policies.
- Generate a time-limited download URL.
- Configure lifecycle rules.
- Test deletion and recovery.

Deliverable: Secure object-storage workflow.

### Lab 4 — Cloud Network Architecture

**Goal:** Understand cloud networking.

Tasks:
- Create a VPC.
- Define public and private subnets.
- Configure routing.
- Deploy a test application.
- Restrict database access.
- Validate connectivity.

Deliverable: Segmented cloud network.

### Lab 5 — Serverless API

**Goal:** Build event-driven compute.

Tasks:
- Create a function.
- Expose an HTTP endpoint.
- Validate input.
- Store records in a database.
- Add logging.
- Configure permissions.
- Test error handling.

Deliverable: Serverless API.

### Lab 6 — Kubernetes Cluster

**Goal:** Understand orchestration.

Tasks:
- Set up Minikube, K3s, or kind.
- Deploy an application.
- Configure a Deployment.
- Expose a Service.
- Add ConfigMaps.
- Configure health probes.
- Scale replicas.

Deliverable: Kubernetes deployment.

### Lab 7 — Infrastructure as Code

**Goal:** Automate infrastructure.

Tasks:
- Define infrastructure using Terraform or OpenTofu.
- Use variables and outputs.
- Generate a plan.
- Apply the configuration.
- Modify the infrastructure.
- Inspect state.
- Destroy test resources.

Deliverable: Reproducible infrastructure configuration.

### Lab 8 — Monitoring and Observability

**Goal:** Instrument a distributed service.

Tasks:
- Export application metrics.
- Deploy Prometheus.
- Configure Grafana.
- Collect structured logs.
- Add distributed tracing.
- Create latency and error dashboards.

Deliverable: Observability stack.

### Lab 9 — Secure Cloud Deployment

**Goal:** Apply cloud security principles.

Tasks:
- Create least-privilege identities.
- Restrict network access.
- Store secrets securely.
- Enable encryption.
- Scan container images.
- Review audit logs.
- Document the shared-responsibility boundary.

Deliverable: Cloud security assessment.

### Lab 10 — MQTT IoT Pipeline

**Goal:** Build an IoT communication system.

Tasks:
- Deploy Mosquitto.
- Create a simulated sensor.
- Publish data to topics.
- Subscribe using an application.
- Configure TLS.
- Test QoS levels.
- Simulate disconnect and reconnect.

Deliverable: Secure MQTT pipeline.

### Lab 11 — Edge Gateway

**Goal:** Build a gateway for disconnected devices.

Tasks:
- Simulate multiple sensors.
- Aggregate measurements.
- Buffer messages locally.
- Forward events when online.
- Deduplicate messages.
- Monitor gateway health.

Deliverable: Edge gateway prototype.

### Lab 12 — TinyML Inference

**Goal:** Run inference on constrained hardware.

Tasks:
- Select a small public dataset.
- Train a lightweight classifier.
- Quantize the model.
- Convert to a supported runtime.
- Measure memory and latency.
- Deploy to a microcontroller or simulated target.

Deliverable: TinyML inference application.

### Lab 13 — Federated Learning Simulation

**Goal:** Understand decentralized training.

Tasks:
- Partition a dataset among simulated clients.
- Train local models.
- Aggregate model updates.
- Compare centralized and federated accuracy.
- Simulate client dropout.
- Investigate non-IID data.

Deliverable: Federated learning experiment.

### Lab 14 — Edge-to-Cloud Telemetry

**Goal:** Design a complete IoT data pipeline.

Tasks:
- Generate synthetic device telemetry.
- Process data at the edge.
- Send events through MQTT.
- Ingest into a cloud service.
- Store data.
- Create dashboards and alerts.

Deliverable: Edge-to-cloud monitoring platform.

### Lab 15 — High-Availability Application

**Goal:** Understand resilience.

Tasks:
- Deploy multiple application replicas.
- Add a load balancer.
- Introduce health checks.
- Simulate instance failure.
- Test database recovery.
- Measure downtime.
- Document RTO and RPO.

Deliverable: High-availability architecture.

### Lab 16 — Cloud FinOps Dashboard

**Goal:** Understand cloud economics.

Tasks:
- Create a sample workload cost model.
- Categorize compute, storage, and network costs.
- Calculate cost per request.
- Compare VM and serverless models.
- Model autoscaling.
- Identify optimization opportunities.

Deliverable: Cloud cost analysis.

---

## 22.29 Mastery Checklist

### Cloud Fundamentals
- [ ] Explain the five NIST cloud characteristics.
- [ ] Distinguish IaaS, PaaS, SaaS, and FaaS.
- [ ] Understand public, private, hybrid, and community clouds.
- [ ] Compare major cloud providers.
- [ ] Understand regions and Availability Zones.
- [ ] Explain RTO and RPO.

### Virtualization and Compute
- [ ] Explain hypervisors.
- [ ] Distinguish Type 1 and Type 2 virtualization.
- [ ] Understand VMs and containers.
- [ ] Explain container images and runtimes.
- [ ] Understand serverless architecture.
- [ ] Compare compute models.

### Storage and Networking
- [ ] Distinguish object, block, and file storage.
- [ ] Understand relational and NoSQL cloud databases.
- [ ] Explain data lakes and warehouses.
- [ ] Understand VPCs and subnets.
- [ ] Explain routing and load balancing.
- [ ] Understand DNS and CDNs.
- [ ] Explain private connectivity.

### Cloud-Native Engineering
- [ ] Understand microservices and modular monoliths.
- [ ] Explain API gateways.
- [ ] Understand event-driven architecture.
- [ ] Explain Kubernetes architecture.
- [ ] Understand Pods, Deployments, Services, and StatefulSets.
- [ ] Understand IaC and GitOps.
- [ ] Explain service meshes.

### Security and Operations
- [ ] Understand shared responsibility.
- [ ] Explain IAM and least privilege.
- [ ] Understand key management and encryption.
- [ ] Explain metrics, logs, and traces.
- [ ] Understand SLI, SLO, SLA, and error budgets.
- [ ] Understand FinOps.
- [ ] Apply DevSecOps principles.

### Edge and IoT
- [ ] Explain edge computing.
- [ ] Understand edge gateways.
- [ ] Explain MQTT and QoS.
- [ ] Understand device security.
- [ ] Explain TinyML and quantization.
- [ ] Understand federated learning.
- [ ] Explain MEC and 5G.
- [ ] Understand intermittent connectivity and eventual consistency.

### Practical Engineering
- [ ] Build and deploy a container.
- [ ] Provision infrastructure through IaC.
- [ ] Deploy a Kubernetes workload.
- [ ] Create a monitored service.
- [ ] Build an MQTT pipeline.
- [ ] Deploy an edge inference model.
- [ ] Design a high-availability system.
- [ ] Calculate infrastructure cost.

---

## 22.30 Quick Revision

| Concept | Core idea |
|---|---|
| Cloud computing | On-demand computing resources |
| IaaS | Provider-managed infrastructure |
| PaaS | Managed application platform |
| SaaS | Complete software service |
| FaaS | Event-driven function execution |
| Region | Geographic cloud infrastructure area |
| Availability Zone | Isolated infrastructure grouping |
| Hypervisor | VM management layer |
| Container | Isolated application environment |
| Docker | Container ecosystem |
| Kubernetes | Container orchestration |
| VPC | Isolated cloud network |
| Subnet | Logical network subdivision |
| IAM | Identity and access control |
| Object storage | Data stored as objects |
| Block storage | Addressable storage volumes |
| File storage | Shared filesystem |
| Serverless | Provider-managed execution infrastructure |
| CDN | Distributed content caching |
| IaC | Infrastructure defined as code |
| GitOps | Git-driven infrastructure reconciliation |
| Service mesh | Service-to-service communication layer |
| Observability | Understanding system behavior through telemetry |
| FinOps | Cloud financial management |
| Edge computing | Processing near the data source |
| IoT | Connected physical devices |
| MQTT | Lightweight publish/subscribe messaging |
| TinyML | ML on constrained devices |
| Federated learning | Distributed model training |
| MEC | Multi-access edge computing |
| Digital twin | Digital representation of a physical system |
| RTO | Target recovery time |
| RPO | Acceptable recovery data loss |

---

## 22.31 Transition to Next Topic

**Next: #23 · QUANTUM COMPUTING**

Cloud and edge computing provide the infrastructure for increasingly complex computational systems. Quantum computing introduces a different computational model based on quantum states, superposition, interference, and entanglement.

Planned areas:

1. Classical computing limitations.
2. Quantum mechanics foundations.
3. Qubits and quantum states.
4. Superposition and measurement.
5. Entanglement.
6. Quantum gates and circuits.
7. Quantum algorithms.
8. Shor's algorithm.
9. Grover's algorithm.
10. Quantum error correction.
11. Quantum hardware.
12. Quantum programming.
13. Quantum machine learning.
14. Quantum cryptography.
15. Post-quantum cryptography.
16. Practical simulation and laboratory projects.

**Conceptual bridge:** Classical cloud computing distributes conventional computation across infrastructure. Quantum computing explores new computational primitives, while cloud platforms can provide remote access to quantum processors and simulators.

