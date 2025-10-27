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


3. **Deploy the application**
kubectl apply -f Deployment.yaml


4. **Expose the deployment**
kubectl apply -f service.yaml


5. **Verify pods and services**
kubectl get pods
kubectl get services


6. **Scale the deployment**
kubectl scale deployment/nginx-deployment --replicas=4


7. **Troubleshooting**
kubectl describe pod <pod-name>
kubectl logs <pod-name>



## Files Included

- `Deployment.yaml`: Kubernetes deployment manifest
- `service.yaml`: Kubernetes service manifest

- 

<img width="1920" height="1080" alt="Screenshot 1 docker ps" src="https://github.com/user-attachments/assets/e794c37c-856a-4159-b0ea-a6c369673f94" />

<img width="1920" height="1080" alt="Screenshot 2 minikube status" src="https://github.com/user-attachments/assets/1abe2b9e-cdd2-420a-94a9-e07f4fbdff1b" />

<img width="1920" height="1080" alt="Screenshot 3 Deployment" src="https://github.com/user-attachments/assets/2c287265-9546-474d-8306-0fb761401ea1" />

<img width="1920" height="1080" alt="Screenshot 4 kubectl pods" src="https://github.com/user-atta
chments/assets/73696155-fe74-4382-a399-cd668de8af0e" />

<img width="1920" height="1080" alt="Screenshot 5 kubectl scale" src="https://github.com/user-attachments/assets/361feac1-1365-4e2f-93ec-0a95c294da03" />

<img width="1920" height="1080" alt="Screenshot 6 kubectl logs" src="https://github.com/user-attachments/assets/0e486a29-ccc8-43d2-afde-b7570a30f98d" />
