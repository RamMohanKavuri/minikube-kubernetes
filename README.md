# Minikube Kubernetes Cluster Project

## Objective

Deploy and manage a sample application on a local Kubernetes cluster using Minikube. Demonstrates basic Kubernetes concepts including deployments, services, scaling, and troubleshooting.

## Tools Used

- Minikube
- kubectl
- Docker

## Steps to Reproduce

1. **Install Minikube and kubectl**
2. **Start the Minikube cluster**
minikube start

text
3. **Deploy the application**
kubectl apply -f Deployment.yaml

text
4. **Expose the deployment**
kubectl apply -f service.yaml

text
5. **Verify pods and services**
kubectl get pods
kubectl get services

text
6. **Scale the deployment**
kubectl scale deployment/nginx-deployment --replicas=4

text
7. **Troubleshooting**
kubectl describe pod <pod-name>
kubectl logs <pod-name>

text

## Files Included

- `Deployment.yaml`: Kubernetes deployment manifest
- `service.yaml`: Kubernetes service manifest

## References

- DevOps Internship Task Guidelines[file:18]
- Kubernetes official documentation
## Screenshots

#### Minikube Running
![Minikube Status](screenshot1.jpg)

#### Deployment YAML
![Deployment YAML](screenshot2.jpg)

#### Pod and Service Status
![Pods and Services](screenshot3.jpg)

#### Logs and Scaling
![Logs and Scaling](screenshot4.jpg)
