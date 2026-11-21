# Android开发环境

## Gradle

### 介绍

**Gradle 是 Android Studio 项目里的 “自动打包工” + “库管家”**

**它主要干两件大事：**

1. **自动打包成 App：**

- 把你写的代码（Java/Kotlin）、图片、布局文件等 “原材料”。
- 按照你设定的规则（在 `build.gradle` 文件里写的）。
- 自动**编译、处理、组合、签名**，最终生成能在手机上安装运行的 `APK` 或 `AAB` 安装包文件。

2. **自动管库（依赖管理）：**

- 当你的项目需要用别人的代码库（比如网络请求、图片加载库）时。
- 你只需要在 build.gradle 里写一行，告诉它库的名字和版本（例如：implementation 'com.squareup.retrofit2:retrofit:2.9.0'）。
- Gradle 就会**自动去网上下载**这个库，**并把它放进你的项目里**，不用你手动找、手动拷。

**简单总结：**

- **没有 Gradle：**你得自己一步步手动编译、处理资源、找库、拷库、签名打包… 非常麻烦易错。
- **有了 Gradle：**你点一下 “运行” 按钮，它就自动把上面所有步骤搞定，把 App 装到手机或生成安装包。它还帮你轻松管理项目中用到的各种第三方库。

**所以，Gradle 就是 Android 开发中负责 “自动化构建” 和 “依赖管理” 的核心工具**

 那个 build.gradle 文件就是指挥它工作的 “任务清单”



### 镜像源

**在 gradle-wrapper.properties 里面修改**

国内常用的 gradle 镜像地址:

```
//原始地址
distributionUrl=https\://services.gradle.org/distributions/gradle-8.0-bin.zip

//腾讯云镜像
distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-8.10.2-all.zip

//腾讯云镜像手动下载
https://mirrors.cloud.tencent.com/gradle/gradle-7.5-bin.zip
https://mirrors.cloud.tencent.com/gradle/gradle-8.10.2-all.zip

//阿里云镜像
distributionUrl=https\://mirrors.aliyun.com/macports/distfiles/gradle/gradle-6.9.1-all.zip
https://mirrors.aliyun.com/macports/distfiles/gradle/gradle-8.10.2-bin.zip

//华为云镜像
https://repo.huaweicloud.com/gradle/gradle-8.0-bin.zip
https://repo.huaweicloud.com/gradle/gradle-7.6.3-all.zip
```





## Maven

**在 settings.gradle.kts 里面修改镜像源**



## MainActivity的介绍说明

```kotlin
// 包名
package com.guang.android_demo

// 导入需要用到的组件包，组件/颜色/尺寸
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import com.guang.android_demo.ui.theme.Android_demoTheme

// 定义一个类，类继承自ComponentActivity
class MainActivity : ComponentActivity() {
    // 重写并调用了父类的onCreate方法
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 安全间距
        enableEdgeToEdge()

        // 设置页面的内容，写ComposeUI
        setContent {
            Android_demoTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    Greeting(
                        name = "Android",
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

// 如果一个方法是用@Composable修饰的，那么这个方法中就是用来放ComposeUI结构的
@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    // ComposeUI的文本组件
    Text(
        text = "Hello $name!",
        modifier = modifier
    )
}

@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    Android_demoTheme {
        Greeting("Android")
    }
}
```

------







# Kotlin基本语法

## 变量

Kotlin 用两个关键字声明变量：

```kotlin
fun main(){
    // val = 只读变量（赋值后不可修改），相当于 Java 的 final
    val name = "张三"
    // name = "李四" // ❌ 编译报错，val 不可重新赋值

    // var = 可变变量（可以重新赋值）
    var age = 25
    age = 26 // ✅ 正确
}
```

💡 记忆口诀：val = value（值不变），var = variable（可变）。优先用 val，需要修改时才用 var。





## 打印输出

```kotlin
package com.guang.android_demo.kotlin_base

fun main() {
    log()
}

fun log() {
    // 1. 打印输出
    print("hello world")
    print("hello android")

    // 2. 换行打印输出
    println("------------")
    println("hello xxx")
    println("hello xxx")
}
```





## 数据类型

### 基本类型

Kotlin 不区分基本类型和包装类，全部是对象：

```kotlin
val i: Int = 42        // 整数
val l: Long = 42L      // 长整型
val d: Double = 3.14   // 双精度浮点
val f: Float = 3.14f   // 单精度浮点
val b: Boolean = true  // 布尔
val c: Char = 'A'      // 字符
val s: String = "Hello"// 字符串
```

------

### 类型推断

Kotlin 可以自动推断类型，大多数情况不需要手动声明：

```kotlin
val count = 10         // 自动推断为 Int
val price = 9.9        // 自动推断为 Double
val message = "你好"    // 自动推断为 String
val isLoggedIn = false  // 自动推断为 Boolean
```

------

### 类型转换

```kotlin
val str = "123"
val num = str.toInt()  // String → Int = 123

val num2 = 42
val str2 = num2.toString() // Int → String = "42"
```





## 函数

### 基本语法

```kotlin
// fun 函数名(参数名: 参数类型): 返回类型 { 函数体 }
fun add(a: Int, b: Int): Int {
    return a + b
}

// 调用
val result = add(3, 5) // result = 8
```

------

### 表达式函数

函数体只有一行时，可以简化：

```kotlin
// 完整写法
fun add(a: Int, b: Int): Int {
    return a + b
}

// 简化写法（= 替代 return 和花括号）
fun add(a: Int, b: Int): Int = a + b

// 进一步简化（返回类型也可推断）
fun add(a: Int, b: Int) = a + b
```

💡 项目中的例子： `fun isLoggedIn(): Boolean = _currentUser.value.token.isNotEmpty()` 就是表达式函数。

------

### 默认参数

