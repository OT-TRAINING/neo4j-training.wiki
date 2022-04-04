# K8s_Lab_11| ConfigMap

## Problem Statement

In this lab, we are going to understand the concept of ConfigMap:-
- Deploy the attendance application inside Kubernetes.
- Mount the attendance property file inside the attendance pod.
- Update the existing attendance deployment to use specific key-value from ConfigMap.
- Update attendance to mount all the properties as environment variables from ConfigMap.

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


## Pre-requisites

- deploment of mysql application 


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
        - name: MYSQL_DATABASE
          value: attendancedb
        ports:
        - containerPort: 3306

```
Save the above manifest file as mysql_deploy.yaml

Now create the deployment  of mysql application by execute following command
```
kubectl apply -f mysql_deploy.yaml

```

- service of  mysql  application 

```yaml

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
Save the above manifest file as mysql_service.yaml and create the service  of mysql application by execute following command
```
kubectl apply -f mysql_service.yaml
```

## Part 1
Create ConfigMap  for attendance application as property file 

```yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: property-file-config
data:
  property_file.yml: |
  MYSQL_USERNAME: "root"
  MYSQL_PASSWORD: "password"
  MYSQL_HOST: "empms-db"
  MYSQL_DATABASE: "attendancedb"
  SLEEP_INTERVAL: "30"
 
```
Save the above manifest as propertyfile-configmap.yml

Now create the configmap of gateway application by following command

```
kubectl apply -f propertyfile-configmap.yml

```
To check the created configmap execute the below command
```
kubectl get configmap
```
Output :

```
NAME                  DATA   
property-file-config   6  
```

Create the deployment of attendace application and mount the above created configmap into it 

```yaml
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
                 
      containers:
      - image: opstree/empms-attendance:2.0
        imagePullPolicy: Always
        name: empms-attendance
        ports:
        - containerPort: 8081
        volumeMounts:
        - name: property-file-config
          mountPath: "/config"         
      volumes:
        - name: property-file-config
          configMap:
            name: property-file-config

 ```      
Save the above manifest as attendance_deploy.yaml

Create the deployment of attendance application by executing the below command.

```
kubectl apply -f  attendance_deploy.yaml
```
        
check the pod 
```
kubectl get pod 
```
Output:
```
NAME                                READY   STATUS    RESTARTS     
empms-attendance-845f97565d-wql6g   1/1     Running   0             
empms-db-5478fb68b7-gv75r           1/1     Running   0 

```
Access the attendance pod and check the connectivity with mysql application .

Execute the following command to get into the attendance pod.
```
kubectl exec -it empms-attendance-845f97565d-wql6g -- sh 

```
Execute the below command inside the pod to check the connectivity with mysql
```
curl localhost:8081/attendance/healthz
```
Output :
```
/app # curl localhost:8081/attendance/healthz
{"database":"MySQL","message":"MySQL is running","status":"up"}/app # 

```
## Part 2
Now update the above create deployment with the below content where we mount all the properties as environment variables from ConfigMap

```yaml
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
        envFrom:
          - configMapRef:
              name: property-file-Config                
      containers:
      - image: opstree/empms-attendance:2.0
        imagePullPolicy: Always
        name: empms-attendance
        ports:
        - containerPort: 8081
        volumeMounts:
        - name: property-file-config
          mountPath: "/config"      
        
      volumes:
        - name: property-file-config
          configMap:
            name: property-file-config    
        

```
update the attendance_deploy.yaml with above content and save it .

Create the attendance deployment again by executing the below command .

```
kubectl apply -f  attendance_deploy.yaml
```
        
check the pod 
```
kubectl get pod 
```
Output:
```
NAME                                READY   STATUS    RESTARTS     
empms-attendance-fd884cdb4-8fgmj    1/1     Running   0             
empms-db-5478fb68b7-gv75r           1/1     Running   0 

```
Access the attendance pod and check the connectivity with mysql application .

Execute the following command to get into the attendance pod.
```
kubectl exec -it empms-attendance-fd884cdb4-8fgmj -- sh 

```
Execute the below command inside the pod to check the connectivity with mysql

