# ☁️ Oracle Cloud Infrastructure (OCI) DevOps Professional Certification

This repository contains my preparation notes, study material, and hands-on project implementations for the **Oracle Cloud Infrastructure DevOps Professional Certification**.  
It’s designed to serve as a comprehensive guide for anyone looking to understand **OCI DevOps**, its services, and how to build, test, and deploy modern applications on Oracle Cloud.

---

## 📘 About the Certification

The **OCI DevOps Professional Certification** validates advanced expertise in **continuous integration (CI)**, **continuous delivery (CD)**, **infrastructure automation**, and **deployment pipeline management** within the Oracle Cloud ecosystem.

You’ll gain deep knowledge of:

- ✅ OCI DevOps service components (Projects, Pipelines, Repositories, Artifacts)
- ✅ Automated build and deployment pipelines
- ✅ Integration with external systems like GitHub, Jenkins, and Docker
- ✅ Infrastructure as Code (IaC) and container-based deployment
- ✅ Monitoring, Observability, and Rollback mechanisms

---

## 🧠 What This Repository Includes

| Section | Description |
|----------|-------------|
| **1️⃣ Cloud Native Fundamentals** | Core concepts of Cloud-Native and Microservices architectures |
| **2️⃣ OCI DevOps Overview** | Deep dive into DevOps projects, pipelines, and artifact management |
| **3️⃣ Build Pipelines** | Steps to configure and run automated build stages |
| **4️⃣ Deployment Pipelines** | Techniques for rolling, blue-green, and canary deployments |
| **5️⃣ Continuous Monitoring** | Using OCI Monitoring and Logging for CI/CD observability |
| **6️⃣ Hands-on Labs** | Real implementation examples with YAML configurations and OCI Console screenshots |

---

## 🧩 Key OCI DevOps Components

| Component | Description |
|------------|-------------|
| **DevOps Project** | Logical container for all DevOps resources (repositories, pipelines, artifacts) |
| **Build Pipeline** | Defines automated build stages using managed build runners |
| **Deployment Pipeline** | Orchestrates deployments to OCI compute, Kubernetes, or OKE clusters |
| **Artifacts** | Store and version deployment-ready builds |
| **Triggers** | Automate pipeline runs based on source code updates |
| **Notifications** | Get alerts and status updates for build/deployment events |

---

## 🧪 Sample Topics Covered

- Cloud-Native Application Principles  
- OCI Resource Manager (Terraform-based IaC)  
- OCI Code Repository and Artifact Registry  
- Build Specification (`build_spec.yaml`)  
- Deployment Stages (Manual Approval, Wait Stage, Compute Deployment)  
- Observability and Logging Integration  

---

## 🧭 Hands-On Implementation Flow

```bash
# Step 1: Create a DevOps Project
oci devops project create --name "MyProject"

# Step 2: Configure a Code Repository
oci devops repository create --project-id <PROJECT_OCID>

# Step 3: Set up a Build Pipeline
oci devops build-pipeline create --project-id <PROJECT_OCID>

# Step 4: Add Deployment Stages
oci devops deploy-pipeline create --project-id <PROJECT_OCID>

# Step 5: Monitor and Trigger
oci devops build-run create --build-pipeline-id <PIPELINE_OCID>
```

---

## 🏆 My Learning Journey

This repository is part of my continuous learning roadmap to master DevOps practices on Oracle Cloud and prepare for the OCI DevOps Professional Certification.

I’ve documented both theoretical and hands-on aspects to make this repo valuable for others aiming for the same certification.

---

## 🧑‍💻 Author

Sam Khera
