# K8s_Lab_13 | PV and PVC Static 

## Problem Statement

In this lab, we are going to understand the concept of Provisioning of PV statically :-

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


## Static Provisioning

- Create a pv with 5 GB size.
- Create a pvc claim with 5 GB size.
- Claim the volume in MySQL deployment.
- Create some data inside the MySQL database.
- Delete the MySQL pod and check the data exists in new database pod or not.


### Create a PVC with 5 GB size.

Create manifest file with pvc.yml, and replace team-name with your respective team names

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    app: mysql
  name: aws-pvc-<team-name>
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  volumeName: aws-pv-<team-name>
  storageClassName: gp2
```

```bash
$ kubectl apply -f pvc.yml
$ kubectl get pvc
NAME            STATUS    VOLUME         CAPACITY   ACCESS MODES   STORAGECLASS   AGE
aws-pvc-team1   Pending   aws-pv-team1   0                         gp2            22s


```


### Create a PV with 5 GB size.

- Pre-requisite : 

### We need to create ebs-volume before hand if we have to use it as PV and Claim for our pod. Ask your Trainer to share the Volume ID's for respective teams

```bash
- Volume IDs for respective teams : 

* vol-0528d0343c71bd195  Team 1
* vol-04919c163831c4b1e  Team 2
* vol-0d0f7be6e36394c66  Team 3
* vol-0dab89e992595e231  Team 4
* vol-065d3efc1cb6772ee  Team 5
```

Create manifest file with pv.yml, and replace team-name with your respective team names

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv-<team-name>
spec:
  accessModes:
  - ReadWriteOnce
  awsElasticBlockStore:
    fsType: ext4
    volumeID: <Vol-ID>
  capacity:
    storage: 5Gi
  persistentVolumeReclaimPolicy: Retain
  storageClassName: gp2

```

```bash
$ kubectl apply -f pv.yml
$ kubectl get pv
NAME           CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS        CLAIM                   STORAGECLASS   REASON   AGE
aws-pv-team1   5Gi        RWO            Retain            Bound                             gp2                     13s

```
Now again check  the pvc status 

Run the below command
```
kubectl get pvc
```
Output:Now it will show in  bound state and showing the capcity 5GiB as provide in its manifest while creating it.
```
NAME            STATUS   VOLUME         CAPACITY   ACCESS MODES   STORAGECLASS   AGE
aws-pvc-team1   Bound    aws-pv-team1  5Gi        RWO            gp2            8m59s
```

### Claim the volume in MySQL deployment.

Create manifest file with sql-deploy.yml, and replace team-name with your respective team names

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
          name: shared-logs
      volumes:
        - name: shared-logs
          emptyDir: {}  
        - name: db-storage
          persistentVolumeClaim:
            claimName: abs-pvc-<team-name>
        
      nodeSelector:
        topology.kubernetes.io/zone: us-west-2c
```
```bash
$ kubectl apply -f sql-deploy.yml
$ kubectl get po
NAME                              READY   STATUS    RESTARTS   AGE
empms-db-pv-hunt-bc658667f-wspcz  1/1     Running   0          7m13s
```

### Create some data inside the MySQL database.

```bash
$ kubectl exec -it empms-db-pv-hunt-bc658667f-wspcz bash

$ cd /var/lib/mysql

$ touch test-file
root@empms-db-pv-hunt-bc658667f-wspcz:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
root@empms-db-pv-hunt-bc658667f-wspcz:/var/lib/mysql# 
```

### Delete the MySQL pod and check the data exists in new database pod or not.

```bash
$ kubectl delete po empms-db-pv-hunt-bc658667f-wspcz

$ kubectl get po
NAME                          READY   STATUS    RESTARTS   AGE
empms-db-pv-hunt-bc658667f-j8w2l   1/1     Running   0          8s

$ kubectl exec -it empms-db-pv-hunt-bc658667f-j8w2l bash

$ cd /var/lib/mysql
root@empms-db-pv-hunt-bc658667f-j8w2l:/var/lib/mysql# ls
attendancedb  auto.cnf	ib_logfile0  ib_logfile1  ibdata1  lost+found  mysql  performance_schema  test-file
```

### Clean up resources

```bash

$ kubectl delete pv aws-pv-<team-name>

$ kubectl delete pvc aws-pvc-<team-name>

$ kubectl delete -f sql-deploy.yml

- Switch to default branch, and delete your respective team namespaces
$ kubectl delete ns <team-name>

```

## Note :
**When the PersistentVolumeClaim is deleted, the PersistentVolume still exists and the volume is considered "released". But it is not yet available for another claim because the previous claimant's data remains on the volume. To know more check the [reclaimPolicy](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)**

