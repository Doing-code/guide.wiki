# SpringCloud

分布式架构：根据业务功能对系统进行拆分，每个业务模块作为独立项目开发，称为一个服务。

微服务：微服务是一种经过良好架构设计的分布式架构方案，其架构特征如下：

- 单一职责：微服务拆分粒度更小，每个服务都对应唯一的业务能力，做到单一职责，避免重复业务开发。

## 实用篇

### 微服务治理

#### Eureka

##### 提供者与消费者

服务提供者：一次业务中，被其它微服务调用的服务。（提供接口给其它微服务）

服务消费者：一次业务中，调用其它微服务的服务。（调用其它微服务提供的接口）

##### Eureka原理分析

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_eureka原理分析.png)

- 服务提供者启动时向Eureka注册自己的信息。

- 消费者根据服务名称向Eureka拉取服务提供者信息。

- 服务消费者在调用多个提供者时采用负载均衡策略。

- 服务提供者每30s向Eureka发送心跳请求。

##### 搭建Eureka环境

- EurekaServer

1. 创建一个EurekaServer项目，引入依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
    <version>4.0.3</version>
</dependency>
```

2. 启动类添加`@EnableEurekaServer`注解。

3. 添加配置：

```yaml
server:
  port: 10086
spring:
  application:
    name: eurekaserver
eureka:
  client:
    server-url:
      # eureka集群地址
      defaultZone: http:localhost:10086/eureka/
```

- 服务注册

1. 在服务提供者的pom文件中添加依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    <version>4.0.3</version>
</dependency>
```

2. 启动类添加`@EnableEurekaClient`注解。

3. 添加配置：

```yaml
spring:
  application:
    name: userserver
eureka:
  client:
    server-url:
      # 注册中心地址，eureka集群地址
      defaultZone: http:localhost:10086/eureka/
```

- 服务发现

1. 引入`eureka-client`依赖。

2. 添加eureka配置。

3. 使用RestTemplate进行远程调用，并添加`@LoadBalanced`注册。

4. 使用服务提供者的服务名称远程调用。

Eureka采用的是定时拉取服务（pull），每隔30s从EurekaServer中拉取服务，但时效性较差，假设30s内有服务提供者不可用了呢？

#### Ribbon

Ribbon是Netflix发布的开源项目，主要功能是提供客户端的软件负载均衡算法和服务调用。Eureka服务的发现和调用就是用Ribbon实现的。

##### 负载均衡原理

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_ribbon负载均衡流程.png)

```Java
// Intercepts client-side HTTP requests
public interface ClientHttpRequestInterceptor {}

// 会拦截RestTemplate请求
// org.springframework.cloud.client.loadbalancer.LoadBalancerInterceptor
public class LoadBalancerInterceptor implements ClientHttpRequestInterceptor {

    public ClientHttpResponse intercept(final HttpRequest request, final byte[] body,
                final ClientHttpRequestExecution execution) throws IOException {
        final URI originalUri = request.getURI();

        // 获取服务名，如http://userservice/find的userservice
        String serviceName = originalUri.getHost();
        Assert.state(serviceName != null, "Request URI does not contain a valid hostname: " + originalUri);
        return this.loadBalancer.execute(serviceName, requestFactory.createRequest(request, body, execution)); 
    }
}

// org.springframework.cloud.netflix.ribbon.RibbonLoadBalancerClient
public class RibbonLoadBalancerClient implements LoadBalancerClient {

	public <T> T execute(String serviceId, LoadBalancerRequest<T> request) throws IOException {
        // 根据服务名称拉取服务列表
		ILoadBalancer loadBalancer = getLoadBalancer(serviceId);
        // 负载均衡，如随机、轮询等策略，默认ZoneAvoidanceRule策略
		Server server = getServer(loadBalancer);
		if (server == null) {
			throw new IllegalStateException("No instances available for " + serviceId);
		}
		RibbonServer ribbonServer = new RibbonServer(serviceId, server, isSecure(server,
				serviceId), serverIntrospector(serviceId).getMetadata(server));

		return execute(serviceId, ribbonServer, request);
	}
}
```

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_ribbon负载均衡流程_源码.png)

基本流程如下：
 
