# Project Specifications

| # | Project Name | Domain | Duration | Team Size | Frontend / Backend / DB |
|---|---|---|---|---|---|
| 1 | **NectarERP** – Cloud-Native Hospital & Clinical ERP Platform | Healthcare | 6 Months | 7 Members | React / Java (Maven) / MongoDB |
| 2 | **Finserv Digital** – Security Hardened Kubernetes Platform | FinTech / Banking | 4–6 Months | 6–7 Members | Angular or React / Java Spring Boot / PostgreSQL |
| 3 | **Lenderflow** – Infrastructure Cost Optimization System | FinTech / Digital Lending | 4 Months | 6 Members | React / Node.js or Python / PostgreSQL & Redis |
| 4 | **Novapay** – Zero-Downtime CI/CD Pipeline | FinTech / Digital Payments | 5 Months | 7 Members | React / Java or Go / PostgreSQL & Kafka |
| 5 | **PaySecure Gateway** – Multi-Region Deployment & DR Payment System | FinTech / Payment Gateway | 6 Months | 8 Members | React / Java Spring Boot / Aurora PostgreSQL & Redis |

---

## Detailed Project Specifications

### 1. NectarERP – Cloud-Native Hospital & Clinical ERP Platform
* **Domain:** Healthcare Domain
* **Project Type:** Scratch -> Development (Greenfield Hospital & Clinical ERP)
* **Project Requirement:** Build a scalable, cloud-native healthcare ERP platform from scratch to digitize patient records, appointments, and hospital billing workflows with automated CI/CD deployments.
* **Tech Stack:**
  * **Frontend:** React
  * **Backend:** Java (Build tool: Maven)
  * **Database:** MongoDB
* **Architecture:** Microservices (3 Microservices)
* **Cloud & DevOps Tools:** AWS (IAM, EC2, S3, ECR, EKS), GitHub, Docker, Jenkins, Terraform, Kubernetes
* **Team:** 7 Members — 4 Developers (1 FE, 2 BE, 1 Fullstack), 1 Tester, 1 Tech Lead, 1 DevOps Engineer
* **Project Duration:** 6 Months

---

### 2. Finserv Digital – Security Hardened Kubernetes Platform
* **Domain:** Financial Services / Banking Domain (FinTech)
* **Project Type:** Existing Platform -> Security Hardening & Compliance Upgrade
* **Project Requirement:** Harden an existing production Kubernetes cluster hosting sensitive customer banking and wealth management services to eliminate container vulnerabilities, enforce least-privilege access, and achieve PCI-DSS / RBI compliance readiness.
* **Tech Stack:**
  * **Frontend:** React / Angular (Customer & Admin Portal)
  * **Backend:** Java Spring Boot (Build tool: Maven)
  * **Database:** PostgreSQL (AWS RDS)
* **Architecture:** Microservices (4 Microservices: Auth, Accounts, Transactions, Audit)
* **Cloud & DevOps Tools:** AWS (EKS, IAM, KMS, Secrets Manager, VPC), Docker, Kubernetes (Hardened Deployments, RBAC, Network Policies, PSA), Trivy, Calico, Vault, Jenkins
* **Team:** 6 Members — 3 Developers (1 FE, 2 BE), 1 Security/QA Tester, 1 Tech Lead, 1 DevOps/DevSecOps Engineer
* **Project Duration:** 5 Months

---

### 3. Lenderflow – Infrastructure Cost Optimization System
* **Domain:** Digital Lending / FinTech Domain
* **Project Type:** Production Optimization & FinOps Automation
* **Project Requirement:** Audit and optimize rapidly growing cloud infrastructure expenses for a loan-origination platform by right-sizing Kubernetes resources, automating non-prod shutdowns, and adopting Spot Instances without affecting loan approval SLAs.
* **Tech Stack:**
  * **Frontend:** React (Borrower & Underwriter Dashboard)
  * **Backend:** Python (FastAPI) / Node.js
  * **Database:** PostgreSQL & Redis (Caching)
* **Architecture:** Microservices (3 Microservices: Loan Application, Credit Scoring, Document Verification)
* **Cloud & DevOps Tools:** AWS (EC2, EKS, Spot Instances, S3 Lifecycle, Cost Explorer, Lambda), Terraform, Kubernetes (HPA, Cluster Autoscaler/Karpenter), Prometheus, Grafana, Kubecost
* **Team:** 6 Members — 3 Developers (1 FE, 1 BE, 1 Fullstack), 1 Tester, 1 Tech Lead, 1 Cloud/DevOps Engineer
* **Project Duration:** 4 Months

---

### 4. Novapay – Zero-Downtime CI/CD Pipeline
* **Domain:** Digital Payments / FinTech Domain
* **Project Type:** Release Engineering & Deployment Automation
* **Project Requirement:** Replace manual, downtime-heavy releases with an automated, zero-downtime CI/CD pipeline using Blue-Green/Canary deployments and automated rollbacks so payment APIs stay 100% online during frequent code releases.
* **Tech Stack:**
  * **Frontend:** React (Merchant Analytics Dashboard)
  * **Backend:** Java Spring Boot / Go
  * **Database:** PostgreSQL & Apache Kafka (Event Streaming)
* **Architecture:** Microservices (4 Microservices: Checkout, Payment Processing, Settlement, Notification)
* **Cloud & DevOps Tools:** AWS (EKS, ECR, ALB), GitHub, Jenkins / GitHub Actions, SonarQube, Trivy, Docker, ArgoCD / Argo Rollouts, Kubernetes, Prometheus & Grafana
* **Team:** 7 Members — 4 Developers (1 FE, 2 BE, 1 Fullstack), 1 QA Automation Tester, 1 Tech Lead, 1 DevOps Engineer
* **Project Duration:** 5 Months

---

### 5. PaySecure Gateway – Multi-Region Deployment & DR Payment System
* **Domain:** Payment Gateway / Core FinTech Infrastructure
* **Project Type:** High Availability & Disaster Recovery (DR) Architecture
* **Project Requirement:** Architect and automate a multi-region Active-Passive (Warm Standby) Disaster Recovery setup across two AWS regions to guarantee business continuity during regional outages with an RTO < 5 minutes and near-zero RPO.
* **Tech Stack:**
  * **Frontend:** React (Merchant & Dispute Portal)
  * **Backend:** Java Spring Boot (Build tool: Maven)
  * **Database:** Amazon Aurora PostgreSQL (Global Database) & Redis
* **Architecture:** Distributed Multi-Region Microservices (4 Microservices: Auth, Payment Routing, Ledger, Fraud Detection)
* **Cloud & DevOps Tools:** AWS (Multi-Region EKS, Route 53 Failover Routing, Aurora Global DB, S3 Cross-Region Replication, ECR Replication, KMS), Terraform, GitHub, Jenkins, ArgoCD
* **Team:** 8 Members — 4 Developers (1 FE, 3 BE), 2 QA/Performance Testers, 1 Solution Architect/Lead, 1 DevOps/SRE Engineer
* **Project Duration:** 6 Months
