# 初识Redis

## 认识NoSQL

| 维度         | SQL（关系型）                               | NoSQL（非关系型）                      |
| :----------- | :------------------------------------------ | :------------------------------------- |
| **数据结构** | 结构化，固定 Schema                         | 灵活，动态 Schema（文档/键值/图/列族） |
| **数据关联** | 支持复杂 JOIN 关联                          | 弱关联或不关联（图数据库除外）         |
| **查询方式** | 标准 SQL                                    | 各产品自有 API 或类 SQL 方言           |
| **事务特性** | ACID（强一致性）                            | BASE（最终一致性），但部分已支持 ACID  |
| **存储方式** | 主要存磁盘                                  | 主要存磁盘（缓存型如 Redis 存内存）    |
| **扩展性**   | 传统垂直扩展，现代分布式 SQL 也支持水平扩展 | 天然水平扩展（分片）                   |
| **典型产品** | MySQL、PostgreSQL、Oracle                   | MongoDB、Redis、Cassandra、Neo4j       |



## 认识Redis

Redis 诞生于 2009 年全称是 **Re**mote **Di**ctionary **S**erver，远程词典服务器，是一个基于内存的键值型 NoSQL 数据库

特征：

- 键值（key‑value）型，value 支持多种不同数据结构，功能丰富
- 单线程，每个命令具备原子性
- 低延迟，速度快（基于内存、IO 多路复用、良好的编码）
- 支持数据持久化
- 支持主从集群、分片集群
- 支持多语言客户端



## 安装Redis

### 准备工作

1. 创建目录结构用于挂载

在宿主机上（比如你的家目录下）创建这三个文件夹：

```bash
mkdir -p ~/redis/conf ~/redis/data ~/redis/init
```

2. 准备配置文件

新建一个 `redis.conf` 文件：

```bash
vim ~/redis/conf/redis.conf
```

然后把下面的**最简配置**复制进去（这已经够你学习用了）：

```properties
# 设置密码
requirepass 123456

# 开启 AOF 持久化（和你的 --appendonly yes 一个意思）
appendonly yes

# 允许所有 IP 连接（仅限学习环境）
bind 0.0.0.0

# 既然设了密码，建议关掉保护模式
protected-mode no

# 指定数据存放目录（容器内的 /data 映射到你主机的 data 文件夹）
dir /data

# 日志级别（方便看启动信息）
loglevel notice
```

其他常见配置

```properties
# 监听的端口
port 6379

# 工作目录，默认是当前目录，也就是运行redis-server时的命令，日志、持久化等文件会保存在这个目录
dir .

# 数据库数量，设置为1，代表只使用1个库，默认有16个库，编号0~15
databases 1

# 设置redis能够使用的最大内存
maxmemory 512mb

# 日志文件，默认为空，不记录日志，可以指定日志文件名
logfile "redis.log"
```



### docker安装

拉取镜像

```bash
docker pull redis:8.2
```

创建容器

```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  -v ~/redis/conf:/usr/local/etc/redis \
  -v ~/redis/data:/data \
  -v ~/redis/init:/docker-entrypoint-initdb.d \
  redis:8.2 \
  redis-server /usr/local/etc/redis/redis.conf
```



### 开机自启

我们也可以通过配置来实现开机自启。

首先，新建一个系统服务文件：

```sh
vi /etc/systemd/system/redis.service
```

内容如下：

```conf
[Unit]
Description=redis-server
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/bin/redis-server /usr/local/src/redis-6.2.6/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```



然后重载系统服务：

```sh
systemctl daemon-reload
```



现在，我们可以用下面这组命令来操作redis了：

```sh
# 启动
systemctl start redis
# 停止
systemctl stop redis
# 重启
systemctl restart redis
# 查看状态
systemctl status redis
```



执行下面的命令，可以让redis开机自启：

```sh
systemctl enable redis
```





# Redis客户端

安装完成Redis，我们就可以操作Redis，实现数据的CRUD了。这需要用到Redis客户端，包括：

- 命令行客户端
- 图形化桌面客户端
- 编程客户端



## Redis命令行客户端

Redis安装完成后就自带了命令行客户端：redis-cli，使用方式如下：

```sh
redis-cli [options] [commonds]
```

docker使用：

```bash
docker exec -it redis redis-cli
```

```bash
auth 密码
```

其中常见的options有：

- `-h 127.0.0.1`：指定要连接的redis节点的IP地址，默认是127.0.0.1
- `-p 6379`：指定要连接的redis节点的端口，默认是6379
- `-a 123321`：指定redis的访问密码 

其中的commonds就是Redis的操作命令，例如：

- `ping`：与redis服务端做心跳测试，服务端正常会返回`pong`

不指定commond时，会进入`redis-cli`的交互控制台：



## 图形化桌面客户端

GitHub上的大神编写了Redis的图形化桌面客户端，地址：https://github.com/uglide/RedisDesktopManager

不过该仓库提供的是RedisDesktopManager的源码，并未提供windows安装包。



在下面这个仓库可以找到安装包：https://github.com/lework/RedisDesktopManager-Windows/releases

解压缩后，运行安装程序即可安装：

安装完成后，在安装目录下找到rdm.exe文件：

双击即可运行：

点击左上角的`连接到Redis服务器`按钮：

在弹出的窗口中填写Redis服务信息：

点击确定后，在左侧菜单会出现这个链接：

点击即可建立连接了：

Redis默认有16个仓库，编号从0至15.  通过配置文件可以设置仓库数量，但是不超过16，并且不能自定义仓库名称。

如果是基于redis-cli连接Redis服务，可以通过select命令来选择数据库：

```sh
# 选择 0号库
select 0
```





# Redis命令

## Redis数据结构介绍

Redis 是一个 key‑value 的数据库，key 一般是 String 类型，不过 value 的类型多种多样：

| 类型      | 示例                    |
| --------- | ----------------------- |
| String    | hello world             |
| Hash      | {name: "Jack", age: 21} |
| List      | [A -> B -> C -> C]      |
| Set       | {A, B, C}               |
| SortedSet | {A: 1, B: 2, C: 3}      |
| GEO       | {A: (120.3, 30.5)}      |
| BitMap    | 0110110101110101011     |
| HyperLog  | 0110110101110101011     |



## Redis通用命令

通用指令是部分数据类型的，都可以使用的指令，常见的有：

- KEYS：查看符合模板的所有 key，**不建议在生产环境设备上使用**
- DEL：删除一个指定的 key
- EXISTS：判断 key 是否存在
- EXPIRE：给一个 key 设置有效期，有效期到期时该 key 会被自动删除
- TTL：查看一个 KEY 的剩余有效期

通过 help [command] 可以查看一个命令的具体用法，例如：

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260826204222697.png" alt="image-20260826204222697" style="zoom:50%;" />



## String类型

String 类型，也就是字符串类型，是 Redis 中最简单的存储类型。

其 value 是字符串，不过根据字符串的格式不同，又可以分为 3 类：

- string：普通字符串
- int：整数类型，可以做自增、自减操作
- float：浮点类型，可以做自增、自减操作

| KEY   | VALUE       |
| ----- | ----------- |
| msg   | hello world |
| num   | 10          |
| score | 92.5        |

### 常见命令

- SET：添加或者修改已经存在的一个 String 类型的键值对
- GET：根据 key 获取 String 类型的 value
- MSET：批量添加多个 String 类型的键值对
- MGET：根据多个 key 获取多个 String 类型的 value
- INCR：让一个整型的 key 自增 1
- INCRBY: 让一个整型的 key 自增并指定步长，例如：incrby num 2 让 num 值自增 2
- INCRBYFLOAT：让一个浮点类型的数字自增并指定步长
- SETNX：添加一个 String 类型的键值对，前提是这个 key 不存在，否则不执行
- SETEX：添加一个 String 类型的键值对，并且指定有效期



### key 的结构

Redis 的 key 允许有多个单词形成层级结构，多个单词之间用 ':' 隔开，格式如下： 项目名：业务名：类型:id

这个格式并非固定，也可以根据自己的需求来删除或添加词条。

例如我们的项目名称叫 heima，有 user 和 product 两种不同类型的数据，我们可以这样定义 key：

- user 相关的 key: heima:user:1
- product 相关的 key: heima:product:1

如果 Value 是一个 Java 对象，例如一个 User 对象，则可以将对象序列化为 JSON 字符串后存储：

| KEY             | VALUE                                       |
| --------------- | ------------------------------------------- |
| heima:user:1    | {"id": 1, "name": "Jack", "age": 21}        |
| heima:product:1 | {"id": 1, "name": "小米 11", "price": 4999} |





## Hash类型

Hash 类型，也叫散列，其 value 是一个无序字典，类似于 Java 中的 HashMap 结构。

String 结构是将对象序列化为 JSON 字符串后存储，当需要修改对象某个字段时很不方便：

|     KEY      |         VALUE         |
| :----------: | :-------------------: |
| heima:user:1 | {name:"Jack", age:21} |
| heima:user:2 | {name:"Rose", age:18} |

Hash 结构可以将对象中的每个字段独立存储，可以针对单个字段做 CRUD：

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260826213456657.png" alt="image-20260826213456657" style="zoom:50%;" />



### 常见命令

- HSET key field value：添加或者修改 hash 类型 key 的 field 的值
- HGET key field：获取一个 hash 类型 key 的 field 的值
- HMSET：批量添加多个 hash 类型 key 的 field 的值
- HMGET：批量获取多个 hash 类型 key 的 field 的值
- HGETALL：获取一个 hash 类型的 key 中的所有的 field 和 value
- HKEYS：获取一个 hash 类型的 key 中的所有的 field
- HVALS：获取一个 hash 类型的 key 中的所有的 value
- HINCRBY: 让一个 hash 类型 key 的字段值自增并指定步长
- HSETNX：添加一个 hash 类型的 key 的 field 值，前提是这个 field 不存在，否则不执行



## List类型

Redis 中的 List 类型与 Java 中的 LinkedList 类似，可以看做是一个双向链表结构。既可以支持正向检索和也可以支持反向检索

特征也与 LinkedList 类似：

- 有序
- 元素可以重复
- 插入和删除快
- 查询速度一般



### 常见命令

- LPUSH key element ... ：向列表左侧插入一个或多个元素
- LPOP key：移除并返回列表左侧的第一个元素，没有则返回 nil
- RPUSH key element ... ：向列表右侧插入一个或多个元素
- RPOP key：移除并返回列表右侧的第一个元素
- LRANGE key star end：返回一段角标范围内的所有元素
- BLPOP 和 BRPOP：与 LPOP 和 RPOP 类似，只不过在没有元素时等待指定时间，而不是直接返回 nil

![image-20260827085113000](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260827085113000.png)



### 思考

如何利用 List 结构模拟一个栈？

- 入口和出口在同一边
- 用 LPUSH + LPOP 或 RPUSH + RPOP

如何利用 List 结构模拟一个队列？

- 入口和出口在不同边
- 用 LPOP + RPUSH 或 LPUSH + RPOP

如何利用 List 结构模拟一个阻塞队列？

- 入口和出口在不同边
- 出队时采用 BLPOP 或 BRPOP





## Set类型

Redis 的 Set 结构与 Java 中的 HashSet 类似，可以看做是一个 value 为 null 的 HashMap。因为也是一个 hash 表，因此具备与 HashSet 类似的特征：

- 无序
- 元素不可重复
- 查找快
- 支持交集、并集、差集等功能



### 常见命令

**单个集合操作**

