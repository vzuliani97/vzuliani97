<a href="https://valterzuliani.com"><img src="assets/banner.svg" width="100%" alt="Valter Zuliani, Cloud and DevSecOps Engineer: AWS, Kubernetes, Terraform, CI/CD and security. Every system built, attacked and torn down in a real AWS account."></a>

<p align="center">
  <a href="https://valterzuliani.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-valterzuliani.com-0f766e?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/valterzuliani"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Valter_Zuliani-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <img alt="Open to remote work and relocation" src="https://img.shields.io/badge/Open_to-remote_work_and_relocation-b7791f?style=for-the-badge">
</p>

# Valter Zuliani · Cloud & DevSecOps Engineer

I design, ship and operate workloads on **AWS** with **Terraform**, **Kubernetes** and **CI/CD**, with security built in from the first commit. I treat infrastructure claims as things to prove: every system below is created, attacked and destroyed in a real AWS account from GitHub Actions, and its numbers come from those runs.

Before that I spent five years building transactional software (payments, betting, invoicing) in Colombia and on an infrastructure team in Sydney, which is why I care about idempotency, failure modes and what an on-call engineer sees at 3 a.m.

Medellín, Colombia · Open to remote work and relocation · Authorized to work in Europe · Spanish and Italian native, English C1

| 4 | 0 | 12 | 2020 |
|:---:|:---:|:---:|:---:|
| systems rehearsed end to end on real AWS from CI | resources left behind after each ephemeral run | security findings in my own systems, all fixed | building and running software in production since |

## How I work

- **Evidence over claims.** Load tests, game days, outage and canary drills run against real AWS; results are recorded per run, and anything not run is marked as such.
- **Guardrails before speed.** Deploys go through GitHub OIDC (no stored keys), a permissions boundary that denies costly or risky services, and a human approval on every apply.
- **Decisions written down.** Each project has an architecture document with requirements, alternatives and costs, ADRs for the contested trade-offs, runbooks and blameless rehearsal logs.
- **AI as an accelerator, not an author of decisions.** I use Claude Code to implement. I set the architecture, requirements and cost and security limits, review every change and validate it with tests and rehearsals on real AWS. Example: an OpsCircuit drill showed the total-outage alert could never fire; I caught it and fixed it with an `absent()` rule.

## Cloud and platform engineering

### Cloud Event Gateway · Secure asynchronous ingestion on AWS

Serverless document ingestion: an IAM/SigV4 API, Lambda in Python, S3 with KMS, EventBridge, SQS with a dead-letter queue and DynamoDB, deployed with CloudFormation from GitHub Actions over OIDC.

- **Idempotent under at-least-once delivery:** conditional state transitions in DynamoDB; 100 documents each sent twice were verified exactly once, with zero server errors.
- **Load:** k6 with my own SigV4 signer checked against botocore, 300 signed requests at 5/s: 100% accepted, HTTP p95 110 ms, end-to-end p95 4.1 s.
- **Game day:** the worker alarm fired after 98 s, failed messages reached the DLQ without loss, and after the fix 20 of 20 documents verified with no duplicate effects.
- Java 21 client signing SigV4 with the JDK only, 53 tests including fuzzing, SBOM and signed provenance verified at deploy.

