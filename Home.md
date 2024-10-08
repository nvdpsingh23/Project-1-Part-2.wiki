```markdown
# Docker Guide

Docker is an open-source platform that automates application deployment using containerization. It packages applications and their dependencies into containers, ensuring consistency across different environments.

## Installation

### Windows & macOS

1. Download Docker Desktop from the [Docker website](https://www.docker.com/products/docker-desktop).
2. Run the installer and follow the instructions.

### Linux

1. Update package database:
   ```bash
   sudo apt-get update
   ```

2. Install necessary packages:
   ```bash
   sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
   ```

3. Add the Docker GPG key and repository:
   ```bash
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   ```

4. Install Docker:
   ```bash
   sudo apt-get update
   sudo apt-get install docker-ce
   ```

## Basic Commands

- **Check Installation:**
   ```bash
   docker --version
   ```

- **Run a Container:**
   ```bash
   docker run hello-world
   ```

- **List Containers:**
   ```bash
   docker ps -a
   ```

- **Stop a Container:**
   ```bash
   docker stop <container_id>
   ```

- **Remove a Container:**
   ```bash
   docker rm <container_id>
   ```

## Deployment with Docker Compose

### Create a `docker-compose.yml`

Example:
```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

### Commands

- **Start Application:**
   ```bash
   docker-compose up
   ```

- **Stop Application:**
   ```bash
   docker-compose down
   ```

## Screenshots

<img width="1441" alt="Screenshot 2024-10-08 at 2 48 48 AM" src="https://github.com/user-attachments/assets/c2169be1-b347-4eeb-ad2c-d67bdcd8580a">
<img width="1441" alt="Screenshot 2024-10-08 at 2 48 56 AM" src="https://github.com/user-attachments/assets/edc01bff-3870-4f62-8652-d651186961fe">
<img width="1441" alt="Screenshot 2024-10-08 at 2 49 03 AM" src="https://github.com/user-attachments/assets/40f5f564-20f1-4a7e-aa97-41525078f2e8">


## YouTube Resources

- [Youtube Video - Group 10](https://youtu.be/7rfZ0aqj0xE)

## How to create Docker Image
[How to Create Docker Image.pdf](https://github.com/user-attachments/files/17290991/How.to.Create.Docker.Image.pdf)

## Special Issues
- [Special Issue 1.pdf](https://github.com/user-attachments/files/17290998/Special.Issue.1.pdf)

- [Special Issue 2.pdf](https://github.com/user-attachments/files/17291026/Special.Issue.2.pdf)


## Website Link
[Home Page](http://52.6.178.247:4000/home)

## Docker Link
[Docker](https://hub.docker.com/layers/jathinkalyanam/project-1/latest/images/sha256-027abdd4e3dc1212a329e66ebe66f2e29adf198276a52a3219c41ad90e8b9d98?context=repo)
