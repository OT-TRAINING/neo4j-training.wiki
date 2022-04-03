# K8s_Lab_12| Secret

## Problem Statement
In this lab, we are going to understand the concept of Secrets:-
- Deploy the MySQL db inside Kubernetes cluster.
- MySQL setup should be using the secret for username and password.

## Create a namespace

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

## Plain text  into base64

Create a secret for the environment variables of MySQL
Encode root into base64
```
echo -n "root" | base64 
```
Output:
```
cm9vdA==
``````
Encode password into base64
```
echo -n "password" | base64

```
Output:
```
cGFzc3dvcmQ=
```
Encode attendancedb  into base64
```
echo -n "attendancedb" | base64

```
Output:
```
YXR0ZW5kYW5jZWRi
```
## Part 1
Mysql deployment using sceret as a property file.

First create a screte for mysql deploment.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  property_file.yml: |
  MYSQL_USERNAME: cm9vdA==
  MYSQL_PASSWORD: cGFzc3dvcmQ=
  MYSQL_DATABASE: YXR0ZW5kYW5jZWRi
```
Save the above manifest file as mysql_secret.yaml

Now create the secret for  mysql application by execute following command
```
kubectl apply -f mysql_secret.yaml
```
To  list the create secret run the following command
```
kubectl get secret

```
Output:
```
NAME                  TYPE                                  DATA  
mysql-secret          Opaque                                4      

```
Now create the deployment of mysql and mount this secret as a property file.


```yaml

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
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-secret
          mountPath: "/var/config/"         
      volumes:
        - name: mysql-secret
          secret:
            secretName: mysql-secret

```
Save the file as mysql-deployment.yaml

Run the following command to create the deployment

```
kubectl apply -f   mysql-deployment.yaml

```
To list the pod , run the following command.
```
kubectl get pod
```
Output:
```
NAME                          READY   STATUS    RESTARTS  
empms-db-798b7fcf4c-h8wvm     1/1     Running   0          

```
Now access the pod by running following  command
```
kubectl exec -it empms-db-798b7fcf4c-h8wvm -- sh
```
Now login into database  using the username and password set in  the secret.
```
mysql -u root -p

```
Output :
```
# mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.6.49 MySQL Community Server (GPL)

Copyright (c) 2000, 2020, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 


```
Execute the following mysql command
```
SELECT database();
USE attendancedb
SELECT database();
```
Output:
```
mysql> SELECT database();
+------------+
| database() |
+------------+
| NULL       |
+------------+
1 row in set (0.00 sec)

mysql> USE attendancedb
Database changed
mysql> SELECT database();
+--------------+
| database()   |
+--------------+
| attendancedb |
+--------------+
1 row in set (0.00 sec)


```
The result  null, meaning a database is not currently selected.Then we are using attenbancedb database that we had passed in secret as aproperty filr.

Try to login with other user or incorrect password or use the database that does not mentioned in secret.Are you able to to login with incorrect credentials.


In part 1 we have created the secret as a property file  and mounted that secret as a volume at a particular location in mysql deployment .Then used the same secret i.e username and password to login into the database.

## Part 2
Mysql deployment using secret to  mount all the properties as environment variables .

```yaml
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
        envFrom:
          - secretRef:
              name:  mysql-secret 
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-secret
          mountPath: "/var/config/"         
      volumes:
        - name: mysql-secret
          secret:
            secretName: mysql-secret
 ```
Update the mysql deployment with above content .Save the file 
with same name mysql_secret.yaml.

Run the following command to create the deployment

```
kubectl apply -f   mysql-deployment.yaml

```
To list the pod , run the following command.
```
kubectl get pod
```
Output:
```
NAME                        READY   STATUS    RESTARTS  
empms-db-6d9f8db9fc-znjv7   1/1     Running      0         

```
Now access the pod by running following  command
```
kubectl exec -it empms-db-798b7fcf4c-h8wvm -- sh
```
Now login into database  using the username and password set in  the secret.
```
mysql -u root -p

```
Output :
```
# mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.6.49 MySQL Community Server (GPL)

Copyright (c) 2000, 2020, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 


```
Execute the following mysql command
```
SELECT database();
USE attendancedb
SELECT database();
```
Output:
```
mysql> SELECT database();
+------------+
| database() |
+------------+
| NULL       |
+------------+
1 row in set (0.00 sec)

mysql> USE attendancedb
Database changed
mysql> SELECT database();
+--------------+
| database()   |
+--------------+
| attendancedb |
+--------------+
1 row in set (0.00 sec)


```
- The result  null, meaning a database is not currently selected.Then we are using attenbancedb database that we had passed in secret as a property file .

- Try to login with other user or incorrect password or use the database that does not mentioned in secret.Are you able to to login with incorrect credentials.

- In this deployment we had define  the environmnet varibles reference from the property file that we had created as a sceret.You can see this in specification section of containers section of mysql deployment manifest file ,where we used ***envfrom*** and used ***secretRef*** to refer the secret we have created.

## Part 3
In this part will give the key-value refernce vales as a enviroment that we have mentioned in While create the secret.
Update the existing mysql  deployment to use specific key-value from Secret.

```yaml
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
        - name: MYSQL_USERNAME
          valueFrom:
              secretKeyRef:
                name:  mysql-secret
                key: MYSQL_USERNAME
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name:  mysql-secret
              key: MYSQL_PASSWORD
        - name: MYSQL_DATABASE
          valueFrom:
            secretKeyRef:
              name:  mysql-secret
              key: mysql_DATABASE
        ports:
        - containerPort: 3306

```

Update the mysql deployment with above content .Save the file 
with same name mysql_secret.yaml.

Run the following command to create the deployment

```
kubectl apply -f   mysql-deployment.yaml

```
To list the pod , run the following command.
```
kubectl get pod
```
Output:
```
NAME                        READY   STATUS    RESTARTS  
empms-db-766846684d-5mw4k   1/1     Running      0         

```
What happened? .Does not got the desired output.There is small glitch in the above deployment manifest file.Try to find and resolved it .Then you will get the desired output.

- Once we you will get the desired output .Repeat the same step to validate teh secret we had created are working inside the container or not.
- First access the container then login into the  mysql with required credentails and execute the same commands that we have done in pervious parts.

## Cleanup


Delete  the secret by following command
```
kubectl delete -f mysql_secret.yaml 
```
Delete the deployment by following command
```
kubectl delete -f mysql-deployment.yaml 
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```