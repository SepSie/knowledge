# 概述

我们作为javaEE开发工程师，将来在企业中开发时会涉及到很多的**数据库、中间件**等技术，比如MySQL、Redis、MQ等技术，而这些应用软件大多都是需要**安装在Linux系统中使用**的。我们做为开发人员，是需要通过远程工具连接Linux操作系统，然后来操作这些软件的。而且一些小公司，可能还需要我们自己在服务器上安装这些软件

Linux 是一套免费使用和自由传播的**操作系统**

![image-20260821104529276](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260821104529276.png)

## Linux系统版本

Linux 系统分为**内核版和发行版**

- 内核版
  - 由 Linux 核心团队开发、维护
  - 免费、开源
  - 负责控制硬件
- 发行版
  - 基于 Linux 内核版进行扩展
  - 由各个 Linux 厂商开发、维护
  - 有收费版本和免费版本
- Linux 系统发行版：
  - Ubuntu：以桌面应用为主，免费
  - RedHat：面向企业用户，收费
  - CentOS：RedHat 的社区版，免费
  - Fedora：功能完备、快速更新，免费
  - openSUSE：对个人完全免费、图形界面华丽
  - 红旗 Linux：北京中科红旗软件技术有限公司开发

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260821104704470.png" alt="image-20260821104704470" style="zoom: 50%;" />



# 远程连接

### 安装SSH服务

```bash
sudo apt install openssh-server
```

### 查看IP地址

```bash
ip addr
```

### XShell远程连接



# 目录结构

Linux 的目录结构是一个树型结构

Windows 系统可以拥有多个盘符，如 C 盘、D 盘、E 盘

Linux 没有盘符这个概念，只有一个根目录 /, 所有文件都在它下面

![image-20260816121627300](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816121627300.png)

## 路径

在 Linux 系统中，路径之间的层级关系，使用：/ 来表示

在 Windows 系统中，路径之间的层级关系，使用：\ 来表示



## Linux目录结构

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260821105430154.png" alt="image-20260821105430154" style="zoom:50%;" />

bin 存放二进制可执行文件

boot 存放系统引导时使用的各种文件

dev 存放设备文件

**etc 存放系统配置文件**

home 存放系统用户的文件

lib 存放程序运行所需的共享库和内核模块

opt 额外安装的可选应用程序包所放置的位置

**root 超级用户目录**

sbin 存放二进制可执行文件，只有 root 用户才能访问

tmp 存放临时文件

**usr 存放系统应用程序**

var 存放运行时需要改变数据的文件，例如日志文件



# 命令

## 基础格式

无论是什么命令，用于什么用途，在 Linux 中，命令有其通用的格式：

```bash
command [-options] [parameter]
```

- command：命令本身
- -options：[可选，非必填] 命令的一些选项，可以通过选项控制命令的行为细节
- parameter：[可选，非必填] 命令的参数，多数用于命令的指向目标等

语法中的`[]`，表示可选的意思

示例：

- ```bash
  ls -l /home/itheima
  ```

  ls 是命令本身， -l 是选项， /home/itheima 是参数

  - 意思是以列表的形式，显示 /home/itheima 目录内的内容

- ```bash
  cp -r test1 test2
  ```

  cp 是命令本身， -r 是选项， test1 和 test2 是参数

  - 意思是复制文件夹 test1 成为 test2



## ls

ls 命令的作用是列出目录下的内容，语法细节如下：

```bash
ls [-a -l -h] [Linux路径]
```

- -a -l -h 是**可选**的选项
- Linux 路径是此命令可选的参数

当不使用选项和参数，直接使用 ls 命令本体，表示：以平铺形式，列出当前工作目录下的内容



### HOME 目录

每一个用户在 Linux 系统的专属目录，默认在：/home/ 用户名

### 当前工作目录

Linux 命令行在执行命令的时候，需要一个工作目录，打开命令行程序（终端）默认设置工作目录在用户的 HOME 目录



### 选项

- -a 选项，可以展示出隐藏的内容
  - 以.开头的文件或文件夹默认被隐藏，需要‑a 才能显示出来
