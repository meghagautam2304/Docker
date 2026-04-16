# 🐳 Docker Installation & Commands Guide

---

## 💻 Installing Docker on Windows

### Step 1: Open official website
https://docs.docker.com/docker-for-windows/install

---

### Step 2: Download and install
- Download the latest version  
- Install Docker Desktop  

---

### Step 3: Run Docker commands
- Open **PowerShell** (like DOS in Windows)  
- Execute Docker commands  

---

## ⚠️ Note

Docker for Windows can be installed only on:
- Windows 10 Pro (64-bit)  
- Windows Server 2016  

---

# 📦 Docker Basics

---

## 🔹 Docker Image
- An image is a collection of **binaries and libraries (bin/lib)** required for an application  

---

## 🔹 Docker Container
- A running instance of an image is called a **container**  
- Multiple containers can be created from one image  
- Docker images are stored on **Docker Hub (hub.docker.com)**  

---

## 🔹 Docker Client
- Interface to run Docker commands  
- Example: **Linux terminal / PowerShell**  
- Sends commands to Docker Daemon  

---

## 🔹 Docker Daemon
- Background process of Docker  
- Receives commands from client  
- Interacts with:
  - Images  
  - Containers  
  - Docker Registry  

---

## 🔹 Docker Registry
- Cloud storage for Docker images  

### Types:
1. **Public Registry**
   - Example: https://hub.docker.com  
   - Anyone can download images  

2. **Private Registry**
   - Maintained by organizations  
   - Access restricted to team members  

---

## 🔹 Docker Host
- The machine where Docker is installed  
- All containers run on this system  

---

# ⚙️ Important Docker Commands

---

## 🖼️ Working with Docker Images

1. View images
```bash
docker images
```
or
```bash
docker image ls
```
2 Download image
```bash
docker pull image-name
```
3 Upload image
```bash
docker push image-name
```
4 Search image
```bash
docker search image-name
```
5 Delete image
```bash
docker rmi image-name
```
6 Create image from container
```bash
docker commit container-name/container-id image-name
```
7. Create image from Dockerfile
```bash
docker build -t imagename .
```
8. List running containers
```bash
docker container ls
```
9. List all containers (running + stopped)
```bash
docker ps -a
```
10. Start container
```bash
docker start container-name/container-id
```
11. Stop container
```bash
docker stop container-name/container-id
```
12. Restart container
```bash
docker restart container-name/container-id
```
Restart after 10 seconds
```bash
docker restart -t 10 container-name/container-id
```
13. Remove stopped container
```bash
docker rm container-name/container-id
```
14. Remove running container
```bash
docker rm -f container-name/container-id
```
15. Stop all running containers
```bash
docker stop $(docker ps -aq)
```
16. Remove all stopped containers
```bash
docker rm $(docker ps -aq)
```
17. Remove all running containers
```bash
docker rm $(docker ps -aq)
```
18. View logs of container
```bash
docker logs container-name/container-id
```
19. View container ports
```bash
docker port container-name/container-id
```
20. Inspect container details
```bash
docker inspect container-name/container-id
```
21. Create/run a container
```bash
docker run image-name
```

22. List networks
```bash
docker network ls
```
23. Inspect network
```bash
docker network inspect network-id/network-name
```
24. Create network
```bash
docker network create network-name
```
25. Delete network
```bash
docker network rm network-id/network-name
```
