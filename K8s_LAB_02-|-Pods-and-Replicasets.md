 **K8s Lab 02**
***


**In this section of the lab, we'll be starting with kubectl.**

* using manifest files

* Creating Pod for ElasticSearch

* Creating Pod for Employee

* Create replicaset for ElasticSearch

* Create replicaset for Employee

## Before You Begin

### Prerequisites 

* Kubectl


**Run a pod of the Elasticsearch image on our local machines by manifest file.**

```
apiVersion: v1
kind: Pod
metadata:
  name: elasticsearch
  labels:
    app: elasticsearch
spec:
  containers:
    - name: elasticsearch
      image: opstree/empms-es:1.0
      ports:
        - containerPort: 9200
        - containerPort: 9300
      env:
        - name: ES_JAVA_OPTS 
          value: -Xmx512m -Xms512m
        - name: ELASTIC_PASSWORD
          value: elastic  
```
 Save the above file with name of es-pod.yaml

 Run the following command to create the pod
 
```bash
 kubectl apply -f es-pod.yaml
```

**Now create a pod for Employee**

```
apiVersion: v1
kind: Pod
metadata:
  name: employee
  labels:
    app: employee
spec:
  containers:
    - name: employee
      image: opstree/empms-employee:1.0
      ports:
        - containerPort: 8083
```
Save the file as emp-pod.yaml

Run the following command to create the pod
```bash
kubectl apply -f emp-pod.yaml
```


**Create replicaset for Elasticsearch**
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: elasticsearch-rs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: opstree/empms-es:1.0
        ports:
        - containerPort: 9200
        - containerPort: 9300
```
Save the above file as es-rs.yaml

Run the following command to create the replicaset
```bash
kubectl apply -f es-rs.yaml
```


**Create a replicaset for employee**
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: employee-rs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: employee
  template:
    metadata:
      labels:
        app: employee
    spec:
      containers:
      - name: employee
        image: opstree/empms-employee:1.0
        ports:
        - containerPort: 8083
```
Save the file as emp-rs.yaml

Run the following command to create the replicaset
```bash
kubectl apply -f emp-rs.yaml
```

**Good To Do**
***
Create pods & replicasets for Attendance & MySQL