- -l 选项，以列表的形式展示内容，并展示更多细节
- -h 选项，需要和‑l 选项搭配使用，以更加人性化的方式显示文件的大小单位

**选项组合使用**

- 命令的选项是可以组合使用的，比如： ls -lah，等同于 ls -a -l -h



## cd

- cd 命令来自英文：**C**hange **D**irectory

- cd 命令可以切换当前工作目录，语法是：

  ```bash
  cd [Linux路径]
  ```

  - 没有选项，只有参数，表示目标路径
  - 使用参数，切换到指定路径
  - 不使用参数，切换工作目录到当前用户的 HOME



### 路径符号

- `.` ，当前目录
- `..` ，上一级目录
- `~` ，用户的家目录
- `-`，上一次的目录



## pwd

- pwd 命令来自英文：**P**rint **W**ork **D**irectory
- pwd 命令，没有选项，没有参数，直接使用即可
- 作用是：输出当前所在的工作目录



## mkdir

通过 mkdir 命令可以创建新的目录（文件夹）

mkdir 来自英文：Make Directory

语法：

```bash
mkdir [-p] Linux路径
```

- 参数必填，表示 Linux 路径，即要创建的文件夹的路径，相对路径或绝对路径均可
- -p 选项可选，表示**自动创建不存在的父目录**，适用于创建**连续多层级**的目录



## touch

- 用于创建一个新的文件
- 语法：`touch Linux路径`
- 参数必填，表示要创建的文件的路径，相对、绝对、特殊路径符都可以使用



## cat

- 用于查看文件内容
- 语法：`cat Linux路径`
- 参数必填，表示要查看的文件的路径，相对、绝对、特殊路径符都可以使用



## more

- 用于查看文件内容，可翻页查看
- 语法：`more Linux路径`
- 参数必填，表示要查看的文件的路径，相对、绝对、特殊路径符都可以使用
- 使用空格进行翻页，使用 q 退出查看



## cp

cp 命令可以用于复制文件 \ 文件夹，cp 命令来自英文单词：copy

语法：`cp [-r] 参数1 参数2`

- -r 选项，可选，用于复制文件夹使用，表示递归
- 参数 1，Linux 路径，表示被复制的文件或文件夹
- 参数 2，Linux 路径，表示要复制去的地方



## mv

mv 命令可以用于移动文件 \ 文件夹，mv 命令来自英文单词：move

语法：`mv 参数1 参数2`

- 参数 1，Linux 路径，表示被移动的文件或文件夹
- 参数 2，Linux 路径，表示要移动去的地方，**如果目标不存在，则进行改名**，确保目标存在



## rm

- 用于删除文件或文件夹
- 语法：`rm [-r -f] 参数1 参数2 ...... 参数N`
- -r 选项，可选，文件夹删除
- -f 选项，可选，用于强制删除（不提示，一般用于 root 用户）
- 参数，表示被删除的文件或文件夹路径，支持多个，空格隔开
- 参数也支持通配符 *，用以做模糊匹配



## which

- 查找命令的程序文件
- 语法：`which 要查找的命令`
- 无需选项，只需要参数表示查找哪个命令



## find

- 用于查找指定的文件

- 按文件名查找：

  ```bash
  find 起始路径 -name "被查找文件名"
  ```

  - 支持通配符

- 按文件大小查找：`find 起始路径 -size +|-n[kMG]`



## tar

- 作用：对文件进行打包、解包、压缩、解压
- 语法：tar [-zcxvf] fileName [files]
- 说明：
  - 包文件后缀为.tar 表示只是完成了打包，并没有压缩
  - 包文件后缀为.tar.gz 表示打包的同时还进行了压缩
- 选项：
  - -z: z 代表的是 gzip，通过 gzip 命令处理文件，gzip 可以对文件**压缩或者解压**
  - -c: c 代表的是 create，即创建新的包文件
  - -x: x 代表的是 extract，实现从包文件中还原文件
  - -v: v 代表的是 verbose，显示命令的执行过程
  - -f: f 代表的是 file，用于指定包文件的名称

**示例：**

打包：

