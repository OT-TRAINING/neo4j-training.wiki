**K8s Lab 04**
***

**In this lab we will learn about horizontal pod autoscaling which will scale up and scale down the services on the basis of CPU and memory utilisation **

* Enable autoscaling for a microservice with a threshold of 50% avg CPU usage of all instances.

## Pre-requisites

Run the following commands to create a deployment of metrics server.

```bash
minikube start --extra-config=controller-manager.horizontal-pod-autoscaler-upscale-delay=1m --extra-config=controller-manager.horizontal-pod-autoscaler-downscale-delay=1m --extra-config=controller-manager.horizontal-pod-autoscaler-sync-period=10s --extra-config=controller-manager.horizontal-pod-autoscaler-downscale-stabilization=1m
```

```bash
minikube addons enable metrics-server
```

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