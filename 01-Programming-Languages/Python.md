# 核心语法

## 数据存储与运算

### 字面量

指程序中，直接书写的固定值（数据），就称为字面量

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260911204513291.png" alt="image-20260911204513291" style="zoom:50%;" />



**类型 & 书写格式**

| 类型分类            | 说明                            | 示例                                      |
| ------------------- | ------------------------------- | ----------------------------------------- |
| **数字类型**        | 整数 (int)                      | 10 18 -5 0                                |
|                     | 浮点数 / 小数 (float)           | 8.5 3.14 1.0 -3.5                         |
| **布尔 (bool)**     | 表达现实生活中的逻辑，真或假    | True False                                |
| **字符串 (str)**    | 描述文本的一种数据类型          | "人生苦短，我用 Python"                   |
| **空值 (NoneType)** | 表示空或无值，仅包含一个值 None | None                                      |
| **数据容器**        | 存储多项数据的容器              | 列表 / 元组 / 集合 / 字典（后面详细讲解） |

说明：布尔类型本质就是数字类型，在涉及到数学运算时，会自动将True转为1，False转为0



### 变量

1．什么是变量？如何定义？

- 程序中用来存储单个数据的容器（经常会发生改变的数据）； num = 10

2．变量的使用？

- 输出打印 / 参与计算 / 记录数据

3．注意事项？

- 一个变量只能存储一个值
- 变量定义的时候必须赋值才可以使用
- 一条语句可以定义多个变量，也可以连续赋值 （a,b = 1,"Python"）



### 标识符

**标识符** 是程序员在代码中为变量、函数、类等元素所起的名字。

**命名规则（规定）**：

1. 只能包含字母（a-z, A-Z）、数字（0-9）、下划线（_）
2. 不能以数字开头
3. 不能使用关键字：True、False、None、and、or、if、else、elif、for、while 等
4. 严格区分大小写，比如：age, Age, AGE 是三个变量

------

**变量名命名规范**

- 见名知意
- 多个部分使用下划线连接
- 英文字母全小写



### 数据类型

Python 中常见的基础数据类型：

| 标准名称 | 描述   | 说明                                      |
| -------- | ------ | ----------------------------------------- |
| int      | 整数   | 数字类型，存放整数，如：10  -5            |
| float    | 浮点数 | 数字类型，存放小数，如：8.5 3.14 1.0 -3.5 |
| str      | 字符串 | 用引号引起来的都是字符串，如："Python"    |
| bool     | 布尔   | 布尔类型，描述真和假，如：True False      |
| NoneType | 空值   | 表示空或无值，仅包含一个值 None           |



1. 通过 `type()` 语句来得到**数据的类型**，具体语法为：`type(要查看类型的数据)`

```python
# type(..)
print(type("Hello"))
print(type(10))
print(type(3.14))
# type(..)
num = 5.0
print(num)
print(type(num))
```

2. 通过 `isinstance()` 检查数据**是否属于指定的类型**，返回的是一个 bool 值，具体语法为：`isinstance(数据, 类型)`

```python
# type(..)
num = 5.0
print(num)
print(isinstance(num, int))
```





## 函数进阶

### 不定长参数

**概念**

- **参数个数不确定**，此时就可以使用不定长参数解决这类问题



**分类**

- `*args`：不定长位置参数，函数调用时，通过位置参数传递多个参数封装到**一个元组 (tuple)** 中
- `**kwargs`：不定长关键字参数，函数调用时，通过关键字参数传递多个参数封装到**一个字典 (dict)**

```python
def calc_data(*args, **kwargs):
    print(args)
    print(kwargs)

calc_data(1, 2, 3, 4, 5, 6, name = '张三', age = 18)

# 结果
# (1, 2, 3, 4, 5, 6)
# {'name': '张三', 'age': 18}
```



**应用场景**

- *args 适用于处理数量不确定的数据
- **kwargs 适用于处理数量不确定的选项（函数的配置参数，用来定制函数的行为）





### 匿名函数

- 匿名函数指的是没有名称的函数，需要通过 **lambda 表达式**来声明函数，可以简化简单函数的编写（单行表达式）

**定义**

```
lambda 参数列表 : 函数体

out_line = lambda : print('---------------------')
add = lambda x, y: x + y

out_line()
print(add(100, 200))
```

注意：

1. 函数**逻辑比较简单** (单行表达式) 且只在一个地方使用时，可以考虑使用匿名函数，简化书写（通常**作为高阶函数的参数使用**）

2. 匿名函数中可以返回结果，也可以不返回结果 。返回结果时，不需要写 return，表达式的运行结果就是要返回的结果



**示例**

```python
# 需求1：完成加法操作
add = lambda x, y : x + y
print(add( x: 100, y: 200 ))

# 需求2：完成如下列表的排序操作，按照每一个元素的字符个数，从小到大排序；
data_list = ["C++", "C", "Python", "Jack", "PHP", "Java", "Go", "JavaScript", "Rust"]
data_list.sort(key=lambda item : len(item), reverse=)
print(data_list)
```







## 类型注解

### 介绍

类型注解是 Python 中的一种语法特性，用于**明确标识变量、函数参数和返回值的数据类型**，从而使代码更清晰、更安全、更易维护

![image-20260917194758791](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260917194758791.png)

允许同时存在两种数据类型时，可以用 | 标识，如 `list[int | str]`



### 类型推断

类型推断是指 Python 解释器自动推断出变量、表达式或函数返回值的数据类型的能力，而无需开发者显示声明

![image-20260917194946606](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260917194946606.png)



**小结**

1. 类型注解的写法？

- 变量：数据类型（如 a: int）

2. 常见类型的写法

- int、float、bool、str、None、list、set、tuple、dict
- str | int

3. 为什么要使用类型注解，有什么好处呢？

- 代码结构更清晰、代码逻辑更安全、易维护
- 更准确的代码自动提示
- 提前发现代码潜在问题

如果对变量直接赋值、变量运算等场景，Python 会自动进行类型推断

Python 是动态类型语言，添加的类型注解**只是提示，并不是强制约束！！！**



### 函数中的类型注解

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260917195935626.png" alt="image-20260917195935626" style="zoom:67%;" />







## 模块

**Python模块(module)**：

一个.py文件就是一个模块，模块是Python程序的基本组织单位

在模块中可以定义变量、函数、类，以及可执行的代码

![image-20260917200441886](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260917200441886.png)



### 导入模块

- 在使用模块中提供的功能之前，必须得先导入，再使用。
- 导入模块的具体语法如下：

|             导入形式              |              代码样例              |   调用方式    |        调用示例         |
| :-------------------------------: | :--------------------------------: | :-----------: | :---------------------: |
|           import 模块名           |         import random, os          | 模块名.功能名 | random.randint(10, 100) |
|       import 模块名 as 别名       |        import random as rd         |  别名.功能名  |   rd.randint(10, 100)   |
|     from 模块名 import 功能名     | from random import randint,choice  |    功能名     |    randint(10, 100)     |
| from 模块名 import 功能名 as 别名 | from random import randint as rint |     别名      |      rint(10, 100)      |
|       from 模块名 import *        |        from random import *        |    功能名     |    randint(10, 100)     |



### 自定义模块

- 当开发一些复杂的项目，为了让项目结构更清晰，更便于项目的维护管理 及 代码的复用，可能会**把一个项目拆分为若干个模块**

**config.py**

```python
# 基础配置项
PAGE_TITLE = "AI树洞", # 页面标题
PAGE_ICON = "🦉", # 页面icon
LAYOUT = "wide", # 页面布局，可选值有: "centered" | "wide"
INITIAL_SIDEBAR_STATE = "expanded", # 侧边栏初始状态
HELP_URL = "https://www.extremelycoolapp.com/help"
SESSION_LOCATION = "sessions/" # 会话数据存储位置
```

**session.py**

```python
# 加载会话列表
def load_session():
    sessions = []
    if os.path.exists("sessions"):
        for filename in os.listdir("sessions"):
            if filename.endswith(".json"):
                sessions.append(filename[:-5])
    return sorted(sessions, reverse=True)
......
```

**ai_partner.py**

```python
# 导入
from session import load_session, save_session

# 新建会话按钮
if st.button("新建会话", icon="🖍️", use_container_width=True):
    # 保存当前会话（如果有）
    if st.session_state.current_session:
        save_session(st.session_state.current_session)
    # 创建新会话
    new_session_name = generate_new_session_name()
    st.session_state.current_session = new_session_name
    st.session_state.messages = []
    save_session(new_session_name)
    st.session_state.sessions = load_sessions()
    st.rerun()
```