- `tar -cvf hello.tar hello`  将当前目录下所有文件打包，打包后的文件名为 hello.tar
- `tar -zcvf hello.tar.gz hello` 将当前目录下所有文件打包并压缩，打包后的文件名为 hello.tar.gz

解包：

- `tar -xvf hello.tar`  将 hello.tar 文件进行解包，并将解包后的文件放在当前目录
- `tar -zxvf hello.tar.gz`  将 hello.tar.gz 文件进行解压，并将解压后的文件放在当前目录
- `tar -zxvf hello.tar.gz -C /usr/local`  将 hello.tar.gz 文件进行解压，解压到指定的 /usr/local 目录中

一般常用选项组合 `-zcvf` 和 `-zxvf` 进行压缩和解压缩



**.gz与.xz**

假设你要解压的文件分别叫做 `file.tar.gz` 和 `file.tar.xz`：

**1. 解压 `.tar.gz` 或 `.tgz` (gzip格式)**

```bash
tar -zxvf file.tar.gz
```

这里的 **`-z`** 告诉 tar，需要通过 gzip 来解压。

**2. 解压 `.tar.xz` (xz格式)**

```bash
tar -Jxvf file.tar.xz
```

这里的 **`-J`** 告诉 tar，需要通过 xz 来解压。

------

更省心的方法：让 tar 自动识别

其实，**完全不需要记这些字母**。现代版本的 `tar` 支持一个万能的参数 **`-a`** 或者干脆**不加压缩参数**，它能根据文件后缀名自动调用对应的解压程序。

你可以直接用下面任意一种方式，两种格式都能解压：

- **方法一（推荐）**：不加 `-z` 或 `-J`，只保留 `-xvf`

  ```bash
  tar -xvf file.tar.gz   # 自动识别
  tar -xvf file.tar.xz   # 自动识别
  ```

- **方法二**：使用 `-a` 参数（自动模式）

  ```bash
  tar -axvf file.tar.gz
  tar -axvf file.tar.xz
  ```



## grep

- 从文件中通过关键字过滤文件行
- 语法：`grep [-n] 关键字 文件路径`
- 选项 - n，可选，表示在结果中显示匹配的行的行号。
- 参数，关键字，必填，表示过滤的关键字，建议使用 " " 将关键字包围起来
- 参数，文件路径，必填，表示要过滤内容的文件路径，可作为**管道符的输入**



## wc

- 命令统计文件的行数、单词数量、字节数、字符数等
- 语法：`wc [-c -m -l -w] 文件路径`
- 不带选项默认统计：行数、单词数、字节数
- -c 字节数、-m 字符数、-l 行数、-w 单词数
- 参数，被统计的文件路径，可作为**管道符的输入**



## 管道符 |

- 将管道符左边命令的结果，作为右边命令的输入



## echo

- 可以使用 echo 命令在命令行内输出指定内容
- 语法：`echo 输出的内容`
- 无需选项，只有一个参数，表示要输出的内容，复杂内容可以用 "" 包围



## ` 反引号符