- 拦截我们的RestTemplate请求`http://userservice/user/1`

- RibbonLoadBalancerClient会从请求url中获取服务名称，也就是user-service

- DynamicServerListLoadBalancer根据user-service到eureka拉取服务列表

- eureka返回列表，`localhost:8081`、`localhost:8082`

- IRule利用内置负载均衡规则，从列表中选择一个，例如localhost:8081

- RibbonLoadBalancerClient修改请求地址，用localhost:8081替代userservice，得到`http://localhost:8081/user/1` ，发起真实请求

##### 负载均衡策略

负载均衡的规则都定义在IRule接口中，而IRule有很多不同的实现类：

| **内置负载均衡规则类**    | **规则描述**                                                 |
| ------------------------- | ------------------------------------------------------------ |
| RoundRobinRule            | 简单轮询服务列表来选择服务器。它是Ribbon默认的负载均衡规则。 |
| AvailabilityFilteringRule | 对以下两种服务器进行忽略：   （1）在默认情况下，这台服务器如果3次连接失败，这台服务器就会被设置为“短路”状态。短路状态将持续30秒，如果再次连接失败，短路的持续时间就会几何级地增加。  （2）并发数过高的服务器。如果一个服务器的并发连接数过高，配置了AvailabilityFilteringRule规则的客户端也会将其忽略。并发连接数的上限，可以由客户端的<clientName>.<clientConfigNameSpace>.ActiveConnectionsLimit属性进行配置。 |
| WeightedResponseTimeRule  | 为每一个服务器赋予一个权重值。服务器响应时间越长，这个服务器的权重就越小。这个规则会随机选择服务器，这个权重值会影响服务器的选择。 |
| **ZoneAvoidanceRule**     | 以区域可用的服务器为基础进行服务器的选择。使用Zone对服务器进行分类，这个Zone可以理解为一个机房、一个机架等。而后再对Zone内的多个服务做轮询。 |
| BestAvailableRule         | 忽略那些短路的服务器，并选择并发数较低的服务器。             |
| RandomRule                | 随机选择一个可用的服务器。                                   |
| RetryRule                 | 重试机制的选择逻辑                                           |

默认的实现就是ZoneAvoidanceRule，是一种轮询方案。

自定义负载策略（但一般使用默认即可）：

1. 实现IRule接口。自定义负载策略。

2. 替换默认负载策略：

```yaml
userservice: # 给某个微服务配置负载均衡规则，这里是userservice服务
  ribbon:
    NFLoadBalancerRuleClassName: com.netflix.loadbalancer.RandomRule # 负载均衡规则，根据自定义类的全类名而定
```

##### 饥饿加载

Ribbon默认是采用懒加载，即第一次访问时才会去创建LoadBalanceClient，请求时间会很长。
 
而饥饿加载则会在项目启动时创建，降低第一次访问的耗时，通过下面配置开启饥饿加载：
 
```yaml
ribbon:
  eager-load:
    enabled: true
    clients: userservice
```

#### Nacos注册中心

> Nacos首先是一个注册中心，其次还是一个配置中心。

##### 服务多级存储模型

一个**服务**可以有多个**实例**，例如user-service可以有:
 
- 127.0.0.1:8081

- 127.0.0.1:8082

- 127.0.0.1:8083
 
假如这些实例分布于全国各地的不同机房，例如：
 
- 127.0.0.1:8081，在上海机房

- 127.0.0.1:8082，在上海机房

- 127.0.0.1:8083，在杭州机房
 
Nacos就将同一机房内的实例 划分为一个**集群**。

user-service是服务，一个服务可以包含多个集群，如杭州、上海，每个集群下可以有多个实例，形成分级模型。如图：

