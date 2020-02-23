## Dockerfile
1. 创建镜像(2种方式）  
1：Dockerfile构建(推荐)  
2：docker commit 提交容器为镜像(不推荐)  
2. 命令格式
Dockerfile 
默认放在代码的最上层，根目录  

* 基础镜像信息	FROM
* 维护者信息	MAINTAINER
* 镜像操作指令	RUN（执行命令）、COPY、ADD、EXPOSE（暴露端口）、WORKDIR、ONBUILD、USER、VOLUME（挂载）、ENV(环境变量)等
* 容器启动时执行指令	CMD、ENTRYPOINT  
3. Dockerfile实例  
`#基础镜像`  
`FROM centos:7  `  
`#作成者`  
`MAINTAINER zhang_jianghui <10150473zhang_jianghui@cn.tre-inc.com>  `  
`#变量定义  `  
`ENV LANG en_US.UTF-8  `  
`ENV TOMCAT_VERSION 8.5.47  `  
`ENV JDK_VERSION 1.8.0`  
`ENV CATALINA_HOME /opt/apache-tomcat-$TOMCAT_VERSION  `  
`ENV PATH $CATALINA_HOME/bin:$PATH  `  
`WORKDIR $CATALINA_HOME  `  
`#安装java  `  
`RUN yum -y install java-$JDK_VERSION-openjdk-devel && rm -rf /var/cache/yum/*  `  
`ENV JAVA_HOME /usr/lib/jvm/java-openjdk  `  
`#安装tomcat  `  
`RUN yum -y install wget  `  
`RUN cd /opt/ && wget "http://172.17.5.230/download/apache-tomcat-$TOMCAT_VERSION.tar.gz"  `  
`RUN cd /opt && tar -xf apache-tomcat-$TOMCAT_VERSION.tar.gz  `  
`RUN cd /opt && rm -rf apache-tomcat-$TOMCAT_VERSION.tar.gz  `  
`RUN chmod +x $CATALINA_HOME/bin/*.sh  `  
`COPY sales-promotion-api.war $CATALINA_HOME/webapps  `  
`#挂 host路径    `  
`VOLUME $CATALINA_HOME/webapps  `  
`VOLUME $CATALINA_HOME/logs  `  
`VOLUME $CATALINA_HOME/conf  `  
`#端口  `  
`EXPOSE 8080  `  
`#START 命令  `  
`CMD $CATALINA_HOME/bin/startup.sh && tail -F $CATALINA_HOME/logs/catalina.out `

* 注意：   
CMD和ENTRYPOINT都存在时，CMD的指令变成了ENTRYPOINT的参数，并且此CMD提供的参数会被 docker run 后面的命令覆盖
ENTRYPOINT ["echo","hello","i am"]
CMD ["docker"]   

4. Dockerfile运行  
* 生成镜像  
`docker build -t 镜像名 `
* 启动镜像  
`docker run -d --name tomcat `  
docker ps |grep 容器名  
* 进入容器  
`docker exec -it 容器id/容器名 bash`

* 挂载 VOLUME   
将容器内产生的log和数据，挂载到宿主机上，保存log，防止丢失  
`docker run -d --name tomcat8 -h tomcat8 -p 42000:8080 -v /home/admin/opt/tomcat/webapps:/opt/apache-tomcat-8.5.43/webapps tomcat8-jdk8`
