Kubernetes集群中，如果没有存储，所有pod中应用产生的数据都是临时的，pod挂掉，被rc重新拉起之后，以前产生的数据就丢掉了，这对有些场景是不可接受的，此时，外部存储就显得尤为重要。   

PersistentVolume(PV)：集群中的一块网络存储，是集群中的资源，可类比集群中的Node资源  
PersistentVolumeClaim(PVC) : 用户对存储的需求，可类比pod，pod消费node资源，PVC就消费PV资源。  

## 基本概念
1. Volume概念  
容器中的文件在磁盘上是临时存放的，这给容器中运行的特殊应用程序带来了一些问题。当容器重启的时候，文件都会丢失。
有时候一个pod中运行多个容器的时候，经常需要容器之间共享文件，因此出现了Volume这个对象。  
1. PV概念  
一个PV是集群中存储的一部分，被管理者提供或者由Storage Class动态提供。它是集群中的一种资源，就像node也是集群中的资源一样。PV是卷插件，就像卷集一样，但是它独立于任何使用它的pod，并且有自己的生命周期。  
1. PVC
PVC 是使用者发起的对存储的请求。它跟Pod类似，Pod消耗node资源，PVC消耗PV资源。可以请求特定的大小和访问模式。  
* ReadWriteOnce——该卷可以被单个节点以读/写模式挂载  
* ReadOnlyMany——该卷可以被多个节点以只读模式挂载  
* ReadWriteMany——该卷可以被多个节点以读/写模式挂  

创建  
kubectl create -f   tc-db-pv-1001  
kubectl create -f tc-db-pvc-1001  
查看  
kubectl get pv  
kubectl get pvc  

![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/Volume.png)
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/pvyaml.png)
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/pvcyaml.png)