```kotlin
fun greet(name: String, greeting: String = "你好") {
    println("$greeting, $name!")
}

greet("张三")          // 你好，张三!
greet("李四", "Hello") // Hello，李四!
```

------

### 命名参数

当参数较多时，用命名参数提高可读性：

```kotlin
fun createUser(name: String, age: Int, city: String) {
    println("姓名: $name, 年龄: $age, 城市: $city")
}

// 参数太多时，用命名参数提高可读性
createUser(
    name = "王五",
    age = 30,
    city = "北京"
)
```





## 字符串模板

Kotlin 字符串支持用 $ 嵌入变量和表达式：

```kotlin
val name = "张三"
val age = 25

// 1. 嵌入变量: $变量名
val s1 = "我叫$name, 今年$age 岁"
// 输出: 我叫张三, 今年25岁

// 2. 嵌入表达式: ${表达式}
val s2 = "明年${age + 1}岁"
// 输出: 明年26岁

// 3. 多行字符串(三个引号)
val s3 = """
    姓名: $name
    年龄: $age
""".trimIndent()
```

项目中的例子:

- `"Bearer $token"` → 拼接 Authorization 请求头
- `"已连续打卡" + "$clockInCount 天"` → 打卡天数显示
- `"最难: ${it.stem} (浏览${it.views})"` → 题目信息拼接





## 控制流

### if 表达式

Kotlin 的 if 是表达式，有返回值：

```kotlin
val a = 10
val b = 20

// if 作为表达式
val max = if (a > b) a else b // max = 20
```

------

### when 表达式（类似 switch）

```kotlin
val day = 3
val dayName = when (day) {
    1 -> "周一"
    2 -> "周二"
    3 -> "周三"
    4 -> "周四"
    5 -> "周五"
    else -> "周末"
}
// dayName = "周三"

// 条件分支
val score = 85
val grade = when {
    score >= 90 -> "A"
    score >= 80 -> "B"
    score >= 70 -> "C"
    else -> "D"
}
// grade = "B"
```

💡 项目中的例子：面试通难度标签组件 HcTag：

```kotlin
val tagInfo = when (difficulty) {
    1, 2 -> "简单" to AppColors.Green
    3, 4 -> "一般" to AppColors.Blue
    5 -> "困难" to AppColors.MainColor
    else -> "" to Color.Gray
}
```

to 是创建键值对的语法，这里用来同时返回文字和颜色两个值

------

### for 循环

```kotlin
// 遍历数字范围
for (i in 1..5) {   // 1, 2, 3, 4, 5（包含两端）
    println(i)
}

// 步长
for (i in 1..10 step 2) {  // 1, 3, 5, 7, 9
    println(i)
}

// 倒序
for (i in 5 downTo 1) {    // 5, 4, 3, 2, 1
    println(i)
}

// 遍历集合
val questions = listOf("Activity", "Handler", "Binder")
for (q in questions) {
    println(q)
}

// 带索引遍历
for ((index, q) in questions.withIndex()) {
    println("$index: $q")  // 0: Activity, 1: Handler, 2: Binder
}
```

------

### while循环

```kotlin
var page = 1
val totalPages = 3

while (page <= totalPages) {
    println("加载第$page页")
    page++
}
// 输出：加载第1页，加载第2页，加载第3页
```

💡 项目中的例子：面试通轮播图自动滚动用 `while (true)` 实现无限循环（第 3 讲协程详细讲）：

```kotlin
while (true) {
    delay(3000)
    pagerState.animateScrollToPage(pagerState.currentPage + 1)
}
```





## 集合

###  List 列表

```kotlin
// 只读列表（不可增删元素）
val types = listOf("Android", "Java", "Kotlin")
println(types[0])        // Android
println(types.size)      // 3

// 可变列表
val mutableTypes = mutableListOf("Android", "Java")
mutableTypes.add("Kotlin")        // 添加
mutableTypes.remove("Java")       // 删除
mutableTypes[0] = "Android进阶"    // 修改
```

------

### Map映射

```kotlin
// 1. 只读Map
val scores = mapOf("Jack" to 90, "Tom" to 100, true to 80)
println(scores.keys)
println(scores.values)
println(scores["Tom"])

// 2. 可变Map
val mutableScores = mutableMapOf("James" to 5)
mutableScores["ZhangSan"] = 100
println(mutableScores)
```

------

### 集合操作符

```kotlin
data class QuestionItem(
    val id: String,
    val stem: String,        // 题目标题
    val difficulty: Int,     // 难度 1-5
    val views: Int,          // 浏览量
    val likeCount: Int       // 点赞数
)


fun main() {
    val questions = listOf(
        QuestionItem(id = "1", stem = "Activity生命周期", difficulty = 1, views = 100, likeCount = 20),
        QuestionItem(id = "2", stem = "Handler原理", difficulty = 3, views = 500, likeCount = 80),
        QuestionItem(id = "3", stem = "Compose状态管理", difficulty = 2, views = 300, likeCount = 50),
        QuestionItem(id = "4", stem = "Binder机制", difficulty = 5, views = 800, likeCount = 150)
    )


    // 1. filter 过滤
    // val easy = questions.filter({ item -> item.difficulty <= 2 })
    // 改进
    // val easy = questions.filter{ item -> item.difficulty <= 2 }
    // 进一步改进
    val easy = questions.filter { it.difficulty <= 2 }
    println(easy)
    // [Activity生命周期, Compose状态管理]

    // 2. map: 把每个元素转换成新值
    val titles = questions.map { it.stem }
    // ["Activity生命周期", "Handler原理", "Compose状态管理", "Binder机制"]

    // 3. sortedBy: 升序排序
    val byViews = questions.sortedBy { it.views }
    // 按浏览量升序: 100, 300, 500, 800

    // 4. sortedByDescending: 降序排序
    val byViewsDesc = questions.sortedByDescending { it.views }
    // 按浏览量降序: 800, 500, 300, 100

    // 5. forEach: 遍历每个元素
    questions.forEach { q ->
        println("${q.stem} - 浏览${q.views}")
    }

    // 6. find: 查找第一个匹配的元素（可能为空）
    val found = questions.find { it.id == "3" }
    // QuestionItem("3", "Compose状态管理", ...)

    // 7. firstOrNull: 取第一个元素，没有则返回 null
    val hardest = questions.sortedByDescending { it.difficulty }.firstOrNull()

    // 8. any / all / none: 判断
    val hasHard = questions.any { it.difficulty >= 5 }    // true（有困难题）
    val allEasy = questions.all { it.difficulty <= 2 }    // false（不全是简单题）
    val noneImpossible = questions.none { it.difficulty > 5 } // true（没有超过5的）

    // 9. count: 计数
    val hardCount = questions.count { it.difficulty >= 3 } // 2

    // 10. groupBy: 分组
    val byDifficulty = questions.groupBy { it.difficulty }
    // {1=[...], 2=[...], 3=[...], 5=[...]}
    
    // 11. 链式调用  a.b.c.d
    // 取出难度 >= 3, 浏览量降序, 取出第一个的stem
    val result = questions
        .filter { it.difficulty >= 3 }
        .maxByOrNull { it.views }
        ?.stem

    println(result)

}
```





