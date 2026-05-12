# 🎮 2048 Game Deployment on AWS EKS

## 🚀 Overview
This project demonstrates deploying a containerized 2048 game on AWS EKS using Kubernetes and exposing it using an internet-facing LoadBalancer.

---

## 🏗️ Architecture
User → AWS LoadBalancer → Kubernetes Service → Pod (EKS Worker Node)

---

## ⚙️ Tech Stack
- AWS EKS
- Kubernetes
- EC2 Worker Nodes
- AWS LoadBalancer
- Docker image (2048 game)
- kubectl + AWS CLI

---

## 🚀 Deployment Steps

### 1. Deploy application
```bash
kubectl apply -f deployment.yaml

