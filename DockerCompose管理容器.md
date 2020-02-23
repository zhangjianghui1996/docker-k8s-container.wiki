## DockerCompose  

docker-compose 是用来实现 docker 自动化的插件  
通过一个单独的docker-compose.yml模板文件（YAML 格式）来定义一组相关联的应用容器为一个项目（project）。  
安装：  
linux安装；  
windows版；  
查看是否成功：	
`docker-compose version`  


1. 示例：  
docker-compose.yml  
![](https://raw.githubusercontent.com/wiki/zhangjianghui1996/docker-k8s-container/compose_yaml.png)

2. 基本命令
* docker-compose up  启动所有服务
* docker-compose up -d  在后台所有启动服务
* docker-compose -f 指定使用的Compose模板文件，默认为docker-compose.yml，可以多次指定。
* 如：docker-compose -f docker-compose.yml up -d
* docker-compose ps  列出项目中目前的所有容器
* docker-compose stop   停止正在运行的容器，可以通过docker-compose start 再次启动
* docker-compose down  停用移除所有容器以及网络相关
* docker-compose logs  查看服务容器的输出
* docker-compose pull  拉取服务依赖的镜像
* docker-compose restart  重启项目中的服务。
* docker-compose rm  删除停止的服务
* docker-compose run  在指定容器上执行一个ping命令。
* docker-compose run ubuntu ping www.baidu.com
* docker-compose config   用来检查 docker-compose.yml 文件是否有语法问题，如果有返回错误原因。
* docker-compose exec SERVICES COMMAND  进入容器内部

volumes挂载  
宿主机的路径：容器内的路径  

