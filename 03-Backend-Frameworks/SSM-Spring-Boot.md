# SSM + Spring boot

## Spring

### 介绍

Spring是一个IOC(DI)和AOP框架 

Spring有很多优良特性  ：

​		**非侵入式**：基于Spring开发的应用中的对象可以不依赖于Spring的API  

​		**依赖注入**：DI（Dependency Injection）是反转控制（IOC）最经典的实现  

​		**面向切面编程**：Aspect Oriented Programming - AOP  

​		**容器**：Spring是一个容器，包含并管理应用对象的生命周期  

​		**组件化**：Spring通过将众多简单的组件配置组合成一个复杂应用

​		**一站式**：Spring提供了一系列框架，解决了应用开发中的众多问题



### Ioc 和 DI

- IoC：Inversion of Control（控制反转）
  - 控制：资源的控制权（资源的创建、获取、销毁等）
  - 反转：和传统的方式不一样了
- DI：Dependency Injection（依赖注入）
  - 依赖：组件的依赖关系，如 NewsController 依赖 NewsServices
  - 注入：通过 setter 方法、构造器、等方式自动的注入（赋值）



### 容器 - 注入

#### @Bean

##### 添加组件

```java
package com.guang.spring.ioc;

import com.guang.spring.ioc.bean.Person;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.context.annotation.Bean;

/*
 * 这个是主入口类，称为主程序类
 */
@SpringBootApplication
public class Spring01IocApplication {
    public static void main(String[] args) {
        // 1. 跑起一个Spring的应用: ApplicationContext
        ConfigurableApplicationContext ioc = SpringApplication.run(Spring01IocApplication.class, args);
        System.out.println("ioc = " + ioc);

        // 2. 获取到容器中所有组件的名字:组件中装了哪些组件
        String[] names = ioc.getBeanDefinitionNames();
        for (String name : names) {
            System.out.println("name = " + name);
        }
    }

    // 3. 给容器中注册一个自己的组件，容器中的每个组件都有自己的名字，方法名就是组件的名字
    @Bean
    public Person person() {
        Person person = new Person();
        person.setName("");
        person.setAge(0);
        person.setGender("");
        return person;
    }

}
```

运行结果

```

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.1.0)

2026-07-27T12:33:18.944+08:00  INFO 21300 --- [spring-01-ioc] [           main] c.g.spring.ioc.Spring01IocApplication    : Starting Spring01IocApplication using Java 17.0.12 with PID 21300 (D:\Projects\LearningExamples\ssm-par\spring-01-ioc\target\classes started by 19372 in D:\Projects\LearningExamples\ssm-par)
2026-07-27T12:33:18.946+08:00  INFO 21300 --- [spring-01-ioc] [           main] c.g.spring.ioc.Spring01IocApplication    : No active profile set, falling back to 1 default profile: "default"
2026-07-27T12:33:19.257+08:00  INFO 21300 --- [spring-01-ioc] [           main] c.g.spring.ioc.Spring01IocApplication    : Started Spring01IocApplication in 0.618 seconds (process running for 1.054)
ioc = org.springframework.context.annotation.AnnotationConfigApplicationContext@3e821657, started on Mon Jul 27 12:33:18 CST 2026
name = org.springframework.context.annotation.internalConfigurationAnnotationProcessor
name = org.springframework.context.annotation.internalAutowiredAnnotationProcessor
name = org.springframework.context.annotation.internalCommonAnnotationProcessor
name = org.springframework.context.event.internalEventListenerProcessor
name = org.springframework.context.event.internalEventListenerFactory
name = spring01IocApplication
name = org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory

name = person <--- @Bean注入成功

name = org.springframework.boot.autoconfigure.AutoConfigurationPackages
name = org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration
name = propertySourcesPlaceholderConfigurer
name = org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration
name = mbeanExporter
name = objectNamingStrategy
...
```



##### 获取组件