![](https://github.com/Doing-code/guide/blob/main/image/服务多级存储模型.png)

服务调用尽可能选择本地集群的服务，跨集群调用延迟较高。当本地集群不可用时，再去访问其它集群。

###### 配置集群

添加集群配置：

```yaml
spring:
  cloud:
    nacos:
      server-addr: localhost:8848
      discovery:
        cluster-name: Shanghai # 集群名称
```

##### NacosRule负载均衡

1. 将服务提供者加入集群。

```yaml
spring:
  cloud:
    nacos:
      server-addr: localhost:8848
      discovery:
        cluster-name: HZ # 集群名称
```

2. 使用NacosRule替换默策略：NacosRule优先会寻找与自己同集群的服务，同集群内采用随机负载策略。

```yaml
userservice:
  ribbon:
    NFLoadBalancerRuleClassName: com.alibaba.cloud.nacos.ribbon.NacosRule # 负载均衡规则 
```

##### 服务实例的权重

实际部署中会出现这样的场景：服务器设备性能有差异，部分实例所在机器性能较好，另一些较差，我们希望性能好的机器承担更多的用户请求。
 
但默认情况下NacosRule是同集群内随机挑选，不会考虑机器的性能问题。因此，Nacos提供了权重配置来控制访问频率，权重越大则访问频率越高。如果权重修改为0，则该实例永远不会被访问。

在Nacos控制台修改服务示例的权重设置。权重值一般设置在0~1之间。

##### 环境隔离

Nacos提供了namespace来实现环境隔离功能。比如dev、test环境。两套环境需要两套配置，就可以使用namespace实现环境隔离。 
 
- nacos中可以有多个namespace

- namespace下可以有group、service等

- 不同namespace之间相互隔离，例如不同namespace的服务互相不可见。

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_nacos_namespace环境隔离.png)

在Nacos控制台新增一个namespace后，然后在配置文件中进行定义：

```yaml
spring:
  application:
    name: orderservice
  cloud:
    nacos:
      server-addr: localhost:8848
      discovery:
        cluster-name: Shanghai
        namespace: 492a7d5d-237b-46a1-a99a-fa8e98e4b0f9 # 命名空间，填ID
```

此时orderservice服务已经在dev环境，和test环境不互通。相应地，test环境的服务会访问不到dev环境的服务。

##### Nacos和Eureka的对比

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_nacos_注册中心分析.png)

Nacos和Eureka整体结构类似，服务注册、服务拉取、心跳等待，但是也存在一些差异：

- 心跳检测机制不同：

  - 如果服务是临时实例，则采用心跳检测。这个和Eureka相同。
  
  - 如果服务是永久实例，Nacos会主动询问。
  
- 服务发现：

  - Eureka采用定时拉取服务（pull）
  
  - Nacos采用pull+push，两者结合使用，当服务提供者变动时，nacos注册中心会主动推送变更消息给服务消费者。
  
Nacos的服务实例分为两种l类型：
 
- 临时实例：如果实例宕机超过一定时间，会从服务列表剔除，默认的类型。
 
- 非临时实例：如果实例宕机，不会从服务列表剔除，也可以叫永久实例。

配置一个服务实例为永久实例：
 
```yaml
spring:
  cloud:
    nacos:
      discovery:
        ephemeral: false # 设置为非临时实例
```

- Nacos与eureka的共同点

  - 都支持服务注册和服务拉取
  
  - 都支持服务提供者心跳方式做健康检测
 
- Nacos与Eureka的区别

  - Nacos支持服务端主动检测提供者状态：临时实例采用心跳模式，非临时实例采用主动检测模式
  
  - 临时实例心跳不正常会被剔除，非临时实例则不会被剔除
  
  - Nacos支持服务列表变更的消息推送模式，服务列表更新更及时
  
  - Nacos集群默认采用AP方式，当集群中存在非临时实例时，采用CP模式；Eureka采用AP方式

> CAP：一致性（Consistency）、可用性（Availability）、分区容错性（Partition tolerance）。

#### Nacos配置中心

Nacos除了可以做注册中心，同样可以做配置管理来使用。Nacos一方面可以将配置集中管理，另一方可以在配置变更时，及时通知微服务，实现配置的热更新。

##### 统一配置管理

先在Nacos控制台的配置管理中新增一个配置文件，Data ID的构成：[服务名称]-[profile].[后缀名]

微服务要拉取nacos中管理的配置，并且与本地的application.yml配置合并，才能完成项目启动。但如果尚未读取application.yml，又如何得知nacos地址呢？因此Spring引入了一种新的配置文件：bootstrap.yaml文件，会在application.yml之前被读取。

