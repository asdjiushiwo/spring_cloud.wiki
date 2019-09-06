# 使用Nacos作为服务注册发现组件
## 1.安装Nacos
下载地址：https://github.com/alibaba/nacos/releases

下载完成之后，解压。根据不同平台，执行不同命令，启动单机版Nacos服务之前可能你还需要配置一些...  
目录config下nacos-mysql.sql 在mysql执行，在application.properties添加db.url，db.url.0等等一些配置链接数据库。  
```
sh startup.sh -m standalone 启动Nacos（非集群） 
```
启动完成之后，访问：http://127.0.0.1:8848/nacos/，可以进入Nacos的服务管理页面，具体如下:

<img src="https://img-blog.csdnimg.cn/20190601010037271.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9mb3JlenAuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70" />  





账号密码默认：NACOS

## 服务提供者
### 第一步：创建一个Spring Boot应用，
### 第二步：编辑pom.xml，加入必要的依赖配置，比如：
```
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.0.5.RELEASE</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>Finchley.SR1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>0.2.2.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.2</version>
        <optional>true</optional>
    </dependency>
</dependencies>
```

### 第三步：创建应用主类，并实现一个HTTP接口：
@EnableDiscoveryClient开启Spring Cloud的服务注册与发现
### 第四步：配置服务名称和Nacos地址  
在application.yml中配置  
```
server:
  port: 8763
spring:
  application:
    name: nacos-consuer
  cloud:
    nacos:
      discovery:
        server-addr: 10.100.22.93:8848
```
启动之后到NACOS管理页面的服务管理--服务列表下已经有一个服务在注册中心中。  
这里会显示当前注册的所有服务，以及每个服务的集群数目、实例数、健康实例数。点击详情，我们还能看到每个服务具体的实例信息  

<img src="https://img-blog.csdnimg.cn/20190601010100848.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9mb3JlenAuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70" />  

### 第四步：服务调用 
nacos作为服务注册和发现组件时，在进行服务消费，可以选择RestTemplate和Feign等方式。这和使用Eureka和Consul作为服务注册和发现的组件是一样的，没有什么区别。这是因为spring-cloud-starter-alibaba-nacos-discovery依赖实现了Spring Cloud服务注册和发现的相关接口，可以和其他服务注册发现组件无缝切换。 

```
 @GetMapping("/test")
        public String test() {
            // 通过spring cloud common中的负载均衡接口选取服务提供节点实现接口调用
            ServiceInstance serviceInstance = loadBalancerClient.choose("alibaba-nacos-discovery-server");
            String url = serviceInstance.getUri() + "/hello?name=" + "didi";
            RestTemplate restTemplate = new RestTemplate();
            String result = restTemplate.getForObject(url, String.class);
         //url:http://nacos的服务名/接口路径/请求参数
            return "Invoke : " + url + ", return : " + result;
        }
```

