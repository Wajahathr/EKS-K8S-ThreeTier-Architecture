# Three-Tier Application Deployment on AWS EKS

## Project Overview
This repository contains the Kubernetes manifest files and deployment documentation for a production-ready, three-tier web application hosted on Amazon Elastic Kubernetes Service (AWS EKS). The project focuses on implementing robust cloud-native architecture, persistent state management, and efficient traffic routing.

## Architecture
The infrastructure follows a decoupled three-tier architectural pattern:
1. Presentation Tier (Frontend): A React.js user interface deployed as a highly available Kubernetes Deployment.
2. Logic Tier (Backend): A Node.js/Express REST API handling business logic and database interactions.
3. Data Tier (Database): A MongoDB instance managed via a Kubernetes StatefulSet to guarantee data integrity and stable network identity.

## Tech Stack & Tools
- Cloud Provider: Amazon Web Services (AWS)
- Container Orchestration: Kubernetes (Amazon EKS)
- Traffic Routing: AWS Application Load Balancer (ALB) & NGINX Ingress Controller
- Storage: Amazon EBS (Elastic Block Store) with AWS EBS CSI Driver
- Containerization: Docker (Images hosted on Amazon ECR)
- Application Stack: React.js, Node.js, Express, MongoDB

## Key Kubernetes Engineering Concepts
- Stateful Database Management: Deployed MongoDB using `StatefulSet` rather than standard Deployments to maintain stable pod identities.
- Dynamic Storage Provisioning: Configured the AWS EBS CSI driver and a custom `StorageClass` to dynamically provision `gp3` volumes for Persistent Volume Claims (PVCs).
- Advanced Scheduling: Utilized Node Labels, `nodeSelector`, and `tolerations` to isolate the database on dedicated EC2 worker nodes.
- Ingress Networking: Configured path-based routing rules utilizing NGINX Ingress and AWS ALB to route external traffic (`/api` to backend, `/` to frontend) seamlessly.
- Internal Service Discovery: Leveraged Kubernetes internal DNS (`ClusterIP`) for secure, isolated communication between the logic and data tiers.

## Repository Structure
The manifests are numbered sequentially for a logical deployment order:

├── 00-mongo-secret.yaml           # Database credentials
├── 01-mongo-service.yaml          # Internal DNS for database
├── 02-mongo-statefulset.yaml      # Database deployment with volume templates
├── 03-storageclass.yaml           # AWS EBS gp3 StorageClass definition
├── 04-backend-deployment.yaml     # Node.js API deployment
├── 05-backend-service.yaml        # Internal routing for the API
├── 06-frontend-deployment.yaml    # React application deployment
├── 07-frontend-service.yaml       # Frontend service configuration
└── 08-ingress.yaml                # ALB / NGINX Ingress routing rules

## Deployment Prerequisites
Before applying these manifests, ensure the following are configured in your AWS/EKS environment:
1. A running AWS EKS Cluster.
2. IAM OIDC provider associated with the cluster.
3. AWS Load Balancer Controller installed.
4. AWS EBS CSI Driver installed with appropriate IAM roles.

## Author
Wajahat Rasool