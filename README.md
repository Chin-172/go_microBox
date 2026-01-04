# MicroBox

## MQTT
![alt text](mqtt-intro.png)
### 概念
透過創建EMQX的服務及容器, 建立EMQX Broker服務以及讓不同IO映像連接至此服務中

### 流程 Program Flow
> 1. 部署一個EMQX Broker服務
> 2. 創建Service來暴露服務的端口
> 3. 建立IO Device模板來連接Service所暴露的端口


### 快速建立EMQX Broker
```yaml
# emqx-broker.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: emqx-standalone
spec:
  selector:
    matchLabels:
      app: emqx
  template:
      metadata:
        labels:
          app: emqx
      spec:
        containers:
        - name: emqx
          image: emqx/emqx:5.3.0
          ports:
          - containerPort: 1883
            name: mqtt-tcp
          - containerPort: 8083
            name: mqtt-ws
            
---

apiVersion: v1
kind: Service
metadata:
  name: emqx-svc
spec:
  selector:
    app: emqx
  ports:
  - name: mqtt-tcp
    port: 1883       # Port access within cluster
    targetPort: 1883 # Container Port
  - name: mqtt-ws
    port: 8083       # Port access within cluster
    targetPort: 8083 # Container Port
  type: NodePort # ClusterIP (default) ; NodePort ; LoadBalancer
```
### 啟用服務
```bash
kubectl apply -f emqx-operator.yaml
```

### 停用服務
```bash
kubectl delete emqx --all --all-namespaces
```
### 查看服務
```bash
kubectl describe svc emqx-svc
```


