# Java

## 注解

### @Data 注解详解

`@Data` 是 Lombok 提供的一个超级方便的组合注解。它就像是一个快捷方式，把下面几个常用的 Lombok 注解打包在了一起：

- **`@Getter` / `@Setter`**：为所有字段生成 `getter` 方法，并为所有**非 `final`** 的字段生成 `setter` 方法。
- **`@ToString`**：生成包含所有字段信息的 `toString()` 方法。
- **`@EqualsAndHashCode`**：生成 `equals()` 和 `hashCode()` 方法，会检查所有非 `transient` 的字段。
- **`@RequiredArgsConstructor`**：为 `final` 或标注了 `@NonNull` 的字段生成一个构造方法。

简单来说，只要给一个 Java 类加上 `@Data` 注解，它就会自动变成一个功能完整的 POJO（Plain Old Java Object）或 JavaBean。

#### 使用示例

**使用 Lombok 的代码**

```java
import lombok.Data;

@Data
public class User {
    private Long id;
    private String name;
    private String email;
}
```



**等价的传统 Java 代码** (由 Lombok 自动生成)

```java
public class User {
    private Long id;
    private String name;
    private String email;

    // 为 final 或 @NonNull 字段生成的构造方法 (此处无)
    public User() { }

    // 所有 getter 和 setter 方法
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    // toString 方法
    @Override public String toString() {
        return "User(id=" + this.id + ", name=" + this.name + ", email=" + this.email + ")";
    }

    // equals 和 hashCode 方法
    @Override public boolean equals(Object o) { /* ... */ }
    @Override public int hashCode() { /* ... */ }
}
```



#### 注意事项：与 `@Builder` 一起使用的问题

`@Data` 和 `@Builder` 都是非常常用的注解，但直接一起使用可能会遇到编译错误或问题。这是因为 `@Data` 会生成一个 `@RequiredArgsConstructor`（全参构造器），而 `@Builder` 在构造对象时也需要一个全参构造器，两者可能产生冲突。

**解决方案很简单：** 在使用 `@Data` 和 `@Builder` 时，**主动加上 `@NoArgsConstructor` 和 `@AllArgsConstructor` 这两个注解**，就能解决冲突，让两者和平共处。

```java
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserDTO {
    private String name;
    private Integer age;
}
```



## JDBC

JDBC：(Java DataBase Connectivity)，就是使用 Java 语言操作关系型数据库的一套 API

![image-20260803162323391](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803162323391.png)

本质：

- sun 公司官方定义的一套操作所有关系型数据库的规范，即接口
- 各个数据库厂商去实现这套接口，提供数据库驱动 jar 包
- 我们可以使用这套接口（JDBC）编程，真正执行的代码是驱动 jar 包中的实现类



### 基本语法

```java
package com.guang;

import org.junit.jupiter.api.Test;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

public class JdbcTest {
    @Test
    public void testJdbc() throws Exception{
        // 1. 注册驱动
        Class.forName("com.mysql.cj.jdbc.Driver");
        // 2. 获取数据库连接
        String url = "jdbc:mysql://localhost:3306/itcast?serverTimezone=UTC";
        String user = "root";
        String password = "ytlh202407";
        Connection connection = DriverManager.getConnection(url, user, password);
        // 3. 获取sql语句执行对象
        Statement statement = connection.createStatement();
        // 4. 执行sql语句
        String sql = "insert into account values(5,'睦子米', 123456)";
        statement.executeUpdate(sql);
        // 5. 关闭连接
        statement.close();
        connection.close();
    }
}
```

### 预编译SQL - preparedstatement

优势一：

可以防止SQL注入，更安全

优势二：

性能更高

![image-20260803190008259](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803190008259.png)

### 结果集对象 - ResultSet

ResultSet rs = statement.executeQuery ()

 next ()：将光标从当前位置向前移动一行，并判断当前行是否为有效行，返回值为 boolean

- true：有效行，当前行有数据
- false：无效行，当前行没有数据

 getXxx (...)：获取数据，可以根据列的编号获取，也可以根据列名获取（推荐）