- SADD key member ... ：向 set 中添加一个或多个元素
- SREM key member ... : 移除 set 中的指定元素
- SCARD key： 返回 set 中元素的个数
- SISMEMBER key member：判断一个元素是否存在于 set 中
- SMEMBERS：获取 set 中的所有元素

**两个集合操作**

- SINTER key1 key2 ... ：求 key1 与 key2 的交集
- SDIFF key1 key2 ... ：求 key1 与 key2 的差集
- SUNION key1 key2 ..：求 key1 和 key2 的并集

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260827091350293.png" alt="image-20260827091350293" style="zoom: 33%;" />





## SortedSet类型

Redis 的 SortedSet 是一个可排序的 set 集合，与 Java 中的 TreeSet 有些类似，但底层数据结构却差别很大。SortedSet 中的每一个元素都带有一个 score 属性，可以基于 score 属性对元素排序，底层的实现是一个跳表（SkipList）加 hash 表。 SortedSet 具备下列特性：

- 可排序
- 元素不重复
- 查询速度快 因为 SortedSet 的可排序特性，经常被用来实现排行榜这样的功能



### 常见命令

- ZADD key score member：添加一个或多个元素到 sorted set，如果已经存在则更新其 score 值
- ZREM key member：删除 sorted set 中的一个指定元素
- ZSCORE key member：获取 sorted set 中的指定元素的 score 值
- ZRANK key member：获取 sorted set 中的指定元素的排名
- ZCARD key：获取 sorted set 中的元素个数
- ZCOUNT key min max：统计 score 值在给定范围内的所有元素的个数
- ZINCRBY key increment member：让 sorted set 中的指定元素自增，步长为指定的 increment 值
- ZRANGE key min max：按照 score 排序后，获取指定排名范围内的元素
- ZRANGEBYSCORE key min max：按照 score 排序后，获取指定 score 范围内的元素
- ZDIFF、ZINTER、ZUNION：求差集、交集、并集





# Redis的java客户端

在Redis官网中提供了各种语言的客户端，地址：https://redis.io/docs/latest/develop/clients/

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260827112640168.png" alt="image-20260827112640168" style="zoom:50%;" />



## Jedis

### 快速入门

1. 引入依赖：

```xml
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>6.0.0</version>
</dependency>
```

2. 建立连接

```java
private Jedis jedis;

@BeforeEach
void setUp() {
    // 建立连接
    jedis = new Jedis("192.168.150.101", 6379);
    // 设置密码
    jedis.auth("123321");
    // 选择库
    jedis.select(0);
}
```

3. 测试 string

```java
@Test
void testString() {
    // 插入数据，方法名称就是redis命令名称，非常简单
    String result = jedis.set("name", "张三");
    System.out.println("result = " + result);
    // 获取数据
    String name = jedis.get("name");
    System.out.println("name = " + name);
}
```

4. 释放资源

```java
@AfterEach
void tearDown() {
    // 释放资源
    if (jedis != null) {
        jedis.close();
    }
}
```



### 线程池

Jedis本身是线程不安全的，并且频繁的创建和销毁连接会有性能损耗，因此我们推荐大家使用Jedis连接池代替Jedis的直连方式

```java
public class JedisConnectionFactory {
    private static final JedisPool jedisPool;

    // 初始化
    static {
        // 配置连接池
        JedisPoolConfig poolConfig = new JedisPoolConfig();
        // 最大连接
        poolConfig.setMaxTotal(10);
        // 最大空闲连接
        poolConfig.setMaxIdle(8);
        // 最小空闲连接
        poolConfig.setMinIdle(0);
        // 最大等待时间
        poolConfig.setMaxWait(Duration.ofMillis(1000));
        // 创建连接池对象
        jedisPool = new JedisPool(poolConfig, "192.168.238.56", 6379, 1000, "123");
    }

    // 获取Jedis对象
    public Jedis getJedis() {
        return jedisPool.getResource();
    }
}
```





## SpringDataRedis

SpringData 是 Spring 中数据操作的模块，包含对各种数据库的集成，其中对 Redis 的集成模块就叫做 SpringDataRedis

官网地址：[Spring Data Redis](https://spring.io/projects/spring-data-redis)

- 提供了对不同 Redis 客户端的整合（Lettuce 和 Jedis）
- 提供了 RedisTemplate 统一 API 来操作 Redis
- 支持 Redis 的发布订阅模型
- 支持 Redis 哨兵和 Redis 集群
- 支持基于 Lettuce 的响应式编程
- 支持基于 JDK、JSON、字符串、Spring 对象的数据序列化及反序列化
- 支持基于 Redis 的 JDKCollection 实现



### 快速入门

SpringDataRedis 中提供了 **RedisTemplate 工具类**，其中封装了各种对 Redis 的操作

并且将不同数据类型的操作 API 封装到了不同的类型中：

|             API             |   返回值类型    |          说明           |
| :-------------------------: | :-------------: | :---------------------: |
| redisTemplate.opsForValue() | ValueOperations |  操作 String 类型数据   |
| redisTemplate.opsForHash()  | HashOperations  |   操作 Hash 类型数据    |
| redisTemplate.opsForList()  | ListOperations  |   操作 List 类型数据    |
|  redisTemplate.opsForSet()  |  SetOperations  |    操作 Set 类型数据    |
| redisTemplate.opsForZSet()  | ZSetOperations  | 操作 SortedSet 类型数据 |
|        redisTemplate        |                 |       通用的命令        |

SpringBoot 已经提供了对 SpringDataRedis 的支持，使用非常简单：

1. 引入依赖

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260827171503358.png" alt="image-20260827171503358" style="zoom:50%;" />

```xml
<!--Redis依赖-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<!--连接池依赖-->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

2. 配置文件

```yaml
spring:
  data:
    # redis配置
    redis:
      host: 192.168.238.56
      port: 6379
      password: ytlh202407
      lettuce:
        pool:
          max-active: 8 # 最大活跃连接数
          max-idle: 8 # 最大空闲连接数
          min-idle: 0 # 最小空闲连接数
          max-wait: 100 # 最长等待时间，单位ms
```

3. 注入RedisTemplate

```java
@Autowired
private RedisTemplate redisTemplate;
```

4. 编写测试

```java
@SpringBootTest
public class RedisTest {

    @Autowired
    private RedisTemplate redisTemplate;

    @Test
    void testString() {
        // 插入一条string类型数据
        redisTemplate.opsForValue().set("name", "李四");
        // 读取一条string类型数据
        Object name = redisTemplate.opsForValue().get("name");
        System.out.println("name = " + name);
    }
}
```



### 序列化方式

RedisTemplate可以接收任意Object作为值写入Redis，只不过写入前会把Object序列化为字节形式，默认采用的是JDK序列化，得到的结果是这样的：

![image-20260831093357441](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831093357441.png)

缺点：

1. 可读性差
2. 内存占用大



我们可以自定义RedisTemplate的序列化方式：

#### 方案一

```java
package com.guang.redis.config;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        // 创建RedisTemplate对象
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        // 设置连接工厂
        template.setConnectionFactory(factory);

        // 创建类型验证器
        PolymorphicTypeValidator ptv = BasicPolymorphicTypeValidator.builder()
                .allowIfBaseType(Object.class)  // 允许所有类型
                .build();
        // 创建JSON序列化工具
        GenericJacksonJsonRedisSerializer jsonRedisSerializer =
                GenericJacksonJsonRedisSerializer.builder()
                        .enableDefaultTyping(ptv)
                        .build();

        // 设置key的序列化
        template.setKeySerializer(RedisSerializer.string());
        template.setHashKeySerializer(RedisSerializer.string());
        // 设置value的序列化
        template.setValueSerializer(jsonRedisSerializer);
        template.setHashValueSerializer(jsonRedisSerializer);
        // 返回
        return template;
    }
}
```

添加类型使用：

```java
@Autowired
private RedisTemplate<String, Object> redisTemplate;
```

测试使用：

```java
@Test
public void testSaveUser() {
    redisTemplate.opsForValue().set("user:100", new User("muzimi", 18));
    User user = (User) redisTemplate.opsForValue().get("user:100");
    System.out.println("user = " + user);
}
```

结果：

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831100719321.png" alt="image-20260831100719321" style="zoom:50%;" />

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831100739689.png" alt="image-20260831100739689" style="zoom:50%;" />



#### 方案二

方案一中的JSON序列化方式可以满足我们的需求，但依然存在一些问题：

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831102029412.png" alt="image-20260831102029412" style="zoom:50%;" />

为了在反序列化是知道对象的类型，JSON序列化器会将**类的class类型**写入到json结果中，存入Redis，会带来**额外的内存开销**



为了节省内存空间，我们并不会使用 JSON 序列化器来处理 value，而是统一使用 String 序列化器，要求只能存储 String 类型的 key 和 value。当需要存储 Java 对象时，**手动完成**对象的序列化和反序列化

![image-20260831102325658](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831102325658.png)



**StringRedisTemplate**

Spring 默认提供了一个 StringRedisTemplate 类，它的 key 和 value 的序列化方式**默认就是 String 方式**

省去了我们自定义 RedisTemplate 的过程：

```java
@Autowired
private StringRedisTemplate stringRedisTemplate;
// JSON工具
private static final ObjectMapper mapper = new ObjectMapper();
@Test
void testStringTemplate() throws JsonProcessingException {
    // 准备对象
    User user = new User("虎哥", 18);
    // 手动序列化
    String json = mapper.writeValueAsString(user);
    // 写入一条数据到redis
    stringRedisTemplate.opsForValue().set("user:200", json);

    // 读取数据
    String val = stringRedisTemplate.opsForValue().get("user:200");
    // 反序列化
    User user1 = mapper.readValue(val, User.class);
    System.out.println("user1 = " + user1);
}
```



#### 总结

RedisTemplate 的两种序列化实践方案：

方案一：

1. 自定义 RedisTemplate
2. 修改 RedisTemplate 的序列化器为 GenericJackson2JsonRedisSerializer

方案二：

1. 使用 StringRedisTemplate
2. 写入 Redis 时，手动把对象序列化为 JSON
3. 读取 Redis 时，手动把读取到的 JSON 反序列化为对象



# 短信登录

## 基于Session实现登录

![image-20260831155126500](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260831155126500.png)



### 发送短信验证码

暂不实现第三方调用，采用日志模拟

```java
@Slf4j
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public Result sendCode(String phone, HttpSession session) {
        // 1. 校验手机号
        if (RegexUtils.isPhoneInvalid(phone)) {
            // 2. 如果不符合，返回错误信息
            return Result.fail("手机号格式无效");
        }
        // 3. 符合，生成验证码
        String code = RandomUtil.randomNumbers(6);
        // 4. 保存验证码到session
        session.setAttribute("code", code);
        // 5. 发送验证码
        log.info("发送短信验证码成功，验证码：{}", code);
        // 返回ok
        return Result.ok();
    }
}
```



### 登录和注册功能

```java
@Slf4j
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public Result login(LoginFormDTO loginForm, HttpSession session) {
        // 1. 校验手机号
        String phone = loginForm.getPhone();
        if (RegexUtils.isPhoneInvalid(phone)) {
            // 2. 如果不符合，返回错误信息
            return Result.fail("手机号格式无效");
        }
        // 2. 校验验证码
        Object cacheCode = session.getAttribute("code");
        String code = loginForm.getCode();
        // 3. 不一致，报错
        if (cacheCode == null || !cacheCode.toString().equals(code)) {
            return Result.fail("验证码错误");
        }
        // 4. 一致，根据手机号查询用户
        User user = query().eq("phone", phone).one();
        // 5. 判断用户是否存在
        if (user == null) {
            // 6. 不存在，创建新用户并保存
            createUserWithPhone(phone);
        }
        // 7. 保存用户信息到session中
        session.setAttribute("user", user);
        return Result.ok();
    }

    private void createUserWithPhone(String phone) {
        // 1. 创建用户
        User user = new User();
        user.setPhone(phone);
        user.setNickName(USER_NICK_NAME_PREFIX + RandomUtil.randomString(10));
        // 2. 保存用户
        save(user);
    }
}

