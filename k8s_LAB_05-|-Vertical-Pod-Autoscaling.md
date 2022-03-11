**K8s Lab 05**


***In this lab we will learn about Vertical pod autoscaling which will scale up and scale down the services on the basis of CPU and Memory utilisation***


## Pre-requisites

* Metrics Server
* Vertical Pod Autoscaler

## Theory
```
The instructions below walk you through deploying the Vertical Pod Autoscaler on a cluster. They describe how to:

 Create a namespace
 Verify that the Kubernetes Metrics Server has been installed on the cluster.
 Verify the Vertical Pod Autoscaler has been installed on the cluster.
 Deploy a sample application.
 View the scaling operation in action.
 View the recommendation.
 Clean up, by removing the sample application.
```

### Create a namespace

Create a namespace with your team name and provide these labels, environment=dev, managed-by=devops running the following command:
```bash
kubectl create namespace team1
```
```bash
kubectl label namespaces team1 environment=dev managed-by=devops --overwrite=true
```
Check if the namespace is created:
```bash
kubectl describe ns team1
```

Now switch into the  namespace team1

```
kubectl config set-context $(kubectl config current-context) --namespace=team1
```

### Verify the Metrics Server
```
kubectl -n kube-system get deployment/metrics-server
```
Output will be like:
```
NAME             READY   UP-TO-DATE   AVAILABLE 
metrics-server   1/1     1            1         
```

### Verify the Vertical Pod Autoscaler
Verify that the Vertical Pod Autoscaler pods  by entering command:
```
kubectl get pods -n kube-system
```
Output will be like:
```
vpa-admission-controller-5f8bb8c868-wbz4t   1/1     Running 
vpa-recommender-65bc4c87-xqmfz              1/1     Running 
vpa-updater-568c8bdd7-wxr9q                 1/1     Running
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
The above manifest file will create deployment save the above manifest file as appExample.yaml

Run the following command to create the deployment

```bash
kubectl apply -f appExample.yaml
```
Check deployment is created by following commands:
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

Output will be like:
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
kubectl delete -f appExample.yaml
```
Remove the Vertical Auto Scaler which we have created above
```
kubectl delete -f vpa.yaml
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```