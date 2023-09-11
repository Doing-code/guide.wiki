# RocketMQ

> RocketMQ借鉴了Kafka

## RocketMQ入门

### 基本概念

- 消息：消息系统所传输信息的物理载体，是生产和消费数据的最小单位，每条消息必须属于某一个主题。

- 主题（topic）：topic表示一类消息的集合，每个主题包含若干条消息，每条消息只能属于一个主题，topic是RocketMQ进行消息订阅的基本单位。（Topic可以理解为一级分类）

  - 一个生产者可以同时发送多个Topic的消息，而一个消费者只对某个特定的Topic感兴趣，即只可以订阅和消费一个Topic的消息。
  
- 标签（Tag）：为消息设置的标签，用于同一主题下区分不同类型的消息。（Tag可以理解为二级分类）

  - 来自同一业务单元的消息，可以根据不同业务目的在同一主题下设置不同标签。消费者可以根据Tag实现对子主题的不同消费逻辑。
  
- 队列（Queue）:存储消息的物理实体。一个Topic中可以包含多个Queue，每个Queue中存放的就是该Topic的消息。一个Topic的Queue也被称为一个Topic中消息的分区（Partition）。

  - 一个Topic的Queue中的消息只能被一个消费者组中的一个消费者消费。一个Queue中的消息不允许同一个消费者组中的多个消费者同时消费。

- 消息标识（MessageId/Key）:RocketMQ中每个消息拥有唯一的MessageId，且可以携带具有业务标识的Key，以方便对消息的查询。

  - 不过需要注意的是，MessageId有两个：在生产者send()消息时会自动生成一个MessageId（msgId)，当消息到达Broker后，Broker也会自动生成一个MessageId(offsetMsgId)。msgId、offsetMsgId与key都称为消息标识。

  - msgId：由producer端生成，其生成规则为：producerIp + 进程pid + MessageClientIDSetter类的ClassLoader的hashCode + 当前时间 + AutomicInteger自增计数器
  
  - offsetMsgId：由broker端生成，其生成规则为：brokerIp + 物理分区的offset（Queue中的偏移量）
  
  - key：由用户指定的业务相关的唯一标识

### 系统架构

> 架构图来自RocketMQ官网

![](https://rocketmq.apache.org/zh/assets/images/RocketMQ%E9%83%A8%E7%BD%B2%E6%9E%B6%E6%9E%84-ee0435f80da5faecf47bca69b1c831cb.png)

RocketMQ 部署架构上主要分为四部分：

- 生产者 Producer：发布消息的角色。Producer通过 MQ 的负载均衡模块选择相应的 Broker 集群队列进行消息投递，投递的过程支持快速失败和重试。

- 消费者 Consumer：消息消费的角色。

  - 支持以推（push），拉（pull）两种模式对消息进行消费。
   
  - 同时也支持集群方式和广播方式的消费。
 
  - 提供实时消息订阅机制。
 
> 消费者组是同一类消费者的集合，这类Consumer消费的是同一个Topic类型的消息。
>
> 消费者组只能消费一个Topic的消息，不能同时消费多个Topic消息；一个消费者组中的消费者必须订阅完全相同的Topic
>
> 一个Topic类型的消息可以被多个消费者组同时消费。但一个消费者组只能消费一个Topic的消息。
 
- 名字服务器 NameServer：NameServer是一个简单的 Topic 路由注册中心，支持 Topic、Broker 的动态注册与发现。（可以理解为Kafka旧版本依赖的Zookeeper注册中心，但有所不同）

  主要包括两个功能：

  - **Broker管理**，NameServer接受Broker集群的注册信息并且保存下来作为路由信息的基本数据。然后提供心跳检测机制，检查Broker是否还存活；
  
  - **路由信息管理**，每个NameServer将保存关于 Broker 集群的整个路由信息和用于客户端查询的队列信息。Producer和Consumer通过NameServer就可以知道整个Broker集群的路由信息，从而进行消息的投递和消费。
  
  NameServer通常会有多个实例部署，各实例间相互不进行信息通讯。Broker是向每一台NameServer注册自己的路由信息，所以每一个NameServer实例上面都保存一份完整的路由信息。当某个NameServer因某种原因下线了，客户端仍然可以向其它NameServer获取路由信息。
  
- 代理服务器 Broker：Broker主要负责消息的存储、投递和查询以及服务高可用保证。（可以理解为Kafka的Broker）。Broker又可以搭建主从架构。

> 每个 Broker 与 NameServer 集群中的所有节点建立长连接，定时注册 Topic 信息到所有 NameServer。
>
> Producer 与 NameServer 集群中的其中一个节点建立长连接，定期从 NameServer 获取Topic路由信息，并向提供 Topic 服务的 Master 建立长连接，且定时向 Master 发送心跳。Producer 完全无状态。
>
> Consumer 与 NameServer 集群中的其中一个节点建立长连接，定期从 NameServer 获取 Topic 路由信息，并向提供 Topic 服务的 Master、Slave 建立长连接，且定时向 Master、Slave发送心跳。Consumer 既可以从 Master 订阅消息，也可以从Slave订阅消息。

  Broker Server的功能模块：
  
  - Remoting Module：整个Broker的实体，负责处理来自clients端的请求。而这个Broker实体则由以下模块构成。
  
  - Client Manager：客户端管理器。负责接收、解析客户端(Producer/Consumer)请求，管理客户端。例如，维护Consumer的Topic订阅信息。
  
  - Store Service：存储服务。提供方便简单的API接口，处理消息存储到物理硬盘和消息查询功能。
  
  - HA Service：高可用服务，提供Master Broker 和 Slave Broker之间的数据同步功能。
  
  - Index Service：索引服务。根据特定的Message key，对投递到Broker的消息进行索引服务，同时也提供根据Message Key对消息进行快速查询的功能。

#### 工作流程

1. 启动NameServer，NameServer启动后开始监听端口，等待Broker、Producer、Consumer连接。

2. 启动Broker时，Broker会与所有的NameServer建立并保持长连接，然后每30秒向NameServer定时发送心跳包。

3. 发送消息前，可以先创建Topic，创建Topic时需要指定该Topic要存储在哪些Broker上，当然，在创建Topic时也会将Topic与Broker的关系写入到NameServer中。不过，这个步骤是可选的，也可以在发送消息时自动创建Topic。

4. Producer发送消息，启动时先跟NameServer集群中的其中一台建立长连接，并从NameServer中获取路由信息，即当前发送的Topic消息的Queue与Broker的地址（IP+Port）的映射关系。然后根据算法策略从队选择一个Queue，与队列所在的Broker建立长连接从而向Broker发消息。当然，在获取到路由信息后，Producer会首先将路由信息缓存到本地，再每30秒从NameServer更新一次路由信息。

5. Consumer跟Producer类似，跟其中一台NameServer建立长连接，获取其所订阅Topic的路由信息，然后根据算法策略从路由信息中获取到其所要消费的Queue，然后直接跟Broker建立长连接，开始消费其中的消息。Consumer在获取到路由信息后，同样也会每30秒从NameServer更新一次路由信息。不过不同于Producer的是，Consumer还会向Broker发送心跳，以确保Broker的存活状态。

### 数据复制与刷盘策略

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_数据复制和刷盘策略.png)

