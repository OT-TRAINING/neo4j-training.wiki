**K8s Lab 09**
***


**In this lab, we will try to understand the concepts and working of Ingress Objects:-**




## Before You Begin

## Pre-requisites

* Ingress Controller

## Note
In this lab we will understand the Ingress via Nginx


## Steps
```
The instructions below walk you through deploying the Ingress. They describe how to:

 Create a namespace
 Verify the Ingress Controller
 Frontend service the traffic with the domain called <your-team-name>.k8slearning.tk.
 Expose attendance and salary application on different paths
    Attendance - /attendance
    Salary - /salary
 Clean up all the services, deployments adn ingress.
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
## Verify the Ingress Controller 
```
kubectl get po -n ingress-nginx
```
Output will be like
```
NAME                                        READY   STATUS   RESTARTS    
nginx-ingress-controller-7ff6b5c557-5jnbl   1/1     Running   0                 
```

## Ingress
### Let's create the deployment for the frontend application 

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

### Create the service(type ClusterIP) to expose the frontend application

```
kind: Service
apiVersion: v1
metadata:
  name: empms-frontend
spec:
  type: ClusterIP
  selector:
    app: empms-frontend
  ports:
  - protocol: TCP
    port: 5000
```
Save the above manifest as frontend_service.yaml
Now create the service type clusterIP by following command
```
kubectl apply  -f frontend_service.yaml
```

### Create the Ingress to expose the above application
Replace frontend.k8slearning.tk with your host name in the below host section in the manifest file.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: "frontend.k8slearning.tk"
    http:
      paths:
        - pathType: Prefix
          path: "/"
          backend:
            service:
              name: empms-frontend
              port:
                number: 5000
```
Save the above manifest as ingress.yaml

Now create the Ingress by following command
```
kubectl apply  -f ingress.yaml
```

### Note 
Add this entry in your /etc/hosts file. 
Replace frontend.k8slearning.tk with your host name which you have mention in above manifest.
```
54.70.14.10    frontend.k8slearning.tk
```

### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                               READY   STATUS    RESTARTS
empms-frontend-8b98dc567-d4nht     1/1     Running   0       

```

Check the service of the application
```
kubectl get svc
```
Output will be like
```
NAME               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)
empms-frontend     ClusterIP   10.100.74.171    <none>        5000/TCP

           
```
Check the Ingress to access the applications
```
kubectl get ingress
```
Output will be like
```
NAME               CLASS   HOSTS                          ADDRESS                                                                  PORTS
frontend-ingress   nginx   frontend.k8slearning.tk   af8d544a446f34e9abeabc39beb9b4fa-1963378242.us-west-2.elb.amazonaws.com  80          

           
```
Now that its all running, curl or hit on the browser host name which you have mention above in the Ingress manifest.
```
curl frontend.k8slearning.tk
```

Output will be like
```
<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport"
 content="width=device-width,initial-scale=1,shrink-to-fit=no"><meta name="theme-color" content="#000000"><link rel="stylesheet" 
 href="https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css"><link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Source+Sans+Pro:300,300i,400,400i,500,500i,600,600i,700,700i&amp;
 subset=latin-ext"><link rel="manifest" href="/manifest.json"><title>tabler-react</title><link href="/static/css/2.6be7c5fb.chunk.css"
...
...
```
### Expose attendance and salary application on different paths
Let's create the deployment for the salary and attendance 

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-salary
  name: empms-salary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-salary
  template:
    metadata:
      labels:
        app: empms-salary
    spec:
      containers:
      - image: opstree/empms-salary:1.0
        imagePullPolicy: Always
        name: empms-salary
        ports:
        - containerPort: 8082
```
Save the above manifest as salary_deploy.yaml

Now create the application by following command
```
kubectl apply  -f salary_deploy.yaml
```


```
---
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

### Create the service(type ClusterIP) to expose the above both application

```
kind: Service
apiVersion: v1
metadata:
  name: empms-salary
spec:
  type: ClusterIP
  selector:
    app: empms-salary
  ports:
  - protocol: TCP
    port: 8082
```
Save the above manifest as salary_service.yaml
Now create the service type clusterIP by following command
```
kubectl apply  -f salary_service.yaml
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
Now create the service type clusterIP by following command
```
kubectl apply  -f attendance_service.yaml
```
### Now create the ingress for attendance and salary
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: attendance-ingress
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
        - pathType: Prefix
          path: "/attendance"
          backend:
            service:
              name: empms-attendance
              port:
                number: 8082
```
Save the above manifest  attendance_ingress.yaml

Now apply the Ingress by following command
```
kubectl apply  -f attendance_ingress.yaml
```
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: salary-ingress
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
        - pathType: Prefix
          path: "/salary"
          backend:
            service:
              name: empms-salary
              port:
                number: 8081
```
Save the above manifest  salary_ingress.yaml

Now apply the Ingress by following command
```
kubectl apply  -f salary_ingress.yaml
```
### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                               READY   STATUS    RESTARTS
empms-attendance-cf877f869-9twst   1/1     Running   0          
empms-salary-65b58c5784-n4ssf      1/1     Running   0          
```

Check the service of the application
```
kubectl get svc
```
Output will be like
```
NAME               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)
empms-attendance   ClusterIP   10.100.21.141    <none>        8081/TCP   
empms-salary       ClusterIP   10.100.145.161   <none>        8082/TCP         

           
```
Check the Ingress to access the applications
```
kubectl get ingress
```
Output will be like
```
NAME               CLASS   HOSTS                          ADDRESS                                                                  PORTS    
attendance-ingress   nginx   *                         af8d544a446f34e9abeabc39beb9b4fa-1963378242.us-west-2.elb.amazonaws.com   80      
salary-ingress       nginx   *                         af8d544a446f34e9abeabc39beb9b4fa-1963378242.us-west-2.elb.amazonaws.com   80            
```
Now that its all running, curl or hit on the browser domain name which you have mention in the Ingress manifest.
```
curl af8d544a446f34e9abeabc39beb9b4fa-1963378242.us-west-2.elb.amazonaws.com/salary/healthz
```

Output will be like
```
{"error":"Elasticsearch is not running"}
```
```
curl af8d544a446f34e9abeabc39beb9b4fa-1963378242.us-west-2.elb.amazonaws.com/attendance/healthz
```

Output will be like
```
{"error":"MySQL connection is not up"}
```
## Cleanup

Delete the service by following command
```
kubectl delete -f frontend_service.yaml -f salary_service.yaml -f attendance_service.yaml
```
Delete  the Ingress by following command
```
kubectl delete -f ingress.yaml -f attendance_ingress.yaml -f salary_ingress.yaml
```
Delete the deployment by following command
```
kubectl delete -f frontend_deploy.yaml -f salary_deploy.yaml -f attendance_deploy.yaml
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
