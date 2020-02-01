## 1.docker基础
参考网站：[菜鸟教程](https://www.runoob.com/docker/docker-tutorial.html)  
安装：略
### 基本概念：
1、
### 基础命令： 
* 列出所有的镜像：docker images 
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/docker_images.png)
* 获取下载一个新的镜像：docker pull [images名][:tag号]  
![docker pull](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/docker_pull.png)  
设置镜像标签: docker tag <image-id> <image-name:image-tag>  
删除镜像： docker rmi <image-id>  
使用容器生成新的镜像：  


* 使用dockerfile构建镜像
* 使用镜像启动一个容器  
`docker run -it ubuntu:v1 /bin/bash`  
参数说明：  
-i: 交互式操作。  
-t: 终端。
-d:后台运行  
ubuntu: ubuntu 镜像。
使用exit命令退出容器

* 查看正在运行的容器：docker ps [-l] 
查看所有的容器（正在运行，退出）：docker ps -a  
关闭容器：docker stop container-id  
退出容器：docker start container-id  
重启容器：docker restart container-id  
删除容器：docker rm container-id  
进入一个容器：docker exec -it container-id /bin/bash


cluster 集群 一个集群 
node 物理机 
pod  
docker 容器  
K8s创建configMap:   
基于文件：  
1.touch remind-config  
2.把要配置成configMap的数据放入remind-config   
3.执行命令：kubectl create cm remind-config  --from-file=application.properties=./remind-config  














