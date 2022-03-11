**K8s Lab 04**


**In this lab we will learn about horizontal pod autoscaling which will scale up and scale down the services on the basis of CPU and memory utilisation**

* Enable autoscaling for a microservice with a threshold of 50% avg CPU usage of all instances.

## Pre-requisites

* Metrics Server


## Steps
```
The instructions below walk you through deploying the Horizontal Pod Autoscaler on a cluster. They describe how to:

 Create a namespace
 Verify that the Kubernetes Metrics Server has been installed on the cluster.
 Create a deployment and service of a microservice.
 Create a horizontal pod autoscaler for the microservice.
 Generate load to test the HPA
 Clean up, by removing all the deployment.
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

### Note
The Horizontal Pod Autoscaler is a standard API resource in Kubernetes that simply requires that a metrics source (such as the Kubernetes metrics server) is installed on your cluster to work. You do not need to deploy or install the Horizontal Pod Autoscaler on your cluster to begin scaling your applications.



### Create a deployment and service of a microservice

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  selector:
    matchLabels:
      run: php-apache
  replicas: 1
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: k8s.gcr.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          limits:
            cpu: 500m
          requests:
            cpu: 200m

---

apiVersion: v1
kind: Service
metadata:
  name: php-apache
  labels:
    run: php-apache
spec:
  ports:
  - port: 80
  selector:
    run: php-apache

```
The above manifest file will create both deployment as well as a service. 

Save the above manifest file as php-apache.yaml

Run the following command to create the deployment

```bash
kubectl apply -f php-apache.yaml
```
Check if the deployment and service is created by following commands
```bash
kubectl get deployment
```
```bash
kubectl get service
```

### Create a horizontal pod autoscaler for the microservice

```
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  maxReplicas: 5
  minReplicas: 1
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  targetCPUUtilizationPercentage: 50
```
Save the above manifest file as hpa.yaml

Now, create a HPA by following command:
```bash
kubectl apply -f hpa.yaml
```

Verify if it is created by:
```bash
kubectl get hpa
```

### Generate load

Run following commands:

```bash
kubectl run -it --rm load-generator --image=busybox /bin/sh
```

Now, run the following command:

```bash
while true; do wget -q -O- http://php-apache; done
```

Following output will be generated:

![image](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab06/load-generator.png)

In another tab, run the following command:
```bash
kubectl get hpa -w
```

The following output will be generated which means that the quantity of pods is increasing as the load increases.

![image](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab06/hpa.png)

## Clean Up

Delete the deployment and service which we have created above:
```
kubectl delete -f php-apache.yaml
```

Delete the horizontal pod autoscaler which we have created above:
```
kubectl delete -f hpa.yaml
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