- 被 ` 包围的内容，会被作为命令执行，而非普通字符



## 重定向符

- `>`，将左侧命令的结果，**覆盖**写入到符号右侧指定的文件中
- `>>`，将左侧命令的结果，**追加**写入到符号右侧指定的文件中



## tail

- 查看文件尾部内容，并可以持续跟踪
- 语法：`tail [-f -num] Linux路径`
- `-f`: 持续跟踪，`-num`: 启动的时候查看尾部多少行，默认 10
- Linux 路径，表示被查看的文件



## apt

Linux 系统的应用商店，在命令行模式下是： apt 命令

通过这个命令可以联网安装软件

语法：

```bash
apt install | remove 程序名 [-y]
# 安装
apt install 程序名 [-y]
# 卸载
apt remove 程序名 [-y]
```

必须联网

- install 安装程序
- remove 删除程序
- -y 可选，表示不要提示直接执行

此命令**需要 root 权限**，普通用户无权执行。

解决方式:

1. 通过 `sudo su -` 切换到 root 用户执行

2. 通过 

   ```bash
   sudo apt install xxx
   ```

    以 root 权限执行这个命令

   - sudo 表示不切换用户，但是此命令以 root 身份执行



## yum

Linux 系统的应用商店（**Red Hat 系列**），在命令行模式下是：`yum` 命令

通过这个命令可以联网安装软件

语法：

```bash
yum install | remove | update 程序名 [-y]
# 安装
yum install 程序名 [-y]
# 卸载
yum remove 程序名 [-y]
# 更新
yum update 程序名 [-y]
```

必须联网

- install 安装程序
- remove 删除程序
- update 更新程序
- -y 可选，表示不要提示直接执行

此命令**需要 root 权限**，普通用户无权执行。

解决方式：

1. 通过 `sudo su -` 切换到 root 用户执行

2. 通过

   ```bash
   sudo yum install xxx
   ```

   以 root 权限执行这个命令

   - sudo 表示不切换用户，但是此命令以 root 身份执行

------

### ⚠️ yum 与 apt 的主要区别

| 特性         | apt (Debian/Ubuntu)    | yum (CentOS/RHEL)                                  |
| :----------- | :--------------------- | :------------------------------------------------- |
| 搜索软件     | `apt search 关键字`    | `yum search 关键字`                                |
| 查看已安装   | `apt list --installed` | `yum list installed`                               |
| 更新所有软件 | `apt upgrade`          | `yum update`（注意：不带软件名时表示更新整个系统） |
| 清理缓存     | `apt clean`            | `yum clean all`                                    |

> **注意**：在新版 CentOS 8+ / RHEL 8+ / Fedora 中，`yum` 已被 `dnf` 替代，但 `yum` 命令通常仍作为软链接保留，用法基本一致。也可以直接使用 `dnf` 替代 `yum`。



## vi\vim 编辑器

### 介绍

vi\vim 是 visual interface 的简称，是 Linux 中最经典的文本编辑器

同图形化界面中的 文本编辑器一样，vi 是命令行下对文本文件进行编辑的绝佳选择。

vim 是 vi 的加强版本，兼容 vi 的所有指令，不仅能编辑文本，而且还具有 shell 程序编辑的功能，可以不同颜色的字体来辨别语法的正确性，极大方便了程序的设计和编辑性。



### 三种工作模式

#### 命令模式（Command mode）

命令模式下，所敲的按键编辑器都理解为命令，以命令驱动执行不同的功能。

此模型下，不能自由进行文本编辑。

#### 输入模式（Insert mode）

也就是所谓的编辑模式、插入模式。

此模式下，可以对文件内容进行自由编辑。

#### 底线命令模式（Last line mode）

以 `:` 开始，通常用于文件的保存、退出。

------

#### 模式切换简图

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260816203752651.png" alt="image-20260816203752651" style="zoom:50%;" />

- `vi filename` → 进入**命令模式**
- 输入 `i/a/o` → 进入**输入模式**
- `ESC`键 → 从输入模式回到命令模式
- 输入 `:` → 从命令模式进入**底线命令模式**
- `:wq` → 保存退出



### 命令模式切换输入模式命令

|   模式   | 命令 |                描述                 |
| :------: | :--: | :---------------------------------: |
| 命令模式 |  i   |     在当前光标位置进入输入模式      |
| 命令模式 |  a   |  在当前光标位置 之后 进入输入模式   |
| 命令模式 |  I   |    在当前行的开头，进入输入模式     |
| 命令模式 |  A   |    在当前行的结尾，进入输入模式     |
| 命令模式 |  o   |    在当前光标下一行进入输入模式     |
| 命令模式 |  O   |    在当前光标上一行进入输入模式     |
| 输入模式 | esc  | 任何情况下输入 esc 都能回到命令模式 |

### 命令模式快捷键

|   模式   |      命令      |                描述                 |
| :------: | :------------: | :---------------------------------: |
| 命令模式 |     上、k      |            向上移动光标             |
| 命令模式 |     下、j      |            向下移动光标             |
| 命令模式 |     左、h      |            向左移动光标             |
| 命令模式 |     右、l      |            向后移动光标             |
| 命令模式 |       0        |       移动光标到当前行的开头        |
| 命令模式 |       $        |       移动光标到当前行的结尾        |
| 命令模式 |  pageup(PgUp)  |              向上翻页               |
| 命令模式 | pagedown(PgDn) |              向下翻页               |
| 命令模式 |       /        |            进入搜索模式             |
| 命令模式 |       n        |            向下继续搜索             |
| 命令模式 |       N        |            向上继续搜索             |
| 命令模式 |       dd       |        删除光标所在行的内容         |
| 命令模式 |      ndd       | n 是数字，表示删除当前光标向下 n 行 |
| 命令模式 |       yy       |             复制当前行              |
| 命令模式 |      nyy       |  n 是数字，复制当前行和下面的 n 行  |
| 命令模式 |       p        |           粘贴复制的内容            |
| 命令模式 |       u        |              撤销修改               |
| 命令模式 |    ctrl + r    |            反向撤销修改             |
| 命令模式 |       gg       |              跳到首行               |
| 命令模式 |       G        |              跳到行尾               |
| 命令模式 |       dG       |     从当前行开始，向下全部删除      |
| 命令模式 |      dgg       |     从当前行开始，向上全部删除      |
| 命令模式 |       d$       |  从当前光标开始，删除到本行的结尾   |
| 命令模式 |       d0       |  从当前光标开始，删除到本行的开头   |

### 底线命令模式

在命令模式内，输入`:`，即可进入底线命令模式，支持如下命令：

|     模式     |    命令    |     描述     |
| :----------: | :--------: | :----------: |
| 底线命令模式 |    :wq     |  保存并退出  |
| 底线命令模式 |     :q     |    仅退出    |
| 底线命令模式 |    :q!     |   强制退出   |
| 底线命令模式 |     :w     |    仅保存    |
| 底线命令模式 |  :set nu   |   显示行号   |
| 底线命令模式 | :set paste | 设置粘贴模式 |





## 开放端口

```bash
# 开放 3306 端口
sudo firewall-cmd --permanent --add-port=3306/tcp

