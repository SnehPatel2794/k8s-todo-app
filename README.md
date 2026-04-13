# 🚀 Kubernetes Todo App (AWS EKS Deployment)

## 📌 Project Overview
This project is a full-stack Todo application deployed on AWS EKS using Kubernetes. It demonstrates containerization, orchestration, cloud deployment, and persistent storage integration.

---

## 🏗️ Architecture

User → AWS LoadBalancer → Frontend (Nginx) → Backend (Node.js) → MySQL → EBS Volume

## ⚙️ Tech Stack

- Frontend: HTML, CSS, JavaScript (Nginx)
- Backend: Node.js (Express)
- Database: MySQL
- Containerization: Docker
- Orchestration: Kubernetes
- Cloud: AWS EKS
- Storage: AWS EBS (via PVC)

---

## 🔧 Kubernetes Components Used

- Pods
- Deployments
- Services:
  - LoadBalancer (Frontend)
  - ClusterIP (Backend, MySQL)
- Persistent Volume Claim (PVC)
- AWS EBS CSI Driver

---

## 🌐 Features

- Add tasks
- Mark tasks as completed
- Delete tasks
- Persistent storage using EBS
- Fully deployed on AWS cloud

---

## 📸 Screenshots

### 1. Application UI
![UI](screenshots/1-ui.png)
### 2. Kubernetes Pods & Deployments
![Pods](screenshots/2-pods.png)

### 3. Services
![Services](screenshots/3-service.png)

### 4. Persistent Volume (PVC)
![PVC](screenshots/4-pvc.png)

### 5. AWS EKS Cluster
![EKS](screenshots/5-eks.png)

### 6. EC2 Instances (Worker Nodes)
![EC2](screenshots/6-ec2.png)

### 7. Load Balancer
![LoadBalancer](screenshots/7-loadbalancer.png)

---
## 🧠 Key Learnings

- Deploying applications on Kubernetes (EKS)
- Managing services and networking
- Debugging real-world DevOps issues
- Working with Persistent Volumes (EBS)
- Handling IAM roles and cloud permissions

---

## 🚀 How to Run (Optional)

```bash
kubectl apply -f .
kubectl get svc