```



### 登录校验

**拦截器**

```java
public class LoginInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1. 获取session
        HttpSession session = request.getSession();
        // 2. 获取session中的用户
        Object user = session.getAttribute("user");
        // 3. 判断用户是否存在
        if (user == null) {
            // 4. 不存在，拦截响应401
            response.setStatus(401);
            return false;
        }
        // 5. 存在，保存用户信息到ThreadLocal
        UserHolder.saveUser((UserDTO) user);
        // 6. 放行
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        // 移除用户
        UserHolder.removeUser();
    }
}

```

**配置拦截器**

```java
package com.hmdp.config;

import com.hmdp.interceptor.LoginInterceptor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class MvcConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoginInterceptor())
                .excludePathPatterns(
                        "/shop/**",
                        "/shop-type/**",
                        "/voucher/**",
                        "/upload/**",
                        "/blog/hot",
                        "/user/code",
                        "/user/login"
                );
    }
}
```

**线程变量**

```java
package com.hmdp.utils;

import com.hmdp.dto.UserDTO;

public class UserHolder {
    private static final ThreadLocal<UserDTO> tl = new ThreadLocal<>();

    public static void saveUser(UserDTO user){
        tl.set(user);
    }

    public static UserDTO getUser(){
        return tl.get();
    }

    public static void removeUser(){
        tl.remove();
    }
}
```



为了减少Tomcat内存占用，同时避免敏感信息传入前端

使用第三方依赖包hutool中的方法将User中的属性部分封装到UserDTO

```java
// 7. 保存用户信息到session中
session.setAttribute("user", BeanUtil.copyProperties(user, UserDTO.class));
return Result.ok();
```



### 集群的Session共享问题

session 共享问题：多台 Tomcat 并**不共享 session 存储空间**，当请求切换到不同 tomcat 服务时导致**数据丢失**的问题

session 的替代方案应该满足：

- 数据共享
- 内存存储
- key、value 结构

![image-20260901145912377](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260901145912377.png)





## 基于Redis实现共享Session登录

![image-20260901151617305](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260901151617305.png)



![image-20260901151643940](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260901151643940.png)



### 发送短信验证码

要点：

不再发给Session而是存入Redis

```java
@Slf4j
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public Result sendCode(String phone, HttpSession session) {
        // 1. 校验手机号
        if (RegexUtils.isPhoneInvalid(phone)) {
            // 2. 如果不符合，返回错误信息
            return Result.fail("手机号格式无效");
        }
        // 3. 符合，生成验证码
        String code = RandomUtil.randomNumbers(6);
        // 4. 保存验证码到Redis
        stringRedisTemplate.opsForValue().set(LOGIN_CODE_KEY + phone, code, LOGIN_CODE_TTL, TimeUnit.MINUTES);
        // 5. 发送验证码
        log.info("发送短信验证码成功，验证码：{}", code);
        // 返回ok
        return Result.ok();
    }
}
```



### 登录和注册功能

要点：

1. Redis获取验证码类型为String，相比Session返回的Object，非空判断无需.toString()方法
2. Redis存储UserDTO对象，先使用hutool中beanToMap方法将**对象转换为Map**后用putAll存储
3. stringRedisTemplate有一个特点：它的**key和value都是String类型**的，所以UserDTO中**long类型的id转换为String会报类型转换错误**，解决方案是利用beanToMap第二、三个参数将对象的值提前转成字符串在存入HashMap（见7.2）

```java
@Slf4j
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public Result login(LoginFormDTO loginForm, HttpSession session) {
        // 1. 校验手机号
        String phone = loginForm.getPhone();
        if (RegexUtils.isPhoneInvalid(phone)) {
            // 2. 如果不符合，返回错误信息
            return Result.fail("手机号格式无效");
        }
        // 3. 从Redis获取验证码校验
        String cacheCode = stringRedisTemplate.opsForValue().get(LOGIN_CODE_KEY + phone);
        String code = loginForm.getCode();
        // 4. 不一致，报错
        if (cacheCode == null || !cacheCode.equals(code)) {
            return Result.fail("验证码错误");
        }
        // 5. 一致，根据手机号查询用户
        User user = query().eq("phone", phone).one();
        // 6. 判断用户是否存在
        if (user == null) {
            // 不存在，创建新用户并保存
            createUserWithPhone(phone);
        }
        // 7. 保存用户信息到redis中
        // 7.1 随机生成token，作为登录令牌
        
        String token = UUID.randomUUID().toString();
        // 7.2 将User对象转为HashMap存储
        UserDTO userDTO = BeanUtil.copyProperties(user, UserDTO.class);
        Map<String, Object> userMap = BeanUtil.beanToMap(userDTO, new HashMap<>(),
                CopyOptions.create()
                        .ignoreNullValue()
                        .setFieldValueEditor((fieldName, fieldValue) -> fieldValue.toString()));
        // 7.3 存储
        String tokenKey = LOGIN_USER_KEY + token;
        stringRedisTemplate.opsForHash().putAll(tokenKey, userMap);
        // 7.4 设置token有效期
        stringRedisTemplate.expire(tokenKey, LOGIN_USER_TTL, TimeUnit.MINUTES);
        return Result.ok(token);
    }

    private void createUserWithPhone(String phone) {
        // 1. 创建用户
        User user = new User();
        user.setPhone(phone);
        user.setNickName(USER_NICK_NAME_PREFIX + RandomUtil.randomString(10));
        // 2. 保存用户
        save(user);
    }
}
```



### 登录校验

要点：

1. LoginInterceptor不是通过像@Component注解来构建的，所以里面的stringRedisTemplate无法通过spring自动注入，而创建它的配置类MvcConfig是通过@Configuration注解构建，所以可以先在这里面自动注入stringRedisTemplate，再作为**LoginInterceptor的构造函数参数来注入**到其中
2. 查询到的HashMap转为UserDTO对象用到hutool中的**fillBeanWithMap**，第三个参数指是否忽略转换过程中的异常
3. 不是固定30分钟的User对象有效期，而是**每次访问都重新刷新一遍有效期**，这部分功能在登录校验中可以实现

**配置类**

```java
@Configuration
public class MvcConfig implements WebMvcConfigurer {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoginInterceptor(stringRedisTemplate))
                .excludePathPatterns(
                        "/shop/**",
                        "/shop-type/**",
                        "/voucher/**",
                        "/upload/**",
                        "/blog/hot",
                        "/user/code",
                        "/user/login"
                );
    }
}

```

**拦截器**

```java
public class LoginInterceptor implements HandlerInterceptor {

    private StringRedisTemplate stringRedisTemplate;

    public LoginInterceptor(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1. 获取请求头中的token
        String token = request.getHeader("authorization");
        if (StrUtil.isBlank(token)) {
            // 不存在，拦截响应401
            response.setStatus(401);
            return false;
        }
        // 2. 基于token获取redis中的用户
        String key = LOGIN_USER_KEY + token;
        Map<Object, Object> userMap = stringRedisTemplate.opsForHash().entries(key);
        // 3. 判断用户是否存在
        if (userMap.isEmpty()) {
            // 4. 不存在，拦截响应401
            response.setStatus(401);
            return false;
        }
        // 5. 将查询到的HashMap数据转为UserDTO对象
        UserDTO userDTO = BeanUtil.fillBeanWithMap(userMap, new UserDTO(), false);
        // 6. 存在，保存用户信息到ThreadLocal
        UserHolder.saveUser(userDTO);
        // 7. 刷新token有效期
        stringRedisTemplate.expire(key, RedisConstants.LOGIN_USER_TTL, TimeUnit.MINUTES);
        // 8. 放行
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        // 移除用户
        UserHolder.removeUser();
    }
}

```



### 登录拦截器的优化

问题：

拦截器只拦截需要登录的路径，如果用户一直访问无需登录状态的页面，登录状态会失效

解决方案：

多加一个拦截器，第一个**拦截一切路径，负责刷新登录状态，不作拦截**

第二个拦截需要登录的路径，负责查询登录状态并据此判断是否拦截

![image-20260902190637768](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260902190637768.png)



要点：

1. 第一个刷新token拦截器获取到空的数据**直接放行**，交给后面拦截
2. 第二个拦截器不需要stringRedisTemplate和最后移除用户的工作了，在第一个拦截器做过了
3. 配置类中**.order**方法可以配置**拦截器的优先级，数字越低优先级越高**，也可以不使用.order，谁先配置谁先生效，即谁的代码在上面谁先生效

**RefreshTokenInterceptor**

```java
public class RefreshTokenInterceptor implements HandlerInterceptor {

    private StringRedisTemplate stringRedisTemplate;

    public RefreshTokenInterceptor(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1. 获取请求头中的token
        String token = request.getHeader("authorization");
        if (StrUtil.isBlank(token)) {
            return true;
        }
        // 2. 基于token获取redis中的用户
        String key = LOGIN_USER_KEY + token;
        Map<Object, Object> userMap = stringRedisTemplate.opsForHash().entries(key);
        // 3. 判断用户是否存在
        if (userMap.isEmpty()) {
            return true;
        }
        // 5. 将查询到的HashMap数据转为UserDTO对象
        UserDTO userDTO = BeanUtil.fillBeanWithMap(userMap, new UserDTO(), false);
        // 6. 存在，保存用户信息到ThreadLocal
        UserHolder.saveUser(userDTO);
        // 7. 刷新token有效期
        stringRedisTemplate.expire(key, RedisConstants.LOGIN_USER_TTL, TimeUnit.MINUTES);
        // 8. 放行
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        // 移除用户
        UserHolder.removeUser();
    }
}

```

**LoginInterceptor**

```java
public class LoginInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1. 判断是否需要拦截（ThreadLocal中是否有用户）
        if (UserHolder.getUser() == null) {
            // 拦截返回401
            response.setStatus(401);
            return false;
        }
        // 2. 如果有用户，则放行
        return true;
    }

}

```

**配置类**

```java
@Configuration
public class MvcConfig implements WebMvcConfigurer {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoginInterceptor())
                .excludePathPatterns(
                        "/shop/**",
                        "/shop-type/**",
                        "/voucher/**",
                        "/upload/**",
                        "/blog/hot",
                        "/user/code",
                        "/user/login"
                ).order(1);
        registry.addInterceptor(new RefreshTokenInterceptor(stringRedisTemplate))
                .addPathPatterns("/**").order(0);
    }
}

