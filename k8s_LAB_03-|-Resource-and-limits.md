**K8s Lab 03**
***


**In this lab we will learn about the following topics:**

* Resource and limits

* Namespaces

* Quota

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


### Create a resource policy that will not allow to create more than 5 pods. Validate it by scaling the pods.
```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: podquota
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
kubectl describe resourcequota podquota 
```
Output will be like:
```
Name:       podquota
Namespace:  team1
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
  name: podquota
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
kubectl describe resourcequota podquota 
``` 

### Pods in the namespace, should have request and limit compulsory
If someone is not providing the limit and request, in that case it should provide 100m of CPU and 100Mi of RAM by default

Create the manifest file 
```
apiVersion: "v1"
kind: "LimitRange"
metadata:
  name: "resource-limits"
spec:
  limits:
    -
      type: "Container"
      max:
        cpu: "2"
        memory: "1Gi"
      min:
        cpu: "100m"
        memory: "4Mi"
      default:
        cpu: "300m"
        memory: "200Mi"
      defaultRequest:
        cpu: "200m"
        memory: "100Mi"

```
Create the manifest file save the file with limitrange.yaml
```
kubectl apply -f limitrange.yaml
```
### Create a pod with custom resource and limit for CPU and memory:
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    resources:
      requests:
        memory: "56Mi"
      limits:
        memory: "156Mi"
    ports:
    - containerPort: 80
```

Save the above file as pod.yaml

Run the command to create a pod:
```bash
kubectl apply -f pod.yaml 
```

Output will be like:
```
    Restart Count:  0
    Limits:
      cpu:     300m
      memory:  156Mi
    Requests:
      cpu:        200m
      memory:     56Mi

```

### After creating the pod, again check the resource usage of the team1 namespace

Resource usage can be checked by command:
```bash
kubectl describe resourcequota podquota
```
Output will be like:
```
Name:            podquota
Namespace:       team1
Resource         Used   Hard
--------         ----   ----
limits.cpu       500m   2
limits.memory    512Mi  2Gi
pods             1      5
requests.cpu     250m   1
requests.memory  256Mi  1Gi
```

Now let's try creating more pods in the same namespace.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: employee-rs
spec:
  replicas: 7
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

```shell
kubectl apply -f emp-rs.yaml 
```

### Clean Up

Delete the resource quota applied on the namespace
```
Kubectl delete -f resource_quota.yaml 
```
Delete the Pod created
```
kubectl delete -f pod.yaml 
```
Delete the replicaset created
```
kubectl delete -f emp-rs.yaml 
```

Now switch into the  namespace default & delete the namespace team1
```
kubectl delete ns team1
```