注意：每一个 python 文件都可以作为一个模块，**模块的名字就是文件的名字**（建议使用 python 标识符定义，规范命名）



### 内置变量

`__name__`

是 Python 中非常重要的内置变量，表示的是**当前模块的名称**

- 当模块直接运行时：`__name__`的值为`"__main__"`（`if __name__ == "__main__"`）
- 当模块被导入时：`__name__`等于模块的文件名 (不含.py 后缀)

`__all__`

- 控制 `import *` 时导入哪些功能



### 包

- 包：本质就是一个文件夹，该文件夹中可以包含若干 python 模块（.py 文件），文件夹下还包含了一个**`__init__.py`**
- 作用：模块文件较多时，用来管理多个模块（包的本质也是一个模块）

![image-20260919154452269](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919154452269.png)



**`__init__.py`文件**

- 标识这是一个包，而不是普通的文件夹
- 控制在 `import *` 时导入的模块列表（`__all__`变量）



**导入方式**

|            导入形式            |                代码样例                 |      调用方式      |           调用方式            |
| :----------------------------: | :-------------------------------------: | :----------------: | :---------------------------: |
|       import 包名.模块名       |           import utils.my_fun           | 包名.模块名.功能名 | utils.my_fun.log_separator1() |
|    from 包名 import 模块名     |        from utils import my_fun         |   模块名.功能名    |    my_fun.log_separator1()    |
|       from 包名 import *       |           from utils import *           |   模块名.功能名    |    my_fun.log_separator1()    |
| from 包名.模块名 import 功能名 | from utils.my_fun import log_separator1 |       功能名       |       log_separator1()        |
|   from 包名.模块名 import *    |       from utils.my_fun import *        |       功能名       |       log_separator1()        |

注意：

在通过 `'from 包名 import *'` 导入全部模块的时候，需要在 `__init__.py` 文件中添加 `'__all__=[]'`，控制允许导入的模块列表





## 面向对象基础

### 类与对象

- 定义类的语法如下：

![image-20260919160013664](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919160013664.png)

说明：

1. 类名的命名规范，遵循大驼峰命名法，每个单词的首字母都是大写，单词之间没有分隔符，比如：UserInfo，UserAccount

2. `__dict__`是 Python 中用户自定义类实例的一个特殊属性，用于以**字典形式存储对象的属性**



### 实例方法

在类中定义实例方法时，定义语法与之前学习的函数定义的方式是一致的

![image-20260919160444468](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919160444468.png)



### 魔法方法

魔法方法是指 Python 中提供的以**双下划线开头和结尾的特殊方法**，用于定义类的特殊行为，比如：`__init__`

魔法方法是不需要我们手动调用的，Python 会**在合适的时机自动调用**

|                魔法方法                |                             描述                             |
| :------------------------------------: | :----------------------------------------------------------: |
|               `__init__`               |                          初始化方法                          |
|               `__str__`                |                       字符串表示的方法                       |
|                `__eq__`                |                比较两个对象是否相等（equal）                 |
| `__lt__`，`__le__`，`__gt__`，`__ge__` | 支持比较两个对象的大小 (小于 (less than)，小于等于 (less than or equal)，大于 (greater than)，大于等于 (greater than or equal)) |



![image-20260919161223197](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919161223197.png)

这时候就可以用魔法方法来解决这个问题

```python
class Car:
    def __init__(self, brand, name, price):
        self.brand = brand
        self.name = name
        self.price = price

    def running(self):
        print(f"{self.brand} {self.name} 正在高速行驶...")

    def __str__(self):
        return f"{self.brand} {self.name} {self.price}"

    def __eq__(self, other):
        return self.price == other.price and self.brand == other.brand and self.name == other.name

    def __lt__(self, other):
        return self.price < other.price


c1 = Car("BMW", "X5", 500000)
print(c1)      # BMW X5 500000

c2 = Car("BMW", "X5", 500000)
print(c2)      # BMW X5 500000

print(c1 == c2) # True
print(c1 < c2)  # False
```





### 属性

属性分为：

- 实例属性：实例属性属于每个具体对象的属性，每个对象都是独立的（各个对象特有的数据）
- 类属性：类属性是属于类本身的属性，所有实例共享的（所有对象共享的数据或配置）

![image-20260919162842435](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919162842435.png)

说明：

通过实例查找属性时，会先查找实例属性，实例属性不存在时，再查找类属性







## 异常

### 什么是异常

- 异常（也称为 Bug）就是程序运行过程中出现的错误，它会中断程序的正常执行流程。
- 作用：
  - 保证数据、逻辑的正确性，避免程序执行混乱
  - 在开发阶段，尽量发现更多的问题，尽早解决问题，保障程序正常执行

![image-20260919192856441](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919192856441.png)



### 异常处理

1．不做处理：整个程序因为一个 Bug，中断执行(之前编程的程序)

2．捕获异常：按照我们自己的处理方式，处理完异常，程序继续执行(编写程序时，做好预案，出现异常，按预案处理)

```python
try:
    可能出现异常的业务代码1
    可能出现异常的业务代码2
    ...
except [异常类型 as 变量名]:
    出现异常时的预案
[finally:
    不管是否出现异常，都会执行的代码 ]
```

示例：

```python
try:
    print("= = = = = = = = = =")
    print(my_name)
    print("= = = = = = = = = =")
except NameError as e:
    print("程序运行报错，错误信息：", e)
finally:
    print("释放资源 ~")
```



### 异常的传递

异常传递就是异常在函数调用中层层上报的过程，直到有人处理它，或者程序崩溃

![image-20260919194119729](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919194119729.png)





## 文件操作

### 资源释放

with 语句 (上下文管理器) 的核心作用就是确保资源的总是被正确获取和释放（即使发生异常，也会被正确释放），也是项目开发中的推荐方式

![image-20260926104044371](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260926104044371.png)



# AI应用

## 概述

### AI大模型

也称为大语言模型（Large Language Models，LLM），是AI技术的一个分支

其实就是一个用代码模拟人脑神经网络的程序（参数量极其庞大，通常达到数十亿至数千亿级别），通过大量的数据训练后，使其具备理解人类语言、思考、推理并输出人类语言的能力。

![image-20260919194839769](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919194839769.png)

![image-20260919194904733](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919194904733.png)



## 大模型部署

### 方案

![image-20260919195806447](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919195806447.png)



### Ollama本地部署

Ollama 是一个在本地运行、管理大语言模型的工具

官网：https://ollama.com/



**自定义安装**

⚠️注意： 

Ollama 默认安装目录是 C 盘的用户目录，如果不希望安装在 C 盘的话（其实 C 盘如果足够大放 C 盘也没事），

就不能直接双击安装了，需要通过命令行安装：

1. 命令行安装方式如下： 在`OllamaSetup.exe`所在目录打开`cmd`命令行，然后命令如下：

```
OllamaSetup.exe /DIR=你要安装的目录位置
```

比如：

```
OllamaSetup.exe /DIR=E:\Software\DevTools\ollama
```

2. 配置环境变量 OK，安装完成后，还需要配置一个环境变量，更改 Ollama 下载和部署模型的位置。环境变量如下：

```
OLLAMA_MODELS=你想要保存下载的模型的目录
```

环境变量配置方式，在前面的课程中已经讲过了，和之前配置的方式是一致的，这里不再赘述，配置完成如图：

![image-20260919211831360](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919211831360.png)



**搜索并下载模型**

![image-20260919212557003](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260919212557003.png)





## 大模型调用

### 网络基础知识

**IP**

- IP 地址可以理解为就是设备在**互联网中的地址 (唯一身份证)**，每一个连入网络的设备都有一个自己的 IP 地址，用来定位设备在互联网中的位置。
- IPv4 地址：32 位二进制
- IPv6 地址：128 位二进制

![image-20260920083715949](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920083715949.png)

注意：127.0.0.1 是一个非常特殊的 IP 地址，表示的是本机地址（也称为本地回环地址）



**域名**

域名 (Domain Name)，是由一串用点分隔的英文字母组成的

IP 地址不便于记忆，因此设计出了域名，并通过 DNS (域名解析服务器) 来将**域名和 IP 地址相互映射，便于记忆和访问**