```







# 商户查询缓存

## 什么是缓存

缓存就是数据交换的缓冲区（称作Cache），是存贮数据的临时地方，一般读写性能较高

![image-20260902195719735](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260902195719735.png)

**作用与成本**

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260902195752026.png" alt="image-20260902195752026" style="zoom: 67%;" />





## 添加Redis缓存

![image-20260903170004876](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260903170004876.png)



```java
@Service
public class ShopServiceImpl extends ServiceImpl<ShopMapper, Shop> implements IShopService {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result queryById(Long id) {
        // 1. 从redis查询商铺缓存
        String ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
        // 2. 判断是否命中
        if (StrUtil.isNotBlank(ShopJson)) {
            // 3. 命中了，直接返回
            Shop shop = JSONUtil.toBean(ShopJson, Shop.class);
            return Result.ok(shop);
        }
        // 4. 未命中，根据id查询数据库
        Shop shop = getById(id);
        // 5. 不存在，返回错误信息
        if (shop == null) {
            return Result.fail("店铺不存在");
        }
        // 6. 存在，写入redis缓存
        stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(shop));
        // 7. 返回结果
        return Result.ok(shop);
    }
}
```



**练习 - 给商铺类型查询添加Redis缓存**

```java
@Service
public class ShopTypeServiceImpl extends ServiceImpl<ShopTypeMapper, ShopType> implements IShopTypeService {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result queryTypeList() {
        // 1. 查询redis缓存
        List<String> cachedJsonList = stringRedisTemplate.opsForList().range(CACHE_SHOP_TYPE_KEY, 0, -1);
        // 2. 如果缓存存在，返回缓存
        if (CollUtil.isNotEmpty(cachedJsonList)) {
            List<ShopType> list = cachedJsonList.stream()
                    .map(json -> JSONUtil.toBean(json, ShopType.class))
                    .collect(Collectors.toList());
            return Result.ok(list);
        }
        // 3. 如果缓存不存在，查询数据库
        List<ShopType> shopTypes = query().orderByAsc("sort").list();
        // 4. 如果数据库不存在，返回错误
        if (shopTypes == null) {
            return Result.fail("店铺类型不存在");
        }
        // 5. 如果数据库存在，将结果转为字符串存入redis
        List<String> jsonListToCache = shopTypes.stream().map(JSONUtil::toJsonStr).collect(Collectors.toList());
        stringRedisTemplate.opsForList().rightPushAll(CACHE_SHOP_TYPE_KEY, jsonListToCache);
        // 6. 返回结果
        return Result.ok(shopTypes);
    }
}
```





## 缓存更新策略

|              |                           内存淘汰                           |                           超时剔除                           |                   主动更新                   |
| :----------: | :----------------------------------------------------------: | :----------------------------------------------------------: | :------------------------------------------: |
|   **说明**   | 不用自己维护，利用Redis的内存淘汰机制，当内存不足时自动淘汰部分数据。下次查询时更新缓存。 | 给缓存数据添加TTL时间，到期后自动删除缓存。下次查询时更新缓存。 | 编写业务逻辑，在修改数据库的同时，更新缓存。 |
|  **一致性**  |                              差                              |                             一般                             |                      好                      |
| **维护成本** |                              无                              |                              低                              |                      高                      |

业务场景：

- 低一致性需求：使用内存淘汰机制。例如店铺类型的查询缓存
- 高一致性需求：主动更新，并以超时剔除作为兜底方案。例如店铺详情查询的缓存



### 主动更新策略

![image-20260904104812781](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260904104812781.png)

后面两种方案实现起来较为复杂，而且也找不到比较好的第三方组件，所以企业里一般选择第一种方案



### 考虑的问题

操作缓存和数据库时有三个问题需要考虑：

1. 删除缓存还是更新缓存？

- 更新缓存：每次更新数据库都更新缓存，无效写操作较多 ❌
- 删除缓存：**更新数据库时让缓存失效**，查询时再更新缓存 ✅

2. 如何保证缓存与数据库的操作的同时成功或失败？

- 单体系统，将缓存与数据库操作放在一个**事务**
- 分布式系统，利用 TCC 等分布式事务方案

3. 先操作缓存还是先操作数据库？

线程不安全的情况

![image-20260904105402924](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260904105402924.png)

两者都会出现线程不安全的情况，但是由于**Redis读写缓存的速度非常快，达到微妙级别，而数据库操作相对较慢**

数据库操作在微妙级别内完成的概率是极低的，所以二者相比

**先操作数据库，再删除缓存的方案更好**



### 案例

**给查询商铺的缓存添加超时剔除和主动更新的策略**

修改 ShopController 中的业务逻辑，满足下面的需求： 

① 根据 id 查询店铺时，如果缓存未命中，则查询数据库，将数据库结果写入缓存，并设置超时时间 

```java
stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(shop), CACHE_SHOP_TTL, TimeUnit.MINUTES);
```

② 根据 id 修改店铺时，先修改数据库，再删除缓存

```java
@Override
public Result update(Shop shop) {
    Long id = shop.getId();
    if (id == null) {
        return Result.fail("店铺id不能为空");
    }
    // 1. 更新数据库
    updateById(shop);
    // 2. 删除缓存
    stringRedisTemplate.delete(CACHE_SHOP_KEY + id);
    return Result.ok();
}
```





## 缓存穿透

**缓存穿透**是指客户端请求的数据在缓存中和数据库中都不存在，这样缓存永远不会生效，这些请求都会打到数据库

不断地发起这样的请求，会**给数据库带来巨大的压力**



### 解决方案

技术上常见的解决方案有两种，可以结合使用：

- 缓存空串
  - 优点：实现简单，维护方便
  - 缺点：
    - 额外的内存消耗
    - 可能造成短期的不一致
- 布隆过滤
  - 优点：内存占用较少，没有多余 key
  - 缺点：
    - 实现复杂
    - 存在误判可能

![image-20260904150150644](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260904150150644.png)

设计上的解决方案：

- 增强 id 的复杂度，避免被猜测 id 规律
- 做好数据的基础格式校验
- 加强用户权限校验



### 缓存空串

要点：

1. 存入的是空串""而不是null
2. "".equals(ShopJson)将**常量写在前面**可以避免由于ShopJson为Null抛出空指针错误

```java
@Service
public class ShopServiceImpl extends ServiceImpl<ShopMapper, Shop> implements IShopService {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result queryById(Long id) {
        // 1. 从redis查询商铺缓存
        String ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
        // 2. 判断是否命中
        if (StrUtil.isNotBlank(ShopJson)) {
            // 3. 命中了，直接返回
            Shop shop = JSONUtil.toBean(ShopJson, Shop.class);
            return Result.ok(shop);
        }
        // 判断命中的是否是空值，避免缓存穿透
        if ("".equals(ShopJson)) {
            return Result.fail("店铺不存在");
        }
        // 4. 未命中，根据id查询数据库
        Shop shop = getById(id);
        // 5. 不存在，返回错误信息
        if (shop == null) {
            // 将空值写入redis
            stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
            return Result.fail("店铺不存在");
        }
        // 6. 存在，写入redis缓存
        stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(shop), CACHE_SHOP_TTL, TimeUnit.MINUTES);
        // 7. 返回结果
        return Result.ok(shop);
    }
```





## 缓存雪崩

**缓存雪崩**是指在同一时段大量的缓存 key 同时失效或者 Redis 服务宕机，导致大量请求到达数据库，带来巨大压力。

![image-20260905154240678](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260905154240678.png)

解决方案：

- 给不同的 Key 的 TTL 添加随机值
- 利用 Redis 集群提高服务的可用性
- 给缓存业务添加降级限流策略
- 给业务添加多级缓存





## 缓存击穿

**缓存击穿问题**也叫热点 Key 问题，就是一个被**高并发访问**并且**缓存重建业务较复杂**的 key 突然失效了，无数的请求访问会在瞬间给数据库带来巨大的冲击

![image-20260905160115163](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260905160115163.png)

 

### 解决方案

常见的解决方案有两种：

- 互斥锁
- 逻辑过期

![image-20260905160154277](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260905160154277.png)



**优缺点**

| 解决方案 | 优点                                       | 缺点                                       |
| -------- | ------------------------------------------ | ------------------------------------------ |
| 互斥锁   | ・没有额外的内存消耗・保证一致性・实现简单 | ・线程需要等待，性能受影响・可能有死锁风险 |
| 逻辑过期 | ・线程无需等待，性能较好                   | ・不保证一致性・有额外内存消耗・实现复杂   |





### 互斥锁解决

需求：修改根据id查询商铺的业务，基于互斥锁方式来解决缓存击穿问题

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260905163900904.png" alt="image-20260905163900904" style="zoom:50%;" />



下面代码里的互斥锁并不是真正的互斥锁，而是根据需求我们自己模拟的

```java
// 互斥锁解决缓存击穿
    public Shop queryWithMutex(Long id) {
        String lockKey = "lock:shop:" + id;
        Shop shop = null;
        try {
            // 1. 从redis查询商铺缓存
            String ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
            // 2. 判断是否命中
            if (StrUtil.isNotBlank(ShopJson)) {
                // 3. 命中了，直接返回
                return JSONUtil.toBean(ShopJson, Shop.class);
            }
            // 判断命中的是否是空值，避免缓存穿透
            if ("".equals(ShopJson)) {
                return null;
            }

            // 4. 实现缓存重建
            // 4.1 获取互斥锁
            // 4.2 判断是否获取成功
            if (!tryLock(lockKey)) {
                // 4.3 获取失败，休眠一会儿
                Thread.sleep(50);
                return queryWithMutex(id);
            }
            // 4.4 获取成功，再次检测redis是否命中
            ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
            if (StrUtil.isNotBlank(ShopJson)) {
                // 4.5 命中了，返回结果
                return JSONUtil.toBean(ShopJson, Shop.class);
            }
            // 4.6 未命中，根据id查询数据库
            shop = getById(id);
            // 模拟重建的延时
            Thread.sleep(200);
            // 5. 不存在，返回错误信息
            if (shop == null) {
                // 将空值写入redis
                stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
                return null;
            }
            // 6. 存在，写入redis缓存
            stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(shop), CACHE_SHOP_TTL, TimeUnit.MINUTES);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } finally {
            // 7. 释放互斥锁
            unlock(lockKey);
        }
        // 8. 返回结果
        return shop;
    }

    // 获取互斥锁
    private boolean tryLock(String key) {
        Boolean flag = stringRedisTemplate.opsForValue().setIfAbsent(key, "1", 10, TimeUnit.SECONDS);
        return BooleanUtil.isTrue(flag);
    }

    // 释放互斥锁
    private void unlock(String key) {
        stringRedisTemplate.delete(key);
    }