#### 复制策略

复制策略是Broker的Master与Slave间的数据同步方式。分为同步复制与异步复制：

  - 同步复制：消息写入master后，master会等待slave同步数据成功后才向producer返回成功ACK。
  
  - 异步复制：消息写入master后，master立即向producer返回成功ACK，无需等待slave同步数据成功。

#### 刷盘策略

刷盘策略指的是broker中消息的落盘方式，即消息发送到broker内存后消息持久化到磁盘的方式。分为同步刷盘与异步刷盘：

- 同步刷盘：当消息持久化到broker的磁盘后才算是消息写入成功。

- 异步刷盘：当消息写入到broker的内存后即表示消息写入成功，无需等待消息持久化到磁盘。

  - 消息写入到Broker的内存，一般是写入到了PageCache。

  - 对于异步刷盘策略，消息会写入到Page Cache后立即返回成功ACK。但并不会立即做落盘操作，而是当PageCache到达一定量时会自动进行落盘。

### Broker集群模式

#### 单Master

只有一个broker（其本质上就不能称为集群）。这种方式也只能是在测试时使用，生产环境下不能使用，因为存在单点故障问题。

#### 多Master

broker集群仅由多个master构成，不存在Slave。同一Topic的各个Queue会平均分布在各个master节点上。

- 优点：配置简单，单个Master宕机或重启维护对应用无影响，在磁盘配置为RAID10时，即使机器宕机不可恢复情况下，由于RAID10磁盘非常可靠，消息也不会丢（异步刷盘丢失少量消息，同步刷盘一条不丢），性能最高；（基于Master配置了RAID磁盘阵列）

- 缺点：单台机器宕机期间，这台机器上未被消费的消息在机器恢复之前不可订阅（不可消费），消息实时性会受到影响。

#### 多Master多Slave模式-异步复制

broker集群由多个master构成，每个master又配置了多个slave。master与slave的关系是主备关系，即master负责处理消息的读写请求，而slave仅负责消息的备份与master宕机后的角色切换。

异步复制，即消息写入master成功后，master立即向producer返回成功ACK，无需等待slave同步数据成功。

该模式的最大特点之一是，当master宕机后slave能够自动切换为master。不过由于slave从master的同步具有短暂的延迟（毫秒级），所以当master宕机后，这种异步复制方式可能会存在少量消息的丢失问题。

