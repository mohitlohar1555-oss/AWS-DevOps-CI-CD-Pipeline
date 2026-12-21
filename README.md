# 🚀 AWS DevOps CI/CD Pipeline Automation

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazon-aws)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-blue?logo=jenkins)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![Maven](https://img.shields.io/badge/Maven-Build-red?logo=apache-maven)
![SonarQube](https://img.shields.io/badge/SonarQube-Code%20Quality-4E9BCD?logo=sonarqube)

## 📌 Project Overview

This project demonstrates an end-to-end **CI/CD Pipeline using Jenkins on AWS EC2** to automate application building, code quality analysis, Docker image creation, and deployment on a Kubernetes cluster.

The pipeline integrates multiple DevOps tools to streamline application delivery and improve deployment efficiency.

## 🎯 Project Objectives

- Automate application build and deployment.
- Implement Continuous Integration and Continuous Delivery.
- Perform code quality analysis using SonarQube.
- Build and push Docker images to Docker Hub.
- Deploy applications on Kubernetes.
- Manage the CI/CD infrastructure on AWS EC2.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ☁️ AWS EC2 | Cloud Infrastructure |
| 🐧 Ubuntu Linux | Operating System |
| 🔧 Jenkins | CI/CD Automation |
| ☕ Java 21 | Runtime Environment |
| 📦 Maven | Build Automation |
| 🔍 SonarQube | Code Quality Analysis |
| 🐳 Docker | Containerization |
| ☸️ Kubernetes | Container Orchestration |
| 🐙 Git & GitHub | Version Control |
| 🐳 Docker Hub | Image Registry |

## 🏗️ CI/CD Architecture

```text
       👨‍💻 Developer
             |
             ▼
        🐙 GitHub
             |
             ▼
        🔧 Jenkins
             |
       ┌─────┴─────┐
       ▼           ▼
   📦 Maven    🔍 SonarQube
   Compile      Code Analysis
       |
       ▼
   🐳 Docker Build
       |
       ▼
   🐳 Docker Hub
       |
       ▼
   ☸️ Kubernetes
       |
       ▼
   🚀 Application
      Deployment
```

## ⚙️ CI/CD Pipeline Stages

1. **Git Checkout:** Fetch source code from the GitHub repository.
2. **Code Compile:** Compile the application using Maven.
3. **SonarQube Analysis:** Analyze source code quality.
4. **Build:** Package the application using Maven.
5. **Docker Build & Push:** Build the Docker image and push it to Docker Hub.
6. **Kubernetes Deployment:** Deploy the application using Kubernetes manifests.

## ☁️ AWS Infrastructure

- AWS EC2 instance with Ubuntu.
- Jenkins installed and configured on EC2.
- Docker installed for container management.
- SonarQube running in a Docker container.
- Kubernetes cluster configured using kubeadm.
- Security Groups configured for required services.

## 📂 Project Structure

```text
AWS-DevOps-CI-CD-Pipeline/
│
├── src/
│
├── pom.xml
│
├── Dockerfile
│
├── Jenkinsfile
│
├── k8s/
│   └── deployment.yaml
│
└── README.md
```

## 🚀 Deployment

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

**Step 2:** Navigate to the project directory.

```bash
cd YOUR-REPOSITORY
```

**Step 3:** Configure Jenkins with the required JDK, Maven, Docker and credentials.

**Step 4:** Configure the Jenkins pipeline using the Jenkinsfile.

**Step 5:** Run the pipeline using **Build Now**.

**Step 6:** Verify Kubernetes deployment.

```bash
kubectl get nodes
kubectl get pods
kubectl get services
```

## 📊 Final Output

- ✅ Automated Jenkins CI/CD pipeline.
- ✅ Successful Maven compilation and build.
- ✅ SonarQube code quality analysis.
- ✅ Docker image creation and push.
- ✅ Kubernetes deployment with two application replicas.
- ✅ Application accessible through Kubernetes NodePort `30081`.

## 🔐 Security Best Practices

- Use Jenkins credentials for sensitive information.
- Restrict SSH and management ports to trusted IP addresses.
- Avoid storing passwords and access tokens in GitHub.
- Follow least-privilege IAM permissions.
- Secure Docker Hub credentials.

## 🎓 Learning Outcomes

- Practical experience with AWS EC2.
- Jenkins pipeline configuration and automation.
- Maven build management.
- Docker image creation and management.
- SonarQube integration.
- Kubernetes deployment and management.
- End-to-end DevOps CI/CD implementation.

## 👨‍💻 Author

**Mohit Gadilohar**

Cloud & DevOps Engineer | AWS | Jenkins | Docker | Kubernetes

🔗 **LinkedIn:** https://www.linkedin.com/in/mohit-gadilohar-devops

🐙 **GitHub:** https://github.com/mohitlohar1555-oss

---

⭐ If you find this project useful, consider giving it a star!

**#AWS #DevOps #Jenkins #CICD #Docker #Kubernetes #Maven #SonarQube #CloudComputing**
