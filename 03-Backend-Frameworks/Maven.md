# Maven

## 概述

### 介绍

Apache Maven 是一个项目管理和构建工具，它基于项目对象模型 (POM) 的概念，通过一小段描述信息来管理项目的构建



### 作用

➤ 方便的依赖管理

![image-20260730153510375](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730153510375.png)

➤ 标准的项目构建流程

![image-20260730153607732](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730153607732.png)

➤ 统一的项目结构

![image-20260730153703847](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730153703847.png)



## 仓库

用于存储资源，管理各种 jar 包。

### 分类

- 本地仓库：自己计算机上的一个目录。
- 中央仓库：由 Maven 团队维护的全球唯一的。仓库地址：[https://repo1.maven.org/maven2/](https://link.wtturl.cn/?target=https%3A%2F%2Frepo1.maven.org%2Fmaven2%2F&scene=im&aid=497858&lang=zh)
- 远程仓库 (私服)：一般由公司团队搭建的私有仓库。

![image-20260730154010256](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730154010256.png)

### 安装

1. 解压 apache-maven-3.9.4-bin.zip。
2. 配置**本地仓库**：修改 conf/settings.xml 中的 `<localRepository>` 为一个指定目录。

```xml
<localRepository>D:\develop\apache-maven-3.9.4\mvn_repo</localRepository>
```

3. 配置**阿里云私服**：修改 conf/settings.xml 中的 `<mirrors>` 标签，为其添加如下子标签

```xml
<mirror>
  <id>alimaven</id>
  <name>aliyun maven</name>
  <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
  <mirrorOf>central</mirrorOf>
</mirror>
```

4. 配置环境变量：MAVEN_HOME 为 maven 的解压目录，并将其 bin 目录加入 PATH 环境变量。



## IDEA集成

### 配置

![image-20260730163140898](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730163140898.png)

### 坐标

#### 什么是坐标？

- Maven 中的坐标是资源 (jar) 的唯一标识，通过该坐标可以唯一定位资源位置。
- 使用坐标来定义项目或引入项目中需要的依赖。

```xml
<!-- 项目自身坐标 -->
<groupId>com.guang</groupId>
<artifactId>maven-project</artifactId>
<version>1.0-SNAPSHOT</version>

<!-- 依赖坐标 -->
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-all</artifactId>
    <version>5.8.27</version>
</dependency>
```

#### Maven 坐标主要组成

- groupId：定义当前 Maven 项目隶属组织名称（通常是域名反写，例如：com.itheima）
- artifactId：定义当前 Maven 项目名称（通常是模块名称，例如 order-service、goods-service）
- version：定义当前项目版本号
  - SNAPSHOT：功能不稳定、尚处于开发中的版本，即快照版本
  - RELEASE：功能趋于稳定、当前更新停止，可以用于发行的版本



### 导入Maven项目

- 建议将要导入的 maven 项目**复制到你的项目目录下**
- 建议选择 maven 项目的 **pom.xml 文件**进行导入

方式一：File --> Project Structure --> Modules --> Import Module --> 选择 maven 项目的 pom.xml；

![image-20260730164231570](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730164231570.png)

方式二：Maven 面板 --> + (Add Maven Projects) --> 选择 maven 项目的 pom.xml；

![image-20260730164208411](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730164208411.png)



## 依赖

指当前项目运行所需要的 jar 包，一个项目中可以引入多个依赖

### 配置

1. 在 pom.xml 中编写 `<dependencies>` 标签

2. 在 `<dependencies>` 标签中 使用 `<dependency>` 引入坐标

3. 定义坐标的 groupId, artifactId, version

4. 点击刷新按钮，引入最新加入的坐标

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.1.4</version>
</dependency>
```

### 排除

排除依赖：指主动断开依赖的资源，被排除的资源**无需指定版本**

![image-20260730170824803](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730170824803.png)

![image-20260730171013014](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730171013014.png)



## 生命周期

Maven 的生命周期就是为了对所有的 maven 项目构建过程进行抽象和统一

### 分类

Maven 中有 3 套相互独立的生命周期：

- clean：清理工作。
- default：核心工作，如：编译、测试、打包、安装、部署等。
- site：生成报告、发布站点等。

![image-20260730171305403](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730171305403.png)

每套生命周期包含一些阶段（phase），阶段是有顺序的，后面的阶段依赖于前面的阶段

clean：移除上一次构建生成的文件

compile：编译项目源代码

test：使用合适的单元测试框架运行测试 (junit)

package：将编译后的文件打包，如：jar、war 等

install：安装项目到本地仓库

注意：在**同一套**生命周期中，当运行后面的阶段时，前面的阶段都会运行

如运行package，compile和test也会运行，而clean不会运行



## 测试

是一种用来促进鉴定软件的正确性、完整性、安全性和质量的过程

### 阶段

阶段划分：单元测试、集成测试、系统测试、验收测试

![image-20260730202016864](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730202016864.png)

### 测试方法

分为白盒测试、黑盒测试和灰盒测试

![image-20260730202130196](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730202130196.png)

![image-20260730202156699](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730202156699.png)



### 单元测试

针对最小的功能单元 (方法)，编写测试代码对其正确性进行测试

 **JUnit**：最流行的 Java 测试框架之一，提供了一些功能，方便程序进行单元测试（第三方公司提供）

![image-20260730202355342](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260730202355342.png)

#### 基本使用

在 pom.xml 中，引入 JUnit 的依赖

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.1</version>
</dependency>
```

在 test/java 目录下，创建测试类，并编写对应的测试方法，并在方法上声明 @Test 注解

```java
package com.guang;

import org.junit.jupiter.api.Test;

/**
 * 测试类
 */
public class UserServiceTest {
    @Test
    public void testGetAge() {
        UserService userService = new UserService();
        Integer age = userService.getAge("100000200010011011");
        System.out.println(age);
    }
}
```

运行单元测试（测试通过：绿色；测试失败：红色）

注意：

JUnit单元测试类名命名规范为：XxxxTest

JUnit单元测试的方法，**必须声明为 public void**

#### 断言

JUnit提供了一些辅助方法，用来帮我们确定被测试的方法是否按照预期的效果正常工作，这种方式称为**断言**

![image-20260731154851402](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260731154851402.png)

```java
/**
* 断言
*/
@Test
public void testGetGender() {
    UserService userService = new UserService();
    String gender = userService.getGender("100000200010011011");
    Assertions.assertEquals("男", gender, "性别判断逻辑有误");
}
```

#### 常见注解

JUnit中还提供了一些注解，常见的注解有以下几个：

![image-20260731155429985](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260731155429985.png)

```java
/**
* 参数化测试
* @param idcard
*/
@ParameterizedTest
@ValueSource(strings = {"100000200010011011", "100000200010011071", "100000200010011091"})
public void testGetGender2(String idcard) {
    UserService userService = new UserService();
    String gender = userService.getGender(idcard);
    Assertions.assertEquals("男", gender, "性别判断逻辑有误");
}
```



## 依赖范围

依赖的 jar 包，默认情况下，可以在任何地方使用。可以通过 `<scope>...</scope>` 设置其作用范围

### 作用范围

- 主程序范围有效。（main 文件夹范围内）
- 测试程序范围有效。（test 文件夹范围内）
- 是否参与打包运行。（package 指令范围内）

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.3</version>
    <scope>test</scope>
</dependency>
```

| scope 值        | 主程序 | 测试程序 | 打包（运行） | 范例        |
| --------------- | ------ | -------- | ------------ | ----------- |
| compile（默认） | Y      | Y        | Y            | log4j       |
| test            | -      | Y        | -            | junit       |
| provided        | Y      | Y        | -            | servlet-api |
| runtime         | -      | Y        | Y            | jdbc 驱动   |



## 常见问题解决方案

![image-20260731170938995](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260731170938995.png)

- 产生原因：由于网络原因，依赖**没有下载完整**导致的，在 maven 仓库中生成了 xxx.lastUpdated 文件，该文件不删除，不会再重新下载。
- 解决方案:

1. 根据 maven 依赖的坐标，找到仓库中对应的 **xxx.lastUpdated 文件，删除**，删除之后重新加载项目即可。
2. 通过命令（del /s *.lastUpdated）批量递归删除指定目录下的 xxx.lastUpdated 文件，删除之后重新加载项目即可。



## 分模块设计与开发

分模块设计是将项目按照功能模块 / 层拆分成若干个子模块

### 为什么

方便项目的管理维护、扩展，也方便模块间的相互引用，资源共享

![image-20260815125927953](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815125927953.png)

![image-20260815125956180](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815125956180.png)



### 策略

1．策略一：按照功能模块拆分，比如：公共组件、商品模块、搜索模块、购物车模块、订单模块等

2．策略二：按层拆分，比如：公共组件、实体类、控制层、业务层、数据访问层

3．策略三：按照功能模块 + 层拆分

![image-20260815130059951](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815130059951.png)

![image-20260815130137204](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815130137204.png)



## 继承

概念：**继承**描述的是两个工程间的关系，与 java 中的继承相似，子工程可以继承父工程中的配置信息，常见于依赖关系的继承。

作用：简化依赖配置、统一管理依赖

实现：`<parent> ... </parent>`



### 打包方式

jar：普通模块打包，springboot 项目基本都是 jar 包（内嵌 tomcat 运行）

war：普通 web 程序打包，需要部署在外部的 tomcat 服务器中运行

pom：父工程或聚合工程，该模块**不写代码，仅进行依赖管理**



### 实现

1．创建 maven 模块 tlias‑parent，该工程为父工程，**设置打包方式 pom** (默认 jar)

2．在**子工程**的 pom.xml 文件中，配置继承关系

3．在**父工程**中配置各个工程共有的依赖（子工程会自动继承父工程的依赖）

![image-20260815162651775](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815162651775.png)

父工程pom.xml

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.10</version>
    <relativePath/>
</parent>

<groupId>com.itheima</groupId>
<artifactId>tlias-parent</artifactId>
<version>1.0‑SNAPSHOT</version>
<packaging>pom</packaging>
```

子工程pom.xml

```xml
<parent>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0‑SNAPSHOT</version>
    <relativePath>../ tlias-parent/pom.xml</relativePath>
</parent>
```

注意：

- 在子工程中，配置了继承关系之后，坐标中的 **groupId 是可以省略**的，因为会自动继承父工程的
- relativePath 指定**父工程的 pom 文件的相对位置**（如果不指定，将从本地仓库 / 远程仓库查找）
- 若父子工程都配置了同一个依赖的不同版本，**以子工程的为准**



### 版本锁定

在maven中，可以在父工程的pom文件中通过 <dependencyManagement> 来统一管理依赖版本

![image-20260815165238810](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815165238810.png)



### 自定义属性

![image-20260815165713615](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815165713615.png)



## 聚合

将多个模块组织成一个整体，同时进行项目的构建

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260815173040019.png" alt="image-20260815173040019" style="zoom:50%;" />

**聚合工程**

一个不具有业务功能的 “空” 工程（有且仅有一个 pom 文件）

**作用**

快速构建项目（无需根据依赖关系手动构建，直接在聚合工程上构建即可）

**实现**

maven 中可以通过 `<modules>` 设置当前聚合工程所包含的子模块名称

```xml
<!--聚合-->
<modules>
    <module>../tlias-pojo</module>
    <module>../tlias-utils</module>
    <module>../tlias‑web‑management</module>
</modules>
```

⚠️注意：

聚合工程中所包含的模块，在构建时，会自动根据模块间的依赖关系设置构建顺序，与聚合工程中模块的配置书写位置无关。



### 与继承的区别与联系

- 联系：继承与聚合都属于**设计型模块，打包方式都为 pom**，常将两种关系制作到**同一个 pom 文件**中
- 区别：

1. 继承用于简化依赖配置、统一管理依赖版本，是在子工程中配置继承关系
2. 聚合用于快速构建项目，是在父工程 (聚合工程) 中配置聚合的模块





## 私服

### 介绍

- 私服是一种特殊的远程仓库，它是架设在局域网内的仓库服务，用来代理位于外部的中央仓库，用于解决团队内部的资源共享与资源同步问题。

![image-20260816102437992](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816102437992.png)

- 依赖查找顺序：
  - 本地仓库
  - 私服
  - 中央仓库

⚠️注意：私服在企业项目开发中，一个项目 / 公司，只需要一台即可（无需我们自己搭建，会使用即可）



### 资源上传与下载

![image-20260816102603836](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816102603836.png)

项目版本：

- RELEASE（发行版本）：功能趋于稳定、当前更新停止，可以用于发行的版本，存储在私服中的 RELEASE 仓库中
- SNAPSHOT（快照版本）：功能不稳定、尚处于开发中的版本，即快照版本，存储在私服的 SNAPSHOT 仓库中



1. 设置私服的访问用户名 / 密码（settings.xml 中的 servers 中配置）

```xml
<server>
    <id>maven-releases</id>
    <username>admin</username>
    <password>admin</password>
</server>
<server>
    <id>maven-snapshots</id>
    <username>admin</username>
    <password>admin</password>
</server>
```

2.IDEA 的 maven 工程的 pom 文件中配置上传（发布）地址

```xml
<distributionManagement>
    <repository>
        <id>maven-releases</id>
        <url>http://192.168.150.101:8081/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>maven-snapshots</id>
        <url>http://192.168.150.101:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

3. 设置私服依赖下载的仓库组地址（settings.xml 中的 mirrors、profiles 中配置）

```xml
<mirror>
    <id>maven-public</id>
    <mirrorOf>*</mirrorOf>
    <url>http://192.168.150.101:8081/repository/maven-public/</url>
</mirror>
```

```xml
<profile>
    <id>allow-snapshots</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <repositories>
        <repository>
            <id>maven-public</id>
            <url>http://192.168.150.101:8081/repository/maven-public/</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</profile>
```