# 重新加载防火墙规则
sudo firewall-cmd --reload

# 查看已开放的端口
sudo firewall-cmd --list-ports
```





# Linux软件安装

## 安装方式介绍

**二进制发布包安装**

软件已经针对具体平台编译打包发布，只要解压，修改配置即可

**rpm 安装**

软件已经按照 **redhat** 的包管理规范进行打包，使用 rpm 命令进行安装，**不能自行解决库依赖问题**

**yum 安装**

一种在线软件安装方式，本质上还是 rpm 安装，自动下载安装包并安装，安装过程中**自动解决库依赖问题**

**源码编译安装**

软件以源码工程的形式发布，需要自己编译打包



## 安装 JDK

### 操作步骤

1、使用 XShell 自带的上传工具将 jdk 的二进制发布包上传到 Linux，如 jdk‑17.0.10_linux‑x64_bin.tar.gz

2、解压安装包，命令为 `tar -zxvf jdk-17.0.10_linux-x64_bin.tar.gz -C /usr/local`

3、配置环境变量，使用 vim 命令修改 /etc/profile 文件，在文件末尾加入如下配置

```bash
export JAVA_HOME=/usr/local/jdk-17.0.10
export PATH=$JAVA_HOME/bin:$PATH
```

4、重新加载 profile 文件，使更改的配置立即生效，命令为 `source /etc/profile`

5、检查安装是否成功，命令为 `java -version`



### 可能出现的问题

系统的openjdk覆盖了自己的配置，可以将 JDK 17 注册到 alternatives 中并配置优先级解决

```bash
# 1. 注册 JDK 17 到 alternatives（设置高优先级 2000，高于 OpenJDK 8 的 1800242）
[root@localhost ~]# alternatives --install /usr/bin/java java /usr/local/jdk-17.0.10/bin/java 2000

# 2. 同时注册 javac（可选但推荐）
[root@localhost ~]# alternatives --install /usr/bin/javac javac /usr/local/jdk-17.0.10/bin/javac 2000

# 3. 切换到 JDK 17
[root@localhost ~]# alternatives --config java

There are 3 programs which provide 'java':

  Selection    Command