![](https://github.com/Doing-code/guide/blob/main/image/springcloud_nacos_配置读取步骤.png)

1. 引入nacos-config依赖

```xml
<!--nacos配置管理依赖-->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
    <version>2021.1</version>
</dependency>
```

2. 添加bootstrap.yaml文件，这个是引导文件，优先级高于application.yml：

```yaml
spring:
  application:
    name: userservice # 服务名称
  profiles:
    active: dev #开发环境，这里是dev 
  cloud:
    nacos:
      server-addr: localhost:8848 # Nacos地址
      config:
        file-extension: yaml # 文件后缀名
```

3. 可以通过`@Value`注解获取yaml的值。

这里会根据`spring.cloud.nacos.server-addr`获取nacos地址，再根据`${spring.application.name}-${spring.profiles.active}.${spring.cloud.nacos.config.file-extension}`作为文件id，来读取配置。

##### 配置热更新

我们最终的目的，是修改nacos中的配置后，微服务中无需重启即可让配置生效，也就是**配置热更新**。

要实现配置热更新，可以使用两种方式：

- 方式一：在`@Value`注入的变量所在类上添加注解`@RefreshScope`。

- 方式二：使用`@ConfigurationProperties`注解代替`@Value`注解。并将配置类注入到Spring容器中，通过对象调用属性的方式获取值。

```java
@Component
@Data
@ConfigurationProperties(prefix = "pattern")
public class PatternProperties {
    private String dateformat;
}

@Slf4j
@RestController
@RequestMapping("/user")
public class UserController {
 
    @Autowired
    private UserService userService;
 
    @Autowired
    private PatternProperties patternProperties;
 
    @GetMapping("now")
    public String now(){
        return LocalDateTime.now().format(DateTimeFormatter.ofPattern(patternProperties.getDateformat()));
    }
 
    // 略
}
```

##### 配置共享

微服务在启动时，会去nacos读取多个配置文件，例如：

- `[spring.application.name]-[spring.profiles.active].yaml`，例如：userservice-dev.yaml
 
- `[spring.application.name].yaml`，例如：userservice.yaml

而`[spring.application.name].yaml`不包含环境，因此可以被多个环境共享。userservice.yaml配置文件可以被userservice服务下的test、dev、prod环境读取。

##### 配置优先级

首先以`服务名-profile.yaml`为准（优先级最高），其次以`服务名.yaml`为准，最后是本地配置（优先级最低）。

##### 搭建Nacos集群

参考：`https://github.com/Doing-code/guide/blob/main/doc/nacos集群搭建.md`

#### OpenFeign

Feign是一个声明式的http客户端，官方地址：https://github.com/OpenFeign/feign，其作用就是帮助我们优雅的实现http请求的发送。

而OpenFeign是在Feign的基础上支持了SpringMVC的注解。因为 Feign 停更维护了，所以 Spring 官方需要推出了一个新的新的框架来对 Feign 功能进行升级和扩展。

整合了Ribbon（负载均衡组件）和 Hystix（服务熔断组件），不需要显示使用这两个组件。

OpenFeign支持Nacos注册中心的服务发现。从而实现服务调用。

1. 引入依赖

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
    <version>3.0.1</version>
</dependency>
```

2. 启动类添加`@EnableFeignClients`注解

3. 编写Feign客户端

```java
@FeignClient("userservice")
public interface UserClient {
    @GetMapping("/user/{id}")
    User findById(@PathVariable("id") Long id);
}
```

基于SpringMVC来声明远程调用信息，如：

```text
服务名称：userservice
请求方式：GET
请求路径：/user/{id}
请求参数：Long id
返回值类型：User
```

##### 自定义配置

Feign可以支持很多的自定义配置，如下表所示：
 
| 类型                   | 作用             | 说明                                                   |
| ---------------------- | ---------------- | ------------------------------------------------------ |
| **feign.Logger.Level** | 修改日志级别     | 包含四种不同的级别：NONE、BASIC、HEADERS、FULL         |
| feign.codec.Decoder    | 响应结果的解析器 | http远程调用的结果做解析，例如解析json字符串为java对象 |
| feign.codec.Encoder    | 请求参数编码     | 将请求参数编码，便于通过http请求发送                   |
| feign.Contract        | 支持的注解格式   | 默认是SpringMVC的注解                                  |
| feign.Retryer         | 失败重试机制     | 请求失败的重试机制，默认是没有，不过会使用Ribbon的重试 |
 
一般情况下，默认值就能满足我们使用，如果要自定义时，只需要创建自定义的@Bean覆盖默认Bean即可。

基于配置文件修改feign的日志级别可以针对单个服务：
 
```yaml
feign:  
  client:
    config: 
      userservice: # 针对某个微服务的配置
        loggerLevel: FULL #  日志级别 
```

也可以针对所有服务：

```yaml
feign:  
  client:
    config: 
      default: # 这里用default就是全局配置，如果是写服务名称，则是针对某个微服务的配置
        loggerLevel: FULL #  日志级别 
```

而日志的级别分为四种：

- NONE：不记录任何日志信息，这是默认值。

- BASIC：仅记录请求的方法，URL以及响应状态码和执行时间。

- HEADERS：在BASIC的基础上，额外记录了请求和响应的头信息。

- FULL：记录所有请求和响应的明细，包括头信息、请求体、元数据。

基于Java代码来修改日志级别，先声明一个类，然后声明一个Logger.Level的对象：
 
```java
public class DefaultFeignConfiguration  {
    @Bean
    public Logger.Level feignLogLevel(){
        return Logger.Level.BASIC; // 日志级别为BASIC
    }
}
```

如果要**全局生效**，将其放到启动类的@EnableFeignClients这个注解中：

```java
@EnableFeignClients(defaultConfiguration = DefaultFeignConfiguration .class) 
```

如果是**局部生效**，则把它放到对应的@FeignClient这个注解中：

```java
@FeignClient(value = "userservice", configuration = DefaultFeignConfiguration .class) 
```

##### Feign使用优化

Feign底层发起http请求，依赖于其它的框架。其底层客户端实现包括：
 
- URLConnection：默认实现，不支持连接池。
 
- Apache HttpClient ：支持连接池。
 
- OKHttp：支持连接池。

因此提高Feign的性能主要手段就是使用**连接池**代替默认的URLConnection。

使用Apache的HttpClient来演示：

1. 引入依赖

```xml
<!--httpClient的依赖 -->
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-httpclient</artifactId>
</dependency>
```

2. 修改配置文件

```yaml
feign:
  client:
    config:
      default: # default全局的配置
        loggerLevel: BASIC # 日志级别，BASIC就是基本的请求和响应信息
  httpclient:
    enabled: true # 开启feign对HttpClient的支持
    max-connections: 200 # 最大的连接数
    max-connections-per-route: 50 # 每个路径的最大连接数
```

在FeignClientFactoryBean中的loadBalance方法中进行验证即可。

##### 最佳实践

可以将需要暴露的RPC接口抽取为独立模块，并且把接口有关的POJO、默认的Feign配置都放到这个模块中，提供给所有消费者使用。

例如，将UserClient、User、Feign的默认配置都抽取到一个feign-api包中，所有微服务引用该依赖包，即可直接使用。

#### Gateway

### Docker

#### Docker原理

#### Docker使用

#### Dockerfile

#### DockerCompose

### 异步通信

#### 消费者限流

### 分布式搜索

#### DSL语法

#### HighLevelClient

#### 拼音搜索

#### 自动补全

#### 竞价排名

#### 地理搜索

#### 聚合统计

#### 分片集群

## 高级篇

### 微服务保护

#### 流量控制

#### 系统保护

#### 熔断降级

#### 服务授权

### 分布式事务

#### XA模式

#### TCC模式

#### AT模式

#### Saga模式

### 分布式缓存

#### 数据持久化

#### Redis主从集群

#### 哨兵机制

#### Redis分片集群

### 多级缓存

#### 多级缓存分层

#### Nginx缓存

#### Redis缓存

#### Canal数据同步

### 可靠消息服务

#### 消息三方确认

#### 惰性队列

#### 延迟队列

#### 镜像集群

#### 仲裁队列

## 面试篇

### Nacos源码

#### 服务发现原理

#### 服务注册原理

#### 心跳机制

#### Nacos、Eureka差异

### Sentinel源码

#### Sentinel滑动窗口算法

#### 令牌桶算法

#### 漏桶算法

### Redis热点问题

## 附录