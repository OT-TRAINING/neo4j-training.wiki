**K8s Lab 15**
***

**In this lab, we will try to understand the concepts and working of RBAC Objects:-**

## Before You Begin

## Pre-requisites

* RBAC USER
* RBAC GROUP
## Note
In this lab we will understand the concepts and working of RBAC Objects


## Steps
```
The instructions below walk you through deploying the RBAC. They describe how to:

 Create a namespace
 Verify the  RBAC user
 Allow a user to list and describe pod in team1 namespace.
 Allow a user to list, describe, create & delete pods in any namespace.
 Allow dev group to only list and describe pod in team1 namespace.
 Allow devops group to list, describe, create & delete pods in any namespace.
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
## Verify the user and group

## Allow a user to list and describe pod in your namespace

```
kubectl --context=user1-context get pods
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "user1" cannot list resource "pods" in API group "" in the namespace "team1"
```
Here for the user user1 doesn't have any role to get the pod

Now, we will create the role and rolebinding for the user1 to get the pod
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
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: user1-read-only-binding
subjects:
- kind: User
  name: user1
  apiGroup: ""
roleRef:
  kind: Role
  name: read-only
  apiGroup: ""
```
Save above manifest as user1_readonly_role_rolebinding.yaml

Now create the role and rolebinding by following command
```
kubectl apply -f user1_readonly_role_rolebinding.yaml -n team1
```
Now check the access of the user1 by following command
```
kubectl --context=user1-context get pods
```
Output will be like
```
No resources found in team1 namespace.
```
Delete the above role and roleBinding by following command
```
kubectl delete -f user1_readonly_role_rolebinding.yaml -n team1

```
##  Allow a user to list, describe, create & delete pods in any namespace.

```
kubectl --context=user1-context get pods -A
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "user1" cannot list resource "pods" in API group "" in the all namespaces
```
Here for the user user1 doesn't have any role to get the pod in all the namespaces
Now, we will create the clusterrole and clusterrolebinding for the user1 to get the pod from all the namespaces
```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["pods"]
  verbs: ["get", "list", "watch" , "create", "delete"]
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: user1-read-only-binding
subjects:
- kind: User
  name: user1
  apiGroup: ""
roleRef:
  kind: ClusterRole
  name: read-only
  apiGroup: ""
```
Save above manifest as user1_readonly_clusterrole_clusterrolebinding.yaml

Now create the clusterrole and clusterrolebinding by following command
```
kubectl apply -f user1_readonly_clusterrole_clusterrolebinding.yaml
```
Now check the access of the user1 by following command
```
kubectl --context=user1-context get pods -A
```

Delete the above created clusterRole and clusterRoleBinding by following command
```
kubectl delete -f user1_readonly_clusterrole_clusterrolebinding.yaml
```

##  Allow dev group to only list and describe pod in team1 namespace.
### Note
```
Make sure from your mentor that your first user in dev group 
```
```
kubectl --context=user1-context get pods
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "user1" cannot list resource "pods" in API group "" in the namespace "team1"
```
Here for the user user1 doesn't have any role to get the pod

Now, we will create the role and rolebinding for the group dev to get the pod

```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["pods"]
  verbs: ["get", "list", "watch" ]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: devops-read-only-binding
subjects:
- kind: Group
  name: dev
  apiGroup: ""
roleRef:
  kind: Role
  name: read-only
  apiGroup: ""
```
Save above manifest as dev_access_role_rolebinding.yaml

Now create the clusterrole and clusterrolebinding by following command
```
kubectl apply -f dev_access_role_rolebinding.yaml -n team1
```
Now check the access of the user1 by following command
```
kubectl --context=user1-context get pods 
```

Delete the above created role and roleBinding by following command
```
kubectl delete -f dev_access_role_rolebinding.yaml -n team1
```

##  Allow devops group to list, describe, create & delete pods in any namespace.
```
Make sure from your mentor that your second user in devops group 
```

```
kubectl --context=user2-context get pods -A
```
Output will be like:
```
Error from server (Forbidden): pods is forbidden: User "user2" cannot list resource "pods" in API group "" in the all namespace 
```
Here for the user user2 doesn't have any role to get the pod
Now, we will create the role and rolebinding for the group devops to get the pod
```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-only
rules:
- apiGroups: ["", "extensions", "apps"]
  resources: ["pods"]
  verbs: ["get", "list", "watch" , "delete", "create"]
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: devops-read-only-binding
subjects:
- kind: Group
  name: devops
  apiGroup: ""
roleRef:
  kind: ClusterRole
  name: read-only
  apiGroup: ""
```
Save above manifest as devops_access_role_rolebinding.yaml

Now create the clusterrole and clusterrolebinding by following command
```
kubectl apply -f devops_access_role_rolebinding.yaml -n team1
```
Now check the access of the user2 by following command
```
kubectl --context=user2-context get pods -A
```
Delete the above created clusterRole and clusterRoleBinding by following command
```
kubectl delete -f devops_access_role_rolebinding.yaml
```

## Cleanup

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
