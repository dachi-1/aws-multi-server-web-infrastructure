# AWS-Based Multi-Server Web Infrastructure, Network Security & Traffic Distribution

> **Portfolio project | AWS Academy | Amazon EC2 | VPC | Linux | Apache | iptables | Python**

## Project overview

This project documents the deployment and validation of a small multi-server web environment in an AWS Academy lab. The environment uses Linux-based Amazon EC2 instances, VPC networking, security groups, Apache web services, Linux firewall/NAT rules, and a Python request-generation script to explore how HTTP requests can be distributed across multiple web servers.

The accompanying assignment material also covers webmail deployment with Roundcube, a MariaDB database, TLS certificate inspection, and synchronization of web content between server instances using SSH and `rsync`.

The work demonstrates practical cloud infrastructure and systems-administration skills: provisioning compute resources, understanding network paths, controlling access, configuring Linux services, inspecting logs, and validating application behaviour.

## Objectives

- Provision and manage multiple Amazon EC2 Linux instances in an AWS Academy environment.
- Understand the relationship between VPC networking, route tables, instance addressing, and security groups.
- Configure Linux-based web services using Apache and PHP.
- Deploy and validate Roundcube webmail with MariaDB-backed configuration.
- Use SSH keys and `rsync` to synchronize web content between hosts.
- Explore HTTP request distribution using Linux `iptables` NAT rules.
- Generate repeated HTTP requests with Python and inspect which backend responds.
- Validate service behaviour through browser tests, terminal output, and server logs.

## Architecture

The assignment's architecture overview shows a client/browser reaching a router or traffic-forwarding host, which directs requests to a primary web server and additional web-server instances. The design also includes synchronization between web-server content directories.

![Architecture overview](assets/screenshots/architecture-overview.png)

**Important architecture distinction:** the evidence shows a Linux host using `iptables` NAT/statistic rules for request distribution. It does **not** show an AWS Elastic Load Balancing service being deployed. This README therefore describes the mechanism as *iptables-based traffic distribution*, not an AWS-managed load balancer.

## Technologies and services

| Technology | Role in the project |
|---|---|
| AWS Academy Learner Lab | Controlled cloud lab environment |
| Amazon EC2 | Linux virtual machine instances |
| Amazon VPC | Isolated virtual network and routing context |
| VPC route tables | Route configuration and subnet traffic paths |
| EC2 security groups | Instance-level inbound/outbound traffic controls |
| Amazon Linux 2023 | Linux server operating system shown in terminal evidence |
| Apache HTTP Server | Web server |
| PHP | Runtime dependency for Roundcube |
| MariaDB | Database used for Roundcube configuration |
| Roundcube | Browser-based webmail application |
| OpenSSH | Remote administration and secure host-to-host access |
| `rsync` | Web content synchronization |
| `iptables` | Linux firewall and NAT-based HTTP traffic distribution |
| Python 3 | Repeated-request test script |
| `curl` | HTTP request generation from the test script |

## Implementation summary

### 1. Cloud compute and network setup

The AWS console evidence includes an EC2 AMI listing, a view of running instances, a VPC route table, and security-group rule views. These screens support that multiple EC2 instances and associated network/security resources were present in the lab.

The assignment's addressing examples identify a private network using `10.3.45.0/24`, with web-server addresses including `10.3.45.11`, `10.3.45.21`, `10.3.45.22`, and `10.3.45.23`. Treat these as lab-specific example addresses, not reusable production values.

Evidence:
- [EC2 AMIs](assets/screenshots/aws-ec2-ami-images.png)
- [Running EC2 instances](assets/screenshots/aws-ec2-running-instances.png)
- [VPC route table](assets/screenshots/aws-vpc-route-table.png)
- [Security-group rule overview](assets/screenshots/aws-security-group-inbound-rules-overview.png)
- [Security-group rule details](assets/screenshots/aws-security-group-rule-details.png)

### 2. Linux web-server configuration

The project instructions describe installing and configuring Apache and PHP on the webmail/web-server host. The instructions specify storing web content under `/home/www` and using a symbolic link from `/var/www` to that location. Terminal evidence shows inspection of the web-root path and symbolic-link ownership/permissions.

Apache log output is also shown, providing evidence of service activity and a practical way to observe incoming requests.

Evidence:
- [Web-root and symlink inspection](assets/screenshots/linux-web-root-and-symlink-inspection.jpeg)
- [Apache log output](assets/screenshots/apache-web-server-log-output.jpeg)

### 3. Roundcube and MariaDB

The assignment material documents the Roundcube installer workflow: environment checks, configuration, database setup, and SMTP/IMAP testing. A MariaDB terminal screenshot shows creation of a Roundcube database, creation of a database user, granting privileges, flushing privileges, and listing databases.

The installer screenshots show successful checks for required PHP extensions and database connectivity, along with SMTP and IMAP test configuration. A browser screenshot shows the Roundcube login page. The supplied evidence also includes a certificate-details page for the webmail hostname.

Evidence:
- [Roundcube environment check](assets/screenshots/roundcube-installer-environment-check.jpeg)
- [Roundcube configuration](assets/screenshots/roundcube-installer-configuration.jpeg)
- [MariaDB database and user setup](assets/screenshots/mariadb-roundcube-database-and-user-setup.jpeg)
- [Roundcube service/login page](assets/screenshots/roundcube-webmail-login-and-installer-warning.jpeg)
- [TLS certificate details](assets/screenshots/webmail-tls-certificate-details.jpeg)
- [SMTP/IMAP installer validation](assets/screenshots/roundcube-installer-smtp-imap-validation.jpeg)

