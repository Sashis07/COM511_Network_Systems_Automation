[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 8- Kubernetes Practical

## Topics covered
The main topics covered during this session were:

Introduction to Kubernetes and container orchestration.

Kubernetes architecture, including the Control Plane and Worker Nodes.

Kubernetes objects, including Pods, Deployments, Services and ReplicaSets.

Kubernetes networking and service discovery.

Deploying applications using YAML configuration files.

Scaling applications manually and automatically.

Monitoring CPU and memory utilisation using Metrics Server.

Managing multiple Kubernetes resources using Kustomize.

Understanding ConfigMaps and Secrets.

Comparing Docker Compose with Kubernetes.

Kubernetes Architecture

Kubernetes consists of two main parts:

Control Plane

API Server: Receives and processes Kubernetes requests.

etcd: Stores Kubernetes cluster information.

Scheduler: Decides which Worker Node should run a Pod.

Controller Manager: Maintains the desired state of the cluster.

Worker Node

Kubelet: Communicates with the Control Plane and manages Pods.

Container Runtime: Runs containers.

Kube-proxy: Supports networking and Service communication.

Important Kubernetes Concepts

Component

Description

Pod

Smallest deployable Kubernetes unit containing one or more containers.

Deployment

Manages Pods and supports updates and scaling.

ReplicaSet

Ensures the required number of Pod replicas are running.

Service

Provides stable network access to a group of Pods.

Namespace

Provides logical separation of Kubernetes resources.

ConfigMap

Stores application configuration separately from container images.

Secret

Stores sensitive information such as passwords and API keys.

HPA

Automatically adjusts the number of Pod replicas based on resource utilisation.



## Personal Notes and research following this session
Kubernetes vs Docker Compose

Docker Compose and Kubernetes both help manage containerised applications, but they are designed for different purposes.

Docker Compose

Kubernetes

Manages multiple containers using a Compose YAML file.

Manages containerised applications across a cluster.

Commonly used for local development and testing.

Used for application orchestration and deployment.

Supports services and container networking.

Supports Services, Deployments and cluster networking.

Scaling is generally managed manually.

Supports manual and automatic scaling.

Does not provide Kubernetes-style self-healing controllers.

Replaces failed Pods to maintain the desired state.

Declarative Configuration

Kubernetes uses YAML files to define the desired state of an application.

For example, a Deployment can specify how many replicas should run. Kubernetes continuously checks the actual state against the desired state and takes action when they differ.

Metrics Server

Metrics Server collects resource usage information from Kubernetes nodes and Pods.

It provides CPU and memory metrics that can be used by tools such as the Horizontal Pod Autoscaler.

ConfigMaps and Secrets

ConfigMaps allow application configuration to be stored separately from the container image.

Secrets are intended for sensitive information, including passwords and API keys. Base64 encoding is not encryption, so real credentials must be protected and should never be committed to a public GitHub repository.



## Exercises and results
Exercise 8.1 – Introduction to Kubernetes

Environment: Docker Desktop with Kubernetes enabled.

The Kubernetes cluster was configured using the kubeadm option.

Cluster information:

Kubernetes version: v1.36.1

Cluster node: docker-desktop

Number of nodes: 1

Node status: Ready

I first checked the Kubernetes client version:

kubectl version --client

I then checked the cluster nodes:

kubectl get nodes

The Docker Desktop node was displayed with a Ready status.

Creating an Nginx Deployment

I created an Nginx Deployment:

kubectl create deployment my-nginx --image=nginx

I checked the Deployment and Pods:

kubectl get deployments
kubectl get pods

The Nginx Pod was successfully created and reached Running status.

Creating a Kubernetes Service

I exposed the Deployment using a NodePort Service:

kubectl expose deployment my-nginx --type=NodePort --port=80

I checked the Service:

kubectl get services

The Service was assigned NodePort 32617.

I opened the following address in my browser:

http://localhost:32617

The Nginx Welcome page appeared successfully.

Scaling the Deployment

I increased the number of replicas to three:

kubectl scale deployment my-nginx --replicas=3

I checked the Pods:

kubectl get pods

Three Nginx Pods were successfully running.

Testing ReplicaSets

I checked the ReplicaSet:

kubectl get replicasets

The ReplicaSet showed three desired, three current and three ready replicas.

I also inspected the Deployment:

kubectl describe deployment my-nginx

This confirmed that the Deployment had three available replicas.

Testing Kubernetes Self-Healing

To test Kubernetes self-healing, I deleted one of the running Pods:

kubectl delete pod my-nginx-fcf89c94f-cssft

Kubernetes automatically created a replacement Pod.

I checked the result:

kubectl get pods

The Deployment returned to three running Pods. This demonstrated how Kubernetes maintains the desired state using Deployments and ReplicaSets.

Metrics Server Configuration and Troubleshooting

I also investigated Metrics Server because CPU and memory metrics are required for resource monitoring and Horizontal Pod Autoscaling.

Initially, Metrics Server was running but not ready. Its logs showed a TLS certificate verification error when communicating with the Docker Desktop kubelet.

The error was related to the kubelet certificate not containing the required IP Subject Alternative Name.

For this local learning environment, I added the following argument to the Metrics Server Deployment:

- --kubelet-insecure-tls

I updated the Deployment using:

kubectl edit deployment metrics-server -n kube-system

I then checked the rollout:

kubectl rollout status deployment/metrics-server -n kube-system

The rollout completed successfully.

I verified that the Metrics Server Pod was ready:

kubectl get pods -n kube-system | Select-String metrics

The result showed:

metrics-server   1/1 Running

Finally, I tested node metrics:

kubectl top nodes

CPU and memory usage were displayed successfully.

Note: The insecure TLS argument is a workaround for this local learning environment and should not be used as a production security configuration.

Exercise 8.2 – Deploying a More Complete Kubernetes Application

For this exercise, I worked with the provided kubernetes-example1 project.

The project contained:

Dockerfile

Node.js application

Kubernetes Namespace YAML

ConfigMap YAML

Deployment YAML

Service YAML

HPA YAML

Ingress YAML

Kustomization YAML

Secret example YAML

Step 1: Building the Docker Image

I built the Node.js application image:

docker build -t k8s-demo-app:latest .

The image built successfully.

Step 2: Testing the Application Locally

I tested the application using Docker.

An existing container was already running and healthy, using host port 3001.

I accessed:

http://localhost:3001

The K8s Demo App page appeared successfully and displayed its application version, hostname, Linux platform and Node.js version.

Step 3: Creating the Namespace

I created the Kubernetes namespace:

kubectl apply -f k8s/namespace.yaml

Result:

namespace/k8s-demo created

Step 4: Creating the ConfigMap

I applied the ConfigMap:

kubectl apply -f k8s/configmap.yaml

Result:

configmap/app-config created

Step 5: Creating the Deployment

I deployed the Node.js application:

kubectl apply -f k8s/deployment.yaml

Result:

deployment.apps/k8s-demo-app created

Step 6: Checking the Pods

I checked the application Pods:

kubectl get pods -n k8s-demo -o wide

Three Pods were created successfully.

All three showed:

READY: 1/1

STATUS: Running

RESTARTS: 0

Step 7: Creating the Service

I created the Kubernetes Service:

kubectl apply -f k8s/service.yaml

Result:

service/k8s-demo-service created

I checked the Service:

kubectl get svc -n k8s-demo

The Service showed:

Type: LoadBalancer

Cluster IP: 10.96.180.128

External IP: localhost

Port: 80

NodePort: 32127

Step 8: Testing the Application Through Kubernetes

I opened:

http://localhost

The K8s Demo App appeared successfully.

The page displayed a Kubernetes Pod hostname, confirming that the application was accessible through the Kubernetes Service.

Step 9: Testing ReplicaSets and Scaling

I checked the ReplicaSet:

kubectl get replicasets -n k8s-demo

Initially, it showed three desired, three current and three ready replicas.

I then scaled the Deployment to five replicas:

kubectl scale deployment k8s-demo-app -n k8s-demo --replicas=5

I verified the result:

kubectl get pods -n k8s-demo

Five Pods were running successfully, all with READY 1/1 and zero restarts.

This demonstrated manual scaling in Kubernetes.

Step 10: Configuring Horizontal Pod Autoscaling

I inspected the provided hpa.yaml file.

The configuration specified:

Minimum replicas: 2

Maximum replicas: 10

CPU utilisation target: 70%

Memory utilisation target: 80%

Scale-down stabilisation: 300 seconds

I applied the HPA:

kubectl apply -f k8s/hpa.yaml

Result:

horizontalpodautoscaler.autoscaling/k8s-demo-hpa created

I checked the HPA:

kubectl get hpa -n k8s-demo

Initially, the metrics appeared as unknown while the metrics were being collected.

I then checked the Pod metrics:

kubectl top pods -n k8s-demo

CPU and memory usage were successfully displayed for all five Pods.

I inspected the HPA:

kubectl describe hpa k8s-demo-hpa -n k8s-demo

The HPA conditions confirmed:

AbleToScale: True

ScalingActive: True

ValidMetricFound

ScalingLimited: False

The final HPA output showed:

CPU: 2% / 70%
Memory: 13% / 80%
Minimum Pods: 2
Maximum Pods: 10
Replicas: 5

This confirmed that the Horizontal Pod Autoscaler was active and able to calculate replica requirements. A high-load automatic scale-up demonstration was not performed.

Step 11: Inspecting Ingress

I inspected the provided Ingress configuration:

Get-Content .\k8s\ingress.yaml

The file defined HTTP routing using the NGINX Ingress Controller and the hostname k8s-demo.local.

I checked whether an Ingress Controller was installed:

kubectl get pods -A | Select-String ingress

No Ingress Controller Pods were found. Therefore, the Ingress configuration was inspected but not deployed.

The application continued to work through the LoadBalancer Service.

Step 12: Understanding Kustomize

I inspected the Kustomization file and generated the combined Kubernetes configuration:

kubectl kustomize k8s/

Kustomize successfully generated the Namespace, ConfigMap, Service and Deployment resources.

A warning indicated that commonLabels is deprecated and that labels is recommended instead. The configuration still generated successfully.

Step 13: Understanding Kubernetes Secrets

I inspected:

Get-Content .\k8s\secret.yaml.example

The example demonstrated how Kubernetes Secrets can store sensitive information using stringData or Base64-encoded data.

I learned that Base64 encoding is not encryption and that real credentials should never be committed to GitHub.

Final Resource Verification

I checked all resources in the application namespace:

kubectl get all -n k8s-demo

The final result confirmed:

Five application Pods Running.

Deployment 5/5 Ready.

ReplicaSet 5/5 Ready.

LoadBalancer Service active.

HPA active with CPU and memory metrics available.



## Summary of learning
I learned how Kubernetes manages containerised applications using Pods, Deployments, ReplicaSets and Services.

I also learned how to create and apply YAML configuration files to deploy applications into a Kubernetes namespace.

One of the most useful practical activities was scaling the Node.js application from three to five replicas. I observed how Kubernetes created additional Pods and maintained the desired number of replicas.

I also learned about Kubernetes self-healing by deleting an Nginx Pod and observing Kubernetes automatically create a replacement.

Another important part of the session was troubleshooting Metrics Server. I investigated the TLS certificate error, updated the Metrics Server configuration and successfully restored CPU and memory monitoring.

Finally, I configured a Horizontal Pod Autoscaler and confirmed that it could calculate replica requirements using CPU and memory metrics.

Overall, this session improved my understanding of container orchestration, application deployment, networking, resource monitoring and scaling.