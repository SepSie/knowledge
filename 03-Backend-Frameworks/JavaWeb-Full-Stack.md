# Web基础

## SpringBootWeb入门

### Spring

官网：[Spring | Home](https://spring.io/)

Spring 发展到今天已经形成了一种开发生态圈，Spring 提供了若干个子项目，每个项目用于完成特定的功能

![image-20260801165402819](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260801165402819.png)

### 入门程序

```java
package com.guang.controller;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController // 表示当前类是一个请求处理类
public class HelloController {
    @RequestMapping("/hello") // 标识请求路径
    public String hello(String name) {
        System.out.println("name = " + name);
        return "hello " + name;
    }
}
```

![image-20260801210232947](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260801210232947.png)

### 入门程序剖析

为什么一个main方法就将web应用启动了？

![image-20260801211323560](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260801211323560.png)

#### 起步依赖

spring-boot-starter-web: 包含了 web 应用开发所需要的常见依赖。

spring-boot-starter-test: 包含了单元测试所需要的常见依赖。

官方提供的 starter: [https://docs.spring.io/spring-boot/docs/3.1.3/reference/htmlsingle/#using.build-systems.starters](https://link.wtturl.cn/?target=https%3A%2F%2Fdocs.spring.io%2Fspring-boot%2Fdocs%2F3.1.3%2Freference%2Fhtmlsingle%2F%23using.build-systems.starters&scene=im&aid=497858&lang=zh)

#### 内嵌Tomcat服务器

![image-20260801211726071](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260801211726071.png)



## HTTP协议

Hyper Text Transfer Protocol，超文本传输协议，规定了浏览器和服务器之间数据传输的规则

![image-20260802130502871](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802130502871.png)

### 特点

1. 基于 TCP 协议：面向连接，安全
2. 基于请求 - 响应模型的：一次请求对应一次响应
3. HTTP 协议是无状态的协议：对于事务处理没有记忆能力。每次请求 - 响应都是独立的。

- 缺点：多次请求间不能共享数据。
- 优点：速度快



### 请求报文

![image-20260802160142163](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802160142163.png)

**请求方式 - GET：**

请求参数在请求行中，没有请求体，如：/brand/findAll?name=OPPO&status=1。GET 请求大小在浏览器中是有限制的。

**请求方式 - POST：**

请求参数在请求体中，POST 请求大小是没有限制的。

#### 获取

Web 服务器 (Tomcat) 对 HTTP 协议的请求数据进行解析，并进行了封装 (**HttpServletRequest**)，在调用 Controller 方法的时候传递给了该方法。这样，就使得程序员不必直接对协议进行操作，让 Web 开发更加便捷

![image-20260802161211356](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802161211356.png)

```java
package com.guang.controller;

import jakarta.servlet.http.HttpServletRequest;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RequestController {
    @RequestMapping("/request")
    public String request(HttpServletRequest request) {
        // 1. 获取请求方式
        String method = request.getMethod();
        System.out.println("method = " + method);

        // 2. 获取请求url地址
        StringBuffer url = request.getRequestURL();
        System.out.println("url = " + url);

        String uri = request.getRequestURI();
        System.out.println("uri = " + uri);

        // 3. 获取请求协议
        String protocol = request.getProtocol();
        System.out.println("protocol = " + protocol);

        // 4. 获取请求参数
        String name = request.getParameter("name");
        String age = request.getParameter("age");
        System.out.println("name = " + name);
        System.out.println("age = " + age);

        // 5. 获取请求头
        String accept = request.getHeader("Accept");
        System.out.println("accept = " + accept);

        return "请求成功";
    }
}
```



### 响应报文

![image-20260802161350013](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802161350013.png)

Web 服务器 (Tomcat) 对 HTTP 协议的响应数据进行解析，并进行了封装 (**HttpServletResponse**)，在调用 Controller 方法的时候传递给了该方法。这样，就使得程序员不必直接对协议进行操作，让 Web 开发更加便捷。

![image-20260802161427194](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802161427194.png)

#### 设置

```java
package com.guang.controller;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;

@RestController
public class ResponseController {
    /**
     * 方式一：使用HttpServletResponse
     * @param response
     * @return
     * @throws IOException
     */
    @RequestMapping("/response")
    public void response(HttpServletResponse response) throws IOException {
        // 1. 设置响应状态码
        response.setStatus(200);
        // 2. 设置响应头
        response.setHeader("name", "guang");
        // 3. 设置响应体
        response.getWriter().write("<h1>Hello World</h1>");
    }

    /**
     * 方式二：使用ResponseEntity - Spring中提供的方式
     * @return
     */
    @RequestMapping("/response2")
    public ResponseEntity<String> response2() {
        return ResponseEntity
                .status(200)
                .header("name", "guang")
                .body("<h1>Hello World!!</h1>");
    }
}
```

注意：

响应状态码 和 响应头 如果没有特殊要求的话，通常不手动设定

服务器会根据请求处理的逻辑，自动设置响应状态码和响应头



## 案例

从txt中读取数据并将数据返回给前端接收

### 设置User实体类 - Lombok

lombok提供了@Data注解，无需手动编写setter、getter代码

以及@AllArgsConstructor、@NoArgsConstructor，无需手动编写构造函数

```java
@AllArgsConstructor
@NoArgsConstructor
@Data
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
    private LocalDateTime updateTime;
}
```

### 读取txt - hutool

hutool-all提供了IO的工具类IoUtil，无需从底层代码写起

```xml
<!-- Source: https://mvnrepository.com/artifact/cn.hutool/hutool-all -->
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-all</artifactId>
    <version>5.8.46</version>
    <scope>compile</scope>
</dependency>
```

```java
@RestController
public class UserController {
    @RequestMapping("/list")
    public List<User> list() {
        // 1. 加载并读取user.txt文件，获取用户数据
        InputStream in = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        ArrayList<String> lines = IoUtil.readLines(in, StandardCharsets.UTF_8, new ArrayList<>());
        // 2. 解析用户信息，封装为User对象 -> list集合
        List<User> userList = lines.stream().map(line -> {
            String[] parts = line.split(",");
            Integer id = Integer.parseInt(parts[0]);
            String username = parts[1];
            String password = parts[2];
            String name = parts[3];
            Integer age = Integer.parseInt(parts[4]);
            LocalDateTime updateTime = LocalDateTime.parse(parts[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
            return new User(id, username, password, name, age, updateTime);
        }).toList();
        // 3. 返回json 数据
        return userList;
    }
}
```

### 返回JSON数据 - @RestController

@RestController = @Controller + @ResponseBody

@RestController底层封装了@ResponseBody注解

@ResponseBody注解作用是：

将controller返回值直接作为响应体的数据直接响应，如果返回值是**对象/集合 则转为JSON**后再响应



## 分层解耦

### 三层架构

#### 背景

![image-20260802175551299](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802175551299.png)

![image-20260802175619363](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802175619363.png)

controller：控制层，接收前端发送的请求，对请求进行处理，并响应数据

service：业务逻辑层，处理具体的业务逻辑

dao：数据访问层（Data Access Object）（持久层），负责数据访问操作，包括数据的CURD

![image-20260802181221632](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802181221632.png)

#### 调用链路

面向接口编程

![image-20260802181344078](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802181344078.png)



### 解耦

#### 背景

当service层的类变动时，controller层new的对象也要跟着变动，两者耦合

同时service和dao也存在耦合，需要解耦

![image-20260802195624578](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802195624578.png)

#### IOC和DI

解耦思路：

将项目中的类交给IOC容器管理（IOC，控制反转）

应用程序运行时需要什么对象，直接依赖容器为其提供（DI，依赖注入）

![image-20260802200002421](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802200002421.png)

**控制反转**： Inversion Of Control，简称 IOC。对象的创建控制权由程序自身转移到外部（容器），这种思想称为控制反转

**依赖注入**： Dependency Injection，简称 DI。容器为应用程序提供运行时，所依赖的资源，称之为依赖注入

**Bean 对象**： IOC 容器中创建、管理的对象，称之为 Bean



#### 使用

分别用@Repository和@Service将dao实现类和service实现类添加到容器中

之后在需要用到（new）的地方加上@Autowired就可实现运行时自动创建

```java
@Repository
public class UserDaoImpl implements UserDao {
	...
}

@Service
public class UserServiceImpl implements UserService {
    @Autowired
    private UserDao userDao;
    ...
}

@RestController
public class UserController {
    @Autowired
    private UserService userService;
    ...
}
```



### IOC详解

要把某个对象交给IOC容器管理，需要在对应的类上加上如下注解之一：

![image-20260802212427329](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802212427329.png)

● 前面声明 bean 的四大注解，要想生效，还需要被组件扫描注解 **@ComponentScan** 扫描。

● 该注解虽然没有显式配置，但是实际上已经包含在了启动类声明注解 **@SpringBootApplication** 中，默认扫描的范围是**启动类所在包及其子包**

![image-20260802212608205](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802212608205.png)



### DI详解

#### 注入方式

基于 @Autowired 进行依赖注入的三种方式：

① **属性注入**

```java
@RestController
public class UserController {
    @Autowired
    private UserService userService;
    //……
}
```

- 优点：代码简洁、方便快速开发。
- 缺点：隐藏了类之间的依赖关系、可能会破坏类的封装性。

② **构造函数注入**

```java
@RestController
public class UserController {
    private final UserService userService;
    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

- 优点：能清晰地看到类的依赖关系、提高了代码的安全性。
- 缺点：代码繁琐、如果构造参数过多，可能会导致构造函数臃肿。
- 注意：如果只有一个构造函数，@Autowired 注解可以省略。

③ **setter 注入**

```java
@RestController
public class UserController {
    private UserService userService;
    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

- 优点：保持了类的封装性，依赖关系更清晰。
- 缺点：需要额外编写 setter 方法，增加了代码量。

官方推荐使用第二种，实际企业项目中常用第一种



#### 注入优先级

@Autowired默认是按照类型注入的，出现多个同类型的bean会报错

解决方案如下三种：

![image-20260802213345245](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260802213345245.png)

@Resource 与 @Autowired 区别？

- @Autowired 是 Spring 框架提供的注解，而 @Resource 是 JavaEE 规范提供的
- @Autowired 默认是按照类型注入，而 @Resource 默认是按照名称注入



# SpringBoot项目配置文件

## 分类

- SpringBoot 项目提供了多种属性配置方式 (properties、yaml、yml)。

**application.properties**

```properties
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/web01
spring.datasource.username=root
spring.datasource.password=1234
```

缺点：臃肿，层级结构不清晰

**application.yaml / application.yml**

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/web01
    username: root
    password: 1234
```

推荐：简洁、数据为中心



## 格式

yml 配置文件

- 数值前边必须有空格，作为分隔符
- 使用缩进表示层级关系，缩进时，不允许使用 Tab 键，只能用空格（idea 中会自动将 Tab 转换为空格）
- 缩进的空格数目不重要，只要相同层级的元素左侧对齐即可
- `#` 表示注释，从这个字符一直到行尾，都会被解析器忽略

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804163308886.png" alt="image-20260804163308886" style="zoom:50%;" />

### 定义对象 / Map 集合

```yaml
user:
  name: 张三
  age: 18
  password: 123456
```

### 定义数组 / List/Set 集合

```yaml
hobby:
  - java
  - game
  - sport
```

注意：在yml格式的配置文件中，如果配置项的值是以 0 开头的，值需要使用 `''` 引起来，因为以0开头在yml中表示八进制的数据

### 示例

```yaml
spring:
  application:
    name: springboot-mybatis-quickstart
  
  # 数据库连接信息
  datasource:
    url: jdbc:mysql://localhost:3306/itcast
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: ****
    
    
# mybatis 配置 
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```



# 准备工作

## 开发规范

### 前后端分离

1. 什么是前后端分离开发？

- 前端项目、后端项目 开发和部署都是分开的。

2. 具体的开发流程？

- 需求分析 -> 接口设计 -> 前后端并行开发 -> 测试 -> 联调

![image-20260804170405230](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804170405230.png)



### Restful

REST（REpresentational State Transfer），表述性状态转换，它是一种软件架构风格

![image-20260804183429740](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804183429740.png)

注意：

REST 是风格，是约定方式，约定不是规定，可以打破。

描述功能模块通常使用复数形式（加 s），表示此类资源，而非单个资源。如：users、books...



## Apifox

介绍：Apifox 是一款集成了 Api 文档、Api 调试、Api Mock、Api 测试的一体化协作平台。

作用：接口文档管理、接口请求测试、Mock 服务。

官网： [https://apifox.com/](https://link.wtturl.cn/?target=https%3A%2F%2Fapifox.com%2F&scene=im&aid=497858&lang=zh)



## 工程搭建

1．创建 SpringBoot 工程，并引入 web 开发起步依赖、mybatis、mysql 驱动、lombok。

2．创建数据库表 dept，并在 application.yml 中配置数据库的基本信息。

3．准备基础代码结构，并引入实体类 Dept 及统一的响应结果封装类 Result。

![image-20260804202328187](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804202328187.png)

```java
package com.guang.pojo;

import lombok.Data;

import java.io.Serializable;

/**
 * 后端统一返回结果
 */
@Data
public class Result {

    private Integer code; //编码：1成功，0为失败
    private String msg; //错误信息
    private Object data; //数据

    public static Result success() {
        Result result = new Result();
        result.code = 1;
        result.msg = "success";
        return result;
    }

    public static Result success(Object object) {
        Result result = new Result();
        result.data = object;
        result.code = 1;
        result.msg = "success";
        return result;
    }

    public static Result error(String msg) {
        Result result = new Result();
        result.msg = msg;
        result.code = 0;
        return result;
    }

}
```





# 前后端联调测试

## Nginx的反向代理

前端工程请求服务器的地址为[http://localhost:90/api/depts](https://link.wtturl.cn/?target=http%3A%2F%2Flocalhost%3A90%2Fapi%2Fdepts&scene=im&aid=497858&lang=zh)，是如何访问到后端的 tomcat 服务器的？

![image-20260805105925021](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805105925021.png)

![image-20260805105936961](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805105936961.png)

反向代理是一种网络架构，通过代理服务器为后端的服务器做代理，客户端的请求直接请求代理服务器，然后转发给后端的服务器



## Nginx配置文件

![image-20260805110159880](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805110159880.png)

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805110410940.png" alt="image-20260805110410940" style="zoom:50%;" />

location: 用于定义匹配路径匹配的规则。

^~ /api/: 表示精确匹配，即只匹配以 /api/ 开头的路径。

rewrite: 该指令用于重写匹配到的路径。

proxy_pass: 该指令用于代理转发，它将匹配到的请求转发给位于后端的指令服务器。





# 参数接收方式

## 简单参数

- 接收请求参数：DELETE /depts?id=8
- 方式一：通过原始的 HttpServletRequest 对象获取请求参数。

```java
@DeleteMapping("/depts")
public Result delete(HttpServletRequest request){
    String idStr = request.getParameter("id");
    int id = Integer.parseInt(idStr);
    System.out.println("根据ID删除部门：" + id);
    return Result.success();
}
```

- 方式二：通过 Spring 提供的 @RequestParam 注解，将请求参数绑定给方法形参。

```java
@DeleteMapping("/depts")
public Result delete(@RequestParam("id") Integer deptId){
    System.out.println("根据ID删除部门：" + deptId);
    return Result.success();
}
```

- 方式三（**推荐**）：如果请求**参数名与形参变量名相同**，直接定义方法形参即可接收。（省略 @RequestParam）

```java
@DeleteMapping("/depts")
public Result delete(Integer id){
    System.out.println("根据ID删除部门：" + id);
    return Result.success();
}
```

## JSON参数

- 接收 json 格式的请求参数: POST /depts {"name":"教研部"}
- JSON 格式的参数，通常会使用一个实体对象进行接收 
- 规则：JSON 数据的键名与方法形参对象的属性名相同，并需要使用 **@RequestBody** 注解标识

```java
@PostMapping("/depts")
public Result add(@RequestBody Dept dept){
    System.out.println("添加部门： " + dept);
    deptService.add(dept);
    return Result.success();
}
```

## 路径参数

- 接收请求参数 (路径参数)：GET /depts/12 （路径参数）
- 路径参数：通过请求 URL 直接传递参数，使用 {...} 来标识该路径参数，需要使用 @PathVariable 获取路径参数。

```java
@RequestMapping("/depts/{id}")
public Result getInfo(@PathVariable("id") Integer deptId){
    System.out.println("根据ID查询部门数据： " + deptId);
    Dept dept = deptService.getInfo(id);
    return Result.success(dept);
}
```

当形参与路径参数一致时，可以简写：

```java
@GetMapping("/depts/{id}")
public Result getInfo(@PathVariable Integer id){
    System.out.println("根据ID查询部门数据： " + id);
    Dept dept = deptService.getInfo(id);
    return Result.success(dept);
}
```



# @RequestMapping优化

一个完整的请求路径，应该是类上的@RequestMapping的value属性 + 方法上的@RequestMapping

![image-20260805162547604](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805162547604.png)



# 日志

## 概述

![image-20260805191726874](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805191726874.png)

JUL: 这是 JavaSE 平台提供的官方日志框架，也被称为 JUL。配置相对简单，但不够灵活，性能较差

Log4j: 一个流行的日志框架，提供了灵活的配置选项，支持多种输出目标

**Logback（推荐）**: 基于 Log4j 升级而来，提供了更多的功能和配置选项，性能优于 Log4j

Slf4j (Simple Logging Facade for Java)：简单日志门面，提供了一套日志操作的标准接口及抽象类，允许应用程序使用不同的底层日志框架，**底层就是Log4j或Logback**



## 快速入门

### 准备工作

引入 logback 的依赖 (**springboot 项目中该依赖已传递**)、配置文件 logback.xml。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- 控制台输出 -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <!--格式化输出：%d表示日期，%thread表示线程名，%-5level：级别从左显示5个字符宽度  %logger{50}: 最长50个字符(超出.切割)  %msg：日志消息，%n是换行符 -->
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <!-- 日志输出级别 -->
    <root level="info">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

### 记录日志

定义日志记录对象 Logger，记录日志

注意编译器提示时**选择 org.slf4j.Logger ，不要选择错了**

```java
private static final Logger log = LoggerFactory.getLogger(LogTest.class);
@Test
public void testLog(){
    log.debug("开始计算...");
    int sum = 0;
    int[] nums = {1, 5, 3, 2, 1, 4, 5, 4, 6, 7, 4, 34, 2, 23};
    for (int i = 0; i <= nums.length; i++) {
        sum += nums[i];
    }
    log.info("计算结果为: "+sum);
    log.debug("结束计算...");
}
```



## 配置文件详解

### 完整版

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<!-- 控制台输出 -->
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
			<!--格式化输出：%d 表示日期，%thread 表示线程名，%-5level表示级别从左显示5个字符宽度，%logger显示日志记录器的名称， %msg表示日志消息，%n表示换行符 -->
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
		</encoder>
	</appender>

	<!-- 系统文件输出 -->
	<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
		<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
			<!-- 日志文件输出的文件名, %i表示序号 -->
			<FileNamePattern>D:/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
			<!-- 最多保留的历史日志文件数量 -->
			<MaxHistory>30</MaxHistory>
			<!-- 最大文件大小，超过这个大小会触发滚动到新文件，默认为 10MB -->
			<maxFileSize>10MB</maxFileSize>
		</rollingPolicy>

		<encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
			<!--格式化输出：%d 表示日期，%thread 表示线程名，%-5level表示级别从左显示5个字符宽度，%msg表示日志消息，%n表示换行符 -->
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
		</encoder>
	</appender>

	<!-- 日志输出级别 -->
	<root level="ALL">
		<appender-ref ref="STDOUT" />
		<appender-ref ref="FILE" />
	</root>
</configuration>

```

### 输出位置

- 配置文件名：logback.xml
- 该配置文件是对 Logback 日志框架输出的日志进行控制的，可以来配置输出的格式、位置及日志开关等。
- 常用的两种输出日志的位置：控制台、系统文件

```xml
<!-- 控制台输出 -->
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">...</appender>

<!-- 系统文件输出 -->
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">...</appender>
```

### 开启与关闭

- 开启日志（ALL），关闭日志（OFF）

```xml
<root level="ALL">
    <appender-ref ref="STDOUT" />
    <appender-ref ref="FILE" />
</root>
```

### 日志级别

- 日志级别指的是日志信息的类型，日志都会分级别，常见的日志级别如下（级别由低到高）：

| 日志级别 |                             说明                             |                           记录方式                           |
| :------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|  trace   |              追踪，记录程序运行轨迹【使用很少】              |                       log.trace("...")                       |
|  debug   | 调试，记录程序调试过程中的信息，实际应用中一般将其视为最低级别【使用较多】 |                       log.debug("...")                       |
|   info   | 记录一般信息，描述程序运行的关键事件，如：网络连接、io 操作【使用较多】 | [log.info](https://link.wtturl.cn/?target=https%3A%2F%2Flog.info&scene=im&aid=497858&lang=zh)("...") |
|   warn   |           警告信息，记录潜在有害的情况【使用较多】           |                       log.warn("...")                        |
|  error   |                     错误信息【使用较多】                     |                       log.error("...")                       |

- 可以在配置文件中，灵活的控制输出那些类型的日志。（**大于等于配置**的日志级别的日志才会输出）

```xml
<root level="info">
    <appender-ref ref="STDOUT" />
    <appender-ref ref="FILE" />
</root>
```



## 实际使用

1. 在需要日志的类上加上注解@Slf4j
2. 添加私有变量Logger对象
3. 以前sout输出的信息更换为更灵活高级的log.xxx

```java
@Slf4j
@RestController
public class DeptController {

    @Autowired
    private DeptService deptService;
    /**
     * 根据ID删除部门
     */
    @DeleteMapping("/depts")
    public Result delete(Integer id){
        log.info("根据ID删除部门: {}", id); //System.out.println("根据ID删除部门: " + id);
        deptService.delete(id);
        return Result.success();
    }

}
```





# 分页查询

## 底层原理

![image-20260806112912413](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260806112912413.png)



## @requestParam设置默认参数

```java
@GetMapping
public Result page(@RequestParam(defaultValue = "1") Integer page,
                   @RequestParam(defaultValue = "10") Integer pageSize) {
    log.info("分页查询,参数:{},{}", page, pageSize);
    PageResult<Emp> pageResult = empService.page(page, pageSize);
    return Result.success(pageResult);
}
```





## 原始方式

mapper 层

```java
//统计符合条件的总记录数
@Select("select count(*) from emp e ... ")
public Long count();

//查询结果列表
@Select("select e.* from emp e ... limit #{start},#{pageSize}")
public List<Emp> list(Integer start , Integer pageSize)
```

service 层

```java
public PageResult<Emp> page(Integer page, Integer pageSize) {
    //1. 获取总记录数
    Long total = empMapper.count();
    //2. 获取数据列表
    Integer start = (page - 1) * pageSize;
    List<Emp> empList = empMapper.list(start, pageSize);
    //3. 封装分页结果
    return new PageResult<Emp>(total, empList);
}
```



## PageHelper

PageHelper 是第三方提供的在 Mybatis 框架中用来实现分页的插件，用来简化分页操作，提高开发效率。

### 具体操作步骤

1. 引入 PageHelper 的依赖

```xml
<!-- 分页插件PageHelper -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>1.4.7</version>
</dependency>
```

2. 定义 Mapper 接口的查询方法 (无需考虑分页)

```java
//查询员工数据
@Select("select e.* from emp e ... ")
public List<Emp> list();
```

3. 在 Service 方法中实现分页查询

```java
public PageResult<Emp> page(Integer page, Integer pageSize) {
    //1. 设置分页参数
    PageHelper.startPage(page, pageSize);
    //2. 调用Mapper接口方法
    List<Emp> empList = empMapper.list();
    //3. 解析并封装结果
    Page<Emp> p = (Page<Emp>) empList;
    return new PageResult<Emp>(p.getTotal(), p.getResult());
}
```



### 实现机制

![image-20260806190424861](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260806190424861.png)



### 注意事项

a．SQL 语句结尾不要加分号 (；)

b．PageHelper 只会对紧跟在其后的第一条 SQL 语句进行分页处理



## 条件分页查询

### @DateTimeFormat

日期时间类型参数接收时，需要通过 @DateTimeFormat 注解指定前端传递的日期格式

```java
@GetMapping
public Result page(@RequestParam(defaultValue = "1")Integer page, @RequestParam(defaultValue = "10")Integer pageSize,
        String name , Integer gender,
        @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate begin,
        @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate end){
    log.info("分页查询，参数: {}, {}, {}, {}, {}, {}",page,pageSize,name,gender,begin,end);
    PageResult<Emp> pageResult = empService.page(page,pageSize,name,gender,begin,end);
    return Result.success(pageResult);
}
```



### 优化

- 如果 controller 方法的参数较多，且未来可能继续增加，这会使得方法签名变得复杂难以维护，此时可以考虑将多个请求参数封装为一个对象。
- 请求参数：/emps?name = 张 & gender=1&begin=2007-09-01&end=2022-09-01&page=1&pageSize=10

**EmpQueryParam**

```java
@Data
public class EmpQueryParam {
    private Integer page = 1; // 当前页码
    private Integer pageSize = 10; // 每页记录数
    private String name; // 员工姓名
    private Integer gender; // 员工性别
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate begin; // 入职日期
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate end; // 入职日期
}
```

**EmpController**

```java
@GetMapping
public Result page(EmpQueryParam empQueryParam){
    log.info("分页查询，参数：{}",empQueryParam);
    PageResult<Emp> pageResult = empService.page(empQueryParam);
    return Result.success(pageResult);
}
```



### 动态SQL

- 随着用户的输入或外部条件的变化而变化的 SQL 语句，我们称为 动态 SQL。
- `<if>`：判断条件是否成立，如果条件为 true，则拼接 SQL。

- `<where>`：根据查询条件，来生成 where 关键字，并会自动去除条件前面多余的 and 或 or。

```xml
<select id="list" resultType="com.itheima.pojo.Emp">
    SELECT e.*, d.name AS deptName FROM emp e LEFT JOIN dept d ON e.dept_id = d.id
    <where>
        <if test="name != null and name != ''">
            e.name like concat('%',#{name},'%')
        </if>
        <if test="gender != null">
            and e.gender = #{gender}
        </if>
        <if test="begin != null and end != null">
            and e.entry_date between #{begin} and #{end}
        </if>
    </where>
    order by e.update_time desc
</select>
```



# Spring事务管理

## 控制事务

- 注解: @Transactional
- 作用：将当前方法交给 spring 进行事务管理，方法执行前，开启事务；成功执行完毕，提交事务；出现异常，回滚事务
- 位置：业务（service）层的方法上、类上、接口上

标注位置：**方法（推荐）**

```java
@Transactional
@Override
public void save(Emp emp) {
    //1.补全基础属性
    emp.setCreateTime(LocalDateTime.now());
    emp.setUpdateTime(LocalDateTime.now());
    //2.保存员工基本信息
    empMapper.insert(emp);
    int i = 1/0;
    //3.保存员工的工作经历信息 - 批量
    Integer empId = emp.getId();
    List<EmpExpr> exprList = ...
}
```

标注位置：类

```java
@Transactional
@Service
public class EmpServiceImpl implements EmpService {
```

标注位置：接口

```java
@Transactional
public interface EmpService {
```



## 配置日志

```yaml
# 配置日志信息,查看spring事务管理的底层日志
logging:
  level:
    org.springframework.jdbc.support.JdbcTransactionManager: debug
```



## 事务进阶

### rollbackFor

- rollbackFor 属性用于控制出现何种异常类型，回滚事务。（默认情况下，只有出现 RuntimeException 才会回滚）

```java
@Transactional(rollbackFor = {Exception.class})
@Override
public void save(Emp emp) {
    //1.保存员工基本信息
    emp.setCreateTime(LocalDateTime.now());
    emp.setUpdateTime(LocalDateTime.now());
    empMapper.insert(emp);
    //2. 保存员工的工作经历信息
    //... 省略
}
```

### propagation

事务传播行为：指的就是当一个事务方法被另一个事务方法调用时，这个事务方法应该如何进行事务控制

![image-20260809155927830](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260809155927830.png)

案例：

在新增员工信息时，无论成功或者失败，都要记录操作日志

思路：在记录操作日志的事务方法上添加@Transactional(propagation = REQUIRES_NEW)，创建一个新的事务





# 文件上传

## 前端页面

```xml
<form action="/upload" method="post" enctype="multipart/form-data">
    姓名: <input type="text" name="name" > <br>
    年龄: <input type="text" name="age" > <br>
    图像: <input type="file" name="file" > <br>
    <input type="submit" value="上传文件" name="submit">
</form>
```

## 服务端

### 接收并存储到本地

```java
@Slf4j
@RestController
public class UploadController {

    @PostMapping("/upload")
    public Result upload(String name, Integer age, MultipartFile file) throws IOException {
        log.info("name:{}, age:{}, file:{}", name, age, file.getOriginalFilename());
        // 获取原始文件名
        String originalFilename = file.getOriginalFilename();

        // 新的文件名
        String extension = originalFilename.substring(originalFilename.lastIndexOf("."));
        String newFilename = UUID.randomUUID().toString() + extension;

        // 保存文件
        file.transferTo(new File("G:/uploads/" + newFilename));
        return Result.success();
    }
}

```

### 设置文件传输大小

- 默认上传文件的最大大小为 1MB，超过大小需要在配置文件配置

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB # 最大单个文件大小
      max-request-size: 100MB # 最大请求总大小（包括所有文件和表单数据）
```



## 阿里云OSS

### 封装工具类并添加到容器中

```java
package com.guang.utils;

import com.aliyun.oss.*;
import com.aliyun.oss.common.auth.CredentialsProviderFactory;
import com.aliyun.oss.common.auth.EnvironmentVariableCredentialsProvider;
import com.aliyun.oss.common.comm.SignVersion;
import org.springframework.stereotype.Component;
import java.io.ByteArrayInputStream;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.UUID;

@Component
public class AliyunOSSOperator {

    private String endpoint = "https://oss-cn-beijing.aliyuncs.com";
    private String bucketName = "java-ai-202608";
    private String region = "cn-beijing";

    public String upload(byte[] content, String originalFilename) throws Exception {
        // 从环境变量中获取访问凭证。运行本代码示例之前，请确保已设置环境变量OSS_ACCESS_KEY_ID和OSS_ACCESS_KEY_SECRET。
        EnvironmentVariableCredentialsProvider credentialsProvider = CredentialsProviderFactory.newEnvironmentVariableCredentialsProvider();

        // 填写Object完整路径，例如202406/1.png。Object完整路径中不能包含Bucket名称。
        //获取当前系统日期的字符串,格式为 yyyy/MM
        String dir = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy/MM"));
        //生成一个新的不重复的文件名
        String newFileName = UUID.randomUUID() + originalFilename.substring(originalFilename.lastIndexOf("."));
        String objectName = dir + "/" + newFileName;

        // 创建OSSClient实例。
        ClientBuilderConfiguration clientBuilderConfiguration = new ClientBuilderConfiguration();
        clientBuilderConfiguration.setSignatureVersion(SignVersion.V4);
        OSS ossClient = OSSClientBuilder.create()
                .endpoint(endpoint)
                .credentialsProvider(credentialsProvider)
                .clientConfiguration(clientBuilderConfiguration)
                .region(region)
                .build();

        try {
            ossClient.putObject(bucketName, objectName, new ByteArrayInputStream(content));
        } finally {
            ossClient.shutdown();
        }

        return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
    }

}
```

### 具体使用

```java
package com.guang.controller;


import com.guang.pojo.Result;
import com.guang.utils.AliyunOSSOperator;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import java.io.File;

@Slf4j
@RestController
public class UploadController {
    /**
     * 阿里云OSS存储方案
     */
    @Autowired
    private AliyunOSSOperator aliyunOSSOperator;

    @PostMapping("/upload")
    public Result upload(MultipartFile file) throws Exception {
        log.info("上传文件：{}", file.getOriginalFilename());
        String url = aliyunOSSOperator.upload(file.getBytes(), file.getOriginalFilename());
        return Result.success(url);
    }
}
```

### 参数配置化

- 指将一些需要灵活变化的参数，配置在配置文件中，然后通过 @Value 注解来注入外部配置的属性。

#### @Value

适合参数较少的场景

application.yml

```yaml
aliyun:
  oss:
    endpoint: https://oss-cn-beijing.aliyuncs.com
    bucketName: java-ai
    region: cn-beijing
```

**AliyunOSSOperator**

```java
@Component
public class AliyunOSSOperator {
    @Value("${aliyun.oss.endpoint}")
    private String endpoint;j
    @Value("${aliyun.oss.bucketName}")
    private String bucketName;
    @Value("${aliyun.oss.region}")
    private String region;
}
```

#### @ConfigurationProperties

批量将多个属性注入到bean对象中

**AliyunOSSProperties**

```java
package com.guang.utils;


import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Data
@Component
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    String endpoint;
    String bucketName;
    String region;
}
```

**AliyunOSSOperator**

```java
package com.guang.utils;

import com.aliyun.oss.*;
import com.aliyun.oss.common.auth.CredentialsProviderFactory;
import com.aliyun.oss.common.auth.EnvironmentVariableCredentialsProvider;
import com.aliyun.oss.common.comm.SignVersion;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import java.io.ByteArrayInputStream;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.UUID;

@Component
public class AliyunOSSOperator {

    @Autowired
    private AliyunOSSProperties aliyunOSSProperties;

    public String upload(byte[] content, String originalFilename) throws Exception {
        String endpoint = aliyunOSSProperties.getEndpoint();
        String bucketName = aliyunOSSProperties.getBucketName();
        String region = aliyunOSSProperties.getRegion();

        // 从环境变量中获取访问凭证。运行本代码示例之前，请确保已设置环境变量OSS_ACCESS_KEY_ID和OSS_ACCESS_KEY_SECRET。
        EnvironmentVariableCredentialsProvider credentialsProvider = CredentialsProviderFactory.newEnvironmentVariableCredentialsProvider();

        // 填写Object完整路径，例如202406/1.png。Object完整路径中不能包含Bucket名称。
        //获取当前系统日期的字符串,格式为 yyyy/MM
        String dir = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy/MM"));
        //生成一个新的不重复的文件名
        String newFileName = UUID.randomUUID() + originalFilename.substring(originalFilename.lastIndexOf("."));
        String objectName = dir + "/" + newFileName;

        // 创建OSSClient实例。
        ClientBuilderConfiguration clientBuilderConfiguration = new ClientBuilderConfiguration();
        clientBuilderConfiguration.setSignatureVersion(SignVersion.V4);
        OSS ossClient = OSSClientBuilder.create()
                .endpoint(endpoint)
                .credentialsProvider(credentialsProvider)
                .clientConfiguration(clientBuilderConfiguration)
                .region(region)
                .build();

        try {
            ossClient.putObject(bucketName, objectName, new ByteArrayInputStream(content));
        } finally {
            ossClient.shutdown();
        }

        return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
    }

}
```



# @ResultMap

Mybatis 中封装查询结果，什么时候用 resultType，什么时候用 resultMap?

- 如果查询返回的字段名与实体的属性名可以直接对应上，用 resultType
- 如果查询返回的字段名与实体的属性名对应不上，或实体属性比较复杂，可以通过 resultMap 手动封装

```xml
<!--定义empResultMap-->
<resultMap id="empResultMap" type="com.guang.pojo.Emp">
    <id property="id" column="id"/>
    <result property="username" column="username"/>
    <result property="name" column="name"/>
    <result property="gender" column="gender"/>
    <result property="phone" column="phone"/>
    <result property="job" column="job"/>
    <result property="salary" column="salary"/>
    <result property="image" column="image"/>
    <result property="entryDate" column="entry_date"/>
    <result property="deptId" column="dept_id"/>
    <result property="createTime" column="create_time"/>
    <result property="updateTime" column="update_time"/>
    <!--封装工作经历信息-->
    <collection property="exprList" ofType="com.guang.pojo.EmpExpr">
        <id property="id" column="ee_id"/>
        <result property="begin" column="ee_begin"/>
        <result property="end" column="ee_end"/>
        <result property="company" column="ee_company"/>
        <result property="job" column="ee_job"/>
    </collection>
</resultMap>

<!--根据id获取员工信息-->
<select id="getInfoById" resultMap="empResultMap">
    select
        e.*,
        ee.id ee_id,
        ee.begin ee_begin,
        ee.end ee_end,
        ee.company ee_company,
        ee.job ee_job
    from emp e left join emp_expr ee on e.id = ee.emp_id
    where e.id = #{id};
</select>
```





# 异常处理

## 全局异常处理器

![image-20260811095323413](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260811095323413.png)

```java
package com.guang.exception;


import com.guang.pojo.Result;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DuplicateKeyException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler
    public Result handleException(Exception e){
        log.error("异常信息：{}", e);
        return Result.error("服务器错误");
    }

    @ExceptionHandler
    public Result handleDuplicateKeyException(DuplicateKeyException e){
        log.error("异常信息：{}", e);
        String message = e.getMessage();
        int i = message.indexOf("Duplicate entry");
        String errMsg = message.substring(i);
        String[] parts = errMsg.split(" ");
        return Result.error(parts[2] + " 已经存在");
    }
}
```

@RestControllerAdvice = @ControllerAdvice + @ResponseBody



# 会话技术

## 概述

会话：用户打开浏览器，访问 web 服务器的资源，会话建立，直到有一方断开连接，会话结束。在一次会话中可以包含多次请求和响应。

会话跟踪：一种维护浏览器状态的方法，服务器需要识别多次请求是否来自于同一浏览器，以便在同一次会话的多次请求间共享数据。

会话跟踪方案：

- 客户端会话跟踪技术：Cookie
- 服务端会话跟踪技术：Session
- 令牌技术

![image-20260812140811168](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812140811168.png)



## Cookie

![image-20260812161448615](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812161448615.png)

### 原理

- 响应头：Set‑Cookie
- 请求头：Cookie

### 使用

```java
/**
 * HttpSession演示
 */
@Slf4j
@RestController
public class SessionController {

    //设置Cookie
    @GetMapping("/c1")
    public Result cookie1(HttpServletResponse response){
        response.addCookie(new Cookie("login_username","itheima")); //设置Cookie/响应Cookie
        return Result.success();
    }

    //获取Cookie
    @GetMapping("/c2")
    public Result cookie2(HttpServletRequest request){
        Cookie[] cookies = request.getCookies();
        for (Cookie cookie : cookies) {
            if(cookie.getName().equals("login_username")){
                System.out.println("login_username: "+cookie.getValue()); //输出name为login_username的cookie
            }
        }
        return Result.success();
    }
}
```



## Session

![image-20260812163146746](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812163146746.png)

### 原理

- Session 的底层是基于 Cookie 的 (Set‑Cookie,Cookie)

### 使用

```java
/**
 * HttpSession演示
 */
@Slf4j
@RestController
public class SessionController {

    @GetMapping("/s1")
    public Result session1(HttpSession session){
        log.info("HttpSession-s1: {}", session.hashCode());

        session.setAttribute("loginUser", "tom"); //往session中存储数据
        return Result.success();
    }

    @GetMapping("/s2")
    public Result session2(HttpSession session){
        log.info("HttpSession-s2: {}", session.hashCode());

        Object loginUser = session.getAttribute("loginUser"); //从session中获取数据
        log.info("loginUser: {}", loginUser);
        return Result.success(loginUser);
    }
}

```



## 令牌

![image-20260812164029132](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812164029132.png)





# JWT令牌

## 概述

全称：JSON Web Token（[https://jwt.io/](https://link.wtturl.cn/?target=https%3A%2F%2Fjwt.io%2F&scene=im&aid=497858&lang=zh)）

定义了一种简洁的、自包含的格式，用于在通信双方以 json 数据格式安全的传输信息。

组成：

 ➢ 第一部分：Header (头)，记录令牌类型、签名算法等。 例如：{"alg":"HS256","type":"JWT"}

 ➢ 第二部分：Payload (有效载荷)，携带一些自定义信息、默认信息等。 例如：{"id":"1","username":"Tom"}

 ➢ 第三部分：Signature (签名)，防止 Token 被篡改、确保安全性。将 header、payload 融入，并加入指定密钥，通过指定签名算法计算而来

![image-20260812171433724](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812171433724.png)



## 生成 / 解析

### 引入jjwt的依赖

```xml
<!--JWT-->
<dependency>
	<groupId>io.jsonwebtoken</groupId>
	<artifactId>jjwt</artifactId>
	<version>0.9.1</version>
</dependency>
```

### 语法

```java
package com.guang;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import org.junit.jupiter.api.Test;

import java.util.Date;
import java.util.HashMap;
import java.util.Map;

public class JwtTest {

    /**
     * 生成JWT令牌
     */
    @Test
    public void testGenerateJwt() {
        Map<String, Object> dataMap = new HashMap<>();
        dataMap.put("id", "12345");
        dataMap.put("username", "admin");

        String jwt = Jwts.builder().signWith(SignatureAlgorithm.HS256, "aXRjYXN0") // 指定加密算法，密钥
                .addClaims(dataMap) // 添加自定义声明
                .setExpiration(new Date(System.currentTimeMillis() + 1000 * 3600 * 5)) // 设置过期时间
                .compact(); // 生成JWT令牌

        System.out.println("JWT Token: " + jwt);
    }

    /**
     * 解析JWT令牌
     */
    @Test
    public void testParseJwt() {
        String token = "eyJhbGciOiJIUzI1NiJ9.eyJpZCI6IjEyMzQ1IiwidXNlcm5hbWUiOiJhZG1pbiIsImV4cCI6MTc4NjU0OTg2Mn0.x4AEIWny8kd38zaub6dM-AiJTYXFw1IVphp99PjQcI8";
        Claims claims = Jwts.parser().setSigningKey("aXRjYXN0") // 指定密钥
                .parseClaimsJws(token) // 解析令牌
                .getBody(); // 获取自定义信息

        System.out.println(claims);
    }
}
```



## 工具类

```java
package com.guang.utils;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;

import java.util.Date;
import java.util.Map;

public class JwtUtils {

    private static String signKey = "SVRIRUlNQQ==";
    private static Long expire = 43200000L;

    /**
     * 生成JWT令牌
     * @return
     */
    public static String generateJwt(Map<String,Object> claims){
        String jwt = Jwts.builder()
                .addClaims(claims)
                .signWith(SignatureAlgorithm.HS256, signKey)
                .setExpiration(new Date(System.currentTimeMillis() + expire))
                .compact();
        return jwt;
    }

    /**
     * 解析JWT令牌
     * @param jwt JWT令牌
     * @return JWT第二部分负载 payload 中存储的内容
     */
    public static Claims parseJWT(String jwt){
        Claims claims = Jwts.parser()
                .setSigningKey(signKey)
                .parseClaimsJws(jwt)
                .getBody();
        return claims;
    }
}
```



## 登录成功后 - 生成令牌

```java
@Override
public LoginInfo login(Emp emp) {
    // 1. 调用Mapper接口方法，根据用户名和密码查询员工信息
    Emp e = empMapper.getEmpByUsernameAndPassword(emp.getUsername(), emp.getPassword());
    // 2. 判断员工信息是否存在
    if (e != null) {
        // 生成JWT令牌
        Map<String, Object> claims = new HashMap<>();
        claims.put("id", e.getId());
        claims.put("username", e.getUsername());
        String jwt = JwtUtils.generateJwt(claims);
        return new LoginInfo(e.getId(), e.getUsername(), e.getName(), jwt);
    }
    // 3. 不存在，返回null
    return null;
}
```





# Filter

## 快速入门

1. 定义 Filter：定义一个类，实现 Filter 接口，并实现其所有方法

```java
package com.guang.filter;

import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
@WebFilter("/*") // 拦截所有请求
public class DemoFilter implements Filter {
    // 初始化方法，web服务器启动的时候执行，只执行一次
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        log.info("初始化方法");
    }

    // 拦截方法，每次请求都会执行
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        log.info("拦截到请求...");
        // 放行
        filterChain.doFilter(servletRequest, servletResponse);
    }

    // 销毁方法，web服务器关闭的时候执行，只执行一次
    @Override
    public void destroy() {
        log.info("销毁方法");
    }
}
```

2. 配置 Filter：Filter 类上加 **@WebFilter** 注解，配置**拦截路径**。引导类上加 **@ServletComponentScan** 开启 Servlet 组件扫描

```java
package com.guang;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.server.servlet.context.ServletComponentScan;

@ServletComponentScan // 启用Servlet组件扫描
@SpringBootApplication
public class TliasWebManagementApplication {

    public static void main(String[] args) {
        SpringApplication.run(TliasWebManagementApplication.class, args);
    }

}

```



## 令牌校验

### 流程图

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812205036321.png" alt="image-20260812205036321" style="zoom:50%;" />

### 实现

```java
package com.guang.filter;

import com.guang.utils.JwtUtils;
import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
@WebFilter("/*")
public class TokenFilter implements Filter {
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) servletRequest;
        HttpServletResponse response = (HttpServletResponse) servletResponse;
        // 1. 获取请求路径
        String requestURI = request.getRequestURI();
        // 2. 判断是否是登录请求（包含/login），是则放行
        if (requestURI.contains("/login")) {
            log.info("登录请求，放行");
            filterChain.doFilter(servletRequest, servletResponse);
            return;
        }

        // 3. 获取请求头中的token（令牌）
        String token = request.getHeader("token");

        // 4. 判断令牌是否存在，不存在则响应401
        if (token == null || token.isEmpty()) {
            log.info("令牌不存在或为空");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 5. 解析令牌是否合法，不合法则响应401
        try {
            JwtUtils.parseJWT(token);
        } catch (Exception e) {
            log.info("令牌解析失败");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 6. 令牌合法，放行
        filterChain.doFilter(servletRequest, servletResponse);
    }
}
```



## 过滤器链

● 介绍：一个 web 应用中，可以配置多个过滤器，这多个过滤器就形成了一个过滤器链。

● 顺序：注解配置的 Filter，优先级是按照过滤器类名（字符串）的自然排序。

![image-20260812211235595](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260812211235595.png)



# Interceptor

## 概述

概念：是一种动态拦截方法调用的机制，类似于过滤器。Spring 框架中提供的，主要用来动态拦截控制器方法的执行。

作用：拦截请求，在指定的方法调用前后，根据业务需要执行预先设定的代码。



## 快速入门

1. 定义拦截器，实现 HandlerInterceptor 接口，并实现其所有方法

```java
package com.guang.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.jspecify.annotations.Nullable;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;

@Slf4j
@Component
public class DemoInterceptor implements HandlerInterceptor {
    // 在目标资源方法运行之前运行 - 返回值：true 放行，false 拦截
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        log.info("preHandle");
        return true;
    }

    // 在目标资源方法运行之后
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        log.info("postHandle");
    }

    // 在请求处理完成之后运行，用于资源清理
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable Exception ex) throws Exception {
        log.info("afterCompletion");
    }
}
```

2. 注册拦截器

```java
package com.guang.config;

import com.guang.interceptor.DemoInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

/**
 * 配置类
 */
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Autowired
    private DemoInterceptor demoInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(demoInterceptor).addPathPatterns("/**");
    }
}
```



## 令牌校验

```java
package com.guang.interceptor;

import com.guang.utils.JwtUtils;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

@Slf4j
@Component
public class TokenInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1. 获取请求路径
        String requestURI = request.getRequestURI();
        // 2. 判断是否是登录请求（包含/login），是则放行
        if (requestURI.contains("/login")) {
            log.info("登录请求，放行");
            return true;
        }

        // 3. 获取请求头中的token（令牌）
        String token = request.getHeader("token");

        // 4. 判断令牌是否存在，不存在则响应401
        if (token == null || token.isEmpty()) {
            log.info("令牌不存在或为空");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }

        // 5. 解析令牌是否合法，不合法则响应401
        try {
            JwtUtils.parseJWT(token);
        } catch (Exception e) {
            log.info("令牌解析失败");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }

        // 6. 令牌合法，放行
        return true;
    }
}
```



## 拦截路径

拦截器可以根据需求，配置不同的拦截路径：

```
@Override
public void addInterceptors(InterceptorRegistry registry) {
    registry.addInterceptor(demoInterceptor).addPathPatterns("/**").excludePathPatterns("/login");
}
```

`addPathPatterns`：需要拦截哪些资源

`excludePathPatterns`：不需要拦截哪些资源

| 拦截路径    | 含义                  | 举例                                                  |
| ----------- | --------------------- | ----------------------------------------------------- |
| `/*`        | 一级路径              | 能匹配 /depts，/emps，/login，不能匹配 /depts/1       |
| `/**`       | 任意级路径            | 能匹配 /depts，/depts/1，/depts/1/2                   |
| `/depts/*`  | /depts 下的一级路径   | 能匹配 /depts/1，不能匹配 /depts/1/2，/depts          |
| `/depts/**` | /depts 下的任意级路径 | 能匹配 /depts，/depts/1，/depts/1/2，不能匹配 /emps/1 |



## 执行流程

![image-20260813143203630](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260813143203630.png)

- Filter 与 Interceptor 区别：

1. 接口规范不同：过滤器需要实现 Filter 接口，而拦截器需要实现 HandlerInterceptor 接口
2. 拦截范围不同：过滤器 Filter 会拦截所有的资源，而 Interceptor 只会拦截 Spring 环境中的资源





# AOP

## 什么是AOP

AOP: Aspect Oriented Programming（**面向切面编程**、面向方面编程），可简单理解为就是**面向特定方法**编程

场景：案例中部分业务方法运行较慢，定位执行耗时较长的方法，此时需要统计每一个业务方法的执行耗时

![image-20260813142910069](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260813142910069.png)

优势：

减少重复代码

代码无侵入

提高开发效率

维护方便



## 快速入门 - 统计所有业务层方法的执行耗时

### 1．导入依赖：在 pom.xml 中引入 AOP 的依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

- 获取方法运行的开始时间
- 运行原始方法
- 获取方法运行结束时间，计算执行耗时

### 2．编写 AOP 程序：针对于特定的方法根据业务需要进行编程

```java
@Aspect
@Component
public class RecordTimeAspect {

    public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
        long beginTime = System.currentTimeMillis();
        Object result = pjp.proceed();
        long endTime = System.currentTimeMillis();
        log.info("执行耗时：{} ms", endTime - beginTime);
        return result;
    }
}
```



## 核心概念

![image-20260813165104541](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260813165104541.png)



## 执行流程

AOP底层是基于动态代理技术实现的

![image-20260813165151026](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260813165151026.png)



## 通知类型

- 根据通知方法执行时机的不同，将通知类型分为以下常见的五类：

1. @Around：环绕通知，此注解标注的通知方法在目标方法前、后都被执行
2. @Before：前置通知，此注解标注的通知方法在目标方法前被执行
3. @After ：后置通知，此注解标注的通知方法在目标方法后被执行，无论是否有异常都会执行
4. @AfterReturning： 返回后通知，此注解标注的通知方法在目标方法后被执行，有异常不会执行
5. @AfterThrowing ： 异常后通知，此注解标注的通知方法发生异常后执行

⚠注意 1：

@Around 环绕通知需要自己调用 ProceedingJoinPoint.proceed () 来让原始方法执行，其他通知不需要考虑目标方法执行

⚠注意 2：

@Around 环绕通知方法的返回值，必须指定为 Object，来接收原始方法的返回值。



## @PointCut

该注解的作用是将公共的切点表达式抽取出来，需要用到时引用该切点表达式即可

```java
@Pointcut("execution(* com.itheima.service.impl.DeptServiceImpl.*(..))")
public void pt(){}

@Around("pt()")
public Object recordTime(ProceedingJoinPoint joinPoint) throws Throwable {
```



## 通知顺序

当有多个切面的切入点都匹配到了目标方法，目标方法运行时，多个通知方法都会被执行。

执行顺序：

- 不同切面类中，默认按照切面类的**类名字母排序**：
  - 目标方法前的通知方法：字母排名靠前的先执行
  - 目标方法后的通知方法：字母排名靠前的后执行
- 用 **@Order (数字)** 加在切面类上来控制顺序
  - 目标方法前的通知方法：数字小的先执行
  - 目标方法后的通知方法：数字小的后执行



## 切入点表达式

### execution

```java
@Before("execution(public void com.itheima.service.impl.DeptServiceImpl.delete(java.lang.Integer))")
public void before(JoinPoint joinPoint){
```

- execution 主要根据方法的返回值、包名、类名、方法名、方法参数等信息来匹配，语法为：

  `execution(访问修饰符? 返回值 包名.类名.?方法名(方法参数) throws 异常?)`

- 其中带？的表示可以省略的部分

1. 访问修饰符：可省略（比如：public、protected）
2. 包名。类名：可省略
3. throws 异常：可省略（注意是方法上声明抛出的异常，不是实际抛出的异常）

- 可以使用通配符描述切入点

1. `*`：单个独立的任意符号，可以通配任意返回值、包名、类名、方法名、任意类型的一个参数，也可以通配包、类、方法名的一部分

   `execution(* com.*.service.*.update*(*))`

2. `..`：多个连续的任意符号，可以通配任意层级的包，或任意类型、任意个数的参数

   `execution(* com.itheima..DeptService.*(..))`

⚠️注意 1： 根据业务需要，可以使用 且（&&）、或（||）、非（!） 来组合比较复杂的切入点表达式。

### @annotation

- @annotation 切入点表达式，用于匹配标识有特定注解的方法。

```java
@Around("@annotation(com.itheima.anno.LogOperation)")
public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
    long startTime = System.currentTimeMillis();
    Object result = joinPoint.proceed();
}
```

```java
@LogOperation
@DeleteMapping
public Result delete(Integer id){
    System.out.println("根据ID删除部门数据：" + id);
    deptService.delete(id);
    return Result.success();
}

@LogOperation
@PostMapping
public Result save(@RequestBody Dept dept){
    System.out.println("新增部门数据：" + dept);
    deptService.save(dept);
    return Result.success();
}
```



## 连接点

- 在 Spring 中用 **JoinPoint** 抽象了连接点，用它可以获得方法执行时的相关信息，如目标类名、方法名、方法参数等。

➤ 对于 @Around 通知，获取连接点信息只能使用 ProceedingJoinPoint

➤ 对于其它四种通知，获取连接点信息只能使用 JoinPoint ，它是 ProceedingJoinPoint 的父类型

```java
package com.itheima.aop;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Slf4j
@Aspect
@Component
public class MyAspect {

    @Before("execution(* com.itheima.service.impl.*.*(..))")
    public void before(JoinPoint joinPoint) {
        log.info("before...");

        // 1. 获取目标对象
        Object target = joinPoint.getTarget();
        log.info("目标对象: {}", target);
        // 2. 获取目标类
        String name = joinPoint.getTarget().getClass().getName();
        log.info("目标类: {}", name);
        // 3. 获取目标方法
        String methodName = joinPoint.getSignature().getName();
        log.info("目标方法: {}", methodName);
        // 4. 获取目标方法参数
        Object[] args = joinPoint.getArgs();
        log.info("目标方法参数: {}", args);
    }
}
```



## 案例 - 记录部门操作日志

### 切面类

```java
package com.guang.aop;

import com.guang.mapper.OperateLogMapper;
import com.guang.pojo.OperateLog;
import com.guang.utils.CurrentHolder;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.Arrays;

@Aspect
@Component
public class OperateLogAspect {
    
    // 修改切入点：拦截 com.itheima.controller 包下的所有方法
    @Pointcut("execution(* com.guang.controller.DeptController.*(..))")
    public void controllerPointcut() {
    }

    @Autowired
    private OperateLogMapper operateLogMapper;

    /**
     * 部门操作日志切面
     */
    @Around("controllerPointcut()")
    public Object logOperation(ProceedingJoinPoint joinPoint) throws Throwable {
        // 获取方法名
        String methodName = joinPoint.getSignature().getName();
        
        // 判断是否为增删改操作
        boolean isModify = methodName.startsWith("add") 
            || methodName.startsWith("insert")
            || methodName.startsWith("update")
            || methodName.startsWith("delete");
        
        // 如果是查询方法，直接放行，不记录日志
        if (!isModify) {
            return joinPoint.proceed();
        }
        
        // 增删改方法记录日志
        long startTime = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long endTime = System.currentTimeMillis();

        // 构建日志对象
        OperateLog operateLog = new OperateLog();
        operateLog.setOperateEmpId(getCurrentUserId());
        operateLog.setOperateTime(LocalDateTime.now());
        operateLog.setClassName(joinPoint.getTarget().getClass().getName());
        operateLog.setMethodName(methodName);
        operateLog.setMethodParams(Arrays.toString(joinPoint.getArgs()));
        operateLog.setReturnValue(result.toString());
        operateLog.setCostTime(endTime - startTime);

        operateLogMapper.insert(operateLog);
        return result;
    }

    /**
     * 获取当前用户ID
     */
    private Integer getCurrentUserId() {
        return CurrentHolder.getCurrentId();
    }
}
```

### ThreadLocal

- ThreadLocal 并不是一个 Thread，而是 Thread 的局部变量。
- ThreadLocal 为每个线程提供一份单独的存储空间，具有线程隔离的效果，不同的线程之间不会相互干扰。

> 源码片段：

```
public class Thread implements Runnable {
    /* ThreadLocal values pertaining to this thread. This map is maintained
     * by the ThreadLocal class. */
    ThreadLocal.ThreadLocalMap threadLocals = null;
}
```

每个线程内部持有 `ThreadLocalMap`（线程本地变量）

![image-20260814113029801](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260814113029801.png)

### ThreadLocal 常用方法：

- `public void set(T value)` 设置当前线程的线程局部变量的值
- `public T get()` 返回当前线程所对应的线程局部变量的值
- `public void remove()` 移除当前线程的线程局部变量



### 获取当前登录员工

![image-20260814113202905](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260814113202905.png)

1. 定义 ThreadLocal 操作的工具类，用于操作当前登录员工 ID

```java
package com.guang.utils;

public class CurrentHolder {

    private static final ThreadLocal<Integer> CURRENT_LOCAL = new ThreadLocal<>();

    public static void setCurrentId(Integer employeeId) {
        CURRENT_LOCAL.set(employeeId);
    }

    public static Integer getCurrentId() {
        return CURRENT_LOCAL.get();
    }

    public static void remove() {
        CURRENT_LOCAL.remove();
    }
}
```

2. 在 TokenInterceptor 中，解析完当前登录员工 ID，将其存入 ThreadLocal（用完之后需将其删除）

```java
@Slf4j
@Component
public class TokenInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // ...
        // 5. 解析令牌是否合法，不合法则响应401
        try {
            Claims claims = JwtUtils.parseJWT(token);
            // id存入线程变量
            Integer empId = Integer.valueOf(claims.get("id").toString());
            CurrentHolder.setCurrentId(empId);
            log.info("当前登录员工ID：{}，将其存入线程变量", empId);
        } catch (Exception e) {
            log.info("令牌解析失败");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }

        // 6. 令牌合法，放行
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        // 1. 清理线程变量
        CurrentHolder.remove();
    }
}
```

3. 在 AOP 程序中，从 ThreadLocal 中获取当前登录员工的 ID

```java
/**
* 获取当前用户ID
*/
private Integer getCurrentUserId() {
	return CurrentHolder.getCurrentId();
}
```





# SpringBoot原理篇

## 配置

- SpringBoot 配置优先级（低 -> 高）：

1. application.yaml（忽略）
2. application.yml
3. application.properties
4. java 系统属性（-Dxxx=xxx）
5. 命令行参数（--xxx=xxx）



## 自动配置

为什么**第三方依赖**中使用 @Component 及其衍生注解声明 bean 不生效？

- 基于 @Component 及其衍生注解声明的 bean 要想生效，需要被**组件扫描注解扫描到**

2．有哪些方案可以使其生效呢？

a．通过 @ComponentScan 注解扫描指定的包

b．通过 @Import 注解将其导入到 IOC 容器中（四种常见方式）

### 实现方案a

![image-20260814193127708](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260814193127708.png)

### 实现方案b

![image-20260814193225978](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260814193225978.png)

```java
package com.itheima;

import ...

//自动配置实现方案一：@Component + @ComponentScan
//@ComponentScan(basePackages = {"com.example", "com.itheima"})

//自动配置实现方案二：@Import
//@Import(TokenParser.class) //普通类
//@Import(HeaderConfig.class) //配置类
//@Import(MyImportSelector.class) //ImportSelector实现类 - 批量导入

@EnableHeaderConfig
@SpringBootApplication //具备组件扫描功能，但是默认扫描的是启动类所在包及其子包
public class SpringbootWebConfigApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringbootWebConfigApplication.class, args);
    }

}
```

通过@Import（ImportSelector实现类）批量导入

```java
package com.example;

import ...

public class MyImportSelector implements ImportSelector {

    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        return new String[]{"com.example.HeaderConfig", "com.example.TokenParser"};
    }

}
```

第三方依赖提供方设计的注解，底层用到了@Import

```java
package com.example;

import ...

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Import(MyImportSelector.class)
public @interface EnableHeaderConfig {
}
```



### 源码追踪

![image-20260815092546225](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815092546225.png)

![image-20260815092749936](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815092749936.png)



### @Conditional

![image-20260815095012342](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815095012342.png)



### 小结

1. @Conditional 及其衍生注解的作用是什么？

- 满足给定条件后，注册对应的 bean 对象到 Spring IOC 容器中。

2. @Conditional 及其衍生注解可以作用在什么地方？

- 方法上：针对于当前这个方法声明的 bean
- 类上：针对于这个类中所有的方法声明的 bean

3. 自己定义自动配置类的核心是什么？ 如何完成自动配置？

- 定义自动配置类
- 将自动配置类配置在 META‑INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports 文件中





# 后端开发总结

![image-20260816104014762](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816104014762.png)

![image-20260816104047719](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816104047719.png)

SpringMVC是Spring framework的一部分，提供对web程序的支持

SpringBoot底层又依赖于Spring framework

SpringMVC + Spring framework + Mybatis就是我们常说的SSM





# 前端打包部署

## 打包

运行 build ---> dist

![image-20260821101024112](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260821101024112.png)



## 部署（Nginx）

将 dist 目录下的打包好的文件 ---> nginx/html 目录中

### 介绍

Nginx 是一款轻量级的 Web 服务器 / 反向代理服务器及电子邮件（IMAP/POP3）代理服务器。其特点是占有内存少，并发能力强，在各大型互联网公司都有非常广泛的使用。

官网：https://nginx.org/

### 快速入门

1. 部署：将打包好的 dist 目录下的文件，复制到 nginx 安装目录的 html 目录下

![image-20260821102309842](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260821102309842.png)

2. 启动：双击 nginx.exe 文件即可，Nginx服务器默认占用 80 端口号



注意：Nginx 默认占用 80 端口号，如果 80 端口号被占用，可以在 nginx.conf 中修改端口号。(netstat -ano | findstr 80)

### nginx 命令

- 启动：nginx.exe
- 重载：nginx.exe -s reload
- 停止：nginx.exe -s stop

### nginx 配置

```
server {
        listen       80;
        server_name  localhost;
        client_max_body_size 10m;

        location / {
           root   html;
           index  index.html index.htm;
           # 找不到页面交由前端处理 SPA应用必备
           try_files $uri $uri/ /index.html;
        }
        
        # 反向代理
       location ^~ /api/ {
          rewrite ^/api/(.*)$ /$1 break;
          proxy_pass http://localhost:8080;
       }
        
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
           root   html;
        }
}
```



# 前端项目部署

## 配置更改

### axios请求

将utils/request.js模块中的BaseUrl从localhost改为具体IP地址

### 支持SPA部署到Nginx

**这是非常典型的 Vue/React 单页应用（SPA）部署到 Nginx 后出现的问题！**

你的前端项目是 **Vue 或 React** 开发的 **单页应用（SPA）**，它有自己的前端路由（如 `/login`、`/home`、`/depts`）。但**这些路由是前端路由，不是后端接口**。

当你在浏览器直接访问 `http://192.168.238.56/login` 时：

1. 浏览器向 Nginx 请求 `/login` 路径
2. Nginx 在静态目录中查找 `login` 文件（或 `login.html`）
3. 没找到 → 返回 **404**

而当你在应用内部点击链接（如退出登录跳转到 `/login`）时：

1. 前端路由接管了跳转，在内存中切换页面
2. 没有真正向服务器发送请求
3. 所以能正常显示

**这就是 SPA 需要配置** **try_files** 的原因！**

------

#### 解决方案

修改 Nginx 配置，支持 SPA 前端路由

**编辑 Nginx 配置文件：**

```bash
vim /etc/nginx/nginx.conf
```

**在 `server` 块中添加或修改 `location /` 配置：**

```nginx
server {
    listen 80;
    server_name 192.168.238.56;
    
    # 前端静态文件目录
    root /usr/share/nginx/html;  # 改成你的实际路径
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # 如果前端 API 请求需要代理到后端
    location /api/ {
        proxy_pass http://127.0.0.1:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**核心配置是这一行：**

```nginx
try_files $uri $uri/ /index.html;
```

它的意思是：

- 先尝试访问请求的文件（`$uri`）
- 如果找不到，尝试访问目录（`$uri/`）
- 如果还找不到，返回 `index.html`（让前端路由去处理）



## 打包运行

1. 将打包好的静态资源上传到 nginx 的 html 目录中 
2. 配置 nginx 的配置文件，在 conf/nginx.conf 中配置反向代理服务器及路径重写规则

```
server {
	listen        80;
	server_name  localhost;
	client_max_body_size 10m;
	location / {
		root    html;
		index   index.html index.htm;
		try_files $uri $uri/ /index.html;
	}
	location ^~ /api/ {
		rewrite ^/api/(.*)$ /$1 break;
		proxy_pass  http://localhost:8080;
	}
}
```

3. 在 nginx 的安装目录中，执行 sbin 目录下的 nginx 命令启动 nginx 服务：`sbin/nginx` 或 `sbin/nginx -s reload`





# 后端项目部署

## 配置更改

### 数据库

数据库url从localhost改为虚拟机IP地址

```yaml
# 数据库连接信息
datasource:
  url: jdbc:mysql://192.168.238.56:3306/tlias
  driver-class-name: com.mysql.cj.jdbc.Driver
```

### 日志

Logback日志记录配置

```xml
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
        <!-- 日志文件输出的文件名, %i表示序号 -->
        <FileNamePattern>/usr/local/tlias-app/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
```

### OSS

阿里云OSS环境变量配置



## 打包运行

- 执行运行 jar 包之后，会占用前台窗口，窗口关闭服务也就停了。可以使用 nohup 指令，后台运行服务，执行指令：

```bash
nohup java -jar xxxxxx.jar &> tlias.log &
```

- 查看进程：`ps -ef | grep xxxx`

> 补充：原图命令 `&>` 是标准输出 + 错误输出重定向；末尾的 `&` 代表放到后台执行。





# Docker部署 - 服务器端

## 构建镜像

### 更改配置并打jar包

#### 修改数据库

由于在同一个网络，容器之间可以通过名字互通，将ip改为名字

```yaml
  # 数据库连接信息
  datasource:
    url: jdbc:mysql://mysql:3306/tlias
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: 123
```

#### 日志路径

放在镜像的根目录即可

```xml
<FileNamePattern>/tlias/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
```



### 编写Dockerfile

#### 修改环境变量

```dockerfile
# 使用 CentOS 7 作为基础镜像
FROM centos:7

# 添加 JDK 到镜像中
COPY jdk17.tar.gz /usr/local/
RUN tar -xzf /usr/local/jdk17.tar.gz -C /usr/local/ &&  rm /usr/local/jdk17.tar.gz

# 设置环境变量
ENV JAVA_HOME=/usr/local/jdk-17.0.10
ENV PATH=$JAVA_HOME/bin:$PATH

ENV OSS_ACCESS_KEY_ID=*****************ygy*********
ENV OSS_ACCESS_KEY_SECRET=*****************ygy*********

#统一编码
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

# 创建应用目录
RUN mkdir -p /tlias
WORKDIR /tlias

# 复制应用 JAR 文件到容器
COPY  tlias.jar  tlias.jar

# 暴露端口
EXPOSE 8080

# 运行命令
ENTRYPOINT ["java","-jar","/tlias/tlias.jar"]
```

#### 执行构建

```
[root@localhost local]# mkdir tlias-docker-app
[root@localhost local]# cd tlias-docker-app/
[root@localhost tlias-docker-app]# ll
总用量 222116
-rw-r--r--. 1 root root       705 8月  25 10:25 Dockerfile
-rw-r--r--. 1 root root 182487685 8月  25 10:25 jdk17.tar.gz
-rw-r--r--. 1 root root  44951052 8月  25 10:25 tlias.jar
[root@localhost tlias-docker-app]# docker build -t tlias:1.0 .
```

#### 

## 部署容器

注意加入到和mysql同一个网络中

```bash
docker run -d --name tlias-server -p 8080:8080 --network guang tlias:1.0
```

查看日志

```bash
docker logs -f tlias-server
```



# Docker部署 - 前端

1. 根目录下创建tlias-nginx，里面有两个文件夹conf 和 html用于挂载
2. conf 中 nginx.conf，注意代理ip改为容器名即可，因为在同一个网络

```

#user  nobody;
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  localhost;
        client_max_body_size 10m;
        
        location / {
            root   /usr/share/nginx/html;
            index  index.html index.htm;
            try_files $uri $uri/ /index.html;
        }

        location ^~ /api/ {
			rewrite ^/api/(.*)$ /$1 break;
			proxy_pass http://tlias-server:8080;
        }
    }

}
```

3. 创建容器

```bash
docker run -d \
 --name nginx-tlias \
 -v /root/tlias-nginx/html:/usr/share/nginx/html \
 -v /root/tlias-nginx/conf/nginx.conf:/etc/nginx/nginx.conf \
 --network guang \
 -p 80:80 \
nginx:1.20.2
```