## 类与对象

### 简单类

```kotlin
class Person {
    var name: String = ""
    var age: Int = 1

    fun intro(){
        println("姓名: $name, 年龄: $age")
    }
}
```

------

### 主构造函数

```kotlin
// 1. 显式主构造函数
class Person2 constructor(var name: String, var age: Int) {
    fun intro() {
        println("姓名: $name, 年龄: $age")
    }
}

// 2. 隐式主构造函数(常用写法)
class Person3(var name: String, var age: Int) {
    fun intro() {
        println("姓名: $name, 年龄: $age")
    }
}
```

------

### 次构造函数 (了解) 

在 Kotlin 中，次构造函数（Secondary Constructors）用于提供额外的对象创建方式，通常用于支持不同的参数组合或特殊初始化场景。

语法:

```kotlin
class ClassName {
    // 次构造函数声明
    constructor(参数列表) : this(委托参数) {
        // 构造函数体
    }
}
```

- 无主构造函数

```kotlin
fun main() {
    val p3 = Person3("lisi", 18)
    p3.intro()
}

/**
 * 次构造函数
 */
class Person3 {

    var name: String = ""
    var age: Int = 0

    constructor(name: String, age: Int) {
        this.name = name
        this.age = age
    }

    fun intro(){
        println("姓名: $name, 年龄: $age")
    }
}
```

- 若类有主构造函数，所有次构造函数必须直接或间接委托给主构造（使用 `this()`）

```kotlin
package com.itcast.kotlin_two.kotlin
fun main() {
    var p4 = Person4("张三丰", 100)
    p4.intro()
}

class Person4(val name: String) {
    var age: Int = 0
    // 次构造函数委托给主构造
    constructor(name: String, age: Int) : this(name) {
        this.age = age // 额外初始化
    }

    fun intro(){
        println("姓名: $name, 年龄: $age")
    }
}
```

- 可以有多个次构造函数

```kotlin
/**
 * 多个次构造函数
 */
class Person4(val name: String) {
    var age: Int = 0
    var score: Int = 0

    // 次构造函数1
    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }

    // 次构造函数2
    constructor(name: String, age: Int, score: Int) : this(name, age) {
        this.score = score
    }

    fun intro() {
        println("我的名字叫: $name ,我的年龄是: $age, 成绩是: $score ")
    }
}
```

------

### 主构造函数和次构造函数配合使用

| 特性       | 主构造函数                        | 次构造函数                       |
| ---------- | --------------------------------- | -------------------------------- |
| 初始化逻辑 | 通过 `init` 代码块执行            | 直接在构造函数体内执行           |
| 属性声明   | 可直接声明类属性（`val` / `var`） | 不能声明属性，仅可初始化现有属性 |

初始化顺序：主构造 → `init` 块 → 次构造体

```kotlin
fun main() {
    // 1. 通过主构造函数产生对象
    val car = Vehicle(type = "自行车")
    car.intro()

    // 2. 通过次构造函数产生对象
    val car2 = Vehicle(type = "自行车", wheels = 10)
    car2.intro()
}

class Vehicle(var type: String) {
    var wheels: Int = 0

    init {
        wheels = when (type) {
            "小轿车" -> 4
            "大货车" -> 8
            "自行车" -> 2
            else -> 0
        }
    }

    // 次构造函数
    constructor(type: String, wheels: Int) : this(type) {
        this.wheels = wheels
    }

    fun intro() {
        println("车辆类型: $type, 轮胎数量: $wheels 个")
    }
}
```

------

### 类的继承

Kotlin 默认所有类都是 final 的（不可继承），必须使用 open 修饰符使类可继承，方法也必须标记为 open 才能被重写。

子类重写方法必须使用 override 修饰符，子类必须调用父类的主构造函数，如果父类没有主构造，子类必须显式调用父类的次构造。

```kotlin
fun main() {
    // 1. 产生动物
    // val animal = Animal("某动物")
    // animal.makeSound()

    // 2. 产生狗
    val dog = Dog(name = "旺财")
    dog.makeSound()

    // 3. 产生猫
    val cat = Cat(name = "笑眯眯")
    dog.makeSound()
}


/**
 * 动物类
 */
open class Animal(var name: String) {
    open fun makeSound() {
        println("$name 正在发出声音")
    }
}

/**
 * 狗类 继承动物，产生狗对象
 */
class Dog(name: String) : Animal(name) {

    // 重写父类的方法
    override fun makeSound() {
        // 调用父类的方法
        super.makeSound()
        println("$name 正在汪汪汪大叫")
    }
}
/**
 * 猫类 继承动物，产生猫对象
 */
class Cat(name: String) : Animal(name) {

    // 重写父类的方法
    override fun makeSound() {
        // 调用父类的方法
        super.makeSound()
        println("$name 正在喵喵喵")
    }
}
```

