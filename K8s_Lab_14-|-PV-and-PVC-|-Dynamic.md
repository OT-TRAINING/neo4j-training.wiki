# K8s_Lab_14 | PV and PVC Dynamic

## Problem Statement

In this lab, we are going to understand the concept of Provisioning of PV  Dynamically:-

### Before you Begin, Pre-requisites : 

* Namespace 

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



## Dynamic Provisioning

Dynamic volume provisioning allows storage volumes to be created on-demand. Without dynamic provisioning, cluster administrators have to manually make calls to their cloud or storage provider to create new storage volumes, and then create PersistentVolume objects to represent them in K8s. The dynamic provisioning feature eliminates the need for cluster administrators to pre-provision storage. Instead, it automatically provisions storage when it is requested by users.

To enable dynamic provisioning, a cluster administrator needs to pre-create one or more StorageClass objects for users. 

- Create StorageClass 
- Create a pvc claim with 5 GB size.
- Claim the volume in MySQL deployment.
- Create some data inside the MySQL database.
- Delete the MySQL pod and check the data exists in new database pod or not.



### Create StorageClass 

Create storageclass object sc-team-name.yml, and change team-name with your respective team names

```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: standard-<team-name>
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
reclaimPolicy: Retain
mountOptions:
  - debug
volumeBindingMode: Immediate
```

```bash
$ kubectl apply -f sc-<team-name>.yml

$ kubectl get sc

NAME            PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard-hunt   kubernetes.io/aws-ebs   Retain          Immediate              false                  12s
```


### Create a pvc claim with 5 GB size.

Create storageclass object pvc-team-name.yml, and change team-name with your respective team names

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-volume-<team-name>
spec:
  storageClassName: standard-<team-name>
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

```bash
$ kubectl apply -f pvc-<team-name>.yml

$ kubectl get pvc
NAME                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS    AGE
mysql-volume-team1   Pending                                      standard-team1 10sRWO            standard-hunt   35s
```

### Claim the volume in MySQL deployment.

Update manifest file sql-deploy.yml, and replace team-name with your respective team names


```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-db-pv-<team-name>
  name: empms-db-pv-<team-name>
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-db-pv
  template:
    metadata:
      labels:
        app: empms-db-pv
    spec:
      containers:
      - image: opstree/empms-db:1.1
        imagePullPolicy: Always
        name: empms-db
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_DATABASE
          value: attendancedb
        volumeMounts:
        - mountPath: /var/lib/mysql
          name: db-storage
      volumes:
      - name: db-storage
        persistentVolumeClaim:
          claimName: myql-volume-<team-name>
```

```bash
$ kubectl apply -f sql-deploy.yml

$ kubectl get po 
NAME                                READY   STATUS    RESTARTS   AGE
empms-db-pv-hunt-6f6487796c-zknqd   1/1     Running   0          80s
```

### Create some data inside the MySQL database.

```bash
$ kubectl exec -it empms-db-pv-hunt-6f6487796c-zknqd bash

$ cd /var/lib/mysql

root@empms-db-pv-hunt-6f6487796c-zknqd:/var/lib/mysql# touch test-file
root@empms-db-pv-hunt-6f6487796c-zknqd:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
root@empms-db-pv-hunt-6f6487796c-zknqd:/var/lib/mysql# 

```

### Delete the MySQL pod and check the data exists in new database pod or not.

```bash
$ kubectl delete po empms-db-pv-hunt-6f6487796c-zknqd

$ kubectl get po
NAME                                READY   STATUS    RESTARTS   AGE
empms-db-pv-hunt-6f6487796c-z45ks   1/1     Running   0          5s

$ kubectl exec -it empms-db-pv-hunt-6f6487796c-z45ks bash

$ cd /var/lib/mysql
$ root@empms-db-pv-hunt-6f6487796c-z45ks:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
root@empms-db-pv-hunt-6f6487796c-z45ks:/var/lib/mysql# 


```

### Clean up resources

```bash

$ kubectl delete pvc mysql-volume-<team-name>

$ kubectl delete -f sql-deploy.yml

- Switch to default branch, and delete your respective team namespaces
$ kubectl delete ns <team-name>

```

## Note :
**When the PersistentVolumeClaim is deleted, the PersistentVolume still exists and the volume is considered "released". But it is not yet available for another claim because the previous claimant's data remains on the volume. To know more check the [reclaimPolicy](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)**

