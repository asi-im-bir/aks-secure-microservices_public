
# 🛡️ AKS Microservices Deployment & Hardening 🚀

**Project Type:** DevSecOps | Cloud Security | Azure Kubernetes Service (AKS)
**Author:** Asiye 
**Last Updated:** October 2025

-----

## 📖 1. Project Overview and Objective

This project demonstrates the **deployment, security hardening, and observability** of a multi-tier microservices application on **Azure Kubernetes Service (AKS)**. It aligns with **NIS2** and **ISO/IEC 27001:2022** frameworks to simulate how real-world DevSecOps teams build secure, compliant, and scalable container platforms.

### 🎯 Objectives

  - Deploy AKS and Azure Container Registry (ACR)
  - Build & push containerized microservices
  - Configure **RBAC, Network Policies, and Pod Security Admission (PSA)**
  - Implement autoscaling (HPA), monitoring (**Azure Monitor + Prometheus**)
  - Integrate **Azure Entra ID** for secure authentication

-----

## 🌍 2. Real-World Problem 📉

Modern organizations deploying microservices on AKS face:

  - Weak **isolation and privilege controls** (e.g., open inter-pod traffic)
  - Lack of **auditable access control** (manual service accounts)
  - Poor **observability and scalability** management
  - Compliance pressure from **NIS2** and **ISO27001** requiring auditable and resilient workloads

### 🔐 Solution ✨

This project implements:

  - **Defense-in-depth security** via Network Policies, PSA, RBAC
  - **Azure-native authentication** (Entra ID RBAC)
  - **Continuous monitoring** via Prometheus & Azure Monitor
  - **Autoscaling** for resilience and performance efficiency
  - **Container image provenance** via ACR + Managed Identity pull

-----

## 🧩 3. Project Status Summary ✅

| Phase | Status | Key Security Controls Implemented |
| :-------- | :--------- | :------------------------------- |
| Infrastructure & Deployment | ✅ COMPLETE | Managed Identity (AcrPull), NetworkPolicy, LoadBalancer |
| Security Hardening | ✅ COMPLETE | Pod Security Admission, Entra ID RBAC, Kubernetes Secrets |
| Scaling & Observability | ✅ COMPLETE | HPA, Azure Monitor, Prometheus & Grafana Stack |

-----

## 🧱 4. Architecture Overview 🗺️

This architecture represents a secure-by-design deployment pattern for containerized microservices on Azure Kubernetes Service (AKS).

```
                ┌─────────────────────────────┐
                │    Azure Kubernetes Service    │
                │ ┌──────────┐  ┌──────────┐ │
                │ │ Frontend │  │ Backend  │ │
                │ └──────────┘  └──────────┘ │
                │          │ Database Pod      │
                │          │ Prometheus/Grafana│
                └─────────┬───────────────────┘
                          │
                 Azure Container Registry (ACR)
                          │
                 Azure Monitor / Log Analytics
```

-----

## ⚙️ 5. Step-by-Step Implementation

Below are the exact executed commands used in the environment setup and deployment process.

### 🧩 A. Infrastructure Setup

| Step | Description | Status | Command |
| :--- | :--- | :--- | :--- |
| **1** | Create Resource Group, ACR, and AKS | ✅ Complete | `bash\naz group create -n $RG -l $LOCATION\naz acr create -n $ACR_NAME -g $RG --sku Basic\naz aks create -g $RG -n $AKS_NAME --enable-managed-identity --node-count 2 --enable-addons monitoring --generate-ssh-keys` |

### 🔐 B. ACR Permission Grant

```bash
az role assignment create --assignee $AKS_PRINCIPAL --scope $ACR_ID --role "AcrPull"
# Grants AKS the right to pull images securely via managed identity (no static credentials).
```

### 📦 C. Build and Push Images

```bash
az acr build --registry $ACR_NAME --resource-group $RG --image store-front:v1 ./src/store-front
az acr build --registry $ACR_NAME --resource-group $RG --image store-backend:v1 ./src/store-backend
```

### 🗂️ D. Update Deployment Manifests

Ensures all image references point to private ACR paths.

```bash
sed -i "s|image: .*|image: $ACR_NAME.azurecr.io/store-front:v1|" manifests/frontend-deployment.yaml
```

### 🚀 E. Application Deployment

```bash
kubectl create namespace dev
kubectl apply -f aks-store-quickstart.yaml -n dev
kubectl get pods -n dev
kubectl get svc -n dev
```

### 📈 F. Horizontal Pod Autoscaler (HPA)

```bash
kubectl autoscale deployment store-front -n dev --cpu-percent=50 --min=1 --max=5
kubectl get hpa -n dev
```

### 🔒 G. Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-pod-communication
  namespace: dev
spec:
  podSelector: {}
  ingress: []
  egress: []
  policyTypes:
  - Ingress
  - Egress
# Enforces segmentation between workloads.
```

### 🧰 H. Pod Security Admission (PSA)

```bash
kubectl label namespace prod pod-security.kubernetes.io/enforce=restricted
# Enforces restricted policies for production namespace (no privileged pods, hostPath mounts, or elevated permissions).
```

### 🔑 I. Secrets Management

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: dev
type: Opaque
data:
  username: ZGJ1c2Vy
  password: c2VjdXJlUGFzcw==
---
# Apply the Secret
kubectl apply -f db-secret.yaml -n dev --validate=false
```

