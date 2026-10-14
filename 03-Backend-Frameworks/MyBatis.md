# MyBatis

## 概述

MyBatis是一款优秀的 **持久层** 框架，用于 **简化JDBC** 的开发

官网：[MyBatis 3 | 简介 – mybatis](https://mybatis.org/mybatis-3/zh_CN/index.html)

![image-20260803194608636](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803194608636.png)



## 准备工作

1. 创建SpringBoot模块并添加依赖

   <img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803200105442.png" alt="image-20260803200105442" style="zoom: 67%;" />

2. 配置MyBatis（在application.properties中的数据库连接信息）

​		2. 1 设置文件编码为UTF-8<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803200134798.png" alt="image-20260803200134798" style="zoom: 67%;" />

	2. 2 填写数据库连接信息

```properties
spring.application.name=springboot-mybatis-quickstart

# 数据库连接信息
spring.datasource.url=jdbc:mysql://localhost:3306/itcast
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=ytlh202407
```



## 入门程序

### 定义实体类 - User.java

```java
package com.guang.beans;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id; //ID
    private String username; //用户名
    private String password; //密码
    private String name; //姓名
    private Integer age; //年龄
}
```

### 封装接口 - Mapper

```java
package com.guang.mapper;

import com.guang.beans.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper // 应用程序在运行过程中，创建的Mapper接口的实现类对象，会作为Spring Bean对象加入到Spring容器中
public interface UserMapper {
    /**
     * 查询所有用户
     */
    @Select("select * from user")
    public List<User> findAll();
}
```

### 运行测试

```java
package com.guang;

import com.guang.beans.User;
import com.guang.mapper.UserMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.List;

@SpringBootTest // SpringBoot单元测试的注解 - 当前测试类中的测试方法运行时，会启动整个SpringBoot项目
class SpringbootMybatisQuickstartApplicationTests {

    @Autowired
    private UserMapper userMapper;
    @Test
    public void testFindAll() {
        List<User> userList = userMapper.findAll();
        userList.forEach(user -> System.out.println(user));
    }

}
```

### 结果输出

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.0.7)

