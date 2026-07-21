Docker-Documentation
Dockerized web sitedeployment using AWS EC2, Docker and NGINIX
Group 3:Dockerized Website Deployment (Complete Step-by-Step Guide)

This guide will help you complete the project, collect the correct screenshots, prepare GitHub, and write the report.



PROJECT ARCHITECTURE
User Browser
      |
      v
Public IP of EC2 Instance
      |
      v
Docker Engine
      |
      v
Nginx Container
      |
      v
Custom HTML Website
PHASE 1: Create GitHub Repository
Step 1: Create Repository

Go to:

GitHub
Create repository:

dockerized-company-website
Files to Create
dockerized-company-website
│
├── index.html
├── README.md
├── screenshots/
│   ├── ec2-created.png
│   ├── docker-installed.png
│   ├── nginx-running.png
│   └── website-live.png
└── report/
Screenshot #1

Take screenshot showing:

GitHub repository created
PHASE 2: Launch EC2 Instance
Step 1: Open AWS Console

Go to:

AWS Console

Step 2: Launch Instance

Navigate:

EC2
→ Instances
→ Launch Instance

Configuration:

Name:
Docker-Web-Server

AMI:
Amazon Linux 2023

Instance Type:
t2.micro

Key Pair:
Create new key pair

Network:
Allow SSH (22)

Allow HTTP (80)

Allow HTTPS (443)

Launch Instance.

Screenshot #2

Take screenshot of:

EC2 Instance Running

Showing:

Instance ID
Running Status
Public IPv4 Address
PHASE 3: Connect to EC2

Select instance

Click:

Connect

Choose:

EC2 Instance Connect

Click:

Connect

Terminal opens.

Screenshot #3

Take screenshot of:

Connected terminal
PHASE 4: Update Linux Server

Run:

sudo yum update -y

or

sudo dnf update -y
Screenshot #4

Take screenshot after update completes.

PHASE 5: Install Docker

Run:

sudo dnf install docker -y

Start Docker:

sudo systemctl start docker

Enable Docker:

sudo systemctl enable docker

Check status:

sudo systemctl status docker
Screenshot #5

Take screenshot showing:

docker.service active (running)
PHASE 6: Verify Docker Installation

Run:

docker --version

Expected:

Docker version xx.x.x
Screenshot #6

Take screenshot showing Docker version.

PHASE 7: Run Nginx Container

Pull Nginx image:

docker pull nginx

Run container:

docker run -d -p 80:80 --name company-website nginx

Check container:

docker ps

Expected:

company-website
Up
0.0.0.0:80->80/tcp
Screenshot #7

Take screenshot showing:

docker ps

and Nginx container running.

PHASE 8: Access Default Nginx Website

Copy EC2 Public IP.

Example:

http://54.xxx.xxx.xxx

Open browser.

You should see:

Welcome to nginx!
Screenshot #8

Take screenshot showing:

Welcome to nginx

page.

PHASE 9: Create Custom Website

Create folder:

mkdir website
cd website

Create file:

nano index.html

Paste:

<!DOCTYPE html>
<html>
<head>
    <title>Group 3 Company Website</title>
</head>
<body>
    <h1>Welcome to Group 3 Website</h1>
    <p>Dockerized Website Deployment Project</p>
    <p>Hosted on AWS EC2 using Docker and Nginx.</p>
</body>
</html>

Save:

CTRL + O
ENTER
CTRL + X
Screenshot #9

Take screenshot showing HTML file.

PHASE 10: Copy Website into Nginx Container

Find container:

docker ps

Copy file:

docker cp index.html company-website:/usr/share/nginx/html/index.html

Restart container:

docker restart company-website
Screenshot #10

Take screenshot showing successful docker cp command.

PHASE 11: Verify Custom Website

Refresh:

http://YOUR_PUBLIC_IP

Expected:

Welcome to Group 3 Website
Dockerized Website Deployment Project
Hosted on AWS EC2 using Docker and Nginx
Screenshot #11

Take screenshot of the live custom website.

PHASE 12: Install Git

Run:

sudo dnf install git -y

Verify:

git --version
Screenshot #12

Take screenshot showing Git version.

PHASE 13: Push Project to GitHub

Configure Git:

git config --global user.name "Your Name"
git config --global user.email "your@email.com"

Clone repository:

git clone YOUR_GITHUB_REPO_URL

Example:

git clone https://github.com/group3/dockerized-company-website.git

Copy files:

cp index.html dockerized-company-website/

Enter repository:

cd dockerized-company-website

Commit:

git add .
git commit -m "Initial website deployment"
git push origin main
Screenshot #13

Take screenshot showing:

git push

successful.

PHASE 14: Create README.md

Example:

# Dockerized Website Deployment

## Project Overview
This project deploys a company website using Docker and Nginx on AWS EC2.

## Technologies Used
- AWS EC2
- Docker
- Nginx
- GitHub
- Linux

## Steps
1. Launch EC2
2. Install Docker
3. Run Nginx Container
4. Create HTML Page
5. Deploy Website
6. Push to GitHub

## Author
Group 3
Screenshot #14

Take screenshot of README file inside GitHub.

Architecture Diagram for Report

You can recreate this in Draw.io, PowerPoint, or Word.

+-------------+
|    Users    |
+-------------+
       |
       v
+----------------+
| Public Internet|
+----------------+
       |
       v
+----------------+
| AWS EC2 Server |
+----------------+
       |
       v
+----------------+
| Docker Engine  |
+----------------+
       |
       v
+----------------+
| Nginx Container|
+----------------+
       |
       v
+----------------+
|  index.html    |
+----------------+
Suggested Live Demonstration Tasks
Member 1

Launch EC2 instance.

Member 2

Install Docker.

Member 3

Run Nginx container.

Member 4

Deploy HTML page.

Member 5

Push project to GitHub.

Member 6

Show website in browser.
