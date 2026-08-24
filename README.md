# DevOps Roadmap: Zero to Production

> A practical, project-based path for becoming a professional DevOps engineer—from IT fundamentals to production systems, DevSecOps, Site Reliability Engineering, platform engineering, FinOps, and AI operations.

![Status](https://img.shields.io/badge/status-living%20roadmap-2ea44f)
![Level](https://img.shields.io/badge/level-zero%20to%20advanced-blue)
![Updated](https://img.shields.io/badge/updated-August%202026-7b2cbf)
[![Contributions](https://img.shields.io/badge/contributions-welcome-orange)](CONTRIBUTING.md)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

This repository is not a list of tools to memorize. It is a learning system built around fundamentals, hands-on labs, troubleshooting, automation, and evidence of skill.

Technology will change. The core ideas—Linux, networking, delivery, automation, observability, security, reliability, and collaboration—will remain valuable.

### What makes this roadmap practical

- **Fundamentals before tools:** Linux, networking, Git, and application runtime knowledge come before Kubernetes and platform tooling.
- **Proof before progression:** every stage has a build, practice task, or exit criterion instead of relying on passive course completion.
- **Production thinking:** security, cost, observability, rollback, recovery, and failure testing are included throughout the path.
- **One connected portfolio:** the project ladder turns isolated topics into systems that can be explained, operated, broken, and repaired.

Use the roadmap as a sequence of capabilities, not as a checklist of logos.

## Table of Contents

- [What DevOps Really Means](#what-devops-really-means)
- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Recommended Learning Stack](#recommended-learning-stack)
- [Roadmap at a Glance](#roadmap-at-a-glance)
- [Stage 0: Orientation and Lab Setup](#stage-0-orientation-and-lab-setup)
- [Stage 1: IT and Operating System Fundamentals](#stage-1-it-and-operating-system-fundamentals)
- [Stage 2: Linux Administration](#stage-2-linux-administration)
- [Stage 3: Networking and the Web](#stage-3-networking-and-the-web)
- [Stage 4: Git and Collaborative Development](#stage-4-git-and-collaborative-development)
- [Stage 5: Scripting, Programming, and Data](#stage-5-scripting-programming-and-data)
- [Stage 6: Applications and Software Delivery](#stage-6-applications-and-software-delivery)
- [Stage 7: Containers](#stage-7-containers)
- [Stage 8: Continuous Integration and Delivery](#stage-8-continuous-integration-and-delivery)
- [Stage 9: Cloud Engineering](#stage-9-cloud-engineering)
- [Stage 10: Infrastructure as Code](#stage-10-infrastructure-as-code)
- [Stage 11: Configuration Management](#stage-11-configuration-management)
- [Stage 12: Kubernetes and Container Orchestration](#stage-12-kubernetes-and-container-orchestration)
- [Stage 13: Observability](#stage-13-observability)
- [Stage 14: DevSecOps and Supply Chain Security](#stage-14-devsecops-and-supply-chain-security)
- [Stage 15: Reliability and Production Operations](#stage-15-reliability-and-production-operations)
- [Stage 16: GitOps and Platform Engineering](#stage-16-gitops-and-platform-engineering)
- [Choose an Advanced Path](#choose-an-advanced-path)
- [Project Ladder](#project-ladder)
- [Suggested 12-Month Plan](#suggested-12-month-plan)
- [How to Know You Are Job-Ready](#how-to-know-you-are-job-ready)
- [Certifications](#certifications)
- [Common Mistakes](#common-mistakes)
- [Official Learning Resources](#official-learning-resources)
- [Roadmap Maintenance](#roadmap-maintenance)
- [Contributing](#contributing)
- [License](#license)

## What DevOps Really Means

DevOps is a culture and engineering approach that improves how software is built, tested, released, operated, secured, and improved.

It connects people, processes, and technology so teams can deliver useful changes frequently and safely.

DevOps is **not**:

- one job title with one universal toolset;
- only Docker or Kubernetes;
- a person who manually deploys everything;
- a replacement for development, operations, quality, or security teams;
- the goal itself. Reliable customer value is the goal.

A strong DevOps engineer can:

- understand an application from source code to production;
- automate repeatable work;
- design safe delivery pipelines;
- build and manage infrastructure consistently;
- detect, investigate, and recover from failures;
- improve security without stopping delivery;
- explain trade-offs clearly to developers and business stakeholders.

## How to Use This Roadmap

Follow the stages in order the first time. Do not wait to master every topic before moving forward, but do not skip the fundamentals.

Use this learning loop for every stage:

1. **Learn** the core concepts and vocabulary.
2. **Build** a small lab without copying blindly.
3. **Break** the lab intentionally.
4. **Debug** it using logs, documentation, and system tools.
5. **Automate** the recovery or setup.
6. **Document** the architecture, commands, decisions, and lessons.
7. **Publish** the result as evidence of your skill.

Move to the next stage when you can complete its proof-of-skill task and explain your decisions without depending on a tutorial.

### Study ratio

- 20% concepts and documentation
- 60% hands-on work
- 10% troubleshooting practice
- 10% documentation and review

### Important rule

Learn one tool deeply for each capability, then learn alternatives when a real need appears. A beginner who understands one complete delivery system is stronger than a beginner who has watched tutorials about twenty disconnected tools.

## Recommended Learning Stack

This stack is a practical starting point, not a permanent law.

| Capability | Learn first | Explore later |
|---|---|---|
| Operating system | Ubuntu or Debian Linux | Red Hat Enterprise Linux family |
| Scripting | Bash and Python | Go |
| Version control | Git and GitHub | GitLab or Bitbucket |
| Web and proxy | Nginx | Apache, HAProxy, Traefik |
| Containers | Docker and Docker Compose | Podman, Buildah |
| CI/CD | GitHub Actions | GitLab CI/CD, Jenkins, Tekton |
| Cloud | Amazon Web Services (AWS) | Azure or Google Cloud |
| Infrastructure as Code | Terraform or OpenTofu | AWS CloudFormation, Pulumi |
| Configuration | Ansible | cloud-init, Puppet, Chef |
| Orchestration | Kubernetes and Helm | managed platform-specific features |
| GitOps | Argo CD | Flux |
| Metrics | Prometheus and Grafana | cloud-native monitoring services |
| Logs | Loki | OpenSearch, Elastic Stack |
| Traces and telemetry | OpenTelemetry | vendor-specific agents |
| Secrets | a cloud secret manager and SOPS | Vault |
| Security scanning | Trivy, Checkov, Semgrep | enterprise security platforms |

Do not study AWS, Azure, and Google Cloud equally at the beginning. Learn one cloud well, then transfer the concepts.

## Roadmap at a Glance

| Stage | Main outcome | Proof of skill |
|---:|---|---|
| 0 | A safe local lab and learning system | Reproducible workstation setup |
| 1 | Understand how computers and operating systems work | Explain a process from disk to CPU and memory |
| 2 | Administer Linux confidently | Secure and troubleshoot a Linux server |
| 3 | Understand network traffic and web requests | Diagnose DNS, routing, TLS, and HTTP problems |
| 4 | Work safely with source control | Use branches, reviews, tags, and recovery workflows |
| 5 | Automate tasks with code | Build tested Bash and Python utilities |
| 6 | Understand application runtime needs | Deploy a multi-tier application manually |
| 7 | Package applications consistently | Build secure, small container images |
| 8 | Automate quality and delivery | Create a complete CI/CD pipeline |
| 9 | Operate workloads in the cloud | Build a secure, highly available AWS environment |
| 10 | Provision infrastructure from code | Create reusable, reviewed infrastructure modules |
| 11 | Configure systems consistently | Make idempotent Ansible automation |
| 12 | Run container platforms | Deploy and troubleshoot Kubernetes workloads |
| 13 | See system behavior | Implement metrics, logs, traces, dashboards, and alerts |
| 14 | Integrate security into delivery | Secure code, images, dependencies, identities, and supply chain |
| 15 | Engineer for reliability | Define service objectives and run incidents professionally |
| 16 | Build self-service delivery platforms | Deliver a GitOps-based developer platform |

---

## Stage 0: Orientation and Lab Setup

### Learn

- What development, operations, quality assurance, security, and product teams do.
- The software delivery lifecycle: plan, code, build, test, release, deploy, operate, monitor, and improve.
- Local labs versus staging and production environments.
- Virtual machines, containers, cloud services, and bare-metal servers.
- How to read official documentation and record experiments.

### Build

- Install Git, VS Code, Docker, and a Linux environment using a virtual machine or Windows Subsystem for Linux (WSL).
- Create a GitHub account with multi-factor authentication.
- Configure Secure Shell (SSH) keys safely.
- Create a `devops-labs` repository with one folder per topic.
- Record commands and lessons in Markdown.

### Exit criteria

- [ ] I can explain the difference between a virtual machine and a container.
- [ ] I can create, clone, commit to, and push a Git repository.
- [ ] I can rebuild my lab from written instructions.

## Stage 1: IT and Operating System Fundamentals

### Learn

- CPU, memory, disks, filesystems, input/output, and device basics.
- Processes, threads, system calls, user space, and kernel space.
- Boot process, firmware, services, and shutdown.
- Virtualization, hypervisors, and resource allocation.
- Filesystem hierarchy, permissions, links, mounts, and storage units.
- Text encodings, structured data, compression, and checksums.

### Practice

- Inspect CPU, memory, disks, processes, and open files.
- Compare process, memory, and filesystem behavior under load.
- Create and attach a virtual disk, partition it, format it, mount it, and make the mount persistent.
- Trace a simple program with operating-system diagnostic tools.

### Exit criteria

- [ ] I can explain what happens when a program starts.
- [ ] I can distinguish a process, thread, service, and container.
- [ ] I can investigate high CPU, high memory, and full-disk situations.

## Stage 2: Linux Administration

### Learn

- Shell navigation, files, streams, pipes, redirection, and text processing.
- Users, groups, ownership, permissions, `sudo`, and access control.
- Packages, repositories, processes, signals, and `systemd` services.
- Logs with `journalctl` and files under `/var/log`.
- Storage, Logical Volume Manager (LVM), swap, mounts, and filesystem capacity.
- Scheduled work with cron and systemd timers.
- Secure Shell (SSH), firewalls, time synchronization, and basic hardening.
- Environment variables, exit codes, standard input, output, and error.

### Essential tools

`find`, `rg`, `awk`, `sed`, `cut`, `sort`, `uniq`, `xargs`, `tar`, `curl`, `ss`, `lsof`, `ps`, `top`, `free`, `df`, `du`, `systemctl`, `journalctl`, `chmod`, `chown`, and `ssh`.

### Build: Linux server baseline

- Create a Linux virtual machine.
- Add a non-root administrator and disable unsafe remote root access.
- Configure SSH keys, firewall rules, automatic security updates, and time synchronization.
- Install and manage Nginx as a systemd service.
- Add a backup script and prove that restoration works.
- Produce a short troubleshooting runbook.

### Exit criteria

- [ ] I can administer a server without a desktop interface.
- [ ] I can find the reason a service failed to start.
- [ ] I can manage permissions without using `chmod 777`.
- [ ] I can back up and restore important data.

## Stage 3: Networking and the Web

### Learn

- Open Systems Interconnection (OSI) and TCP/IP models.
- Media Access Control (MAC), Internet Protocol (IP), subnetting, gateways, and routing.
- Address Resolution Protocol (ARP), Internet Control Message Protocol (ICMP), TCP, and UDP.
- Domain Name System (DNS), Dynamic Host Configuration Protocol (DHCP), Network Address Translation (NAT), and virtual private networks.
- Ports, sockets, stateful firewalls, proxies, reverse proxies, and load balancers.
- Hypertext Transfer Protocol (HTTP), HTTPS, Transport Layer Security (TLS), certificates, and public key infrastructure.
- Public and private networks, latency, bandwidth, packet loss, and timeouts.

### Practice

- Subnet a network manually.
- Follow a DNS lookup and an HTTPS request from client to server.
- Capture and inspect traffic with `tcpdump` or Wireshark.
- Diagnose failures with `ip`, `ss`, `ping`, `traceroute`, `dig`, `curl`, and `openssl`.
- Configure Nginx as a reverse proxy with TLS.
- Practice IPv4 subnetting and static routing with the companion [NetPractice repository](https://github.com/mohammadalhindi1/Net_Practice).

### Exit criteria

- [ ] I can explain what happens after entering a URL in a browser.
- [ ] I can separate application, DNS, TLS, firewall, and routing failures.
- [ ] I can calculate basic IPv4 subnets and understand IPv6 fundamentals.

## Stage 4: Git and Collaborative Development

### Learn

- Repository, working tree, staging area, commit, branch, tag, and remote.
- Merge, rebase, cherry-pick, revert, reset, and reflog.
- Pull requests, code review, protected branches, releases, and semantic versioning.
- Merge conflicts, `.gitignore`, commit hygiene, and signed artifacts.
- Trunk-based development and short-lived feature branches.

### Build

- Create a repository using issues, feature branches, pull requests, reviews, tags, and releases.
- Resolve a conflict safely.
- Recover an apparently lost commit using `reflog`.
- Add a contribution guide and pull-request template.

### Exit criteria

- [ ] I can explain the difference between merge and rebase.
- [ ] I can undo a mistake without deleting teammates' work.
- [ ] I can produce small, reviewable commits with clear messages.

## Stage 5: Scripting, Programming, and Data

### Bash

- Variables, quoting, parameters, conditions, loops, functions, arrays, and exit codes.
- Strict mode, traps, signals, temporary files, logging, and input validation.
- Safe automation that is repeatable and fails clearly.

### Python

- Data types, functions, modules, files, exceptions, virtual environments, and packages.
- JSON and YAML parsing, HTTP APIs, testing, logging, and command-line programs.
- A cloud software development kit (SDK) after learning the underlying API.

### Data fundamentals

- SQL queries, tables, indexes, transactions, users, backup, restore, and migrations.
- Relational versus key-value, document, cache, and object storage.
- Data durability, replication, recovery point objective, and recovery time objective.

### Build

- Write a Bash health-check utility.
- Write a Python command-line tool that calls an API, validates responses, logs failures, and has automated tests.
- Automate a database backup and perform a tested restoration.

### Exit criteria

- [ ] I can write useful automation without copying an unexplained script.
- [ ] I handle errors, secrets, input, and exit codes safely.
- [ ] I can test and maintain my scripts.

## Stage 6: Applications and Software Delivery

### Learn

- Frontend, backend, API, worker, database, cache, queue, and object storage roles.
- Build-time versus run-time dependencies.
- Configuration, secrets, environment variables, feature flags, and database migrations.
- Stateless and stateful workloads.
- Health, readiness, and liveness checks.
- Horizontal and vertical scaling.
- Deployment strategies: recreate, rolling, blue-green, and canary.
- Twelve-factor application principles and API basics.

### Build: manual three-tier deployment

- Choose a small application with a frontend or proxy, backend API, and database.
- Build and test the application.
- Deploy it manually to Linux.
- Configure services, logs, TLS, backups, migrations, and health checks.
- Write every manual step; these steps become automation requirements later.

### Exit criteria

- [ ] I can identify everything an application needs to run.
- [ ] I understand how a schema change affects deployment and rollback.
- [ ] I can distinguish an application bug from an infrastructure problem.

## Stage 7: Containers

### Learn

- Images, containers, registries, layers, tags, digests, volumes, and networks.
- Dockerfile instructions, build context, cache, multi-stage builds, and `.dockerignore`.
- Container namespaces, control groups, capabilities, and isolation boundaries.
- Persistent data and the difference between image, container, and volume lifecycles.
- Container health checks, resource limits, non-root users, and minimal base images.
- Docker Compose for local multi-service environments.

### Build: containerized application

- Containerize the application from Stage 6.
- Use a multi-stage build and run as a non-root user.
- Add health checks and resource limits.
- Use Compose for the application, database, and proxy.
- Persist and restore database data.
- Scan the image and pin important dependencies.

### Exit criteria

- [ ] I can explain image layers and container isolation.
- [ ] I can reduce image size and build time for a valid reason.
- [ ] I can debug networking, permissions, startup, and storage failures.

## Stage 8: Continuous Integration and Delivery

Continuous Integration (CI) validates every change. Continuous Delivery keeps software ready for release. Continuous Deployment automatically releases every change that passes the required controls.

### Learn

- Pipeline triggers, jobs, steps, runners, artifacts, caches, environments, and approvals.
- Linting, unit tests, integration tests, security checks, builds, and publishing.
- Immutable artifacts: build once, promote the same artifact.
- Versioning, release notes, rollback, and deployment verification.
- Secret handling, OpenID Connect (OIDC), least privilege, and protected environments.

### Build: complete pipeline

- Trigger validation on pull requests.
- Lint, test, and scan the application.
- Build a container image once.
- Tag it with an immutable identifier and publish it to a registry.
- Deploy to a staging environment automatically.
- Run smoke tests.
- Require approval for production and support rollback.
- Add status badges and concise pipeline documentation.

### Exit criteria

- [ ] A new machine can execute the pipeline without hidden local steps.
- [ ] Failed tests prevent deployment.
- [ ] Production credentials are not stored in source code or long-lived CI secrets.
- [ ] I can trace a production release to its source commit.

## Stage 9: Cloud Engineering

Learn one provider deeply. This roadmap uses Amazon Web Services (AWS) as the primary example, but the concepts transfer to Azure and Google Cloud.

### Learn the shared cloud concepts

- Regions, availability zones, shared responsibility, quotas, and service limits.
- Identity and Access Management (IAM), roles, policies, temporary credentials, and least privilege.
- Virtual networks, subnets, routes, gateways, security groups, firewalls, and private endpoints.
- Compute, images, autoscaling, load balancing, object storage, block storage, databases, queues, and serverless functions.
- Domain Name System, certificates, content delivery networks, monitoring, audit logs, encryption, backup, and disaster recovery.
- High availability, fault tolerance, scalability, elasticity, performance, and cost.

### AWS starting services

IAM, Organizations basics, Virtual Private Cloud (VPC), Elastic Compute Cloud (EC2), Elastic Load Balancing, Auto Scaling, Simple Storage Service (S3), Elastic Block Store (EBS), Relational Database Service (RDS), Route 53, CloudFront, CloudWatch, CloudTrail, Key Management Service (KMS), Secrets Manager, Systems Manager, Elastic Container Registry (ECR), and a managed container service.

### Build: secure cloud environment

- Create separate public and private subnets across more than one availability zone.
- Put application instances or containers behind a load balancer.
- Keep the database private.
- Use roles and temporary credentials.
- Enable encryption, logs, monitoring, backups, budgets, and alerts.
- Test failure of one application instance.
- Document the monthly cost assumptions and deletion procedure.

### Exit criteria

- [ ] I can explain every route and security rule I create.
- [ ] I do not use the root account or permanent access keys for workloads.
- [ ] I can design for failure and estimate cost before deployment.
- [ ] I can destroy unused lab resources safely.

## Stage 10: Infrastructure as Code

Infrastructure as Code (IaC) means managing infrastructure through versioned, reviewable definitions rather than undocumented manual changes.

### Learn

- Providers, resources, data sources, variables, outputs, modules, and dependency graphs.
- State, remote backends, locking, drift, imports, and lifecycle behavior.
- Plan, apply, destroy, formatting, validation, testing, and policy checks.
- Environments, reusable modules, version constraints, and upgrade strategy.
- Secret-safe design and CI-based plans.

### Build: reusable infrastructure

- Rebuild the Stage 9 environment using Terraform or OpenTofu.
- Separate reusable modules from environment configuration.
- Store state remotely with locking and restricted access.
- Run formatting, validation, linting, security scanning, and plan in CI.
- Require review before applying production changes.
- Detect manual drift and document import or recovery procedures.

### Exit criteria

- [ ] A fresh environment can be created from code and documented inputs.
- [ ] State is protected and never committed to Git.
- [ ] Plans are reviewable and destructive changes are visible.
- [ ] I can handle drift and import an existing resource.

## Stage 11: Configuration Management

### Learn

- Desired state, inventory, modules, playbooks, roles, handlers, templates, facts, and variables.
- Idempotency: repeated runs reach the same result without unnecessary changes.
- Dynamic inventory, encrypted variables, testing, and configuration drift.
- The boundary between image building, infrastructure provisioning, bootstrapping, and configuration management.

### Build

- Use Ansible to configure multiple Linux machines.
- Create roles for base security, users, Nginx, application deployment, monitoring agent, and backups.
- Store secrets outside plain-text source files.
- Prove idempotency by running the playbook twice.
- Test a role before applying it to the main environment.

### Exit criteria

- [ ] The second run makes no unnecessary changes.
- [ ] I know when cloud-init, an image, a container, or Ansible is the better choice.
- [ ] I can update and roll back configuration safely.

## Stage 12: Kubernetes and Container Orchestration

Do not begin Kubernetes before you can operate containers, networks, Linux services, and CI/CD without Kubernetes.

### Learn

- Control plane, worker nodes, API server, scheduler, controllers, kubelet, and container runtime.
- Pods, ReplicaSets, Deployments, StatefulSets, DaemonSets, Jobs, and CronJobs.
- Services, Ingress or Gateway API, Domain Name System, and network policies.
- ConfigMaps, Secrets, volumes, PersistentVolumes, and storage classes.
- Requests, limits, probes, autoscaling, disruption budgets, and scheduling.
- Namespaces, service accounts, Role-Based Access Control (RBAC), and admission controls.
- Rolling updates, rollback, Helm, Custom Resource Definitions (CRDs), and operators.
- Managed Kubernetes responsibilities and upgrade planning.

### Build: production-style Kubernetes deployment

- Start locally with `kind`, `k3d`, or Minikube.
- Deploy the containerized application using declarative manifests.
- Add configuration, secrets, probes, requests, limits, autoscaling, and network policies.
- Package reusable configuration with Helm.
- Add ingress, TLS, observability, backup, and rollback.
- Rebuild the project on managed Kubernetes only after the local version works.

### Troubleshooting order

1. Desired state and recent changes
2. Events and workload status
3. Container logs and previous logs
4. Probes, configuration, and secrets
5. Service endpoints and DNS
6. Network policies and ingress
7. Resources, scheduling, nodes, and storage

### Exit criteria

- [ ] I can deploy and roll back an application without a dashboard.
- [ ] I can diagnose CrashLoopBackOff, Pending, ImagePullBackOff, DNS, and storage failures.
- [ ] I can explain requests versus limits and readiness versus liveness.
- [ ] I understand which operational work a managed service does not remove.

## Stage 13: Observability

Monitoring tells you that a known condition happened. Observability helps you investigate system behavior, including failures you did not predict.

### Learn

- Metrics, logs, traces, events, and continuous profiling.
- Golden signals: latency, traffic, errors, and saturation.
- Structured logs, correlation identifiers, labels, and cardinality.
- Instrumentation and OpenTelemetry collectors.
- Dashboards, recording rules, alert routing, silences, and on-call ownership.
- Symptom-based alerts, actionable alerts, and alert fatigue.

### Build

- Instrument an application with OpenTelemetry.
- Collect metrics with Prometheus and visualize them in Grafana.
- Centralize logs with Loki or another log platform.
- Connect traces across at least two services.
- Create one service dashboard and alerts linked to runbooks.
- Simulate latency, errors, resource exhaustion, and dependency failure.

### Exit criteria

- [ ] I can move from an alert to the likely cause using telemetry.
- [ ] Every alert has an owner, severity, reason, and action.
- [ ] I can control metric cardinality and log volume.
- [ ] I measure user-visible behavior, not only CPU and memory.

## Stage 14: DevSecOps and Supply Chain Security

The common term is **DevSecOps**: security is built into planning, coding, delivery, infrastructure, and operations instead of being added at the end.

### Learn

- Threat modeling, attack surface, risk, defense in depth, and secure defaults.
- Least privilege, separation of duties, strong authentication, and short-lived identity.
- Secrets management, encryption in transit and at rest, key rotation, and audit trails.
- Static Application Security Testing (SAST), Dynamic Application Security Testing (DAST), dependency scanning, secret scanning, and container scanning.
- Infrastructure as Code scanning, policy as code, admission policies, and runtime controls.
- Software Bill of Materials (SBOM), artifact signing, provenance, and Supply-chain Levels for Software Artifacts (SLSA).
- Vulnerability prioritization, patching, exceptions, and incident response.

### Build: secure delivery pipeline

- Add secret, dependency, source-code, IaC, and container scanning.
- Generate an SBOM for each release.
- Sign the release artifact or container image and verify it before deployment.
- Use OIDC and temporary credentials from CI to cloud.
- Apply least-privilege identities and Kubernetes security controls.
- Define blocking rules based on risk, with a documented exception process.

### Exit criteria

- [ ] Security checks are automated and useful rather than ignored noise.
- [ ] A leaked repository does not reveal production credentials.
- [ ] I can trace an artifact to source, build, dependencies, and deployment.
- [ ] I can explain how a high-risk vulnerability is prioritized and remediated.

## Stage 15: Reliability and Production Operations

### Learn

- Service Level Indicator (SLI), Service Level Objective (SLO), Service Level Agreement (SLA), and error budget.
- Reliability, availability, durability, recovery, capacity, and performance.
- Incident command, severity, communication, escalation, and blameless postmortems.
- Runbooks, playbooks, on-call readiness, toil, automation, and operational reviews.
- Backup versus replication; disaster recovery plans and exercises.
- Chaos experiments, load testing, capacity planning, and graceful degradation.
- Current DORA software delivery performance metrics: change lead time, deployment frequency, failed deployment recovery time, change failure rate, and rework rate—and how to use them without turning metrics into targets.

### Build

- Define SLIs and SLOs for the capstone application.
- Create alerts based on user impact and error-budget consumption.
- Run a load test and document the bottleneck.
- Perform a backup restoration and a disaster-recovery exercise.
- Simulate an incident, write a timeline, communicate status, and produce a blameless postmortem.
- Automate one repeated operational task.

### Exit criteria

- [ ] I can describe reliability as measurable user experience.
- [ ] I have tested recovery, not only configured backups.
- [ ] I can lead a small incident calmly and document follow-up actions.
- [ ] I can balance delivery speed with reliability using evidence.

## Stage 16: GitOps and Platform Engineering

### GitOps

GitOps uses declarative, versioned configuration and automated reconciliation to manage systems. Git is the source of desired state; controllers continuously compare and reconcile actual state.

Learn:

- pull-based reconciliation;
- environment promotion;
- configuration repositories;
- drift detection and correction;
- secrets encryption;
- rollback and progressive delivery.

Build:

- Deploy the Kubernetes project through Argo CD or Flux.
- Separate application source from environment configuration when appropriate.
- Promote the same immutable artifact between environments.
- Detect and correct manual drift.

### Platform engineering

Platform engineering builds reusable internal capabilities that let development teams deliver software safely with less cognitive load.

Learn:

- Internal Developer Platforms (IDPs) and platform-as-a-product thinking.
- Golden paths, templates, service catalogs, self-service APIs, and paved roads.
- Developer experience, platform APIs, tenancy, guardrails, and adoption metrics.
- Build versus buy decisions and avoiding a platform nobody needs.

Build:

- Create a service template that generates a repository, CI pipeline, container build, deployment configuration, dashboards, alerts, and documentation.
- Provide self-service environment creation with policy, cost, and security guardrails.
- Measure deployment lead time and developer success before and after the platform feature.

### Exit criteria

- [ ] A developer can deploy a standard service without opening an operations ticket.
- [ ] The platform provides safe defaults but allows documented escape paths.
- [ ] Platform features solve measured user problems.

## Choose an Advanced Path

Build the core first, then specialize. These paths overlap; choose one primary direction and keep the rest at awareness level.

| Path | Focus | Go deeper into |
|---|---|---|
| DevSecOps | Secure delivery and operations | threat modeling, identity, policy as code, supply-chain security, cloud and Kubernetes security |
| Site Reliability Engineering (SRE) | Reliability at scale | SLOs, error budgets, incident management, capacity, performance, distributed systems, automation |
| Platform Engineering | Developer self-service | platform APIs, Backstage, Kubernetes operators, templates, multi-tenancy, product management |
| Cloud Engineering and Architecture | Cloud platforms | networking, identity, landing zones, multi-account design, resilience, migration, governance |
| FinOps | Cloud business value | cost allocation, forecasting, unit economics, commitments, rightsizing, governance |
| MLOps | Machine-learning systems | data and model pipelines, experiment tracking, model registry, serving, drift, governance |
| LLMOps | Large language model applications | evaluation, prompt and model versioning, retrieval, guardrails, latency, cost, tracing, feedback loops |
| AIOps | AI-assisted IT operations | event correlation, anomaly detection, forecasting, incident assistance, safe automation, human approval |

### A practical AI direction for DevOps engineers

Do not begin by attaching an artificial intelligence agent to production credentials. Start with controlled, read-only assistance:

1. Summarize logs and alerts with links to original evidence.
2. Retrieve relevant runbooks and previous incidents.
3. Suggest diagnostic commands without executing them.
4. Execute read-only diagnostics in a sandbox with full audit logs.
5. Allow limited remediation only through approved workflows, least privilege, validation, and rollback.

Learn evaluation, hallucination risk, prompt injection, data privacy, cost, latency, observability, and human-in-the-loop controls before granting write access.

## Project Ladder

Projects prove ability better than a collection of course certificates. Each project below is designed to produce evidence that can be reviewed by another engineer: source code, architecture, automation, validation, failure handling, and documentation.

### Project 1: Secure Linux server

**Skills:** Linux, users, permissions, SSH, firewall, services, logs, backups.

**Deliverables:** setup automation, architecture notes, security decisions, backup-and-restore proof, troubleshooting guide.

### Project 2: Containerized multi-service application

**Skills:** application runtime, Docker, Compose, networking, volumes, Nginx, TLS.

**Deliverables:** secure Dockerfiles, Compose configuration, health checks, persistent data, developer instructions.

### Project 3: Continuous delivery pipeline

**Skills:** Git, tests, CI/CD, registries, artifacts, environments, releases, security scans.

**Deliverables:** pull-request validation, immutable image publishing, staging deployment, smoke test, production approval, rollback.

### Project 4: Cloud infrastructure from code

**Skills:** AWS, Terraform or OpenTofu, networking, IAM, compute, load balancing, databases, monitoring, cost.

**Deliverables:** reusable modules, remote state, CI plan, secure architecture, budget alarms, disaster-recovery notes.

### Project 5: Kubernetes and GitOps

**Skills:** Kubernetes, Helm, Argo CD or Flux, autoscaling, policy, secrets, observability.

**Deliverables:** declarative deployment, GitOps promotion, dashboards, alerts, rollback, runbooks, failure tests.

### Project 6: Production engineering capstone

Build one realistic system from source to operations. Include:

- an application with API, database, cache or queue, and background worker;
- automated tests and database migrations;
- secure containers and a registry;
- CI with quality and security gates;
- cloud infrastructure from code;
- Kubernetes or a justified simpler runtime;
- GitOps-based deployment;
- metrics, logs, traces, dashboards, and actionable alerts;
- secret management and temporary identity;
- SLOs, load tests, backups, restoration, and incident simulation;
- cost estimate, threat model, architecture decisions, and runbooks.

The strongest capstone is not the one with the most tools. It is the one you can explain, operate, break, repair, secure, and improve.

### Every portfolio repository should contain

- a clear problem statement;
- architecture and important trade-offs;
- prerequisites and reproducible setup;
- security and cost considerations;
- validation or test instructions;
- expected failure modes and troubleshooting;
- cleanup instructions;
- screenshots only when they prove a result;
- a short section explaining what you would improve for real production use;
- a clear license and contribution policy when the repository is intended for public reuse.

Never commit passwords, private keys, access tokens, state files, personal data, or expensive resources without cleanup controls.

## Suggested 12-Month Plan

This is an example for roughly 10–15 focused hours each week. Adjust it to your starting level. Progress is measured by working projects, not calendar speed.

| Month | Focus | Main output |
|---:|---|---|
| 1 | IT, Linux, command line | Secure Linux server lab |
| 2 | Networking, web, Git | Reverse proxy with TLS and collaborative Git workflow |
| 3 | Bash, Python, SQL | Tested operations utilities and database recovery lab |
| 4 | Applications and Docker | Containerized multi-service application |
| 5 | CI/CD | Tested and secure delivery pipeline |
| 6 | AWS foundations | Manually built cloud environment with cost controls |
| 7 | Terraform or OpenTofu | Reproducible cloud infrastructure |
| 8 | Ansible and operations | Idempotent configuration and recovery automation |
| 9 | Kubernetes and Helm | Local production-style deployment |
| 10 | Managed Kubernetes and GitOps | Cloud deployment with automated reconciliation |
| 11 | Observability and DevSecOps | Telemetry, alerts, secure supply chain |
| 12 | SRE practices and capstone | SLOs, load test, incident exercise, polished portfolio |

If you already know a topic, prove it with the exit criteria and continue. If the proof fails, study the gap.

## How to Know You Are Job-Ready

### Junior DevOps or Cloud Engineer

You are ready to apply when you can:

- administer and troubleshoot Linux;
- explain DNS, HTTP, TLS, subnets, routing, and firewalls;
- use Git safely in a team workflow;
- write useful Bash and Python automation;
- containerize and operate an application;
- build a CI/CD pipeline;
- provision a small cloud environment using IaC;
- manage secrets without committing them;
- use logs and metrics to investigate failures;
- explain two or three complete projects deeply.

You do **not** need to master every tool in this roadmap before applying.

### Mid-level engineer

Add the ability to:

- design reusable automation and modules;
- operate Kubernetes or another production runtime;
- build observability and security into delivery;
- choose deployment and rollback strategies;
- handle incidents and improve systems afterward;
- make cost, reliability, security, and complexity trade-offs;
- mentor beginners and collaborate across teams.

### Senior engineer

Add the ability to:

- design systems across teams and failure domains;
- lead incidents and long-term reliability improvements;
- create standards, paved roads, and governance with sensible exceptions;
- reduce operational toil and organizational bottlenecks;
- influence architecture through evidence and clear communication;
- measure platform, delivery, reliability, security, and business outcomes.

Seniority is not the number of tools you know. It is the size of problems, risk, ambiguity, and responsibility you can handle consistently.

## Certifications

Certifications can structure study and help with job filters, but they do not replace projects or troubleshooting ability.

A reasonable optional order is:

1. One foundational cloud certification if cloud concepts are new.
2. One associate-level architecture or administration certification for your main cloud.
3. A Kubernetes certification after real Kubernetes practice.
4. An infrastructure-as-code certification if it supports your target roles.
5. A security or specialty certification only after the core path.

Always verify current exam names, versions, costs, and objectives on the provider's official website before paying.

## Common Mistakes

- Starting Kubernetes before Linux, networking, containers, and application delivery.
- Collecting tools and certificates without building complete systems.
- Copying YAML or Terraform without understanding the resulting resources.
- Treating CI/CD as one large script instead of a controlled delivery process.
- Using permanent cloud keys when temporary identity is available.
- Storing secrets, Terraform state, or sensitive output in Git.
- Building expensive cloud labs without budgets and cleanup steps.
- Monitoring infrastructure but ignoring user-visible behavior.
- Creating alerts without an owner or action.
- Calling backups complete without testing restoration.
- Automating a broken process before understanding it.
- Adding AI to production operations without evaluation, permissions, audit, and rollback.
- Learning forever without applying for roles or publishing evidence.

## Official Learning Resources

Prefer official documentation and hands-on labs. Courses are useful, but documentation is the long-term professional skill.

### Foundations

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Pro Git book](https://git-scm.com/book/en/v2)
- [MDN Web Docs: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)

### Containers and delivery

- [Docker Get Started](https://docs.docker.com/get-started/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [OpenID Connect in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)

### Cloud and automation

- [AWS Skill Builder](https://skillbuilder.aws/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [HashiCorp Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Ansible Getting Started](https://docs.ansible.com/ansible/latest/getting_started/)

### Kubernetes, GitOps, and observability

- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Helm documentation](https://helm.sh/docs/)
- [OpenGitOps principles](https://opengitops.dev/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)
- [Grafana tutorials](https://grafana.com/tutorials/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)

### Security, reliability, and advanced paths

- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [SLSA supply-chain security framework](https://slsa.dev/)
- [Google Site Reliability Engineering books](https://sre.google/books/)
- [DORA research and metrics](https://dora.dev/)
- [CNCF Cloud Native Trail Map](https://github.com/cncf/trailmap)
- [FinOps Framework](https://www.finops.org/framework/)
- [Google Cloud MLOps guide](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)

## Roadmap Maintenance

This is a living roadmap. Review it every three months and after major industry changes.

When updating it:

1. Preserve durable concepts before tool names.
2. Add a tool only when it represents an important capability or common job requirement.
3. Remove duplicate or obsolete recommendations.
4. Prefer official, maintained resources.
5. Test links and project instructions.
6. Record meaningful changes in Git history and releases.

Suggested release format:

- `v1.x`: resource, wording, or project improvements;
- `v2.0`: a meaningful change to roadmap structure or recommended core stack.

## Contributing

Corrections, updated official resources, practical labs, and improvements to the learning sequence are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Prefer changes that improve durable engineering capability over changes that only add another tool name.

## License

This roadmap is released under the [MIT License](LICENSE).

## Final Principle

Do not aim to become a person who recognizes many tool logos. Aim to become the engineer who can take a change from commit to production, keep it secure and observable, recover when it fails, and improve the system afterward.

Start small. Build completely. Break things safely. Document what you learn. Repeat.

---

Maintained by [Mohammad Alhendi](https://github.com/mohammadalhindi1). Contributions, corrections, and practical project ideas are welcome.