#### 多Master多Slave模式-同步双写

该模式是多Master多Slave模式的同步复制实现。所谓同步双写，指的是消息写入master成功后，master会等待slave同步数据成功后才向producer返回成功ACK，即master与slave都要写入成功后才会返回成功ACK，也即双写。

该模式与异步复制模式相比，优点是消息的安全性更高，不存在消息丢失的情况。但单个消息的RT（响应时间）略高，从而导致性能要略低（大约低10%）。

## RocketMQ工作原理

### 消息的生产

#### 消息的生产过程

Producer可以将消息写入到某Broker中的某Queue中，其经历了如下过程：

1. Producer发送消息之前，会先向NameServer发出获取消息Topic的路由信息的请求。

2. NameServer返回该Topic的路由表及Broker列表。

3. Producer根据代码中指定的Queue选择策略，从Queue列表中选出一个队列，用于后续存储消息。

4. Producer对消息做一些特殊处理，例如，消息本身超过4M，则会对其进行压缩。

5. Producer向选择出的Queue所在的Broker发出RPC请求，将消息发送到选择出的Queue。

**路由表**：实际是一个Map，key为Topic名称，value是一个QueueData实例列表。QueueData并不是一个Queue对应一个QueueData，而是一个Broker中该Topic的所有Queue对应一个QueueData。即，只要涉及到该Topic的Broker，一个Broker对应一个QueueData。QueueData中包含brokerName。简单来说，路由表的key为Topic名称，value则为所有涉及该Topic的BrokerName列表。

> brokerName 可以理解为集群名称，类比Elasticsearch配置文件的`cluster.name: elasticsearch`
>
> 假设一个Topic（t1）在创建时设置了4个Queue（写队列），那么Topic的4个Queue构成一个QueueData。
>
> Topic假设在Broker1中，那么Broker1中的Topic对应一个QueueData（由4个Queue构成），假设Broker1处于集群名称为broker-a的集群中
>
> 则有路由表> t1 : broker-a

**Broker列表**：其实际也是一个Map。key为brokerName，value为BrokerData。一个brokerName名称相同的Master-Slave小集群对应一个BrokerData。BrokerData中包含brokerName及一个map。该map的key为brokerId，value为该broker对应的地址。brokerId为0表示该broker为Master，非0表示Slave。（可以理解为服务地址，服务发现）

#### Queue选择策略

对于无序消息，其Queue选择算法，也称为消息投递算法，常见的有两种：

- 轮询：默认选择算法。该算法保证了每个Queue中可以均匀的获取到消息。

> 该算法存在一个问题：由于某些原因，在某些Broker上的Queue可能投递延迟较严重。从而导致Producer的缓存队列中出现较大的**消息积压**，影响消息的投递性能。

- 最小投递延迟：该算法会统计每次消息投递的时间延迟，然后根据统计出的结果将消息投递到时间延迟最小的Queue。如果延迟相同，则采用轮询算法投递。

> 该算法也存在一个问题：消息在Queue上的分配不均匀。投递延迟小的Queue其可能会存在大量的消息。而**对该Queue的消费者压力会增大，降低消息的消费能力**，可能会导致MQ中**消息的堆积**。

### 消息的存储

RocketMQ中的消息存储在本地文件系统中，这些相关文件默认在当前用户主目录下的store目录中。

> abort：该文件在Broker启动后会自动创建，正常关闭Broker，该文件会自动消失。若在没有启动Broker的情况下，发现这个文件是存在的，则说明之前Broker的关闭是非正常关闭。
>
> checkpoint：其中存储着commitlog、consumequeue、index文件的最后刷盘时间戳
>
> commitlog：其中存放着commitlog文件，而消息是写在commitlog文件中的
>
> config：存放着Broker运行期间的一些配置数据
>
> consumequeue：其中存放着consumequeue文件，队列就存放在这个目录中
>
> index：其中存放着消息索引文件indexFile
>
> lock：运行期间使用到的全局资源锁

#### commitlog

该文件在源码中被命名为mappedFile。commitlog目录中存放着很多的mappedFile文件，当前Broker中的所有消息都是落盘到这些mappedFile文件中的。mappedFile文件大小为1G（小于等于1G），文件名由20位十进制数构成，表示当前文件的第一条消息的起始位移偏移量。

> 第一个文件名一定是20位0构成的。因为第一个文件的第一条消息的偏移量commitlog offset为0。
>
> 当第一个文件放满时，则会自动生成第二个文件继续存放消息。假设第一个文件大小是1073741820字节（1G = 1073741824字节），则第二个文件名就是00000000001073741824。
>
> 以此类推，第n个文件名应该是前n-1个文件大小之和。一个Broker中所有mappedFile文件的commitlog offset是连续的。

