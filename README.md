# Kubernetes CI/CD Project

A DevOps project that automatically builds and deploys a website using Jenkins, Docker and Kubernetes.

## Technologies Used
- HTML, CSS, JavaScript
- Docker
- Jenkins
- Kubernetes
- GitHub
- Docker Hub

## Project Flow
```text
GitHub → Jenkins → Docker Hub → Kubernetes
```

## Project Files
- `index.html` - Website structure
- `style.css` - Website design
- `script.js` - Website interaction
- `Dockerfile` - Builds the Docker image
- `Jenkinsfile` - CI/CD pipeline
- `deployment.yaml` - Kubernetes deployment
- `service.yaml` - Exposes the website

## Run Locally
```bash
docker build -t kube-cicd .
docker run -d -p 8080:80 kube-cicd
```
Open: http://localhost:8080

## Deploy on Kubernetes
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get service
```

## Author
**Sivasankari**  
Aspiring DevOps Engineer