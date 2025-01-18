# Azure Deployment

This document provides step-by-step instructions for deploying the application to Azure.

## Prerequisites

Before you begin, ensure you have the following:

- An Azure account
- Azure CLI installed and configured
- Docker installed

## Step 1: Build the Docker Image

First, build the Docker image for the application.

```sh
docker build -t myapp:latest .
```

## Step 2: Push the Docker Image to Azure Container Registry (ACR)

Create a repository in Azure ACR and push the Docker image to it.

1. Create a resource group:

```sh
az group create --name myResourceGroup --location <your-location>
```

2. Create a container registry:

```sh
az acr create --resource-group myResourceGroup --name myContainerRegistry --sku Basic
```

3. Authenticate Docker to the Azure ACR registry:

```sh
az acr login --name myContainerRegistry
```

4. Tag the Docker image:

```sh
docker tag myapp:latest mycontainerregistry.azurecr.io/myapp:latest
```

5. Push the Docker image:

```sh
docker push mycontainerregistry.azurecr.io/myapp:latest
```

## Step 3: Deploy the Application to Azure Kubernetes Service (AKS)

Create a Kubernetes cluster and deploy the application to AKS.

1. Create a Kubernetes cluster:

```sh
az aks create --resource-group myResourceGroup --name myAKSCluster --node-count 1 --enable-addons monitoring --generate-ssh-keys
```

2. Get the credentials for the Kubernetes cluster:

```sh
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
```

3. Create a deployment YAML file (deployment.yaml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: mycontainerregistry.azurecr.io/myapp:latest
        ports:
        - containerPort: 80
```

4. Apply the deployment:

```sh
kubectl apply -f deployment.yaml
```

5. Expose the deployment as a service:

```sh
kubectl expose deployment myapp --type=LoadBalancer --name=myapp-service
```

## Step 4: Verify the Deployment

Verify that the application is running by checking the AKS service and accessing the application URL.

1. Check the AKS service status:

```sh
kubectl get services myapp-service
```

2. Access the application URL:

Retrieve the external IP address of the service and access the application in your web browser.

## Conclusion

You have successfully deployed the application to Azure using Azure Kubernetes Service (AKS) and Docker.