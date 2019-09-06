# 使用Nacos作为服务注册发现组件
## 1.安装Nacos
下载地址：https://github.com/alibaba/nacos/releases

下载完成之后，解压。根据不同平台，执行不同命令，启动单机版Nacos服务之前可能你还需要配置一些...  
目录config下nacos-mysql.sql 在mysql执行，在application.properties添加db.url，db.url.0等等一些配置链接数据库。  
```
sh startup.sh -m standalone 启动Nacos（非集群） 
```
启动完成之后，访问：http://127.0.0.1:8848/nacos/，可以进入Nacos的服务管理页面，具体如下:

<img src="http://blog.didispace.com/images/pasted-138.png" width = "300" height = "120" alt="CSDN图标" />








账号密码默认：NACOS

## 服务提供者
### 第一步：创建一个Spring Boot应用，