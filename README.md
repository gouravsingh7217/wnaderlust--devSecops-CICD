🌍 Wanderlust – End-to-End DevSecOps CI/CD Pipeline
📌 Project Overview gg

This repository contains the Wanderlust web application, originally cloned from an open-source repository.

⚠️ Disclaimer:
The original application code was not developed by me.
My primary objective was to implement a complete DevSecOps CI/CD pipeline, integrate security tools, containerize the application, and automate deployment.
# objective this project
🎯 Objective

The goal of this project was to:

Implement a full CI/CD pipeline using Jenkins

Integrate security tools into the DevOps lifecycle

Perform static code analysis

Scan dependencies for vulnerabilities

Scan Docker images for security issues

Containerize the application using Docker

Deploy the application automatically
# project architecture
🏗️ DevSecOps Architecture
🔹 CI/CD Tool

Jenkins (Declarative Pipeline)

🔹 Code Quality & Static Analysis

SonarQube

🔹 Software Composition Analysis (SCA)

OWASP Dependency-Check

🔹 Container Security

Trivy (Docker Image Vulnerability Scanner)

🔹 Containerization

Docker

Dockerfile creation

🔹 Deployment

Docker-based deployment

Automated deployment via Jenkins pipeline

# CI/CD Pipeline Workflow

🚀 CI/CD Pipeline Workflow

1️⃣ Pull source code from GitHub
2️⃣ Install dependencies
3️⃣ Run SonarQube analysis
4️⃣ Run OWASP Dependency Check
5️⃣ Build Docker image
6️⃣ Scan Docker image using Trivy
7️⃣ Deploy container

# Docker Implementation
🐳 Docker Implementation

Created Dockerfile

Built custom Docker image

Tagged and managed images

Deployed containerized application

Integrated image scanning using Trivy before deployment

# security implementation
🔐 Security Implementation (DevSecOps)

Security is integrated into pipeline at multiple stages:

Code Quality Check → SonarQube

Dependency Vulnerability Scan → OWASP Dependency Check

Container Image Scan → Trivy

Security gates before deployment

# project structure
WANDERLUST
│
├── .github/
├── backend/
├── frontend/
├── .gitignore
├── Jenkinsfile
├── LICENSE
├── package.json
├── package-lock.json
└── README.md

# Implementaion profs
📸 Proof of Implementation

!.Jenkins successful pipeline
![Jenkins Pipeline](screenshots/jenkins-pipeline.png)

SonarQube dashboard
![sonar-qube-dashboard](screenshots/sonarqube-dashboard.png)

Trivy scan result


Running Docker container
![docker-conatiner](screenshots/container.png)

Ports 
![port](screenshots/ports.png)

# key Learning From This Project
📚 Key Learnings gg

Writing production-level Jenkins pipelines

Integrating DevSecOps tools in CI/CD

Docker containerization best practices

Container security scanning with Trivy

Automating secure deployments

Real-world DevSecOps workflow implementation

# Importance Of This  Project
📌 Why This Project is Important

This project demonstrates my ability to:

Work with existing codebases

Implement secure CI/CD automation

Integrate security tools into DevOps pipelines

Apply DevSecOps best practices

Deploy containerized applications
