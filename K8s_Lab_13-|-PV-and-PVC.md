# K8s_Lab_13 | PV and PVC

## Problem Statement

In this lab, we are going to understand the concept of Provisioning of PV static and Dynamically:-

## Static Provisioning

- Create a pv with 5 GB size.
- Create a pvc claim with 5 GB size.
- Claim the volume in MySQL deployment.
- Create some data inside the MySQL database.
- Delete the MySQL pod and check the data exists in new database pod or not.


### Create a PV with 10 GB size.

- Pre-requisite : 

We need to create ebs-volume before hand if we have to use it as PV and Claim for our pod.
```bash
aws ec2 create-volume --volume-type gp2 --size 10 --availability-zone us-east-1a
```
## Ask your Trainer to share the Volume ID's for respective teams

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv
spec:
  accessModes:
  - ReadWriteOnce
  awsElasticBlockStore:
    fsType: ext4
    volumeID: <Vol-ID>
  capacity:
    storage: 10Gi
  persistentVolumeReclaimPolicy: Retain
  storageClassName: gp2

```

```bash
$ kubectl apply -f pv.yml
$ kubectl get pv
NAME     CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   REASON   AGE
aws-pv   10Gi       RWO            Retain           Available    default/aws-pvc   gp2                     5m2s


### Create a PVC with 10 GB size.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    app: mysql
  name: aws-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  volumeName: aws-pv
  storageClassName: gp2
```

```bash
$ kubectl apply -f pvc.yml
$ kubectl get pvc
NAME      STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
aws-pvc   Bound    aws-pv   10Gi       RWO            gp2            5m34s
```

### Claim the volume in MySQL deployment.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-db-pv
  name: empms-db-pv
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
      - image: opstree/empms-db:1.0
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
          claimName: aws-pvc
```
```bash
$ kubectl apply -f sql-deploy.yml
$ kubectl get po
NAME                        READY   STATUS    RESTARTS   AGE
empms-db-pv-bc658667f-wspcz  1/1     Running   0          7m13s
```

### Create some data inside the MySQL database.

```bash
$ kubectl exec -it empms-db-pv-bc658667f-wspcz bash

$ cd /var/lib/mysql

$ touch test-file
root@empms-db-pv-bc658667f-wspcz:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
root@empms-db-pv-bc658667f-wspcz:/var/lib/mysql# 
```

### Delete the MySQL pod and check the data exists in new database pod or not.

```bash
$ kubectl delete po empms-db-pv-bc658667f-wspcz

$ kubectl get po
NAME                          READY   STATUS    RESTARTS   AGE
empms-db-pv-bc658667f-j8w2l   1/1     Running   0          8s

$ kubectl exec -it empms-db-pv-bc658667f-j8w2l bash

$ cd /var/lib/mysql
root@empms-db-pv-bc658667f-j8w2l:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
```

### Clean up resources

```bash
$ kubectl delete -f sql-deploy.yml

$ kubectl delete pvc aws-pvc

$ kubectl delete pv aws-pv

```

## Dynamic Provisioning




