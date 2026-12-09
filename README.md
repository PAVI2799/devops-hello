# DevOps Hello – Automated CI/CD Project

## Project Overview
This project demonstrates a simple website deployment using Docker, Jenkins, GitHub and Docker Hub.

## Technologies Used
- Git and GitHub
- Linux
- Docker
- Docker Hub
- Jenkins
- AWS EC2 (two-server architecture – implementation in progress)

## Application
A simple HTML website with:
- Home page (`index.html`)
- Login page (`login.html`)

## CI/CD Workflow
1. Source code is stored in GitHub.
2. Jenkins checks out the source code.
3. Jenkins builds a Docker image.
4. Jenkins pushes the image to Docker Hub.
5. The deployment server pulls the updated image.
6. The old container is replaced with the new container.

## Docker Hub
https://hub.docker.com/r/pavishalini/devops-hello

## GitHub Repository
https://github.com/PAVI2799/devops-hello

## Project Status
- Local Jenkins and Docker CI/CD: Completed.
- AWS two-server deployment: In progress.