...
User(id=1, username=daqiao, password=123456, name=大乔, age=22)
User(id=2, username=xiaoqiao, password=123456, name=小乔, age=18)
User(id=3, username=diaochan, password=123456, name=貂蝉, age=24)
User(id=4, username=lvbu, password=123456, name=吕布, age=28)
User(id=5, username=zhaoyun, password=12345678, name=赵云, age=27)
2026-08-03T20:14:37.882+08:00  INFO 14252 --- [springboot-mybatis-quickstart] [ionShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown initiated...
2026-08-03T20:14:37.885+08:00  INFO 14252 --- [springboot-mybatis-quickstart] [ionShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown completed.

Process finished with exit code 0
```



## 辅助配置

### SQL提示

默认在Mybatis中配置的SQL语句是不识别的，可以做如下配置：

![image-20260804111731157](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804111731157.png)

idea和数据库没有建立连接，不识别表信息，可以在idea中配置MySQL数据库连接

![image-20260804111855755](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804111855755.png)



### 配置Mybatis的日志输出

默认情况下，在 Mybatis 中，SQL 语句执行时，我们并看不到 SQL 语句的执行日志。加入如下配置，即可查看日志：

application.properties

```properties
#mybatis的配置
mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

日志输出结果

==> 表示输入给数据库的信息

<== 表示数据库返回的信息

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.0.7)
...
==>  Preparing: select * from user
==> Parameters: 
<==    Columns: id, username, password, name, age
<==        Row: 1, daqiao, 123456, 大乔, 22
<==        Row: 2, xiaoqiao, 123456, 小乔, 18
<==        Row: 3, diaochan, 123456, 貂蝉, 24
<==        Row: 4, lvbu, 123456, 吕布, 28
<==        Row: 5, zhaoyun, 12345678, 赵云, 27
<==      Total: 5
Closing non transactional SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@2ccc9681
```



## 数据库连接池

数据库连接池是个容器，负责分配、管理数据库连接 (Connection)。

它允许应用程序重复使用一个现有的数据库连接，而不是再重新建立一个。

释放空闲时间超过最大空闲时间的连接，来避免因为没有释放连接而引起的数据库连接遗漏。

### 优势

1．资源重用

2．提升系统响应速度

3．避免数据库连接遗漏

### 标准接口 - DataSource

官方（Sun）提供的数据库连接池接口，由第三方组织实现此接口

功能：获取连接

```java
Connection getConnection() throws SQLException;
```

### 常见产品

C3P0、DBCP较少用，Druid和Hikari较常用

![image-20260804110634406](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804110634406.png)

- Druid（德鲁伊）
  - Druid 连接池是阿里巴巴开源的数据库连接池项目
  - 功能强大，性能优秀，是 Java 语言最好的数据库连接池之一

### 切换

pom.xml

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.2.19</version>
</dependency>
```

application.properities

```properties
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
spring.datasource.url=jdbc:mysql://localhost:3306/web
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=1234
```



## 增删改查

### #与$

| 符号   | 说明                                               | 场景                       | 优缺点               |
| :----- | :------------------------------------------------- | :------------------------- | :------------------- |
| #{...} | 占位符。执行时，会将#{...}替换为?，生成预编译SQL   | 参数值传递                 | 安全、性能高（推荐） |
| ${...} | 拼接符。直接将参数拼接在SQL语句中，存在SQL注入问题 | 表名、字段名动态设置时使用 | 不安全、性能低       |

### 接口编写

```java
package com.guang.mapper;

@Mapper // 应用程序在运行过程中，创建的Mapper接口的实现类对象，会作为Spring Bean对象加入到Spring容器中
public interface UserMapper {
    /**
     * 查询所有用户
     */
    @Select("select * from user")
    public List<User> findAll();

    /**
     * 根据id删除用户
     */
    @Delete("delete from user where id = #{id}")
    public Integer deleteById(Integer id);

    /**
     * 添加用户
     */
    @Insert("insert into user(username, password, name, age) values (#{username}, #{password}, #{name}, #{age})")
    public Integer insert(User user);

    /**
     * 修改用户
     */
    @Update("update user set username = #{username}, password = #{password}, name = #{name}, age = #{age} where id = #{id}")
    public Integer update(User user);

    /**
     * 根据用户名和密码查询用户
     */
    @Select("select * from user where username = #{username} and password = #{password}")
//    public User findByUsernameAndPassword(@Param("username") String username, @Param("password") String password);
      public User findByUsernameAndPassword(String username, String password);

}
```

说明：基于**官方骨架创建的springboot项目**中，接口编译时会保留方法形参名，**@Param注解可以省略**

### 测试使用

```java
package com.guang;

@SpringBootTest // SpringBoot单元测试的注解 - 当前测试类中的测试方法运行时，会启动整个SpringBoot项目
class SpringbootMybatisQuickstartApplicationTests {

    @Autowired
    private UserMapper userMapper;
    @Test
    public void testFindAll() {
        List<User> userList = userMapper.findAll();
        userList.forEach(user -> System.out.println(user));
    }

    @Test
    public void testDeleteById() {
        Integer result = userMapper.deleteById(5);
        System.out.println("影响的结果行数为" + result);
    }

    @Test
    public void testInsert() {
        User user = new User(null, "muzimi", "222333", "睦子米", 19);
        Integer result = userMapper.insert(user);
        System.out.println("影响结果行数：" + result);
    }

    @Test
    public void testUpdate() {
        User user = new User(1, "saki", "22333", "祥子", 19);
        Integer result = userMapper.update(user);
        System.out.println("影响结果行数：" + result);
    }

    @Test
    public void testFindByUsernameAndPassword() {
        User user = userMapper.findByUsernameAndPassword("muzimi", "222333");
        System.out.println(user);
    }

}
```



## XML配置文件

- 在 Mybatis 中，既可以通过**注解**配置 SQL 语句，也可以通过 **XML 配置文件**配置 SQL 语句。
- 默认规则：

1. XML 映射文件的名称与 Mapper 接口名称一致，并且将 XML 映射文件和 Mapper 接口放置在相同包下**（同包同名）**。
2. XML 映射文件的 namespace 属性为 Mapper 接口全限定名一致。
3. XML 映射文件中 sql 语句的 id 与 Mapper 接口中的方法名一致，并保持返回类型一致。

![image-20260804155153434](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804155153434.png)

### 示例

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.guang.mapper.UserMapper">
    <select id="findAll" resultType="com.guang.beans.User">
        select * from user
    </select>
</mapper>
```

那在 Mybatis 的开发中，到底使用注解开发还是使用 XML 开发呢？

使用 Mybatis 的注解，主要是来完成一些简单的增删改查功能。如果需要实现复杂的 SQL 功能，建议使用 XML 来配置映射语句



### @ResultType 和 @ResultMap

如果查询返回的字段名与实体的属性名可以直接对应上，用 resultType

如果查询返回的**字段名与实体的属性名对应不上，或实体属性比较复杂**，可以通过 resultMap 手动封装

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



### 辅助配置 - XML位置

如果没有遵守同包同名，可以配置XML映射文件的位置：

![image-20260804155807849](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260804155807849.png)

### MybatisX

一款基于 IDEA 的快速开发Mybatis的插件，为**效率**而生





## 数据封装

实体类属性名 和 数据库表查询返回的字段名一致，mybatis 会自动封装

如果实体类属性名 和 数据库表查询返回的字段名不一致，不能自动封装

![image-20260805100157980](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260805100157980.png)

### 不一致解决方案

- **手动结果映射**：通过 @Results 及 @Result 进行手动结果映射。

```java
@Results({
    @Result(column = "create_time", property = "createTime"),
    @Result(column = "update_time", property = "updateTime")
})
@Select("select id, name, create_time, update_time from dept order by update_time desc")
public List<Dept> findAll();
```

- **起别名**：在 SQL 语句中，对不一样的列名起别名，别名和实体类属性名一样。

```java
@Select("select id, name, create_time createTime, update_time updateTime from dept ...")
public List<Dept> findAll();
```

- **开启驼峰命名（推荐）**：如果字段名与属性名符合驼峰命名规则，mybatis 会自动通过驼峰命名规则映射。

```yaml
mybatis:
  configuration:
    map-underscore-to-camel-case: true
```





## 动态SQL

- 随着用户的输入或外部条件的变化而变化的 SQL 语句，我们称为 动态 SQL。

### if & where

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

### foreach

```xml
<insert id="insertBatch">
    insert into emp_expr (emp_id, begin, end, company, job) values
    <foreach collection="exprList" item="expr" separator=",">
        (#{expr.empId}, #{expr.begin}, #{expr.end}, #{expr.company}, #{expr.job})
    </foreach>
</insert>
```

`<foreach>`属性说明：

1. collection: 集合名称
2. item: 集合遍历出来的元素 / 项
3. separator: 每一次遍历使用的分隔符
4. open: 遍历开始前拼接的片段
5. close: 遍历结束后拼接的片段

### set

`<set>`：替换 set 关键字，去除字段之后多余的逗号 (，)

```xml
<!-- 根据ID修改员工基本信息 -->
<update id="updateById">
    update emp
    <set>
        <if test="username != null and username != ''">username=#{username},</if>
        <if test="password != null and password != ''">password #{password},</if>
        <if test="name != null and name != ''">name = #{name},</if>
        <if test="gender != null">gender = #{gender},</if>
        <if test="phone != null and phone != ''">phone = #{phone},</if>
        <if test="job != null">job = #{job},</if>
        <if test="salary != null">salary = #{salary},</if>
        <if test="image != null and image != ''">image = #{image},</if>
        <if test="entryDate != null">entry_date = #{entryDate},</if>
        <if test="deptId != null">dept_id = #{deptId},</if>
        <if test="updateTime != null">update_time = #{updateTime}</if>
    </set>
    where id = #{id}
</update>
```



## 主键返回 - @Options

- 在插入数据之后，如何获取到主键值 ？

```java
@Options(useGeneratedKeys = true, keyProperty = "id")
@Insert("...")
public void insert(...)
```