一个Broker中仅包含一个commitlog目录，所有的mappedFile文件都是存放在该目录中。无论当前Broker中存放着多少Topic的消息，这些消息都是被顺序写入到了mappedFile文件中的。这些消息在Broker中存放时并没有被按照Topic进行分类存放。

> mappedFile文件是顺序读写的文件，所有其访问效率很高。

##### 消息单元

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_消息单元.png)

mappedFile文件内容由一个个的消息单元构成。每个消息单元中包含消息总长度、消息的物理位置、消息体等近20余项消息相关属性。

消息单元中是包含Queue相关属性的。需要搞清楚意commitlog与queue间的关系是什么

> 一个mappedFile文件中第m+1个消息单元的commitlog offset偏移量：L(m+1) = L(m) + MsgLen(m) (m >= 0)

#### consumequeue

Consume Queue存储消息在Commit log中的偏移位置信息。

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_consumerqueue.png)

consumequeue文件是commitlog的索引文件，可以根据consumequeue定位到具体的消息。

每个consumequeue文件可以包含30w个索引条目，每个索引条目包含了三个消息重要属性：消息在mappedFile文件中的偏移量CommitLog Offset、消息长度、消息Tag的hashcode值。这三个属性占20个字节，所以每个文件的大小是固定的30w * 20字节。

一个consumequeue文件中所有消息的Topic一定是相同的。但每条消息的Tag可能是不同的。

#### 文件的读写

在RocketMQ中，无论是消息本身还是消息索引，都是存储在磁盘上的。

首先，RocketMQ对文件的读写操作是通过mmap零拷贝进行的，将对文件的操作转化为直接对内存地址进行操作，从而极大地提高了文件的读写效率。

其次，consumequeue中的数据是顺序存放的，还引入了PageCache的预读取机制，使得对consumequeue文件的读取几乎接近于内存读取，即使在有消息堆积情况下也不会影响性能。

而RocketMQ中可能会影响性能的是对commitlog文件的读取。因为对commitlog文件来说，读取消息时会产生大量的随机访问，而随机访问会严重影响性能。不过，如果选择合适的系统IO调度算法，比如设置调度算法为Deadline（采用SSD固态硬盘的话），随机读的性能也会有所提升。

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_文件读写.png)

##### 消息写入

一条消息进入到Broker后经历了以下几个过程才最终被持久化：

1. Broker根据queueId，获取到该消息对应索引条目（indexFile）要在consumequeue目录中的写入偏移量，即QueueOffset。

2. 将queueId、queueOffset等数据，与消息一起封装为消息单元。

3. 将消息单元写入到commitlog。

4. 同时，形成消息索引条目。

5. 将消息索引条目分发到相应的consumequeue。

##### 消息拉取

当Consumer来拉取消息时会经历以下几个步骤：

1. Consumer获取到其要消费消息所在Queue的**消费偏移量offset**，计算出其要消费消息的**消息offset**。

> 消费offset即消费进度，consumer对某个Queue的消费offset，即消费到了该Queue的第几条消息。消息offset = 消费offset + 1

2. Consumer向Broker发送拉取请求，其中会包含其要拉取消息的Queue、消息offset及消息Tag。

3. Broker计算在该consumequeue中的queueOffset。（queueOffset = 消息offset * 20字节）

4. 从该queueOffset处开始向后查找第一个指定Tag的索引条目。

5. 解析该索引条目的前8个字节，即可定位到该消息在commitlog中的commitlog offset

6. 从对应commitlog offset中读取消息单元，并发送给Consumer。

#### 与Kafka的对比

RocketMQ的很多思想来源于Kafka，比如其中的commitlog与consumequeue。

RocketMQ中的commitlog目录与consumequeue的结合就类似于Kafka中的partition分区目录。而mappedFile文件就类似于Kafka中的segment段。

- Kafka中的Topic的消息被分割为一个或多个partition。partition是一个物理概念，对应到系统上就是topic目录下的一个或多个目录。每个partition中包含的文件称为segment，是具体存放消息的文件。

- Kafka中消息存放的目录结构是：topic目录下有partition目录，partition目录下有segment文件。

- Kafka中没有二级分类标签Tag这个概念。且Kafka中无需索引文件。因为生产者是将消息直接写在了partition中的，消费者也是直接从partition中读取数据的。

### indexFile

除了通过通常的指定Topic进行消息消费外，RocketMQ还提供了根据key进行消息查询的功能。该查询是通过store目录中的index子目录中的indexFile进行索引实现的快速查询。当然，这个indexFile中的索引数据是在包含了key的消息被发送到Broker时写入的。如果消息中没有包含key，则不会写入。

> 可以理解为Kafka中的写入指定分区（待验证）

#### indexFile结构

