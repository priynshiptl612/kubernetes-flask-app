# 🚀 Kubernetes Flask Application Deployment on AWS EC2

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes" />
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu" />
</p>

## 🌟 Project Overview

This project demonstrates the complete deployment lifecycle of a containerized Python Flask web application using Docker and Kubernetes on an AWS EC2 instance.

The application is packaged into a Docker image, deployed using Kubernetes, exposed through a NodePort service, and hosted on AWS infrastructure. This project showcases practical skills in cloud computing, containerization, orchestration, Linux administration, and DevOps workflows.

---

## 🎯 Project Objectives

* Build a lightweight Flask web application
* Containerize the application using Docker
* Deploy containers using Kubernetes
* Configure Kubernetes services for external access
* Host and manage the application on AWS EC2
* Gain hands-on experience with modern DevOps practices

---

## 🏗️ Architecture

```text
User Browser
      │
      ▼
AWS EC2 Instance
      │
      ▼
Docker Engine
      │
      ▼
Minikube Cluster
      │
      ▼
Kubernetes Deployment
      │
      ▼
Flask Application Container
```

---

## 🛠️ Technologies Used

| Technology   | Purpose                  |
| ------------ | ------------------------ |
| Python       | Backend Development      |
| Flask        | Web Framework            |
| Docker       | Containerization         |
| Kubernetes   | Container Orchestration  |
| Minikube     | Local Kubernetes Cluster |
| AWS EC2      | Cloud Infrastructure     |
| Ubuntu Linux | Operating System         |
| Git          | Version Control          |
| GitHub       | Repository Hosting       |

---

## 📂 Project Structure

```text
kubernetes-project/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── deployment.yaml
├── service.yaml
├── README.md
└── screenshots/
```

---

## ⚙️ Docker Containerization

### Build Docker Image

```bash
docker build -t my-app:latest .
```

### Verify Image

```bash
docker images
```

---

## ☸️ Kubernetes Deployment

### Deploy Application

```bash
kubectl apply -f deployment.yaml
```

### Create Service

```bash
kubectl apply -f service.yaml
```

### Verify Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
```

---

## 🚀 Application Output

When the application is deployed successfully, the browser displays:

```text
Hello from Kubernetes Flask App 🚀
```

---

## 🔑 Key Skills Demonstrated

✅ Docker Containerization

✅ Kubernetes Deployments

✅ Kubernetes Services & Networking

✅ AWS EC2 Management

✅ Linux Server Administration

✅ DevOps Fundamentals

✅ Git & GitHub Version Control

✅ Cloud Deployment Workflow

---

## 📈 Learning Outcomes

Through this project, I gained practical experience in:

* Deploying containerized applications
* Managing Kubernetes workloads
* Configuring networking and services
* Working with cloud infrastructure
* Troubleshooting deployment issues
* Implementing DevOps best practices

---

## 🌍 Future Enhancements

* Implement CI/CD with GitHub Actions
* Deploy on Amazon EKS
* Add Monitoring with Prometheus & Grafana
* Configure Ingress Controller
* Implement Auto Scaling
* Add Persistent Storage

---

## 👩‍💻 Author

### Priyanshi Patel

Bachelor of Science (Information Technology)

Aspiring Data Analyst | Data Scientist | Cloud & DevOps Enthusiast

GitHub: https://github.com/priynshiptl612

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It helps showcase the project and motivates further development.
