**K8s Lab 03**
***


**In this lab we will learn about the following topics:**

* Resource and limits

* namespaces

* Quota

### Create a namespace

Create a namespace 'employee' by running the following command:
```bash
kubectl create namespace employee
```
Check if the namespace is created:
```bash
kubectl get ns
```
![image](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab04/namespaces.png)


### Create resource quota for the namespace

Save the following manifest file with the name quota.yaml

```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu
  namespace: employee
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```
Run command:
```bash
kubectl apply -f quota.yaml
```

Now run the following command to check the resource usage of the namespace:
```bash
kubectl describe quota -n employee
``` 

### Create a deployment of elasticsearch with resource and limits specified:
```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-es
  name: empms-es
  namespace: employee
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-es
  template:
    metadata:
      labels:
        app: empms-es
    spec:
      containers:
      - image: opstree/empms-es:1.0
        imagePullPolicy: Always
        name: empms-es
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        ports:
        - containerPort: 9200
```
Store the above file as es.yaml

Run the command to create a deployment:
```bash
kubectl apply -f es.yaml
```

### Create a deployment of employee with resource and limits specified:

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-employee
  name: empms-employee
  namespace: employee
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-employee
  template:
    metadata:
      labels:
        app: empms-employee
    spec:
      containers:
      - image: aashutosh19/em
        imagePullPolicy: Always
        name: empms-employee
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        ports:
        - containerPort: 8083
```

Save the above file as emp.yaml

Run the command to create a deployment:
```bash
kubectl apply -f emp.yaml
```

### After creating the deployments, again check the resource usage of the employee namespace

Resource usage can be checked by command:
```bash
kubectl describe quota -n employee
```
![image](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab04/quota.png)