```java
// 4.1 按照组件名字获取对象
Person zhangsan = (Person) ioc.getBean("zhangsan");
System.out.println("对象：" + zhangsan);
// 对象：Person(name=张三, age=0, gender=男)

// 4.2 按照类型获取对象
Person bean = ioc.getBean(Person.class);
System.out.println("bean = " + bean);
// bean = Person(name=张三, age=0, gender=男)

// 4.3 按照组件类型获取这种类型的所有对象
Map<String, Person> type = ioc.getBeansOfType(Person.class);
System.out.println("type = " + type);
// type = {zhangsan=Person(name=张三, age=0, gender=男), lisi=Person(name=李四, age=0, gender=男)}

// 4.4 按照类型+名字
Person zhangsan = ioc.getBean("zhangsan", Person.class);
```

**小结**

从容器中获取组件：

1. 组件不存在，抛异常：NoSuchBeanDefinitionException

2. 组件不唯一，

   按照类型只要一个，抛异常：NoUniqueBeanDefinitionException,

   按照名字只要一个，精确获取到指定对象

   多个，返回所有组件的List集合

3. 组件唯一存在，正确返回



##### 组件特性

创建时机：容器启动过程中就会创建组件对象

单实例特性：所有组件默认是单例的，每次获取直接从容器中拿，容器提前会创建组件



#### @Configuration

组件：框架的底层配置

配置文件：指定配置

配置类：分类管理组件的配置，配置类也是容器的一种组件

```java
package com.guang.spring.ioc.config;

import com.guang.spring.ioc.bean.Person;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration  // 告诉Spring容器这是一个配置类
public class PersonConfig {
    @Bean("zhangsan")
    public Person person() {
        Person person = new Person();
        person.setName("张三");
        person.setAge(0);
        person.setGender("男");
        return person;
    }

    @Bean
    public Person lisi() {
        Person person = new Person();
        person.setName("李四");
        person.setAge(0);
        person.setGender("男");
        return person;
    }
}
```



#### MVC分层注解

Spring为我们提供了快速的MVC分层注解：

1. @Controller 控制器
2. @Service 服务层
3. @Repository 持久层
4. @Component 组件

注意：分层注解能起作用的前提是，这些组件必须在主程序所在的包及其子包结构下



@ComponentScan(basePackages = "com.guang....")

组件批量扫描：只扫描利用Spring相关注解注册到容器中的组件

建议平常不使用，编程习惯规范在ioc根目录下创建更好



@Import(类名.class)

将第三方的类（如Maven）注册到容器中

一般在config包中创建一个AppConfig.java导入第三方类



#### @Scope 

用于调整组件的作用域：

1、@Scope ("prototype")：非单实例：

​		容器启动的时候不会创建非单实例组件的对象，什么时候获取，什么时候创建

2、@Scope ("singleton")：单实例： 默认值

​		容器启动的时候会创建单实例组件的对象，容器启动完成之前就会创建好

3、@Scope ("request")：同一个请求单实例

4、@Scope ("session")：同一次会话单实例

后面两个平常很少用到



#### @Lazy

懒加载，一般配合默认单实例的组件一起使用，容器启动的时候不会创建**懒加载**组件的对象，什么时候获取，什么时候创建



#### FactoryBean

如果制造某些对象比较复杂，可以使用工厂模式创建

```java
package com.guang.spring.ioc.factory;

import com.guang.spring.ioc.bean.Car;
import org.jspecify.annotations.Nullable;
import org.springframework.beans.factory.FactoryBean;
import org.springframework.stereotype.Component;

@Component
public class BYDFactory implements FactoryBean<Car> {

    /**
     * 调用此方法给容器制造对象
     * @return
     * @throws Exception
     */
    @Override
    public @Nullable Car getObject() throws Exception {
        Car car = new Car();
        return car;
    }

    /**
     * 说明造的东西的类型
     * @return
     */
    @Override
    public @Nullable Class<?> getObjectType() {
        return Car.class;
    }

    /**
     * 是单例吗？
     * @return
     */
    @Override
    public boolean isSingleton() {
        return true;
    }
}
```