------

### 接口 Interface

Kotlin 中的接口和 Java 类似:

- 接口只负责声明一个类必须拥有哪些能力（方法）或属性
- 不负责实现这些能力的具体细节

一个类可以同时实现多个接口，从而拥有多种不同的能力组合。

```kotlin
fun main() {
    val man = Man(name = "张三", age = 18, hobby = "蹦迪")
    man.intro()
    man.work(job = "学生")
    man.eat()
}

interface IPerson {
    // 1. 抽象属性
    val name: String
    val age: Int

    // 2. 抽象方法
    fun intro()
    fun work(job: String)

    // 3. 默认实现（非正常情况）
    fun eat() {
        println("吃吃吃")
    }
}

interface IOther {
    val hobby: String
    fun test()
}

/**
 * 类继承并实现了这个接口
 */
class Man(override val name: String, override val age: Int, override val hobby: String) : IPerson, IOther {
    override fun intro() {
        println("我叫：$name，今年${age}岁")
    }

    override fun work(job: String) {
        println("我的工作是：$job")
    }
}
```

------

### data class 数据类（重点）

在 Android 开发中，数据类是最常用的 Kotlin 特性之一，专门用于存储和传输数据，能自动生成常用方法，极大减少样板代码。

比如：订单类: Order 用户类: User 我们只需要在类的最前方加上一个 data，那么该类就是一个数据类

> 自动生成： equals () /hashCode () /toString () /copy () /componentN () 等方法

```kotlin
data class Student(
    val id: Int,    // 学号（不可变）
    var name: String, // 姓名 （可变）
    val className: String, // 班级（不可变）
    var score: Int = 60 // 成绩，（可变，有默认值）
)

fun main() {
    val stu1 = Student(id = 1, name = "张三", className = "一年级二班", score = 88)
    val stu2 = Student(id = 2, name = "李四", className = "一年级二班", score = 99)
    val stu3 = Student(id = 2, name = "李四", className = "一年级二班", score = 99)
    // 1. 内部自动实现了toString方法
    // println(stu1)
    // println(stu2)

    // 2. 自动实现了equals 比的是内容
    // println(stu1 == stu2)
    // println(stu2 == stu3)

    // 3. copy
    val stu4 = stu1.copy(id = 4, name = "王文玉")
    // println(stu4)
    // println(stu1 == stu4) // false

    // 4. 解构
    val (id, name, className, score) = stu2
    // println("学号: $id, 姓名: $name, 班级: $className, 成绩: $score")

    // 5. hashCode
    println(stu1.hashCode())
    println(stu2.hashCode())
    println(stu3.hashCode())
}
```

------

### object 单例（重点）

Kotlin 用 object 关键字直接声明单例，整个 App 共享一个实例：

```kotlin
// 面试通项目中的 HttpClient 就是 object 单例
object HttpClient {
    var token: String = ""

    fun isLoggedIn(): Boolean = token.isNotEmpty()
}

// 使用（不需要创建实例，直接调用）
HttpClient.token = "abc123"
HttpClient.isLoggedIn() // true
```

> 💡 项目例子：
>
> - HttpClient、AuthManager 都是 object 单例。
> - 为什么用单例？因为网络客户端和登录管理器全局只需要一个实例，用单例确保不会重复创建。

------

### companion object 伴生对象

`companion object` 中的成员类似 Java 的 `static`，可以通过类名直接访问：

```kotlin
class AppConfig {
    companion object {
        const val BASE_URL = "https://api-harmony-teach.itheima.net/hm/"
        const val PAGE_SIZE = 10
    }
}

// 使用
println(AppConfig.BASE_URL)   // 不需要创建实例
println(AppConfig.PAGE_SIZE)
```

> 💡 项目中的例子：面试通 `Routes` 对象定义所有路由常量，`HttpClient` 中的 `BASE_URL` 也是常量

------

### enum 枚举

枚举用于定义有限的取值集合：

```kotlin
// 面试通项目中的真实排序枚举
enum class SortType(val value: Int) {
    Default(0),
    DifficultyLow(10),
    DifficultyHigh(11),
    ViewLow(20),
    ViewHigh(21),
    Commend(30)
}

// 使用
val sort = SortType.ViewHigh
println(sort.value)      // 21
println(sort.name)       // "ViewHigh"

// when 配合枚举（不需要 else，编译器会检查所有分支）
when (sort) {
    SortType.Default -> println("默认排序")
    SortType.ViewLow, SortType.ViewHigh -> println("按浏览量排序")
    SortType.DifficultyLow, SortType.DifficultyHigh -> println("按难度排序")
    SortType.Commend -> println("推荐排序")
}
```

> 💡 项目中的例子：
>
> - 面试通筛选弹窗中的排序选项就是 `SortType` 枚举，`value` 字段传给 API 接口作为排序参数。





## 空安全

### 为什么需要空安全

Java 中最常见的崩溃是 `NullPointerException`（NPE）——访问 `null` 对象的属性或方法时崩溃

Kotlin 在编译期就帮你避免这个问题

```java
// Java 中的隐患（编译通过，运行崩溃）
String name = null;
int len = name.length();  // 💥 NullPointerException
```

```kotlin
// Kotlin 中编译就报错
var name: String = "张三"
// name = null  // ❌ 编译报错，String 类型不允许 null
```

------

### 可空类型与非空类型

