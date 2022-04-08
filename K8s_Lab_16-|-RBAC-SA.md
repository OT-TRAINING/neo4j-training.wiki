**K8s Lab 16 | ServiceAccount**
***


**In this lab, we will try to understand the concepts and working of ServiceAccount Objects:-**

## Note
In this lab, we are going to explore the concept of RBAC in realm of User & Group:-

## Steps
```
The instructions below walk you through deploying the RBAC. They describe how to:

 Create a namespace
 Create a SA and allow it to list and describe pod in team namespace.
 Create a SA and allow it to list, describe, create & delete pods in any namespace.
 Clean up all the created role and rolebinding.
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
##  Create a SA and allow it to list and describe pod in team namespace

Create a read and write role for the service account 
```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["deployments", "replicasets", "pods"]
  verbs: ["get", "list", "watch" ]
---
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: write-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["deployments", "replicasets", "pods"]
  verbs: ["create", "update", "patch", "delete" ]
```
Save the manifest file as read_write_role.yaml

Apply the above manifest by following command
```
Kubectl apply -f read_write_role.yaml
```
Now create two service account for jenkins and debug
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-sa
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: debug-sa
```
Save the above manifest as service_account.yaml

Apply the above manifest by following command
```
kubectl apply -f service_account.yaml
```
List the service account by following command
```
kubectl get sa
```
Output will be like
```
NAME         SECRETS   AGE
debug-sa     1         14s
default      1         4m8s
jenkins-sa   1         15s
```
Now create the roleBinding with service account jenkins and debug for the above created role
```
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only-binding
subjects:
- kind: ServiceAccount
  name: jenkins-sa
  apiGroup: ""
- kind: ServiceAccount
  name: debug-sa
  apiGroup: ""
roleRef:
  kind: Role
  name: read-only
  apiGroup: ""
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: write-only-binding
subjects:
- kind: ServiceAccount
  name: jenkins-sa
  apiGroup: ""
roleRef:
  kind: Role
  name: write-only
  apiGroup: ""
```
Save the manifest as roleBinding.yaml

Apply the above manifest by following command
```
kubectl apply -f roleBinding.yaml
```

Create the two pod with different service account which we have created above
```
apiVersion: v1
kind: Pod
metadata:
  name: jenkins-busybox
spec:
  serviceAccountName: jenkins-sa
  containers:
  - image: busybox
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
    name: busybox
  restartPolicy: Always
---
apiVersion: v1
kind: Pod
metadata:
  name: debug-busybox
spec:
  serviceAccountName: debug-sa
  containers:
  - image: busybox
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
    name: busybox
  restartPolicy: Always
``` 
Save the above manifest as the pod.yaml

Apply the above manifest by following command
```
kubectl apply -f pod.yaml
```
Verify the pod created by following command
```
kubectl get po 
```
Output will be like
```
NAME              READY   STATUS    RESTARTS   
debug-busybox     1/1     Running   0          
jenkins-busybox   1/1     Running   0          

```




## Update the token credentials for the service account
Update the token credentials for the both service account
Create the function by following command 
```
function _generateTokenCreds() {
    NAMESPACE=$1
    POD_NAME=$2
    SA_USER=$3

    TOKEN=`kubectl exec ${POD_NAME} -n ${NAMESPACE} -- sh -c "cat /var/run/secrets/kubernetes.io/serviceaccount/token"`

    kubectl config set-credentials ${SA_USER} --token=$TOKEN
    kubectl config set-context ${SA_USER}-context --cluster=arn:aws:eks:us-west-2:702037529261:cluster/eks-demo --namespace=${NAMESPACE} --user=${SA_USER}
}

```
Now update the credentials, run the below command
```
 _generateTokenCreds team1 jenkins-busybox jenkins-sa
``` 
```
 _generateTokenCreds team1 debug-busybox debug-sa
```

Now delete the pod which we have created above by following command
```
kubectl delete -f pod.yaml
```

Verify the access of the service account by [create, get, delete] the pod with different service account

Creating the Pod
```
kubectl --context=debug-sa-context apply -f pod.yaml
```
Output will be like
```
Error from server (Forbidden): error when creating "sa/pod.yaml": pods is forbidden: User "system:serviceaccount:team1:debug-sa" cannot create resource "pods" in API group "" in the namespace "team1"
Error from server (Forbidden): error when creating "sa/pod.yaml": pods is forbidden: User "system:serviceaccount:team1:debug-sa" cannot create resource "pods" in API group "" in the namespace "team1"
         
```
```
kubectl --context=jenkins-sa-context apply -f pod.yaml
```
Output will be like
```
pod/jenkins-busybox created
pod/debug-busybox created
         
```
Get the Pod
```
kubectl --context=jenkins-sa-context get pods
```
Output will be like
```
NAME              READY   STATUS    RESTARTS   
debug-busybox     1/1     Running   0          
jenkins-busybox   1/1     Running   0          

         
```
```
kubectl --context=debug-sa-context get pods
```
Output will be like
```
NAME              READY   STATUS    RESTARTS   
debug-busybox     1/1     Running   0          
jenkins-busybox   1/1     Running   0          
```

Deleting the Pod
```
kubectl --context=debug-sa-context delete -f pod.yaml
```
Output will be like
```
Error from server (Forbidden): error when deleting "sa/pod.yaml": pods "jenkins-busybox" is forbidden: User "system:serviceaccount:team1:debug-sa" cannot delete resource "pods" in API group "" in the namespace "team1"
Error from server (Forbidden): error when deleting "sa/pod.yaml": pods "debug-busybox" is forbidden: User "system:serviceaccount:team1:debug-sa" cannot delete resource "pods" in API group "" in the namespace "team1"
```

```
kubectl --context=jenkins-sa-context delete -f pod.yaml
```
Output will be like
```
pod "jenkins-busybox" deleted
pod "debug-busybox" deleted
```

## Cleanup

Delete the role, roleBinding, service-account which we have created above by the following command
```
kubectl delete -f service_account.yaml -f pod.yaml -f roleBinding.yaml -f read_write_role.yaml
```
Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```