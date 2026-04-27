# simple-jenkins

Simple website deployment with Jenkins CI/CD to Kubernetes.

## Files

- `index.html`: demo web page
- `Dockerfile`: builds nginx image with the web page
- `k8s/deployment.yaml`: Kubernetes Deployment
- `k8s/service.yaml`: Kubernetes Service (LoadBalancer)
- `Jenkinsfile`: build, push, and deploy pipeline

## Prerequisites

- Jenkins agent has `docker` and `kubectl`
- Docker Hub account
- Kubernetes cluster access

## Jenkins Credentials

Create these credentials in Jenkins:

1. `dockerhub-creds` (Username with password)
2. `kubeconfig` (Secret file containing kubeconfig)

## Configure image repository

Update image repository in these files:

- `Jenkinsfile` -> `REGISTRY = "docker.io/your-dockerhub-username"`
- `k8s/deployment.yaml` -> `image: your-dockerhub-username/hello-jenkins:latest`

## Pipeline flow

1. Checkout source
2. Build Docker image
3. Push image to Docker Hub (build tag and latest)
4. Apply Kubernetes manifests
5. Update deployment image and wait for rollout
