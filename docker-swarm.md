## 简介
Docker Swarm 和 Docker Compose 一样，都是 Docker 官方容器编排项目，但不同的是，Docker Compose 是一个在单个服务器或主机上创建多个容器的工具，而 Docker Swarm 则可以在多个服务器或主机上创建容器集群服务。  
Swarm 中一台主机就是一个节点（node），节点分为管理（ manager）和工作（worker）节点。
管理节点用于 Swarm 集群的管理。一个 Swarm 集群可以有多个管理节点，但只有一个管理节点可以成为 leader，leader 通过 raft 协议实现。
## 环境配置
1. master节点初始化：docker swarm init
2. work节点加入：docker swarm join
3. master节点中查看所有集群节点：docker node ls

## 基本概念
1. task
 在Docker Swarm中，task是一个部署的最小单元，task与容器是一对一的关系。
2. services
  是指一组任务的集合，服务定义了任务的属性。
  服务有两种模式：replicated services 按照一定规则在各个工作节点上运行指定个数的任务。global services 每个工作节点上运行一个任务
3. stack
 stack是描述一系列相关services的集合。我们通过在一个YAML文件中来定义一个stack。

## 基本命令整理  
1. docker node 常用命令
* docker node ls #查看所有集群节点 
* docker node rm #删除某个节点（-f强制删除） 
* docker node inspect ##查看节点详情 
* docker node demote #节点降级，由管理节点降级为工作节点 
* docker node promote #节点升级，由工作节点升级为管理节点 
* docker node update #更新节点 
* docker node ps #查看节点中的 Task 任务
2. docker service 常用命令
* docker service create #部署服务
* docker service inspect #查看服务详情 
* docker service logs #产看某个服务日志 
* docker service ls #查看所有服务详情 
* docker service rm #删除某个服务（-f强制删除） 
* docker service scale #设置某个服务个数 
* docker service update #更新某个服务
3. docker stack常用命令
* docker stack deploy 部署新的堆栈或更新现有堆栈
* docker stack ls	列出现有堆栈
* docker stack ps	列出堆栈中的任务
* docker stack rm	删除一个或多个堆栈
* docker stack services  列出堆栈中的服务
## Demo
1. 发布：
docker stack deploy -c docker-compose.yml stack-demo
2. 某个node暂停服务
docker node update --availability drain 

