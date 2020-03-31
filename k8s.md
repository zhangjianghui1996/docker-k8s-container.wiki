# k8s 
## k8s 架构

1. master  
* 1、API Server(kube-apiserver)  
API Server是k8s的前端接口，各种客户端工具以及k8s其他组件可以通过它管理集群的各种资源。
* 2.Scheduler(kube-scheduler)  
scheduer负责决定将pod放在哪个node上运行。另外scheduler在调度时会充分考虑集群的架构，当前各个节点的负载，以及应用对高可用、性能、数据亲和性的需求。
* 3.Controller Manager(kube-controller-manager)  
负责管理集群的各种资源，保证资源处于预期的状态。
* 4.etcd  
负责保存k8s集群的配置信息和各种资源的状态信息，当数据发生变化时，etcd会快速的通知k8s相关组件。
* 5.pod网络  
pod要能够相互通信，k8s集群必须掌握pod网络，fannel是其中一个可选的方案。

2. worker  
* 1.kubelet  
是node的agent，当scheduler去确定在某个node上运行pod后，会将pod的具体配置信息发送给该节点的kubelet，kubelet会根据遮羞信息创建和运行容器，并向master报告运行状态。
* 2.kube-proxy  
每个node都会运行kube-proxy服务，外界通过service访问pod，kube-proxy负责将降访问service的TCP/UDP数据流转发到后端的容器。如果有多个副本，kube-proxy会实现负载均衡。
* 3.pod网络  
pod能能够互相通信，k8s集群必须部署pod网络，flannel是其中一个可以选择的方案


## 基本概念
* Pod:  
Pod是k8s应用程序的基本执行单元。是k8s的模型系统中可创建和部署的最小最简单的单元。kubernetes对象模型中最小的可部署的对象。一个Pod封装了一个应用程序的容器（有些情况是多个容器），存储资源，一个唯一的网络IP，和控制容器如何运行的选项。一个Pod中的所有容器共享同一个网络命名空间，包括IP地址和网络端口， 

## RC(Deployment)
Replication Controller为Kubernetes的一个核心内容，应用托管到Kubernetes之后，需要保证应用能够持续的运行，Replication Controller就是这个保证的key，主要的功能如下：
* 1：确保pod数量：它会确保Kubernetes中有指定数量的Pod在运行。如果少于指定数量的pod，Replication Controller会创建新的，反之则会删除掉多余的以保证Pod数量不变。  
* 2：确保pod健康：当pod不健康，运行出错或者无法提供服务时，Replication Controller也会杀死不健康的pod，重新创建新的。
弹性伸缩 ：在业务高峰或者低峰期的时候，可以通过Replication Controller动态的调整pod的数量来提高资源的利用率。同时，配置相应的监控功能（Hroizontal Pod Autoscaler），会定时自动从监控平台获取Replication Controller关联pod的整体资源使用情况，做到自动伸缩。  
* 3：滚动升级：滚动升级为一种平滑的升级方式，通过逐步替换的策略，保证整体系统的稳定，在初始化升级的时候就可以及时发现和解决问题，避免问题不断扩大。  
tomcat-rc.yaml

 



## 基本命令
* kubectl get cs 查看集群 
* kubectl get pod 查看各个节点




K8s创建configMap:  
参考：
基于文件：   
1.touch remind-config  
2.把要配置成configMap的数据放入remind-config  
3.执行命令：kubectl create cm remind-config --from-file=application.properties=./remind-config  