每个Broker中会包含一组indexFile，每个indexFile都是以一个时间戳命名的（这个indexFile被创建时的时间戳）。每个indexFile文件由三部分构成：indexHeader，slots槽位，indexes索引数据。每个indexFile文件中包含500w个slot槽。而每个slot槽又可能会挂载很多的index索引单元。

在根据业务key进行查询时，查询条件除了key之外，还需要指定一个要查询的时间戳，表示要查询不大于该时间戳的最新的消息，即查询指定时间戳之前存储的最新消息。

indexFile文件是何时创建的？其创建的条件（时机）有两个：

- 当第一条带key的消息发送来后，系统发现没有indexFile，此时会创建第一个indexFile文件。

- 当一个indexFile中挂载的index索引单元数量超出2000w个时，会创建新的indexFile。

  - 当带key的消息发送到来后，系统会找到最新的indexFile，并从其indexHeader的最后4字节中读取到indexCount。若indexCount >= 2000w时，会创建新的indexFile。
  
由于可以推算出，一个indexFile的最大大小是：(40 + 500w * 4 + 2000w * 20)字节

```text
|-------------|-------|---------|
| indexHeader | slots | indexes |
|-------------|-------|---------|
```

1. indexHeader固定40个字节，其中存放着如下数据：（indexHeader结构示意图）

```text
|----------------|--------------|----------------|--------------|---------------|------------|
|     8 bytes    |     8 bytes  |      8 bytes   |    8 bytes   |     4 bytes   |   4 bytes  |
|----------------|--------------|----------------|--------------|---------------|------------|
| beginTimestamp | endTimestamp | beginPhyoffset | endPhyoffset | hashSlotCount | indexCount |
|----------------|--------------|----------------|--------------|---------------|------------|
```

- beginTimestamp：该indexFile中第一条消息的存储时间。

- endTimestamp：该indexFile中最后一条消息存储时间。

- beginPhyoffset：该indexFile中第一条消息在commitlog中的偏移量commitlog offset。

- endPhyoffset：该indexFile中最后一条消息在commitlog中的偏移量commitlog offset。

- hashSlotCount：已经填充有index的slot数量（并不是每个slot槽下都挂载有index索引单元，这里统计的是所有挂载了index索引单元的slot槽的数量）。

- indexCount：该indexFile中包含的索引单元个数（统计出当前indexFile中所有slot槽下挂载的所有index索引单元的数量之和）。

2. indexFile中最复杂的是Slots与Indexes间的关系。在实际存储时，Indexes是在Slots后面的，但为了便于理解，将它们的关系展示为如下形式：

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_slots与indexes关系结构示意图.png)

而key的hash值 % 500w的结果即为slot槽位，然后将该slot值修改为该index索引单元的indexNo，根据这个indexNo可以计算出该index单元在indexFile中的位置。

不过，该取模结果的重复率是很高的，为了解决该问题，在每个index索引单元中增加了preIndexNo，用于指定该slot中当前index索引单元的前一个index索引单元。

而slot中始终存放的是其下最新的index索引单元的indexNo，这样的话，只要找到了slot就可以找到其最新的index索引单元，而通过这个index索引单元就可以找到其之前的所有index索引单元。

> indexNo是一个在indexFile中的流水号，从0开始依次递增。即在一个indexFile中所有indexNo是依次递增的。indexNo在index索引单元中是没有体现的，其是通过indexes中依次数出来的。

3. index索引单元默认20个字节，其存放这以下四个属性：（index索引单元结构示意图）

```text
|---------|-----------|----------|------------|
| 4 bytes |  8 bytes  | 4 bytes  |  4 bytes   |
|---------|-----------|----------|------------|
| keyHash | phyOffset | timeDiff | preIndexNo |
|---------|-----------|----------|------------|
```

- keyHash：消息中指定的业务key的hash值。

- phyOffset：**当前key对应的消息在commitlog中的偏移量commitlog offset**。

- timeDiff：当前key对应消息的存储时间与当前indexFile创建时间的时间差。

- preIndexNo：当前slot下当前index索引单元的前一个index索引单元的indexNo。

#### 查询流程

计算指定消息key的slot槽位序号：`slot槽位序号 = key的hash % 500w`。

计算槽位序号为n的slot在indexFile中的起始位置：`slot(n)位置 = 40 + (n - 1) * 4`。

计算indexNo为m的index在indexFile中的位置：`index(m)位置 = 40 + 500w * 4 + (m - 1) * 20`。

> 40为indexFile中indexHeader的字节数；4为一个slot占用字节数；500w * 4 是所有slots所占的字节数。

具体查询流程如下：

