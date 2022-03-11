<div align="center">
  <img src="https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/main/static/logo.svg" height="249" width="255">
  <h1>OT-Microservices</h1>
</div>

A loaded microservice applications for doing different kinds of POC. This is a sample Employee System which is designed to understand the microservices nature and behaviour.

## Purpose

The purpose of creating this application is to provide an individual, a holistic idea of microservice architecture, it's working, and its setup.

## Applications

These are few microservices which are getting used in this complete project.

|**Application Name**|**Default Port**|**Dependency**|**Language**|**Description**|
|--------------------|----------------|------------|--------------|---------------|
| [attendance](./attendance) | 8081 | MySQL | <img src="https://cdn.worldvectorlogo.com/logos/gopher.svg" height="32" width="32"> | Attendance is a microservice which is designed in Golang to manage employee's attendance information. |
| [employee](./employee) | 8083 | Elasticsearch | <img src="https://cdn.worldvectorlogo.com/logos/gopher.svg" height="32" width="32"> | Employee microservice is also designed in Golang to manage employee's information. |
| [salary](./salary) | 8082 | Elasticsearch | <img src="https://cdn.worldvectorlogo.com/logos/gopher.svg" height="32" width="32"> | Salary is also a golang based application which creates and manages employee's salary information. |
| [notification](./notification) | - | SMTP Server | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/1200px-Python-logo-notext.svg.png" height="32" width="32"> | Notification is a scheduled service which gets used to send mail notifications to employees. |
| [frontend](./frontend) | 5000 | Gateway | <img src="https://www.vectorlogo.zone/logos/reactjs/reactjs-icon.svg" height="32" width="32"> | Frontend is written in ReactJS and gets served using nginx proxy, config can be found [here](./webserver) |
| [gateway](./gateway) | 8080 | <ul><li>attendance</li><li>employee</li><li>salary</li><li>notification</li></ul> | <img src="https://www.vectorlogo.zone/logos/java/java-icon.svg" height="32" width="32"> | Gateway is a springboot based API gateway which manages the routing between applications. |
| [webserver](./webserver) | 80 | frontend | <img src="https://cdn.worldvectorlogo.com/logos/gopher.svg" height="32" width="32"> | Webserver is a nginx based proxy which proxies the frontend application. |

For further information about the component you can click on the application.

## Databases

These applications are using two kinds of databases, one is structured and other is non-structured.

|**Application Name**|**Default Port**|**Dependency**|**Description**|
|--------------------|----------------|--------------|---------------|
| [elastic](./elastic) | 9200 | - | Elasticsearch is being used as non-structured database which manages the employee's information and salary. |
| [mysql](./mysql) | 3306 | - | MySQL is getting used for structured database which manages the employee's attendance information. |

For further information, click on the DB.

## Architecture

The architecture of the complete microservice interaction looks like this:-

<div align="center">
  <img src="https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/main/static/architecture.png">
</div>

## Screenshot

<div align="center">
  <img src="https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/main/static/frontend.png">
</div>

## Labs Detail

|**Labs**|**Description**|
|--------------------|----------------|
|[k8s_LAB_00 ! Setting up kubectl](https://github.com/OT-TRAINING/neo4j-training/wiki/k8s_LAB_00-%7C-Setting-up-kubectl)|In this lab you will about how to install and set up Kubectl.|
|[K8s_LAB_01 ! Kubectl Imperative commands](https://github.com/OT-TRAINING/neo4j-training/wiki/K8s_LAB_01-%7C-Kubectl-Imperative-commands)|In this lab you will learn about how to Create,delete and check logs of pods using imperative commands.|
|[K8s_LAB_02 ! Pods and Replicasets](https://github.com/OT-TRAINING/neo4j-training/wiki/K8s_LAB_02-%7C-Pods-and-Replicasets)|In this lab you will learn about how to  create replicaset and pods  using yml file.|
|[K8s_LAB_03 ! Resource and limits](https://github.com/OT-TRAINING/neo4j-training/wiki/k8s_LAB_03-%7C-Resource-and-limits) | In this lab you will learn how to create names space and set Resource Quota, resource and limits.|
|[K8s_LAB_04 ! Horizontal Pod Autoscaling](https://github.com/OT-TRAINING/neo4j-training/wiki/k8s_LAB_04-%7C-Horizontal-Pod-Autoscaling)|In this lab you will learn about how to create Horizontal Pod Autoscaling.|
|[K8s_LAB_05 ! Vertical Pod Autoscaling](https://github.com/OT-TRAINING/neo4j-training/wiki/k8s_LAB_05-%7C-Vertical-Pod-Autoscaling
)|In this lab you will learn about how to create Vertical Pod Autoscaling.|
|[K8s_LAB_06 ! Services](https://github.com/OT-TRAINING/neo4j-training/wiki/K8s_Lab_06-%7C-Services)|In this lab you will learn about how to create services.|