-----------------------------------------------
*  1           /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.251-2.6.21.1.el7.x86_64/jre/bin/java
   2           /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.242.b08-1.el7.x86_64/jre/bin/java
   3           /usr/local/jdk-17.0.10/bin/java

Enter to keep the current selection[+], or type selection number: 3

# 4. 验证
[root@localhost ~]# java -version
java version "17.0.10" 2024-01-16 LTS
```





## 安装MySQL

### 准备工作

在安装MySQL数据库之前，我们需要先检查一下当前Linux系统中，是否安装的有MySQL的相关服务（很多linux安装完毕之后，自带了低版本的mysql的依赖包），如果有，先需要卸载掉，然后再进行安装。

A. 通过rpm相关指令，来**查询**当前系统中是否存在已安装的mysql软件包，执行指令如下：

- `rpm -qa`                                  查询当前系统中安装的所有软件
- `rpm -qa | grep mysql`            查询当前系统中安装的名称带mysql的软件
- `rpm -qa | grep mariadb`        查询当前系统中安装的名称带mariadb的软件

通过rpm -qa 查询到系统通过rpm安装的所有软件，太多了，不方便查看，所以我们可以通过管道符 | 配合着grep进行过滤查询。

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=NWIzNzllNTNiYmRiMjlmZjRkYTk1ZGU5OTcwMDZjNmRfYXB4SGd3VXNJMExpb29MWWZjSjh6VmRHRXR1YllhYkhfVG9rZW46QUJhTWJERTM0b0ZyU254UUdpSGNabHJ1bjNiXzE3ODczODg5ODI6MTc4NzM5MjU4Ml9WNA&add_watermark=true&scene_type=CCM)

通过查询，我们发现在当前系统中**存在mariadb数据库，是CentOS7中自带的**，而这个数据库**和MySQL数据库是冲突的**，所以要想保证MySQL成功安装，需要卸载mariadb数据库。

**RPM：**全称为 Red-Hat Package Manager，RPM软件包管理器，是红帽Linux用于管理和安装软件的工具



B. 通过 rpm 相关指令，来卸载对应的组件，执行指令如下：

在rpm中，卸载软件的语法为：`rpm -e --nodeps 软件名称`

那么，我们就可以通过指令，卸载 mariadb，具体指令为： `rpm -e --nodeps mariadb-libs-5.5.60-1.el7_5.x86_64`

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=ZmYzZDMyZWQyMDU2NTliOTk1YzUyOTM3ZWNlYmIyMDZfN2Z4bWNnOU0xUE1VTVRpQ2EwekNtWmNLTXhhbm1UUHFfVG9rZW46V1g4NWI5Vm81b0c3SUx4UUNRbmNTbGFzbjhlXzE3ODczODg5ODI6MTc4NzM5MjU4Ml9WNA&add_watermark=true&scene_type=CCM)

我们看到执行完毕之后， 再次查询 mariadb，就查不到了，因为已经被成功卸载了。



### 解压

执行如下指令 解压到 当前目录: 

```bash
tar -xvf mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz
```

将解压后的文件夹移动到 /usr/local 目录下， 并改名为 mysql

```Shell
mv mysql-8.0.30-linux-glibc2.12-x86_64 /usr/local/mysql

cd /usr/local/mysql
```

**配置系统环境变量**

配置MySQL的环境变量, 通过vi编辑器编辑 `/etc/profile` 文件, 在尾部追加:

```Shell
export MYSQL_HOME=/usr/local/mysql
export PATH=$MYSQL_HOME/bin:$PATH
```

并执行如下指令, 注册MySQL为系统服务:

```Shell
cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql
chkconfig --add mysql
```

**初始化数据库**

```Shell
#创建一个用户组, 组名就叫mysql
groupadd mysql