![](https://github.com/Doing-code/guide/blob/main/image/根据key查询的流程.png)

### 消息的消费

消费者从Broker中获取消息的方式有两种：pull拉取方式和push推动方式。消费者组对于消息消费的模式又分为两种：集群消费Clustering和广播消费Broadcasting。

#### 消费类型

- pull

**Consumer主动从Broker中拉取消息**，主动权由Consumer控制。一旦获取了批量消息，就会启动消费过程。不过，该方式的实时性较弱，即Broker中有了新的消息时消费者并不能及时发现并消费。

- push

该模式下**Broker收到数据后会主动推送给Consumer**。该获取方式一般实时性较高。

该获取方式是典型的**发布-订阅**模式，即Consumer向其关联的Queue注册了监听器，一旦发现有新的消息到来就会触发回调的执行，回调方法是Consumer去Queue中拉取消息。而这些都是基于Consumer与Broker间的长连接的。长连接的维护是需要消耗系统资源的。

pull：需要应用去实现对关联Queue的遍历，实时性差；但便于应用控制消息的拉取。

push：封装了对关联Queue的遍历，实时性强，但会占用较多的系统资源。

#### 消费模式

- 广播消费

广播消费模式下，相同Consumer Group的每个Consumer实例都接收同一个Topic的全量消息。即每条消息都会被发送到Consumer Group中的每个Consumer。

- 集群消费

集群消费模式下，相同Consumer Group的每个Consumer实例平均分摊同一个Topic的消息。即每条消息只会被发送到Consumer Group中的某个Consumer。

##### 消息进度

- 广播模式：消费进度保存在consumer端。因为广播模式下consumer group中每个consumer都会消费所有消息，但它们的消费进度是不同。所以consumer各自保存各自的消费进度。

- 集群模式：消费进度保存在broker中。consumer group中的所有consumer共同消费同一个Topic中的消息，同一条消息只会被消费一次。消费进度会参与到了消费的负载均衡中，故消费进度是需要共享的。下图是broker中存放的各个Topic的各个Queue的消费进度。

#### Rebalance机制-(分区再平衡)

> 可以理解为Kafka中分区的再分配

Rebalance机制的前提是：集群消费。

Rebalance即再均衡，指的是，将⼀个Topic下的多个Queue在同⼀个Consumer Group中的多个Consumer间进行重新分配的过程。

Rebalance机制的本意是为了提升消息的并行消费能力。例如，⼀个Topic下5个队列，在只有1个消费者的情况下，这个消费者将负责消费这5个队列的消息。如果此时我们增加⼀个消费者，那么就可以给其中⼀个消费者分配2个队列，给另⼀个分配3个队列，从而提升消息的并行消费能力。

##### Rebalance限制

由于**⼀个队列最多分配给⼀个消费者**，因此当某个消费者组下的消费者实例数量大于队列的数量时，多余的消费者实例将分配不到任何队列。

##### Rebalance问题

Rebalance的在提升消费能力的同时，也带来一些问题：

- 消费暂停：在只有一个Consumer时，其负责消费所有队列；但是在新增了一个Consumer后会触发Rebalance的发生。此时原Consumer就需要暂停部分队列的消费，等到这些队列分配给新的Consumer后，这些暂停消费的队列才能继续被消费。

- 消费重复：Consumer 在消费新分配给自己的队列时，必须接着之前Consumer 提交的消费进度的offset继续消费。（但是在提交前进行了Rebalance，已经消费的消息又要在消费一次）然而默认情况下，offset是异步提交的，这个异步性导致提交到Broker的offset与Consumer实际消费的消息并不一致。这个不一致的差值就是可能会重复消费的消息。

- 消费突刺：由于Rebalance可能导致重复消费，如果需要重复消费的消息过多，或者因为Rebalance暂停时间过长从而导致积压了部分消息。那么有可能会导致在Rebalance结束之后瞬间需要消费很多消息。

##### Rebalance产生的原因

导致Rebalance产生的原因，无非就两个：**消费者所订阅Topic的Queue数量发生变化**，或**消费者组中消费者的数量发生变化**。

- Queue数量发生变化的场景：Broker扩容或缩容、Broker升级运维、Broker与NameServer间的网络异常、Queue扩容或缩容。

- 消费者数量发生变化的场景：Consumer Group扩容或缩容、Consumer升级运维、Consumer与NameServer间网络异常。

##### Rebalance过程

在Broker中维护着多个Map集合，这些集合中动态存放着当前Topic中Queue的信息、Consumer Group中Consumer实例的信息。一旦发现**消费者所订阅的Queue数量发生变化**，或**消费者组中消费者的数量发生变化**，立即向Consumer Group中的每个实例发出Rebalance通知。

> TopicConfigManager：key是topic名称，value是TopicConfig，TopicConfig中维护着该Topic中所有Queue的数据。
>
> ConsumerManager：key是Consumer Group Id，value是ConsumerGroupInfo。ConsumerGroupInfo中维护着该Group中所有Consumer实例数据。
>
> ConsumerOffsetManager：：key为Topic与订阅该Topic的Group的组合,即topic@group。value是一个内层Map。内层Map的key为QueueId，内层Map的value为该Queue的消费进度offset。

Consumer实例在接收到通知后会采用Queue分配算法自己获取到相应的Queue，即由Consumer实例自主进行Rebalance。

##### 与Kafka对比

> 可以参考：https://github.com/Doing-code/guide/blob/main/JavaGuide/Kafka.md#分区的分配以及再平衡

在Kafka中，一旦发现出现了Rebalance条件，Broker会调用Group Coordinator来完成Rebalance。Coordinator是Broker中的一个进程。Coordinator会在Consumer Group中选出一个Group Leader。由这个Leader根据自己所在组情况完成Partition分区的再分配。这个再分配结果会上报给Coordinator，并由Coordinator同步给Group中的所有Consumer实例。

Kafka中的Rebalance是由Consumer Leader完成的。而RocketMQ中的Rebalance是由**每个Consumer自身完成的**，Group中不存在Leader。

#### Queue分配策略

> 分区（Queue）: 消费者（Consumer）= 1:1；消费者（Consumer）: 分区（Queue）= 1:n

**一个Topic中的Queue只能由Consumer Group中的一个Consumer进行消费，而一个Consumer可以同时消费多个Queue中的消息**。那么Queue与Consumer间的配对关系是如何确定的，即Queue要分配给哪个Consumer进行消费，这是存在算法策略的。

常见的有四种策略。这些策略是通过在创建Consumer时的构造器传进去的。

##### 平均分配策略

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_平均分配策略.png)

