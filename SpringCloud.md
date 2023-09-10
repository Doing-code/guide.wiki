# SpringCloud# SpringCloud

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

```pom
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

```pom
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

#### Nacos

#### OpenFeign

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