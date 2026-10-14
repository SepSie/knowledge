# 什么是Docker

Docker就是一款快速构建、运行、管理应用的工具



# 安装

### 卸载旧版

首先如果系统中已经存在旧的Docker，则先卸载：

```bash
yum remove docker \
    docker-client \
    docker-client-latest \
    docker-common \
    docker-latest \
    docker-latest-logrotate \
    docker-logrotate \
    docker-engine \
    docker-selinux 
```

### 配置Docker的yum库

首先要安装一个yum工具

```Bash
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

安装成功后，执行命令，配置Docker的yum源（已更新为阿里云源）：

```Bash
sudo yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

sudo sed -i 's+download.docker.com+mirrors.aliyun.com/docker-ce+' /etc/yum.repos.d/docker-ce.repo
```

更新yum，建立缓存

```Bash
sudo yum makecache fast
```

### 安装Docker

最后，执行命令，安装Docker

```Bash
yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 启动和校验

```Bash
# 启动Docker
systemctl start docker

# 停止Docker
systemctl stop docker

# 重启
systemctl restart docker

# 设置开机自启
systemctl enable docker

# 执行docker ps命令，如果不报错，说明安装启动成功
docker ps
```

### 配置镜像加速

镜像地址可能会变更，如果失效可以百度找最新的docker镜像。

配置镜像步骤如下：

```Bash
# 创建目录
rm -f /etc/docker/daemon.json

# 复制内容
tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": [
        "http://hub-mirror.c.163.com",
        "https://mirrors.tuna.tsinghua.edu.cn",
        "http://mirrors.sohu.com",
        "https://ustc-edu-cn.mirror.aliyuncs.com",
        "https://ccr.ccs.tencentyun.com",
        "https://docker.m.daocloud.io",
        "https://docker.awsl9527.cn"
    ]
}
EOF

# 重新加载配置
systemctl daemon-reload

# 重启Docker
systemctl restart docker
```





# 快速入门

先停掉虚拟机中的 MySQL，确保你的虚拟机已经安装 Docker，且网络开通的情况下，执行下面命令即可安装 MySQL：

```bash
docker run -d \
  --name mysql \
  -p 3307:3306 \
  -e TZ=Asia/Shanghai \
  -e MYSQL_ROOT_PASSWORD=123 \
  mysql:8
```





# 镜像和容器

当我们利用 Docker 安装应用时，Docker 会自动搜索并下载应用**镜像（image）**。镜像不仅包含应用本身，还包含应用运行所需要的环境、配置、系统函数库。Docker 会在运行镜像时创建一个隔离环境，称为**容器（container）**。

