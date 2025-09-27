# Blue-Green Deployment with Minikube

A demonstration of **Blue-Green deployment strategy** for a Node.js application using Kubernetes on Minikube. This setup allows seamless traffic switching between two application versions with zero downtime.

## 🏗️ Architecture

Blue-Green deployment maintains two identical production environments:

- **Blue Environment**: Currently live version serving user traffic
- **Green Environment**: New version ready for deployment
- **Load Balancer**: Routes traffic between Blue and Green environments

## 📁 Project Structure

```
blue-green-deployment/
├── blue/                    # Blue version of the application
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── green/                   # Green version of the application
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── k8s/                     # Kubernetes manifests
│   ├── blue-deployment.yaml
│   ├── green-deployment.yaml
│   └── service.yaml
└── README.md
```

## 🔧 Prerequisites

Before starting, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v14 or higher)
- [Docker](https://www.docker.com/get-started)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## 🚀 Quick Start

### 1. Initialize Minikube

```bash
# Start Minikube cluster
minikube start

# Configure Docker to use Minikube's Docker daemon
eval $(minikube docker-env)
```

### 2. Build Application Images

```bash
# Build Blue version
cd blue
docker build -t blue-app:v1 .

# Build Green version
cd ../green
docker build -t green-app:v1 .

# Return to project root
cd ..
```

### 3. Deploy to Kubernetes

```bash
# Deploy both Blue and Green versions
kubectl apply -f k8s/blue-deployment.yaml
kubectl apply -f k8s/green-deployment.yaml

# Create the service (initially points to Blue)
kubectl apply -f k8s/service.yaml
```

## 🔍 Verification

### Check Deployment Status

```bash
# View all pods
kubectl get pods -o wide

# Check service details
kubectl get svc myapp-service

# View deployment status
kubectl get deployments
```

### Access the Application

```bash
# Get service URL
minikube service myapp-service --url

# Alternative: Port forward
kubectl port-forward service/myapp-service 8080:80
```

Visit the provided URL in your browser to see the active version.

## 🔄 Traffic Switching

### Method 1: Using kubectl patch (Recommended)

```bash
# Switch traffic to Green version
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"green"}}}'

# Switch traffic back to Blue version
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"blue"}}}'
```

### Method 2: Using kubectl edit

```bash
# Open service configuration in editor
kubectl edit service myapp-service
```

Modify the `selector.version` field:

```yaml
spec:
  selector:
    app: myapp
    version: green # Change to 'blue' or 'green'
```

## 📊 Monitoring

### Real-time Monitoring Commands

```bash
# Watch pod status
kubectl get pods -w

# Monitor service endpoints
kubectl get endpoints myapp-service

# View application logs
kubectl logs -l app=myapp,version=blue
kubectl logs -l app=myapp,version=green
```

## 🛠️ Troubleshooting

### Common Issues

**Pods not starting:**

```bash
# Check pod details
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>
```

**Images not found:**

```bash
# Ensure you're using Minikube's Docker daemon
eval $(minikube docker-env)

# Verify images exist
docker images | grep -E "(blue-app|green-app)"
```

**Service not accessible:**

```bash
# Check service configuration
kubectl describe service myapp-service

# Verify Minikube status
minikube status
```

## 🧹 Cleanup

```bash
# Delete deployments
kubectl delete deployment blue-deployment green-deployment

# Delete service
kubectl delete service myapp-service

# Stop Minikube (optional)
minikube stop

# Delete Minikube cluster (optional)
minikube delete
```

## ✨ Key Features

- **Zero Downtime**: Switch between versions instantly
- **Easy Rollback**: Immediate rollback to previous version if issues arise
- **Local Development**: Complete setup using Minikube
- **Version Control**: Maintain two separate application versions
- **Production Ready**: Scalable architecture suitable for production environments

## 🔧 Configuration Notes

- **Image Pull Policy**: Set to `Never` in deployment manifests to use local images
- **Resource Limits**: Configure appropriate CPU and memory limits for production
- **Health Checks**: Implement readiness and liveness probes
- **Environment Variables**: Use ConfigMaps and Secrets for configuration management

## 📚 Additional Resources

- [Kubernetes Blue-Green Deployments](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#blue-green-deployments)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

⭐ **Star this repository if it helped you learn Blue-Green deployments!**
