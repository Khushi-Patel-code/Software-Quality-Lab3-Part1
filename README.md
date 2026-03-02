# Binary Calculator Webapp - GKE Deployment

This project involves containerizing a Maven-based Binary Calculator and deploying it using Google Kubernetes Engine (GKE) as part of Lab 3 Part 1.

## Project Structure
* `Binary.java`: Core logic for binary operations (Add, OR, AND, Multiply).
* `BinaryController.java`: Spring Boot controller handling web requests.
* `binary-deploy.yaml`: Kubernetes Deployment configuration.
* `binary-service.yaml`: Kubernetes Service configuration (LoadBalancer).

## Deployment Instructions

### 1. Build the Application
```
cd ~/SOFE3980U-Lab3-Part1/BinaryCalculatorWebapp
mvn clean package
```

### 2. Containerize with Docker
```
docker build -t <your-repo-path>/binarycalculator .
docker push <your-repo-path>/binarycalculator
```

### 3. Deploy to GKE using YAML
```
kubectl apply -f binary-deploy.yaml
kubectl apply -f binary-service.yaml
```

### 4. Access the Application

```
kubectl get service binarycalculator-service
```

Access the app at `http://<EXTERNAL-IP>:8080/`


## Operations Supported
- Addition (+)
- Bitwise AND (&)
- Bitwise OR (|)
- Multiplication (*)