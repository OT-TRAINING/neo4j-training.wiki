**K8s Lab 05**


***In this lab we will learn about Vertical pod autoscaling which will scale up and scale down the services on the basis of CPU and Memory utilisation***


## Pre-requisites

* Metrics Server

## Theory
```
The instructions below walk you through deploying the Vertical Pod Autoscaler on a cluster. They describe how to:

 Verify that the Kubernetes Metrics Server has been installed on a cluster.
 Download and deploy the Vertical Pod Autoscaler.
 Deploy a sample application.
 View the scaling operation in action.
 View the recommendation.
 Clean up, by removing the sample application and the Vertical Pod Autoscaler.
```
### Verify the Metrics Server
```
kubectl -n kube-system get deployment/metrics-server
```
If command return the error "Not Found", deploy the Metric Server by following below steps:-

```
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
Now Again hit the command 
```
kubectl -n kube-system get deployment/metrics-server
```

### Download and Deploy the Vertical Pod Autoscaler
1. Download the Vertical Pod Autoscaler source code from GitHub. For example, by entering:
```
git clone -b vpa-release-0.8 https://github.com/kubernetes/autoscaler.git
```
2. Change to the vertical-pod-autoscaler directory:
```
cd autoscaler/vertical-pod-autoscaler
```
3. If you have previously deployed the Vertical Pod Autoscaler, delete it by entering:
```
./hack/vpa-down.sh
```
4. Deploy the Vertical Pod Autoscaler by entering:
```
./hack/vpa-up.sh
```
5. Verify that the Vertical Pod Autoscaler pods have been created successfully by entering:
```
kubectl get pods -n kube-system
```


### Create a deployment inside Kubernetes cluster with resources and limits.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: master
spec:
  selector:
    matchLabels:
      app: master
  replicas: 2
  template:
    metadata:
      labels:
        app: master
    spec:
      containers:
        - name: master
          image: k8s.gcr.io/ubuntu-slim:0.1
          resources:
            requests:
              cpu: 100m
              memory: 50Mi    
          command: ["/bin/sh"]
          args:
            - "-c"
            - "while true; do timeout 0.5s yes >/dev/null; sleep 0.5s; done"
     
```
The above manifest file will create deployment. 

Save the above manifest file as appExample.yaml

Run the following command to create the deployment

```bash
kubectl apply -f appExample.yaml
```
Check if the deployment is created by following commands
```bash
kubectl get deployment
```


### Create a Vertical pod autoscaler for the microservice

```
apiVersion: "autoscaling.k8s.io/v1beta2"
kind: VerticalPodAutoscaler
metadata:
  name: master-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: master
  resourcePolicy:
    containerPolicies:
      - containerName: '*'
        minAllowed:
          cpu: 100m
          memory: 50Mi
        maxAllowed:
          cpu: 1
          memory: 500Mi
        controlledResources: ["cpu", "memory"]    

```
Save the above manifest file as vpa.yaml

Now, create a VPA by following command:
```bash
kubectl apply -f vpa.yaml
```

Verify if it is created by:
```bash
kubectl get vpa
```

### View the scaling operation in action

Run following commands:

```bash
kubectl get --watch pods -l app=master
```
When you see that a new master pod has started, view its CPU and memory reservations using the kubectl describe pod command and the pod's name. 
```
kubectl describe pod master-649f6dfb54-9ztgx
```


### View the Recommendation

View the recommendations made by the Vertical Pod Autoscaler (specifically, by the Recommender) by below command:
```
kubectl describe vpa/master-vpa
```

Output will be:
```
Spec:
  Resource Policy:
    Container Policies:
      Container Name:  *
      Controlled Resources:
        cpu
        memory
      Max Allowed:
        Cpu:     1
        Memory:  500Mi
      Min Allowed:
        Cpu:     100m
        Memory:  50Mi
  Target Ref:
    API Version:  apps/v1
    Kind:         Deployment
    Name:         master
Status:
  Conditions:
    Last Transition Time:  2022-03-11T02:15:53Z
    Status:                True
    Type:                  RecommendationProvided
  Recommendation:
    Container Recommendations:
      Container Name:  master
      Lower Bound:
        Cpu:     100m
        Memory:  262144k
      Target:
        Cpu:     100m
        Memory:  262144k
      Uncapped Target:
        Cpu:     25m
        Memory:  262144k
      Upper Bound:
        Cpu:     1
        Memory:  262409090
Events:          <none>
```

### Clean Up

Remove the sample application by following command:
```
kubectl delete -f examples/hamster.yaml
```

In the vertical-pod-autoscaler directory, delete the Vertical Pod Autoscaler deployment by following command:
```
./hack/vpa-down.sh
```