```





### 逻辑过期解决

![image-20260906151147233](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260906151147233.png)



1. 由于要在原来的缓存数据中添加一个**过期时间的字段**，同时为了**减少对原代码的侵入性**，

   我们在/utils中创建一个**RedisData类**用于存放热点数据

   ```java
   @Data
   public class RedisData {
       private LocalDateTime expireTime;
       private Object data;
   }
   
   ```

2. 重建缓存工作封装成一个函数

   ```java
   // 添加商铺缓存到redis
   public void saveShopToRedis(Long id, Long expireSeconds) {
       // 1. 查询商铺数据
       Shop shop = getById(id);
       // 2. 封装逻辑过期时间
       RedisData redisData = new RedisData();
       redisData.setData(shop);
       redisData.setExpireTime(LocalDateTime.now().plusSeconds(expireSeconds));
       // 3. 写入Redis
       stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(redisData));
   }
   ```

3. 热点缓存数据实际永不过期，所以处理**缓存穿透的代码可以删去**

4. 反序列化JSON时，redisData.getData()返回的是一个Object对象，不固定对象类型是因为我们还要用redisData中的data存入其他的热点缓存；为了得到目标对象Shop，可以把返回的**Object强转成JSONObject类型**，其可以**作为参数传入JSONUtil.tobean()中的第一个参数，第二个参数即为目标对象的字节码.class**

5. 在成功获取互斥锁后，我们要进行**双重检查**：因为在 **判断未过期后  → 成功获取互斥锁前** 这个时间段，有可能**别的线程已经重建好热点缓存数据**了

6. 重建交由该线程创建的独立线程完成，使用**线程池**更安全、性能更高，**锁的销毁**也应该交由分出的独立线程销毁

   ```java
   @Service
   public class ShopServiceImpl extends ServiceImpl<ShopMapper, Shop> implements IShopService {
   
       @Autowired
       private StringRedisTemplate stringRedisTemplate;
   
       @Override
       public Result queryById(Long id) {
           // 缓存穿透
           // Shop shop = queryWithPassThrough(id);
   
           // 互斥锁解决缓存击穿
           // Shop shop = queryWithMutex(id);
   
           // 逻辑过期解决缓存击穿
           Shop shop = queryWithLogicalExpire(id);
           if (shop == null) {
               return Result.fail("店铺不存在");
           }
           return Result.ok(shop);
       }
   
       private static final ExecutorService CACHE_REBUILD_EXECUTOR = Executors.newFixedThreadPool(10);
   
       // 从redis中查询商铺缓存
       private Shop getShopFromRedis(Long id) {
           // 1. 从redis查询商铺缓存
           String ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
           // 2. 判断是否命中
           if (StrUtil.isBlank(ShopJson)) {
               // 3. 未命中，直接返回
               return null;
           }
           // 4. 命中了，需要先把json反序列化为对象
           RedisData redisData = JSONUtil.toBean(ShopJson, RedisData.class);
           JSONObject data = (JSONObject) redisData.getData();
           Shop shop = JSONUtil.toBean(data, Shop.class);
           return shop;
       }
   
   
       // 逻辑过期解决缓存击穿
       public Shop queryWithLogicalExpire(Long id) {
           // 1. 从redis查询商铺缓存
           Shop shop = getShopFromRedis(id);
           // 2. 判断是否命中
           if (shop == null) {
               // 3. 未命中，直接返回
               return null;
           }
           // 4. 获取过期时间
           String ShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
           RedisData redisData = JSONUtil.toBean(ShopJson, RedisData.class);
           LocalDateTime expireTime = redisData.getExpireTime();
           // 5. 判断是否过期
           if (expireTime.isAfter(LocalDateTime.now())) {
               // 5.1 未过期，直接返回店铺信息
               return shop;
           }
   
           // 5.2 已过期，需要缓存重建
           // 6. 缓存重建
           // 6.1 获取互斥锁
           String lockKey = LOCK_SHOP_KEY + id;
           // 6.2 判断是否获取锁成功
           if (tryLock(lockKey)) {
               // 双重检查：再次验证是否真的需要重建
               String newShopJson = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);
               RedisData newRedisData = JSONUtil.toBean(newShopJson, RedisData.class);
               if (newRedisData.getExpireTime().isAfter(LocalDateTime.now())) {
                   JSONObject newData = (JSONObject) newRedisData.getData();
                   Shop newShop = JSONUtil.toBean(newData, Shop.class);
                   return newShop;
               }
   
               // 确实需要重建
               CACHE_REBUILD_EXECUTOR.submit(() -> {
                   try {
                       // 重建缓存
                       saveShopToRedis(id, 20L);
                   } catch (Exception e) {
                       throw new RuntimeException(e);
                   } finally {
                       // 8. 释放锁
                       unlock(lockKey);
                   }
               });
           }
           // 6.4 获取锁失败，返回过期的店铺信息
           return shop;
       }
   
       // 添加商铺缓存到redis
       public void saveShopToRedis(Long id, Long expireSeconds) throws InterruptedException {
           // 1. 查询商铺数据
           Shop shop = getById(id);
           // 模拟重建缓存的延时
           Thread.sleep(200);
           // 2. 封装逻辑过期时间
           RedisData redisData = new RedisData();
           redisData.setData(shop);
           redisData.setExpireTime(LocalDateTime.now().plusSeconds(expireSeconds));
           // 3. 写入Redis
           stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(redisData));
       }
   
   
   ```

   





## 缓存工具封装

基于 StringRedisTemplate 封装一个**缓存工具类**，满足下列需求： 

✓ 方法 1：将任意 Java 对象序列化为 json 并存储在 string 类型的 key 中，并且可以设置 TTL 过期时间 

✓ 方法 2：将任意 Java 对象序列化为 json 并存储在 string 类型的 key 中，并且可以**设置逻辑过期时间**，用于处理缓存击穿问题 

✓ 方法 3：根据指定的 key 查询缓存，并反序列化为指定类型，利用**缓存空值的方式解决缓存穿透**问题 

✓ 方法 4：根据指定的 key 查询缓存，并反序列化为指定类型，需要**利用逻辑过期解决缓存击穿**问题



### 要点

1. 由于要缓存的**对象类型不确定**且ID类型可能为Long或String等其他类型，所以返回值和ID采用**泛型**
2. 数据库查询的逻辑方法不确定，所以交由调用者编写，作为参数传入



### Function<T, R>

`Function<ID, R>` 是 Java 8 引入的**函数式接口**，位于 `java.util.function` 包中

```
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);  // 唯一的抽象方法
}
```

- **T（ID）**：输入参数的类型
- **R（R）**：返回结果的类型
- **apply(T t)**：执行函数逻辑的方法



### 具体代码实现

```java
@Component
public class CacheClient {

    private final StringRedisTemplate stringRedisTemplate;

    public CacheClient(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

	// 方法1
    public void set(String key, Object value, Long time, TimeUnit unit) {
        stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(value), time, unit);
    }

	// 方法2
    public void setWithLogicalExpire(String key, Object value, Long time, TimeUnit unit) {
        // 设置逻辑过期
        RedisData redisData = new RedisData();
        redisData.setData(value);
        redisData.setExpireTime(LocalDateTime.now().plusSeconds(unit.toSeconds(time)));
        // 写入redis
        stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(redisData));
    }

    // 方法3 - 缓存空串解决缓存穿透
    public <R, ID> R queryWithPassThrough(
            String keyPrefix, ID id, Class<R> type, Function<ID, R> dbFallback, Long time, TimeUnit unit) {
        String key = keyPrefix + id;
        // 1. 从redis查询缓存
        String json = stringRedisTemplate.opsForValue().get(key);
        // 2. 判断是否命中
        if (StrUtil.isNotBlank(json)) {
            // 3. 命中了，直接返回
            return JSONUtil.toBean(json, type);
        }
        // 判断命中的是否是空值，避免缓存穿透
        if ("".equals(json)) {
            return null;
        }
        // 4. 未命中，根据id查询数据库
        R r = dbFallback.apply(id);
        // 5. 不存在，返回错误信息
        if (r == null) {
            // 将空值写入redis
            stringRedisTemplate.opsForValue().set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
            return null;
        }
        // 6. 存在，写入redis缓存
        this.set(key, r, time, unit);
        // 7. 返回结果
        return r;
    }

    private static final ExecutorService CACHE_REBUILD_EXECUTOR = Executors.newFixedThreadPool(10);

    // 方法4 - 逻辑过期解决缓存击穿
    public <R, ID> R queryWithLogicalExpire(
            String keyPrefix, ID id, Class<R> type, Function<ID, R> dbFallback, Long time, TimeUnit unit) {
        String key = keyPrefix + id;
        // 1. 从redis查询缓存
        String json = stringRedisTemplate.opsForValue().get(key);
        // 2. 判断是否命中
        if (json == null) {
            // 3. 未命中，直接返回
            return null;
        }
        // 4. 命中，需要先把json反序列化为对象
        RedisData redisData = JSONUtil.toBean(json, RedisData.class);
        R r = JSONUtil.toBean((JSONObject) redisData.getData(), type);
        LocalDateTime expireTime = redisData.getExpireTime();
        // 5. 判断是否过期
        if (expireTime.isAfter(LocalDateTime.now())) {
            // 5.1 未过期，直接返回缓存对象
            return r;
        }

        // 5.2 已过期，需要缓存重建
        // 6. 缓存重建
        // 6.1 获取互斥锁
        String lockKey = LOCK_SHOP_KEY + id;
        // 6.2 判断是否获取锁成功
        if (tryLock(lockKey)) {
            // 双重检查：再次验证是否真的需要重建
            String newJson = stringRedisTemplate.opsForValue().get(key);
            RedisData newRedisData = JSONUtil.toBean(newJson, RedisData.class);
            if (newRedisData.getExpireTime().isAfter(LocalDateTime.now())) {
                JSONObject newData = (JSONObject) newRedisData.getData();
                return JSONUtil.toBean(newData, type);
            }

            // 确实需要重建
            CACHE_REBUILD_EXECUTOR.submit(() -> {
                try {
                    // 查询数据库
                    R r1 = dbFallback.apply(id);
                    // 写入redis
                    this.setWithLogicalExpire(key, r1, time, unit);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                } finally {
                    // 8. 释放锁
                    unlock(lockKey);
                }
            });
        }
        // 6.4 获取锁失败，返回过期的店铺信息
        return r;
    }

    // 获取互斥锁
    private boolean tryLock(String key) {
        Boolean flag = stringRedisTemplate.opsForValue().setIfAbsent(key, "1", 10, TimeUnit.SECONDS);
        return BooleanUtil.isTrue(flag);
    }

    // 释放互斥锁
    private void unlock(String key) {
        stringRedisTemplate.delete(key);
    }
}

```



### 服务层调用

一行代码即可，简单凝练

```java
@Service
public class ShopServiceImpl extends ServiceImpl<ShopMapper, Shop> implements IShopService {

    @Autowired
    private CacheClient cacheClient;

    @Override
    public Result queryById(Long id) {
        // 缓存空串解决缓存穿透
        /*Shop shop = cacheClient
                .queryWithPassThrough(CACHE_SHOP_KEY, id, Shop.class, this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES);
*/

        // 逻辑过期解决缓存击穿
        Shop shop = cacheClient
                .queryWithLogicalExpire(CACHE_SHOP_KEY, id, Shop.class, this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES);
        
        if (shop == null) {
            return Result.fail("店铺不存在");
        }
        return Result.ok(shop);
    }
}
```







# 布隆过滤器

## 🎯 布隆过滤器 + 空对象缓存 双重防护

---

## 1️⃣ 引入依赖

### Google
```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>31.1-jre</version>
</dependency>
```

### 或者Redisson
```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
    <version>3.24.3</version>
</dependency>
```

---

## 2️⃣ 布隆过滤器配置类

### 方案一：使用 Guava 本地布隆过滤器（推荐，性能最高）

```java
import com.google.common.hash.BloomFilter;
import com.google.common.hash.Funnels;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import javax.annotation.PostConstruct;
import java.nio.charset.Charset;

@Configuration
public class BloomFilterConfig {
    
    // 布隆过滤器：预计存储 100万 个店铺ID，误判率 1%
    private BloomFilter<String> bloomFilter;
    
    @Bean
    public BloomFilter<String> bloomFilter() {
        // 参数：字符集编码，预计插入数量，期望误判率
        bloomFilter = BloomFilter.create(
            Funnels.stringFunnel(Charset.forName("UTF-8")),
            1000000,  // 预计插入 100万 条数据
            0.01      // 误判率 1%
        );
        return bloomFilter;
    }
    
    @PostConstruct
    public void initBloomFilter() {
        // 项目启动时，将数据库所有存在的店铺ID加载到布隆过滤器
        // 注意：这里需要注入 ShopService 或 ShopMapper
        // 实际项目中建议异步加载，或者定时任务更新
        System.out.println("开始初始化布隆过滤器...");
        // 伪代码：从数据库加载所有店铺ID
        // List<Long> allShopIds = shopService.getAllIds();
        // for (Long id : allShopIds) {
        //     bloomFilter.put(String.valueOf(id));
        // }
        System.out.println("布隆过滤器初始化完成！");
    }
}
```

---

## 3️⃣ 改造你的 Service（核心代码）

```java
@Service
public class ShopServiceImpl extends ServiceImpl<ShopMapper, Shop> implements IShopService {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    
    @Autowired
    private BloomFilter<String> bloomFilter;  // 注入布隆过滤器

