# **Part 13 — Cloud, Infrastructure, and Observability**

This chapter covers the infrastructure technologies used to build, deploy, connect, operate, monitor, and maintain software systems.

The focus is on understanding how individual tools fit into production architecture—not simply memorizing commands.

| Technology     | Primary responsibility                                 |
| -------------- | ------------------------------------------------------ |
| AWS            | Cloud infrastructure and managed services              |
| Google Cloud   | Cloud infrastructure and managed services              |
| GitHub         | Source-code hosting and collaboration                  |
| GitHub Actions | CI/CD and workflow automation                          |
| Docker         | Containerization and application packaging             |
| Nginx          | Web serving, reverse proxy, and load balancing         |
| Vagrant        | Reproducible virtual development environments          |
| Mosquitto      | MQTT broker for IoT messaging                          |
| Grafana        | Dashboards and observability                           |
| Prometheus     | Metrics collection, querying, and alerting             |
| Insomnia       | API development and testing                            |
| ROS 2          | Robotics middleware and distributed robot applications |

The technologies span several infrastructure layers:

```
+-----------------------------------+
|   Source Code and Collaboration   |
|              GitHub               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          CI/CD Automation         |
|          GitHub Actions           |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|      Application Packaging        |
|              Docker               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|       Cloud Infrastructure        |
|      AWS / Google Cloud           |
+-----------------------------------+
         /                 \
        v                   v
+---------------+   +---------------+
|  Traffic Mgmt |   |  Applications |
|     Nginx     |   |   and APIs    |
+---------------+   +---------------+
        |                   |
        +--------+----------+
                 |
                 v
+-----------------------------------+
|             Messaging             |
|         Mosquitto / MQTT          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|       IoT and Edge Devices        |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|     Metrics and Observability     |
|        Prometheus / Grafana       |
+-----------------------------------+
```

## **13.1 Cloud computing fundamentals**

Before studying AWS and Google Cloud, it is important to understand cloud computing as an infrastructure model.

### **13.1.1 What is cloud computing?**

Cloud computing provides computing resources over a network, typically through on-demand services.

These resources can include:

- Virtual machines.
- Containers.
- Object storage.
- Block storage.
- Relational databases.
- NoSQL databases.
- Networking.
- Identity and access management.
- Serverless execution.
- Monitoring and logging.
- AI and machine-learning services.

Instead of purchasing and maintaining every physical server, an organization can provision infrastructure through a cloud provider.

### **13.1.2 Cloud service models**

**Infrastructure as a Service (IaaS)**

Provides fundamental computing infrastructure.

Examples: virtual machines, virtual networks, block storage.

The customer manages the operating system, applications, and much of the software configuration.

**Platform as a Service (PaaS)**

Provides a managed application platform.

Examples: managed application hosting, database platforms, application runtimes.

The provider manages more of the underlying infrastructure.

**Software as a Service (SaaS)**

Provides complete software applications.

Examples: hosted collaboration platforms, email services, online CRM systems.

Users generally manage application-level settings and data rather than infrastructure.

### **13.1.3 Cloud deployment models**

- **Public cloud:** Infrastructure operated by a cloud provider and offered to multiple customers.
- **Private cloud:** Cloud infrastructure dedicated to one organization.
- **Hybrid cloud:** Integration of private infrastructure and public cloud services.
- **Multi-cloud:** Use of services from multiple cloud providers.

Multi-cloud does not automatically improve availability. It can also increase operational complexity, networking costs, identity-management complexity, and the number of systems that engineers must maintain.

### **13.1.4 Shared responsibility model**

Cloud security responsibilities are divided between the provider and customer.

| Responsibility                 | Typical ownership                        |
| ------------------------------ | ---------------------------------------- |
| Physical data centers          | Cloud provider                           |
| Physical servers               | Cloud provider                           |
| Cloud infrastructure platform  | Cloud provider                           |
| Guest OS configuration on IaaS | Customer                                 |
| Application security           | Customer                                 |
| User access management         | Customer                                 |
| Data classification            | Customer                                 |
| Network configuration          | Shared, depending on service             |
| Managed-service patching       | Provider or shared, depending on service |

A managed cloud database reduces infrastructure responsibilities, but it does not eliminate the customer's responsibility for database permissions, application security, data protection, or backups and recovery configuration.

### **13.1.5 Fundamental cloud architecture concepts**

**Compute**

- Virtual machines.
- Containers.
- Kubernetes clusters.
- Serverless functions.

**Storage**

- Object storage.
- Block storage.
- File storage.
- Managed databases.

**Networking**

- Virtual private networks.
- Subnets.
- Routing.
- Firewalls.
- Load balancers.
- DNS.
- Private connectivity.

**Identity and security**

- IAM.
- Service accounts.
- Roles and policies.
- Secrets management.
- Encryption and key management.

**Reliability**

- Availability zones.
- Regions.
- Replication.
- Backups.
- Disaster recovery.
- Health checks.

### **13.1.6 Regions and availability zones**

A cloud region is a geographical area containing cloud infrastructure. An availability zone is an isolated infrastructure location within a region, with independent failure characteristics.

A highly available application may distribute its components across multiple availability zones.

However, availability-zone redundancy alone does not guarantee application availability. The application, database, network, DNS, identity, and deployment processes must also be designed to tolerate failures.

## **13.2 AWS — Amazon Web Services**

### **13.2.1 What is AWS?**

**Amazon Web Services**

AWS is a cloud computing platform providing infrastructure, databases, networking, storage, security, analytics, AI, and application services.