该算法是要根据**avg = QueueCount / ConsumerCount** 的计算结果进行分配的。如果能够整除，则按顺序将avg个Queue逐个分配Consumer；如果不能整除，则将多余出的Queue按照Consumer顺序逐个分配。

##### 环形平均策略

环形平均算法是指，根据消费者的顺序，依次在由queue队列组成的环形图中逐个分配。

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_环形平均策略.png)

##### 一致性hash策略

![](https://github.com/Doing-code/guide/blob/main/image/rocketma_一致性hash策略.png)

该算法会将consumer的hash值作为Node节点存放到hash环上，然后将queue的hash值也放到hash环上，通过顺时针方向，距离queue最近的那个consumer就是该queue要分配的consumer。（会导致分配不均）

##### 同机房策略

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_同机房策略.png)

该算法会根据queue的部署机房位置和consumer的位置，过滤出当前consumer相同机房的queue。然后按照平均分配策略或环形平均策略对同机房queue进行进一步的分配。如果没有同机房queue，则按照平均分配策略或环形平均策略对所有queue进行分配。

##### 对比

一致性hash算法存在的问题：两种平均分配策略的分配效率较高，一致性hash策略的较低。因为一致性hash算法较复杂。另外，一致性hash策略分配的结果也很大可能上存在不平均的情况。

一致性hash算法存在的意义：其可以有效减少由于消费者组扩容或缩容所带来的大量的Rebalance。

一致性hash算法的应用场景：Consumer数量变化较频繁的场景。

