# devops-project
# Web app on AWS with Docker and Kubernetes

A small Python (Flask) web app that shows which container served the request.
This is a learning project, currently in progress.

## Tools
Linux, Networking, Git/GitHub, AWS EC2, Docker, Kubernetes (k3s)

## Plan
1. Push the code to GitHub
2. Create an Ubuntu server on AWS
3. Build the Docker image and push it to Docker Hub
4. Run 3 copies with Kubernetes
5. Open the app in a browser and test self-healing

## Files
- `app.py` - the web app
- `Dockerfile` - how to package it
- `k8s.yaml` - how Kubernetes runs it
