# MicroBox
![alt text](project-map.png)

MicroBox 模擬了在一個k8s的cluster 環境下, IoT 裝置的資源分配以及如何實現Node的規劃。在這專案中會模擬在實際環境下不同區域的IoT裝置如何透過MQTT 技術傳送數據至Server 中,並且在server 裡如何實現了資源監控以及定期備份的功能。

### 應用指南
專案中主要使用了k8s的幾個核心概念以及資源應用
1. Node <- 分別代表著現實環境中的地區
2. Pod <- 代表了各個主要角色的應用 (包括IoT Device, Prometheus, Grafana 以及 MQTT)
3. DaemonSet <- 以DeamonSet的概念優化建立Node時所需要的前置部署
4. StatefulSet <- 以StatefulSet的概念建立資料庫系統
5. Controller Operator <- 監控資源的變化以及建立排程工作
## 開始

### 啟用kubectl
```bash
minikube start
```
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


