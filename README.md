# ShopSphere -- Three-Tier Microservices DevSecOps Project with GitHub Actions & Argo CD

## 1. Project Overview

ShopSphere is a cloud-native, three-tier microservices application
deployed on a Kubernetes cluster using an automated DevSecOps and GitOps
workflow.

The project demonstrates an end-to-end CI/CD implementation using
**GitHub Actions, Docker, Docker Hub, Trivy, Helm, Kubernetes (Kind),
and Argo CD**.

The implementation automates application builds, container image
security scanning, image publishing, Helm configuration updates, and
Kubernetes deployments through Argo CD.

The Kubernetes environment runs on an AWS EC2 Ubuntu server using a Kind
cluster.

### Key Objectives

-   Implement an automated CI/CD pipeline using GitHub Actions.
-   Build and containerize independent microservices.
-   Integrate container vulnerability scanning using Trivy.
-   Publish versioned Docker images to Docker Hub.
-   Automate Helm deployment configuration updates.
-   Implement GitOps-based continuous delivery using Argo CD.
-   Deploy and manage microservices on Kubernetes.
-   Monitor deployment health and synchronization status.

## 2. Project Architecture

The project follows a three-tier microservices architecture.

### Application Architecture

  Tier           Component         Technology
  -------------- ----------------- ---------------
  Presentation   Frontend          React, Nginx
  Application    Catalog Service   Node.js
  Application    Order Service     Node.js
  Application    Payment Service   Node.js
  Database       Database          PostgreSQL 16

### Architecture Diagram

![ShopSphere Architecture](screenshots/01-shopsphere-architecture.png)

### Application Components

**Frontend** - Provides the ShopSphere user interface. - Communicates
with backend microservices through Nginx reverse proxy. - Exposed
through Kubernetes NodePort 30081.

**Catalog Service** - Handles product catalog operations. - Runs on port
4001.

**Order Service** - Handles customer order operations. - Runs on port
4002.

**Payment Service** - Handles payment-related operations. - Runs on port
4003.

**PostgreSQL** - Provides persistent relational database
functionality. - Runs on port 5432.

## 3. Technology Stack

  Category                  Technology
  ------------------------- -----------------------
  Cloud Infrastructure      AWS EC2
  Operating System          Ubuntu
  Containerization          Docker
  Container Registry        Docker Hub
  CI/CD                     GitHub Actions
  Security Scanning         Trivy
  Container Orchestration   Kubernetes
  Kubernetes Environment    Kind
  Package Management        Helm
  GitOps                    Argo CD
  Database                  PostgreSQL
  Source Control            Git and GitHub
  Application               React, Node.js, Nginx

## 4. Infrastructure Setup

### 4.1 AWS EC2 Instance

Provision an Ubuntu EC2 instance in the AWS Mumbai region.

Recommended lab configuration:

-   Instance type: t3.medium
-   Operating system: Ubuntu 24.04 LTS
-   Storage: 30 GB gp3
-   Network: Allow required SSH, application and Argo CD access.

Connect to the EC2 instance:

``` bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Update system packages:

``` bash
sudo apt update && sudo apt upgrade -y
```

### 4.2 Install Docker

``` bash
sudo apt install docker.io -y
```

Enable Docker:

``` bash
sudo systemctl enable docker
sudo systemctl start docker
```

Add Ubuntu user to Docker group:

``` bash
sudo usermod -aG docker ubuntu
```

Refresh the group membership:

``` bash
newgrp docker
```

Verify installation:

``` bash
docker --version
```

``` bash
docker ps
```

### 4.3 Install kubectl

Install the Kubernetes command-line utility following the official
documentation:

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Verify:

``` bash
kubectl version --client
```

### 4.4 Install Kind

Install Kind following the official documentation:

https://kind.sigs.k8s.io/docs/user/quick-start/

Verify:

``` bash
kind version
```

### 4.5 Install Helm

Install Helm using the official installation documentation:

https://helm.sh/docs/intro/install/

Verify:

``` bash
helm version
```

## 5. Create Kubernetes Cluster

Create the Kind cluster:

``` bash
kind create cluster --name shopsphere-cluster
```

Verify the cluster:

``` bash
kubectl cluster-info
```

Check Kubernetes nodes:

``` bash
kubectl get nodes
```

Check cluster information:

``` bash
kubectl get pods -A
```

### Kubernetes Cluster Verification

![Kubernetes Cluster](screenshots/02-kubernetes-cluster.png)

## 6. Project Repository

The GitHub repository contains the ShopSphere microservices application,
GitHub Actions workflow, Helm deployment configuration, and
Kubernetes-related project resources.

**GitHub Repository:**

https://github.com/Irfan-devops1/Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project

Clone the repository:

``` bash
mkdir -p ~/shopsphere-gitops
cd ~/shopsphere-gitops
```

``` bash
git clone https://github.com/Irfan-devops1/Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project.git
```

Navigate into the repository:

``` bash
cd Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project
```

Check the repository:

``` bash
ls -la
```

## 7. GitHub Actions CI/CD Configuration

GitHub Actions is used to automate the continuous integration and
continuous delivery preparation process.

The workflow is maintained at:

``` text
.github/workflows/shopsphere-ci-cd.yaml
```

### CI/CD Pipeline Workflow

The pipeline performs the following operations:

1.  Checks out the application source code.
2.  Builds frontend and backend Docker images.
3.  Performs container vulnerability scanning using Trivy.
4.  Pushes validated images to Docker Hub.
5.  Updates image tags in Helm values.
6.  Commits and pushes updated deployment configuration to GitHub.
7.  Triggers Argo CD reconciliation through GitOps.

### GitHub Actions Pipeline

![GitHub Actions Pipeline](screenshots/03-github-actions-pipeline.png)

### GitHub Actions Workflow

The pipeline builds four application images:

  Service    Docker Hub Repository
  ---------- ------------------------------------
  Frontend   irfanahmadbhat/shopsphere-frontend
  Catalog    irfanahmadbhat/shopsphere-catalog
  Order      irfanahmadbhat/shopsphere-order
  Payment    irfanahmadbhat/shopsphere-payment

### 7.1 Configure GitHub Secrets

Open the GitHub repository.

Navigate to:

Settings → Secrets and variables → Actions → New repository secret.

Configure the following secrets:

  Secret                 Description
  ---------------------- -------------------------
  `DOCKERHUB_USERNAME`   Docker Hub username
  `DOCKERHUB_TOKEN`      Docker Hub access token

These secrets allow GitHub Actions to authenticate with Docker Hub.

**Security Note:** Never commit access tokens, passwords, or other
sensitive credentials to the Git repository.

### GitHub Secrets Configuration

![GitHub Secrets](screenshots/04-github-secrets.png)

## 8. Docker Image Build and Security Scanning

GitHub Actions automatically builds Docker images for all four
microservices.

The image naming convention is:

``` text
irfanahmadbhat/shopsphere-frontend:github-actions-build-<run-id>-<attempt>
irfanahmadbhat/shopsphere-catalog:github-actions-build-<run-id>-<attempt>
irfanahmadbhat/shopsphere-order:github-actions-build-<run-id>-<attempt>
irfanahmadbhat/shopsphere-payment:github-actions-build-<run-id>-<attempt>
```

This approach provides unique image tags for individual workflow
executions.

### 8.1 Trivy Security Scanning

Trivy is integrated into the GitHub Actions workflow to scan container
images for vulnerabilities.

The scanning process checks:

-   HIGH severity vulnerabilities.
-   CRITICAL severity vulnerabilities.

The pipeline is configured to fail when the configured security scan
detects vulnerabilities that meet its failure criteria.

### Security Scanning

![Trivy Security Scanning](screenshots/05-trivy-security-scanning.png)

### 8.2 Docker Hub Image Publishing

After the configured build and security scanning stages succeed, GitHub
Actions pushes the container images to Docker Hub.

Docker Hub repositories:

https://hub.docker.com/u/irfanahmadbhat

### Docker Hub Images

![Docker Hub Images](screenshots/06-dockerhub-images.png)

## 9. Automated Helm Configuration Updates

Helm is used to package and manage the ShopSphere Kubernetes deployment.

The Helm chart is maintained in:

``` text
helm/shopsphere/
```

The primary deployment configuration is:

``` text
helm/shopsphere/values.yaml
```

After successful image publishing, GitHub Actions updates the image tags
in the Helm values file.

Example:

``` yaml
images:
  frontend: irfanahmadbhat/shopsphere-frontend:github-actions-build-47370502549-1
  catalog: irfanahmadbhat/shopsphere-catalog:github-actions-build-47370502549-1
  order: irfanahmadbhat/shopsphere-order:github-actions-build-47370502549-1
  payment: irfanahmadbhat/shopsphere-payment:github-actions-build-47370502549-1
