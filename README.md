![Infrastructure engineering](assets/cover.svg)

# Akhil Varma Mudunoori

**Site Reliability Engineer | DevOps Engineer | Cloud & Platform Engineering**

Malta · [Engineering portfolio](https://varmaakhil1.github.io/) · [GitHub](https://github.com/varmaakhil1)

I design, deploy and operate infrastructure for transaction-heavy services. My experience in Malta and Italy spans production Kubernetes, cloud automation and incident response. I also build software products and test how they recover from failures.

## Production experience

- Contributed to a zero-downtime data centre migration supporting five iGaming brands.
- Supported multi-region Kubernetes in transaction-heavy production environments and participated in incident mitigation, recovery and follow-up.
- Worked with developers to separate database reads and writes after investigating performance bottlenecks. Introduced monitoring for long-running queries.
- Built dashboards for infrastructure, applications and critical transactions, and implemented synthetic service checks.
- Provisioned AWS and Azure infrastructure with Terraform, automated deployments and helped tighten access controls and application protection.

## Engineering projects

### [Pulse reliability lab](https://github.com/varmaakhil1/devops-engineering-lab) · Personal lab

Can a rollout fail without interrupting traffic to healthy replicas? Tested on a disposable Kind cluster. Failed readiness, crashes and memory exhaustion left two replicas available. Dependency and latency drills triggered alerts. CPU demand drove scaling from two to four replicas.

### [MiTracker](https://github.com/varmaakhil1/mitracker-showcase) · Private product

A fleet operator needs to reconstruct a route, review camera footage and reconcile driver earnings. Each task depends on a different kind of evidence. The main application implements GPS tracking, dashcam sessions, fleet administration, earnings imports, commission calculations and payout reporting. Separate release branches add bulk payout and business account workflows. Deployment status is unverified.

### [Unified Retail Management Platform](https://github.com/varmaakhil1/retail-platform-showcase) · Private product

A receiving team, a store assistant and a buyer need one answer to how much stock is available. A supplier document is evidence for review, not authority to change stock. Email OTP, role checks and session handling are implemented. The repository has API, browser and document tests and a successful CI run was observed during discovery. No live checkout or recovery was tested.

### [Video2Knowledge](https://github.com/varmaakhil1/video2knowledge) · Open source

A search result from a lecture is difficult to trust without the original moment. Existing tests passed locally. Generated media can contain sensitive data.

### [WordPress on AWS](https://github.com/varmaakhil1/terraform-wordpress-infrastructure) · Infrastructure design

An application needs database access without exposing the database to arbitrary clients. Design exercise only.

<details>
<summary>Technical toolkit across roles and projects</summary>

**Cloud** · AWS · EKS · EC2 · RDS · S3 · MSK · WAF · CloudFront · Azure · AKS · Logic Apps · Azure SQL Database · Blob Storage · Cognitive Search

**Infrastructure** · Kubernetes · Docker Compose · Docker · Terraform · Helm · Linux · LXC/LXD · Ansible · NGINX · Cloudflare

**Delivery and automation** · Jenkins · GitHub Actions · GitLab CI/CD · Bitbucket Pipelines · TeamCity · Rundeck · Python · Bash · Git

**Observability** · Prometheus · Grafana · Groundcover · OpenTelemetry · ELK · Blackbox Exporter · SQL Exporter · Playwright · synthetic monitoring

**Reliability** · Incident response · root-cause analysis · troubleshooting · performance optimisation · SLI/SLO concepts · high availability · disaster recovery

**Data and messaging** · PostgreSQL · MySQL · MariaDB · MongoDB · Redis · Apache Kafka

**Access and networking** · IAM · least privilege · TLS/SSL · reverse proxies · network troubleshooting · Linux hardening · infrastructure security · PCI-related environments

</details>

## Experience

- Eeze — Site Reliability Engineer
- Immense Group / Videoslots — Site Reliability Engineer
- AIRO Software — DevOps Engineer
- Synclab, Italy — DevOps Engineer
- WWG, Italy — DevOps Engineering Trainee
- Amazon — AWS Customer Technical Support

Master’s degree, Sapienza University of Rome · Bachelor’s degree in Mechatronics, Robotics and Automation Engineering

## Contact and contributions

[GitHub profile](https://github.com/varmaakhil1) · [Public repositories](https://github.com/varmaakhil1?tab=repositories)

Public activity covers only a portion of my work. My product repositories remain private.
