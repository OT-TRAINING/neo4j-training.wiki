 **K8s Lab 01**
***


**In this section of the lab, we'll be starting with kubectl.**

* using Imperative commands

* Creating Pod for Elastic search

* Creating Pod for Employee

* checking logs of pods

* delete pods 

## Before You Begin

### Prerequisites 

* Kubectl

## Instructions

### Run & Validate Elasticsearch image on k8s cluster

 EX- kubectl run <pod_name> --port=<port_number> --image=<image_name>

    kubectl run empms-es --port=9200 --image=opstree/empms-es:0.1

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr01.png)


In the above command, we are using --port for mapping the  port of pod to host system & --image for image name

* Validate if Elasticsearch pod is running fine via logs.

        kubectl get pods

   EX- kubectl logs <pod_name>

       kubectl logs empms-es
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr02.png)


* Try to access Elasticsearch from the pod.
       
       kubectl exec -it empms-es /bin/sh
 
       curl -u elastic:elastic http://localhost:9200
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr03.png)

### Run & Validate Employee image on k8s cluster

    kubectl run empms-employee --port=8083  --image=opstree/empms-employee:1.0

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr04.png)

* Validate if Employee pod is running fine via logs.
       
       kubectl get pods
       kubectl logs empms-employee
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr05.png)

* Try to check health of  employee pod from the pod of employee.
       
        kubectl exec -it empms-employee /bin/sh

        curl localhost:8083/employee/healthz

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr06.png)

**Health check message must be :_"Elastic search is running,status:up"_**


### Cleanup

EX- kubectl delete pod <pod_name>

     kubectl delete pod  empms-employee
   
     kubectl delete pod  empms-es
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab01/tr07.png)



## Good To Do

### Run Attendance app with MySQL as a DB