Kotlin 类型系统区分可空和非空，**默认不可为 null**：

```kotlin
// 非空类型 - 不能赋值 null
var name: String = "张三"
// name = null  // ❌ 编译报错

// 可空类型 - 加 ? 表示可以为 null
var nickname: String? = "小三"
nickname = null  // ✅ 正确
```

> 💡 **项目中的例子**：
>
> - 面试通 `User` 中 `clockinNumbers: Int? = null` 可空（API 返回的 JSON 可能没有这个字段）
> - 但 `username: String = ""` 非空（一定有值）

------

### 空安全操作符

```kotlin
val name: String? = null

// 1. ?. 安全调用 - 为 null 时不执行，返回 null
val length = name?.length    // null（不会崩溃）
// 对比 Java: name.length → NullPointerException 💥

// 2. ?: Elvis 操作符 - 为 null 时返回默认值
val len = name?.length ?: 0  // 0
val displayName = name ?: "匿名"  // "匿名"

// 3. !! 非空断言 - 确定不为 null 时用，为 null 会崩溃
// val forced = name!!  // 💥 NullPointerException（不推荐使用）

// 4. ?.let { } 安全处理非空值
name?.let {
    // 这里的 it 是非空的 String
    println("名字长度: ${it.length}")
}
// 如果 name 为 null，let 块不执行
```

**操作符速查**：

| 操作符 | 名称     | 作用                 | 示例             |
| ------ | -------- | -------------------- | ---------------- |
| `?`    | 可空标记 | 允许为 null          | `String?`        |
| `?.`   | 安全调用 | 为 null 则跳过       | `name?.length`   |
| `?:`   | Elvis    | 为 null 则返回默认值 | `name ?: "默认"` |
| `!!`   | 非空断言 | 强制非空（危险）     | `name!!`         |

------

### 链式安全调用

```kotlin
// 任意一环为 null 就返回 null
val user: User? = getLoginUser()  // 可能返回 null
val username = user?.username      // user 为 null 则 username 也为 null
```

------

### 项目中的实际应用

```kotlin
// 网络返回的 clockinNumbers 可能为 null，用 ?: 给默认值
val clockInDays = user.clockinNumbers ?: 0  // 空则用 0

// 安全处理可空 token
val savedToken: String? = getSavedToken()
savedToken?.let { token ->
    println("token长度: ${token.length}")
    HttpClient.token = token
}

// 可空集合处理
val questionIds: List<String>? = response?.rows?.map { it.id }
val safeIds = questionIds ?: emptyList()

// 异常消息可能为 null
_error.emit(e.message ?: "登录失败")  // e.message 为 null 时用默认提示
```





## 扩展函数

扩展函数让你在**不修改原类**就能添加新方法，这在给系统类添加工具方法时非常有效

### 基本语法

```kotlin
// 给 String 添加扩展函数：判断是否是邮箱
fun String.isEmail(): Boolean {
    return this.contains("@") && this.contains(".")
}

// 使用（就像普通方法一样调用）
val email = "test@example.com"
println(email.isEmail())  // true

val name = "张三"
println(name.isEmail())   // false
```

> 💡 **关键理解**：`this` 指向调用扩展函数的对象（这里是 String 的值）。扩展函数不会修改原类，只是在你的代码中"看起来"像是给 String 增加了方法
>

------

### 给系统类添加扩展

```kotlin
// 给 Int 添加扩展：dp 转 px
fun Int.toPx(): Int = (this * 2.5).toInt()

// 给 String 添加扩展：首字母大写
fun String.capitalizeFirst(): String {
    if (isEmpty()) return this
    return this[0].uppercaseChar() + this.substring(1)
}

// 使用
println(100.toPx())                  // 250
println("hello".capitalizeFirst())   // "Hello"
```

------

### 扩展属性

```kotlin
// 给 String 添加扩展属性
val String.isLong: Boolean
    get() = this.length > 10

// 使用
val text = "这是一个很长的字符串"
println(text.isLong)  // true
```

> 💡 **项目中的例子**：
>
> - 面试通中 `Context.showToast(msg)` 就是给 Context 添加扩展函数，简化 Toast 调用。
> - Compose 的 `.dp`、`.sp` 也是扩展属性——给数字添加单位。





## Lambda 表达式与高阶函数

### 什么是 Lambda

lambda就是一段**可以当作参数传递的代码块**，类似于其他语言的“匿名函数”

```kotlin
// 完整语法：{ 参数列表 -> 函数体 }
val sum = { a: Int, b: Int -> a + b }
println(sum(3, 5))  // 8

// 类型声明
val multiply: (Int, Int) -> Int = { a, b -> a * b }
println(multiply(3, 5))  // 15
```

------

### 高阶函数

接收函数作为参数（或返回函数）的函数叫高阶函数：

```kotlin
// operation 是一个函数类型的参数：(Int, Int) -> Int
fun calculate(a: Int, b: Int, operation: (Int, Int) -> Int): Int {
    return operation(a, b)
}

// 调用时传入 Lambda
val result1 = calculate(10, 5) { a, b -> a + b }   // 15
val result2 = calculate(10, 5) { a, b -> a * b }   // 50
```

------

### it关键字

Lambda只有一个参数时，可以用 `it` 代替参数名：

```kotlin
val fruits = listOf("苹果", "香蕉", "橘子")

// 完整写法
fruits.filter { fruit -> fruit.length == 2 }

// 简化（用 it，it 自动代表每个元素）
fruits.filter { it.length == 2 }
```

> 💡 **项目中的例子**：面试通中大量使用 Lambda：
>
> - `questions.filter { it.difficulty <= 2 }` — 过滤简单题
> - `questions.map { it.stem }` — 提取标题
> - `.clickable { navController.navigate(...) }` — 点击事件（第4讲学）
> - `LazyColumn { items(list) { item -> QuestionRow(item) } }` — 列表渲染（第5讲学）





