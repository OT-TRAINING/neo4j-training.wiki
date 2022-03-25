**K8s Lab 07**
***

**In this lab, we will try to understand the concepts and working of Kubernetes Services:-**


## Before You Begin

## Pre-requisites

* Pod

## Steps
```
The instructions below walk you through deploying the services. They describe how to:

 Create a namespace
 Create an internal communication between Attendance and Mysql application.
 Expose the Attendance application to NodePort for accessing it outside.
 Deploy and expose frontend service using Load-Balancer.
 Clean up all the services and pods.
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
## ClusterIP
Create an internal communication between Attendance and Mysql application.

### Let's create the deployment for Mysql and Attendance application

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-db
  name: empms-db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-db
  template:
    metadata:
      labels:
        app: empms-db
    spec:
      containers:
      - image: opstree/empms-db:1.0
        imagePullPolicy: Always
        name: empms-db
        env:
        - name: MYSQL_DATABASE
          value: attendancedb
        ports:
        - containerPort: 3306
```
Save the above manifest as mysql_deploy.yaml

Now create the mysql by following command
```
kubectl apply  -f mysql_deploy.yaml
```


```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-attendance
  name: empms-attendance
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-attendance
  template:
    metadata:
      labels:
        app: empms-attendance
    spec:
      initContainers:
      - name: init-mysql
        image: opstree/empms-mysql-healthcheck:1.0
        imagePullPolicy: Always
        env:
        - name: MYSQL_USERNAME
          value: "root"
        - name: MYSQL_PASSWORD
          value: "password"
        - name: MYSQL_HOST
          value: "empms-db"
        - name: MYSQL_DATABASE
          value: "attendancedb"
        - name: SLEEP_INTERVAL
          value: "30"
      containers:
      - image: opstree/empms-attendance:2.0
        imagePullPolicy: Always
        name: empms-attendance
        ports:
        - containerPort: 8081

```
Save the above manifest as attendance_deploy.yaml

Now create the attendance application by following command
```
kubectl apply  -f attendance_deploy.yaml
```

### Create the service(type ClusterIP) to expose the both above application internally

```
kind: Service
apiVersion: v1
metadata:
  name: empms-db
spec:
  type: ClusterIP
  selector:
    app: empms-db
  ports:
  - protocol: TCP
    port: 3306
```
Save the above manifest as mysql_service.yaml

Now create the mysql service by following command
```
kubectl apply  -f mysql_service.yaml
```

```
kind: Service
apiVersion: v1
metadata:
  name: empms-attendance
spec:
  type: ClusterIP
  selector:
    app: empms-attendance
  ports:
  - protocol: TCP
    port: 8081
```
Save the above manifest as attendance_service.yaml

Now create the attendance service by following command
```
kubectl apply  -f attendance_service.yaml
```

### Verify the application and exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                               READY   STATUS    RESTARTS   
empms-attendance-cf877f869-9twst   1/1     Running   0         
empms-db-5478fb68b7-42hwd          1/1     Running   0        
  
```
Check the ClusterIP  to access the applications
```
kubectl get svc
```
Output will be like
```
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   
empms-attendance   ClusterIP    10.100.21.141   <none>        8081/TCP   
empms-db           ClusterIP    10.100.12.170   <none>        3306/TCP 
       
```
Now, excess the pod empms-attendance by the following command and curl the localhost:8081/attendance/healthz.
```
kubectl exec -it empms-attendance-cf877f869-9twst sh
```
Output will be like 
```
kubectl exec [POD] [COMMAND] is DEPRECATED and will be removed in a future version. Use kubectl exec [POD] -- [COMMAND] instead.
Defaulted container "empms-attendance" out of: empms-attendance, init-mysql (init)
/app # 
```
Now curl the localhost:8081/attendance/healthz

Output will be like:
```
/app # curl localhost:8081/attendance/healthz
{"database":"MySQL","message":"MySQL is running","status":"up"}
```


## NodePort
Now, Let's expose the Attendance application to public via service type NodePort.

### Let's modify the above attendance service manifest for NodePort service

```
kind: Service
apiVersion: v1
metadata:
  name: empms-attendance
spec:
  type: NodePort
  selector:
    app: empms-attendance
  ports:
  - protocol: TCP
    port: 8081
```
Save the above manifest as attendance_nodeport.yaml
Now create the service type nodeport by following command
```
kubectl apply  -f attendance_nodeport.yaml
```
### Verify the exposed services
Check the External IP to access the applications
```
kubectl get svc
```
Output will be like
```
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
empms-attendance   NodePort    10.100.21.141   <none>        8081:32055/TCP   

```

For access the application pick the nodeip and hit(http://nodeip:32055/attendance/healthz) on the browser

Output will be like
```
{"database":"MySQL","message":"MySQL is running","status":"up"}
```
### Note
```
 To access the service from the internet, you can use the public IP address of any worker node that was assigned during cluster creation
```

## LoadBalancer
Now, Let's expose the application to public via another method which is LoadBalancer.

### Let's create the deployment for the application

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-frontend
  name: empms-frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-frontend
  template:
    metadata:
      labels:
        app: empms-frontend
    spec:
      containers:
      - image: opstree/empms-frontend:1.0
        imagePullPolicy: Always
        name: empms-frontend
        ports:
        - containerPort: 5000

```
Save the above manifest as frontend_deploy.yaml

Now create the application by following command
```
kubectl apply  -f frontend_deploy.yaml
```

### Create the service(type LoadBalancer) to expose the frontend application

```
kind: Service
apiVersion: v1
metadata:
  name: empms-frontend
spec:
  type: LoadBalancer
  selector:
    app: empms-frontend
  ports:
  - protocol: TCP
    port: 5000
```
Save the above manifest as frontend_service.yaml
Now create the service type loadbalancer by following command
```
kubectl apply  -f frontend_service.yaml
```
### Verify the exposed services
Check the both application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                                   READY   STATUS    RESTARTS 
pod/empms-frontend-8b98dc567-d4nht     1/1     Running   0          
```
Check the loadbalancer url to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                       TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)          
service/empms-frontend     LoadBalancer   10.100.74.171   a6c0258e505aa4bb1bac66d2ee850774-406181518.us-east-1.elb.amazonaws.com   5000:31660/TCP   
```
### Note
You will get the loadbalancer with different url.
Wait for 5mins then after hit the url on your browser with the port 5000.


### Limitations of Service(Type LoadBalancer)
```
We cannot configure the load balancer to terminate https traffic, 
do virtual hosts or path-based routing, so we can’t use a single load balancer to
proxy to multiple services.
```

## Cleanup

Delete all the services by following command
```
kubectl delete -f attendance_service.yaml -f mysql_service.yaml -f attendance_nodeport.yaml
```

Delete all the deployments by following command
```
kubectl delete -f mysql_deploy.yaml -f attendance_deploy.yaml -f frontend_deploy.yaml 
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
