## 1.docker基础
参考网站：[菜鸟教程](https://www.runoob.com/docker/docker-tutorial.html)  
### 环境安装
官方网址：  https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository  
linux安装：  
`sudo apt-get -y install docker-ce`

### 基本概念：
1、镜像（Image）  
   镜像是Docker容器的基石，容器是镜像的运行实例，有了镜像才能启动容器  
2、容器（Container）  
容器是Docker 的一个核心概念，Docker容器是镜像的运行实例，它在镜像已有的文件层上添加一                                            层可读写的文件曾，使得容器就像是一个动态的镜像。  
3、仓库（ Repository ）  
仓库是集中存放镜像的一种工具，可以方便镜像的存储，分发，更新等管理操作。当前最大的
Docker 仓库是Docker 官方的Docker Hub 。    

### 基础命令： 
* 列出所有的镜像：docker images 
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/docker_images.png)
* 获取下载一个新的镜像：docker pull [images名][:tag号]  
不加tag号默认下载最新的镜像latest  
![docker pull](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/docker_pull.png)  
* 设置镜像标签: docker tag <image-id> <image-name:image-tag>  
* 删除镜像： docker rmi image-id  
* 使用dockerfile构建镜像
* 使用镜像启动一个容器  
`docker run -itd ubuntu:v1 /bin/bash`  
参数说明：  
-i: 交互式操作。  
-t: 终端。
-d:后台运行  
ubuntu: ubuntu 镜像。
使用exit命令退出容器
* 查看正在运行的容器：docker ps [-l] 
* 查看所有的容器（正在运行，退出）：docker ps -a  
* 关闭容器：docker stop container-id  
* 退出容器：docker start container-id  
* 重启容器：docker restart container-id  
* 删除容器：docker rm container-id  
* 进去容器内部进行操作：docker exec -it container-id /bin/bash  
* 其他命令：  
![docker_cmd](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/docker_cmd.png)  
