**Security note:** the source screenshot shows an installer-access warning. In a production deployment, the installer directory must be removed or access-disabled after setup, and the application must be configured and tested with valid TLS and secure credentials. The screenshots are lab evidence, not a production security certification.

### 4. Host-to-host access and content synchronization

The assignment instructions describe generating an SSH key dedicated to web-content synchronization, authorizing the public key on the peer host, and using `rsync` over SSH to copy web files. The instructions then schedule synchronization with cron at five-minute intervals and exclude the `nextcloud` directory.

This is a useful demonstration of Linux administration and secure automation. The documentation does not claim that every scheduled synchronization cycle was independently verified unless supported by the supplied evidence.

Evidence:
- [SSH access validation](assets/screenshots/linux-ssh-access-validation-followup.png)
- [SSH key and instance access](assets/screenshots/linux-ssh-key-and-instance-access-validation.png)

### 5. iptables-based HTTP traffic distribution

The assignment describes using NAT rules on the forwarding/router host to distribute TCP traffic destined for port 80. The initial two-server example uses the `statistic` match in random mode with a probability of `0.5`, followed by a catch-all rule to the second server.

The assignment then extends the design to four web servers and instructs the student to modify the rules so requests are distributed across the four backends. The supplied terminal screenshot shows iptables NAT/firewall rules, including destination NAT entries for the lab web-server network.

The relevant concept is **destination NAT (DNAT)**: the forwarding host changes the destination address of matching inbound HTTP packets so that they reach a backend web server.

Evidence:
- [iptables NAT and firewall rules](assets/screenshots/linux-iptables-nat-and-firewall-rules.png)

### 6. Python request test and validation

The assignment provides a Python 3 script pattern that repeatedly invokes `curl`, reads the returned page content, extracts the backend's private IP address, and counts responses by server. The supplied terminal evidence shows the script being run and hit counts printed for the primary and slave servers.

This test is useful for observing distribution over a sequence of requests. It is not a formal performance benchmark: it does not establish throughput, latency under load, concurrency limits, failover behaviour, or production capacity.

Evidence:
- [Python load-test script](assets/screenshots/python-load-test-script-configuration.png)
- [Python test results](assets/screenshots/python-load-test-results.png)

## Validation evidence

The screenshots support the following observed or documented checks:

- EC2 instances were visible in a running state in the AWS console.
- A VPC route table and security-group rule views were inspected.
- Roundcube installer checks displayed successful environment/database-related checks in the captured workflow.
- MariaDB commands show database and user provisioning for Roundcube.
- Linux terminal evidence shows web-root inspection, Apache log activity, SSH access, and iptables rules.
- A Python script was executed and printed per-server request hit counts.

The screenshots do not provide a complete measurement report, a controlled benchmark, or proof of production-grade high availability. Claims about exact distribution percentages, throughput, latency, or fault tolerance should not be made without additional measured test data.

## Skills demonstrated

- AWS EC2 instance provisioning and management
- Foundational VPC and route-table concepts
- Security-group rule inspection and configuration
- Linux command-line administration
- Apache and PHP web-service setup
- MariaDB database and user administration
- Roundcube application deployment and validation
- SSH key-based access
- `rsync` and cron-based synchronization concepts
- Linux firewall/NAT concepts with `iptables`
- Python scripting and HTTP testing with `curl`
- Log inspection and troubleshooting
- Technical documentation and evidence-based validation

## Repository structure

```text
.
├── README.md
├── docs/
│   └── project-report.docx
└── assets/
    └── screenshots/
        ├── architecture-overview.png
        ├── aws-ec2-running-instances.png
        ├── aws-vpc-route-table.png
        ├── linux-iptables-nat-and-firewall-rules.png
        ├── python-load-test-script-configuration.png
        └── ...
```

## How to present this project

Suggested LinkedIn project title:

**AWS Multi-Server Web Infrastructure Deployment, Network Security & Traffic Distribution**

Suggested LinkedIn description:

> Built and validated a multi-server web infrastructure in an AWS Academy lab using Amazon EC2, VPC networking, security groups, and Linux administration. Configured Apache/PHP web services and a Roundcube webmail environment backed by MariaDB, explored SSH-based web-content synchronization with rsync, and implemented Linux iptables DNAT rules to distribute HTTP requests across multiple backend servers. Used Python and curl to generate repeated requests and inspect backend response counts. Documented the architecture, configurations, and validation evidence.

Suggested skills:
`Amazon EC2` · `Amazon VPC` · `Linux` · `Apache` · `iptables` · `Networking` · `MariaDB` · `Python` · `SSH` · `AWS`

## Scope, assumptions, and limitations

- This work was completed in an **AWS Academy lab environment**, not represented as a production deployment.
- The AWS console and terminal screenshots are the evidence base for this write-up.
- The architecture and configuration instructions in the original assignment are distinguished from actions directly evidenced by screenshots.
- The project uses Linux `iptables` rules for traffic distribution; no AWS Elastic Load Balancer deployment is evidenced.
- The Python script validates observed backend responses; it is not a comprehensive load/performance test.
- The supplied screenshots do not establish production hardening, monitoring, backup/restore, autoscaling, or high availability.

## Before making this repository public

Credit go to Andrew Smith the designer of this project.