![](https://github.com/Doing-code/guide/blob/main/image/rocketmq_queue分配策略对比.png)

#### 至少一次原则

RocketMQ有一个原则：每条消息必须要被成功消费一次。

那么什么是成功消费呢？Consumer在消费完消息后会向其消费进度记录器提交其消费消息的offset，offset被成功记录到记录器中，那么这条消费就被成功消费了。

什么是消费进度记录器？对于广播消费模式来说，Consumer本身就是消费进度记录器；对于集群消费模式来说，Broker是消费进度记录器。

### 订阅关系的一致性

> RocketMP官网：https://rocketmq.apache.org/zh/docs/4.x/bestPractice/07subscribe

订阅关系：一个消费者组订阅一个 Topic 的某一个 Tag，这种记录被称为订阅关系。

订阅关系一致：**同一个消费者组下所有消费者实例所订阅的Topic、Tag必须完全一致**。如果订阅关系（消费者组名-Topic-Tag）不一致，会导致消费消息紊乱，甚至消息丢失。

比如以下就是一个订阅关系不一致的案例，同消费组，但是两个消费者订阅的主题不一样。（虽然这样的操作是被允许的，但是业务上应该不允许吧）

```text
Group1      A       B
          TopicA   TopicB
          Tag2     Tag3
```

### offset管理

> 这里的offset指的是Consumer的消费进度offset。
>
> Kafka的实现是存入Zookeeper：__consumer_offsets 主题里面采用 key 和 value 的方式存储数据。key 是 group.id+topic+分区号，value 就是当前 offset 的值。

消费进度offset是用来记录每个Queue的不同消费组的消费进度的。根据消费进度记录器的不同，可以分为两种模式：本地模式和远程模式。

#### offset本地管理模式

当消费模式为**广播消费**时，offset使用本地模式存储。因为每条消息会被所有的消费者消费，每个消费者管理自己的消费进度，各个消费者之间不存在消费进度的交集。

Consumer在广播消费模式下offset相关数据以json的形式持久化到Consumer本地磁盘文件中，默认文件路径为当前用户主目录下的`.rocketmq_offsets/${clientId}/${group}/Offsets.json`。其中`${clientId}`为当前消费者id，默认为`ip@DEFAULT`；`${group}`为消费者组名称。

#### offset远程管理模式

当消费模式为集群消费时，offset使用远程模式管理。所有Cosnumer实例对消息采用的是均衡消费，所有Consumer共享Queue的消费进度。

Consumer在集群消费模式下offset相关数据以json的形式持久化到Broker磁盘文件中，文件路径为当前用户主目录下的`store/config/consumerOffset.json`。

Broker启动时会加载这个文件，并写入到一个双层Map（ConsumerOffsetManager）。外层map的key为topic@group，value为内层map。内层map的key为queueId，value为offset。当发生Rebalance时，新的Consumer会从该Map中获取到相应的数据来继续消费。

集群模式下offset采用远程管理模式，主要是为了保证Rebalance机制。

#### offset用途

消费者是如何从最开始持续消费消息的？消费者要消费的第一条消息的起始位置是用户自己通过`consumer.setConsumeFromWhere()`方法指定的。

在Consumer启动后，其要消费的第一条消息的起始位置常用的有三种，这三种位置可以通过枚举类型常量设置。这个枚举类型为ConsumeFromWhere。

```java
public enum ConsumeFromWhere {
    CONSUME_FROM_LAST_OFFSET,
    CONSUME_FROM_FIRST_OFFSET,
    CONSUME_FROM_TIMESTAMP;

    private ConsumeFromWhere() {
    }
}
```

- CONSUME_FROM_LAST_OFFSET：从queue的当前最后一条消息开始消费。（从最新的下一条数据开始读）

- CONSUME_FROM_FIRST_OFFSET：从queue的第一条消息开始消费。（从偏移量0处开始读）

- CONSUME_FROM_TIMESTAMP：从指定的具体时间戳位置的消息开始消费。这个具体时间戳是通过另外一个语句指定的。`consumer.setConsumeTimestamp("20210701080000")，格式：yyyyMMddHHmmss` 

当消费完一批消息后，Consumer会提交其消费进度offset给Broker，Broker在收到消费进度后会将其更新到那个双层Map（ConsumerOffsetManager）及consumerOffset.json文件中，然后向该Consumer进行ACK，而ACK内容中包含三项数据：当前消费队列的最小offset（minOffset）、最大offset（maxOffset）、及下次消费的起始offset（nextBeginOffset）。

#### 重试队列

当rocketMQ对消息的消费出现异常时，会将发生异常的消息的offset提交到Broker中的重试队列。系统在发生消息消费异常时会为当前的topic@group创建一个重试队列，该队列以`%RETRY%`开头，到达重试时间后进行消费重试。

#### offset位移

集群消费模式下，Consumer消费完消息后会向Broker提交消费进度offset，其提交方式分为两种：

- 同步提交：消费者在消费完一批消息后会向broker提交这些消息的offset，然后等待broker的成功响应。若在等待超时之前收到了成功响应，则继续读取下一批消息进行消费（从ACK中获取nextBeginOffset）。若没有收到响应，则会重新提交，直到获取到响应。而在这个等待过程中，消费者是阻塞的。其严重影响了消费者的吞吐量。

- 异步提交：消费者在消费完一批消息后向broker提交offset，但无需等待Broker的成功响应，可以继续读取并消费下一批消息。这种方式增加了消费者的吞吐量。但需要注意，broker在收到提交的offset后，还是会向消费者进行响应的。可能还没有收到ACK，此时Consumer会从Broker中直接获取nextBeginOffset。

### 消费幂等

### 消息堆积与消费延迟

### 消息的清理

## Rocket应用

## 源码篇

## 附录

### 页缓存

PageCache机制，页缓存机制，是OS对文件的缓存机制，用于加速对文件的读写操作。一般来说，程序对文件进行顺序读写的速度几乎接近于内存读写速度，主要原因是由于OS使用PageCache机制对读写访问操作进行性能优化，将一部分的内存用作PageCache。

- 写操作：OS会先将数据写入到PageCache中，随后会以异步方式由pdflush（page dirty flush)内核线程将Cache中的数据刷盘到物理磁盘。

- 读操作：若用户要读取数据，其首先会从PageCache中读取，若没有命中，则OS在从物理磁盘上加载该数据到PageCache的同时，也会顺序对其相邻数据块中的数据进行预读取。