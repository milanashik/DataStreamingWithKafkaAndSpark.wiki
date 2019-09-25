Date: 23 Sept - 27 Sept,2019
# Project backlog
## S2.2 Kubernetes: Study and Installation

### Kubernetes Introduction
Kubernetes is a portable, extensible, open-source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation. Kubernetes provides you with a framework to run distributed systems resiliently. It takes care of your scaling requirements, failover, deployment patterns, and more. [1]

### Installation
After installation of docker, we have to install minikube. We follow the instructions from here.

https://kubernetes.io/docs/tasks/tools/install-minikube/

Install kubectl

https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-with-homebrew-on-macos

Install a Hypervisor

https://www.virtualbox.org/wiki/Downloads

Install minikube

https://kubernetes.io/docs/tasks/tools/install-minikube/#install-minikube

![minikube](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/7.png)

### Minikube & Docker Container Images
Make sure you have installed:

1. Docker: run docker command like `docker images` to verify

2. minikube

3. kubectl command-line tool

Start the Minikube cluster using hyperkit:
`minikube start — vm-driver=hyperkit`

Check status
```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ minikube status
host: Running
kubelet: Running
apiserver: Running
kubectl: Correctly Configured: pointing to minikube-vm at 192.168.99.100
```

### Suggestions:


Like Portainer, we can use Web UI (Dashboard) for Kubernetes. 

https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

To deploy it, run the following command:

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta4/aio/deploy/recommended.yaml`

To start dashboard:
`minikube dashboard`

![minikube](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/9.png)

Alternatively, we can also install Octant for Kubernetes.

Octant is a tool for developers to understand how applications run on a Kubernetes cluster. It aims to be part of the developer's toolkit for gaining insight and approaching complexity found in Kubernetes. Octant offers a combination of introspective tooling, cluster navigation, and object management along with a plugin system to further extend its capabilities.

https://github.com/vmware/octant

Installation:

https://github.com/vmware/octant#homebrew

Start running Octant:
`$ octant`
![minikube](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/8.png)

### References
[1] https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/