## 拓展-作用域函数

#### `let` 函数：作用域函数

在 Kotlin 中，`let` 是一个**作用域函数**（scope function），它允许你在一个对象上执行代码块，并提供一种安全处理可空对象的方式。其主要用途包括：空安全处理、对象转换和临时作用域创建。

- **接收对象**：通过 `it` 引用上下文对象
- **返回值**：返回 lambda 表达式的最后一行结果
- **空安全**：常与安全调用符 `?.` 结合使用

基础语法:

```kotlin
val result = object?.let { 
    // 在此代码块中操作对象（通过 it 访问）
    // 最后一行作为返回值
}
```

应用场景：

1. 安全处理可空对象

```kotlin
val name: String? = null

name?.let { 
    println("Name length: ${it.length}") // 仅当 name 非空时执行
    it.uppercase() // 返回值
} // 返回 null（因为 name 为 null）

// 等效的非空检查：
if (name != null) {
    println(name.length)
}
```

2. 对象转换

```kotlin
val number = "123".let {
    it.toIntOrNull() // 将字符串转换为 Int?
} // 返回 Int? 类型值（此处为 123）
```

3. 避免变量名冲突（创建局部作用域）

```kotlin
val title = "外部标题"
val book = Book().apply { this.title = "Kotlin" }

val result = book.title?.let { title ->     // 遮蔽外部的 title
    println("内部 title = $title")          // Kotlin
    title.length
}
println("外部 title = $title")              // 外部标题，未被影响
```

------

#### `with` 函数：对象上下文操作

常用于对象初始化和操作

想象你有一辆汽车 🚗，你需要完成以下操作：

1. 启动引擎
2. 打开空调
3. 播放音乐
4. 设置导航目的地

用传统方式写：

```kotlin
car.startEngine()
car.turnOnAC()
car.playMusic("Jazz")
car.setNavigation("Home")
```

用 `with` 函数写：

```kotlin
with(car) {
    startEngine()
    turnOnAC()
    playMusic("Jazz")
    setNavigation("Home")
}
```

**核心思想**：在 `with` 的代码块内，你可以直接使用对象的所有属性和方法，就像在对象内部操作一样！

------

#### `run` 函数：作用域内计算

常用于对象配置+计算结果、替代构造器

`run` 可以创建一个临时工作区，可以执行多个操作，最后返回一个结果（通常是工作区内的最后一个表达式）。想象你是一个咖啡师 ☕️，需要完成一杯咖啡的制作：

1. 磨咖啡豆
2. 冲泡咖啡
3. 添加牛奶
4. 完成拉花

使用 `run` 函数就像在咖啡工作区操作：

```kotlin
val coffee = run {
    // 在工作区内完成所有步骤
    val beans = grindBeans(20)
    val base = brew(beans)
    val withMilk = addMilk(base)
    val final = latteArt(withMilk)
    final // 返回最终结果
}
```

常见使用场景:

```kotlin
package com.example.demoone.kotlin

fun main() {
    // 1. 简化多步计算
    val area = run {
        val width = 10
        val height = 5
        width * height // 返回面积
    }
    println("矩形面积: $area") // 输出: 矩形面积: 50

    // 2. 临时变量隔离
    val result = run {
        // 这里的临时变量不会影响外部
        val a = 5
        val b = 3
        a * b
    }
    // 外部访问不到 a 和 b
    println("结果: $result") // 输出: 结果: 15

    // 3. 安全转换
    val userInput = "123"
    val number = run {
        // 尝试转换为数字
        val parsed = userInput.toIntOrNull()
        parsed ?: 0 // 如果转换失败返回0
    }
    println("数字: $number") // 输出: 数字: 123

    // 4. 对象初始化
    val person = run {
        val name = "小明"
        val age = 12
        val grade = 5

        // 创建描述字符串
        "$name ($age 岁), $grade 年级"
    }
    println(person) // 输出: 小明 (12岁), 5年级
}
```

记住：`run` 就像一个魔法盒子🧙‍♂️，你把东西放进去，它会把最后一件东西变出来给你！

------

#### `apply` 函数：作用域内计算

`**apply**` 是 Kotlin 中一个超级实用的函数，专门用来**配置对象**。

1. 拿到一个新对象
2. 在它的"身体"里做各种设置
3. 最后自动返回配置好的对象

案例演示:

```kotlin
fun main() {
    println("=== 新手机开箱设置 ===")
    
    // 创建一个手机对象
    class Phone {
        var owner = ""
        var wallpaper = "默认壁纸"
        var ringtone = "默认铃声"
        var apps = mutableListOf<String>()
        
        fun showSettings() {
            println("\n手机设置:")
            println("主人: $owner")
            println("壁纸: $wallpaper")
            println("铃声: $ringtone")
            println("安装的应用: ${apps.joinToString()}")
        }
    }

    // 使用 apply 配置手机
    val myPhone = Phone().apply {
        // 设置主人名字
        owner = "小明"
        // 更换壁纸
        wallpaper = "星空壁纸"
        // 更换铃声
        ringtone = "欢乐颂"
        // 安装应用
        apps.add("微信")
        apps.add("支付宝")
        apps.add("抖音")
        
        // 注意：这里不需要 return，apply 会自动返回配置好的对象
    }
    
    // 显示配置结果
    myPhone.showSettings()
    
    // 再配置一个手机
    val momsPhone = Phone().apply {
        owner = "妈妈"
        wallpaper = "家庭照片"
        ringtone = "经典铃声"
        apps.add("微信")
        apps.add("淘宝")
    }
    
    momsPhone.showSettings()
}
```

直接修改对象：