```

*The above image tags are illustrative. The actual values change with
each successful workflow execution.*

GitHub Actions commits the updated Helm configuration to the main
branch.

This commit becomes the desired deployment state for Argo CD.

### Latest Image Deployment

![Latest Image Deployment](screenshots/latest-image-deployment.png)

## 10. Argo CD Installation and Configuration

Argo CD provides continuous delivery using the GitOps deployment model.

It continuously monitors the Git repository and reconciles the
Kubernetes cluster with the desired configuration stored in Git.

### 10.1 Create Argo CD Namespace

``` bash
kubectl create namespace argocd
```

### 10.2 Install Argo CD

Install Argo CD using its official installation manifest:

``` bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify Argo CD components:

``` bash
kubectl get pods -n argocd
```

Wait for the components to become ready:

``` bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

### Argo CD Installation

![Argo CD Installation](screenshots/08-argocd-installation.png)

### 10.3 Access Argo CD Dashboard

The Argo CD server is exposed using NodePort.

Check the service:

``` bash
kubectl get svc -n argocd
```

The configured dashboard access uses NodePort 30443 for HTTPS.

Access:

``` text
https://YOUR_EC2_PUBLIC_IP:30443
```

Ensure the EC2 security group allows the required port.

### 10.4 Retrieve Initial Argo CD Password

``` bash
kubectl get secret argocd-initial-admin-secret \
-n argocd \
-o jsonpath="{.data.password}" | base64 -d
```

Username:

``` text
admin
```

Use the retrieved password for the initial login and change it
afterward.

### Argo CD Dashboard

![Argo CD Dashboard](screenshots/09-argocd-dashboard.png)

## 11. Connect GitHub Repository to Argo CD

The ShopSphere repository is private, so configure repository
authentication in Argo CD.

In the Argo CD dashboard:

1.  Open Settings.
2.  Select Repositories.
3.  Add a repository.
4.  Select Git.
5.  Enter the ShopSphere repository URL.
6.  Configure GitHub authentication using an authorized username and
    access token.
7.  Connect the repository.

Repository:

``` text
https://github.com/Irfan-devops1/Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project.git
```

Branch:

``` text
main
```

### Repository Connection

## 12. Create ShopSphere Argo CD Application

The Argo CD application monitors the Helm chart in the GitHub
repository.

Application configuration:

  Configuration      Value
  ------------------ --------------------------------
  Application Name   shopsphere
  Project            default
  Repository         ShopSphere GitHub repository
  Target Revision    main
  Path               helm/shopsphere
  Cluster            https://kubernetes.default.svc
  Namespace          shopsphere
  Sync Policy        Automatic

### Automated Sync Configuration

The application uses automated synchronization with:

-   Automated Sync
-   Prune
-   Self-Heal
-   Create Namespace

These settings allow Argo CD to automatically reconcile the Kubernetes
environment with the desired configuration stored in Git.

### Argo CD Application

![ShopSphere Argo CD
Application](screenshots/10-argocd-shopsphere-application.png)

## 13. Kubernetes Database Secret Configuration

The PostgreSQL database requires credentials for application
connectivity.

The database credentials are configured through a Kubernetes Secret in
the `shopsphere` namespace.

Create the namespace if it does not already exist:

``` bash
kubectl create namespace shopsphere
```

Create a local secret manifest:

``` bash
vim postgres-secret.yaml
```

Example structure:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: shopsphere
type: Opaque
stringData:
  POSTGRES_USER: <YOUR_DATABASE_USERNAME>
  POSTGRES_PASSWORD: <YOUR_DATABASE_PASSWORD>
  DB_PASSWORD: <YOUR_DATABASE_PASSWORD>
```

