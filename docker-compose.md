## 简介
Docker Swarm 和 Docker Compose 一样，都是 Docker 官方容器编排项目，但不同的是，Docker Compose 是一个在单个服务器或主机上创建多个容器的工具，而 Docker Swarm 则可以在多个服务器或主机上创建容器集群服务。
Swarm 中一台主机就是一个节点（node），节点分为管理（ manager）和工作（worker）节点。
管理节点用于 Swarm 集群的管理。一个 Swarm 集群可以有多个管理节点，但只有一个管理节点可以成为 leader，leader 通过 raft 协议实现。

## 基本命令整理  
