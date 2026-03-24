# Kubernetes

## Minicube

This is a free local alternative.

## Dashboard

* RUN `minikube dashboard --port=63840`

This will open a browser window with a locally hosted dashboard for your cluster. 
You can use this dashboard to view and manage your cluster.

## Deployment

The kubectl create deployment command will create a "deployment" for us. We'll talk more about the 
nuances of "deployments" later. But to put it simply, we only need to provide two things:

* The name of the deployment (this can be anything, it's used to identify the deployment)
* The ID of the Docker image we want to deploy (it would be a full URL if we weren't hosting the image 
* on Docker Hub, which is the default)

`kubectl create deployment synergychat-web --image=docker.io/bootdotdev/synergychat-web:latest`

This command will deploy a container built from this Docker image to your local k8s cluster.

Verify the deployment was successful: `kubectl get deployments`

## Accessing the web page

By default, resources inside of Kubernetes run on a private, isolated network. They're visible to 
other resources within the cluster, but not to the outside world.

In order to access the application from your local network, you'll need to use kubectl to do some port 
forwarding. First, run:

`kubectl get pods`

We'll talk more about pods later, but for now, a pod is an abstraction over a container, and remember, 
a container is just a running instance of an image. To oversimplify, a pod is a running application.

Next, run:

`kubectl port-forward <PODNAME> 8080:8080`

## Delete pods

`kubectl delete <pod name>`

## Logs

`kubectl logs <pod name>`

## Minikube vs. Prod

Minikube is a great tool for learning Kubernetes, but it's not a production-scale Kubernetes cluster. 
The primary difference is that Minikube runs a single-node cluster, whereas production clusters are 
multi-node distributed systems.

Distributed Systems Are Complex
Whenever you're dealing with a system that involves multiple machines talking to each other over a 
network, you're dealing with a distributed system. Distributed systems are inherently complex, and 
Kubernetes is no exception, but that complexity is generally abstracted away from you as a K8s user. 
That's what makes Kubernetes so cool! It does a lot of the hard work for you.

Resources and Nodes
To zoom way out, Kubernetes' job is to run software applications, and applications require resources. 
Resources are things like:

* CPU
* Memory
* Disk space
Kubernetes' job is to manage those resources and allocate them to the applications that are running on it.
* Let's look at an oversimplified example:

3 Nodes (Machines)

Node	RAM
* Node 1	16GB
* Node 2	8GB
* Node 3	8GB

5 Pods (Applications)

App	Required RAM
* App 1	12GB
* App 2	2GB
* App 3	5GB
* App 4	4GB
* App 5	4GB
Kubernetes looks at the resources required by each application and decides which node to run it on. 

In this case, it might do something like this:

Node	Apps	RAM Left Over
* Node 1	App 1 (12GB), App 2 (2GB)	2GB
* Node 2	App 4 (4GB), App 5 (4GB)	0GB
* Node 3	App 3 (5GB)	3GB

What happens if we get a new application that requires 10GB of RAM? The cluster doesn't have enough 
resources to run it! The solution? Easy. Just add another node to the cluster and let Kubernetes figure 
out where to run it.

This Won't Work With Minikube
With Minikube, you only get one node! So once your machine runs out of resources, you're out of luck. 
That's why Minikube is great for learning, but not for production.

There are Kubernetes clusters running in production that have thousands of nodes. That's a lot of 
resources to manage! But that's the beauty of Kubernetes.

If you're interested, you can find some case studies here. I liked this one from Bloomberg that shows 
they run hundreds of clusters with thousands of nodes each.

## Pods

Pods are the smallest deployable units of computing that you can create and manage in Kubernetes.

A Pod is the smallest and simplest unit in the Kubernetes object model that you create or deploy. 
It represents one (or sometimes more) running container(s) in a cluster. In a simple web application, 
you might have one single pod: the web server. As traffic grows, you might deploy that same code to 
multiple pods to handle the increased load. Several pods, one codebase. In a more complex backend 
system, you might have several pods for the web server and several pods that handle video processing. 
Multiple pods, multiple codebases.

Pods are just wrappers around containers. You can think of it as a Docker container with a little 
extra Kubernetes magic. The container is the actual application, and the Pod is the Kubernetes 
abstraction that manages the container and the resources it needs to run.

## Change editor

`KUBE_EDITOR="nano" kubectl edit deployment synergychat-web`


## Ephemeral

Pods die, they die often, and sometimes without warning.

The ephemeral (fancy word for "temporary") nature of Pods is one of the defining features of Kubernetes. 
Unlike traditional virtual machines (VMs) or physical servers that might run indefinitely (or until 
hardware failure), Pods are designed to be spun up, torn down, and restarted at a moment's notice.

Why are they temporary? Flexibility and resilience. If a Pod encounters a problem, it can be easily 
terminated and replaced with a new, healthy instance. This model not only allows for high availability 
but also promotes immutability. Instead of manually patching or updating existing environments, you spin
up new versions of the entire environment.
How does it affect me? As a developer, it's crucial to understand that it's rarely a good idea to store 
persistent data on a Pod. They can be terminated and replaced, and any locally saved data will be lost. 
Plan on your image restarting from scratch often!


## Unique IP Addresses

Every Pod in a Kubernetes cluster has a unique internal-to-k8s IP address. By giving each Pod a unique 
IP, Kubernetes simplifies communication and service discovery within the cluster. Pods within the same 
Node or across different Nodes can easily communicate.

All the resources inside a k8s cluster are virtualized. So, the IP address of a Pod is not the same as 
the IP address of the Node it's running on. It's a virtual IP address that is only accessible from within
the cluster.

Get a wide output including IP addresses: `kubectl get pods -o wide`


## Proxy

Start a proxy: `kubectl proxy`

This will start a proxy server on your local machine, probably on 127.0.0.1:8001. Assuming that's the 
host, navigate to http://127.0.0.1:8001/api/v1/namespaces/default/pods in your browser. You should see
a big nasty JSON blob that describes the pods that you have running.


## Deployments