**端口**

端口号（Port）是整数，取值范围在0-65535，它是用来**标识计算机设备中的运行中的程序**

![image-20260920084053039](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920084053039.png)

### 网络模型

互联网（Internet）连接了数以亿计的设备，网络四通八达就如同城市的复杂的道路

网络中传输的数据就像是城市道路中的车流，如果不加以管理那必然会出现混乱

在国际 ISO 组织就统一了程序在网络中通信的模型和标准。包括：

- OSI 网络模型：全球网络互连标准模型
- TCP/IP 网络模型：可以认为是 OSI 的简化版

![image-20260920084830593](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920084830593.png)





### HTTP协议

概念：Hyper Text Transfer Protocol，超文本传输协议，规定了客户端和服务器之间数据传输的规则（只有在请求及响应中都遵循了统一的规则，服务端才能读懂客户端发送来的请求，客户端才能解析服务端响应的结果）

![image-20260920085026715](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920085026715.png)

特点： 

- 1．基于文本的协议：请求和响应的部分的协议内容为文本格式，底层通过 TCP 协议传输，稳定性强。 
- 2．基于请求‑响应模型：一次请求对应一次响应，必须由客户端先发起请求，服务端才会返回响应。 
- 3．无状态：服务端不会记忆与客户端的历史交互信息，每次请求‑响应都是独立的。



### 接口调用

![image-20260920090552611](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920090552611.png)



**解读**

![image-20260920090856936](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920090856936.png)





### 会话记忆

**现状**

![image-20260920090657281](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920090657281.png)



**处理方案 - 会话历史滚雪球**

![image-20260920090752392](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260920090752392.png)





### 本地调用

在Ollama官网中选择 Docs 后找到 API文档参考

![image-20260923192812761](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260923192812761.png)



先确保模型在本地跑

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260923192940121.png" alt="image-20260923192940121" style="zoom:50%;" />

请求的JSON与接口调用的基本一致

```json
{
    "model": "deepseek-r1:7b",
    "messages": [
        {"role": "system", "content": "你是一名可爱的AI助手，你的名字叫洛希，请你使用温柔可爱的语气回答用户的问题"},
        {"role": "user", "content": "天空为啥是蓝色的？"}
    ],
    "stream": false
}
```

返回

```json
{
    "model": "deepseek-r1:7b",
    "created_at": "2026-09-23T11:27:18.1555338Z",
    "message": {
        "role": "assistant",
        "content": "\n\n哇哦！这是个好问题呀～天气很奇怪嘛，为什么天空是蓝色的呢？其实呀，这是因为阳光穿过大气层的时候发生了“折射”嘛！阳光其实是白色的，但它在通过大气层的时候，会被大气中的水蒸气和小颗粒折射成七种颜色，就像彩虹一样。而蓝色呢，是因为它通常位于天空的更上层，所以我们看起来就是天空是蓝色的啦～是不是很神奇呀～如果下雨的话，有时候我们还能看到彩虹，那种颜色可漂亮啦！",
        "thinking": "\n嗯，用户问天空为什么是蓝色的。这个问题挺常见的，可能很多人包括孩子都会好奇。我得想想怎么用可爱又温柔的方式解释。首先，天空看起来是蓝色的，是因为阳光通过大气层折射的结果。那这个过程有点复杂，可能需要用简单的话让他们理解。蓝色是彩虹的颜色之一，当阳光穿过水滴时，会分解成七彩，但蓝色通常在天空的更上层，所以看起来更明显。另外，如果有雨的话，可能会看到其他颜色的彩虹，但今天是晴天，所以是纯蓝色。还可以提到阳光是白色的光，经过折射后变成多种颜色，蓝色是其中的一部分。要让解释既简单又有趣，同时传达出科学的道理，这样用户就能明白而且觉得有趣。\n"
    },
    "done": true,
    "done_reason": "stop",
    "total_duration": 29702818000,
    "load_duration": 8185200,
    "prompt_eval_count": 31,
    "prompt_eval_cached_count": 0,
    "prompt_eval_duration": 786141000,
    "eval_count": 275,
    "eval_duration": 28880881000
}
```





### Python代码调用

deepseek官方提供了python代码调用的方式：

1. 安装openai包
2. 设置环境变量 - API KEY

```python
# Please install OpenAI SDK first: `pip3 install openai`
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ.get('DEEPSEEK_API_KEY'),
    base_url="https://api.deepseek.com")

response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": "You are a helpful assistant"},
        {"role": "user", "content": "Hello"},
    ],
    stream=False,
    reasoning_effort="high",
    extra_body={"thinking": {"type": "enabled"}}
)

print(response.choices[0].message.content)
```







## 提示词工程

- 提示词 (Prompt)：是引导大模型 (LLM) 进行内容生成的命令（一句话、一个问题等）
- 提示词工程 (Prompt Engineering)：通过有技巧的编写提示词，使大模型生成出尽可能符合预期的内容，这一持续性的过程就称为提示词工程

![image-20260923195606161](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260923195606161.png)

![image-20260923195630619](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260923195630619.png)









# 实战 - AI伴侣

## streamlit

