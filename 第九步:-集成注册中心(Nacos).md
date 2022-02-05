### 第九步：集成注册中心( Nacos Config Center)

#### 1. 引入依赖
```xml
<!-- 配置中心 -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
<!-- 配置中心需要配置在bootstrap.yaml文件中,Spring Cloud 需要引入此配置才能使bootstrap.yaml生效 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

#### 2. 编写配置
```yaml

# 读取配置中心中对应的配置文件 ${prefix}-${spring.profiles.active}.${file-extension}
# prefix 默认为 spring.application.name 的值，也可以通过配置项 spring.cloud.nacos.config.prefix来配置。
# spring.profiles.active 即为当前环境对应的 profile，详情可以参考 Spring Boot文档。 注意：当 spring.profiles.active 为空时，对应的连接符 - 也将不存在，dataId 的拼接格式变成 ${prefix}.${file-extension}
# file-exetension 为配置内容的数据格式，可以通过配置项 spring.cloud.nacos.config.file-extension 来配置。目前只支持 properties 和 yaml 类型。
spring:
  application:
    name: cloud-user
  profiles:
    active: dev
  main:
    allow-circular-references: true
  cloud:
    nacos:
      config:
        server-addr: 192.168.174.11:8848
        file-extension: yaml
        namespace: 5f5b189f-1d18-4478-ad4e-e186e60310a8
        group: CLOUD_GROUP
```

#### 3. 配置文件自动更新  @RefreshScope
```text
@RefreshScope
该注解
```