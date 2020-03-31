## StatefulSet  
k8s的kind ：pod,ReplicationController，Deployment，Service ，StatefulSet  

* 无状态应用  
对于无状态应用，Deployment非常简单，Deployment认为一个应用的所有的pod都是一样的，他们之间没有顺序，也无所谓在那台宿主机上。需要扩容的时候就可以通过pod模板加入一个，需要缩容的时候就可以任意杀掉一个。但是实际应用中，往往pod和自己的数据是有紧密关联的，这样Deployment的部署形式就无法满足我们的需求，所以k8s在1.9版本中加入了StatefulSet。  

* 有状态应用
StatefulSet是Kubernetes提供的管理有状态应用的负载管理控制器API。在Pods管理的基础上，保证Pods的顺序和一致性。与Deployment一样，StatefulSet也是使用容器的Spec来创建Pod，与之不同StatefulSet创建的Pods在生命周期中会保持持久的标记（例如Pod Name）。  

* StatefulSet特性  
稳定且有唯一的网络标识符 当节点挂掉，既pod重新调度后其PodName和HostName不变，基于Headless Service来实现  
稳定且持久的存储  当节点挂掉，既pod重新调度能访问到相同的持久化存储，基于PVC实现  
有序、平滑的扩展、部署 即Pod是有顺序的  

## svc 滚动升级
svc发生变化话，使用 kubectl apply 会 新建一个新的svc，正常启动后，停止旧的。
保证服务持续。

## 扩容
Kubernetes通过HPA控制器，用于实现基本CPU使用率进行自动Pod扩容和缩容的功能。主要是对Master的Kube-controller-manager服务的--horizontal-pod-autoscaler-sync-period定义的时长（默认值为30s）,周期性地检测目标Pod的CPU使用率，并在满足条件时对ReplicationController或Deployment中的Pod副本数量进行调整。  
* 手动扩容(不需要HPA)：
例如：我们的 rc.yaml,目前设置的pod数是2，我们需要cpu50%时扩展为5个  
kubectl scale rc  --replicas=5 tomcatjava  

* HPA自动扩容  
原理：Metrics server搜集所有pod指标,Hpa通过api获取数据和rc定义的数量比较，不一致时发起scale操作。  
* 扩容指标  
* * Pod资源使用率：Pod级别的性能指标，通常是一个比率值，例如CPU使用率  
* * Pod自定义指标：Pod级别的性能指标，通常是一个数值，例如接收的请求数量  
* * Object自定义指标或外部自定义指标：通常是一个数值，需要容器应用以某种方式提供，例如通过HTTP URL“/metrics”提供，或者使用外部服务提供的指标采集URL。  

![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/HPA.png)
