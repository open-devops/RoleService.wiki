TOMCAT和JETTY之间的讨论有很多，可以参照下面的link

https://webtide.com/why-choose-jetty/

但是当你要选择Jetty的时候，可以参照下面的代码来修改你的POM文件

#POM配置
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```
#Spring Boot 可以调整的配置
暂时可以参照下面的链接，以后详细讨论。

http://docs.spring.io/spring-boot/docs/current/reference/html/howto-embedded-servlet-containers.html