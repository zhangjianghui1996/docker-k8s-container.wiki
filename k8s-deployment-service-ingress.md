## deployment
尽管Pod是k8s应用程序的基本执行单元。但我们一般不会直接让cluster来管理Pod，而是用一个更高级的抽象对象来管理它们，就是deployment。
它的主要作用就是声明同时运行多少个pod的副本，如果一个Pod死掉了，它会自动重启一个新的Pod。
这一切只需要在配置文件中定义好就可以，不需要手动控制操作。  
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/deployment.png)
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/deploymentyaml.png)
## Service:  
作为网络服务的形式暴露运行在一组Pods上的应用程序的抽象方法。 
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/serviceyaml.png)
 
## Ingress:  
一个 API 对象，管理外部网络访问到cluster中service，比如http。  
![ingress,service,deployment关系](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/dsi.png)

![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/dsicode.png)