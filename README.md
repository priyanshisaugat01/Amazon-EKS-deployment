# Amazon EKS Deployment 🚀

![AWS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Container-blue?logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![Amazon ECR](https://img.shields.io/badge/Amazon-ECR-FF9900?logo=amazonaws)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview

This project demonstrates deploying a containerized web application to **Amazon Elastic Kubernetes Service (EKS)** using **Docker**, **Amazon Elastic Container Registry (ECR)**, and **Kubernetes**.

The application is packaged as a Docker image, pushed to Amazon ECR, and deployed to an Amazon EKS cluster using Kubernetes Deployment and Service manifests. The application is exposed publicly using an AWS Elastic Load Balancer.

---

# 🏗 Architecture

```
Developer
    │
    ▼
Docker Build
    │
    ▼
Amazon ECR
    │
    ▼
Amazon EKS Cluster
    │
    ▼
Kubernetes Deployment
    │
    ▼
Pods
    │
    ▼
LoadBalancer Service
    │
    ▼
Public Website
```

---

# ⚙️ Technologies Used

- Amazon Web Services (AWS)
- Amazon EKS
- Amazon ECR
- Docker
- Kubernetes
- kubectl
- AWS Load Balancer
- HTML
- CSS
- JavaScript / React

---

# 📁 Project Structure

```
amazon-eks-deployment
│
├── website/
│   ├── Dockerfile
│   ├── src/
│   ├── public/
│   └── package.json
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── screenshots/
│   ├── skyshield EKS.png
│   ├── pipeline.png
│   └── EKS cluster.png
│
└── README.md
```

---

# 🚀 Deployment Workflow

### 1. Build Docker Image

```bash
docker build -t skyshield-demo .
```

### 2. Tag Image

```bash
docker tag skyshield-demo:latest <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/skyshield-demo:latest
```

### 3. Push Image to Amazon ECR

```bash
docker push <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/skyshield-demo:latest
```

### 4. Create Amazon EKS Cluster

```bash
eksctl create cluster
```

### 5. Deploy Kubernetes Resources

```bash
kubectl apply -f k8s/
```

### 6. Verify Deployment

```bash
kubectl get pods
kubectl get svc
```

---

# 📸 Deployment Proof

## 🌐 Live Application running on Amazon EKS

![Live Application](screenshots/skyshield%20EKS.png)

---

## ☸️ Amazon EKS Cluster

![Amazon EKS Cluster](screenshots/EKS%20cluster.png)

---

## ⚙️ Deployment Pipeline

> Docker image successfully built and pushed to Amazon ECR before deployment.

![Pipeline](screenshots/pipeline.png)

---

# ☸️ Kubernetes Resources

This project uses:

- Namespace
- Deployment
- Service (LoadBalancer)

The Deployment manages application Pods while the LoadBalancer Service exposes the application through an AWS Elastic Load Balancer.

---

# 📚 What I Learned

Through this project I gained hands-on experience with:

- Building Docker images
- Working with Amazon Elastic Container Registry (ECR)
- Creating Amazon EKS clusters
- Deploying applications using Kubernetes
- Managing Pods and Services
- Exposing applications using AWS Load Balancers
- Troubleshooting Kubernetes deployments
- Using kubectl for cluster management

---

# 🎯 Skills Demonstrated

- Docker Containerization
- Kubernetes
- Amazon EKS
- Amazon ECR
- Cloud Deployment
- AWS Networking
- Load Balancer Configuration
- Kubernetes Services
- Kubernetes Deployments

---

# 👩‍💻 Author

**Priyanshi Saugat**

Cloud | AWS | DevOps | Kubernetes Enthusiast

GitHub: https://github.com/priyanshisaugat01