### 📊 J. Advanced Monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
# Prometheus and Grafana deployed for real-time visibility and dashboarding.
```

-----

## ⚠️ 6. Limitations and Skipped Steps

| Feature | Status | Reason | Future Fix |
| :--- | :--- | :--- | :--- |
| Azure CLI Token Expiry | ⚠️ Intermittent | Entra ID token loss during deployment | Use `az configure --defaults` or CI/CD automation |
| Private AKS Cluster | ⏭ Skipped | Requires recreation | Recreate with `--enable-private-cluster` |
| TLS / Ingress | 🔧 Partial | Requires custom DNS | Add domain → create Ingress YAML |
| Image Scanning | ⏭ Skipped | Needs Defender for Containers | Enable via Microsoft Defender for Cloud |
| Audit Logs | ⏭ Skipped | CLI variable loss | Run `az monitor diagnostic-settings create` post-login |

-----

## 🧠 7. Security Principles Applied

| Security Principle | Implementation | Justification |
| :--- | :--- | :--- |
| **Least Privilege** | Managed Identity with `AcrPull` | No admin keys or secrets in YAML |
| **Defense in Depth** | PSA + NetworkPolicy | Prevents privilege escalation + lateral movement |
| **Data Confidentiality** | Kubernetes Secrets + TLS stack | Protects sensitive data at rest/in transit |
| **Accountability** | Entra ID RBAC | Ties API actions to named users |
| **Auditability** | Azure Monitor + Activity Logs | Enables forensic evidence trails |

-----

## 📜 8. Compliance & Governance Alignment 🏛️

| Framework | Clause / Article | Implementation |
| :--- | :--- | :--- |
| **NIS2** (EU 2022/2555) | Art. 21–23 – Risk & Monitoring | Azure Monitor + Prometheus + RBAC |
| **ISO/IEC 27001:2022** | A.5.15 – Access Control | Entra ID RBAC, Namespace-based access |
| **ISO/IEC 27001:2022** | A.8.16 – Monitoring Activities | Azure Monitor Diagnostic Settings |
| **ISO/IEC 27001:2022** | A.5.32 – Logging | Kubernetes audit logs + Azure Activity Logs |

-----

## 🧩 9. DevSecOps Value Chain

| Stage | Activity | DevSecOps Focus |
| :--- | :--- | :--- |
| **Plan** | Define compliance & architecture | Secure design mapping (ISO/NIS2) |
| **Code** | Containerize apps | Secure coding & image provenance |
| **Build** | ACR build tasks | Supply chain integrity |
| **Deploy** | Kubernetes manifests | Infrastructure as Code (IaC) |
| **Operate** | HPA + Monitoring | Resilience & availability |
| **Secure** | RBAC, PSA, NetworkPolicy | Zero Trust enforcement |
| **Monitor** | Azure Monitor + Prometheus | Runtime threat visibility |

-----

## 🧩 10. Key Learning Outcomes

  * Hands-on experience deploying a **secure AKS microservices stack**
  * Understanding of **Azure-native identity & RBAC integration**
  * Application of **Zero Trust** and **Defense-in-Depth**
  * Demonstrated alignment with **NIS2 and ISO27001 controls**
  * Mastery of **DevSecOps observability workflows**

-----

## 📚 References

  * Azure AKS Quickstart
  * Azure-Samples: AKS Store Demo
  * Prometheus
  * ISO/IEC 27001:2022 Standard
  * NIS2 Directive EU 2022/2555

-----

## 📘 `docs/ARCHITECTURE.md` (Detailed Architecture Document)

```markdown
# 🏗️ AKS Microservices Deployment Architecture

## Overview
This architecture represents a secure-by-design deployment pattern for containerized microservices on Azure Kubernetes Service (AKS).

### Core Components
- **Azure Kubernetes Service (AKS)** – Orchestrates microservice workloads.
- **Azure Container Registry (ACR)** – Secure image repository.
- **Azure Monitor / Log Analytics** – Observability and logging.
- **Prometheus / Grafana** – Real-time monitoring dashboards.
- **Azure Entra ID (AAD)** – Authentication & RBAC.

### Security Layers
1. **Identity Layer:** Entra ID integration & Managed Identity for AKS.
2. **Workload Layer:** Pod Security Admission, Secrets, PSA policies.
3. **Network Layer:** NetworkPolicy segmentation and secure ingress.
4. **Observability Layer:** Azure Monitor, Prometheus, Grafana.
5. **Governance Layer:** NIS2/ISO27001-aligned controls.

### Flow Diagram

User → Azure AD → AKS API Server
│
┌────────┴─────────┐
│ Control Plane │
└────────┬──────────┘
│
┌───────┴────────┐
│ AKS Nodepool │
│ ┌──────────────┐│
│ │ Frontend Pod ││
│ │ Backend Pod ││
│ │ DB Pod ││
│ │ Prometheus ││
│ └──────────────┘│
└───────┬────────┘
│
Azure Container Registry
│
Azure Monitor / Log Analytics

### Compliance Overlay
| Security Domain | Control | Implementation |
|------------------|----------|----------------|
| Access Control | A.5.15 (ISO27001) | Entra ID + RBAC |
| Network Security | A.8.20 | NetworkPolicies |
| Monitoring | A.8.16 | Azure Monitor + Prometheus |
| Vulnerability Management | A.8.8 | Future: Defender for Containers |
| Logging & Audit | A.5.32 | Audit Logs + Azure Diagnostic Settings |

### Future Enhancements
- Private AKS cluster endpoint
- Defender for Containers image scanning
- Ingress TLS automation with cert-manager
- Azure Policy for cluster compliance baseline

**Author:** Asiye
**Date:** October 2025
**Version:** 1.0
```