Official documentation: [AWS documentation](https://docs.aws.amazon.com/`)

AWS provides a broad ecosystem of managed and infrastructure-level services.

### **13.2.2 Important AWS services**

| Category   | Service         | Purpose                                    |
| ---------- | --------------- | ------------------------------------------ |
| Compute    | EC2             | Virtual machines                           |
| Compute    | Lambda          | Serverless functions                       |
| Containers | ECS             | Container orchestration                    |
| Containers | EKS             | Managed Kubernetes                         |
| Containers | ECR             | Container image registry                   |
| Storage    | S3              | Object storage                             |
| Storage    | EBS             | Block storage                              |
| Storage    | EFS             | Managed file storage                       |
| Database   | RDS             | Managed relational databases               |
| Database   | Aurora          | Managed relational database engine         |
| Database   | DynamoDB        | Managed NoSQL database                     |
| Networking | VPC             | Virtual private cloud                      |
| Networking | Route 53        | DNS and domain services                    |
| Networking | ELB             | Load balancing                             |
| Security   | IAM             | Identity and access management             |
| Security   | KMS             | Key management                             |
| Security   | Secrets Manager | Secrets storage and rotation               |
| Monitoring | CloudWatch      | Monitoring and observability               |
| Messaging  | SQS             | Message queues                             |
| Messaging  | SNS             | Pub/sub notifications                      |
| Messaging  | EventBridge     | Event routing and integration              |
| Analytics  | Athena          | Querying data in supported storage sources |
| Analytics  | Glue            | Data integration and cataloguing           |

You do not need to master every AWS service. Understand the architectural categories and become proficient with the services relevant to the systems you operate.

### **13.2.3 AWS account and IAM architecture**

A typical AWS identity hierarchy includes:

- AWS account.
- IAM users, where required.
- IAM roles.
- IAM policies.
- Identity providers.
- Service roles.
- Permission boundaries and organization policies.

Prefer temporary credentials and role-based access over long-lived access keys.

Example IAM policy concept:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::example-bucket/reports/*"
      ]
    }
  ]
}
```

This policy grants read access to objects under a specific prefix. It does not grant access to all S3 resources.

Apply least privilege:

- Give services only the permissions they require.
- Avoid wildcard permissions when narrower permissions are practical.
- Separate development, staging, and production identities.
- Use MFA for privileged human access.
- Review unused roles and permissions.
- Audit access through appropriate logging services.

### **13.2.4 Amazon EC2**

EC2 provides virtual machine instances.

A typical EC2 workflow:

1. Select an operating-system image.
2. Choose an instance type.
3. Configure networking.
4. Configure security groups.
5. Attach storage.
6. Configure an IAM role.
7. Launch the instance.
8. Install and configure the application.
9. Configure monitoring and backups.

Example AWS CLI commands:

```
# List EC2 instances
aws ec2 describe-instances

# List available regions
aws ec2 describe-regions

# List security groups
aws ec2 describe-security-groups
```

The AWS CLI uses the active credentials and configuration. Always confirm the account and region before executing infrastructure-changing commands.

### **13.2.5 Amazon S3**

S3 provides object storage.

Common use cases:

- Documents.
- Images.
- Logs and exports.
- Backups.
- Data lake storage.
- Static website assets.
- ML datasets and artifacts.

Example:

```
# List buckets
aws s3 ls

# Upload a file
aws s3 cp report.csv s3://example-bucket/reports/

# Download a file
aws s3 cp s3://example-bucket/reports/report.csv .

# Sync a directory
aws s3 sync ./reports s3://example-bucket/reports/
```

Security practices:

- Keep buckets private by default.
- Use IAM policies and bucket policies carefully.
- Enable appropriate encryption.
- Consider versioning for important objects.
- Define lifecycle rules.
- Restrict public access.
- Monitor access and unusual activity.

### **13.2.6 Amazon RDS**

RDS provides managed relational databases.

It supports multiple database engines, including PostgreSQL and MySQL.

A typical architecture:

```
+-----------------------------------+
|            Application            |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          Private Network          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|           RDS Database            |
+-----------------------------------+
         /        |        \
        v         v         v
+------------+ +-------------+ +---------------+
| Automated  | | Read        | | Configuration |
| Backups    | | Replicas/HA | |               |
+------------+ +-------------+ +---------------+
```

Important concepts:

- Automated backups.
- Database snapshots.
- Multi-AZ deployments.
- Read replicas.
- Parameter groups.
- Database subnet groups.
- Encryption at rest and in transit.
- Monitoring and maintenance windows.

Understand the difference between a read replica and a high-availability standby. They solve different problems and should not be treated as interchangeable.

### **13.2.7 AWS VPC networking**

A VPC provides logically isolated networking.

Important components:

- CIDR blocks.
- Public and private subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Security groups.
- Network ACLs.
- VPC endpoints.
- VPN and private connectivity.

[If AWS Networking Confuses You — This Guide Is Your Missing Map | by Muhammad Shahbaj | Medium](https://images.openai.com/static-rsc-4/yuF0NBA9405e4do5FU7fAW3dvBFHDQ69ZK3P0FaDT_mD886EmJVuvT1Tvi4b4HWen_ipZ1Lba_1bybEvkmxft6WtVGvXE5FG-TKhqPwpAxmz1givpPPALHOYzzII9uVJ0fHCok7uqmHPxhpQ524MnLq0Wb4p_96dlKYM5s9QiKA?purpose=inline)

[medium.com](https://medium.com/%40shahbajcse/if-aws-networking-confuses-you-this-guide-is-your-missing-map-7da3dd55d1f5)

A common design:

- Public subnets host internet-facing load balancers.
- Private application subnets host backend services.
- Private database subnets host database systems.
- Outbound access is controlled through NAT or appropriate private endpoints.

Do not expose a production database directly to the public internet merely to simplify connectivity.

### **13.2.8 AWS application architecture example**

A cloud-hosted payment application might look like:

```
+-----------------------------------+
|   Client / Merchant Application   |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|             Route 53              |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|     Application Load Balancer     |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|       Application Services        |
|            (EC2 / ECS)            |
+-----------------------------------+
   |         |         |         |
   v         v         v         v
+------+  +------+  +------+  +------+
|Redis |  |RDS   |  |SQS / |  |S3    |
|Cache |  |PGSQL |  |Events|  |Store |
+------+  +------+  +------+  +------+
   |         |         |         |
   +---------+----+----+---------+
                  |
                  v
+-----------------------------------+
|     Security & Observability      |
| KMS / Secrets Mgr  |  CloudWatch  |
+-----------------------------------+
```

For payment systems, cloud architecture must additionally address:

- Payment-data classification.
- Network segmentation.
- HSM integration and key custody.
- Audit logging.
- Access control.
- Secure cryptographic operations.
- Regulatory scope.
- Availability and recovery objectives.

A cloud provider's compliance certifications do not automatically make a customer's deployed payment application compliant.

## **13.3 Google Cloud — Google Cloud Platform**

### **13.3.1 What is Google Cloud?**

**Google Cloud**

Google Cloud provides infrastructure, managed application platforms, databases, networking, analytics, security, and machine-learning services.

Official documentation: [Google Cloud documentation](https://cloud.google.com/docs)

### **13.3.2 Important Google Cloud services**

| Category         | Service                  | Purpose                                       |
| ---------------- | ------------------------ | --------------------------------------------- |
| Compute          | Compute Engine           | Virtual machines                              |
| Compute          | Cloud Run                | Managed container-based application execution |
| Compute          | Cloud Functions          | Event-driven functions                        |
| Containers       | Google Kubernetes Engine | Managed Kubernetes                            |
| Containers       | Artifact Registry        | Artifact and container registry               |
| Storage          | Cloud Storage            | Object storage                                |
| Database         | Cloud SQL                | Managed relational databases                  |
| Database         | Firestore                | Document database                             |
| Database         | Bigtable                 | Wide-column database                          |
| Database         | Spanner                  | Distributed relational database               |
| Networking       | VPC                      | Virtual networking                            |
| Networking       | Cloud Load Balancing     | Traffic distribution                          |
| Networking       | Cloud DNS                | DNS services                                  |
| Security         | IAM                      | Identity and access management                |
| Security         | Secret Manager           | Secrets management                            |
| Security         | Cloud KMS                | Key management                                |
| Monitoring       | Cloud Monitoring         | Metrics and monitoring                        |
| Monitoring       | Cloud Logging            | Centralized logging                           |
| Analytics        | BigQuery                 | Analytical data warehouse                     |
| Messaging        | Pub/Sub                  | Messaging and event distribution              |
| Data engineering | Dataflow                 | Managed data processing                       |

### **13.3.3 Google Cloud resource hierarchy**

Google Cloud organizes resources through a hierarchy:

```

Organization
    |
    +-- Folder
    |     |
    |     +-- Project A
    |     |     +-- Compute Engine
    |     |     +-- Cloud SQL
    |     |
    |     +-- Project B
    |           +-- Cloud Storage
    |
    +-- Folder
          |
          +-- Project C

```

Projects are fundamental resource and billing boundaries.

Use separate projects for environments or workloads when this improves isolation, governance, and operational control.

### **13.3.4 Google Cloud CLI**

The primary command-line tool is `gcloud`.

```
# Show current configuration
gcloud config list

# List projects
gcloud projects list

# Select a project
gcloud config set project PROJECT_ID

# List Compute Engine instances
gcloud compute instances list

# List Cloud Run services
gcloud run services list

# List Kubernetes clusters
gcloud container clusters list
```

Before making changes, confirm the active project, account, and region.

### **13.3.5 Cloud Run**

Cloud Run provides managed execution for containerized applications.

Typical workflow:

1. Build a container image.
2. Push the image to a registry.
3. Deploy the container to Cloud Run.
4. Configure environment variables and secrets.
5. Configure authentication and ingress.
6. Monitor execution and logs.

Example:

```bash
gcloud run deploy payment-api \
  --image=REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/payment-api:latest \
  --region=REGION \
  --no-allow-unauthenticated
```

This example intentionally does not enable unauthenticated access. Configure an appropriate identity and access policy for the intended clients.

### **13.3.6 BigQuery**

BigQuery is a managed analytical data warehouse.

It is designed for analytical queries over large datasets rather than replacing every transactional database.

Example SQL:

```sql
SELECT
    merchant_id,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_amount
FROM
    `project.dataset.transactions`
WHERE
    status = 'SUCCESS'
GROUP BY
    merchant_id
ORDER BY
    total_amount DESC;
```

A useful architectural separation is:

- PostgreSQL for operational transactions.
- BigQuery for large-scale analytical workloads.
- Redis for caching and transient data.
- Object storage for data lake files and archives.

### **13.3.7 Google Cloud and AWS comparison**

| Capability            | AWS                         | Google Cloud             |
| --------------------- | --------------------------- | ------------------------ |
| Virtual machines      | EC2                         | Compute Engine           |
| Object storage        | S3                          | Cloud Storage            |
| Managed PostgreSQL    | RDS for PostgreSQL          | Cloud SQL for PostgreSQL |
| Kubernetes            | EKS                         | GKE                      |
| Serverless containers | ECS/Fargate, other options  | Cloud Run                |
| Serverless functions  | Lambda                      | Cloud Functions          |
| IAM                   | AWS IAM                     | Cloud IAM                |
| Key management        | KMS                         | Cloud KMS                |
| Secrets               | Secrets Manager             | Secret Manager           |
| Monitoring            | CloudWatch                  | Cloud Monitoring         |
| Analytical warehouse  | Redshift, Athena and others | BigQuery                 |
| Messaging             | SQS, SNS, EventBridge       | Pub/Sub                  |

Service names and capabilities are not exact equivalents. Compare operational requirements, pricing, availability, supported regions, and integration needs before choosing a platform.

## **13.4 GitHub — Source Code Hosting and Collaboration**

### **13.4.1 What is GitHub?**

**GitHub**

GitHub is a platform for hosting Git repositories, collaborating on software, reviewing changes, managing issues, automating workflows, and publishing software.

Official documentation: [GitHub documentation](https://docs.github.com/)

Git and GitHub are different:

- Git is a distributed version-control system.
- GitHub is a platform that hosts Git repositories and provides collaboration and automation features.

Git fundamentals were covered in Part 09. This section focuses on GitHub as a software engineering platform.

### **13.4.2 Core GitHub features**

| Feature           | Purpose                                      |
| ----------------- | -------------------------------------------- |
| Repositories      | Store source code and project history        |
| Issues            | Track bugs, tasks, and feature requests      |
| Pull Requests     | Propose and review code changes              |
| Discussions       | Community and project conversations          |
| Projects          | Organize work and track progress             |
| Releases          | Publish versioned software releases          |
| Packages          | Store and distribute packages and containers |
| Actions           | Automate development workflows               |
| Wiki              | Maintain project documentation               |
| Security features | Identify and manage certain security risks   |

### **13.4.3 Repository structure**

A typical repository:

```
payment-platform/
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── release.yml
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── docs/
├── src/
├── tests/
├── scripts/
├── infrastructure/
│
├── .gitignore
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── pyproject.toml
```

The `.github` directory stores GitHub-specific configuration and automation.

### **13.4.4 Pull request lifecycle**

A pull request is a proposal to merge changes from one branch into another.

```
+-----------------------------------+
|       Create Feature Branch       |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|         Implement Changes         |<----------+
+-----------------------------------+           |
                  |                             |
                  v                             |
+-----------------------------------+           |
|          Commit and Push          |           |
+-----------------------------------+           |
                  |                             |
                  v                             |
+-----------------------------------+           |
|         Open Pull Request         |           |
+-----------------------------------+           |
                  |                             |
                  v                             |
+-----------------------------------+           |
|        Automated CI Checks        |           |
+-----------------------------------+           |
                  |                             |
                  v                             |
+-----------------------------------+           |
|            Code Review            |           |
+-----------------------------------+           |
                  |                             |
                  v                             |
        /-------------------\                   |
       /      Approved?      \                  |
      +-----------------------+                 |
        |                   |                   |
        | (No)              | (Yes)             |
        +-------------------+                   |
        |                   |                   |
        +-------------------+-------------------+
                            |
                            v
              +---------------------------+
              |           Merge           |
              +---------------------------+
                            |
                            v
              +---------------------------+
              |     Deploy / Release      |
              +---------------------------+
```

A good pull request should contain:

- Clear title.
- Problem statement.
- Description of the solution.
- Relevant issue reference.
- Testing evidence.
- Security or migration implications.
- Screenshots or API examples where useful.
- Known limitations.

### **13.4.5 Branch protection and repository governance**

Important controls include:

- Require pull requests before merging.
- Require appropriate approvals.
- Require successful CI checks.
- Require branches to be up to date where appropriate.
- Restrict force pushes.
- Restrict deletion of protected branches.
- Require signed commits where justified.
- Apply CODEOWNERS rules.
- Restrict production deployment permissions.

Example `CODEOWNERS`:

```
# Security-sensitive code
/src/security/       @security-team

# Infrastructure
/infrastructure/     @platform-team

# Payment processing
/src/payment/         @payment-team
```

CODEOWNERS helps identify responsible reviewers. It does not replace actual review or security approval.

### **13.4.6 GitHub security capabilities**

Useful repository security capabilities include:

- Dependabot alerts and updates.
- Secret scanning, where available and enabled.
- Code scanning.
- Dependency review.
- Security advisories.
- Private vulnerability reporting.
- Organization and repository access controls.

Security tooling should be configured according to the repository's language, build system, licensing requirements, and organizational policy.

### **13.4.7 GitHub engineering best practices**

- Keep repositories organized and documented.
- Protect default and release branches.
- Require automated tests for important changes.
- Review dependency changes.
- Never commit credentials or private keys.
- Use least-privilege repository permissions.
- Pin or verify third-party CI dependencies where appropriate.
- Use release tags and maintain changelogs.
- Separate source code from environment-specific secrets.
- Maintain a clear contribution and review process.

## **13.5 GitHub Actions — CI/CD and Workflow Automation**

### **13.5.1 What is GitHub Actions?**

**GitHub Actions**

GitHub Actions automates software workflows in response to repository events, schedules, manual triggers, and other supported events.

Official documentation: [GitHub Actions documentation](https://docs.github.com/en/actions)

Common use cases:

- Build applications.
- Run unit and integration tests.
- Run linters and formatters.
- Perform security scanning.
- Build Docker images.
- Publish packages.
- Deploy applications.
- Automate documentation.
- Generate release artifacts.

### **13.5.2 Core concepts**

| Concept     | Meaning                                                   |
| ----------- | --------------------------------------------------------- |
| Workflow    | An automated process                                      |
| Event       | Trigger that starts a workflow                            |
| Job         | A group of steps executed on a runner                     |
| Step        | Individual command or action                              |
| Runner      | Machine that executes jobs                                |
| Action      | Reusable automation component                             |
| Artifact    | File or output retained from a workflow                   |
| Environment | Deployment target with configuration and protection rules |
| Secret      | Protected value used by workflows                         |

### **13.5.3 Workflow structure**

Workflow files are YAML files stored under:

```
.github/workflows/
```

Example:

```yaml
name: Python CI

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: |
          pytest
```

This is an illustrative workflow. In production, use versions appropriate to the repository, verify third-party actions, and pin action references to reviewed immutable commit SHAs when stronger supply-chain control is required.

### **13.5.4 CI versus CD**

**Continuous Integration (CI)**

Developers integrate changes frequently, with automated builds and tests validating the changes.

**Continuous Delivery**

Software is kept in a deployable state, and production releases can be performed through an approved process.

**Continuous Deployment**

Validated changes are automatically deployed to production without a separate manual release decision.

These are different levels of automation. A team can have mature CI without fully automated production deployment.

### **13.5.5 A more complete CI workflow**

```yaml
name: Application CI

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  quality:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest ruff

      - name: Lint
        run: ruff check .

      - name: Test
        run: pytest -q
```

### **13.5.6 Matrix builds**

Matrix builds run the same job against multiple configurations.

```
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - run: |
          python -m pip install -r requirements.txt
          pytest
```

This can identify compatibility problems across supported runtime versions.

### **13.5.7 Secrets and permissions**

Never hardcode credentials inside workflow files.

Use:

- Repository or organization secrets.
- Environment secrets.
- OpenID Connect federation for supported cloud deployments.
- Short-lived credentials.
- Least-privilege workflow permissions.

Example secret reference:

```
env:
  API_TOKEN: ${{ secrets.API_TOKEN }}
```

Be careful when workflows execute untrusted pull-request code. Avoid exposing privileged secrets or write permissions to untrusted contributions.

### **13.5.8 Secure CI/CD principles**

- Apply least privilege to `GITHUB_TOKEN`.
- Review third-party actions.
- Pin action dependencies appropriately.
- Avoid exposing secrets in logs.
- Use isolated runners for sensitive workflows.
- Separate build and deployment permissions.
- Protect production environments.
- Verify artifacts before deployment.
- Generate and retain software supply-chain evidence.
- Maintain an audit trail for production releases.

For payment applications, CI/CD should additionally include relevant secure coding checks, dependency scanning, secrets detection, testing, approval gates, and release integrity controls.

## **13.6 Docker — Containers and Application Packaging**

### **13.6.1 What is Docker?**

**Docker**

Docker provides tools for building, distributing, and running applications in containers.

Official documentation: [Docker documentation](https://docs.docker.com/)

A container packages an application and its required runtime dependencies into an isolated execution environment.

### **13.6.2 Virtual machines vs containers**

[Part 21: Virtualization & Containers | Computer Architecture & OS Mastery - Wasil Zafar](https://images.openai.com/static-rsc-4/7ME8V5msWkHVqk4QBDeu5FfOHq_zn3Ms4ZFik8q7WDjBs5RM92XugCjuErU9pCkJQm-mOMVSwpeKUW5zwrnR1CE_Wdu6RwDKx_K3mxymBjx9pXHxtSo2Mz2ylMeHYqll_fuo51GGFnpt62aK-S5Bj6AEA0WxjVpavsWz8NI7Vbg?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/computer-architecture/comp-arch-virtualization.html)

| Characteristic | Virtual Machine             | Container                            |
| -------------- | --------------------------- | ------------------------------------ |
| Isolation      | Virtualized machine         | OS-level isolation                   |
| Guest OS       | Usually includes its own OS | Shares host kernel                   |
| Startup        | Usually slower              | Usually faster                       |
| Resource use   | Often higher                | Often lower                          |
| Packaging      | VM image                    | Container image                      |
| Typical use    | Full OS isolation           | Application packaging and deployment |

Containers are not miniature virtual machines. They share the host kernel and rely on operating-system isolation mechanisms.

### **13.6.3 Docker architecture**

Important components:

- Docker CLI.
- Docker daemon or container engine.
- Images.
- Containers.
- Registries.
- Volumes.
- Networks.
- Build system.

```
+-----------------------------------+
|            Docker CLI             |
+-----------------------------------+
                  |
                  v
+-----------------------------------+       +-------------------------+
|           Docker Engine           |<----->|     Image Registry      |
+-----------------------------------+       +-------------------------+
   |         |         |         |
   v         v         v         v
+------+  +----------+  +--------+  +-------+
|Images|  |Containers|  |Networks|  |Volumes|
+------+  +----------+  +--------+  +-------+
```

### **13.6.4 Important Docker terminology**

| Term       | Explanation                                    |
| ---------- | ---------------------------------------------- |
| Image      | Immutable application template                 |
| Container  | Running instance of an image                   |
| Dockerfile | Instructions for building an image             |
| Registry   | Image distribution service                     |
| Volume     | Persistent storage mechanism                   |
| Network    | Container communication mechanism              |
| Compose    | Tool for defining multi-container applications |
| Layer      | Image filesystem build layer                   |

### **13.6.5 Basic Docker commands**

```
# Check Docker version
docker --version

# Download an image
docker pull nginx

# List images
docker images

# Run a container
docker run -d --name web -p 8080:80 nginx

# List running containers
docker ps

# View logs
docker logs web

# Enter a running container
docker exec -it web sh

# Stop a container
docker stop web

# Remove a container
docker rm web
```

The `-p 8080:80` option maps host port 8080 to container port 80.

### **13.6.6 Dockerfile**

A Dockerfile defines how an image is built.

Example for a Python application:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t my-python-app .

docker run -d \
  --name python-app \
  -p 8000:8000 \
  my-python-app
```

### **13.6.7 Docker Compose**

Compose is useful for defining local multi-container environments.

Example application:

- Django REST API.
- PostgreSQL.
- Redis.

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_HOST: db
      DATABASE_NAME: appdb
      DATABASE_USER: appuser
      DATABASE_PASSWORD: ${DB_PASSWORD}
      REDIS_HOST: redis
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7

volumes:
  postgres_data:
```

This is a local-development illustration. For production:

- Use supported and reviewed image versions.
- Do not rely on development passwords.
- Configure persistence and backup policies.
- Restrict network access.
- Define resource limits.
- Configure health checks.
- Use managed secrets.
- Apply appropriate image and dependency scanning.

### **13.6.8 Docker networking**

Docker supports several networking modes.

| Network type | Typical purpose                                                         |
| ------------ | ----------------------------------------------------------------------- |
| Bridge       | Default isolated container networking                                   |
| Host         | Container shares host network namespace                                 |
| None         | No network connectivity                                                 |
| Overlay      | Multi-host container networking in supported orchestration environments |

Compose services on the same network can generally reach each other by service name.

For example, an API container can connect to a PostgreSQL service at hostname `db`, rather than using `localhost`.

### **13.6.9 Persistent storage**

Container writable layers are generally not the right place for important persistent application data.

Use volumes:

```bash
docker volume create postgres_data

docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=change-this \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:16
```

The example password is illustrative and must not be used in a real deployment.

### **13.6.10 Multi-stage builds**

Multi-stage builds separate build dependencies from the final runtime image.

Example Rust application:

```dockerfile
FROM rust:slim AS builder

WORKDIR /app

COPY Cargo.toml Cargo.lock ./
COPY src ./src

RUN cargo build --release

FROM debian:bookworm-slim

WORKDIR /app

COPY --from=builder \
  /app/target/release/myapp \
  /usr/local/bin/myapp

CMD ["myapp"]
```

This reduces the amount of build tooling included in the final image.

Production images should also include required runtime libraries, non-root execution, and appropriate certificate and timezone data where needed.

### **13.6.11 Docker security**

- Use trusted base images.
- Pin image versions or digests.
- Run as a non-root user when possible.
- Avoid embedding secrets in image layers.
- Minimize installed packages.
- Scan images for vulnerabilities.
- Restrict Linux capabilities.
- Use read-only filesystems where practical.
- Avoid privileged containers.
- Set CPU and memory limits.
- Keep the host and container engine updated.
- Sign and verify images where appropriate.

### **13.6.12 Docker vs Kubernetes**

Docker is commonly used for container image building and local container workflows.

Kubernetes is a container orchestration platform.

| Docker                             | Kubernetes                                 |
| ---------------------------------- | ------------------------------------------ |
| Builds container images            | Orchestrates containers                    |
| Runs individual containers         | Schedules workloads across nodes           |
| Provides local Compose workflows   | Provides cluster-level deployment          |
| Manages local networks and volumes | Coordinates cluster networking and storage |
| Commonly used by developers        | Commonly used for production orchestration |

Docker is not a prerequisite for Kubernetes in every architecture, and Kubernetes does not require Docker Engine as its container runtime.

## **13.7 Nginx — Web Server, Reverse Proxy, and Load Balancer**

### **13.7.1 What is Nginx?**

**Nginx**

Nginx is a web server that can also function as a reverse proxy, load balancer, HTTP cache, and gateway for application services.

Official documentation: [Nginx documentation](https://nginx.org/en/docs/)

Nginx is commonly placed in front of applications such as Django, Flask, Node.js, and Rust HTTP services.

### **13.7.2 Forward proxy vs reverse proxy**

**Forward proxy**

A client connects to a proxy, which makes requests to external servers on the client's behalf.

**Reverse proxy**

A client connects to a reverse proxy, which forwards the request to one of the backend servers.

[Forward Proxy, Transparent Proxy, and Reverse Proxy](https://images.openai.com/static-rsc-4/EQRm_VG8kmII2aHo7hbR3PXEktWMlqAdCrfK_SVAxGOyShbYDxiac5ehnogbK4TnH4my-16pwmq-xS1ZWUCHBs8XjdOjMJ80ojC0PMB0VlsVDRn03JSkT1VrzBtJiWs2P7h-C7W_aGb6jhHtgxS_uj4APcdTBVxevceEdPfyzU8?purpose=inline)

**Forward proxy**

Represents clients when accessing external services.

[Forward vs Reverse Proxy: The Unsung Gatekeepers of Backend Architecture | by Frank Edomaruse | Medium](https://images.openai.com/static-rsc-4/u4sKxDeg9a_C7tQi7mR-P1fw1IYU_H5_eX034cm_74vCUyzoeLhHbuZFaPMvvkjkGLWFVdzaQ1na89O1g2UwDL8YtnwAV0_j8HdJYERkR12vCzyLHARc7qZLIpzropmRJuIhbF9_Sy9K8U21Nc7otiMzw2HDxtjFtLmlujE39RA?purpose=inline)

**Reverse proxy**

Represents backend services to incoming clients.

### **13.7.3 Common Nginx use cases**

- Serving static files.
- TLS termination.
- Reverse proxying.
- Load balancing.
- HTTP caching.
- Compression.
- Request routing.
- Rate limiting.
- Access logging.
- Security header management.

### **13.7.4 Basic Nginx configuration**

A simple static website:

```
server {
    listen 80;
    server_name example.com;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### **13.7.5 Reverse proxy to Django**

Suppose Django runs locally on port 8000.

```
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The browser communicates with Nginx, and Nginx forwards requests to Django.

The application must be configured to trust forwarded headers only from known proxies. Incorrect proxy trust configuration can create security problems, including incorrect client IP identification and HTTPS detection.

### **13.7.6 Load balancing**

Nginx can distribute traffic among multiple backend instances.

```
upstream payment_backend {
    least_conn;

    server 10.0.1.10:8000;
    server 10.0.1.11:8000;
    server 10.0.1.12:8000;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://payment_backend;
    }
}
```

Common distribution strategies include:

- Round robin.
- Least connections.
- IP hash.
- Weighted distribution.

The appropriate method depends on session handling, backend capacity, application behavior, and availability requirements.

### **13.7.7 TLS termination**

Nginx can terminate HTTPS and forward requests to an application over a protected internal connection.

```
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;

    location / {
        proxy_pass http://127.0.0.1:8000;
    }
}
```

This is a minimal illustration. A production TLS configuration must use supported protocols and cipher suites, secure private-key permissions, certificate renewal, and appropriate backend transport security.

For sensitive payment environments, do not assume that an internal HTTP connection is automatically acceptable merely because public traffic uses HTTPS.

### **13.7.8 Rate limiting**

Nginx supports request-rate limiting.

```
http {
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    server {
        listen 80;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://127.0.0.1:8000;
        }
    }
}
```

Rate limiting helps control excessive requests but is not a complete authentication, authorization, or distributed denial-of-service defence.

### **13.7.9 Useful commands**

```
# Test configuration
sudo nginx -t

# Reload configuration
sudo nginx -s reload

# Check service status
sudo systemctl status nginx

# Restart service
sudo systemctl restart nginx

# View logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

### **13.7.10 Nginx best practices**

- Use HTTPS for public endpoints.
- Keep private keys protected.
- Configure sensible timeouts.
- Set request-body size limits.
- Use rate limiting where appropriate.
- Configure access and error logs.
- Avoid exposing internal service ports.
- Configure trusted proxy boundaries.
- Monitor upstream failures and latency.
- Test configuration before reloading.

## **13.8 Vagrant — Reproducible Development Environments**

### **13.8.1 What is Vagrant?**

**Vagrant**

Vagrant provides a way to define and provision reproducible virtual development environments using configuration files.

Official documentation: [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs)

Vagrant is useful when developers need consistent operating-system environments rather than only application-level containers.

### **13.8.2 Why use Vagrant?**

Imagine a team developing a Linux application while individual developers use different host operating systems.

Without a consistent environment, differences in:

- OS versions.
- Installed packages.
- System libraries.
- Network configuration.
- Permissions.
- Compiler toolchains.

can create inconsistent results.

Vagrant helps define a common virtual-machine environment.

### **13.8.3 Vagrant architecture**

```
+-----------------------------------+
|             Developer             |
+-----------------------------------+
         /                 \
        v                   v
+---------------+   +---------------+
|  Vagrantfile  |-->|  Vagrant CLI  |
+---------------+   +---------------+
                            |
                            v
+-----------------------------------+
|             Provider              |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          Virtual Machine          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|           Provisioning            |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Configured Development Environment|
+-----------------------------------+
```

Providers can include compatible virtualization platforms such as VirtualBox and other supported providers.

### **13.8.4 Basic Vagrantfile**

```
Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"

  config.vm.hostname = "development"

  config.vm.network "private_network",
    ip: "192.168.56.10"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 4096
    vb.cpus = 2
  end
end
```

Box availability and provider compatibility depend on the installed Vagrant environment.

### **13.8.5 Common commands**

```
# Initialize a project
vagrant init

# Start the VM
vagrant up

# Connect through SSH
vagrant ssh

# Check status
vagrant status

# Suspend
vagrant suspend

# Resume
vagrant resume

# Halt
vagrant halt

# Destroy the VM
vagrant destroy
```

### **13.8.6 Provisioning**

Vagrant can install packages and configure a machine.

Example shell provisioner:

```
Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y \
      git \
      curl \
      build-essential \
      python3 \
      python3-pip
  SHELL
end
```

Provisioning helps ensure that every developer starts with a known baseline.

### **13.8.7 Vagrant vs Docker**

| Vagrant                                     | Docker                           |
| ------------------------------------------- | -------------------------------- |
| Manages virtual development environments    | Manages application containers   |
| Often provisions complete operating systems | Shares the host kernel           |
| Useful for OS-level testing                 | Useful for application packaging |
| Can test system services and OS behavior    | Isolates application processes   |
| Generally heavier                           | Generally lighter                |

A project can use both: Vagrant to create a Linux development VM, and Docker inside that VM to run application services.

### **13.8.8 When Vagrant is useful**

- Embedded Linux development.
- OS-level testing.
- Cross-platform development environments.
- Legacy application compatibility.
- Networking experiments.
- Reproducible infrastructure labs.
- Learning Linux system administration.

## **13.9 Mosquitto — MQTT Broker and IoT Messaging**

### **13.9.1 What is Mosquitto?**

**Eclipse Mosquitto**

Mosquitto is a lightweight MQTT broker suitable for IoT devices, edge gateways, and distributed messaging systems.

Official documentation: [Mosquitto documentation](https://mosquitto.org/documentation/)

MQTT stands for Message Queuing Telemetry Transport.

It is a lightweight publish/subscribe messaging protocol designed for communication between devices and services.

### **13.9.2 MQTT architecture**

MQTT commonly uses three roles:

- **Publisher:** Sends messages to topics.
- **Subscriber:** Receives messages from topics to which it subscribes.
- **Broker:** Receives messages and distributes them to matching subscribers.

```
+-----------------------------------+
|   Sensor / Payment Terminal       |
+-----------------------------------+
                  |
                  | (Publish)
                  v
+-----------------------------------+
|           MQTT Broker             |
|            (Mosquitto)            |
+-----------------------------------+
         /        |        \
(Subscribe)   (Subscribe)  (Subscribe)
       /          |          \
      v           v           v
+------------+ +---------+ +-----------+
| IoT Server | | Mobile  | | Payment   |
|            | | App     | | Terminal  |
+------------+ +---------+ +-----------+
      |
      | (Publish)
      v
+-----------------------------------+
|         Analytics Service         |
+-----------------------------------+
```

The publisher and subscriber do not need to know each other's network addresses. They communicate through the broker and topic system.

### **13.9.3 MQTT topics**

Topics organize messages hierarchically.

Examples:

```
devices/device001/telemetry
devices/device001/status
devices/device001/commands

merchants/merchant001/transactions
terminals/terminal001/notifications
```

Wildcard subscriptions:

- `+` matches one topic level.
- `#` matches multiple levels.

Example:

```
devices/+/telemetry
```

Matches telemetry from one level of device identifiers.

```
devices/#
```

Matches all topics under `devices`.

Topic naming should be designed carefully. Avoid exposing sensitive information in topic names.

### **13.9.4 MQTT quality of service**

MQTT provides three QoS levels:

| QoS | Delivery guarantee                           | Meaning                     |
| --- | -------------------------------------------- | --------------------------- |
| 0   | At most once                                 | No delivery acknowledgement |
| 1   | At least once                                | Delivery may be duplicated  |
| 2   | Exactly once at MQTT protocol delivery level | More handshake overhead     |

A critical distinction: QoS 2 does not make an entire business transaction exactly-once. Application-level duplicate handling, idempotency, persistence, and state management are still required.

### **13.9.5 Retained messages**

A retained message allows the broker to store the latest retained message for a topic and send it to new subscribers.

Example use:

```
devices/device001/status
```

A retained status message can communicate the latest known device status when a subscriber joins.

Do not retain sensitive or short-lived transaction notifications unless there is an explicit and carefully designed requirement. Retained messages can persist beyond the lifetime of the original publisher.

### **13.9.6 Last Will and Testament**

MQTT supports a Last Will and Testament (LWT).

A client can register a message that the broker publishes if the client disconnects unexpectedly.

Example:

```
devices/device001/status = offline
```

This can support device presence monitoring.

However, an offline notification is not necessarily an immediate or perfect indication of physical device failure. It depends on connection state and keepalive behavior.

### **13.9.7 Mosquitto installation and commands**

On a Debian/Ubuntu-based system:

```
sudo apt update

sudo apt install mosquitto mosquitto-clients
```

Start and enable the service:

```
sudo systemctl enable mosquitto

sudo systemctl start mosquitto

sudo systemctl status mosquitto
```

Subscribe:

```
mosquitto_sub \
  -h localhost \
  -t "devices/+/telemetry"
```

Publish:

```
mosquitto_pub \
  -h localhost \
  -t "devices/device001/telemetry" \
  -m '{"temperature":25.4}'
```

### **13.9.8 MQTT configuration**

A simplified Mosquitto configuration:

```
listener 1883

allow_anonymous false

password_file /etc/mosquitto/passwd

persistence true

persistence_location /var/lib/mosquitto/
```

For secure deployments, configure TLS on an appropriate listener:

```
listener 8883

cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key

allow_anonymous false
```

The example is illustrative. Production deployments must also configure user or certificate authentication, authorization, file permissions, certificate lifecycle, and appropriate network exposure.

### **13.9.9 MQTT security**

- Use TLS.
- Authenticate clients.
- Apply topic-level ACLs.
- Disable anonymous access.
- Restrict broker network access.
- Rotate credentials and certificates.
- Protect private keys.
- Monitor client connections.
- Configure persistence and backup requirements.
- Define message expiration and retention policies.
- Implement application-level idempotency.

### **13.9.10 Payment-terminal notification example**

Consider a bank-to-terminal notification architecture:

```
Payment Terminal     Mosquitto Broker      FEWA IoT API           Bank
        |                    |                    |                  |
        |                    |                    |<-- HTTPS POST ---| (notification)
        |                    |                    |                  |
        |                    |                    |-- Authenticate & validate
        |                    |                    |-- Check idempotency
        |                    |                    |                  |
        |                    |<-- Publish --------| (notification)   |
        |                    |                    |                  |
        |<-- Deliver --------| (subscribed topic) |                  |
        |                    |                    |                  |
        |-- Validate & process message            |                  |
        |-- Play voice notification               |                  |
```

A useful topic design might be:

```
terminals/{terminal_id}/notifications
```

A payload might include:

```
{
  "messageId": "MSG-10001",
  "transactionId": "TXN-10001",
  "merchantName": "Example Store",
  "amount": 2500.00,
  "currency": "NPR",
  "status": "SUCCESS",
  "timestamp": "2026-11-30T09:30:00Z"
}
```

The example is illustrative and should be adapted to the API's actual contract.

Important application-level safeguards:

- Authenticate the bank API request.
- Authorize the requested terminal destinations.
- Validate the message schema.
- Apply idempotency using a stable message identifier.
- Avoid publishing sensitive cardholder data.
- Protect broker credentials.
- Define message delivery and retry behavior.
- Handle duplicate notifications at the terminal.
- Monitor message delivery failures.

## **13.10 Prometheus — Metrics Collection and Monitoring**

### **13.10.1 What is Prometheus?**

**Prometheus**

Prometheus collects and stores time-series metrics, supports querying through PromQL, and integrates with alerting systems.

Official documentation: [Prometheus documentation](https://prometheus.io/docs/)

Prometheus is particularly useful for:

- Application monitoring.
- Infrastructure monitoring.
- Service health.
- Latency measurement.
- Resource utilization.
- Alerting.
- Capacity planning.

### **13.10.2 Metrics vs logs vs traces**

These three observability signals answer different questions.

| Signal  | Answers                            | Example                      |
| ------- | ---------------------------------- | ---------------------------- |
| Metrics | How much? How often? How long?     | Request rate, CPU, latency   |
| Logs    | What happened?                     | Payment authorization failed |
| Traces  | Where did time go across services? | API → switch → acquirer      |

[Monitoring Server Software: A Complete Guide for 2026](https://images.openai.com/static-rsc-4/NYsuM1dQw4xIwn_hvX_gusIT81o1lryNdhUIX3ArSq3_IrzlUqmvIPZSLX1dX4btexMAKQ67p3hanfWC3mYdT1Rg-J_hnaub7WH9Vf2i9SzrKS9C5ovuMOIR2DWhMQqseQ5wetBVGdrUrigk4tzMcvGyWD70cIoOS7ZEljgjCcE?purpose=inline)

[fivenines.io](https://fivenines.io/blog/monitoring-server-software/)

Prometheus focuses primarily on metrics. It is not a complete centralized logging or distributed tracing platform.

### **13.10.3 Prometheus architecture**

```
+--------------------------+  +---------------+
| Application Metrics      |  | Node          |
| Endpoint                 |  | Exporter      |
+--------------------------+  +---------------+
             |                        |
+------------+                        +------------+
|  +---------------+  +---------------+  +--------+  |
|  | Database      |  | MQTT / Custom |  | ...    |  |
|  | Exporter      |  | Exporter      |  |        |  |
|  +---------------+  +---------------+  +--------+  |
+------------+                        +------------+
             \            |            /
              v           v           v
         +---------------------------------+
         |        Prometheus Server        |
         +---------------------------------+
               /                       \
              v                         v
+-----------------------------+   +-----------------------------+
|       PromQL Queries        |   |         Alert Rules         |
+-----------------------------+   +-----------------------------+
              |                                 |
              v                                 v
+-----------------------------+   +-----------------------------+
|          Grafana            |   |        Alertmanager         |
+-----------------------------+   +-----------------------------+
                                                |
                                                v
                                  +-----------------------------+
                                  |    Notification Channels    |
                                  +-----------------------------+
```

Prometheus generally uses a pull-based model: it periodically scrapes configured targets.

Some systems can also use intermediaries or other supported ingestion patterns.

### **13.10.4 Instrumenting an application**

Python example using the Prometheus client library:

```python
import time
from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server,
)

REQUEST_COUNT = Counter(
    "app_requests_total",
    "Total application requests",
    ["method", "endpoint", "status"],
)
REQUEST_DURATION = Histogram(
    "app_request_duration_seconds",
    "Request duration",
)
ACTIVE_CONNECTIONS = Gauge(
    "app_active_connections",
    "Number of active connections",
)


def process_request() -> None:
    """Simulate a request lifecycle while recording metrics and connection state."""
    start = time.perf_counter()
    ACTIVE_CONNECTIONS.inc()
    try:
        time.sleep(0.05)
        REQUEST_COUNT.labels(
            method="POST",
            endpoint="/api/transactions",
            status="200",
        ).inc()
    finally:
        REQUEST_DURATION.observe(time.perf_counter() - start)
        ACTIVE_CONNECTIONS.dec()


if __name__ == "__main__":
    start_http_server(8000)
    process_request()
```

In production, instrument actual request middleware and business operations instead of relying on a simulated loop.

### **13.10.5 Prometheus metric types**

| Type      | Purpose                               | Example              |
| --------- | ------------------------------------- | -------------------- |
| Counter   | Monotonically increasing total        | Total requests       |
| Gauge     | Value that can increase or decrease   | Active connections   |
| Histogram | Observations distributed into buckets | Request duration     |
| Summary   | Quantile and count/sum observations   | Latency distribution |

Histograms are particularly useful when calculating latency percentiles across aggregated instances.

### **13.10.6 PromQL fundamentals**

PromQL is the Prometheus query language.

Total HTTP requests:

```
app_requests_total
```

Request rate over five minutes:

```
rate(app_requests_total[5m])
```

HTTP error rate:

```
sum(rate(app_requests_total{status=~"5.."}[5m]))
```

Error ratio:

```
sum(rate(app_requests_total{status=~"5.."}[5m]))
/
sum(rate(app_requests_total[5m]))
```

A histogram-based approximate 95th-percentile request latency:

```
histogram_quantile(
  0.95,
  sum by (le) (
    rate(app_request_duration_seconds_bucket[5m])
  )
)
```

These examples assume the corresponding metrics are being exposed with the stated names and labels.

### **13.10.7 Exporters**

Exporters expose metrics from systems that do not natively expose Prometheus metrics.

Examples:

- Node Exporter: Linux system metrics.
- Database exporters: database metrics.
- Blackbox Exporter: endpoint probing.
- Application-specific exporters: business or service metrics.

Exporters should be protected because monitoring endpoints can reveal infrastructure information.

### **13.10.8 Alerting**

An illustrative alert rule:

```
groups:
  - name: application-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(app_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(app_requests_total[5m]))
          > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Application error rate is high"
          description: "More than 5% of requests are failing."
```

Alert design should account for:

- Duration.
- Severity.
- Business impact.
- Alert ownership.
- Notification routing.
- Suppression and grouping.
- Runbooks.
- Escalation policies.

Avoid alerting on every minor metric fluctuation. Excessive alerts create alert fatigue.

### **13.10.9 Monitoring payment systems**

Useful application metrics:

```
payment_authorizations_total
payment_authorization_failures_total
payment_authorization_duration_seconds
payment_reversals_total
payment_settlement_records_total
payment_switch_active_connections
payment_acquirer_timeout_total
```

Useful infrastructure metrics:

- CPU utilization.
- Memory utilization.
- Disk space.
- Network traffic.
- Database connection pool usage.
- Queue depth.
- MQTT broker connections.
- Message publish/subscribe rates.
- Service uptime.

Do not use sensitive values such as card numbers, account numbers, transaction references, or terminal serial numbers as unrestricted metric labels. High-cardinality labels can cause serious storage and performance problems and may expose sensitive information.

## **13.11 Grafana — Dashboards and Observability**

### **13.11.1 What is Grafana?**

**Grafana**

Grafana is an observability and visualization platform used to query, visualize, explore, and alert on data from supported data sources.

Official documentation: [Grafana documentation](https://grafana.com/docs/)

Grafana can visualize data from:

- Prometheus.
- PostgreSQL.
- InfluxDB.
- Loki.
- Elasticsearch-compatible sources.
- Cloud monitoring platforms.
- Other supported data sources.

Grafana is not itself a replacement for every underlying database or metrics collection system. It commonly queries external data sources.

### **13.11.2 Grafana architecture**

```
+---------------+  +------------+  +------------+  +------------------+  +------------------+
|  Prometheus   |  |  Grafana   |  | PostgreSQL |  |       Loki       |  | Cloud Monitoring |
+---------------+  +------------+  +------------+  +------------------+  +------------------+
        |                 |               |                   |                      |
        |                 |               |                   |         +------------+
        +-----------------+---------------+-------------------+---------+
                                          |
                                          v
                           +-----------------------------+
                           |     Other Data Sources      |
                           +-----------------------------+
                                          |
                     +--------------------+--------------------+
                     |                    |                    |
                     v                    v                    v
             +---------------+    +---------------+    +---------------+
             |  Dashboards   |    |    Explore    |    |   Alerting    |
             +---------------+    +---------------+    +---------------+
                                                                   |
                                                                   v
                                                     +---------------------------+
                                                     |  Engineering / Operations |
                                                     +---------------------------+
                                                                   |
                                                                   v
                                                     +---------------------------+
                                                     |   Notification Channels   |
                                                     +---------------------------+
```

### **13.11.3 Grafana concepts**

| Concept      | Meaning                                               |
| ------------ | ----------------------------------------------------- |
| Data source  | System from which Grafana queries data                |
| Dashboard    | Collection of related visualizations                  |
| Panel        | Individual visualization                              |
| Query        | Request for data from a source                        |
| Variable     | Dynamic dashboard parameter                           |
| Annotation   | Event displayed on a timeline                         |
| Alert rule   | Condition that generates an alert                     |
| Folder       | Dashboard organization and permissions                |
| Provisioning | Configuration-managed dashboard and data-source setup |

### **13.11.4 Dashboard types**

Useful dashboards include:

**Infrastructure dashboard**

- CPU.
- Memory.
- Disk utilization.
- Network traffic.
- Host availability.

**Application dashboard**

- Request rate.
- Error rate.
- Latency.
- Active connections.
- Dependency failures.

**Database dashboard**

- Connection utilization.
- Query performance.
- Cache hit ratio.
- Lock contention.
- Replication lag.

**IoT dashboard**

- Device connectivity.
- MQTT message rate.
- Sensor readings.
- Device uptime.
- Failed device communication.

**Payment operations dashboard**

- Authorization volume.
- Authorization success/failure rate.
- Acquirer response latency.
- Switch availability.
- Reversal counts.
- Settlement processing status.

### **13.11.5 Example dashboard design**

**Payment platform — illustrative dashboard**

Requests / minute

# **1,250**

Illustrative value

Success rate

# **98.7%**

Illustrative value

P95 latency

# **240 ms**

Illustrative value

Active services

# **8 / 8**

Illustrative value

These figures are mock dashboard values, not live monitoring data.

### **13.11.6 Provisioning dashboards**

For production, dashboards and data-source definitions should be managed as configuration rather than manually created and forgotten.

A dashboard provisioning configuration can reference JSON dashboard files:

```
apiVersion: 1

providers:
  - name: Engineering
    orgId: 1
    folder: Engineering
    type: file
    disableDeletion: true
    updateIntervalSeconds: 30
    options:
      path: /etc/grafana/dashboards
```

Benefits:

- Version-controlled dashboards.
- Reproducible environments.
- Easier disaster recovery.
- Consistent dashboards across staging and production.
- Reviewable operational changes.

### **13.11.7 Grafana best practices**

- Organize dashboards by service and responsibility.
- Use consistent naming.
- Include units and descriptions.
- Provide links to runbooks.
- Use variables to support environment and service filtering.
- Avoid excessive dashboard panels.
- Restrict access to sensitive dashboards.
- Provision dashboards as code.
- Define alert ownership.
- Test dashboards after metric schema changes.

## **13.12 Insomnia — API Development and Testing**

### **13.12.1 What is Insomnia?**


**Insomnia**

Insomnia is an API development tool for constructing requests, testing endpoints, managing environments, and working with API specifications.

Official documentation: [Insomnia documentation](https://developer.konghq.com/insomnia/)

It is useful when developing REST, GraphQL, and other supported API interfaces.

### **13.12.2 Core features**

- HTTP request construction.
- REST API testing.
- GraphQL requests.
- Authentication configuration.
- Environment variables.
- Request collections.
- Response inspection.
- API specification workflows.
- Automated API testing capabilities.
- Collaboration and project organization, depending on the available edition and configuration.

### **13.12.3 HTTP request example**

Suppose an API exposes:

```
POST /api/v1/transactions
```

Request headers:

```
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Request body:

```
{
  "merchantId": "M001",
  "amount": 2500.00,
  "currency": "NPR",
  "transactionType": "PURCHASE"
}
```

In Insomnia:

1. Create or open a request collection.
2. Create a new HTTP request.
3. Set the method to `POST`.
4. Enter the endpoint URL.
5. Configure authentication.
6. Add headers.
7. Enter the JSON body.
8. Send the request.
9. Inspect the response status, headers, and body.

### **13.12.4 Environment variables**

Instead of hardcoding a URL in every request, define environments.

Example development environment:

```
{
  "base_url": "http://localhost:8000",
  "access_token": "development-token"
}
```

Request URL:

```
{{ base_url }}/api/v1/transactions
```

Use separate environments for:

- Local development.
- Testing.
- Staging.
- Production.

Do not store production secrets in shared or version-controlled environments unless the storage mechanism is specifically designed and approved for secret management.

### **13.12.5 Authentication testing**

Common authentication schemes:

- Basic authentication.
- Bearer token.
- API key.
- OAuth 2.0.
- Mutual TLS, where supported by the client and environment.

Test not only successful authentication but also:

- Missing token.
- Expired token.
- Invalid token.
- Insufficient permissions.
- Wrong audience or issuer.
- Invalid client certificate.
- Revoked credentials.

### **13.12.6 API test cases**

For a payment API, test:

| Test                      | Expected behavior          |
| ------------------------- | -------------------------- |
| Valid request             | Successful processing      |
| Missing required field    | Validation error           |
| Invalid amount            | Validation error           |
| Unsupported currency      | Rejected                   |
| Invalid authentication    | Unauthorized               |
| Insufficient permission   | Forbidden                  |
| Duplicate idempotency key | Defined duplicate behavior |
| Invalid content type      | Rejected appropriately     |
| Backend timeout           | Controlled error response  |
| Unexpected response       | Error handling and logging |

A useful API testing strategy covers both positive and negative cases.

### **13.12.7 Insomnia in the API development lifecycle**

```
+-----------------------------------+
|        Define API Contract        |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|           Implement API           |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|      Create Insomnia Requests     |
+-----------------------------------+
                  |
                  v
         +--------+--------+
         |                 |
         v                 v
+-----------------+ +-----------------+
|      Test       | |      Test       |
| Authentication  | |   Validation    |
+-----------------+ +-----------------+
         |                 |
         +--------+--------+
                  |
                  v
+-----------------------------------+
|       Test Error Handling         |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|     Automate Relevant Tests       |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|      CI / Release Validation      |
+-----------------------------------+
```

Insomnia is a developer testing tool. It does not replace automated integration tests, contract tests, load tests, penetration tests, or production monitoring.

## **13.13 ROS 2 — Robotics Middleware**

### **13.13.1 What is ROS 2?**


**ROS 2**

ROS 2 (Robot Operating System 2) is a middleware and software framework for building distributed robotics applications. It provides communication, message definitions, discovery, execution, and integration tools.

Official documentation: [ROS 2 documentation](https://docs.ros.org/)

Despite its name, ROS 2 is not a complete operating system. It typically runs on an operating system such as Linux and provides the middleware and software tools needed to build robotics applications.

### **13.13.2 What ROS 2 provides**

- Communication between robot components.
- Topic-based publish/subscribe.
- Request/response services.
- Long-running actions.
- Standard message definitions.
- Hardware abstraction.
- Device and sensor integration.
- Robot description and visualization tools.
- Launch and configuration management.
- Middleware-based distributed communication.

### **13.13.3 ROS 2 architecture**

```
+-------------+     +-------------+     +----------+
| Camera Node |     | LiDAR Node  |     | IMU Node |
+-------------+     +-------------+     +----------+
       \                   |                   /
        \                  |                  /
         v                 v                 v
+---------------------------------------------------+
|                ROS 2 Middleware                   |
+---------------------------------------------------+
                          |
                          v
+---------------------------------------------------+
|                  Perception Node                  |
+---------------------------------------------------+
                          |
                          v
+---------------------------------------------------+
|                   Planning Node                   |
+---------------------------------------------------+
                          |
                          v
+---------------------------------------------------+
|                   Control Node                    |
+---------------------------------------------------+
                          |
                          v
+---------------------------------------------------+
|                 Motor Driver Node                 |
+---------------------------------------------------+
```

Each component can run as an independent node and communicate with other nodes.

### **13.13.4 ROS 2 concepts**

| Concept     | Meaning                                    |
| ----------- | ------------------------------------------ |
| Node        | Individual executable unit                 |
| Topic       | Named communication channel                |
| Publisher   | Sends topic messages                       |
| Subscriber  | Receives topic messages                    |
| Message     | Structured data exchanged through topics   |
| Service     | Request/response interaction               |
| Action      | Long-running task with feedback and result |
| Package     | Organized collection of ROS resources      |
| Workspace   | Development and build environment          |
| Launch file | Starts and configures multiple nodes       |
| Parameter   | Configurable value associated with a node  |
| Executor    | Runs callbacks and manages their execution |

### **13.13.5 Nodes**

A node is an independently executable component of a robotics system.

Examples:

- Camera node.
- GPS node.
- IMU node.
- Motor controller node.
- Navigation node.
- Mapping node.
- Perception node.

Separating functionality into nodes makes the architecture modular and easier to test.

### **13.13.6 Topics and publish/subscribe**

Topics support asynchronous communication.

Example:

```
/camera/image
/imu/data
/robot/velocity
/robot/battery
```

A camera node may publish images while a perception node subscribes to `/camera/image`.

This is similar in concept to MQTT, although ROS 2 has its own message types, discovery, quality-of-service model, and middleware integration.

### **13.13.7 Services**

Services provide request/response communication.

Examples:

- Reset a sensor.
- Change a device mode.
- Query robot status.
- Trigger a configuration operation.

A service is suitable for relatively short request/response interactions, rather than long-running tasks that require ongoing feedback.

### **13.13.8 Actions**

Actions are designed for long-running tasks that need feedback, cancellation, and a final result.

Example: navigating a robot to a destination.

```
Navigation Action
    |
    +-- Goal: Destination
    +-- Feedback: Current progress
    +-- Result: Success / Failure
    +-- Cancellation: Stop navigation
```

### **13.13.9 ROS 2 QoS**

ROS 2 supports configurable Quality of Service policies.

Important policies include:

- Reliability.
- Durability.
- History.
- Depth.
- Deadline.
- Lifespan.
- Liveliness.

For example, sensor streams may use best-effort delivery to prioritize low latency, while some control or state communications may require reliable delivery.

QoS settings on publishers and subscribers must be compatible for communication to occur.

### **13.13.10 DDS and RMW**

ROS 2 commonly uses a middleware abstraction called RMW (ROS Middleware Interface).

DDS (Data Distribution Service) is a major middleware technology used by ROS 2 implementations.

The architecture can be represented as:

```
ROS 2 Application
       |
     rclcpp / rclpy
       |
       RCL
       |
      RMW
       |
  DDS Implementation
       |
   Network / Devices
```

The exact middleware implementation depends on the ROS 2 distribution and configuration.

### **13.13.11 Python ROS 2 example**

A simple publisher using `rclpy`:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class StatusPublisher(Node):
    """Publish periodic status messages on the robot/status topic."""

    def __init__(self) -> None:
        super().__init__("status_publisher")
        self.publisher = self.create_publisher(
            String,
            "robot/status",
            10,
        )
        self.timer = self.create_timer(
            1.0,
            self.publish_status,
        )

    def publish_status(self) -> None:
        message = String()
        message.data = "Robot operational"
        self.publisher.publish(message)
        self.get_logger().info(message.data)


def main(args: list[str] | None = None) -> None:
    rclpy.init(args=args)
    node = StatusPublisher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == "__main__":
    main()
```

A subscriber:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class StatusSubscriber(Node):
    """Subscribe to robot/status messages and log incoming payloads."""

    def __init__(self) -> None:
        super().__init__("status_subscriber")
        self.subscription = self.create_subscription(
            String,
            "robot/status",
            self.callback,
            10,
        )

    def callback(self, message: String) -> None:
        self.get_logger().info(f"Received: {message.data}")


def main(args: list[str] | None = None) -> None:
    rclpy.init(args=args)
    node = StatusSubscriber()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == "__main__":
    main()
```

### **13.13.12 Workspace and packages**

A typical ROS 2 workspace:

```
ros2_ws/
│
├── src/
│   ├── robot_bringup/
│   ├── robot_interfaces/
│   ├── robot_sensors/
│   ├── robot_perception/
│   └── robot_control/
│
├── build/
├── install/
└── log/
```

Common commands:

```
# Create workspace
mkdir -p ~/ros2_ws/src

cd ~/ros2_ws

# Build workspace
colcon build

# Source workspace
source install/setup.bash

# List packages
ros2 pkg list

# List active nodes
ros2 node list

# List topics
ros2 topic list

# Inspect topic data
ros2 topic echo /robot/status

# Inspect topic information
ros2 topic info /robot/status

# List services
ros2 service list
```

The ROS 2 distribution and required development dependencies must be installed before running these commands.

### **13.13.13 ROS 2 and embedded systems**

ROS 2 can integrate with embedded devices through:

- Serial interfaces.
- CAN and CAN FD.
- Ethernet.
- USB.
- Microcontrollers.
- Sensor interfaces.
- Real-time control systems.

For microcontrollers, **micro-ROS** provides a way to integrate resource-constrained devices into ROS 2 systems.

A useful architecture:

```
+-----------------------------------+
|          Microcontroller          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|        C / C++ Firmware           |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          micro-ROS Client         |
+-----------------------------------+
                  |
        (Serial / UDP / CAN)
                  |
                  v
+-----------------------------------+
|          micro-ROS Agent          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          ROS 2 Network            |
+-----------------------------------+
         /        |        \
        v         v         v
+------------+ +---------+ +------------+
| Perception | | Nav     | | Monitoring |
+------------+ +---------+ +------------+
```

Not every ROS 2 component is suitable for hard real-time control. Safety-critical and deterministic control loops require careful real-time engineering, scheduling, latency analysis, and hardware validation.

### **13.13.14 ROS 2 security**

ROS 2 supports security mechanisms based on DDS Security in compatible configurations.

Important considerations:

- Authentication of participants.
- Access control.
- Cryptographic protection of communication.
- Secure key and certificate handling.
- Network segmentation.
- Least-privilege communication permissions.
- Secure configuration and deployment.

Do not assume ROS 2 communication is secure by default in every deployment. Security must be configured and verified for the chosen middleware and system architecture.

### **13.13.15 ROS 2 and MQTT**

ROS 2 and MQTT are complementary technologies.

| ROS 2                              | MQTT                               |
| ---------------------------------- | ---------------------------------- |
| Robotics middleware                | Lightweight messaging protocol     |
| Strong robotics data model         | Topic-based message routing        |
| Topics, services, actions          | Publish/subscribe                  |
| Commonly uses DDS middleware       | Uses MQTT broker                   |
| Robot-internal communication       | IoT and cross-system communication |
| Supports robotics-specific tooling | Widely supported by IoT devices    |

A bridge can connect a ROS 2 system to an MQTT-based IoT platform:

```
+-----------------------------------+
|           Robot Sensors           |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|            ROS 2 Nodes            |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|      ROS 2 / MQTT Bridge          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|         Mosquitto Broker          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|           IoT Backend             |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|        Grafana Dashboard          |
+-----------------------------------+
```

This can be useful when robot telemetry must be integrated into a broader IoT monitoring platform.

## **13.14 Integrated infrastructure architecture**

The tools in this chapter become more useful when considered together.

### **13.14.1 Example production architecture**

Consider a payment platform with an API, background processing, database, IoT terminal messaging, and operational monitoring.

```
+-----------+     +--------+     +----------------+     +--------------------+
| Developer | --> | GitHub | --> | GitHub Actions | --> | Build / Test / Sec |
+-----------+     +--------+     +----------------+     +--------------------+
                                                                   |
                                                                   v
                                                        +--------------------+
                                                        | Container Registry |
                                                        +--------------------+
                                                                   |
                                                                   v
+-----------------------------------------------------------------------------+
|                           AWS / Google Cloud                                |
|                                                                             |
|  +-----------------+     +---------------------------+     +--------------+ |
|  | Merchant/Client | --> | Nginx / Cloud Load Bal.   | --> | Payment API  | |
|  +-----------------+     +---------------------------+     | (Docker)     | |
|                                                            +--------------+ |
|                                                              |   |   |      |
|                           +----------------------------------+   |   |      |
|                           |                                      |   |      |
|                           v                                      v   v      |
|                     +------------+                         +-------+ +----+ |
|                     | PostgreSQL |                         | Redis | |MQTT| |
|                     +------------+                         +-------+ +----+ |
|                                                                        |    |
|                                                                        v    |
|                                                              +------------+ |
|                                                              | Payment    | |
|                                                              | Terminals  | |
|                                                              +------------+ |
|                                                                             |
|  +--------------------+     +---------+     +---------------------+         |
|  | Prometheus Metrics | --> | Grafana | <-- | Centralized Logging |         |
|  +--------------------+     +---------+     +---------------------+         |
+-----------------------------------------------------------------------------+
```

This is a conceptual architecture, not a prescribed deployment topology. For production, define network boundaries, high availability, data persistence, secure service identity, observability, and recovery requirements.

### **13.14.2 Development and deployment lifecycle**

| Stage          | Tools                   | Main activity                     |
| -------------- | ----------------------- | --------------------------------- |
| Development    | GitHub, Vagrant, Docker | Develop and test consistently     |
| Collaboration  | GitHub                  | Pull requests and review          |
| CI             | GitHub Actions          | Build, test, scan                 |
| Packaging      | Docker                  | Build and package application     |
| Registry       | Container registry      | Store versioned images            |
| Infrastructure | AWS / Google Cloud      | Provision and host services       |
| Traffic        | Nginx                   | Reverse proxy and traffic control |
| Messaging      | Mosquitto               | IoT communication                 |
| Monitoring     | Prometheus              | Collect metrics                   |
| Visualization  | Grafana                 | Operational dashboards            |
| API testing    | Insomnia                | Manual and exploratory testing    |
| Robotics       | ROS 2                   | Distributed robot applications    |

### **13.14.3 Infrastructure as Code**

Infrastructure as Code (IaC) means describing infrastructure through version-controlled machine-readable configuration.

Instead of manually configuring servers, networks, and cloud resources, engineers define infrastructure as code that can be reviewed and applied repeatedly.

Examples of IaC tools include:

- Terraform.
- OpenTofu.
- AWS CloudFormation.
- AWS CDK.
- Google Cloud deployment tooling.
- Ansible for configuration management and automation.

Vagrant is useful for reproducible development environments, but it is not a replacement for cloud infrastructure provisioning tools.

An example conceptual repository:

```
infrastructure/
│
├── environments/
│   ├── development/
│   ├── staging/
│   └── production/
│
├── modules/
│   ├── networking/
│   ├── compute/
│   ├── database/
│   ├── monitoring/
│   └── security/
│
├── policies/
├── scripts/
└── README.md
```

Best practices:

- Version-control infrastructure definitions.
- Review changes before applying them.
- Separate environment configurations.
- Avoid storing secrets in source code.
- Use remote state with appropriate access controls when supported.
- Plan and validate infrastructure changes.
- Maintain drift detection.
- Test destructive changes carefully.
- Document recovery and rollback procedures.

### **13.14.4 Deployment strategies**

| Strategy              | Description                                             | Main consideration                         |
| --------------------- | ------------------------------------------------------- | ------------------------------------------ |
| Rolling deployment    | Gradually replace application instances                 | Temporary version overlap                  |
| Blue-green deployment | Maintain two production environments and switch traffic | Infrastructure cost and data compatibility |
| Canary deployment     | Gradually expose a new version to selected traffic      | Requires careful monitoring                |
| Recreate deployment   | Stop old version and deploy new version                 | Possible downtime                          |

Deployment strategy should account for database migrations, backwards compatibility, transaction processing, background workers, and rollback safety.

## **13.15 Production engineering and operational best practices**

### **13.15.1 Reliability engineering**

A production service should have defined reliability objectives.

Important concepts:

- **SLI (Service Level Indicator):** A measurable reliability indicator.
- **SLO (Service Level Objective):** A target for an SLI.
- **SLA (Service Level Agreement):** A formal service commitment, often with contractual implications.
- **Error budget:** The permitted unreliability under an SLO.

Example:

| SLI                    | Example SLO                                    |
| ---------------------- | ---------------------------------------------- |
| API availability       | 99.9% monthly                                  |
| API latency            | 95% of requests below a defined threshold      |
| Transaction processing | Defined success and processing-time objectives |
| MQTT delivery          | Defined delivery and processing objectives     |
| Recovery               | Defined recovery time and recovery point       |

These values are examples, not universal standards. Establish targets from business requirements and actual system capabilities.

### **13.15.2 Backup and disaster recovery**

Important concepts:

- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** Maximum acceptable time to restore a service.
- Backup frequency.
- Backup retention.
- Off-site backup storage.
- Immutable backups where appropriate.
- Database replication.
- Recovery testing.
- Failover procedures.

A backup is only useful if it can be restored successfully. Test recovery procedures regularly.

### **13.15.3 Observability practices**

- Instrument application metrics.
- Use structured logging.
- Propagate trace identifiers across services.
- Track request latency and errors.
- Monitor dependencies.
- Establish actionable alerts.
- Maintain incident runbooks.
- Review operational trends.
- Protect sensitive information in telemetry.

For a payment application, distinguish between technical success and business success. An API returning HTTP 200 does not necessarily mean a transaction was approved by an acquirer.

### **13.15.4 Security and operational controls**

| Area       | Recommended control                                          |
| ---------- | ------------------------------------------------------------ |
| Identity   | Least privilege and MFA                                      |
| Secrets    | Centralized secrets management                               |
| Network    | Segmentation and restricted exposure                         |
| Containers | Image scanning and non-root execution                        |
| CI/CD      | Protected deployment workflows                               |
| Cloud      | IAM reviews and configuration monitoring                     |
| Messaging  | MQTT authentication, ACLs, and TLS                           |
| APIs       | Authentication, authorization, validation, and rate limiting |
| Monitoring | Access-controlled dashboards                                 |
| Backups    | Encrypted storage and restore tests                          |
| Releases   | Traceable artifacts and approvals                            |
| Incidents  | Documented response and recovery procedures                  |

## **13.16 Practical projects**

[#softwarearchitecture #distributedsystems #mircoservices #kafka #docker #keycloak | Aymen FARHANI](https://images.openai.com/static-rsc-4/bf3vX8i1Fl8_zvDZbkkfoCP7ZJlGdr62C-ejcZniFL5j2kdFI2BnUI5JZNOxaVavAiz1YDT_CnlgdQEFMZmNchuDBVW-pKjme5z03XZUWj6rp271fKEHj-N_xIZH1aKF9eu4uUj9E0FVLcsSujyrZAoZ5QiwR8RLCHycAr9uSSw?purpose=inline)

**Project 1 — Containerized Application Platform**

Intermediate

- Django REST API.
- PostgreSQL and Redis.
- Docker and Docker Compose.
- Nginx reverse proxy.
- GitHub Actions CI.

*Deliverable:* Reproducible local application environment with automated testing.

[Blog | Prometheus](https://images.openai.com/static-rsc-4/7XrGfgu6ONxa8L1m_ejshWx7PgXyKbduqQUqOLJjan0NVQwpC1visQSe6BhGOupzG__PuuYUcKi-xZPiu0_bSWWpH6e33hkNpXtYG2S4MnsGL2BdeaKbQZ2pSYxoaWRfLNtefs32vWsAQAm2jNu7yyHm88tN-Cf8H0XwjjvSeeY?purpose=inline)

**Project 2 — Infrastructure Monitoring Platform**

Intermediate

- Prometheus.
- Node Exporter.
- Grafana.
- Python application metrics.
- Alert rules.

*Deliverable:* Operational monitoring dashboard with actionable alerts.

[Towards Smart Home Automation Using IoT-Enabled Edge-Computing Paradigm | MDPI](https://images.openai.com/static-rsc-4/oFWPTc8MME_sCnjMpFFD0QHKpsqo-Rw0DdJHMIyg5giHYHghCFf2OZsFvew-jFV3B9If7_jXG8Vn25VJV8H2jP7DfzSjZ4id4Ph5uqu-r_8c47H2ga4ZLhw_On1H3MU4H4CU_DzVGUCB9NQt9OblMLl5jRQ92mK0UzAo1r3x40k?purpose=inline)

**Project 3 — MQTT IoT Communication System**

Intermediate

- Mosquitto.
- Python MQTT clients.
- SQLite edge storage.
- MQTT TLS and ACLs.
- Grafana monitoring.

*Deliverable:* Secure sensor telemetry and device-status platform.

[GitHub Actions Blue-Green ECS Multi-Cloud Diagram | Diagrams.so](https://images.openai.com/static-rsc-4/aUGqB4YTcgJaqSCDfIwVI8AwP-dCDOrrzUEUXnBwdS5Gz-8Db_c35HU3u18E9a1ZkfEgtvNhsBA-Jye4Ge9m5_RNjSDD2JyHXdEP2xGlBoxovpcH6ghUe2GphrhcrdtIGMWLsLqYbLGJJ4hGHZ0M4T9j31b31H0j29XB4juPCpM?purpose=inline)

**Project 4 — Cloud Deployment**

Advanced

- AWS or Google Cloud.
- Docker image registry.
- Managed PostgreSQL.
- Cloud networking and IAM.
- GitHub Actions deployment.

*Deliverable:* Securely deployed application with documented infrastructure.

[Clearpath Jackal | JACKAL ROBOT](https://images.openai.com/static-rsc-4/zXhGNI9pGFsiq5ixOJocFYdVFqU1--c1BuDPcFeByYGtY61iXJJ3bruSuhRTxR7VpK_VMDkUaNNN6rqIKh3Dmgl8MNzQq5c2f8rhmMxdHW8z1E0K_sHUsq57AYLNLR-6YRFJFL9d-iMEOYKLTQ4KT-gVtmGUEIWqF-kHDfQ4j48?purpose=inline)

**Project 5 — ROS 2 and MQTT Integration**

Advanced

- ROS 2 nodes.
- Python `rclpy`.
- MQTT bridge.
- Mosquitto.
- Grafana telemetry.

*Deliverable:* Robot telemetry published to an IoT monitoring platform.

[What is CI/CD? Its Importance, Benefits and CI/CD Pipeline – IT Governance Framework](https://images.openai.com/static-rsc-4/Zt2otmYY_gKKbj0YvxAK27oldTEuRWGJMb523eZTQjOTZOrNyJg2zIwdsJml15yCFB8Xzsk2OTama-8TPNMi4HiijTOxfaBOLq_7EVopKYWiSOthRxdcQ3oAVjIQ9iTF17tYBKhJpgn9iOHZGzVqtueq6YabVipuDqncAlyvzSk?purpose=inline)

**Project 6 — CI/CD Release Pipeline**

Advanced

- GitHub.
- GitHub Actions.
- Automated tests.
- Container image build.
- Security scanning.
- Staging deployment and production approval.

*Deliverable:* Reproducible, auditable application release pipeline.

## **13.17 Knowledge assessment**

**Self-assessment**

0 / 12 answered

**1. What is the shared responsibility model?**

Cloud providers are responsible for all application security.

Security responsibilities are divided between the provider and customer according to the service.

Customers are responsible for physical data centers.



**2. What is the primary purpose of AWS IAM and Google Cloud IAM?**

Identity and access management

Container image storage

Database replication



**3. What is a GitHub Pull Request?**

A database migration

A proposal to review and merge code changes

A Docker container



**4. What does a GitHub Actions runner do?**

Executes workflow jobs

Stores database records

Routes MQTT messages



**5. What is a Docker image?**

A running process

A template used to create containers

A cloud availability zone



**6. What does Nginx commonly do in a web architecture?**

Reverse proxy and web serving

Train neural networks

Store relational records



**7. What is Vagrant primarily used for?**

Managing reproducible virtual development environments

Managing Prometheus metrics

Building MQTT topics



**8. What is the role of an MQTT broker?**

Distributes published messages to subscribers

Compiles embedded C

Hosts Git repositories



**9. What is Prometheus primarily designed to collect?**

Time-series metrics

Source-code branches

Container images



**10. What is Grafana commonly used for?**

Visualizing and exploring operational data

Compiling Rust programs

Managing Linux users



**11. What is ROS 2?**

A complete standalone operating system

Robotics middleware and software framework

A relational database



**12. What does an SLO define?**

A measurable service reliability target

A cloud region

A source-code license



Check answers

## **13.18 Quick reference**

| Requirement                                  | Technology                              |
| -------------------------------------------- | --------------------------------------- |
| Cloud virtual machines                       | AWS EC2 / Google Compute Engine         |
| Cloud object storage                         | Amazon S3 / Cloud Storage               |
| Managed relational databases                 | RDS / Cloud SQL                         |
| Cloud identity and permissions               | AWS IAM / Google Cloud IAM              |
| Source-code hosting                          | GitHub                                  |
| Automated build and test                     | GitHub Actions                          |
| Container packaging                          | Docker                                  |
| Container orchestration                      | Kubernetes                              |
| Reverse proxy                                | Nginx                                   |
| Reproducible virtual development environment | Vagrant                                 |
| IoT messaging                                | MQTT / Mosquitto                        |
| Metrics collection                           | Prometheus                              |
| Dashboards and alert visualization           | Grafana                                 |
| API development and testing                  | Insomnia                                |
| Robotics middleware                          | ROS 2                                   |
| Local observability and operations           | Prometheus + Grafana                    |
| Cloud infrastructure automation              | Terraform / OpenTofu / native cloud IaC |

## **13.19 Official documentation and learning resources**

| Technology     | Official reference                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| AWS            | [AWS documentation](https://docs.aws.amazon.com/)                         |
| Google Cloud   | [Google Cloud documentation](https://cloud.google.com/docs)               |
| GitHub         | [GitHub documentation](https://docs.github.com/)                          |
| GitHub Actions | [GitHub Actions](https://docs.github.com/en/actions)                      |
| Docker         | [Docker documentation](https://docs.docker.com/)                          |
| Nginx          | [Nginx documentation](https://nginx.org/en/docs/)                         |
| Vagrant        | [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs)     |
| Mosquitto      | [Mosquitto documentation](https://mosquitto.org/documentation/)           |
| Prometheus     | [Prometheus documentation](https://prometheus.io/docs/)                   |
| Grafana        | [Grafana documentation](https://grafana.com/docs/)                        |
| Insomnia       | [Insomnia documentation](https://developer.konghq.com/insomnia/)          |
| ROS 2          | [ROS 2 documentation](https://docs.ros.org/)                              |
| Terraform      | [Terraform documentation](https://developer.hashicorp.com/terraform/docs) |
| OpenTofu       | [OpenTofu documentation](https://opentofu.org/docs/)                      |

## **13.20 Chapter completion checklist**

**Part 13 progress**

## **0%**

Understand cloud computing models and shared responsibility

Understand AWS services, IAM, EC2, S3, RDS, and VPC

Understand Google Cloud services, projects, IAM, Cloud Run, and BigQuery

Understand GitHub repositories, pull requests, and governance

Build CI workflows using GitHub Actions

Build and operate Docker images, containers, volumes, and networks

Configure Nginx as a reverse proxy and load balancer

Create reproducible environments using Vagrant

Configure Mosquitto and understand MQTT QoS, topics, and security

Instrument applications with Prometheus metrics

Build operational dashboards and alerts using Grafana

Test REST APIs using Insomnia

Understand ROS 2 nodes, topics, services, actions, and QoS

Understand infrastructure as code, deployment strategies, and recovery

Understand production observability, reliability, and security