#创建一个系统用户 mysql, 并归属于用户组 mysql 
useradd -r -g mysql -s /bin/false mysql
#初始化mysql
mysqld --initialize --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data
```

执行上述指令时, 会输入如下日志，在日志中就输出了MySQL中root用户的一个临时密码【**记得复制出来，记录下来**】： 

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=ZWMzZTVkZjYwMDJkNzZjOTZkNjhiMDU5YWIwMDFkYThfa2ZPMXFQeWRzVks5Q1Z1MDdrdzB1UXFFR3FVb2JHM3NfVG9rZW46TDc5dmI1V0hZb1dOQnF4a2NiZWNoc2NybmFkXzE3ODczODk4ODI6MTc4NzM5MzQ4Ml9WNA&add_watermark=true&scene_type=CCM)



### 启动MySQL

A. 启动MySQL服务

```Shell
systemctl start mysql
```

B. 通过命令, 登录MySQL

```Shell
#xxxxx 代表上述生成的root的临时密码
mysql -uroot -pxxxxx
```



### 配置MySQL

A. 修改root用户的密码

```Shell
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
```

**注意: 这个root账号仅仅能够在本机**localhost上访问，我们在windows上是无法访问的。如果需要在window上或其他服务器上也能远程访问，需要创建一个账号，用于远程访问

B. 创建账号, 并授权远程访问

```Shell
CREATE USER 'root'@'%' IDENTIFIED BY '1234';

GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';

FLUSH PRIVILEGES;
```

我们已经开启了MySQL的远程访问的权限，为什么还是连接不上MySQL服务器呢？？ 

这是因为Linux系统的防火墙，将我们的访问拦截了



### 防火墙操作

Linux系统安装完毕后，系统启动时，防火墙自动启动，防火墙拦截了所有端口的访问。接下来我们就需要学习一下，如何操作防火墙，具体指令如下： 

| 操作                         | 指令                                                         | 备注             |
| ---------------------------- | ------------------------------------------------------------ | ---------------- |
| 查看防火墙状态               | systemctl status firewalld / firewall-cmd --state            |                  |
| 暂时关闭防火墙               | systemctl stop firewalld                                     |                  |
| 永久关闭防火墙(禁用开机自启) | systemctl disable firewalld                                  | 下次启动,才生效  |
| 暂时开启防火墙               | systemctl start firewalld                                    |                  |
| 永久开启防火墙(启用开机自启) | systemctl enable firewalld                                   | 下次启动,才生效  |
| 开放指定端口                 | firewall-cmd --zone=public --add-port=8080/tcp --permanent   | 需要重新加载生效 |
| 关闭指定端口                 | firewall-cmd --zone=public --remove-port=8080/tcp --permanent | 需要重新加载生效 |
| 立即生效(重新加载)           | firewall-cmd --reload                                        |                  |
| 查看开放端口                 | firewall-cmd --zone=public --list-ports                      |                  |

注意： 要想在windows上能够访问MySQL，需要开放防火墙的3306端口  或者 直接关闭防火墙 ，执行如下指令:

```Shell
#开发防火墙的3306端口号
firewall-cmd --zone=public --add-port=3306/tcp --permanent

#重新加载
firewall-cmd --reload

#查看开放的端口号
firewall-cmd --zone=public --list-ports
```

或者直接关闭防火墙: 

```Shell
systemctl stop firewalld
```



### 安装Nginx

**安装**

Nginx的安装包，从官方下载下来的是**c语言的源码包**，我们需要自己**编译安装**。具体操作步骤如下：

安装Nginx运行时需要的依赖

```Shell
yum install -y pcre pcre-devel zlib zlib-devel openssl openssl-devel
```

安装C语言的编译环境.

```Shell
yum install gcc-c++
```

上传Nginx的源码包并解压源码包到当前目录

```Shell
tar -zxvf nginx-1.20.2.tar.gz
```

进入到解压目录后，执行指令

```Shell
#进入解压目录
cd nginx-1.20.2

#执行命令配置, 生成Makefile文件
./configure --prefix=/usr/local/nginx
```

执行命令进行编译和安装

```Shell
#编译
make

#编译安装
make install
```

**启动Nginx**

进入到nginx安装目录`/usr/local/nginx`，启动nginx服务

```Shell
cd /usr/local/nginx/
sbin/nginx
```

启动完毕之后，我们可以通过 `ps` 指令查询当前系统中的nginx进程，从而确认nginx是否启动 

然后，我们就可以打开浏览器，访问服务器上的nginx 

如果无法访问，可能是防火墙拦截了80端口，开放即可
