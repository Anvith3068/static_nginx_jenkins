# 🚀 Static Website Deployment using Nginx + Docker + Jenkins on AWS EC2

This project demonstrates how to deploy a static website using **Nginx inside Docker** and automate the build & deployment process using **Jenkins CI/CD** on a single AWS EC2 server.


## 📌 Tech Stack

- HTML & CSS (Static Website)
- Docker
- Nginx
- Jenkins (CI/CD)
- AWS EC2 (Ubuntu)

## 🏗️ Architecture

Developer (WSL)

│

│ git push
▼

GitHub Repository

│

│ Webhook
▼

Jenkins (on EC2)

│

│ Build Docker Image

│ Push to Docker Hub

▼
Docker Hub(

│

│ Pull latest image(Nginx Conatiner)
▼

Public Access(Static Website Using Nginx)