    @Override
    public Result queryById(Long id) {
        String key = CACHE_SHOP_KEY + id;
        String shopIdStr = String.valueOf(id);
        
        // ============ 第一层：布隆过滤器拦截 ============
        // 如果布隆过滤器说"不存在"，那一定不存在（100%准确）
        if (!bloomFilter.mightContain(shopIdStr)) {
            // 直接返回，不查缓存也不查数据库
            return Result.fail("店铺不存在");
        }
        // 注意：如果布隆过滤器说"存在"，可能误判（1%概率），需要继续查缓存和数据库
        
        // ============ 第二层：Redis 缓存 ============
        String shopJson = stringRedisTemplate.opsForValue().get(key);
        
        // 1. 判断是否命中空对象（防止穿透）
        if ("".equals(shopJson)) {
            return Result.fail("店铺不存在");
        }
        
        // 2. 判断是否命中正常数据
        if (StrUtil.isNotBlank(shopJson)) {
            Shop shop = JSONUtil.toBean(shopJson, Shop.class);
            return Result.ok(shop);
        }
        
        // ============ 第三层：查询数据库 ============
        // 走到这里说明：布隆过滤器说存在，但缓存未命中（可能是首次查询，或者缓存已过期）
        Shop shop = getById(id);
        
        if (shop == null) {
            // 数据库不存在（正常情况下布隆过滤器不应该放行不存在的ID）
            // 但为了防止布隆过滤器误判导致缓存穿透，这里依然要缓存空对象
            stringRedisTemplate.opsForValue().set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
            return Result.fail("店铺不存在");
        }
        
        // ============ 第四层：写入缓存 ============
        stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(shop), CACHE_SHOP_TTL, TimeUnit.MINUTES);
        return Result.ok(shop);
    }
    
    // ============ 新增店铺时更新布隆过滤器 ============
    @Override
    public Result saveShop(Shop shop) {
        // 保存到数据库
        boolean saved = save(shop);
        if (saved) {
            // 将新店铺ID加入布隆过滤器
            bloomFilter.put(String.valueOf(shop.getId()));
            // 同时删除缓存（或更新缓存）
            stringRedisTemplate.delete(CACHE_SHOP_KEY + shop.getId());
            return Result.ok("保存成功");
        }
        return Result.fail("保存失败");
    }
}
```

---

## 4️⃣ 数据初始化（加载所有店铺ID到布隆过滤器）

### 方案一：启动时加载（简单，适合数据量不大）

```java
@Component
public class BloomFilterInitializer implements CommandLineRunner {
    
    @Autowired
    private ShopMapper shopMapper;
    
    @Autowired
    private BloomFilter<String> bloomFilter;
    
    @Override
    public void run(String... args) throws Exception {
        // 分页查询所有店铺ID（避免一次性加载太多）
        int pageSize = 1000;
        int currentPage = 1;
        boolean hasMore = true;
        
        while (hasMore) {
            Page<Shop> page = new Page<>(currentPage, pageSize);
            Page<Shop> shopPage = shopMapper.selectPage(page, null);
            List<Shop> shops = shopPage.getRecords();
            
            for (Shop shop : shops) {
                bloomFilter.put(String.valueOf(shop.getId()));
            }
            
            hasMore = shops.size() == pageSize;
            currentPage++;
        }
        
        System.out.println("布隆过滤器初始化完成，共加载 " + bloomFilter.approximateElementCount() + " 个店铺ID");
    }
}
```

### 方案二：Redis 布隆过滤器（适合分布式，数据量大）

如果使用 Redisson，配置和使用更简单：

```java
import org.redisson.api.RBloomFilter;
import org.redisson.api.RedissonClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class RedisBloomFilterService {
    
    @Autowired
    private RedissonClient redissonClient;
    
    private RBloomFilter<String> bloomFilter;
    
    private static final String BLOOM_FILTER_NAME = "shop:bloom";
    
    @PostConstruct
    public void init() {
        bloomFilter = redissonClient.getBloomFilter(BLOOM_FILTER_NAME);
        // 初始化：预计插入100万，误判率1%
        bloomFilter.tryInit(1000000, 0.01);
    }
    
    public boolean mightContain(String id) {
        return bloomFilter.contains(id);
    }
    
    public void add(String id) {
        bloomFilter.add(id);
    }
}
```

---

## 5️⃣ 性能对比和最佳实践

### 📊 三种方案对比

| 方案                     | 性能  | 内存占用                 | 适用场景                     |
| ------------------------ | ----- | ------------------------ | ---------------------------- |
| **空对象缓存（你现有）** | ⭐⭐⭐⭐  | 小（每个空值存几十字节） | 中小规模，可接受少量内存浪费 |
| **Guava本地布隆过滤器**  | ⭐⭐⭐⭐⭐ | 中等（100万数据约12MB）  | 单机应用，性能要求极高       |
| **Redis布隆过滤器**      | ⭐⭐⭐⭐  | 中等（依赖Redis内存）    | 分布式应用，多实例共享       |

### 🎯 最佳实践建议

```java
@Override
public Result queryById(Long id) {
    String key = CACHE_SHOP_KEY + id;
    String shopIdStr = String.valueOf(id);
    
    // 1. 布隆过滤器（快速过滤不存在的ID）
    if (!bloomFilter.mightContain(shopIdStr)) {
        return Result.fail("店铺不存在");  // 直接返回，连Redis都不查
    }
    
    // 2. 查询缓存（包括空对象缓存）
    String shopJson = stringRedisTemplate.opsForValue().get(key);
    if ("".equals(shopJson)) {
        return Result.fail("店铺不存在");
    }
    if (StrUtil.isNotBlank(shopJson)) {
        return Result.ok(JSONUtil.toBean(shopJson, Shop.class));
    }
    
    // 3. 查询数据库（兜底，概率极低）
    // ... 查询逻辑
}
```

---

## 6️⃣ 注意：布隆过滤器的更新时机

```java
// 新增店铺
@Override
public Result addShop(Shop shop) {
    save(shop);
    bloomFilter.put(String.valueOf(shop.getId()));  // ✅ 立即更新
    return Result.ok();
}

// 删除店铺（可选）
@Override
public Result deleteShop(Long id) {
    removeById(id);
    // 注意：布隆过滤器不支持删除！只能重建或忽略
    // 可以缓存空对象，或者定期重建布隆过滤器
    stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, "", 5, TimeUnit.MINUTES);
    return Result.ok();
}
```

---

## 7️⃣ 定时任务：定期重建布隆过滤器（防止数据不一致）

```java
@Component
public class BloomFilterRefreshTask {
    
    @Autowired
    private ShopMapper shopMapper;
    
    @Autowired
    private BloomFilter<String> bloomFilter;
    
    // 每天凌晨3点重建布隆过滤器
    @Scheduled(cron = "0 0 3 * * ?")
    public void refreshBloomFilter() {
        // 重新创建布隆过滤器
        BloomFilter<String> newFilter = BloomFilter.create(
            Funnels.stringFunnel(Charset.forName("UTF-8")),
            1000000,
            0.01
        );
        
        // 重新加载所有ID
        shopMapper.selectList(null).forEach(shop -> {
            newFilter.put(String.valueOf(shop.getId()));
        });
        
        // 替换（注意：需要加锁或使用volatile）
        // 这里简化处理，实际可用AtomicReference
        this.bloomFilter = newFilter;
        System.out.println("布隆过滤器重建完成！");
    }
}
```

---

## 🎯 最终效果

```
请求流程：
1. 恶意请求ID=999999（不存在）
   → 布隆过滤器：不存在 → 直接返回"店铺不存在" ✅（零数据库查询）

2. 请求ID=100（存在，首次查询）
   → 布隆过滤器：存在 → 查Redis（无）→ 查数据库（有）→ 写入缓存 ✅

3. 请求ID=100（存在，第二次查询）
   → 布隆过滤器：存在 → 查Redis（命中）→ 返回数据 ✅

4. 请求不存在的ID（布隆过滤器误判，概率1%）
   → 布隆过滤器：存在（误判）→ 查Redis（无）→ 查数据库（无）
   → 缓存空对象 → 下次直接返回 ✅（只误判一次）
```

---

## 📝 总结

- **布隆过滤器**作为第一层防护，拦截 **99%+** 的不存在请求
- **空对象缓存**作为第二层防护，兜底布隆过滤器的 **1%** 误判
- **两者结合**，实现 **零数据库压力** 的缓存穿透防护

这样的实现既保证了性能，又确保了数据的最终一致性！🚀







# 优惠券秒杀

## 全局唯一ID

### 背景

每个店铺都可以发布优惠券：

当用户抢购时，就会生成订单并保存到 tb_voucher_order 这张表中，而订单表如果使用数据库自增 ID 就存在一些问题：

- id 的规律性太明显
- 受单表数据量的限制



### 全局ID生成器

全局ID生成器，是一种在**分布式系统**下用来生成全局唯一ID的工具，一般要满足下列特性：

![image-20260908151333010](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260908151333010.png)

为了增加 ID 的安全性，我们可以不直接使用 Redis 自增的数值，而是**拼接**一些其它信息：

![image-20260908151454403](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260908151454403.png)

ID 的组成部分：

- 符号位：1bit，永远为 0
- 时间戳：31bit，以秒为单位，可以使用 69 年
- 序列号：32bit，秒内的计数器，支持每秒产生 2^32 个不同 ID



### 代码实现

**要点**

1. BEGIN_TIMESTAMP可由以下程序得到

```java
public static void main(String[] args) {
    LocalDateTime localDateTime = LocalDateTime.of(2026, 9, 1, 0, 0, 0);
    long second = localDateTime.toEpochSecond(ZoneOffset.UTC);
    System.out.println(second);
}
```

2. 测试时，主线程等待子线程需用到CountDownLatch

   `CountDownLatch` 主要依靠两个核心方法：

   **`countDown()`**：当前线程调用此方法，计数器减 1

   **`await()`**：当前线程调用此方法，会阻塞等待，直到计数器变为 0



**实现**

```java
package com.hmdp.utils;

@Component
public class RedisIdWorker {

    /**
     * 开始时间戳
     */
    private static final long BEGIN_TIMESTAMP = 1788220800L;

    /**
     * 序列号位数
     */
    private static final int COUNT_BITS = 32;

    @Resource
    private StringRedisTemplate stringRedisTemplate;

    public long nextId(String keyPrefix) {
        // 1. 生成时间戳
        LocalDateTime now = LocalDateTime.now();
        long newSecond = now.toEpochSecond(ZoneOffset.UTC);
        long timestamp = newSecond - BEGIN_TIMESTAMP;
        // 2. 生成序列号
        // 2.1 获取当前日期，精确到天
        String date = now.format(DateTimeFormatter.ofPattern("yyyy:MM:dd"));
        // 2.2 自增长
        long count = stringRedisTemplate.opsForValue().increment("icr" + keyPrefix + ":" + date);
        // 3. 拼接并返回
        return timestamp << COUNT_BITS | count;
    }
}
```

**测试**

```java
@SpringBootTest
class HmDianPingApplicationTests {

    @Resource
    private RedisIdWorker redisIdWorker;

    private ExecutorService es = Executors.newFixedThreadPool(500);

    @Test
    void testIdWorker() throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(300);

