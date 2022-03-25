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
 Test the connectivity a remote pod using mongo client.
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
kubectl delete -f external_service.yaml
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