Replace the placeholders with the actual credentials expected by your
application configuration.

Apply the manifest:

``` bash
kubectl apply -f postgres-secret.yaml
```

Verify:

``` bash
kubectl get secrets -n shopsphere
```

Do not commit this local secret manifest to GitHub.

The repository uses `.gitignore` to exclude local database secret files.

## 14. Automated GitOps Deployment

Once GitHub Actions updates the Helm values file and pushes the changes
to the main branch, Argo CD detects the new Git revision.

The deployment process is:

1.  Developer pushes application changes to GitHub.
2.  GitHub Actions starts the CI/CD workflow.
3.  Docker images are built.
4.  Trivy scans the container images.
5.  Validated images are pushed to Docker Hub.
6.  Helm values are updated with the new image tags.
7.  Updated Helm configuration is committed to GitHub.
8.  Argo CD detects the updated Git revision.
9.  Argo CD automatically synchronizes the application.
10. Kubernetes deploys the updated microservices.

### Automated GitOps Deployment Verification

![Automated GitOps
Deployment](screenshots/11-automated-gitops-deployment.png)

## 15. Kubernetes Deployment Verification

Verify all ShopSphere deployments:

``` bash
kubectl get deployments -n shopsphere
```

Check pods:

``` bash
kubectl get pods -n shopsphere
```

Check services:

``` bash
kubectl get svc -n shopsphere
```

Check all Kubernetes services:

``` bash
kubectl get svc -A
```

Check service endpoints:

``` bash
kubectl get endpoints -n shopsphere
```

Check EndpointSlices:

``` bash
kubectl get endpointslices -n shopsphere
```

### Kubernetes Services

![Kubernetes Services](screenshots/07-kubernetes-services.png)

### Kubernetes Workloads

``` bash
kubectl get pods,deployments,svc -n shopsphere -o wide
```

All expected application pods should be in the Running state and
deployments should report the expected ready replicas.

## 16. Verify Latest Container Images

To verify the images deployed in Kubernetes:

``` bash
kubectl get pods -n shopsphere \
-o custom-columns='POD:.metadata.name,IMAGE:.spec.containers[0].image'
```

To verify deployment image configuration:

``` bash
kubectl get deployments -n shopsphere \
-o custom-columns='NAME:.metadata.name,READY:.status.readyReplicas,IMAGE:.spec.template.spec.containers[0].image'
```

This confirms which Docker Hub image tags are currently deployed.

## 17. Verify Argo CD Synchronization

Check the Argo CD application:

``` bash
kubectl get applications -n argocd
```

Get detailed application information:

``` bash
kubectl describe application shopsphere -n argocd
```

If the Argo CD CLI is installed:

``` bash
argocd app get shopsphere
```

Expected application status:

``` text
Sync Status: Synced
Health Status: Healthy
```

Verify automated synchronization configuration:

``` bash
kubectl get application shopsphere -n argocd \
-o jsonpath='{.spec.syncPolicy.automated}'
```

The application should show an automated synchronization policy.

## 18. Access ShopSphere Application

The frontend is exposed through Kubernetes NodePort 30081.

Check the frontend service:

``` bash
kubectl get svc -n shopsphere
```

Check the EC2 public IP:

``` bash
curl -s https://checkip.amazonaws.com
```

If accessing through the Kind control-plane port mapping or local port
forwarding, use the configured forwarding setup.

Example port-forward command:

``` bash
kubectl port-forward \
-n shopsphere \
svc/<FRONTEND_SERVICE_NAME> \
30081:80 \
--address 0.0.0.0
```

Replace `<FRONTEND_SERVICE_NAME>` with the actual frontend Service name
shown by `kubectl get svc`.

Access the application:

``` text
http://YOUR_EC2_PUBLIC_IP:30081
```

Ensure the corresponding EC2 security group rule is configured when
accessing the application remotely.

### ShopSphere Application

![ShopSphere Application](screenshots/12-shopsphere-application.png)

## 19. End-to-End Deployment Verification

The following commands provide a consolidated verification of the
environment.

