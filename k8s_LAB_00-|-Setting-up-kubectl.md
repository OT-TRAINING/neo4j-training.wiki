Welcome to the OT-MicroServices-Training wiki!


## Before You Begin

### Prerequisites

* Kubectl

### Installing Kubectl 

<p> Allows us to run commands against Kubernetes clusters to deploy applications, inspect and manage cluster resources, and view logs. </p>

We can follow the instructions from [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/). We'll install kubectl binary with curl:

* Download the latest release with the command:
```bash
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```
* Make the kubectl binary executable.
```bash
$ chmod +x ./kubectl
```
* Move the binary in to your PATH.
```bash
$ sudo mv ./kubectl /usr/local/bin/kubectl
```
* Test to ensure the version you installed is up-to-date
```bash
$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.4", 
GitCommit:"d360454c9bcd1634cf4cc52d1867af5491dc9c5f", GitTreeState:"clean", 
BuildDate:"2020-11-11T13:17:17Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}
```


## Deploying app on Kubernetes

**Before starting, let's take a quick look**

<p> You can create and manage a Deployment by using the Kubernetes command-line interface, Kubectl. Kubectl uses the Kubernetes API to interact with the cluster. In this module, you'll learn the most common Kubectl commands needed to create Deployments that run your applications on a Kubernetes cluster. </p>

OK, so now that we've got the basics out of the way, let's look at putting this to use. We're going to first create the first Pod of Elastic search , then a Deployment, using YAML.
## Kube Config file

**Take kube config file from your instructor and save it in your home directory  ~/.kube/testconfig**



Export and validate if connectivity with kubernetes cluster is in place or not
```bash
$ export KUBECONFIG=~/.kube/testconfig
$ kubectl config current-context
$ kubectl cluster-info
Kubernetes control plane is running at https://212.2.244.93:6443
CoreDNS is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/https:metrics-server:/proxy


To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```