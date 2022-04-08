**K8s Lab 15**
***

**In this lab, we will try to understand the concepts and working of RBAC Objects:-**

## Before You Begin

## Pre-requisites

* RBAC USER

## Note
In this lab we will understand the concepts and working of RBAC Objects


## Steps
```
The instructions below walk you through deploying the RBAC. They describe how to:

 Create a namespace
 Update the token for your team user
 Allow a user to list and describe pod in team1 namespace.
 Allow a user to list, describe, create & delete pods in any namespace.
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
## Update the token for your team user

Create the function by following command 
```
function _generateTokenCreds() {
    NAMESPACE=$1
    USER=$2
    TOKEN=$3

    kubectl config set-credentials ${USER} --token=$TOKEN
    kubectl config set-context ${USER}-context --cluster=arn:aws:eks:us-west-2:702037529261:cluster/eks-demo --namespace=${NAMESPACE} --user=${USER}
}
```
Now ask the token from mentor for your username and run the below command
```
_generateTokenCreds team1 team1 "k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBMkc1RlNTS1dUQVpFSDRFWSUyRjIwMjIwNDA4JTJGdXMtd2VzdC0yJTJGc3RzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMjA0MDhUMDYwNjM3WiZYLUFtei1FeHBpcmVzPTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCUzQngtazhzLWF3cy1pZCZYLUFtei1TaWduYXR1cmU9Mzc0MTk5NjEwYjM3NGU1ZmQ0MTg4MWU3MGE1OGZhNzMzNTg5YjQ4ODE0YTJmNDRjZTM2M2I4NTk1ZDgxODhiMA"
``` 

### Tokens for respective team are below
```
team1 - 
k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBMkc1RlNTS1dUQVpFSDRFWSUyRjIwMjIwNDA4JTJGdXMtd2VzdC0yJTJGc3RzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMjA0MDhUMTMzMTEzWiZYLUFtei1FeHBpcmVzPTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCUzQngtazhzLWF3cy1pZCZYLUFtei1TaWduYXR1cmU9OGQ2NmQzYTFhODg1YWEzNDhkYzk4MjJiYzZlZGMzNDc2NjgxNmFiMDY0YjcxNDA3MWYwMTcyMDMxM2Y3OWM3NQ

team2 -
k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBMkc1RlNTS1dXRUxWS1hOWCUyRjIwMjIwNDA4JTJGdXMtd2VzdC0yJTJGc3RzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMjA0MDhUMTMzMTM4WiZYLUFtei1FeHBpcmVzPTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCUzQngtazhzLWF3cy1pZCZYLUFtei1TaWduYXR1cmU9ZDc0ZjllMDA0ZTIxYTc0YzA2OWRiYmExM2Y1YzI0YmM3NDgwNDhjNTdiZjY0NDhmNmEzODA5OWU0YzgyZmFiZQ

team3 -
k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBMkc1RlNTS1dUVEY0UUdQRyUyRjIwMjIwNDA4JTJGdXMtd2VzdC0yJTJGc3RzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMjA0MDhUMTMzMTQ2WiZYLUFtei1FeHBpcmVzPTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCUzQngtazhzLWF3cy1pZCZYLUFtei1TaWduYXR1cmU9N2U2YmFlMjM2NjM1ZDVhMzFlZjNjNDI1OWE4YzQ5MjY0M2IyMGU5OTRmM2UxM2QzYThiOGQxMTRiZGY5ODhiZA

team4 - 
k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBMkc1RlNTS1dVSDNJUTNPViUyRjIwMjIwNDA4JTJGdXMtd2VzdC0yJTJGc3RzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMjA0MDhUMTMzMTU0WiZYLUFtei1FeHBpcmVzPTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCUzQngtazhzLWF3cy1pZCZYLUFtei1TaWduYXR1cmU9Nzk2NDljNjc0YzI5N2VhNTcxYjAyMmZhYWQ1Y2FjYmIxNzk3MGEzNzRhYjEzM2ZiMmUzMTViMDJmYzM1YzVhYg

team5 - 
k8s-aws-v1.aHR0cHM6Ly9zdHMudXMtd2VzdC0yLmFtYXpvbmF3cy5jb20vP0FjdGlvbj1HZXRDYWxsZXJJZGVudGl0eSZWZXJzaW9uPTIwMTEtMDYtMTUmWC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1qaDdQc2o3bmNvUVJRUTJTSW5jUEF5dDROV3VHeEdtRHBkUDREV25QJTJGMjAyMjA0MDglMkZ1cy13ZXN0LTIlMkZzdHMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIyMDQwOFQxMzMyMDNaJlgtQW16LUV4cGlyZXM9NjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JTNCeC1rOHMtYXdzLWlkJlgtQW16LVNpZ25hdHVyZT1mODUyMGY0ODE3NGVmOTgxOGUxY2NmZjY4YTUxZDNkYmIxYjkzYzk3OGVlMTdiZGQ1MjY3NzBmNmNhOTk4MmE3
```

## Allow a user to list and describe pod in your namespace

Now verify that your team user have access to get the pod in you team namespace
```
kubectl --context=team1-context get pods
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "team1" cannot list resource "pods" in API group "" in the namespace "team1"
```
Here for the user team1 doesn't have any role to get the pod

Now, we will create the role and roleBinding for the team1 to get the pod
```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch" ]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: team1-read-only-binding
subjects:
- kind: User
  name: team1
  apiGroup: ""
roleRef:
  kind: Role
  name: read-only
  apiGroup: ""
```
Save above manifest as team1_readonly_role_roleBinding.yaml

Now create the role and roleBinding by following command
```
kubectl apply -f team1_readonly_role_roleBinding.yaml -n team1
```
Now check the access of the team1 by following command
```
kubectl --context=team1-context get pods
```
Output will be like
```
No resources found in team1 namespace.
```
Delete the above role and roleBinding by following command
```
kubectl delete -f team1_readonly_role_roleBinding.yaml -n team1

```
##  Allow a user to list, describe, create & delete pods in any namespace.

Now verify that your team user have access to get the pod in all namespace
```
kubectl --context=team1-context get pods -A
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "team1" cannot list resource "pods" in API group "" at the cluster scope
```
Here for the user team1 doesn't have any role to get the pod in all the namespaces

Now, we will create the clusterRole and clusterRoleBinding for the team1 to get the pod from all the namespaces
```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-write
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["pods"]
  verbs: ["get", "list", "watch" , "create"]
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: team1-read-write-binding
subjects:
- kind: User
  name: team1
  apiGroup: ""
roleRef:
  kind: ClusterRole
  name: read-write
  apiGroup: ""
```
Save above manifest as team1_clusterRole_clusterRoleBinding.yaml

Now create the clusterrole and clusterRoleBinding by following command
```
kubectl apply -f team1_clusterRole_clusterRoleBinding.yaml -n team1
```
Now check the access of the team1 by following command
```
kubectl --context=team1-context get pods -A
```
Create a nginx pod to check the write access by following command
```
kubectl --context=team1-context run nginx --image=nginx
```
Output will be like
```
pod/nginx created      
```
Delete the pod which we have created above to check the delete access by following command
```
kubectl --context=team1-context delete pod nginx
```
Output will be like
```
pod "nginx" deleted
```

Delete the above created clusterRole and clusterRoleBinding by following command
```
kubectl delete -f team1_clusterRole_clusterRoleBinding.yaml
```


## Cleanup

Delete the namespace which we have created above team1
```
kubectl delete ns team1
```
