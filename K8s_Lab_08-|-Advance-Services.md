**K8s Lab 08**
***


**In this lab, we will try to understand the concepts and working of advance Kubernetes Services:-**

## Before You Begin

## Pre-requisites

* Deployment
* Services

## Steps
```
The instructions below walk you through deploying the services and applications. They describe how to:

 Create a namespace
 Deploy a MongoDB application deployment.
 Create a headless service for the connectivity of MongoDB.
 Connect a RDS endpoint as Kubernetes external service.
 Clean up all the services and deployments.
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

## Headless 
### Let's create the deployment for the mongo application 

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb-deployment
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:latest
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          value: root
        - name: MONGO_INITDB_ROOT_PASSWORD
          value: password
      
```
Save the above manifest as mongo_deploy.yaml

Now create the deployment of mongodb by following command
```
kubectl apply  -f mongo_deploy.yaml
```

### Create the normal service to expose the above application

```
apiVersion: v1
kind: Service
metadata:
  name: mongo-normal-service
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
```
Save the above manifest as normal-service.yaml

Now create the normal service by following command
```
kubectl apply  -f normal_service.yaml
```


### Create the headless service to expose the above application

```
apiVersion: v1
kind: Service
metadata:
  name: mongo-headless-service
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
  clusterIP: None
```
Save the above manifest as headless_service.yaml

Now create the headless service by following command
```
kubectl apply  -f headless_service.yaml
```

### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                               READY   STATUS    RESTARTS   
mongodb-deployment-858fd9dbf8-wn9v7   1/1  Running   0         
```

Check the service to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   
mongo-headless-service   ClusterIP   None             <none>        27017/TCP  
mongo-normal-service     ClusterIP   10.100.104.106   <none>        27017/TCP              
```

Now that its all running, now access the mongo pod and execute a few commands to test the service.
```
kubectl exec -it mongodb-deployment-858fd9dbf8-wn9v7  bash
If you don't see a command prompt, try pressing enter.
root@mongodb-deployment-858fd9dbf8-wn9v7:/# 
```
Lets run nslookup on each service to see what DNS entries exist. If we nslookup mongo-normal-service one DNS entry and cluster IP is returned, where nslookup mongo-headless-service returns the associated Pod IPs with the service DNS.

### Note
```
If nslookup is not exist, just update the pod by following command
apt update
install nslookup by following command
apt install dnsutils
```

Output will be like 
```
root@mongodb-deployment-858fd9dbf8-wn9v7:/# nslookup mongo-normal-service
Server:		10.100.0.10
Address:	10.100.0.10#53

Name:	mongo-normal-service.team1.svc.cluster.local
Address: 10.100.104.106

```
```
root@mongodb-deployment-858fd9dbf8-wn9v7:/# nslookup mongo-headless-service
Server:		10.100.0.10
Address:	10.100.0.10#53

Name:	mongo-headless-service.team1.svc.cluster.local
Address: 192.168.15.243

```

## ExternalName
### Connect a RDS endpoint as Kubernetes external service.

Creating an ExternalName Service
```
apiVersion: v1
kind: Service
metadata:
 name: external-service
spec:
 type: ExternalName
 externalName: database-1.conxhwqg4ksg.us-east-1.rds.amazonaws.com
 ports:
 - port: 80
```
Save the above manifest as external_service.yaml

Now create the external service by following command
```
kubectl apply  -f external_service.yaml
```

## External Service
### Connect a RDS endpoint as Kubernetes external service.

Creating an ExternalName Service
```
apiVersion: v1
kind: Service
metadata:
 name: external-service
spec:
 type: ExternalName
 externalName: database-1.conxhwqg4ksg.us-east-1.rds.amazonaws.com
 ports:
 - port: 80
```
Save the above manifest as external_service.yaml

Now create the external service by following command
```
kubectl apply  -f external_service.yaml
```

### Verify the External service
Check the service 
```
kubectl get svc
```
Output will be like
```
NAME                           TYPE           CLUSTER-IP      EXTERNAL-IP                                              PORT(S)   
external-service               ExternalName   <none>          database-1.conxhwqg4ksg.us-east-1.rds.amazonaws.com      80/TCP               
```
Now that its all running, deploy a Mysql-client pod to verify the mysql connection via externalname service and execute a few commands to test.
```
kubectl run mysql-client --image=mysql:5.7 -it --rm --restart=Never -- /bin/bash
If you don't see a command prompt, try pressing enter.
root@mysql-client:/# 
```
Let's test the mysql connection via below command
```
mysql -h external-service -uadmin -pAbhidatabase -e "show databases;"
```

Output will be like 
```
r+--------------------+
| Database           |
+--------------------+
| abhi               |
| attendancedb       |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```


## Cleanup

Delete all the services by following command
```
kubectl delete -f external_service.yaml -f headless_service.yaml -f normal_service.yaml
```
Delete all the deployments by following commands
```
kubectl delete -f mongo_deploy.yaml
```
Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