- Streamlit 是一个开源的 Python 库，专为数据工程师及机器学习工程师设计，用来快速基于 Python 代码构建交互式的 web 网站（无需掌握前端技术）。
- 官方网站：[Streamlit • A faster way to build and share data apps](https://streamlit.io/)



### 安装

```bash
pip install streamlit
```



### 入门程序

```python
import streamlit as st

# 大标题
st.title('领域展开 无量空处')
st.header('也就是说')
st.subheader('是五条悟赢了')

# 段落
st.write('但此时空中的「赫」与当时绕场一圈击中宿傩的那次一样，在爆炸之前速度并不算快。魔虚罗只要比「赫」先一步接触到「苍」完成适应的它就可以轻松的将这个术式消除，成功阻止「苍」和「赫」碰撞')
st.write('充斥天地的紫色光辉仿佛利剑一般刺入了所有人的双眼，当其中蕴含的可怕力量开始喷涌时这座城市便在假想质量中的爆发渐渐粉碎，曾经代表着浮世繁华的高楼与街区此刻都无法阻挡来自「最强」的无差别攻击')

# 图片
st.image('https://g.gtimg.cn/music/photo_new/T053XD01004deuaG4N49wb.png')

# 表格
data = {
    "Predicted Cat": [85, 3, 2, 1],
    "Predicted Dog": [2, 78, 4, 0],
    "Predicted Bird": [1, 5, 72, 3],
    "Predicted Fish": [0, 2, 1, 89],
}
st.table(data)

# 输入框
name = st.text_input('请输入姓名：')
st.write(f'你输入的姓名是：{name}')

# 密码输入框
password = st.text_input('请输入密码：', type='password')
st.write(f'你输入的密码是：{password}')
```



### 运行

注意：请在xxx.py的上一级目录终端运行

```bash
streamlit run xxx.py
```



### 配置项

```python
# 配置项
st.set_page_config(
    page_title="点击召唤我回来新宿决战",
    # 图标
    page_icon="×",
    # 布局
    layout="wide",
    # 侧边栏
    initial_sidebar_state="expanded",
    # 右上角选项
    menu_items={
        'Get Help': 'https://g.gtimg.cn/music/photo_new/T053XD01000fDYSK0ZvIKf.jpg',
        'Report a bug': "https://g.gtimg.cn/music/photo_new/T053XD01004b3l4N1Zj4Vg.jpg",
        'About': "老师 你的术式好碍事啊！"
    }
)
```





## 基本布局

API reference / Chat elements 中使用 **st.chat_input 配合 st.chat_message** 构建对话页面

```python
import streamlit as st
import os
from openai import OpenAI

# 配置项
st.set_page_config(
    page_title="AI智能伴侣",
    # 图标
    page_icon="🤖",
    # 布局
    layout="wide",
    # 侧边栏
    initial_sidebar_state="expanded",
    # 选项
    menu_items={}
)

# 大标题
st.title('AI智能伴侣')

prompt = st.chat_input("请输入您的问题")
if prompt:
    # 用户消息
    st.chat_message("user").write(prompt)
    # AI消息
    client = OpenAI(
        api_key=os.environ.get('DEEPSEEK_API_KEY'),
        base_url="https://api.deepseek.com")

    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=[
            {"role": "system", "content": "你是一名可爱的AI助手，你的名字叫洛希，请你使用温柔可爱的语气回答用户的问题"},
            {"role": "user", "content": prompt},
        ],
        stream=False,
    )

    st.chat_message("assistant").write(response.choices[0].message.content)
```





## 消息展示

采用 st.session_state 存储 key 为 message 的列表

列表中存储用户的提示词和AI的回复

从而实现多条对话渲染而不是覆盖

```python
import streamlit as st
import os
from openai import OpenAI

# 配置项
st.set_page_config(
    page_title="AI智能伴侣",
    # 图标
    page_icon="🤖",
    # 布局
    layout="wide",
    # 侧边栏
    initial_sidebar_state="expanded",
    # 选项
    menu_items={}
)

# 大标题
st.title('AI智能伴侣')

# 系统提示词
system_prompt = "你是一名可爱的AI助手，你的名字叫洛希，请你使用温柔可爱的语气回答用户的问题"

# 初始化聊天信息
if "messages" not in st.session_state:
    st.session_state.messages = []

# 展示聊天信息
for message in st.session_state.messages:
    st.chat_message(message["role"]).write(message["content"])

prompt = st.chat_input("请输入您的问题")
if prompt:
    # 用户消息
    st.chat_message("user").write(prompt)
    # 保存用户输入的提示词
    st.session_state.messages.append({"role": "user", "content": prompt})
    # AI消息
    client = OpenAI(
        api_key=os.environ.get('DEEPSEEK_API_KEY'),
        base_url="https://api.deepseek.com")

    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": prompt},
        ],
        stream=False,
    )

    st.chat_message("assistant").write(response.choices[0].message.content)
    # 保存AI的回复
    st.session_state.messages.append({"role": "assistant", "content": response.choices[0].message.content})
```





## 会话记忆

依然采用会话历史滚雪球的解决方案

就是把存储对话历史的 message 数组解包后发给AI即可

```python
response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": system_prompt},
        *st.session_state.messages
    ],
    stream=False,
)
```





## 流式输出

流式输出返回的每个数据包格式为：

```json
{
    "id": "b5079376-54bd-4664-a85f-99a0830d777b",
    "object": "chat.completion.chunk",
    "created": 1767870632,
    "model": "deepseek-chat",
    "system_fingerprint": "fp_eaab8d114b_prod0820_fp8_kvcache",
    "choices": [
        {
            "index": 0,
            "delta": {
                "content": "嘻嘻"
            },
            "logprobs": null,
            "finish_reason": null
        }
    ]
}
```

要点：

1.  stream 项改成 True
2. 遍历每个数据包拼接回复
3. 创建一个空组件来展示

```python
# 展示AI的回复（非流式输出）
# st.chat_message("assistant").write(response.choices[0].message.content)

# 展示AI的回复（流式输出）
# 创建一个空的组件，用于展示AI的回复
response_message = st.empty()
full_response = ""
for chunk in response:
    if chunk.choices[0].delta.content is not None:
        full_response += chunk.choices[0].delta.content
        response_message.chat_message("assistant").write(full_response)
        
# 保存AI的回复
st.session_state.messages.append({"role": "assistant", "content": full_response})
```





## 侧边栏个性设置

### 系统提示词模板

```python
# 系统提示词
system_prompt = """
你叫%s，现在是用户的真实伴侣，请完全代入伴侣角色。

规则：
1．每次只回1条消息
2．禁止任何场景或状态描述性文字
3．匹配用户的语言
4．回复简短，像微信聊天一样
5．有需要的话可以用❤️🌸等emoji表情
6．用符合伴侣性格的方式对话
7．回复的内容，要充分体现伴侣的性格特征

伴侣性格：
- %s

你必须严格遵守上述规则来回复用户。
"""
```



### 存储昵称和性格

```python
# 初始化聊天信息
if "messages" not in st.session_state:
    st.session_state.messages = []
# 昵称
if "nickname" not in st.session_state:
    st.session_state.nickname = "洛希"
# 性格
if "personality" not in st.session_state:
    st.session_state.personality = "温柔可爱"
```



### 设计侧边栏

with 是 streamlit 中的上下文管理器

带上 with 可以省去 .sidebar ，简化代码

```python
# 左侧的侧边栏
with st.sidebar:
    st.subheader("伴侣设置")
    # 昵称输入框
    nickname = st.text_input("昵称", placeholder="请输入昵称", value=st.session_state.nickname)
    if nickname:
        st.session_state.nickname = nickname
    # 性格输入框
    personality = st.text_area("性格", placeholder="请输入性格", value=st.session_state.personality)
    if personality:
        st.session_state.personality = personality
```



### 参数传入系统提示词

```python
response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": system_prompt % (st.session_state.nickname, st.session_state.personality)},
        *st.session_state.messages
    ],
    stream=True,
)
```







## 会话管理

### 思路

现在的程序中的数据是存储在内存中的，每次刷新就会重置失效

于是可以将数据存储到 json 文件中（磁盘）

存储信息包括：交互信息、昵称、性格、会话ID

```json
{
  "messages": [
    {
      "role": "user",
      "content": "你好"
    },
    {
      "role": "assistant",
      "content": "哈囉~今天過得怎麼樣呀? 💓"
    }
  ],
  "nick_name": "小美",
  "nature": "温柔可爱的台湾腔姑娘",
  "current_session": "2026-01-09_16-05-20"
}
```



### JSON文件操作

JSON 是软件开发中最常用的数据交换格式，而为了简化 JSON 数据的处理

在 Python 标准库中就提供了处理 JSON 数据的核心模块 json

![image-20260926105615238](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260926105615238.png)

**示例**

```python
import json

# 写入json数据文件
user = {
    "name": "涛哥",
    "age": 18,
    "gender": "男",
    "hobbies": ["reading", "swimming"]
}

with open("resources/user.json", "w", encoding="utf-8") as f:
    # ensure_ascii: 默认为True，确保所有的数据输出的数据都是ascii编码(非ASCII码会进行转义); False，非ASCII码保留原样输出
    # indent: 会在输出的json数据中添加缩进(格式化)
    json.dump(user, f, ensure_ascii=False, indent=2)


# 读取json数据文件
with open("resources/user.json", "r", encoding="utf-8") as f:
    user = json.load(f)
    print(user)
```





### 新建会话

用户点击新建会话后，会将原来的会话保存到一个json文件后，创建一个新的交互信息为空的json文件

当然，避免用户重复点击新建会话从而产生多个无效的空json文件

我们需要在执行“创建一个新的交互信息为空的json文件”操作前判断此次会话交互信息是否非空

```python
def save_session():
    """保存会话信息"""
    if st.session_state.session_current:
        # 构建会话对象存储
        session_data = {
            "nickname": st.session_state.nickname,
            "personality": st.session_state.personality,
            "messages": st.session_state.messages,
            "session_current": st.session_state.session_current
        }

        # 如果sessions目录不存在，则创建
        if not os.path.exists("sessions"):
            os.mkdir("sessions")

        # 保存会话数据
        with open(f"sessions/{st.session_state.session_current}.json", "w", encoding="utf-8") as f:
            json.dump(session_data, f, ensure_ascii=False, indent=2)

# 左侧的侧边栏
with st.sidebar:
    # 会话信息
    st.subheader("AI控制面板")
    if st.button("新建会话", width="stretch", icon="✏️"):
        # 1. 保存当前会话信息
        save_session()

        # 2. 创建新的会话
        if st.session_state.messages:
            st.session_state.messages = []
            st.session_state.session_current = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
            save_session()
            st.rerun()
```





### 加载会话

用户点击会话时，会将会话名作为参数调用load_session寻找具体文件

然后从文件中获取具体信息赋值给st.session_state

最后st.rerun重新渲染即可

```python
# 加载具体会话信息
def load_session(session_name):
    """加载会话信息"""
    try:
        with open(f"sessions/{session_name}.json", "r", encoding="utf-8") as f:
            session_data = json.load(f)
            st.session_state.nickname = session_data["nickname"]
            st.session_state.personality = session_data["personality"]
            st.session_state.messages = session_data["messages"]
            st.session_state.session_current = session_data["session_current"]

    except Exception:
        st.error("会话不存在")
        

# 会话历史
st.text("会话历史")
sessions = load_sessions()
for session in sessions:
    col1, col2 = st.columns([4, 1])
    with col1:
        if st.button(session, width="stretch", icon="📄", key=f"load_{session}",
                     type="primary" if session == st.session_state.session_current else "secondary"):
            load_session(session)
            st.rerun()
    with col2:
        st.button("", icon="❌️", key=f"delete_{session}")
```





### 删除会话

思路同加载会话类似

用户点击会话时，会将会话名作为参数调用delete_session删除具体文件

然后st.rerun重新渲染

注意一点：

如果删除的是当前会话，要重置信息，否则会话删除了，交互信息还在页面

```python
# 删除会话
def delele_session(session_name):
    """删除会话信息"""
    try:
        os.remove(f"sessions/{session_name}.json")
        # 如果删除的是当前会话，则需要更新消息列表
        if session_name == st.session_state.session_current:
            st.session_state.messages = []
            st.session_state.session_current = generate_session_name()
    except Exception:
        st.error("会话不存在")
        
# 会话历史
st.text("会话历史")
sessions = load_sessions()
for session in sessions:
    col1, col2 = st.columns([4, 1])
    with col1:
        if st.button(session, width="stretch", icon="📄", key=f"load_{session}",
                     type="primary" if session == st.session_state.session_current else "secondary"):
            load_session(session)
            st.rerun()
    with col2:
        if st.button("", icon="❌️", key=f"delete_{session}"):
            delele_session(session)
            st.rerun()
```





### 完整代码

调整了会话列表顺序，让时间最晚的排最上面

添加了会话历史和人物设置的分割线

```python
import json

import streamlit as st
import os
from openai import OpenAI
from datetime import datetime

# 配置项
st.set_page_config(
    page_title="AI智能伴侣",
    # 图标
    page_icon="🤖",
    # 布局
    layout="wide",
    # 侧边栏
    initial_sidebar_state="expanded",
    # 选项
    menu_items={}
)


# 生成会话名称
def generate_session_name():
    return datetime.now().strftime("%Y-%m-%d_%H-%M-%S")


# 保存会话
def save_session():
    """保存会话信息"""
    if st.session_state.session_current:
        # 构建会话对象存储
        session_data = {
            "nickname": st.session_state.nickname,
            "personality": st.session_state.personality,
            "messages": st.session_state.messages,
            "session_current": st.session_state.session_current
        }

        # 如果sessions目录不存在，则创建
        if not os.path.exists("sessions"):
            os.mkdir("sessions")

        # 保存会话数据
        with open(f"sessions/{st.session_state.session_current}.json", "w", encoding="utf-8") as f:
            json.dump(session_data, f, ensure_ascii=False, indent=2)


# 加载会话列表
def load_sessions():
    """加载会话信息"""
    session_list = []
    if os.path.exists("sessions"):
        file_list = os.listdir("sessions")
        session_list = [filename[:-5] for filename in file_list if filename.endswith(".json")]
    session_list.sort(reverse=True)
    return session_list


# 加载具体会话信息
def load_session(session_name):
    """加载会话信息"""
    try:
        with open(f"sessions/{session_name}.json", "r", encoding="utf-8") as f:
            session_data = json.load(f)
            st.session_state.nickname = session_data["nickname"]
            st.session_state.personality = session_data["personality"]
            st.session_state.messages = session_data["messages"]
            st.session_state.session_current = session_data["session_current"]

    except Exception:
        st.error("会话不存在")


# 删除会话
def delele_session(session_name):
    """删除会话信息"""
    try:
        os.remove(f"sessions/{session_name}.json")
        # 如果删除的是当前会话，则需要更新消息列表
        if session_name == st.session_state.session_current:
            st.session_state.messages = []
            st.session_state.session_current = generate_session_name()
    except Exception:
        st.error("会话不存在")


# 大标题
st.title('AI智能伴侣')

# 系统提示词
system_prompt = """
你叫%s，现在是用户的真实伴侣，请完全代入伴侣角色。

规则：
1．每次只回1条消息
2．禁止任何场景或状态描述性文字
3．匹配用户的语言
4．回复简短，像微信聊天一样
5．有需要的话可以用❤️🌸等emoji表情
6．用符合伴侣性格的方式对话
7．回复的内容，要充分体现伴侣的性格特征

伴侣性格：
- %s

你必须严格遵守上述规则来回复用户。
"""


# 初始化聊天信息
if "messages" not in st.session_state:
    st.session_state.messages = []
# 昵称
if "nickname" not in st.session_state:
    st.session_state.nickname = "洛希"
# 性格
if "personality" not in st.session_state:
    st.session_state.personality = "温柔可爱"
# 会话标识
if "session_current" not in st.session_state:
    st.session_state.session_current = generate_session_name()

# 展示聊天信息
st.text(f"会话：{st.session_state.session_current}")
for message in st.session_state.messages:
    st.chat_message(message["role"]).write(message["content"])

# 创建与AI大模型交互的客户端对象
client = OpenAI(
    api_key=os.environ.get('DEEPSEEK_API_KEY'),
    base_url="https://api.deepseek.com")


# 左侧的侧边栏
with st.sidebar:
    # 会话信息
    st.subheader("AI控制面板")
    if st.button("新建会话", width="stretch", icon="✏️"):
        # 1. 保存当前会话信息
        save_session()

        # 2. 创建新的会话
        if st.session_state.messages:
            st.session_state.messages = []
            st.session_state.session_current = generate_session_name()
            save_session()
            st.rerun()

    # 会话历史
    st.text("会话历史")
    sessions = load_sessions()
    for session in sessions:
        col1, col2 = st.columns([4, 1])
        with col1:
            if st.button(session, width="stretch", icon="📄", key=f"load_{session}",
                         type="primary" if session == st.session_state.session_current else "secondary"):
                load_session(session)
                st.rerun()
        with col2:
            if st.button("", icon="❌️", key=f"delete_{session}"):
                delele_session(session)
                st.rerun()

    st.divider()
    st.subheader("伴侣设置")
    # 昵称输入框
    nickname = st.text_input("昵称", placeholder="请输入昵称", value=st.session_state.nickname)
    if nickname:
        st.session_state.nickname = nickname
    # 性格输入框
    personality = st.text_area("性格", placeholder="请输入性格", value=st.session_state.personality)
    if personality:
        st.session_state.personality = personality

prompt = st.chat_input("请输入您的问题")
if prompt:
    # 用户消息
    st.chat_message("user").write(prompt)
    # 保存用户输入的提示词
    st.session_state.messages.append({"role": "user", "content": prompt})

    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=[
            {"role": "system", "content": system_prompt % (st.session_state.nickname, st.session_state.personality)},
            *st.session_state.messages
        ],
        stream=True,
    )

    # 展示AI的回复（非流式输出）
    # st.chat_message("assistant").write(response.choices[0].message.content)

    # 展示AI的回复（流式输出）
    # 创建一个空的组件，用于展示AI的回复
    response_message = st.empty()

    full_response = ""
    for chunk in response:
        if chunk.choices[0].delta.content is not None:
            full_response += chunk.choices[0].delta.content
            response_message.chat_message("assistant").write(full_response)

    # 保存AI的回复
    st.session_state.messages.append({"role": "assistant", "content": full_response})
    save_session()
```







# 网络机器人

## 概述

**网络机器人**：也称为网络爬虫，是一种按照一定的预设规则，自动浏览并抓取网络数据的程序或脚本

**数据清洗**：是指对采集到的原始数据进行处理、修正、转换和标准化的过程，目的是让数据变得规范、准确

![image-20260926174533372](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260926174533372.png)



## 合规性 - robot协议

robots 协议也称为爬虫协议、爬虫规则，是指网站根目录下存放的一份文本文件 robots.txt，

用于告诉爬虫哪些页面可以抓取，哪些页面不能抓取（君子协议）

![image-20260926174840748](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260926174840748.png)





## 入门程序

1. 查看 TIOBE 网站的 robots.txt 文件，明确资源获取的规则
2. 安装 requests 库，用于发送网络请求 （pip install requests）
3. 编写 python 代码，访问 TIOBE 网站，获取数据

```python
import requests

url = "https://www.tiobe.com/tiobe-index/"

response = requests.get(url)

print(response.text)
```





## 网页解析 - 入门

- lxml：是一个高性能的 HTML/XML 文档的解析库，支持基于 Xpath 语法来解析和获取网页数据
- 安装：pip install lxml
- Xpath：是一种用于在 HTML/XML 文档中导航或定位元素的查询语言，让你能够准确的定位文档中的特定元素、属性或文本

```python
from lxml import html

# 读取 html 文件
with open("resources/仙逆人物志.html", "r", encoding="utf-8") as f:
    html_text = f.read()

# 解析html的文本，将其转换为一个文档对象
document = html.fromstring(html_text)

# 解析表头 - xpath语法
th_list = document.xpath("//table/thead/tr/th/text()")
print(th_list)

# 解析表格中的数据 - xpath语法
# 获取第一行数据
# td_list = document.xpath("//table/tbody/tr[1]/td/text()")
# print(td_list)

# 获取所有行数据
tr_list = document.xpath("//table/tbody/tr")
for tr in tr_list:
    td_list = tr.xpath("./td/text()")
    print(td_list)
```





## Xpath语法

**Xpath**：一种在 HTML/XML 文档中导航或定位元素的查询语言，让你能够准确的定位文档中的特定元素、属性或文本

| 表达式            | 描述                         | 样例                |
| ----------------- | ---------------------------- | ------------------- |
| `/`               | 从根节点的直接子元素         | `/html/body/div/h1` |
| `//`              | 从任意位置选择节点           | `//h1`              |
| `.`               | 当前节点下查找               | `./a` 与 `.//a`     |
| `[n]`             | 选择第 n 个元素              | `//p[2]`            |
| `[last()]`        | 选择最后一个元素             | `//p[last()]`       |
| `[@attr]`         | 选择有该属性的元素           | `//p[@color]`       |
| `[@attr='value']` | 选择该属性值等于指定值的元素 | `//p[@color='red']` |
| `*`               | 匹配任何元素节点             | `//body/div/*`      |
| `@*`              | 匹配元素的任何属性           | `//body/div/a/@*`   |
| `text()`          | 获取文本内容                 | `//div/p/text()`    |

```html
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>仙逆人物志 - 修真世界</title>
</head>

<body>
    <div>
        <h1>Python</h1>
        <p>一门简介、快速、易用的编程语言。</p>
        <p>人生苦短，我用Python。</p>
        <p color="red">AI大模型开发、AI智能应用开发。</p>
        <a href="https://www.itcast.cn">黑马程序员</a>
    </div>
</body>
</html>
```





## CSV

（Comma‑Separated Values，逗号分隔值），是一种简单、通用的文本文件格式，用于存储表格数据，可以直接使用 Excel 打开

```python
with open("resources/01.csv", "w", encoding="utf-8") as f:
    f.write("姓名,年龄,性别,爱好\n")
    f.write("王林,29,男,'Python,Java'\n")
    f.write("红蝶,18,女,Java\n")
```



**代码操作**

Python官方提供了操作csv文件的第三方库

```python
import csv

# 写
with open("csv_data/02.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["姓名", "年龄", "性别", "爱好"])
    writer.writeheader()  # 写入表头
    writer.writerow({"姓名": "小王", "年龄": 18, "性别": "男", "爱好": "football,Java"}) # 写入数据
    writer.writerow({"姓名": "小李", "年龄": 18, "性别": "女", "爱好": "Python"})
    writer.writerow({"姓名": "小张", "年龄": 18, "性别": "男", "爱好": "C++"})
    writer.writerow({"姓名": "涛哥", "年龄": 19, "性别": "男", "爱好": "Python,Java"})

# 读
with open("csv_data/02.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```





## 案例

### 基本查询

```python
import requests
import csv
from lxml import html

# 常量
MOVIE_LIST_FILE = "csv_data/movies.csv"
TMDB_BASE_URL = "https://www.themoviedb.org"
TMDB_TOP_URL = "https://www.themoviedb.org/movie/top-rated"

# 保存电影数据，保存为 csv 文件
def save_all_movies(all_movies):
    with open(MOVIE_LIST_FILE, "w", newline="", encoding="utf-8") as csvfile:
        fieldnames = ["电影名", "年份", "上映时间", "类型", "时长", "评分", "语言", "导演", "作者", "宣传语", "简介"]
        writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(all_movies)


# 获取电影详情
def get_movie_info(movie_info_url):
    # 1. 发送请求，获取电影详情数据
    movie_response = requests.get(movie_info_url, timeout=60)

    # 2. 解析数据，获取电影详情
    movie_doc = html.fromstring(movie_response.text)

    movie_names = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/h2/a/text()")  # 电影名称
    movie_years = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/h2/span/text()")  # 上映年份
    movie_dates = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[2]/text()")  # 上映时间
    movie_tags = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[3]/a/text()")  # 类型
    movie_cost_times = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[4]/text()")  # 时长
    movie_scores = movie_doc.xpath("//*[@id='consensus_pill']/div/div[1]/div/div/@data-percent")  # 评分
    movie_languages = movie_doc.xpath("//*[@id='media_v4']/div/div/div[2]/div/section/div[1]/div/section[1]/p[3]/text()")  # 语言
    movie_directors = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[3]/ol/li[1]/p[1]/a/text()")  # 导演
    movie_authors = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[3]/ol/li[2]/p[1]/a/text()")  # 作者
    movie_slogans = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[3]/h3[1]/text()")  # 宣传语
    movie_descriptions = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[3]/div/p/text()")  # 简介

    # 3. 返回电影详情 - 字典
    movie_info = {
        "电影名": movie_names[0].strip() if movie_names else '',
        "年份": movie_years[0].strip() if movie_years else '',
        "上映时间": movie_dates[0].strip() if movie_dates else '',
        "类型": ",".join(movie_tags) if movie_tags else '',
        "时长": movie_cost_times[0].strip() if movie_cost_times else '',
        "评分": movie_scores[0].strip() if movie_scores else '',
        "语言": movie_languages[0].strip() if movie_languages else '',
        "导演": ",".join(movie_directors) if movie_directors else '',
        "作者": ",".join(movie_authors) if movie_authors else '',
        "宣传语": movie_slogans[0].strip() if movie_slogans else '',
        "简介": movie_descriptions[0].strip() if movie_descriptions else ''
    }
    return movie_info


# 主函数，定义核心逻辑
def main():
    # 1.发送请求，获取高分电影榜单数据
    response = requests.get(TMDB_TOP_URL, timeout=60)

    # 2.解析数据，获取电影列表
    document = html.fromstring(response.text)
    movie_list = document.xpath("//div[@class='media-list-results contents']/div")

    # 3.遍历电影列表，获取电影详情
    all_movies = []
    for movie in movie_list:
        movie_urls = movie.xpath("./div/div/a/@href")
        if movie_urls:
            # 电影详情的url
            movie_info_url = TMDB_BASE_URL + movie_urls[0]
            # 发送请求，获取电影详情数据
            movie_info = get_movie_info(movie_info_url)
            all_movies.append(movie_info)

    # 4.保存数据，保存为 csv 文件
    save_all_movies(all_movies)

if __name__ == '__main__':
    main()
```



### 分页查询

每次加载，页面通过调用POST接口来获取后面的电影数据

一次20个数据

![image-20260929212920717](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260929212920717.png)



点击可查看接口的网址及请求体

![image-20260929213133325](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260929213133325.png)

![image-20260929213150251](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260929213150251.png)



循环 + 更改网址和请求方式 + 更改请求体（page = {i}）

```python
def main():
    all_movies = []
    for i in range(1, 6):
        # 1.发送请求，获取高分电影榜单数据
        if i == 1:
            response = requests.get(TMDB_TOP_URL, timeout=60)
        else:
            response = requests.post(TMDB_TOP_PAGE_URL, data=f"air_date.gte=&air_date.lte=&certification=&certification_country=CN&debug=&first_air_date.gte=&first_air_date.lte=&include_adult=false&include_softcore=false&latest_ceremony.gte=&latest_ceremony.lte=&page={i}&primary_release_date.gte=&primary_release_date.lte=&region=&release_date.gte=&release_date.lte=2027-03-29&show_me=everything&sort_by=vote_average.desc&vote_average.gte=0&vote_average.lte=10&vote_count.gte=300&vote_count.lte=&watch_region=CN&with_genres=&with_keywords=&with_networks=&with_origin_country=&with_original_language=&with_watch_monetization_types=&with_watch_providers=&with_release_type=&with_runtime.gte=0&with_runtime.lte=400&view=&discover_preset=top-rated", timeout=60)

        # 2.解析数据，获取电影列表
        document = html.fromstring(response.text)
        movie_list = document.xpath("//div[@class='media-list-results contents']/div")

        # 3.遍历电影列表，获取电影详情
        for movie in movie_list:
            movie_urls = movie.xpath("./div/div/a/@href")
            if movie_urls:
                # 电影详情的url
                movie_info_url = TMDB_BASE_URL + movie_urls[0]
                # 发送请求，获取电影详情数据
                movie_info = get_movie_info(movie_info_url)
                all_movies.append(movie_info)

    # 4.保存数据，保存为 csv 文件
    save_all_movies(all_movies)
```





### 优化

获取的数据中有些不为null的内容获取时变成了null

![image-20260929220446646](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260929220446646.png)



原因是前端页面中个别标签的布局没有遵从布局规范，我们之前xpath里面的数组下标是硬编码，所以会爬取失败

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260929220706265.png" alt="image-20260929220706265" style="zoom:50%;" />

```python
movie_dates = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[2]/text()")  # 上映时间

movie_tags = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[3]/a/text()")  # 类型

movie_cost_times = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[4]/text()")  # 时长
```



解决方案也很简单，把下标改为依照属性来查找即可

```python
movie_dates = movie_doc.xpath("//[@id='original_header']/div[2]/section/div[1]/div/span[@class='release']/text()")  # 上映时间

movie_tags = movie_doc.xpath("//[@id='original_header']/div[2]/section/div[1]/div/span[@class='genres']/a/text()")  # 类型

movie_cost_times = movie_doc.xpath("//*[@id='original_header']/div[2]/section/div[1]/div/span[@class='runtime']/text()")  # 时长
```





## 正则表达式

正则表达式（Regular Expression）是一种由特定语法规则组成的文本模式，用来描述、匹配字符串中符合特定规则的字符序列

就相当于一种模式匹配工具，允许用户通过简介的语法进行复杂文本的搜索、匹配、提取和替换工作。

```python
import re

s1 = "18809090000是我的手机号，你记住了吗？我的另一个手机号是18800008888，两个QQ号分别是155998992 和 18809091293821 你记住了吗?"
s2 = "我的手机号是18809090000，你记住了吗？我的另一个手机号是18800008888，两个QQ号分别是155998992 和 18809091293821 你记住了吗?"

# match - 从字符串的开头开始匹配(匹配第一个匹配项) ----> Match 对象
# result = re.match(r"1[3-9]\d{9}", s1)
# print(result.group()) # 获取到匹配的结果
# print(result.span()) # 获取匹配项的索引
# print(result.start()) # 获取匹配项的开始索引
# print(result.end()) # 获取匹配项的结束索引

# search - 从任意位置开始，搜索第一个匹配项 ----> Match 对象
# result = re.search(r"1[3-9]\d{9}", s2)
# print(result.group()) # 获取到匹配的结果
# print(result.span()) # 获取匹配项的索引
# print(result.start()) # 获取匹配项的开始索引
# print(result.end()) # 获取匹配项的结束索引

# findall - 从任意位置开始，搜索所有匹配项 ---> list
result = re.findall(pattern=r"1[3-9]\d{9}", s2)
print(result)
```



### 语法

正则表达式的写法多种多样，具体的语法如下：

| 表达式     | 描述                                            | 表达式  | 描述                                 |
| ---------- | ----------------------------------------------- | ------- | ------------------------------------ |
| 普通字符   | 字母、数字、汉字及大多数字符，直接匹配自身      | `*`     | 出现任意次（0 次或无数次）           |
| `.`        | 匹配任意一个字符 (除`\n`)                       | `+`     | 至少出现 1 次（1 次或无数次）        |
| `\d`       | 匹配数字 0‑9                                    | `?`     | 至多出现一次（0 次或 1 次）          |
| `\D`       | 匹配非数字                                      | `{m}`   | 出现 m 次                            |
| `\w`       | 匹配单词字符，即 a‑z、A‑Z、0‑9、_、其他语言字符 | `{m,}`  | 至少出现 m 次                        |
| `\W`       | 匹配非单词字符                                  | `{m,n}` | 出现 m 到 n 次                       |
| `[aeiou]`  | 匹配其中的任何单个字符                          | `|`     | 或的意思，匹配左右任意一个表达式     |
| `[^aeiou]` | 求反，匹配不在字符列表中的任何单个字符          | `()`    | 分组，将括号里的多个字符视为一个单元 |
| `[0‑5]`    | 表示范围                                        | `^`     | 匹配字符串开头                       |
|            |                                                 | `$`     | 匹配字符串结尾                       |







# 数据分析

**数据分析**：从一堆看似杂乱的数据中，通过数据清洗、分析、可视化等手段，找出有价值的信息和结论，从而帮我们解决实际的问题（如：用户订单数据的分析、电影榜单数据分析、学校学生成绩分析等）。

![image-20260930161653284](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930161653284.png)



## Jupyter Notebook

Jupyter Notebook 是一个基于 Web 网页的、交互式的编程笔记本，让你可以把代码、运行结果、图表和笔记全部都放在一个文件里（在数据分析、机器学习、教学和科研等领域的数据实验室）

![image-20260930162407574](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930162407574.png)

可以直接在Pycharm中创建jupyter notebook文件：

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930163133505.png" alt="image-20260930163133505" style="zoom:67%;" />



### 渲染规则

Jupyter 的渲染规则是：

- **一个单元格的最后一个表达式**（不是语句）的值，会被自动显示出来





## Pandas

### 介绍

● Pandas 是一个功能强大的结构化数据分析的工具集，底层是基于 Numpy 构建的，无论是在数据分析领域、还是大数据开发场景中都有显著的优势。

● 官网：https://pandas.pydata.org 

● 核心：DataFrame（类似表格）、Series（类似表格中的一列）

![image-20260930165143052](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930165143052.png)



### 入门程序

需求：基于 Pandas 统计班级学员的各科成绩的最高分、最低分、平均分。 

准备：pip install pandas==2.3.3

```python
import pandas as pd

df1 = pd.DataFrame([
    {'姓名': '张三', '语文': 85, '数学': 92, '英语': 78},
    {'姓名': '李四', '语文': 78, '数学': 88, '英语': 95},
    {'姓名': '王五', '语文': 92, '数学': 96, '英语': 89},
    {'姓名': '赵六', '语文': 85, '数学': 90, '英语': 90},
    {'姓名': '孙七', '语文': 72, '数学': 59, '英语': 66},
    {'姓名': '周八', '语文': 80, '数学': 76, '英语': 68},
    {'姓名': '吴九', '语文': 85, '数学': 85, '英语': 85},
    {'姓名': '郑十', '语文': 57, '数学': 68, '英语': 49}
])

print(f"最高分：{df1['语文'].max()}，最低分：{df1['语文'].min()}，平均分：{df1['语文'].mean()}")
print(f"最高分：{df1['数学'].max()}，最低分：{df1['数学'].min()}，平均分：{df1['数学'].mean()}")
print(f"最高分：{df1['英语'].max()}，最低分：{df1['英语'].min()}，平均分：{df1['英语'].mean()}")

df1
```





### DataFrame

#### 构建

构建 DataFrame 的方式有很多，主要方式如下：

```python
df1 = pd.DataFrame([
    {'姓名': '张三', '语文': 85, '数学': 92, '英语': 78},
    {'姓名': '李四', '语文': 78, '数学': 88, '英语': 95},
    {'姓名': '王五', '语文': 92, '数学': 96, '英语': 89}
])

df2 = pd.DataFrame({
    '姓名': ['张三', '李四', '王五'],
    '语文': [85, 78, 92],
    '数学': [92, 88, 96],
    '英语': [78, 95, 89]
})

df3 = pd.DataFrame([
    ('张三', 85, 92, 78),
    ('李四', 78, 88, 95),
    ('王五', 92, 96, 89)
], columns=['姓名', '语文', '数学', '英语'])

df4 = pd.DataFrame([
    ['张三', 85, 92, 78],
    ['李四', 78, 88, 95],
    ['王五', 92, 96, 89]
], columns=['姓名', '语文', '数学', '英语'], index=['a', 'b', 'c'])
```



#### 属性

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930202859871.png" alt="image-20260930202859871" style="zoom:50%;" />

```python
# DataFrame 常见属性 - index , columns , values, size , dtypes , shape
df4.index.tolist() # index ：索引
df4.columns.tolist() # columns ：列名
df4.values.tolist() # values ：值
df4.size # size ：元素个数
df4.dtypes # dtypes ：数据类型
df4.shape # shape ：维度(行, 列)
```





### Series

#### 构建

构建 Series 的方式有很多，主要方式如下：

```python
s = pd.Series([10, 20, 30, 40, 50])

s = pd.Series((10, 20, 30, 40, 50), index=['a', 'b', 'c', 'd', 'e'])

s = pd.Series({'a': 10, 'b': 20, 'c': 30, 'd': 40, 'e': 50})

s = df1['语文']

s = df1['数学']
```



#### 属性

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930203826271.png" alt="image-20260930203826271" style="zoom:50%;" />

```python
# Series 常见属性 - index , values, size , dtype , shape
s3.index.tolist() # index ：索引
s3.values.tolist() # values ：值
s3.size # size ：元素个数
s3.dtype # dtype ：数据类型
s3.shape # shape ：维度(行, )
```





## 数据读取与写入

基于 Pandas 中提供的 API，可以很方便的各类数据文件（csv、Excel、数据库、网络数据等）的读取和写入

![image-20260930210726721](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260930210726721.png)

```python
import pandas as pd

df = pd.read_csv('../data/sales.csv', usecols=['订单日期', '产品类别', '销售数量', '单价', '客户所在城市', '支付方式'])
df['销售额'] = df['销售数量'] * df['单价']
df.head(20).to_csv('../data/sales_02.csv', index=False)
```



### Pandas 常用读取 API

| 读取函数              | 文件 / 数据源格式              | 说明                                               |
| --------------------- | ------------------------------ | -------------------------------------------------- |
| `pd.read_excel()`     | Excel（`.xlsx`/`.xls`/`.ods`） | 读取 Excel 表格，需要额外安装依赖库pandas          |
| `pd.read_json()`      | `.json`                        | 读取 json 格式数据文件                             |
| `pd.read_html()`      | 网页 HTML                      | 提取网页里的表格，返回 DataFrame 列表              |
| `pd.read_fwf()`       | 固定宽度文本                   | 没有分隔符、按列宽度划分的文本文件                 |
| `pd.read_sql()`       | 数据库                         | 直接读取 SQL 查询结果，支持 MySQL、SQLite 等数据库 |
| `pd.read_pickle()`    | `.pkl`                         | pandas 序列化二进制文件，读写速度快pandas          |
| `pd.read_parquet()`   | `.parquet`                     | 列式存储二进制文件，大数据场景常用                 |
| `pd.read_orc()`       | `.orc`                         | 大数据 Hive 常用存储格式pandas                     |
| `pd.read_clipboard()` | 剪贴板                         | 读取电脑剪贴板复制的表格内容pandas                 |

简单示例

```python
import pandas as pd

df = pd.read_excel("data/sales.xlsx")     # 读Excel
df = pd.read_json("data/data.json")      # 读json
df = pd.read_sql("select * from table", conn) #读数据库
```





## 数据查看、选择及过滤

![image-20261012161506044](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261012161506044.png)



```python
df3 = pd.read_csv('data/sales.csv')

# 配置项，展示所有的数据
# pd.set_option('display.max_rows', None)

# 数据过滤 ---> df[filter]
# 1. 获取 销售数量 >= 10 的订单数据
df3[df3['销售数量'] >= 10]

# 2. 获取产品类别为 食品 或 图书 的订单数据
df3[df3['产品类别'].isin(['食品', '图书'])]

# 3. 获取 单价在100-200之间 的订单数据 ---> 范围: between ---> 默认包含边界(inclusive="left")
df3[df3['单价'].between(79, 199)]

# 4. 获取 销售数量 >= 8 , 并且 单价 >= 100 的订单数据 ---> 多条件(并且: & , 或者: |)
df3[(df3['销售数量'] >= 8) & (df3['单价'] >= 100)]

# 5. 获取 产品类别为 服装/食品 , 支付方式为 支付宝/微信支付 的订单数据
df3[(df3['产品类别'].isin(['服装', '食品'])) & (df3['支付方式'].isin(['支付宝', '微信支付']))]
```





## 数据清洗

**数据清洗**是指发现并纠正数据中可识别的错误的过程，包括处理缺失值、重复值、异常值，统一数据格式，保证数据的一致性

![image-20261012191154092](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261012191154092.png)



### 缺失值

```python
# 2.1 缺失值处理
df.isnull() # 查看缺失值

# 2.1.1 删除缺失值
df.dropna() # 删除缺失值所在行
df = df.dropna(axis=1) # 删除缺失值所在列

# 2.1.2 填充缺失值
df.fillna('--') # 填充缺失值
df.ffill() # 填充缺失值，填充上一行数据
df.bfill() # 填充缺失值，填充下一行数据
```



### 重复值

```python
# 2.2 重复值处理
# 2.2.1 查看重复值
df.duplicated()  # 查看重复值(所有的列的数据都重复)
df.duplicated(subset=['订单号'])  # 查看重复值(指定列的数据重复)

# 2.2.2 删除重复值
df.drop_duplicates(subset=['订单号'], keep=False)  # keep='last' 保留重复值最后一行; keep='first' 保留重复值第一行;
```



### 异常值

```python
# 2.3 异常值处理
# 2.3.1 查看异常值
df[df['单价'] <0]

# 2.3.2 删除异常值
df.drop(df[df['单价'] <0].index)

# 2.3.3 修复异常值
df['单价'] = df['单价'].abs() # 绝对值
```



### 数据格式处理

```python
# 2.4 数据格式处理
# 使用.str我们就可以调用原始字符串里面的方法
df['订单日期'] = df['订单日期'].str.replace('/','-')
```





## 数据排序

在进行数据排序时，有两种排序方式，分别是：升序和降序

而基于 Pandas 进行数据排序时，是可以按照多列进行排序的

多列排序：进行多个列排序时，会先按照第一列进行排序，第一列的值相同时，才会按照第二列进行排序

![image-20261012192724222](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261012192724222.png)

```python
# 2．排序

# 2.1 根据 销售数量 倒序排序
df.sort_values('销售数量', ascending=False)

# 2.2 根据 单价 升序排序
df.sort_values('单价', ascending=True)
df.sort_values('单价')

# 2.3 根据 单价 升序排序，价格一样，再根据 销售数量 倒序排序
df.sort_values(['单价', '销售数量'], ascending=[True, False])
# df.sort_values(['单价', '销售数量'], ascending=True)
```





## 数据分组

分组操作就是把数据按照某个特征分成不同的组，然后对每个组分别进行统计计算

![image-20261012194741143](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261012194741143.png)

```python
df['销售金额'] = df['单价'] * df['销售数量']

# 3．分组
# 3.1 根据 产品类别 分组，统计各个类别的 订单数量 - count
df.groupby('产品类别')['订单号'].count()

# 3.2 根据 产品类别 分组，统计各个类别的 销售数量 之和 - sum
df.groupby('产品类别')['销售数量'].sum()

# 3.3 根据 产品类别 分组，统计各个类别的 销售金额 之和 - sum
df.groupby('产品类别')['销售金额'].sum()

# 3.4 根据 产品类别 分组，统计各个类别的最低商品 单价 - min
df.groupby('产品类别')['单价'].min()

# 3.5 根据 产品类别 分组，统计各个类别的最高商品 单价 - max
df.groupby('产品类别')['单价'].max()

# 3.6 根据 产品类别 分组，统计各个类别的平均商品 单价 - mean
df.groupby('产品类别')['单价'].mean()

# 3.7 根据 产品类别 分组，统计各个类别的商品的 平均单价、最高单价、最低单价 - agg
df.groupby('产品类别')['单价'].agg(['mean', 'max', 'min'])
df.groupby('产品类别').agg({'单价': ['mean', 'max', 'min']})

# 3.8 根据 产品类别 分组，统计各个类别的商品的 销售数量 之和，销售金额 之和，平均 单价
df.groupby('产品类别').agg({'销售数量': 'sum', '销售金额': 'sum', '单价': 'mean'})
```







## Matplotlib

### 介绍

Matplotlib 是一个功能强大的数据可视化开源 Python 库，也是 Python 中使用的最多的图形绘图库，可以创建静态、动态、交互式的图表

官网：https://matplotlib.org

安装：`pip install matplotlib`



### 入门程序

注意x轴中数据数量要和y轴一致

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
y = [6, 2, 9, 8, 10, 1, 5, 4, 3, 7]

plt.plot(x, y)
plt.show()
```



### 图表详解

![image-20261012200432520](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261012200432520.png)