[Case study](https://valterzuliani.com/cloud-event-gateway/) · [Source](https://github.com/vzuliani97/cloud-event-gateway) · [Game-day record](https://github.com/vzuliani97/cloud-event-gateway/blob/main/docs/game-day-2026-12-06.md)

### OpsCircuit · Kubernetes delivery, admission control and GitOps on EKS

<a href="https://valterzuliani.com/opscircuit/"><img src="assets/opscircuit-grafana.jpg" width="100%" alt="Grafana dashboard provisioned as code"></a>

- **Real EKS, ephemeral:** Terraform creates the cluster, the rehearsal runs, and the same CI run destroys it with zero leftovers.
- **Progressive delivery:** an Argo Rollouts canary promoted a good release in 21 s and aborted a broken one in 33 s.
- **Supply chain:** images signed keylessly with cosign; Kyverno rejects unsigned images at admission, and the test proves it.
- **GitOps:** Argo CD synced in 10 s and reverted a manual change in 7 s.
- Local lab on a 3-node kind cluster: Prometheus, Grafana and Alertmanager as code, NetworkPolicies, Pod Security, and an n8n incident pipeline (deduplication, retries, dead letters, replay) with a postmortem.

[Case study](https://valterzuliani.com/opscircuit/) · [Source](https://github.com/vzuliani97/opscircuit) · [Canary rehearsal](https://github.com/vzuliani97/opscircuit/blob/main/docs/drills/canary-rehearsal.md) · [Postmortem](https://github.com/vzuliani97/opscircuit/blob/main/docs/incidents/2026-10-30-postmortem.md)

### Lantern · Private EC2 service behind a VPN, observed and backed up

- **Private by two layers:** a security group that only admits WireGuard from known clients, and an app bound to the tunnel address; no SSH, administration through SSM only, IMDSv2 enforced.
- **Observability:** CloudWatch agent metrics, logs, alarms and a dashboard; outage drill: app stopped → alarm in 118 s, restarted → OK in 118 s.
- **Backups that restore:** SSE-KMS to a versioned, TLS-only S3 bucket; every run restores and compares checksums and files.
- One CI run applies, tests and destroys it: 33 resources removed, zero leftovers. The two failed runs before the first pass are in a blameless [rehearsal log](https://github.com/vzuliani97/lantern/blob/main/docs/rehearsal-log.md).

[Source](https://github.com/vzuliani97/lantern) · [Architecture and decisions](https://github.com/vzuliani97/lantern/blob/main/docs/architecture.md) · [AWS run](https://github.com/vzuliani97/lantern/actions/runs/48322922202)

### Platform Assurance · Security posture, cost and verified recovery

- Python CLI run from GitHub Actions with a read-only OIDC role (SecurityAudit plus four tag-scoped writes).
- Found two real issues in my own account; fixed one through IaC and the rescan passed. Fixed a false positive in its own rules.
- Drills: encryption drift detected and reverted, an expired EBS volume found and deleted by exact ID, and a PostgreSQL restore from SSE-KMS S3 validated by checksum and invariants (RTO under 1 s, no data loss); a tampered backup is refused before restoring.

[Source](https://github.com/vzuliani97/platform-assurance) · [Latest AWS run](https://github.com/vzuliani97/platform-assurance/actions/runs/47840205103)

**Also:** [systems-operations-toolkit](https://github.com/vzuliani97/systems-operations-toolkit), Linux, network and container diagnostics with JSON output and an idempotent Ansible baseline. **Open source:** [a check contributed to Prowler](https://github.com/prowler-cloud/prowler/pulls?q=is%3Apr+author%3Avzuliani97), the open-source cloud security scanner (SQS queues without a dead-letter queue), in review.

## Security

### Applied Cyber Security · Penetration test, risk register and two live attack labs

**Attack them yourself, in the browser:**
- **[Cloud breach range](https://valterzuliani.com/cloud/)**: the AWS chain behind the 2019 Capital One breach. An SSRF in a link preview reaches the EC2 metadata service, takes the role's credentials and downloads customer data from S3. Switch on a URL allowlist, IMDSv2, a least-privilege role, a VPC endpoint bucket policy or GuardDuty with automatic session revocation, and watch where the chain breaks. A real IAM policy evaluator and signed S3 requests underneath; vulnerable and fixed stacks in Terraform, with Checkov as a CI gate.
- **[API attack range](https://valterzuliani.com/range/)**: six flaws from the OWASP API Security Top 10 (BOLA, JWT `alg: none`, mass assignment, brute force, BFLA and a race condition), each with a switch between vulnerable and fixed.

Both show the attacker's side and the server's or AWS's side live, run on fictional data inside the visitor's browser, and expose nothing vulnerable online.

**What it is for:** three units of my Advanced Diploma in Cyber Security applied to NekoBet, Yamesi and the OpsCircuit cluster: penetration testing (ICTCYS603), risk assessment (ICTCYS608) and identity management (ICTCYS604).

**What I found and fixed:**
- A captured partner sale, replayed with a new idempotency key, was charged twice. The key is now part of the HMAC signature.
- The example JWT secret was accepted at startup, so anyone could sign an admin token. The API now refuses it, and `make .env` generates random secrets.
- Uploaded photos kept their GPS coordinates, sellers received the costs behind the admin-only margin, and the cluster's ports were open to the local network.

**What else it has:** a risk register with 12 risks rated before and after controls, and an identity and access review of every person and machine that can act on the systems.

**Online too:** Yamesi and NekoBet keep these controls on the internet and add exact CORS, a Content Security Policy limited to their API, per-client request limits, and a database-name check before any data reset.

`12 findings, all fixed` · `9 scored with CVSS 3.1` · `OWASP WSTG` · `38 attacks in both apps' CI` · `2 live labs` · `IAM` · `IMDSv2` · `GuardDuty` · `Checkov`

**[Breach the cloud live](https://valterzuliani.com/cloud/)** · **[Attack the API live](https://valterzuliani.com/range/)** · [Overview](https://github.com/vzuliani97/applied-cybersecurity) · [Cloud range code and Terraform](https://github.com/vzuliani97/applied-cybersecurity/tree/main/cloud-breach-range) · [Risk register](https://github.com/vzuliani97/applied-cybersecurity/blob/main/RISK_REGISTER.md) · [Identity review](https://github.com/vzuliani97/applied-cybersecurity/blob/main/IDENTITY_REVIEW.md) · [Methodology](https://github.com/vzuliani97/applied-cybersecurity/blob/main/METHODOLOGY.md)

## Applications I have built

### Yamesi Core · Business operations and traceability

<a href="https://valterzuliani.com/yamesi/"><img src="assets/yamesi-sell.jpg" width="100%" alt="Yamesi Core point of sale: catalog photos with reference, weight and size, and the sale summary"></a>

Rebuild of the system I designed for a gold jewelry store: gold lots in milligrams, gap-free invoice numbers, all-or-nothing sales with row locks in a fixed order, daily closing and an audit log. NestJS, React, PostgreSQL, S3; 74 tests in CI with CodeQL, Trivy and OWASP ZAP.

**[Try it online](https://yamesi.netlify.app)** · [Case study](https://valterzuliani.com/yamesi/) · [Source](https://github.com/vzuliani97/yamesi)

### NekoBet · Transaction integrity and B2B APIs

<a href="https://valterzuliani.com/nekobet/"><img src="assets/nekobet-betting.jpg" width="100%" alt="NekoBet live sportsbook with moving odds and the bet slip"></a>

Point-of-sale platform for live bets, casino and top-ups from one balance: an append-only ledger, a conditional UPDATE with a CHECK constraint that held under 70 concurrent sales against room for 50, and an HMAC-signed partner API with replay protection. 69 tests in CI.

**[Try it online](https://nekobet.netlify.app)** · [Case study](https://valterzuliani.com/nekobet/) · [Source](https://github.com/vzuliani97/nekobet) · [Concurrency experiment](https://github.com/vzuliani97/nekobet/blob/main/docs/concurrency-experiment.md)

## Experience

**Junior DevOps Engineer · The Big Group** · Sydney · Oct 2024 – Apr 2026 · part-time (24 h/week) · international team, in English
- Deployed, maintained and supported internal platforms for payments, café operations and staff management on Kubernetes (EKS), ECS/Fargate and Lambda, with Helm, ECR, API Gateway, RDS and DynamoDB.
- Automated deployments and releases with Terraform and CI/CD pipelines, and investigated production incidents with Datadog, CloudWatch and ELK.

**Full Stack Developer · Joyería Yamesi** · Medellín · May 2020 – Sep 2026 · employee until Dec 2022, then contractor, alongside other roles
- Designed and built the system that replaced the store's spreadsheets and paper (inventory, gold tracking, invoicing and accounting); in production, about 15 invoices a day.
- Deployed it with Docker on AWS (EC2, RDS, S3, ALB, Route 53, CloudFront and CloudWatch), with HTTPS and access restricted through security groups, SSH and VPN; production support, fixes and new features as a contractor.

**Software Developer (Full Stack / Cloud) · Código Digital Codi S.A.S.** · Medellín · Oct 2021 – Feb 2023
- Provisioned AWS EC2, VPC/VPN and EKS with Terraform for payment and transactional applications; Docker, Kubernetes and GitLab CI/CD from staging to production.
- Built Node.js/TypeScript APIs and full-stack modules, including a partner B2B API secured with JWT, key pairs and IP allowlisting.

**Software Developer · LaCompay Colombia** · Medellín · Nov 2020 – Apr 2021
- C++ features of an e-commerce payment gateway; test automation in Azure DevOps with SonarQube; keys with AWS KMS and HSM; SQS and EventBridge with CloudFormation.

**Ways of working:** Agile (Scrum, Kanban, Scrumban, SAFe), Lean, code review with pull requests, Git (GitFlow and trunk-based), production support in international teams.

## Stack

**Software**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

**Cloud & delivery**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Working knowledge from the portfolio**
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

**Security: diploma and portfolio**
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-000000?style=flat-square&logo=owasp&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-2F3337?style=flat-square&logo=github&logoColor=white)
![Gitleaks](https://img.shields.io/badge/Gitleaks-5A2D82?style=flat-square)
![Kyverno](https://img.shields.io/badge/Kyverno-1F6FEB?style=flat-square)
![cosign](https://img.shields.io/badge/cosign_(Sigstore)-2E3B4E?style=flat-square)
![CVSS 3.1](https://img.shields.io/badge/CVSS_3.1-B91C1C?style=flat-square)
![Checkov](https://img.shields.io/badge/Checkov-6B4FBB?style=flat-square)
![GuardDuty](https://img.shields.io/badge/AWS_GuardDuty-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## Education

**Systems Engineering** (Ingeniería de Sistemas) · Universidad de Medellín, Colombia · 2018 – 2023

**Advanced Diploma of Information Technology (Cyber Security)**, ICT60220 · AQF Level 6 · ACBI, Sydney · 2024 – 2026 · awarded June 2026
- Units include penetration testing (ICTCYS603), cyber security risk assessment (ICTCYS608), identity management (ICTCYS604), cyber security operations (ICTCYS602), compliance with cyber security standards and law (ICTCYS606), virtualised security infrastructure (ICTCYS612) and secure encryption (ICTNWK537).
- Applied to my own systems in [applied-cybersecurity](https://github.com/vzuliani97/applied-cybersecurity): a penetration test, a risk register and an identity and access review.

**General English Program (C1)** · Victory Institute, Sydney · 2023 – 2024

<sub>Portfolio projects are public rebuilds of my work at each company, with no employer code. Their data is synthetic (production systems are confidential), except the Yamesi Core demo catalog (© Inversiones Yamesi S.A.S., used with permission).</sub>