        Runnable task = () -> {
            for (int i = 0; i < 100; i++) {
                long id = redisIdWorker.nextId("order");
                System.out.println("id = " + id);
            }
            latch.countDown();
        };
        long begin = System.currentTimeMillis();
        for (int i = 0; i < 300; i++) {
            es.submit(task);
        }
        latch.await();
        long end = System.currentTimeMillis();
        System.out.println("time = " + (end - begin));
    }
}

```



### 总结

全局唯一 ID 生成策略：

- UUID
- Redis 自增
- snowflake 算法
- 数据库自增

Redis 自增 ID 策略：

- 每天一个 key，方便统计订单量
- ID 构造是 时间戳 + 计数器





## 下单功能

下单时需要判断两点：

- 秒杀是否开始或结束，如果尚未开始或已经结束则无法下单
- 库存是否充足，不足则无法下单

![image-20260910185332179](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260910185332179.png)



要点：

1. 下单操作操作了两个表，最好加上事务（@Transactional）
2. 订单id采用前面实现的全局id生成器生成

```java
@Service
public class VoucherOrderServiceImpl extends ServiceImpl<VoucherOrderMapper, VoucherOrder> implements IVoucherOrderService {

    @Resource
    private ISeckillVoucherService seckillVoucherService;

    @Resource
    private RedisIdWorker redisIdWorker;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public Result seckillVocher(Long voucherId) {
        // 1. 查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
        // 2. 判断秒杀是否开始
        if (voucher.getBeginTime().isAfter(LocalDateTime.now())) {
            return Result.fail("秒杀尚未开始");
        }
        // 3. 判断秒杀是否已经结束
        if (voucher.getEndTime().isBefore(LocalDateTime.now())) {
            return Result.fail("秒杀已经结束");
        }
        // 4. 判断库存是否充足
        if (voucher.getStock() <= 0) {
            return Result.fail("库存不足");
        }
        // 5. 扣减库存
        boolean success = seckillVoucherService.update()
                .setSql("stock = stock - 1")
                .eq("voucher_id", voucherId).update();
        if (!success) {
            // 扣减失败
            return Result.fail("库存不足");
        }
        // 6. 创建订单
        VoucherOrder voucherOrder = new VoucherOrder();
        // 6.1 生成订单id
        long id = redisIdWorker.nextId("order:");
        voucherOrder.setId(id);
        // 6.2 获取用户id
        Long userId = UserHolder.getUser().getId();
        voucherOrder.setUserId(userId);
        // 6.3 获取优惠券id
        voucherOrder.setVoucherId(voucherId);
        save(voucherOrder);

        // 7. 返回订单id
        return Result.ok(id);
    }
}
```





## 超卖问题

![image-20260910194440013](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260910194440013.png)



### 加锁

超卖问题是典型的多线程安全问题，针对这一问题的常见解决方案就是加锁：

![image-20260910194600349](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260910194600349.png)



### 乐观锁

乐观锁的关键是**判断之前查询得到的数据是否有被修改过**，常见的方式有两种：

**版本号法**

![image-20260910194824754](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260910194824754.png)

**CAS法**

![image-20260910194857918](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260910194857918.png)



### 乐观锁代码实现

只需要修改更新数据库的那一行代码即可

库存 > 0 就可以执行扣减

```java
// 5. 扣减库存
boolean success = seckillVoucherService.update()
    .setSql("stock = stock - 1")
    .eq("voucher_id", voucherId)
    .gt("stock", 0)
    .update();
```



### 总结

超卖这样的线程安全问题，解决方案有哪些？

1. 悲观锁：添加同步锁，让线程串行执行
   - 优点：简单粗暴
   - 缺点：性能一般
2. 乐观锁：不加锁，在更新时判断是否有其它线程在修改
   - 优点：性能好
   - 缺点：存在成功率低的问题







## 一人一单

需求：修改秒杀业务，要求同一个优惠券，一个用户只能下一单

![image-20260911170925005](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911170925005.png)



### 查询订单是否存在

```java
// 5.一人一单
Long userId = UserHolder.getUser().getId();
// 5.1 查询订单
int count = query().eq("user_id", userId).eq("voucher_id", voucherId).count();
// 5.2 判断是否存在
if (count > 0) {
    // 用户已经购买过了
    return Result.fail("用户已经购买过该优惠券");
}
```



### 悲观锁解决线程安全

由于在扣减库存下单前，已经有多个线程查询到 count 为0进入到下单业务

所以同样会出现**线程安全问题**导致同一个人能买到多张优惠券

我们这里判断的是**数据是否存在，而不是是否修改过**，所以这里就**不能用乐观锁**了



### synchronized的使用

1. 我们是对同一个用户进行上锁，而不是对每一个进来的用户进行上锁，后者会导致性能低下

2. **.toString()**底层是给你 new 一个**新的字符串对象**，即使id相同 `synchronized` 也会识别为不同，解决方案是调用**.intern()**方法，它会从**字符串常量池**里面找一个和你的值一样的对象地址返回给你
3.  `synchronized` 放在 `createVocherOrder` 函数内部使用会有一个问题，就是**范围太小了，释放锁之后才提交事务**，而我们应该是先提交完事务，再释放锁，从而保证数据一致性；所以我们把synchronized移到 `seckillVocher` 使用



### 事务失效

1. 如果我们直接这样写：

   ```java
   synchronized (userId.toString().intern()) {
       return createVocherOrder(voucherId);
   }
   ```

   实际上相当于 `this.createVocherOrder(voucherId)` ，这里的 `this` 就是我们自己的 `VoucherOrderServiceImpl` ；我们知道，spring 是通过对我们当前这个类 `VoucherOrderServiceImpl`  **动态代理来实现@Transactional事务**的，而 `this` 是**非代理对象，所以会导致事务失效**

2. 解决方案：我们可以通过 `AopContext.currentProxy()` 拿到代理对象：

   ```java
   synchronized (userId.toString().intern()) {
       // 获取代理对象（事务）
       IVoucherOrderService proxy = (IVoucherOrderService) AopContext.currentProxy();
       return proxy.createVocherOrder(voucherId);
   }
   ```

3. 你要这么去做，还需要做两件事：一是引入 `aspectj` 的**依赖**，因为 `AopContext.currentProxy()` 这种解决方案底层调用了它；二是在我们的**启动类上添加一个注解** `@EnableAspectJAutoProxy` 去暴露代理对象

   ```xml
   <dependency>
       <groupId>org.aspectj</groupId>
       <artifactId>aspectjweaver</artifactId>
   </dependency>
   ```

   ```java
   @EnableAspectJAutoProxy(exposeProxy = true)
   @MapperScan("com.hmdp.mapper")
   @SpringBootApplication
   public class HmDianPingApplication {
       public static void main(String[] args) {
           SpringApplication.run(HmDianPingApplication.class, args);
       }
   }
   ```



### 完整代码实现

```java
@Service
public class VoucherOrderServiceImpl extends ServiceImpl<VoucherOrderMapper, VoucherOrder> implements IVoucherOrderService {

    @Resource
    private ISeckillVoucherService seckillVoucherService;

    @Resource
    private RedisIdWorker redisIdWorker;

    @Override
    public Result seckillVocher(Long voucherId) {
        // 1. 查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
        // 2. 判断秒杀是否开始
        if (voucher.getBeginTime().isAfter(LocalDateTime.now())) {
            return Result.fail("秒杀尚未开始");
        }
        // 3. 判断秒杀是否已经结束
        if (voucher.getEndTime().isBefore(LocalDateTime.now())) {
            return Result.fail("秒杀已经结束");
        }
        // 4. 判断库存是否充足
        if (voucher.getStock() <= 0) {
            return Result.fail("库存不足");
        }

        Long userId = UserHolder.getUser().getId();
        synchronized (userId.toString().intern()) {
            // 获取代理对象（事务）
            IVoucherOrderService proxy = (IVoucherOrderService) AopContext.currentProxy();
            return proxy.createVocherOrder(voucherId);
        }

    }

    @Transactional
     public Result createVocherOrder(Long voucherId) {
        // 5.一人一单
        Long userId = UserHolder.getUser().getId();
        // 5.1 查询订单
        int count = query().eq("user_id", userId).eq("voucher_id", voucherId).count();
        // 5.2 判断是否存在
        if (count > 0) {
            // 用户已经购买过了
            return Result.fail("用户已经购买过该优惠券");
        }

        // 6. 扣减库存
        boolean success = seckillVoucherService.update()
                .setSql("stock = stock - 1")
                .eq("voucher_id", voucherId)
                .gt("stock", 0)
                .update();
        if (!success) {
            // 扣减失败
            return Result.fail("库存不足");
        }
        // 7. 创建订单
        VoucherOrder voucherOrder = new VoucherOrder();
        // 7.1 生成订单id
        long id = redisIdWorker.nextId("order:");
        voucherOrder.setId(id);
        // 7.2 获取用户id
        voucherOrder.setUserId(userId);
        // 7.3 获取优惠券id
        voucherOrder.setVoucherId(voucherId);
        save(voucherOrder);

        // 8. 返回订单id
        return Result.ok(id);
    }
}
```







# 分布式锁

## 集群模式

### 模拟实现

1. 我们将服务启动两份，端口分别为 8081 和 8082：

![image-20260911193112195](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911193112195.png)

2. 然后修改 nginx 的 conf 目录下的 nginx.conf 文件，配置反向代理和负载均衡：

```nginx

worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/json;

    sendfile        on;
    
    keepalive_timeout  65;

    server {
        listen       8080;
        server_name  localhost;
        # 指定前端项目所在的位置
        location / {
            root   html/hmdp;
            index  index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }


        location /api {  
            default_type  application/json;
            #internal;  
            keepalive_timeout   30s;  
            keepalive_requests  1000;  
            #支持keep-alive  
            proxy_http_version 1.1;  
            rewrite /api(/.*) $1 break;  
            proxy_pass_request_headers on;
            #more_clear_input_headers Accept-Encoding;  
            proxy_next_upstream error timeout;  
            #proxy_pass http://127.0.0.1:8081;
            proxy_pass http://backend;
        }
    }

    upstream backend {
        server 127.0.0.1:8081 max_fails=5 fail_timeout=10s weight=1;
        server 127.0.0.1:8082 max_fails=5 fail_timeout=10s weight=1;
    }  
}

```



### 一人一单的安全问题

![image-20260911192749261](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911192749261.png)





## 分布式锁

![image-20260911194821598](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911194821598.png)



### 什么是分布式锁

**分布式锁：**满足分布式系统或集群模式下多进程可见并且互斥的锁

![image-20260911194946840](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911194946840.png)



### 实现方式

分布式锁的核心是实现多进程之间互斥，而满足这一点的方式有很多，常见的有三种：

|        | MySQL                       | Redis                     | Zookeeper                        |
| ------ | --------------------------- | ------------------------- | -------------------------------- |
| 互斥   | 利用 mysql 本身的互斥锁机制 | 利用 setnx 这样的互斥命令 | 利用节点的唯一性和有序性实现互斥 |
| 高可用 | 好                          | 好                        | 好                               |
| 高性能 | 一般                        | 好                        | 一般                             |
| 安全性 | 断开连接，自动释放锁        | 利用锁超时时间，到期释放  | 临时节点，断开连接自动释放       |





# 基于Redis的分布式锁

实现分布式锁时需要实现的两个基本方法：

- 获取锁：
  - 互斥：确保只能有一个线程获取锁
  - 非阻塞：尝试一次，成功返回 true，失败返回 false

```redis
# 添加锁，NX是互斥、EX是设置超时时间
SET lock thread1 NX EX 10
```

- 释放锁：
  - 手动释放
  - 超时释放：获取锁时添加一个超时时间

```redis
# 释放锁，删除即可
DEL key
```

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911200835109.png" alt="image-20260911200835109" style="zoom:50%;" />



## 初级版本

### 定义锁对象

自定义一个类，实现ILock接口

```java
public interface ILock {

