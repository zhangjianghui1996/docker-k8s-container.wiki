# k8s 
K8s创建configMap:  
参考：
基于文件：  
1.touch remind-config  
2.把要配置成configMap的数据放入remind-config  
3.执行命令：kubectl create cm remind-config --from-file=application.properties=./remind-config  