**镜像仓库**：存储和管理镜像的平台，Docker 官方维护了一个公共仓库：[Docker Hub Container Image Library | App Containerization](https://hub.docker.com/)

![image-20260823175247482](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260823175247482.png)





# 命令解读

```bash
docker run -d --name mysql -p 3307:3306 -e TZ=Asia/Shanghai -e MYSQL_ROOT_PASSWORD=123 mysql:8
```

- docker run ：创建并运行一个容器， -d 是让容器在后台运行
- --name mysql ：给容器起个名字，必须唯一
- -p 3307:3306 ：设置宿主机端口映射到容器内端口

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260823180951704.png" alt="image-20260823180951704" style="zoom: 25%;" />

- -e KEY=VALUE ：是设置环境变量，在官方网站中可以查看
- mysql:8 ：指定运行的镜像的名字，版本

- 镜像名称一般分两部分组成：[repository]:[tag]。
  - 其中 repository 就是镜像名
  - tag 是镜像的版本

> mysql : 8

- Repository：mysql
- Tag：8

⚠️ 注意： 在没有指定 tag 时，默认是 latest，代表最新版本的镜像





# 常见命令

Docker 最常见的命令就是操作镜像、容器的命令，详见官方文档：https://docs.docker.com/

![image-20260823201153693](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260823201153693.png)



## 容器开机自启

Docker 容器设置开机自启非常简单，只需要在 `docker run` 命令中加上 `--restart` 参数即可。

结合你刚才的 Redis 容器，完整的命令是：

```sh
docker run -d \
  --name redis \
  --restart always \
  -p 6379:6379 \
  -v ~/redis/conf:/usr/local/etc/redis \
  -v ~/redis/data:/data \
  -v ~/redis/init:/docker-entrypoint-initdb.d \
  redis:8.2 \
  redis-server /usr/local/etc/redis/redis.conf
```

关键就是 `--restart always` 这一句。

------

### `--restart` 的几种策略

| 策略                       | 行为                                                         | 适用场景             |
| :------------------------- | :----------------------------------------------------------- | :------------------- |
| `no`                       | **默认**，容器退出后**不重启**                               | 临时任务             |
| `always`                   | 容器退出**总是重启**，Docker 守护进程启动时也会自动启动容器  | **生产环境（推荐）** |
| `unless-stopped`           | 和 `always` 类似，但**手动停止**的容器不会在 Docker 重启时自动启动 | 更灵活的管理         |
| `on-failure[:max-retries]` | 仅在**非正常退出**时（退出码非0）重启，可指定最大重试次数    | 调试异常退出         |

------

### 如果容器已经创建了怎么办？

用 `docker update` 命令修改：

bash

```bash
# 修改已有容器为开机自启
docker update --restart always redis

# 取消开机自启
docker update --restart no redis
```



------

### 验证是否设置成功

```bash
# 查看容器详细信息
docker inspect redis | grep -A 3 RestartPolicy
```

输出类似：

```json
"RestartPolicy": {
    "Name": "always",
    "MaximumRetryCount": 0
}
```

看到 `"Name": "always"` 就说明设置成功了。





## 案例：搜索并下载Nginx镜像

- 在 DockerHub 中搜索 Nginx 镜像，查看镜像的名称

- 拉取 Nginx 镜像 (比较耗时)

  <img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260823203310614.png" alt="image-20260823203310614" style="zoom: 25%;" />

- 查看本地镜像列表

```bash
docker images
```

- 创建并运行 Nginx 容器

```bash
docker run -d --name nginx -p 80:80 nginx:1.20.2
```

- 查看容器，-a 表示查看所有状态的容器，包括停止的

```
docker ps [-a]
```

- 停止容器

```
docker stop nginx
```

- 再次启动容器

```
docker start nginx
```

- 进入 Nginx 容器

```bash
docker exec -it nginx bash
```

- 删除容器，-f 表示强制删除，否则需要先停掉容器

```bash
docker rm [-f] nginx
```





# 数据卷

**数据卷（ volume ）**是一个虚拟目录，是 **容器内目录** 与 **宿主机目录** 之间映射的桥梁

方便我们操作容器内文件，或者方便迁移容器产生的数据

![image-20260823211150203](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260823211150203.png)



## 操作命令

|         命令          |          说明          |
| :-------------------: | :--------------------: |
| docker volume create  |       创建数据卷       |
|   docker volume ls    |     查看所有数据卷     |
|   docker volume rm    |     删除指定数据卷     |
| docker volume inspect |  查看某个数据卷的详情  |
|  docker volume prune  | 清除所有未使用的数据卷 |

⚠️注意：在执行 docker run 命令时，使用 -v 数据卷：容器内目录 形式可以完成数据卷挂载（数据卷不存在，会自动创建）

```bash
docker run -d --name nginx -p 80:80 -v html:/usr/share/nginx/html nginx:1.20.2
```





# 本地目录挂载

## 命令

```bash
docker run -d --name 容器名 -p 宿主机端口:容器端口 -v 宿主机目录或文件:容器内目录或文件 镜像名
```

**注意：**

- 本地目录必须以 `/` 或 `./`开头，如果直接以名称开头，会被识别为数据卷而非本地目录
- `-v mysql:/var/lib/mysql` 会被识别为一个数据卷，数据卷叫 mysql
- `-v ./mysql:/var/lib/mysql` 会被识别为当前目录下的 mysql 目录



## 案例 - 创建mysql容器并实现本地目录挂载

需求：创建MySQL容器，并基于本地目录挂载实现MySQL容器**数据目录、配置文件、初始化脚本**的目录挂载（官方文档）

### 数据目录

![image-20260824094316793](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824094316793.png)

### 配置文件

![image-20260824094408493](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824094408493.png)

### 初始化脚本

![image-20260824094554635](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824094554635.png)

### 创建

执行以下命令

```
docker run -d \
  --name mysql \
  -p 3307:3306 \
  -e TZ=Asia/Shanghai \
  -e MYSQL_ROOT_PASSWORD=123 \
  -v /root/mysql/data:/var/lib/mysql \
  -v /root/mysql/conf:/etc/mysql/conf.d \
  -v /root/mysql/init:/docker-entrypoint-initdb.d \
  mysql:8
```



## 对比

在实际开发中，**本地目录挂载（Bind Mount）** 的使用频率要远高于数据卷（Volume），尤其是在**开发阶段**。

但如果把范围扩大到**生产环境**，情况则完全反过来。我们可以从两个场景来分析原因：

------

### 1. 开发阶段（本地目录挂载占绝对主流，比例约 95%）

在写代码、调试的过程中，开发者几乎都会选择**本地目录挂载**。

**核心原因：实时同步，无需重建。**

- **“改代码，秒生效”**：你将本地的项目代码目录挂载到容器内（如 `-v ./my-code:/app`）。在IDE里修改一行代码，保存后，容器内的程序立刻就变了。对于Node.js、Python、PHP等解释型语言，甚至可以直接热加载，刷新浏览器就能看到效果。
- **“看不见的黑盒”**：容器内的文件系统对开发者是隔离的。如果使用数据卷，每次修改代码都需要重新 `docker build` 或 `docker cp`，这会严重拖慢开发节奏。本地挂载让你能用本地的IDE（如VSCode）编辑，用容器里的环境运行。

------

### 2. 生产/部署阶段（数据卷占绝对主流，比例约 90%）

一旦项目上线，运维人员会**极力避免**使用本地目录挂载，而全面转向**数据卷（Volume）**。

**核心原因：稳定性、安全性与可移植性。**

- **性能损耗**：本地挂载在Mac/Windows上（通过文件共享驱动）存在明显的I/O延迟，高并发下会拖垮服务。数据卷由Docker原生管理，直接操作底层存储池，性能几乎无损耗。
- **安全风险**：本地挂载相当于把宿主机的硬盘门“敞开”给容器。如果容器被入侵，黑客可以直接挂载宿主机的 `/etc` 目录获取密码。数据卷由Docker隔离，权限控制更严格。
- **分布式灾难**：如果你使用Swarm或Kubernetes集群，容器可能落在任意一台机器上。本地目录挂载（`/host/data`）只存在于当前宿主机，容器一旦漂移到别的机器，数据就丢失了。而数据卷（或云上的PV）支持跨节点挂载，保证数据跟随服务。

------

### 3. 还有一个特殊场景：配置文件挂载

有一种情况介于两者之间，但实践中常被归为本地挂载，那就是 **`-v /host/path/nginx.conf:/etc/nginx/conf.d/default.conf:ro`**。

用于覆盖默认配置时，**本地挂载更方便**。但在生产环境，更推荐用 **ConfigMap**（K8s）或 **Docker Configs**，而不是直接挂载本地文件，原因同样是“不能依赖宿主机上某个特定文件的存在”。

------

### 💡 组合拳：最佳实践是什么？

聪明的开发者会将两者结合：

bash

```
docker run -v /host/code:/app \   # 开发时用本地挂载（改代码）
           -v app-data:/var/lib/mysql  # 数据库数据用数据卷（防丢失）
```



| 对比维度       | 本地目录挂载 (Bind Mount)    | 数据卷 (Volume)                     |
| :------------- | :--------------------------- | :---------------------------------- |
| **主要用途**   | **开发调试**、注入配置文件   | **存储数据库**、日志、用户上传文件  |
| **同步方式**   | 实时同步，修改即生效         | 需重启容器或重建                    |
| **数据安全性** | 低（容器可删除宿主机文件）   | 高（Docker管理，隔离性好）          |
| **性能**       | Mac/Win下慢，Linux下快       | 全平台快                            |
| **迁移性**     | 依赖宿主机绝对路径，不可移植 | 独立于宿主机，支持Volume Driver迁移 |

------

### 总结

- **如果你在写代码**：绝对选**本地目录挂载**，因为效率第一。
- **如果你在上线服务**：绝对选**数据卷（Volume）**，因为数据无价。





# 自定义镜像

镜像就是包含了应用程序、程序运行的系统函数库、运行配置等文件的文件包

构建镜像的过程其实就是把上述文件打包的过程

![image-20260824113839141](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824113839141.png)



## 镜像结构

![image-20260824113927764](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824113927764.png)



## Dockerfile

Dockerfile 就是一个文本文件，其中包含一个个的**指令 (Instruction)**，用指令来说明要执行什么操作来构建镜像

将来 Docker 可以根据 Dockerfile 帮我们构建镜像。

### 常见指令

| 指令       | 说明                                           | 示例                            |
| ---------- | ---------------------------------------------- | ------------------------------- |
| FROM       | 指定基础镜像                                   | FROM centos:7                   |
| ENV        | 设置环境变量，可在后面指令使用                 | ENV key=value                   |
| COPY       | 拷贝本地文件到镜像的指定目录                   | COPY ./jdk17.tar.gz /tmp        |
| RUN        | 执行 Linux 的 shell 命令，一般是安装过程的命令 | RUN tar -zxvf /tmp/jdk17.tar.gz |
| EXPOSE     | 指定容器运行时监听的端口，是给镜像使用者看的   | EXPOSE 8080                     |
| ENTRYPOINT | 镜像中应用的启动命令，容器运行时调用           | ENTRYPOINT java -jar xx.jar     |

### 编写

我们可以基于 CentOS7 基础镜像，利用 Dockerfile 描述镜像结构

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824114946363.png" alt="image-20260824114946363" style="zoom:67%;" />

```dockerfile
# 使用 CentOS 7 作为基础镜像
FROM centos:7
# 添加 JDK 到镜像中
COPY jdk17.tar.gz /usr/local/
RUN tar -xzf /usr/local/jdk17.tar.gz -C /usr/local/ &&  rm /usr/local/jdk17.tar.gz
# 设置环境变量
ENV JAVA_HOME=/usr/local/jdk-17.0.10
ENV PATH=$JAVA_HOME/bin:$PATH
# 创建应用目录
RUN mkdir -p /app
WORKDIR /app
# 复制应用 JAR 文件到容器
COPY app.jar app.jar
# 暴露端口
EXPOSE 8080
# 运行命令
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### 构建镜像

编写好了 Dockerfile 之后，可以利用下面命令来构建镜像：

```
docker build -t myImage:1.0 .
```

- -t : 是给镜像起名，格式依然是 repository:tag 的格式，不指定 tag 时，默认为 latest
- .  : 是指定 Dockerfile 所在目录，如果就在当前目录，则指定为 "."





# 网络

默认情况下，所有容器都是以bridge方式连接到Docker的一个虚拟网桥上：

![image-20260824131120975](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260824131120975.png)

## 操作命令

加入自定义网络的容器才可以通过**容器名互相访问**，Docker 的网络操作命令如下：

|           命令            |           说明           |
| :-----------------------: | :----------------------: |
|   docker network create   |       创建一个网络       |
|     docker network ls     |       查看所有网络       |
|     docker network rm     |       删除指定网络       |
|   docker network prune    |     清除未使用的网络     |
|  docker network connect   | 使指定容器连接加入某网络 |
| docker network disconnect | 使指定容器连接离开某网络 |
|  docker network inspect   |     查看网络详细信息     |

示例：

创建一个名为guang的网卡

```
docker network create guang
```

之后通过 `docker network ls` 与 `ip addr` 都能看见新创建的网卡

```
# docker network ls 其余三个是docker默认的
[root@localhost app]# docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
a28d4b31a4e7   bridge    bridge    local
0895c360ed7a   guang     bridge    local
d73d08da31ab   host      host      local
ffd810bb1ee4   none      null      local

# ip addr 最后一个就是新创建的网卡，可以看见ip地址(172.18.0.1)是在docker默认网卡docker0的ip(172.17.0.1)的后面
[root@localhost app]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:ef:5a:5d brd ff:ff:ff:ff:ff:ff
    inet 192.168.238.56/24 brd 192.168.238.255 scope global noprefixroute ens33
       valid_lft forever preferred_lft forever
    inet6 fe80::72d3:c570:7529:c342/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
...
5: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 02:42:b3:e0:93:2f brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:b3ff:fee0:932f/64 scope link 
       valid_lft forever preferred_lft forever
...
16: br-0895c360ed7a: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:42:c4:6d:1e:5a brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-0895c360ed7a
       valid_lft forever preferred_lft forever

```

把myapp和mysql两个容器都加入到此新网卡

```
docker network connect guang myapp
docker network connect guang mysql
```

可以用 `docker inspect mysql` 命令查看容器网络连接情况

```
...
"Networks": {
    "bridge": {
        ...
        "IPAddress": "172.17.0.3",
        ...
    },
    "guang": {
        ...
        "IPAddress": "172.18.0.2",
        ...
    }
}

```

之后 `docker exec -it myapp bash` 进入 myapp容器 执行 `ping mysql` 会发现可以成功连通

```
[root@localhost app]# docker exec -it myapp bash
[root@b872ff28c68e app]# ping mysql
PING mysql (172.18.0.2) 56(84) bytes of data.
64 bytes from mysql.guang (172.18.0.2): icmp_seq=1 ttl=64 time=0.233 ms
64 bytes from mysql.guang (172.18.0.2): icmp_seq=2 ttl=64 time=0.197 ms
64 bytes from mysql.guang (172.18.0.2): icmp_seq=3 ttl=64 time=0.425 ms
...
```





# Docker Compose

## 介绍

项目手动部署存在两个问题：

一是后面项目大了，容器多了需要一个一个部署，十分繁琐

二是容器部署由于依赖关系存在部署顺序，手动解决依赖顺序很麻烦

![image-20260825114748279](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260825114748279.png)

这时我们可以通过docker中的一个技术Docker Compose实现一键部署

**Docker Compose** 通过一个单独的 **docker‑compose.yml** 模板文件（YAML 格式）来定义一组相关联的应用容器，帮助我们实现**多个相互关联的 Docker 容器的快速部署**

![image-20260825115018499](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260825115018499.png)

![image-20260825115048322](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260825115048322.png)



## 案例 - 基于 DockerCompose 快速部署 tlias 系统

- 涉及到的服务：MySQL 数据库、服务端、前端 nginx
- 步骤：

### 准备工作

1. 准备资源（tlias.sql，服务端的 jdk17、jar 包、Dockerfile，前端项目打包文件、nginx.conf）

![image-20260825115720659](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260825115720659.png)

2. 准备 docker‑compose.yml 配置文件

```yaml
services:
  mysql:
    image: mysql:8
    container_name: mysql
    ports:
      - "3307:3306"
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: 123
    volumes:
      - "/usr/local/app/mysql/conf:/etc/mysql/conf.d"
      - "/usr/local/app/mysql/data:/var/lib/mysql"
      - "/usr/local/app/mysql/init:/docker-entrypoint-initdb.d"
    networks:
      - tlias-net
  tlias:
    build: 
      context: .
      dockerfile: Dockerfile
    container_name: tlias-server
    ports:
      - "8080:8080"
    networks:
      - tlias-net
    depends_on:
      - mysql
  nginx:
    image: nginx:1.20.2
    container_name: nginx-tlias
    ports:
      - "80:80"
    volumes:
      - "/usr/local/app/nginx/conf/nginx.conf:/etc/nginx/nginx.conf"
      - "/usr/local/app/nginx/html:/usr/share/nginx/html"
    depends_on:
      - tlias
    networks:
      - tlias-net
networks:
  tlias-net:
    name: guang
```



### 命令

- Docker Compose 的命令格式：`docker compose [OPTIONS] [COMMAND]`
- 选项参数说明：

|   类型   | 参数或指令 |             说明              |
| :------: | :--------: | :---------------------------: |
| Options  |     -f     | 指定 compose 文件的路径和名称 |
|          |     -p     |       指定 project 名称       |
| Commands |     up     |  创建并启动所有 service 容器  |
|          |    down    |   停止并移除所有容器、网络    |
|          |     ps     |      列出所有启动的容器       |
|          |    logs    |      查看指定容器的日志       |
|          |    stop    |           停止容器            |
|          |   start    |           启动容器            |
|          |  restart   |           重启容器            |
|          |    top     |        查看运行的进程         |

3. 基于 DockerCompose 快速构建项目，-d 表示后台运行

```
docker compose up -d
```

完成后可以看到容器、镜像、网络一键创建了

```
[root@localhost app]# docker ps 
CONTAINER ID   IMAGE          COMMAND                   CREATED          STATUS          PORTS                                                  NAMES
58f2e90b74f3   nginx:1.20.2   "/docker-entrypoint.…"   15 seconds ago   Up 14 seconds   0.0.0.0:80->80/tcp, :::80->80/tcp                      nginx-tlias
ae0aa1389068   app-tlias      "java -jar /tlias/tl…"   15 seconds ago   Up 14 seconds   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp              tlias-server
a9f1aa7cf3cd   mysql:8        "docker-entrypoint.s…"   15 seconds ago   Up 14 seconds   33060/tcp, 0.0.0.0:3307->3306/tcp, :::3307->3306/tcp   mysql
[root@localhost app]# docker images
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
app-tlias    latest    87b00db3ab4e   23 seconds ago   749MB
mysql        8         bced325a4ab7   4 weeks ago      813MB
nginx        1.20.2    0584b370e957   4 years ago      141MB
[root@localhost app]# docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
c19a585c79fc   bridge    bridge    local
c0075bc1417d   guang     bridge    local
d73d08da31ab   host      host      local
ffd810bb1ee4   none      null      local
```