    /**
     * 尝试获取锁
     * @param timeoutSec 锁持有的超时时间
     * @return true代表获取锁成功
     */
    boolean tryLock(long timeoutSec);

    void unlock();
}

```

要点：

1. 锁是**互斥**的，用 `setnx` 即 `stringRedistemplate` 中 `setIfAbsent` 方法
2. `set ex` 用于保证**服务宕机时，锁能够超时释放**，作为一个兜底方案
3. 直接 `return success`  会触发**自动拆箱**，可能引发空指针异常，解决方案用常量对比或hutool中的工具类

```java
public class SimpleRedisLock implements ILock{

    private String name;
    private StringRedisTemplate stringRedisTemplate;

    private String KEY_PREFIX = "lock:";

    public SimpleRedisLock(String name, StringRedisTemplate stringRedisTemplate) {
        this.name = name;
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean tryLock(long timeoutSec) {
        // 获取线程标识
        long threadId = Thread.currentThread().getId();
        // 尝试获取锁
        Boolean success = stringRedisTemplate.opsForValue()
                .setIfAbsent(KEY_PREFIX + name, String.valueOf(threadId), timeoutSec, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(success);
    }

    @Override
    public void unlock() {
        // 释放锁
        stringRedisTemplate.delete(KEY_PREFIX + name);
    }
}
```



### 使用

要点：

由于是我们自己创建的锁，需要我们手动释放了，而不是 `synchronized` 自动释放，所以采用 `try - finally` 代码块

```java
Long userId = UserHolder.getUser().getId();
// 创建锁对象
SimpleRedisLock lock = new SimpleRedisLock("order:" + userId, stringRedisTemplate);
    if (!lock.tryLock(1000)) {
    // 获取锁失败
    return Result.fail("请勿重复下单");
}
try {
    // 获取代理对象（事务）
    IVoucherOrderService proxy = (IVoucherOrderService) AopContext.currentProxy();
    return proxy.createVocherOrder(voucherId);
} finally {
    // 释放锁
    lock.unlock();
}
```





## 锁误删问题

### 情景

由于线程1由于某些原因业务阻塞太久，锁超时释放，后面的线程2拿到了锁

在线程2执行业务的时候，这时线程1的业务又执行完毕了，依照前面的设计，执行完成就会释放锁

问题就出现了：**线程1业务结束，释放的不是本身，而是线程2的锁**

这时候后面的线程3就可以在线程2还在执行业务的同时也获取锁

![image-20260913172810318](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260913172810318.png)



### 解决思路

在线程释放锁之前，**获取锁标识（线程id）并判断是否一致**

如果是自己的，就释放；否则什么也不做

![image-20260913173050086](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260913173050086.png)



<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260913173144611.png" alt="image-20260913173144611" style="zoom:50%;" />





### 改进锁

**需求**

修改之前的分布式锁实现，满足：

1. 在获取锁时存入线程标示（可以用 UUID 表示）
2. 在释放锁时先获取锁中的线程标示，判断是否与当前线程标示一致

- 如果一致则释放锁
- 如果不一致则不释放锁



**为什么是UUID**

之前的线程ID，它是一个递增的数字，在我们 JVM 内部，每创建一个线程，这个数字就会递增

在集群模式下，每个 JVM 都会维护这样一个递增的数据

那么，**两个及以上的 JVM 是很有可能出现线程ID冲突**的这样一个情况的

所以，我们直接去用线程ID这样一个递增的数字作为线程标识是不够的，还要区分不同的 JVM ，让它们之间产生一些差异

最后，我们就采用 **UUID + 线程ID** 拼接的方案



**代码实现**

```java
public class SimpleRedisLock implements ILock{

    private final String name;
    private final StringRedisTemplate stringRedisTemplate;

    private final String KEY_PREFIX = "lock:";
    // UUID 前缀
    private final String ID_PREFIX = UUID.randomUUID().toString(true) + "-";

    public SimpleRedisLock(String name, StringRedisTemplate stringRedisTemplate) {
        this.name = name;
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean tryLock(long timeoutSec) {
        // 获取线程标识
        long threadId = Thread.currentThread().getId();
        // 尝试获取锁，值改为UUID + 线程ID
        Boolean success = stringRedisTemplate.opsForValue()
                .setIfAbsent(KEY_PREFIX + name, ID_PREFIX + threadId, timeoutSec, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(success);
    }

    @Override
    public void unlock() {
        // 获取线程标识
        String threadId = ID_PREFIX + Thread.currentThread().getId();
        // 获取锁中标识
        String id = stringRedisTemplate.opsForValue().get(KEY_PREFIX + name);
        // 比对
        if (threadId.equals(id)) {
            // 释放锁
            stringRedisTemplate.delete(KEY_PREFIX + name);
        }
    }
}
```





## 原子性问题

### 情景

线程1**判断锁标识和释放锁是两个动作**，在两个动作之间可能产生阻塞

若阻塞时间过长，锁超时释放，就会有线程2进入获取锁并执行业务

若此时线程1阻塞完毕，**由于之前已经执行完判断锁标识的动作，所以它会直接执行释放锁**

此时**线程1删掉的是线程2的锁，锁误删问题再次出现**

这时候后面的线程3就可以在线程2还在执行业务的同时也获取锁

![image-20260914170838861](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260914170838861.png)



### Redis的Lua脚本

**简单介绍**

Redis 提供了 Lua 脚本功能，在**一个脚本中编写多条 Redis 命令，确保多条命令执行时的原子性**

Lua 是一种编程语言，它的基本语法大家可以参考网站：https://www.runoob.com/lua/lua-tutorial.html 

这里重点介绍 Redis 提供的调用函数，语法如下：

```lua
-- 执行redis命令
redis.call('命令名称', 'key', '其它参数', ...)
```

例如，我们要执行 set name jack，则脚本是这样：

```lua
-- 执行 set name jack
redis.call('set', 'name', 'jack')
```

例如，我们要先执行 set name Rose，再执行 get name，则脚本如下：

```lua
-- 先执行 set name jack
redis.call('set', 'name', 'jack')
-- 再执行 get name
local name = redis.call('get', 'name')
-- 返回
return name
```



**Redis调用Lua脚本**

写好脚本以后，需要用 Redis 命令来调用脚本，调用脚本的常见命令如下：

```
help @scripting

EVAL script numkeys key [key ...] arg [arg ...]
summary: Execute a Lua script server side
since: 2.6.0
```

例如，我们要执行 `redis.call('set','name','jack')` 这个脚本，语法如下：

```
# 调用脚本
EVAL "return redis.call('set', 'name', 'jack')" 0
```

如果脚本中的 key、value 不想写死，可以作为参数传递：

**key 类型参数会放入 KEYS 数组，其它参数会放入 ARGV 数组**，在脚本中可以从 KEYS 和 ARGV 数组获取这些参数：

![image-20260914195537802](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260914195537802.png)

注意：Lua语言中数组下标从1开始



### 解决问题

**释放锁的Lua脚本**

释放锁的业务流程是这样的：

1. 获取锁中的线程标示
2. 判断是否与指定的标示（当前线程标示）一致
3. 如果一致则释放锁（删除）
4. 如果不一致则什么都不做

如果用 Lua 脚本来表示则是这样的：

可以置于/resources/unlock.lua

```lua
-- 这里的KEYS[1]就是锁的key, ARGV[1]就是当前线程标识
-- 获取锁中的线程标识，与当前线程标识比对
if (redis.call('get', KEYS[1]) == ARGV[1]) then
    -- 如果一致，则释放锁
    return redis.call('del', KEYS[1])
end
-- 不一致直接返回
return 0
```



**RedisTemplate调用Lua脚本**

![image-20260914203817270](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260914203817270.png)



**完整代码**

要点：

1. `stringRedisTemplate.execute` 第一个参数类型为 `RedisScript` 是一个接口，`DefaultRedisScript` 是其实现类
2. `setLocation` 用于指定Lua脚本的位置，`new ClassPathResource()` 从/resource下寻找静态资源文件
3. `Collections.singletonList()` 是将单个变量转成集合的方法，因为这里必须传入集合类型

```java
public class SimpleRedisLock implements ILock{

    private final String name;
    private final StringRedisTemplate stringRedisTemplate;

    private final String KEY_PREFIX = "lock:";
    private final String ID_PREFIX = UUID.randomUUID().toString(true) + "-";
    private static final DefaultRedisScript<Long> UNLOCK_SCRIPT;
    static {
        UNLOCK_SCRIPT = new DefaultRedisScript<>();
        UNLOCK_SCRIPT.setLocation(new ClassPathResource("unlock.lua"));
        UNLOCK_SCRIPT.setResultType(Long.class);
    }

    public SimpleRedisLock(String name, StringRedisTemplate stringRedisTemplate) {
        this.name = name;
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean tryLock(long timeoutSec) {
        // 获取线程标识
        long threadId = Thread.currentThread().getId();
        // 尝试获取锁
        Boolean success = stringRedisTemplate.opsForValue()
                .setIfAbsent(KEY_PREFIX + name, ID_PREFIX + threadId, timeoutSec, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(success);
    }

    @Override
    public void unlock() {
        // 调用Lua脚本
        stringRedisTemplate.execute(UNLOCK_SCRIPT, 
                Collections.singletonList(KEY_PREFIX + name),
                ID_PREFIX + Thread.currentThread().getId());
    }
}

```



### 总结

基于 Redis 的分布式锁实现思路：

- 利用 set nx ex 获取锁，并设置过期时间，保存线程标示
- 释放锁时先判断线程标示是否与自己一致，一致则删除锁

特性：

- 利用 set nx 满足互斥性
- 利用 set ex 保证故障时锁依然能释放，避免死锁，提高安全性
- 利用 Redis 集群保证高可用和高并发特性







# Redis分布式锁的优化

## 优化点

基于setnx实现的分布式锁存在下面的问题：

![image-20260915090434623](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260915090434623.png)



## Redission

### 简介

Redisson 是一个在 Redis 的基础上实现的 Java 驻内存数据网格（In-Memory Data Grid）

它不仅提供了一系列的分布式的 Java 常用对象，还提供了许多分布式服务，其中就包含了各种分布式锁的实现。

![image-20260915090700671](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260915090700671.png)

官网地址： https://redisson.org 

GitHub 地址： https://github.com/redisson/redisson



### 快速入门

1. 引入依赖

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>3.16.3</version>
</dependency>
```

2. 配置Redisson客户端

```java
@Configuration
public class RedissonConfig {

    @Bean
    public RedissonClient redissonClient() {
        // 配置
        Config config = new Config();
        config.useSingleServer().setAddress("redis://192.168.238.56:6379").setPassword("123456");
        // 创建RedissonClient对象
        return Redisson.create(config);
    }
}

```

3. 使用Redisson的分布式锁

```java
@Resource
private RedissonClient redissonClient;

@Test
void testRedisson() throws InterruptedException {
    // 获取锁（可重入），指定锁的名称
    RLock lock = redissonClient.getLock("anyLock");
    // 尝试获取锁，参数分别是：获取锁的最大等待时间（期间会重试），锁自动释放时间，时间单位
    boolean isLock = lock.tryLock(1, 10, TimeUnit.SECONDS);
    // 判断释放获取成功
    if(isLock){
        try {
            System.out.println("执行业务");
        }finally {
            // 释放锁
            lock.unlock();
        }
    }
}
```

