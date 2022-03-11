**K8s Lab 03**
***


**In this lab we will learn about the following topics:**

* Resource and limits

* namespaces

* Quota

### Create a namespace

Create a namespace with your team name and provide these labels, environment=dev, managed-by=devops running the following command:
```bash
kubectl create namespace employee
```
```bash
kubectl label namespaces employee environment=dev managed-by=devops --overwrite=true
```
Check if the namespace is created:
```bash
kubectl describe ns employee
```
Create a resource policy that will not allow to create more than 5 pods. Validate it by scaling the pods.
```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota
  namespace: employee
spec:
  hard:
    pods: "5"
```
Save the file with resource_quota.yaml

Apply the file via below command

```
kubectl apply -f resource_quota.yaml 
```
To check the resource quota on the namespace
```
kubectl describe resourcequota quota -n employee
```
Output will be like:
```
Name:       quota
Namespace:  employee
Resource    Used  Hard
--------    ----  ----
pods        0     5

```

### Create resource quota for the namespace(cannot use more than 1 CPU and 2GB of ram)

Edit the above manifest file and save it 

```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota
  namespace: employee
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "1"
    limits.memory: 2Gi
    pods: "5"
```
Run command:
```bash
kubectl apply -f resource_quota.yaml
```

Now run the following command to check the resource usage of the namespace:
```bash
kubectl describe resourcequota quota -n employee
``` 

### Pods in the namespace, should have request and limit compulsory
If someone is not providing the limit and request, in that case it should provide 100m of CPU and 100Mi of RAM by default

Create the manifest file 
```
apiVersion: v1
kind: LimitRange
metadata:
  name: limitrange
  namespace: employee
spec:
  limits:
  - min:
      memory: 100Mi
      cpu: 100m
    type: Container

```

### Create a pod with custom resource and limit for CPU and memory:
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: employee
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
    ports:
    - containerPort: 80
```

Save the above file as pod.yaml

Run the command to create a pod:
```bash
kubectl apply -f pod.yaml
```

### After creating the pod, again check the resource usage of the employee namespace

Resource usage can be checked by command:
```bash
kubectl describe resourcequota quota -n employee
```
Output will be like:
```
Name:            quota
Namespace:       employee
Resource         Used   Hard
--------         ----   ----
limits.cpu       500m   2
limits.memory    512Mi  2Gi
pods             1      5
requests.cpu     250m   1
requests.memory  256Mi  1Gi
```