```kotlin
data class Person(var name: String, var age: Int)
val person = Person("John", 30)
    .apply {
        name = "Alice" // 可以直接对 person 对象进行操作
        age = 25
    }
println("姓名: ${person.name}, 年龄: ${person.age}") // 姓名: Alice, 年龄: 25
```

后边在Android视图中使用：

```kotlin
// 创建一个按钮
val button = Button(context).apply {
    text = "点击我"       // 设置文字
    textSize = 18f       // 设置文字大小
    setOnClickListener { // 设置点击事件
        showMessage("按钮被点击了！")
    }
    background = ColorDrawable(Color.BLUE) // 设置背景
}
```







# 协程基础

## 为什么需要协程

在 Android 中，**网络请求、数据库操作、文件读写**等耗时操作不能在主线程（UI线程）执行，否则界面会卡死。

先用一段可运行的代码来感受这个问题的严重性。在 `MainActivity.onCreate` 中加入：

**第1步：用 Thread.sleep 模拟耗时操作（界面会卡死）**

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 模拟耗时操作 — 界面会卡住2秒
        Thread.sleep(2000)
        println("2秒后终于执行到这里了")

        setContent {
            Text("Hello")
        }
    }
}
```

运行后你会发现界面白屏2秒才显示内容——这就是线程阻塞的问题。

**第2步：用协程的 delay 替代（界面不卡）**

```kotlin
import kotlinx.coroutines.*

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 开启协程
        lifecycleScope.launch {
            delay(6000)  // 挂起2秒，但不阻塞线程
            println("6秒后执行到这里了")
        }

        setContent {
            Text("Hello")
        }
    }
}
```

**解释**：

- `Thread.sleep(2000)` → 阻塞当前线程 → 界面卡死2秒
- `delay(2000)` → 挂起协程，释放线程 → 界面不卡
- `lifecycleScope.launch { }` → 创建一个协程作用域(实际开发慎用)

> 💡 **传统方案的痛点**：回调嵌套形成"回调地狱"，线程切换麻烦。协程用同步的写法实现异步的效果：

```kotlin
// ❌ 传统回调地狱
api.login(username, password, object : Callback {
    override fun onSuccess(user: User) {
        api.getQuestions(user.token, object : Callback {
            override fun onSuccess(data: List<Question>) {
                // 终于拿到数据了...
            }
        })
    }
})

// ✅ 协程写法（同步风格，但不会阻塞主线程）
val user = api.login(username, password)       // 挂起，等结果
val questions = api.getQuestions(user.token)   // 等上一行执行完才执行
```





## 什么是协程

协程是 Kotlin 的**轻量级线程**。用一段可运行代码来理解：

```kotlin
import kotlinx.coroutines.*

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 测试使用
        lifecycleScope.launch {
            // 协程1
            launch {
                delay(1000)
                println("协程1完成")
            }

            // 协程2
            launch {
                delay(500)
                println("协程2完成")
            }

            println("两个协程已启动")
        }

        setContent { Text("Hello") }
    }
}
```

运行后在 Logcat 中看到输出顺序：

> 两个协程已启动    ← 立即输出
>
> 协程2完成        ← 0.5秒后
>
> 协程1完成        ← 1秒后

**解释**：

- `lifecycleScope.launch { }` → 创建协程作用域
- `launch { }` → 在作用域中启动一个新协程
- 两个协程**并发执行**，不是等一个完了再执行另一个
- 协程1先启动但后完成（delay更久），协程2后启动但先完成





## suspend 挂起函数

`suspend` 标记的函数可以**暂停执行**，等结果回来后**恢复执行**

**第1步：定义一个 suspend 函数**

```kotlin
import kotlinx.coroutines.*

// 模拟网络请求（挂起函数）
suspend fun fetchUserName(): String {
    println("aa开始获取用户名...")
    delay(1000)  // 挂起1秒，模拟网络延迟
    println("aa用户名获取完成")
    return "aa张三"
}
```

**第2步：在协程中调用它**

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        println("aa来了")

        lifecycleScope.launch {
            println("aa程序开始")

            // 调用挂起函数（会挂起，但不阻塞线程）
            val name = fetchUserName()
            println("aa拿到结果: $name")

            println("aa程序结束")
        }

        println("aa继续")

        setContent { Text("Hello") }
    }
}
```

输出顺序：

> aa来了
> aa程序开始
> aa开始获取用户名...
> aa继续
> aa用户名获取完成  → 1s后
> aa拿到结果: aa张三
> aa程序结束

**解释**：

- `suspend fun` → 标记为挂起函数，可以在协程中暂停和恢复
- `delay(1000)` → 挂起1秒，这段时间线程可以做其他事
- 调用 `fetchUserName()` 时协程挂起，等它返回后才继续往下执行

> 💡 **重要规则**：`suspend` 函数**只能在协程中或其他 suspend 函数中调用**。在普通函数中直接调用会报错。
>
> 💡 **项目中的例子**：面试通 API 接口就是 `suspend` 函数：
>
> Retrofit 内部实现了挂起机制——调用 `login()` 时协程挂起，等服务器响应后自动恢复。第8讲详细讲

```kotlin
interface ApiService {
    @POST("login")
    suspend fun login(@Body params: LoginParams): ApiResponse<User>
}
```





## launch vs async

启动协程有两种方式，用途不同：

**第1步：用 launch（不等待结果，最常用）**

```kotlin
lifecycleScope.launch {
    // launch：启动协程，继续往下执行
    launch {
        delay(1000)
        println("launch里的任务完成了")
    }

    println("launch已启动，这行立即执行")
}
```

输出：

> launch已启动，这行立即执行    ← 立即
> launch里的任务完成了         ← 1秒后

**第2步：用 async（需要拿到返回结果时用）**

```kotlin
lifecycleScope.launch {
    // async：启动协程并返回结果
    val deferred = async {
        delay(1000)
        "异步结果"
    }

    println("async已启动，等待结果...")

    // await() 挂起等待结果
    val result = deferred.await()
    println("拿到结果: $result")
}
```

