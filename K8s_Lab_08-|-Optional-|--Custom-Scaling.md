**In this lab, we are going to learn about the custom metrics scaling inside Kubernetes cluster using different metrics store**

## Pre-requisites

- Prometheus Operator
- Prometheus Adapter

## Theory

In this lab, we are going to understand the concept of Custom Metrics Autoscaling. Here are a few exercise tasks that we will do as part of this lab:-

- Create a deployment inside the Kubernetes cluster with resources and limits.


- Create custom autoscaling for HTTP metrics.


- Load test the application to see resizing of the application.

## Deploy the sample application and create a sample service

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app-<your-name>
  labels:
    app: sample-app-<your-name>
    jobLabel: <your-name>
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sample-app-<your-name>
      jobLabel: <your-name>
  template:
    metadata:
      labels:
        app: sample-app-<your-name>
        jobLabel: <your-name>
    spec:
      containers:
      - image: luxas/autoscale-demo:v0.1.2
        name: metrics-provider
        ports:
        - name: http
          containerPort: 8080
```

```shell
kubectl apply -f deployment.yaml
```

## Service Creation

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: sample-app-<your-name>
    jobLabel: <your-name>
  name: sample-app-<your-name>
spec:
  ports:
  - name: http-metrics
    port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: sample-app-<your-name>
  type: ClusterIP
```

```shell
kubectl apply -f svc.yaml
```

## ServiceMonitor Creation

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  generation: 1
  labels:
    app: prometheus-<your-name>
    app.kubernetes.io/managed-by: Helm
    heritage: Helm
    jobLabel: <your-name>
    release: prom
  name: prom-prometheus-<your-name>
  namespace: monitoring
spec:
  endpoints:
  - port: http-metrics
    scheme: http
  jobLabel: jobLabel
  selector:
    matchLabels:
      app: sample-app-<your-name>
  namespaceSelector:
    matchNames:
      - default # change namespace if required
```

```shell
kubectl apply -f sm.yaml -n monitoring
```

## Verify Custom Metrics

```shell
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/default/pods/*/http_requests?selector=app%3Dsample-app-<your-name>
```

The output will be like this:-

```json
{"kind":"MetricValueList","apiVersion":"custom.metrics.k8s.io/v1beta1","metadata":{"selfLink":"/apis/custom.metrics.k8s.io/v1beta1/namespaces/default/pods/%2A/http_requests"},"items":[{"describedObject":{"kind":"Pod","namespace":"default","name":"sample-app-7cfb596f98-bkp9l","apiVersion":"/v1"},"metricName":"http_requests","timestamp":"2022-03-11T06:42:18Z","value":"33m","selector":null}]}
```

## HPA Setup

```yaml
kind: HorizontalPodAutoscaler
apiVersion: autoscaling/v2beta1
metadata:
  name: sample-app-<your-name>
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: sample-app-<your-name>
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Pods
    pods:
      metricName: http_requests
      targetAverageValue: 500m
```

```shell
kubectl apply -f hpa.yaml
```