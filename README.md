 **Static Website Deployment using Nginx + Docker + Jenkins on AWS EC2**

This project demonstrates how to deploy a static website using **Nginx inside Docker** and automate the build & deployment process using **Jenkins CI/CD** on a single AWS EC2 server.

##
**Tech Stack**

- HTML & CSS (Static Website)
- Docker
- Nginx
- Jenkins (CI/CD)
- AWS EC2 (Ubuntu)

##
**About Nginx (Web Server Used in This Project)**

Nginx is a high-performance, open-source web server widely used for serving static content, reverse proxying, and load balancing.

In this project, Nginx is used to:

Serve the static HTML & CSS website

Run inside a Docker container

Listen on port 80 for HTTP requests

Deliver content to users through the EC2 public IP

**Why Nginx was chosen**

•	🚀 Very fast for static websites

•	🧠 Low memory usage

•	🔒 Secure and stable

•	🐳 Works perfectly with Docker

•	🌍 Industry standard web server

##
**Request Flow using Nginx**

User Browser

     |
     
     v  EC2 Public IP (Port 80)

     |
     
     vDocker Container

     |
     
     vNginx Web Server
     
     |
     
     vStatic Website (HTML/CSS)

##
**Architecture**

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

##
**⚠️ Common Issue**

Port 80 already in use

If deployment fails:

docker ps

**docker stop <container_id>**

**docker rm <container_id>**

Then rerun the Jenkins pipeline.

## Screenshots

### Jenkins Pipeline
![Jenkins Pipeline](screenshots/Jenkins_pipeline)

### Application Running
![Browser](screenshots/Application_running)