输出：

> async已启动，等待结果...
> 拿到结果: 异步结果     ← 1秒后

| 方式     | 用途                   | 项目场景                       |
| -------- | ---------------------- | ------------------------------ |
| `launch` | 启动协程，不等待返回值 | 网络请求、更新UI（**最常用**） |
| `async`  | 需要拿到返回值时用     | 多个请求并发，等所有结果       |

> 💡 **注意**：不要使用 `GlobalScope`（已废弃），它在整个应用生命周期存活，容易造成内存泄漏。练习时用 `runBlocking`，正式项目用 `viewModelScope`





## 协程的并发执行

多个协程可以并发执行，用 `coroutineScope` 等待所有子协程完成：

```kotlin
suspend fun loadAllData() = coroutineScope {
    // 任务1：耗时1秒
    launch {
        delay(1000)
        println("任务1完成")
    }

    // 任务2：耗时0.5秒
    launch {
        delay(500)
        println("任务2完成")
    }

    // 任务3：用async拿到结果
    val result = async {
        delay(800)
        "任务3结果"
    }.await()
    println("任务3: $result")
}
```

在 onCreate 中运行：

```kotlin
lifecycleScope.launch {
    println("开始加载...")
    loadAllData()
    println("所有任务完成")
}
```

输出：

> 开始加载...
> 任务2完成          ← 0.5秒
> 任务3: 任务3结果    ← 0.8秒
> 任务1完成          ← 1秒
> 所有任务完成

**解释**：

- `coroutineScope { }` → 创建新作用域，等待所有子协程完成后才返回
- `launch` 和 `async` 并发执行，谁先完成谁先输出
- `loadAllData()` 会等3个任务全部完成后才返回





## Dispatchers 调度器

控制协程在哪个线程执行。用 `withContext` 切换线程：

```kotlin
lifecycleScope.launch {
    println("当前线程: ${Thread.currentThread().name}")

    // 切换到 IO 线程（网络请求、文件操作）
    withContext(Dispatchers.IO) {
        println("IO线程: ${Thread.currentThread().name}")
        delay(500)
        println("IO操作完成")
    }

    // 切换到 Default 线程（CPU密集型计算）
    withContext(Dispatchers.Default) {
        println("Default线程: ${Thread.currentThread().name}")
        val list = (1..1000).sortedDescending()
        println("排序完成，最大值: ${list.first()}")
    }

    // 回到原来的线程
    println("回到线程: ${Thread.currentThread().name}")
}
```

| Dispatchers | 用途       | 项目场景              |
| ----------- | ---------- | --------------------- |
| `Main`      | UI 线程    | 更新 Compose 界面状态 |
| `IO`        | 网络和文件 | Retrofit 网络请求     |
| `Default`   | CPU 计算   | JSON 解析、排序       |

> 💡 **实际项目中**：
>
> - Retrofit 的 `suspend` 函数会自动切换到 IO 线程，**不需要手动** `withContext(Dispatchers.IO)`。
> - `viewModelScope.launch` 默认在 Main 线程。`withContext` 主要用于需要精细控制线程的场景。





## 定时循环

协程中常用 `while(true) + delay` 实现定时任务

**第1步：启动定时循环**

```kotlin
lifecycleScope.launch {
    var count = 0
    launch {
        while (true) {
            delay(1000)  // 每隔1秒
            count++
            println("第${count}次执行")
        }
    }

    delay(3500)  // 让主协程等3.5秒，观察定时任务输出
    println("主线程执行完了")
}
// 输出：第1次(1秒)、第2次(2秒)、第3次(3秒)，然后主协程结束
```

**解释**：

- `while(true)` 看起来像死循环，但在协程中不会卡死——`delay()` 会挂起协程释放线程
- `runBlocking` 结束时，内部的 `launch` 协程会自动取消



**第2步：手动取消协程**

`launch` 返回一个 `Job` 对象，通过它可以取消协程：

```kotlin
lifecycleScope.launch {
    var count = 0

    // launch 返回 Job 对象，用来控制协程
    val job = launch {
        while (true) {
            delay(1000)
            count++
            println("第${count}次执行")
        }
    }

    delay(2500)  // 等2.5秒，观察输出
    println("准备取消协程...")

    job.cancel()    // 取消协程（发送取消信号）
    job.join()      // 等待协程真正停止

    println("协程已取消，程序结束")
}
// 输出：第1次(1秒)、第2次(2秒)，然后"准备取消"、"协程已取消"
```

**解释**：

- `val job = launch { }` → `launch` 返回 `Job` 对象，保存它
- `job.cancel()` → 给协程发送取消信号
- `job.join()` → 等待协程真正停止（取消是异步的，需要等一下）
- `cancelAndJoin()` → `cancel` + `join` 的简写，一行搞定

> 💡 **项目中的例子**：面试通轮播图自动滚动就是这个模式（第5讲详细学）：
>
> **协程什么时候自动取消？**
>
> - `LaunchedEffect` → 离开页面时自动取消（第5讲学）
> - `viewModelScope` → ViewModel 销毁时自动取消（第7讲学）
> - `runBlocking` → 作用域结束时自动取消
>
> 所以实际项目中通常不需要手动 `cancel()`，框架会自动处理。但理解取消原理对调试很重要。

```kotlin
LaunchedEffect(pagerState) {
    while (true) {
        delay(3000)  // delay 自动响应取消
        pagerState.animateScrollToPage(pagerState.currentPage + 1)
    }
}
```















# 常见问题

## 控制台中文乱码

1. 在控制面板中找到区域
2. 上方Tab栏选择“管理”
3. 点击“更改系统区域设置“
4. 勾选上Beta版
