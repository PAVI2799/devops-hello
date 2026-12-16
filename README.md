# DevOps CI/CD Project – AWS Two-Server Deployment

## Project Overview

This project demonstrates an end-to-end CI/CD workflow using Jenkins, Docker, Docker Hub, GitHub, and AWS EC2.

A static website built with HTML and Nginx is packaged into a Docker image. Jenkins builds the image, pushes it to Docker Hub, and deploys it to a separate AWS EC2 application server through SSH.

## Architecture

```text
       Developer
           |
           v
     GitHub Repository
           |
           v
   Jenkins Server (EC2)
           |
      Docker Build
           |
           v
       Docker Hub
           |
      Docker Pull
           |
           v
 Application Server (EC2)
           |
           v
      Nginx Website
       (HTTP : 80)
```

## Technologies Used

- AWS EC2 – Cloud infrastructure
- Amazon Linux 2023 – Server operating system
- Jenkins – CI/CD automation
- Docker – Containerization
- Docker Hub – Container image registry
- Git & GitHub – Version control and source code management
- Linux – Server administration
- SSH – Secure remote deployment
- Nginx – Web server
- HTML – Website development

## Project Workflow

1. Source code is stored in GitHub.
2. Jenkins retrieves the latest code from the GitHub repository.
3. Jenkins builds a Docker image using the Dockerfile.
4. The Docker image is tagged and pushed to Docker Hub.
5. Jenkins connects to the application server through SSH.
6. The application server pulls the latest image from Docker Hub.
7. The old website container is replaced with the updated container.
8. The website is accessible through the application server's public HTTP endpoint.

**Note:** The Jenkins job was triggered manually using Build Now. A GitHub webhook for automatic push-triggered builds has not been configured.
## Project Screenshots

### 1. AWS EC2 – Two Server Architecture
![AWS EC2 Instances](screenshots/aws-two-servers.png)

### 2. Jenkins – Successful Build
![Jenkins Successful Build](screenshots/jenkins-build.png)

### 3. Docker Hub – Image Repository
![Docker Hub Image](screenshots/dockerhub-image.png)

### 4. Application Server – Running Container
![Application Server Container](screenshots/app-server-container.png)

### 5. Live Website – AWS Deployment
![Live Website](screenshots/live-server.png)

### 6. Jenkins – Successful Deployment
![Jenkins Deployment Success](screenshots/jenkins-deployment.png)


## Two-Server Architecture

### Server 1 – Jenkins Server
- Hosted on AWS EC2.
- Runs Jenkins, Java, Git, and Docker.
- Builds and pushes Docker images.
- Initiates remote deployment through SSH.

### Server 2 – Application Server
- Hosted on a separate AWS EC2 instance.
- Runs Docker containers.
- Pulls images from Docker Hub.
- Hosts the Nginx website on port 80.

## Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY login.html /usr/share/nginx/html/login.html
```

## Useful Docker Commands

```bash
# Build Docker image
docker build -t devops-hello:v3 .

# Tag image
docker tag devops-hello:v3 pavishalini/devops-hello:v3

# Push image
docker push pavishalini/devops-hello:v3

# Pull image on application server
docker pull pavishalini/devops-hello:v3

# Run website container
docker run -d --name my-website -p 80:80 --restart unless-stopped pavishalini/devops-hello:v3

# Check running containers
docker ps
```

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Docker CLI unavailable in Jenkins | Installed Docker CLI in the Jenkins environment |
| Jenkins permission issue | Added Jenkins user to the Docker group |
| Docker image architecture mismatch | Built a multi-platform image for ARM64 and AMD64 |
| Jenkins agent went offline | Adjusted disk and temporary-space monitoring thresholds |
| Remote deployment access | Configured SSH authentication between servers |
| Git push rejected | Used Git pull with rebase before pushing again |

## Project Outcome

Successfully implemented and tested a two-server AWS CI/CD deployment.

A website code change was pushed to GitHub, Jenkins built and pushed the updated Docker image, and the application server was updated through the deployment process. The updated website was verified in the browser.

## Future Improvements

- Configure GitHub webhooks for automatic build triggers.
- Implement Jenkins Pipeline using a Jenkinsfile.
- Add automated testing.
- Use HTTPS with a domain and SSL certificate.
- Improve secrets management and SSH host-key verification.
- Add monitoring and logging.

## Repository

GitHub: https://github.com/PAVI2799/devops-hello

Docker Hub: https://hub.docker.com/r/pavishalini/devops-hello

## Important Note

The AWS EC2 instances used for this demonstration have been terminated after testing to avoid ongoing infrastructure costs. The deployment environment can be recreated when needed.

The login page is a frontend-only demonstration and does not implement backend authentication.