```
curl localhost:8081/attendance/healthz
```
Output :
```
/app # curl localhost:8081/attendance/healthz
{"database":"MySQL","message":"MySQL is running","status":"up"}/app # 

```
## Part 3
Now create the another configMap in which property  is written in key-pair 
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: attendence-configmap
data:
  # property-like keys; each key maps to a simple value
  MYSQL_USERNAME: "root"
  MYSQL_PASSWORD: "password"
  MYSQL_HOST: "empms-db"
  MYSQL_DATABASE: "attendancedb"
  SLEEP_INTERVAL: "30"
  ```
Save the above manifest as attendance-configmap.yaml

Now create the configmap of attendence application by following command
```
kubectl apply -f attendance-configmap.yaml
```
To check the created configmap execute the below command
```
kubectl get configmap
```
Output :
```
NAME                   DATA   
attendence-configmap   5      
property-file-config   6       
```

In attendence deployment ,pair the  key-value of congfigmap with environments variables of mysql application  and also mount the same configmap into it .

```yaml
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
            valueFrom:
              configMapKeyRef:
                name: attendence-configmap          # The ConfigMap this value comes from.
                key: MYSQL_USERNAME                  # The key to fetch.
          - name:  MYSQL_PASSWORD
            valueFrom:
              configMapKeyRef:
                name: attendence-configmap
                key:  MYSQL_PASSWORD
          - name:  MYSQL_HOST
            valueFrom:
              configMapKeyRef:
                name: attendence-configmap
                key:   MYSQL_HOST  
          - name: MYSQL_DATABASE
            valueFrom:
              configMapKeyRef:
                name: attendence-configmap
                key:  MYSQL_DATABASE
          - name:  SLEEP_INTERVAL
            valueFrom:
              configMapKeyRef:
                name: attendence-configmap
                key:  SLEEP_INTERVAL
      containers:
      - image: opstree/empms-attendance:2.0
        imagePullPolicy: Always
        name: empms-attendance
        ports:
        - containerPort: 8081
        volumeMounts:
        - name: attendence-configmap
          mountPath: "/config"      
    
        
      volumes:
        - name: attendence-configmap
          configMap:
            name: attendence-configmap
 ```    
Update the  attendence_deploy.yaml with above content  and create the deployment  of attendence  application by execute following command
```
kubectl apply -f attendance_deploy.yaml
```
Check the pods
Execute the below command.
```
kubectl get pod
```
Output:
```
NAME                                READY   STATUS    RESTARTS       
empms-attendance-7c7d85469b-xz72r   1/1     Running   0              
empms-db-5478fb68b7-gv75r           1/1     Running   0              
   
```
Now access attendence application pod 
```
kubectl exec -it empms-attendance-7c7d85469b-xz72r  -- sh 
```

 Curl mysql application to check the connection by execute below command 
```
curl localhost:8081/attendance/healthz
```
Output:
```
/app # curl localhost:8081/attendance/healthz
{"database":"MySQL","message":"MySQL is running","status":"up"}/app # 

```
 You can go to the configmap mounted directory and list all key-pair of configmap .
```
cd /config
ls -l

```
Output:
```
/config # ls -l
total 0
lrwxrwxrwx    1 root     root            21 Mar 30 17:08 MYSQL_DATABASE -> ..data/MYSQL_DATABASE
lrwxrwxrwx    1 root     root            17 Mar 30 17:08 MYSQL_HOST -> ..data/MYSQL_HOST
lrwxrwxrwx    1 root     root            21 Mar 30 17:08 MYSQL_PASSWORD -> ..data/MYSQL_PASSWORD
lrwxrwxrwx    1 root     root            21 Mar 30 17:08 MYSQL_USERNAME -> ..data/MYSQL_USERNAME
lrwxrwxrwx    1 root     root            21 Mar 30 17:08 SLEEP_INTERVAL -> ..data/SLEEP_INTERVAL

```
## Cleanup

Delete the service by following command
```
kubectl delete -f mysql_service.yaml
```
Delete  the configmap by following command
```
kubectl delete -f attendance-configmap.yaml -f  propertyfile-configmap.yml
```
Delete the deployment by following command
```
kubectl delete -f attendence_deploy.yaml
```
Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```

