# What is Amazon EKS?

Amazon Elastic Kubernetes Service is a managed Kubernetes service provided by AWS.

AWS manages the Kubernetes control plane, while we manage the worker nodes, workloads, Kubernetes configurations, and application lifecycle.

``` md-render
---
Control plane vs worker nodes
---
Control plane  | Worker nodes
------------- | -------------
Manages the Kubernetes cluster  | Run application workloads
Hosts API Server | Host Pods
Runs Scheduler  | Run kubelet
Runs Controller Manager  | Run container runtime
Manages cluster state through etcd  | Communicate with the control plane
```

"Amazon EKS manages the Kubernetes control plane, including the API server and etcd. Worker nodes are responsible for running application containers. The control plane makes scheduling and orchestration decisions, while kubelet on each worker node ensures that the assigned Pods are running."

# Important control-plane components
- API Server: Entry point for Kubernetes API requests.
- etcd: Stores Kubernetes cluster state and configuration.
- Scheduler: Selects an appropriate worker node for an unscheduled Pod.
- Controller Manager: Runs controllers that reconcile actual state with desired state.

Remember: In EKS, AWS operates the control-plane infrastructure. You interact with it through the Kubernetes API.

## What happens when we execute kubectl apply?

```bash
kubectl apply -f k8s/manifests/pod.yaml
```

1. Local WSL machine -> kubectl reads the YAML manifest from the local filesystem.

2. Kubeconfig -> kubectl checks the current context and determines which Kubernetes cluster to contact.

3. EKS API Server -> Sends the Kubernetes API request over HTTPS.

4. etcd -> The control plane records the desired cluster state.

5. Scheduler -> Selects an eligible worker node if the Pod has not already been scheduled.

6. Kubelet -> The kubelet on the selected worker node receives the Pod assignment.

7. Container runtime -> Pulls the container image if needed and starts the container.

8. Status reporting ->The kubelet reports Pod status back to the API Server.

## Important interview question: Where does kubectl execute its work?
## Answer:
"kubectl executes on my local machine, but it does not directly create containers on that machine when my current context points to EKS. It communicates with the EKS API Server. The Kubernetes control plane schedules the Pod onto an eligible worker node, and the kubelet on that node instructs the container runtime to start it."

```bash
## Important commands

# Current Kubernetes context
kubectl config current-context

# List all configured contexts
kubectl config get-contexts

# View cluster information
kubectl cluster-info

# Apply manifest
kubectl apply -f k8s/manifests/pod.yaml

# Check Pods
kubectl get pods -o wide

# Check worker nodes
kubectl get nodes -o wide
```

## Key Distinction :- 
Applying a standalone Pod manifest does not change an existing Deployment. They are separate Kubernetes resources.

## Kubernetes workloads: Pod, Deployment and Service

# Pod
A Pod is the smallest deployable unit in Kubernetes. It can contain one or more closely related containers that share networking and storage resources.

# Deployment
A Deployment manages ReplicaSets and maintains the desired number of Pod replicas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-web-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: go-web-app
  template:
    metadata:
      labels:
        app: go-web-app
    spec:
      containers:
        - name: go-web-app
          image: ashutoshchauhan99/go-web-app:v1
          ports:
            - containerPort: 8080
```

If a Pod crashes or gets deleted, the Deployment's ReplicaSet helps create a replacement to maintain the desired replica count.

# Service
A Kubernetes Service provides a stable network endpoint to access a group of Pods selected by labels.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-web-app
spec:
  type: NodePort
  selector:
    app: go-web-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 31495
```

``` md-render
---
Understand these three ports:
---
Port  | Meaning  |  Our Configuration
------------- | -------------
port  | Service port | 80
targetPort | Application container port | 8080
nodePOrt  | Port exposed on worker nodes | 31495
```

## Interview question:What is the difference between ClusterIP, NodePort and LoadBalancer?

``` md-render
---
ClusterIP, NodePort and LoadBalancer
---
Service type  | Purpose  
------------- | -------------
ClusterIP  | Internal cluster communication
NodePort | Exposes a port on each node's IP 
LoadBalancer  | Requests an external load balancer through supported infrastructure integration 
```

Our application uses NodePort, not LoadBalancer.(go-web-app)
Important: A NodePort Service does not automatically provision an AWS Load Balancer.

## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```



## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```


## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```


## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```

## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```

## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```

## What happens when we execute kubectl apply?

To run the server, execute the following command:

```bash
go run main.go
```
