Welcome to the EMart wiki!
* Software    
 1.  [gitHub Desktop](https://desktop.github.com/) 
 1. [zenHub](https://github.com/marketplace/zenhub)    
 1. [Spring initializr](http://start.spring.io/)  
 1. [VSCode 1.43.2](https://code.visualstudio.com/Download)  
 1. [Spring initializr](http://start.spring.io/)  
 1. Spring Boot 2.2.6
 1. [nodejs](http://nodejs.cn/download/)  
 1. [jmeter](http://jmeter.apache.org/download_jmeter.cgi)  
 1. [git](https://git-scm.com/download/win)  


* 课程    
[Spring Cloud微服务实战教程](https://www.bilibili.com/video/BV1Bb411U7b5?from=search&seid=6533642705056137891)    
[Spring Cloud微服务实战：外卖订餐系统](https://www.bilibili.com/video/BV1W4411V7fu?from=search&seid=6533642705056137891)
https://angular.io/cli     
[持续集成 Jenkins 视频教程全集](https://www.bilibili.com/video/BV1At4113724?from=search&seid=3879865031593152522)
[windows下安装docker详细步骤](https://blog.csdn.net/vitaair/article/details/80894890)  
docker-machine  -s "D:\yuexu\docker" create --engine-registry-mirror=https://ssc7ek5h.mirror.aliyuncs.com -d virtualbox default
[docker部署mysql](https://www.cnblogs.com/wwzyy/p/8351564.html)  
[史上最简单的SpringCloud教程 | 第五篇: 服务网关(zuul)](https://www.jianshu.com/p/b34b05295235)  

* VScode相关插件
 1.Angular Snippets (Version 9)
 1.Angular Language Service
 1.Angular Files
 1.Debugger for Chrome

* create mysql docker container
  * docker run --name mysql -p 3307:3306 -e MYSQL_ROOT_PASSWORD=123456 -v /usr/local/docker/mysql/data:/var/lib/mysql -d mysql   
  * docker exec -it mysql  /bin/bash
  * mysql -uroot -p123456
  * use mysql
  * select user,host,plugin,authentication_string from user;
  * alter user 'root' @'localhost' identified with mysql_native_password by '123456';
  * alter user 'root' @'%' identified with mysql_native_password by '123456';
  * create database emart;

* jenkins
  * docker run -u root --rm -d -p 8000:8080 -p 40000:50000 -v jenkins-data:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkinsci/blueocean

* Start front end   
 ng serve --proxy-config proxy.conf.json