### Kubernetes Cluster

``` bash
kubectl get nodes
```

### Argo CD Application

``` bash
kubectl get applications -n argocd
```

### ShopSphere Pods

``` bash
kubectl get pods -n shopsphere -o wide
```

### ShopSphere Deployments

``` bash
kubectl get deployments -n shopsphere
```

### ShopSphere Services

``` bash
kubectl get svc -n shopsphere
```

### Latest Deployed Images

``` bash
kubectl get pods -n shopsphere \
-o custom-columns='POD:.metadata.name,IMAGE:.spec.containers[0].image'
```

### Argo CD Application Details

``` bash
kubectl describe application shopsphere -n argocd
```

## 20. GitOps Workflow

The following diagram illustrates the automated deployment process.

``` text
              Developer
                  |
                  v
          GitHub Repository
                  |
                  v
          GitHub Actions CI/CD
                  |
          +-------+--------+
          |                |
          v                v
      Docker Build     Trivy Scan
          |                |
          +-------+--------+
                  |
                  v
          Docker Hub Push
                  |
                  v
          Update Helm Values
                  |
                  v
          GitHub Main Branch
                  |
                  v
               Argo CD
                  |
          Automatic Sync
                  |
                  v
          Kubernetes Kind
                  |
          +-------+--------+
          |       |        |
          v       v        v
       Frontend Catalog  Order
                  |
                  v
                Payment
                  |
                  v
              PostgreSQL
```

## 21. Project Repository Structure

The repository contains the application source code, CI/CD workflow, and
Helm deployment configuration.

Important project paths:

``` text
Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project/
│
├── .github/
│   └── workflows/
│       └── shopsphere-ci-cd.yaml
│
├── application/
│   ├── frontend/
│   ├── catalog-service/
│   ├── order-service/
│   └── payment-service/
│
├── helm/
│   └── shopsphere/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── kubernetes-services/
│
├── screenshots/
│
├── .gitignore
└── README.md
```

*This is a high-level representation of the important project resources.
Refer to the actual repository for the complete directory and file
structure.*

## 22. Key DevOps Implementation Highlights

-   Implemented an automated GitHub Actions CI/CD pipeline.
-   Built and published four independent microservice container images.
-   Integrated Trivy container vulnerability scanning.
-   Used unique image tags for individual workflow executions.
-   Automated Helm values updates through GitHub Actions.
-   Implemented GitOps continuous delivery using Argo CD.
-   Configured automatic synchronization, pruning and self-healing.
-   Deployed the ShopSphere application on a Kind Kubernetes cluster
    hosted on AWS EC2.
-   Verified Kubernetes workloads, services, image versions and Argo CD
    application health.

## 23. Important Project Notes

-   The Kubernetes environment used in this implementation is Kind
    hosted on AWS EC2.
-   Docker Hub stores the application container images.
-   GitHub Actions performs CI and prepares the updated deployment
    configuration.
-   Argo CD handles continuous delivery and synchronization.
-   Database credentials are maintained as Kubernetes Secrets and
    excluded from Git.
-   The project uses a separate GitHub repository to keep this GitHub
    Actions implementation independent of the original Jenkins-based
    ShopSphere project.
-   This implementation does not use Terraform or Amazon EKS.

## 24. Conclusion

ShopSphere demonstrates an end-to-end DevSecOps and GitOps
implementation for a three-tier microservices application.

The project integrates automated application builds, container security
scanning, Docker image publishing, Helm configuration management, and
continuous Kubernetes deployment.

By combining GitHub Actions with Argo CD, the deployment process follows
a GitOps model in which Git serves as the source of truth for the
desired application state.

The implementation provides practical experience with modern DevOps
engineering practices, Kubernetes orchestration, container security,
CI/CD automation, and GitOps-based application delivery.

------------------------------------------------------------------------

**Project:** ShopSphere -- Three-Tier Microservices DevSecOps Project

**GitHub:**
https://github.com/Irfan-devops1/Microservices-Three-Tier-ShopSphere-GitHubActions-DevSecOps-Project

**Docker Hub:** https://hub.docker.com/u/irfanahmadbhat

**Author:** Irfan Ahmad

