

# MySQL

## 概述

启动（一般安装时已经设置开机自启）

```bash
net start MySQL80
```

客户端连接（需配置环境变量）

```bash
mysql [-h IP地址 -P 端口号] -u 用户名 -p
```

------



## SQL

### 分类

| 分类    | 关键词                       | 作用（对“什么”操作）      | 是否自动提交       |
| :------ | :--------------------------- | :------------------------ | :----------------- |
| **DQL** | `SELECT`                     | 查询**数据**              | 否                 |
| **DML** | `INSERT`, `UPDATE`, `DELETE` | 操作**数据**（增删改）    | 否（需手动Commit） |
| **DDL** | `CREATE`, `ALTER`, `DROP`    | 操作**结构**（表/库定义） | **是**（隐式提交） |
| **DCL** | `GRANT`, `REVOKE`            | 操作**权限**（用户控制）  | 是                 |



### DDL - 数据库操作

**查询所有数据库**

```sql
SHOW DATABASES;
```

**查询当前数据库**

```sql
SELECT DATABASE();
```

**创建**

```sql
CREATE DATABASE [IF NOT EXISTS] 数据库名 [DEFAULTE CHARSET 字符集] [COLLATE 排序规则];
```

**删除**

```sql
DROP DATABASE [IF EXISTS] 数据库名;
```

**使用**

```sql
USE 数据库名;
```



### DDL - 表操作

#### 查询

**查询当前数据库所有表**

```sql
SHOW TABLES;
```

**查询表结构**

```sql
DESC 表名;
```

**查询指定表的建表语句**

```sql
SHOW CREATE TABLE 表名;
```



#### 创建

```sql
CREATE TABLE 表名(
  字段1 字段1类型 [COMMENT 字段1注释],
  字段2 字段2类型 [COMMENT 字段2注释],
  ...
  字段n 字段n类型 [COMMENT 字段n注释]
)[COMMENT 表注释];
```



#### 数值类型

整数类型（TINYINT ~ BIGINT）

| 类型          | 占用空间 | 有符号范围     | 无符号范围 |                        开发场景                        |
| :------------ | :------- | :------------- | :--------- | :----------------------------------------------------: |
| **TINYINT**   | 1 byte   | -128 ~ 127     | 0 ~ 255    | **状态/枚举**（如性别 0/1、删除标记）、小数字（年龄）  |
| **SMALLINT**  | 2 bytes  | -32768 ~ 32767 | 0 ~ 65535  |          小范围数值（如一个学校的在校生人数）          |
| **MEDIUMINT** | 3 bytes  | -838万 ~ 838万 | 0 ~ 1677万 |  较少用，介于 SMALLINT 和 INT 之间，如统计中量级数据   |
| **INT**       | 4 bytes  | -21亿 ~ 21亿   | 0 ~ 42亿   |     **最常见的主键 ID**（自增 int 足够大多数业务）     |
| **BIGINT**    | 8 bytes  | -2⁶³ ~ 2⁶³-1   | 0 ~ 2⁶⁴-1  | **超大表主键**（如用户 ID、订单号）、雪花算法生成的 ID |

浮点与定点类型（FLOAT / DOUBLE / DECIMAL）

| 类型        | 占用空间            | 特点                           | 开发场景                                      |
| :---------- | :------------------ | :----------------------------- | :-------------------------------------------- |
| **FLOAT**   | 4 bytes             | 单精度，**存在精度丢失**       | **几乎不用**（精度不够）                      |
| **DOUBLE**  | 8 bytes             | 双精度，**仍然存在精度丢失**   | 科学计算（物理/天文数据），不涉及金额精确计算 |
| **DECIMAL** | 约 10 bytes（动态） | **精确定点数**，按 (M, D) 存储 | **金额、价格、利率**等（必须精确）            |



#### 字符串类型

CHAR vs VARCHAR

| 类型        | 最大长度                                              | 存储方式                            | 特点                                                         | 开发场景                                                     |
| :---------- | :---------------------------------------------------- | :---------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **CHAR**    | 0 ~ 255 **字符**                                      | **定长**（固定分配空间）            | 检索速度快，但浪费空间。**尾部空格会被自动去除**             | **固定长度的数据**：手机号（11位）、身份证（18位）、MD5密码（32位）、性别（`M`/`F`）、状态码（`A`/`B`） |
| **VARCHAR** | 0 ~ 65535 **字节**（约 65535 个字符，但受字符集影响） | **变长**（实际长度 + 1~2 字节前缀） | 节省空间，但检索略慢。**尾部空格会保留**（但 MySQL 在比较时忽略尾部空格） | **长度不固定的数据**：用户名、标题、地址、描述               |

TEXT 家族（长文本，需特别注意）

| 类型           | 最大长度                 | 开发场景                       | ⚠️ 注意事项                  |
| :------------- | :----------------------- | :----------------------------- | :-------------------------- |
| **TINYTEXT**   | 255 bytes                | 很少用，可用 VARCHAR(255) 替代 | 几乎被 VARCHAR 取代，不推荐 |
| **TEXT**       | 65,535 bytes（约 64 KB） | 新闻正文、文章摘要、留言板     | **最常用**的长文本类型      |
| **MEDIUMTEXT** | 16 MB                    | 长文章、日志文件内容           | 存储篇幅较长的内容          |
| **LONGTEXT**   | 4 GB                     | 极长文本（书籍、JSON 大文件）  | 很少用，因为会严重影响性能  |

BLOB 家族（二进制数据，存文件用的）

| 类型           | 最大长度  | 开发场景                         | ⚠️ 注意事项                                       |
| :------------- | :-------- | :------------------------------- | :----------------------------------------------- |
| **TINYBLOB**   | 255 bytes | 极少用                           | 可被 VARBINARY(255) 替代                         |
| **BLOB**       | 64 KB     | 小图片、缩略图、加密数据         | **不推荐存图片**，建议存路径（OSS/文件服务器）   |
| **MEDIUMBLOB** | 16 MB     | 中等文件（音频片段、PDF 小文件） | 同上，存文件路径更优                             |
| **LONGBLOB**   | 4 GB      | 大文件（视频、大型压缩包）       | **千万不要在数据库里存这种大文件**，会拖垮数据库 |



#### 日期时间类型

| 类型          | 占用空间                                           | 范围                                                         | 格式                  | 开发场景                                                     |
| :------------ | :------------------------------------------------- | :----------------------------------------------------------- | :-------------------- | :----------------------------------------------------------- |
| **DATE**      | 3 bytes                                            | 1000-01-01 ~ 9999-12-31                                      | `YYYY-MM-DD`          | **生日、入职日期、活动日期**（只要日期，不要时间）           |
| **TIME**      | 3 bytes                                            | -838:59:59 ~ 838:59:59                                       | `HH:MM:SS`            | **时长/时间段**（如视频时长 `02:30:00`）、每天固定时间（如上班打卡时间 `08:30:00`），注意范围可超过 24 小时 |
| **YEAR**      | 1 byte                                             | 1901 ~ 2155                                                  | `YYYY`                | **年份统计**（如毕业年份、车型年份），实际开发中用得很少，通常用 `DATE` 或 `INT` 替代 |
| **DATETIME**  | **5 bytes**（MySQL 5.6.4+，带小数秒则 +0~3 bytes） | 1000-01-01 00:00:00 ~ 9999-12-31 23:59:59                    | `YYYY-MM-DD HH:MM:SS` | **订单时间、日志时间、评论时间**——**99% 业务场景用这个**     |
| **TIMESTAMP** | 4 bytes                                            | 1970-01-01 00:00:01 UTC ~ **3001-01-01 23:59:59** UTC（MySQL 8.0） | `YYYY-MM-DD HH:MM:SS` | **跨时区系统**（如国际化电商、海外用户登录记录），会自动转换时区 |



#### 修改

**添加字段**

```sql
ALTER TABLE 表名 ADD 字段名 数据类型 [COMMENT 注释] [约束];
```

**修改数据类型**

```sql
ALTER TABLE 表名 MODIFY 字段名 新数据类型;
```

**修改字段名及字段类型**

```sql
ALTER TABLE 表名 CHANGE 旧字段名 新字段名 数据类型 [COMMENT 注释] [约束];
```

**删除字段**

```sql
ALTER TABLE 表名 DROP 字段名;
```

**修改表名**

```sql
ALTER TABLE 表名 RENAME TO 新表名;
```

**删除表**

```sql
DROP TABLE [IF EXISTS] 表名;
```

**删除指定表**，**并重新创建该表**

```sql
TRUNCATE TABLE 表名;
```

------



### DML

#### 添加

**给指定字段添加数据**

```sql
INSERT INTO 表名 (字段1, 字段2, ...) VALUES (值1, 值2, ...);
```

**给全部字段添加数据**

```sql
INSERT INTO 表名 VALUES (值1, 值2, ...);
```

**批量添加数据**

```sql
INSERT INTO 表名 (字段1, 字段2, ...) VALUES (值1, 值2, ...),(值1, 值2, ...),(值1, 值2, ...);
INSERT INTO 表名 VALUES (值1, 值2, ...),(值1, 值2, ...),(值1, 值2, ...);
```



#### 修改

```sql
UPDATE 表名 SET 字段名1 = 值1, 字段名2 = 值2,... [WHERE 条件];
```



#### 删除

```sql
DELETE FROM 表名 [WHERE 条件];
```

------



### DQL

#### 基本查询

**查询多个字段**

```sql
SELECT 字段名1, 字段名2,... FROM 表名;
SELECT * FROM 表名;
```

**设置别名**

```sql
SELECT 字段1 [AS 别名1], 字段2 [AS 别名2],... FROM 表名;
```

**去除重复记录**

```sql
SELECT DISTINCT 字段列表 FROM 表名;
```



#### 条件查询

```sqlite
SELECT 字段列表 FROM 表名 [WHERE 条件列表];
```

##### LIKE - 模糊匹配

`LIKE` 依赖于两个通配符（Wildcard Characters）：

| 通配符            | 含义                                    | 匹配内容                  |
| :---------------- | :-------------------------------------- | :------------------------ |
| **`%`**（百分号） | **任意长度的任意字符**（包括 0 个字符） | 匹配 0 个、1 个或多个字符 |
| **`_`**（下划线） | **单个任意字符**                        | 必须且只能匹配 1 个字符   |

① `%` 的应用

```sql
-- 1. 查询所有姓「张」的用户（以「张」开头）
SELECT * FROM users WHERE name LIKE '张%';
-- 结果：张三、张四

-- 2. 查询所有邮箱是 QQ 邮箱的用户（以 '@qq.com' 结尾）
SELECT * FROM users WHERE email LIKE '%@qq.com';
-- 结果：zhangsan@qq.com

-- 3. 查询名字中包含「四」的用户
SELECT * FROM users WHERE name LIKE '%四%';
-- 结果：张四、李四
```

② `_` 的应用

```sql
-- 1. 查询名字是「张」+ 任意一个字的用户（如「张三」、「张四」）
SELECT * FROM users WHERE name LIKE '张_';
-- 结果：张三、张四（不会匹配「张三四」，因为只有一个 _）

-- 2. 查询第二个字是「四」的用户（任意第一个字 + 四）
SELECT * FROM users WHERE name LIKE '_四';
-- 结果：张四、李四

-- 3. 查询正好 4 个字符的名字
SELECT * FROM users WHERE name LIKE '____';
-- 结果：王五（3个字不匹配），如果表里有「欧阳小华」则会匹配
```



#### 聚合函数

```sql
SELECT 聚合函数(字段列表) FROM 表名;
```

| 函数          | 作用     | 返回值       | 常见场景                 |
| :------------ | :------- | :----------- | :----------------------- |
| **`COUNT()`** | 统计行数 | 整数         | 统计总记录数、非空值数量 |
| **`SUM()`**   | 求和     | 数值类型     | 计算总金额、总分数       |
| **`AVG()`**   | 求平均值 | 数值类型     | 计算平均工资、平均分     |
| **`MAX()`**   | 求最大值 | 任意可比类型 | 获取最高价格、最新日期   |
| **`MIN()`**   | 求最小值 | 任意可比类型 | 获取最低价格、最早日期   |

其中**null值不参与**所有聚合函数运算



#### 分组查询

```sql
SELECT 字段列表 FROM 表名 [WHERE 条件] GROUP BY 分组字段名 [HAVING 分组后过滤条件];
```

`WHERE` 和 `HAVING` 的区别？

| 对比维度       | WHERE                      | HAVING                     |
| :------------- | :------------------------- | :------------------------- |
| 执行时机       | 分组**之前**过滤行         | 分组**之后**过滤分组       |
| 能否用聚合函数 | ❌ 不能                     | ✅ 可以                     |
| 能否用列别名   | 通常不可以（取决于数据库） | 通常可以（MySQL 支持）     |
| 能否使用索引   | ✅ 可以                     | ❌ 通常不能（依赖聚合结果） |

示例

```sql
-- 查询年龄小于45的员工，并按照工作地址分组，获取员工数量大于等于3的工作地址
SELECT workAddress, count(*) FROM emp WHERE age < 45 GROUP BY workAddress HAVING count(*) >= 3
-- 起别名
SELECT workAddress, address_count FROM emp WHERE age < 45 GROUP BY workAddress HAVING address_count >= 3
```



#### 排序查询

```sql
SELECT 字段列表 FROM 表名 ORDER BY 字段1 排序规则1, 字段2 排序规则2;
```

排序规则：ASC 升序（默认值） DESC 降序

示例

```sql
-- 根据年龄对公司员工进行升序排序，若年龄相同，再按照入职时间降序排序
SELECT * FROM emp ORDER BY age, entryDate DESC;
```



#### 分页查询

```sql
SELECT 字段列表 FROM 表名 LIMIT 起始索引, 查询记录数;
```

起始索引 = （页号 - 1）* 每页显示记录数

查询第一页时可以省略起始索引，如 LIMIT 10

示例

```sql
-- 查询第3页的员工，其中每页10个员工
SELECT * FROM emp LIMIT 20, 10;
```



#### 编写顺序

```sql
SELECT 字段列表 FROM 表名 WHERE 条件 GROUP BY 分组字段列表 HAVING 分组后条件列表 ORDER BY 排序字段列表 LIMIT 分页参数;
```

执行顺序：

FROM >> WHERE >> GROUP BY >> HAVING >> SELECT >> ORDER BY >> LIMIT

------



### DCL

#### 管理用户

**查询用户**

```sql
USE mysql;
SELECT * FROM user;
```

**创建用户**

```sql
CREATE USER '用户名'@'主机名' IDENTIFIED BY '密码';
```

**修改用户密码**

```sql
ALTER USER '用户名'@'主机名' IDENTIFIED WITH mysql_native_password BY '新密码';

-- MySQL 8.0 开始，默认的认证插件从 mysql_native_password 改成了 caching_sha2_password
ALTER USER '用户名'@'主机名' IDENTIFIED WITH caching_sha2_password BY '新密码';
```

**删除用户**

```sql
DROP USER '用户名'@'主机名';
```



#### 权限控制

**查询权限**

```sql
SHOW GRANTS FOR '用户名'@'主机名';
```

**授予权限**

```sql
GRANT 权限列表 ON 数据库名.表名 TO '用户名'@'主机名';
```

**撤销权限**

```sql
REVOKE 权限列表 ON 数据库名.表名 FROM '用户名'@'主机名';
```

注意：

1. 多个权限间使用逗号分隔
2. 权限操作中，数据库名与表名可以用`*`进行通配，表示所有

------



## 函数

### 字符串函数

| 函数                              | 功能                                 | 示例                                                  | 返回值           | ⚠️ 核心注意点                                                 |
| :-------------------------------- | :----------------------------------- | :---------------------------------------------------- | :--------------- | :----------------------------------------------------------- |
| **`CONCAT(S1, S2, ...)`**         | 拼接多个字符串                       | `CONCAT('Hello', ' ', 'World')` → `'Hello World'`     | 拼接后的字符串   | **任何参数为 NULL，结果为 NULL**。建议用 `CONCAT_WS` 替代    |
| **`CONCAT_WS(sep, S1, S2, ...)`** | 用分隔符拼接（忽略 NULL）            | `CONCAT_WS('-', '2026', '07', '21')` → `'2026-07-21'` | 拼接后的字符串   | 分隔符为第一个参数，**自动跳过 NULL 值**                     |
| **`LOWER(str)`**                  | 转小写                               | `LOWER('HELLO World')` → `'hello world'`              | 小写字符串       | **用在索引列上会使索引失效**，建议建表时用 `utf8mb4_unicode_ci` |
| **`UPPER(str)`**                  | 转大写                               | `UPPER('Hello World')` → `'HELLO WORLD'`              | 大写字符串       | 同上，索引列慎用                                             |
| **`LPAD(str, n, pad)`**           | 左填充到 n 位                        | `LPAD('138', 11, '0')` → `'00000000138'`              | 填充后的字符串   | 原字符串长度 > n 时，**从右侧截断**，不是不填充              |
| **`RPAD(str, n, pad)`**           | 右填充到 n 位                        | `RPAD('ORD', 6, 'X')` → `'ORDXXX'`                    | 填充后的字符串   | 原字符串长度 > n 时，**从右侧截断**                          |
| **`TRIM(str)`**                   | 去头尾空格                           | `TRIM(' Hello ')` → `'Hello'`                         | 去空格后的字符串 | **只能去首尾空格**，去不掉中间空格。可用 `REPLACE` 去中间空格 |
| **`SUBSTRING(str, start, len)`**  | 截取子串（索引从 1 开始）            | `SUBSTRING('Hello World', 7, 5)` → `'World'`          | 截取到的子串     | **索引从 1 开始**，不是 0！`start` 可为负数（从末尾倒数）    |
| **`LEFT(str, n)`**                | 从左边截取 n 个字符                  | `LEFT('Hello World', 5)` → `'Hello'`                  | 截取到的子串     | n > 总长度时返回全部，不报错                                 |
| **`RIGHT(str, n)`**               | 从右边截取 n 个字符                  | `RIGHT('Hello World', 5)` → `'World'`                 | 截取到的子串     | 同上                                                         |
| **`LENGTH(str)`**                 | 返回字节长度（utf8 下中文占 3 字节） | `LENGTH('你好')` → `6`（UTF-8 下）                    | 字节数           | **区分 `CHAR_LENGTH`**！跟字符集有关                         |
| **`CHAR_LENGTH(str)`**            | 返回字符长度（中文算 1 个）          | `CHAR_LENGTH('你好')` → `2`                           | 字符数           | 统计显示长度时**必须用这个**，尤其是含中文的字段             |
| **`REPLACE(str, from, to)`**      | 替换子串                             | `REPLACE('Hello World', 'l', 'x')` → `'Hexxo Worxd'`  | 替换后的字符串   | 会替换**所有**匹配项，不是只替换第一个                       |
| **`INSTR(str, substr)`**          | 返回子串首次出现的位置（从 1 开始）  | `INSTR('Hello World', 'o')` → `5`                     | 位置索引（整数） | 找不到返回 0，可用于替代 `LIKE '%...%'` 判断包含             |

示例：

```sql
-- 将员工的工号统一为5位数，不足5位数的在前面补0
UPDATE emp SET workno = LPAD(workno, 5, '0');
```



### 数值函数

| 函数                            | 功能                                   | 示例                                                        | ⚠️ 核心注意点                                             |
| :------------------------------ | :------------------------------------- | :---------------------------------------------------------- | :------------------------------------------------------- |
| **`CEIL(x)` / `CEILING(x)`**    | 向上取整（往正无穷方向）               | `CEIL(3.1)` → `4`，`CEIL(-3.1)` → `-3`                      | 负数时向正无穷方向，**不是向零取整**                     |
| **`FLOOR(x)`**                  | 向下取整（往负无穷方向）               | `FLOOR(3.9)` → `3`，`FLOOR(-3.1)` → `-4`                    | 负数时向负无穷方向，**不是直接舍弃小数**                 |
| **`MOD(x, y)`**                 | 返回 x ÷ y 的余数（取模）              | `MOD(10, 3)` → `1`，`MOD(10.5, 3)` → `1.5`                  | 除数为 0 会报错；支持小数取模                            |
| **`RAND()`**                    | 返回 0 ~ 1 之间的随机数（含 0 不含 1） | `RAND()` → `0.123456789`                                    | **`ORDER BY RAND()` 大表性能极差**，用主键方案替代       |
| **`RAND(seed)`**                | 固定种子生成随机数（序列固定）         | `RAND(123)` → 每次运行结果相同                              | 种子相同则随机数序列完全一致，适合可重现的随机测试       |
| **`ROUND(x, y)`**               | 四舍五入，保留 y 位小数                | `ROUND(3.14159, 2)` → `3.14`，`ROUND(1234.56, -2)` → `1200` | y 可为负数（四舍五入到十/百/千位）；浮点数可能有精度误差 |
| **`TRUNCATE(x, y)`**            | 截断小数（不四舍五入），保留 y 位      | `TRUNCATE(3.14559, 2)` → `3.14`                             | **与 ROUND 区别：直接截断，不四舍五入**                  |
| **`ABS(x)`**                    | 返回 x 的绝对值                        | `ABS(-5.7)` → `5.7`，`ABS(5.7)` → `5.7`                     | 常用于计算差值/距离                                      |
| **`POW(x, y)` / `POWER(x, y)`** | 返回 x 的 y 次方（幂运算）             | `POW(2, 3)` → `8`，`POW(10, -1)` → `0.1`                    | 大数值会溢出；负指数返回小数                             |
| **`SQRT(x)`**                   | 返回 x 的平方根                        | `SQRT(16)` → `4`，`SQRT(2)` → `1.414213562`                 | **x 为负数时返回 NULL**（不是报错）                      |
| **`SIGN(x)`**                   | 返回 x 的符号：-1 / 0 / 1              | `SIGN(-5)` → `-1`，`SIGN(0)` → `0`，`SIGN(5)` → `1`         | 常用于判断增减趋势、条件统计                             |



### 日期函数

| 函数                                     | 功能                       | 示例                                                        | ⚠️ 核心注意点                                          |
| :--------------------------------------- | :------------------------- | :---------------------------------------------------------- | :---------------------------------------------------- |
| **`CURDATE()`**                          | 返回当前日期（不含时间）   | `CURDATE()` → `'2026-07-21'`                                | 格式固定为 `YYYY-MM-DD`，不受 `DATE_FORMAT` 影响      |
| **`CURTIME()`**                          | 返回当前时间（不含日期）   | `CURTIME()` → `'14:30:25'`                                  | 格式固定为 `HH:MM:SS`（不含毫秒）                     |
| **`NOW()`**                              | 返回当前日期和时间         | `NOW()` → `'2026-07-21 14:30:25'`                           | 格式 `YYYY-MM-DD HH:MM:SS`，最常用的时间戳函数        |
| **`YEAR(date)`**                         | 提取年份                   | `YEAR('2026-07-21')` → `2026`                               | 返回整数，用于按年分组统计                            |
| **`MONTH(date)`**                        | 提取月份（1-12）           | `MONTH('2026-07-21')` → `7`                                 | 返回整数，按月统计订单量                              |
| **`DAY(date)`**                          | 提取日（1-31）             | `DAY('2026-07-21')` → `21`                                  | 返回整数，按日统计访问量                              |
| **`DATE_ADD(date, INTERVAL expr type)`** | 日期加法（加时间间隔）     | `DATE_ADD('2026-07-21', INTERVAL 10 DAY)` → `'2026-07-31'`  | 支持 `YEAR`/`MONTH`/`DAY`/`HOUR`/`MINUTE`/`SECOND` 等 |
| **`DATEDIFF(date1, date2)`**             | 返回两个日期之间相差的天数 | `DATEDIFF('2026-07-21', '2026-07-01')` → `20`               | **date1 - date2**，结果为天（整数），忽略时间部分     |
| **`DATE_SUB(date, INTERVAL expr type)`** | 日期减法（减时间间隔）     | `DATE_SUB('2026-07-21', INTERVAL 1 MONTH)` → `'2026-06-21'` | 与 `DATE_ADD` 相反，可用 `DATE_ADD` 加负数代替        |

示例

```sql
-- 获取所有员工的入职天数并按此降序排序
SELECT name, DATEDIFF(CURDATE(), entrydate) as 'entrydays' ORDER BY entrydays DESC
```



### 流程函数

| 函数                                                         | 功能                                                      | 示例                                          | ⚠️ 核心注意点                                               |
| :----------------------------------------------------------- | :-------------------------------------------------------- | :-------------------------------------------- | :--------------------------------------------------------- |
| **`IF(value, t, f)`**                                        | 条件判断：value 为 TRUE 返回 t，否则返回 f                | `IF(1 > 2, '是', '否')` → `'否'`              | value 可以是任何表达式，**非 0 非 NULL 视为 TRUE**         |
| **`IFNULL(value1, value2)`**                                 | 空值处理：value1 不为 NULL 返回 value1，否则返回 value2   | `IFNULL(NULL, '默认值')` → `'默认值'`         | **只判断 NULL**，空字符串 `''` 不是 NULL，不会触发         |
| **`NULLIF(value1, value2)`**                                 | 比较返回 NULL：value1 = value2 返回 NULL，否则返回 value1 | `NULLIF(1, 1)` → `NULL`，`NULLIF(1, 2)` → `1` | 常用于**防止除零错误**：`NULLIF(divisor, 0)`               |
| **`CASE WHEN [condition1] THEN [res1] ... ELSE [default] END`** | 多条件判断（搜索模式）                                    | 见下方示例                                    | **ELSE 可省略**（省略时不符合条件返回 NULL），END 不能省   |
| **`CASE [expr] WHEN [val1] THEN [res1] ... ELSE [default] END`** | 等值匹配判断（简单模式）                                  | 见下方示例                                    | expr 与 val 做 **等值比较（=）**，不做范围判断             |
| **`COALESCE(value1, value2, ...)`**                          | 返回第一个非 NULL 的值                                    | `COALESCE(NULL, NULL, '三', '四')` → `'三'`   | 参数个数**不限**，返回第一个非 NULL，全为 NULL 则返回 NULL |

示例

```sql
-- 打印员工姓名及工作地址，其中工作地址若为北京/上海，显示一线城市，否则显示二线城市
SELECT 
	name,
	CASE workaddress WHEN '北京' THEN '一线城市' WHEN '上海' THEN '一线城市' ELSE '二线城市' END
FROM emp;
```

------



## 约束

概念：约束是作用于表中字段的规则，用于限制存储在表中的数据

目的：保证数据库中数据的正确、有效性和完整性

### 分类

| 约束                             | 功能                                     | 关键字               | 示例                                         | ⚠️ 核心注意点                                                 |
| :------------------------------- | :--------------------------------------- | :------------------- | :------------------------------------------- | :----------------------------------------------------------- |
| **非空约束**                     | 限制该字段的值**不能为 NULL**            | `NOT NULL`           | `name VARCHAR(50) NOT NULL`                  | 空字符串 `''` 不是 NULL，**可以插入**；只有 `NULL` 会被拒绝  |
| **唯一约束**                     | 保证该字段的所有值**唯一、不重复**       | `UNIQUE`             | `email VARCHAR(100) UNIQUE`                  | **可插入多个 NULL**（MySQL 中 NULL 不算重复）；会自动创建索引 |
| **主键约束**                     | 唯一标识一行数据，**非空 + 唯一**        | `PRIMARY KEY`        | `id INT PRIMARY KEY`                         | 一张表**只能有一个主键**，但可以**联合主键**（多个字段组合） |
| **默认约束**                     | 未指定值时**自动填充默认值**             | `DEFAULT`            | `status VARCHAR(20) DEFAULT 'active'`        | 显式插入 `NULL` 或 `DEFAULT` 会覆盖默认值；**默认值必须是常量**（不能用函数如 `NOW()`，MySQL 8.0 支持 `CURRENT_TIMESTAMP` 特例） |
| **检查约束**                     | 保证字段值满足**指定条件**               | `CHECK`              | `age INT CHECK (age >= 18)`                  | MySQL **8.0.16 之前只做语法检查不生效**；8.0.16+ 才真正强制执行 |
| **外键约束**                     | 建立表间关联，保证**数据一致性和完整性** | `FOREIGN KEY`        | `FOREIGN KEY (user_id) REFERENCES users(id)` | 会**影响写入性能**；需要**关联字段有索引**；大厂常用**逻辑外键**（代码维护）替代物理外键 |
| **`NOT NULL` + `DEFAULT` 组合**  | 非空且有默认值，插入时可不指定           | `NOT NULL DEFAULT 0` | `age INT NOT NULL DEFAULT 18`                | 最常用的字段组合，既保证数据完整又方便插入                   |
| **`AUTO_INCREMENT`（自增约束）** | 自动生成**递增数字**（通常用于主键）     | `AUTO_INCREMENT`     | `id INT PRIMARY KEY AUTO_INCREMENT`          | 只能用于**整数类型**；删除记录后自增值不会回退；可手动插入覆盖 |
| **`COMMENT`（注释约束）**        | 给字段添加**描述信息**（方便维护）       | `COMMENT`            | `name VARCHAR(50) COMMENT '用户姓名'`        | 注释不强制任何数据规则，仅用于文档化，**强烈推荐使用**       |

示例

```sql
create table user(
    id int primary key auto_increment comment '主键',
    name varchar(10) not null unique comment '姓名',
    age int check ( age > 0 and age <= 120 ) comment '年龄',
    status char(1) default 1 comment '状态',
    gender char(1) comment '性别'
) comment '用户表';

insert into user(name, age, status, gender) values ('睦子1', '19', '0', '女');
insert into user(name, age, status, gender) values ('睦子2', '20', '1', '女'), ('睦子3', '21', '1', '女');

-- 错误，非空约束和唯一约束
insert into user(name, age, status, gender) values (null, '19', '0', '女');
insert into user(name, age, status, gender) values ('睦子3', '19', '0', '女');

-- 错误，检查约束
insert into user(name, age, status, gender) values ('睦子4', '-1', '0', '女');

-- 正确，默认约束
insert into user(name, age, gender) values ('睦子5', '19', '女');
```



### 外键约束

概念：外键用来让**两张表**的数据之间**建立联系**，从而保证数据的一致性和完整性

![image-20260721210921511](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260721210921511.png)

#### 添加

```sql
-- 建表时添加
CREATE TABLE(
	字段名 数据类型,
	...
	[CONSTRAINT] [外键名称] FOREIGN KEY (外键字段名) REFERENCES 主表(主表字段名)
);

-- 给现有表添加
ALTER TABLE 表名 ADD CONSTRAINT 外键名称 FOREIGN KEY (外键字段名) REFERENCES 主表（主表字段名);
```

示例

```sql
ALTER TABLE emp ADD CONSTRAINT fk_emp_dept_id FOREIGN KEY (dept_id) REFERENCES dept(id);
```



#### 删除

```sql
ALTER TABLE 表名 DROP FOREIGN KEY 外键名称 ;
```



#### 删除/更新行为

| 行为            | 说明                                         | 父表删除时                | 父表更新时                | 子表外键字段要求        | 适用场景                                        |
| :-------------- | :------------------------------------------- | :------------------------ | :------------------------ | :---------------------- | :---------------------------------------------- |
| **NO ACTION**   | 检查子表是否有引用记录，有则**阻止**父表操作 | ❌ 阻止删除                | ❌ 阻止更新                | 无特殊要求（可为 NULL） | 默认行为，与 RESTRICT 完全一致（MySQL 中）      |
| **RESTRICT**    | 检查子表是否有引用记录，有则**阻止**父表操作 | ❌ 阻止删除                | ❌ 阻止更新                | 无特殊要求（可为 NULL） | 默认行为，与 NO ACTION 完全一致（MySQL 中）     |
| **CASCADE**     | 父表变更时**级联同步**到子表                 | ✅ 级联删除子记录          | ✅ 级联更新子记录          | 无特殊要求              | 订单-订单明细强关联、帖子-评论强关联            |
| **SET NULL**    | 父表删除时，子表外键字段**设为 NULL**        | ✅ 设为 NULL（子记录保留） | ✅ 设为 NULL（子记录保留） | **必须允许 NULL**       | 用户注销后，历史订单保留但关联置空              |
| **SET DEFAULT** | 父表变更时，子表外键字段**设为默认值**       | ✅ 设为默认值              | ✅ 设为默认值              | **必须设置 DEFAULT** 值 | **InnoDB 引擎不支持**，仅语法支持（实际不生效） |

```sql
ALTER TABLE 表名 ADD CONSTRAINT 外键名称 FOREIGN KEY (外键字段名) REFERENCES 主表(主表字段名) ON UPDATE 行为 ON DELETE 行为;
```

------



## 多表查询

### 多表关系

1. 一对多（多对一）

案例：部门 与 员工 的关系

关系：一个部门对应多个员工，一个员工对应一个部门

实现：**在多的一方建立外键，指向一的一方**

![image-20260722160647193](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260722160647193.png)

2. 多对多

案例：学生 与 课程 的关系

关系：一个学生可以选修多个课程，一门课程也可以供多个学生选择

实现：**建立第三张中间表，中间表至少包含两个外键，分别关联两方主键**

![image-20260722160926995](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260722160926995.png)

3. 一对一

案例：用户 与 用户详情 的关系

关系：一对一关系，多用于单表拆分，将一张表的基础字段放在一张表中，其他详情字段放在另一张表中，以提升操作效率

实现：**在任意一方添加外键，关联另外一方的主键，并且设置外键为唯一的(UNIQUE)**

![image-20260722161217005](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260722161217005.png)



### 概述

多表查询指从多张表中查询数据

笛卡儿积：笛卡儿积是指在数学中，两个集合A和B的所有组合情况（**在多表查询时，需要消除无效的笛卡儿积**）

示例

```sql
SELECT * FROM emp, dept WHERE emp.dept_id = dept.id;
```



### 分类

#### 连接查询

![image-20260722163456979](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260722163456979.png)

##### 内连接

相当于查询A、B交集部分数据

```sql
-- 隐式内连接
SELECT 字段列表 FROM 表1, 表2 WHERE 条件;

-- 显示内连接
SELECT 字段列表 FROM 表1 [INNER] JOIN 表2 ON 连接条件;
-- 示例
SELECT e.name, d.name FROM emp e JOIN dept d ON e.dept_id = d.id;
```

##### 外连接

使用场景：对于**字段为null的数据也会查找出来**

左外连接：查询**左表**所有数据，以及两表交集部分数据

```sql
SELECT 字段列表 FROM 表1 LEFT [OUTER] JOIN 表2 ON 连接条件;
```

右外连接：查询**右表**所有数据，以及两表交集部分数据

```sql
SELECT 字段列表 FROM 表1 RIGHT [OUTER] JOIN 表2 ON 连接条件;
```

##### 自连接

当前表与自身的连接查询，自连接必须使用表别名

```sql
SELECT 字段列表 FROM 表A 别名1 JOIN 表A 别名2 ON 连接条件;

-- 示例
-- 查询员工 及其 所属领导的名字
SELECT a.name, b.name FROM emp a, emp b ON a.manager_id = b.id;
-- 查询员工 及其 所属领导的名字，如果员工没有领导，也要查询出来
SELECT a.name, b.name FROM emp a JOIN emp b ON a.manager_id = b.id;
```



#### 联合查询

概念：把多次查询的结果合并起来，形成一个新的查询结果集

```sql
SELECT 字段列表 FROM 表A ...
UNION [ALL]
SELECT 字段列表 FROM 表B ...;

-- 示例
-- 将薪资小于5000 和 年龄大于50的员工查询出来
SELECT * FROM emp WHERE salary < 5000
UNION ALL
SELECT * FROM emp WHERE age > 50;
-- 结果去重
SELECT * FROM emp WHERE salary < 5000
UNION
SELECT * FROM emp WHERE age > 50;
```

注意：

1. 对于联合查询的多张表的列数必须保持一致，字段类型也需要保持一致
2. UNION ALL会将所有的数据直接合并起来，UNION会对合并的结果去重



#### 子查询

概念：SQL语句中嵌套SELECT语句，称为嵌套查询，又称子查询

```

```

子查询外部的语句可以是INSERT / UPDATE / DELETE / SELECT 的任何一个

**标量子查询**

子查询结果为单个值（数字、字符串、日期等），最简单的形式

常用操作符：=、!=、>、>=、<、<=

```sql
-- 示例
-- 1. 查询"销售部"的所有员工信息
-- a. 查询"销售部"的id
SELECT id FROM dept WHERE name = '销售部';
-- b. 查询"销售部"的所有员工信息
SELECT * FROM emp WHERE dept_id = (SELECT id FROM dept WEHER name = '销售部');

-- 2. 查询在"东方白"入职之后的员工信息
-- a. 查询"东方白"入职日期
SELECT entrydate FROM emp WHERE name = "东方白";
-- b. 查询在"东方白"入职之后的员工信息
SELECT * FROM emp WHERE entrydate > (SELECT entrydate FROM emp WHERE name = "东方白");
```

**列子查询**

子查询结果为一列

常用操作符如下：

| 操作符       | 功能                                          | 逻辑含义                     | ⚠️ 核心注意点                                                 |
| :----------- | :-------------------------------------------- | :--------------------------- | :----------------------------------------------------------- |
| **`IN`**     | 字段值**等于**子查询返回的**任意一个值**      | 多选一（OR 关系）            | 最常用，逻辑清晰，执行效率较高，子查询结果会自动去重         |
| **`NOT IN`** | 字段值**不等于**子查询返回的**任意一个值**    | 排除集合中所有值（AND 关系） | ⚠️ **子查询结果包含 NULL 时，整个查询返回空**（大坑！）       |
| **`ANY`**    | 字段值与子查询返回的**任意一个值**比较为 TRUE | 至少有一个满足（OR 关系）    | 与 `SOME` 完全等价；常与 `>`、`<`、`=` 等运算符配合使用      |
| **`SOME`**   | 与 `ANY` 完全相同                             | 至少有一个满足（OR 关系）    | `ANY` 和 `SOME` **没有任何区别**，只是 SQL 标准保留了两个关键字 |
| **`ALL`**    | 字段值与子查询返回的**所有值**比较都为 TRUE   | 全部满足（AND 关系）         | 与 `IN` 相反；常与 `>`、`<` 配合使用（如 `> ALL` 表示大于最大值） |

```sql
-- 示例
-- 1. 查询"销售部"和"市场部"的所有员工信息
-- a. 查询"销售部"和"市场部"的部门id
SELECT id FROM dept WHERE name = "销售部" or name = "市场部";
-- b. 按部门id查找员工
SELECT * FROM emp WHERE dept_id IN (SELECT id FROM dept WHERE name = "销售部" or name = "市场部");

-- 2. 查询比"财务部"所有人工资都高的员工信息
-- a. 查询"财务部"所有人工资
SELECT id FROM dept WHERE name = "财务部";
SELECT salary FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "财务部");
-- b. 查询比"财务部"所有人工资都高的员工信息
SELECT * FROM emp WHERE salary > ALL(
    SELECT salary FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "财务部")
);

-- 3. 查询比"研发部"中任意一人工资高的员工信息
-- a. 查询"研发部"所有人工资
SELECT id FROM dept WHERE name = "研发部";
SELECT salary FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "研发部");
-- b. 查询比"研发部"中任意一人工资高的员工信息
SELECT * FROM emp WHERE salary > ANY(
    SELECT salary FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "研发部")
);
```

**行子查询**

子查询结果为一行

常用操作符：=、!=、IN、NOT、IN

```sql
-- 示例
-- 1. 查询与"张无忌"的薪资及直属领导相同的员工信息
-- a. 查询"张无忌"的薪资及直属领导
SELECT salary, manager_id WHERE name = "张无忌";
-- b. 查询与"张无忌"的薪资及直属领导相同的员工信息
SELECT * FROM emp WHERE (salary, manager_id) = (SELECT salary, manager_id WHERE name = "张无忌");
```

**表子查询**

子查询结果为多行多列

常用操作符：IN

```sql
-- 示例
-- 1. 查询与"鹿杖客"、"宋远桥"的职位和薪资相同的员工信息
-- a. 查询"鹿杖客"、"宋远桥"的职位和薪资
SELECT job, salary FROM emp WHERE name = "鹿杖客" or name = "宋远桥";
-- b. 查询与"鹿杖客"、"宋远桥"的职位和薪资相同的员工信息
SELECT * FROM emp WHERE (job, salary) IN (
    SELECT job, salary FROM emp WHERE name = "鹿杖客" or name = "宋远桥"
);

-- 2. 查询入职日期是"2006-01-01"之后的员工信息，及其部门信息
-- a. 查询入职日期是"2006-01-01"之后的员工信息
SELECT * FROM emp WHERE entrydate > "2006-01-01";
-- b. 联合查询
SELECT e.*, d.* FROM (
    SELECT * FROM emp WHERE entrydate > "2006-01-01") e LEFT JOIN dept d ON e.dept_id = d.id;
```



练习

```tex
1. 查询员工的姓名、年龄、职位、部门信息。
2. 查询年龄小于30岁的员工姓名、年龄、职位、部门信息。
3. 查询拥有员工的部门ID、部门名称。
4. 查询所有年龄大于40岁的员工, 及其归属的部门名称; 如果员工没有分配部门, 也需要展示出来。
5. 查询所有员工的工资等级。
6. 查询 "研发部" 所有员工的信息及工资等级。
7. 查询 "研发部" 员工的平均工资。
8. 查询工资比 "灭绝" 高的员工信息。
9. 查询比平均薪资高的员工信息。
10. 查询低于本部门平均工资的员工信息。
11. 查询所有的部门信息, 并统计部门的员工人数。
12. 查询所有学生的选课情况, 展示出学生名称, 学号, 课程名称
```

```sql
-- 1
SELECT e.name, e.age, e.job, d.* FROM emp e, dept d WHERE e.dept_id = d.id;

-- 2
SELECT e.name, e.age, e.job, d.* FROM (
    SELECT * FROM emp e WHERE e.age < 30
) e JOIN dept d ON e.dept_id = d.id;

-- 3
-- a. 获取所有员工的部门id
SELECT dept_id FROM emp;
-- b. 
SELECT * FROM dept WHERE id IN (SELECT dept_id FROM emp);

-- 4
-- a. 获取所有年龄大于40岁的员工
SELECT * FROM emp WHERE age > 40;
-- b
SELECT e.*, d.name FROM (SELECT * FROM emp WHERE age > 40) e LEFT JOIN dept d ON e.dept_id = d.id;

-- 5
SELECT e.*, s.grade FROM emp e LEFT JOIN salgrade s ON e.salary BETWEEN s.losal AND s.hisal;

-- 6
SELECT e.*, s.grade FROM (
    SELECT * FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "研发部")
) e LEFT JOIN salgrade s ON e.salary BETWEEN s.losal AND s.hisal;

-- 7
SELECT avg(salary) FROM emp WHERE dept_id = (SELECT id FROM dept WHERE name = "研发部");

-- 8
SELECT * FROM emp WHERE salary > (SELECT salary FROM emp WHERE name = "灭绝");

-- 9
SELECT * FROM emp WHERE salary > (SELECT avg(salary) FROM emp);

-- 10
-- a.查询部门平均薪资
SELECT avg(e1.salary) FROM emp e1 WHERE e1.dept_id = 1;
-- b
SELECT * FROM emp e2 WHERE e2.salary < (SELECT avg(e1.salary) FROM emp e1 WHERE e1.dept_id = e2.dept_id);

-- 11
-- a.查询部门员工人数
SELECT count(*) FROM emp WHERE dept_id = 1;
-- b
SELECT d.*, (SELECT count(*) FROM emp WHERE dept_id = d.id) FROM dept d;

-- 12
SELECT s.name, s.no, c.name FROM student s, student_course sc, course c 
WHERE s.id = sc.studentid and c.id = sc.courseid;
```

------



## 事务

概念：事务 是一组操作的集合，它是一个不可分割的工作单位，事务会把所有的操作**作为一个整体**一起向系统提交或撤销操作请求，即			这些操作**要么同时成功，要么同时失败**

### 事务操作

方式1：

```sql
-- 设置手动提交
SELECT @@autocommit;
SET @@autocommit = 0;

-- 提交
COMMIT ;

-- 回滚
ROLLBACK;
```

方式2：

```sql
-- 开启事务
START TRANSACTION; 或 BEGIN;

-- 提交
COMMIT ;

-- 回滚
ROLLBACK;
```



### 特性

**原子性**（Atomicity）：事务是不可分割的最小操作单元，要么全部成功，要么全部失败

**一致性**（Consistency）：事务完成时，必须使所有的数据都保持一致状态

**隔离**性（Isolation）：数据库系统提供的隔离机制，保证事务在不受外部并发操作影响的独立环境下运行

**持久性**（Durability）：事务一旦提交或回滚，他对数据库中的数据的改变就是永久的



### 事务并发三大问题

| 问题           | 英文名称            | 核心描述                                                     | 发生场景                                                     | 本质问题                               |
| :------------- | :------------------ | :----------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------- |
| **脏读**       | Dirty Read          | 一个事务读到了**另一个事务未提交**的数据                     | 事务 A 修改数据但未提交，事务 B 读取了该数据。若 A 回滚，B 读到的就是“脏数据” | 读取到**临时/无效**数据                |
| **不可重复读** | Non-Repeatable Read | 同一事务中**两次读取同一条记录**，结果不同                   | 事务 A 先查询某行，事务 B 修改该行并提交，事务 A 再次查询时数据已变 | 对**同一行数据**前后不一致             |
| **幻读**       | Phantom Read        | 同一事务中**两次查询符合条件的数据行数**不同（出现“幻影行”） | 事务 A 查询某条件无数据，准备插入时却发现数据已存在（被事务 B 插入并提交） | 对**数据集合**前后不一致，出现“幻影”行 |



### 事务隔离级别

| 隔离级别           | 脏读           | 不可重复读 | 幻读                                          | 并发性能               |
| :----------------- | :------------- | :--------- | :-------------------------------------------- | :--------------------- |
| `READ UNCOMMITTED` | ❌ **可能发生** | ❌ 可能发生 | ❌ 可能发生                                    | 最高                   |
| `READ COMMITTED`   | ✅ 已解决       | ❌ 可能发生 | ❌ 可能发生                                    | 较高                   |
| `REPEATABLE READ`  | ✅ 已解决       | ✅ 已解决   | ⚠️ 部分解决（MySQL InnoDB 通过 MVCC + 间隙锁） | 较低                   |
| `SERIALIZABLE`     | ✅ 已解决       | ✅ 已解决   | ✅ 已解决                                      | **最低**（串行化执行） |

```sql
-- 查看事务隔离级别
SELECT @@TRANSACTION_ISOLATION

-- 设置事务隔离级别
SET [SESSION | GLOBAL] TRANSACTION ISOLATION LEVEL { 
READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE }
```

注意：事务的隔离级别越高，数据越安全，但是性能越低

------



## 存储引擎

### MySQL体系结构

![image-20260724163231103](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260724163231103.png)



**连接层**

最上层是一些客户端和链接服务，主要完成一些类似于连接处理、授权认证、及相关的安全方案。服务器也会为安全接入的每个客户端验证它所具有的操作权限。

**服务层**

第二层架构主要完成大多数的核心服务功能，如 SQL 接口，并完成缓存的查询，SQL 的分析和优化，部分内置函数的执行。所有跨存储引擎的功能也在这一层实现，如 过程、函数等。

**引擎层**

存储引擎真正的负责了 MySQL 中数据的存储和提取，服务器通过 API 和存储引擎进行通信。不同的存储引擎具有不同的功能，这样我们可以根据自己的需要，来选取合适的存储引擎。

**存储层**

主要是将数据存储在文件系统之上，并完成与存储引擎的交互。



### 存储引擎简介

存储引擎就是存储数据、建立索引、更新/查询数据等技术的**实现方式**

存储引擎是**基于表**的，而不是基于库的，所以存储引擎也可被称为表类型

```sql
-- 在创建表时，指定存储引擎s
CREATE TABLE 表名(
    ...
)ENGINE=INNODB [COMMENT 表注释]

-- 查看当前数据库支持的存储引擎
SHOW ENGINES;
```



### 存储引擎特点

#### InnoDB

介绍：InnoDB是一种兼顾可靠性和高性能的通用存储引擎，在MySQL 5.5之后，InnoDB是默认的MySQL存储引擎

特点：

1. DML操作遵循ACID模型，支持事务
2. 行级锁，提高并发访问性能
3. 支持外键 FOREGIN KEY约束，保证数据的完整性和正确性

文件：

xxx.ibd：xxx代表的是表名，innoDB引擎的每张表都会对应这样一个表空间文件，存储该表的表结构（frm，sdi）、数据和索引

参数：innodb_file_per_table

**逻辑存储结构**：

![image-20260724165444089](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260724165444089.png)



#### MyISAM

介绍：MyISAM是MySQL早期的默认存储引擎

特点：

1. 不支持事务，不支持外键
2. 支持**表锁**，不支持行锁
3. 访问速度快

文件：

xxx.sdi：存储表结构信息

xxx.MYD：存储数据

xxx.MYI：存储索引



#### Memory

介绍：Memory引擎的表数据是存储在**内存**中的，由于受到硬件问题或断电问题的影响，只能将这些表作为**临时表或缓存使用**

特点：

1. 内存存放
2. hash索引（默认）

文件：

xxx.sdi：存储表结构信息



#### 对比

| 特点             | InnoDB                            | MyISAM                      | Memory                            | ⚠️ 核心影响                                        |
| :--------------- | :-------------------------------- | :-------------------------- | :-------------------------------- | :------------------------------------------------ |
| **存储限制**     | **64TB**                          | 有（256TB，取决于文件系统） | 有（受 max_heap_table_size 限制） | InnoDB 支持最大数据量，Memory 受内存限制          |
| **事务安全**     | ✅ **支持**（ACID 事务）           | ❌ 不支持                    | ❌ 不支持                          | InnoDB 是唯一支持事务的引擎                       |
| **锁机制**       | **行锁**（行级锁 + 间隙锁）       | **表锁**                    | **表锁**                          | InnoDB 并发性能最好，MyISAM 写入时锁定整表        |
| **B+Tree 索引**  | ✅ 支持（主键索引 + 辅助索引）     | ✅ 支持                      | ✅ 支持                            | 三大引擎都支持 B+Tree 索引                        |
| **Hash 索引**    | ❌ 不支持（仅自适应哈希）          | ❌ 不支持                    | ✅ **支持**（等值查询极快）        | Memory 引擎的哈希索引适合等值查询，不适合范围查询 |
| **全文索引**     | ✅ 支持（**5.6+**）                | ✅ 支持（原生支持）          | ❌ 不支持                          | MyISAM 原生支持全文索引，InnoDB 从 5.6 开始支持   |
| **空间使用**     | **高**（两份存储：数据 + 索引）   | **低**（数据和索引分离）    | N/A（内存存储）                   | InnoDB 占用更多磁盘，MyISAM 更省空间              |
| **内存使用**     | **高**（缓冲池 cache 数据和索引） | **低**（仅缓存索引）        | **中等**（全表驻留内存）          | InnoDB 吃内存提升性能，MyISAM 内存占用小          |
| **批量插入速度** | **低**（事务+行锁开销）           | **高**（表锁+批量优化）     | **高**（内存操作）                | MyISAM 适合批量导入，InnoDB 适合 OLTP             |
| **支持外键**     | ✅ **支持**（物理外键）            | ❌ 不支持                    | ❌ 不支持                          | 只有 InnoDB 支持外键约束                          |



### 存储引擎选择

在选择存储引擎时，应该根据应用系统的特点选择合适的存储引擎。对于复杂的应用系统，还可以根据实际情况选择多种存储引擎进行组合。

- InnoDB：是 Mysql 的默认存储引擎，支持事务、外键。如果应用对事务的完整性有比较高的要求，在并发条件下要求数据的一致性，数据操作除了插入和查询之外，还包含很多的更新、删除操作，那么 InnoDB 存储引擎是比较合适的选择。
- MyISAM：如果应用是以读操作和插入操作为主，只有很少的更新和删除操作，并且对事务的完整性、并发性要求不是很高，那么选择这个存储引擎是非常合适的。
- MEMORY：将所有数据保存在内存中，访问速度快，通常用于临时表及缓存。MEMORY 的缺陷就是对表的大小有限制，太大的表无法缓存在内存中，而且无法保障数据的安全性。

注意：

绝大多数场景下都使用InnoDB，且MyISAM与Memory的职责已逐渐分别被MongoDB、Redis所取代

------



## Linux系统下运行

### 启动服务

```bash
systemctl start mysqld

systemctl restart mysqld

systemctl stop mysqld
```

### 查询自动生成的root用户密码

```bash
grep 'temporary password' /var/log/mysqld.log
```

登录到 MySQL 之后，需要将自动生成的不便记忆的密码修改了，修改成自己熟悉的便于记忆的密码。

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '1234';
```

执行上述的 SQL 会报错，原因是因为设置的密码太简单，密码复杂度不够。我们可以设置密码的复杂度为简单类型，密码长度为 4。

```sql
set global validate_password.policy = 0;
set global validate_password.length = 4;
```

降低密码的校验规则之后，再次执行上述修改密码的指令。

### 创建用户

默认的 root 用户只能当前节点[localhost](https://link.wtturl.cn/?target=https%3A%2F%2Flocalhost&scene=im&aid=497858&lang=zh)访问，是无法远程访问的，我们还需要创建一个 root 账户，用于远程访问

```sql
create user 'root'@'%' IDENTIFIED WITH mysql_native_password BY '1234';

-- MySQL 8.0之后
-- 直接用默认认证方式创建用户
CREATE USER 'root'@'%' IDENTIFIED BY '1234';

-- 或者明确指定 caching_sha2_password
CREATE USER 'root'@'%' IDENTIFIED WITH caching_sha2_password BY '1234';
```

### 并给 root 用户分配权限

```sql
grant all on *.* to 'root'@'%';
```

### 开放端口

```bash
# 开放 3306 端口
sudo firewall-cmd --permanent --add-port=3306/tcp

# 重新加载防火墙规则
sudo firewall-cmd --reload

# 查看已开放的端口
sudo firewall-cmd --list-ports
```

------



## 索引

### 概述

索引（index）是帮助 MySQL**高效获取数据**的**数据结构 (有序)**。在数据之外，数据库系统还维护着满足特定查找算法的数据结构，这些数据结构以某种方式引用（指向）数据， 这样就可以在这些数据结构上实现高级查找算法，这种数据结构就是索引。

![image-20260727174045758](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260727174045758.png)

注意：上述二叉树的索引结构只是一个示例图，并不是真正的索引结构

优缺点：

| **优势** | 1. **提升检索效率**：通过索引快速定位数据，大幅减少全表扫描，降低磁盘 I/O 成本。 2. **辅助排序**：索引本身是有序结构，可避免额外排序操作，减少 CPU 消耗（尤其在 `ORDER BY` 或分组场景）。 |
| -------- | :----------------------------------------------------------- |
| **劣势** | 1. **占用存储空间**：索引独立存储，需要额外的磁盘/内存空间（尤其是联合索引或大表）。 2. **降低写性能**：`INSERT`、`UPDATE`、`DELETE` 时需同步维护索引结构，导致写操作变慢（索引越多，维护成本越高）。 |



### 结构

| 索引结构                  | 核心特点                                                     |
| :------------------------ | :----------------------------------------------------------- |
| **B+Tree 索引**           | 最通用、最常用的索引类型，InnoDB 和 MyISAM 均支持。采用多路平衡树结构，支持**等值查询**和**范围查询**，时间复杂度稳定为 O(log n)。 |
| **Hash 索引**             | 基于哈希表实现，仅支持**精确匹配**（`=` 或 `IN`），**不支持范围查询**（如 `>`、`BETWEEN`）。在 InnoDB 中作为自适应哈希索引存在，默认关闭，Memory 引擎默认使用。 |
| **R-tree（空间索引）**    | MyISAM 引擎特有，用于地理空间数据类型（如 GIS 中的点、线、面）。使用较少，MySQL 8.0 后 InnoDB 也支持空间索引，但底层采用 R-tree 变体。 |
| **Full-text（全文索引）** | 基于倒排索引实现，用于对文本内容进行关键词搜索（如 `MATCH ... AGAINST`）。适用于大量文本检索场景，类似 Elasticsearch 的原理。 |

注意：我们平常所说的索引，如果没有特别指明，都是指B+树结构组织的索引



### 分类

| 分类         | 含义                                     | 特点                                                         | 关键字                                |
| :----------- | :--------------------------------------- | :----------------------------------------------------------- | :------------------------------------ |
| **主键索引** | 针对表中主键字段创建的索引               | 默认自动创建，**一张表只能有一个**；要求值唯一且非空（NOT NULL + UNIQUE） | `PRIMARY`                             |
| **唯一索引** | 避免表中某列的值重复                     | **可以有多个**；允许有 NULL 值（但 NULL 只能有一个，视存储引擎而定） | `UNIQUE`                              |
| **常规索引** | 快速定位特定数据                         | **可以有多个**；无唯一性要求，是最普通的索引类型，用于提升查询效率 | 无专用关键字（直接 `INDEX` 或 `KEY`） |
| **全文索引** | 对文本内容进行关键词搜索，而非比较索引值 | **可以有多个**；适用于 `CHAR`、`VARCHAR`、`TEXT` 类型字段，支持自然语言和布尔模式搜索 | `FULLTEXT`                            |

在InnoDB存储引擎中，根据索引的存储形式，又可以分为以下两种：

| 分类                            | 含义                                                         | 特点                                                         |
| :------------------------------ | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **聚集索引（Clustered Index）** | 索引和数据存储在一起，索引结构的**叶子节点直接保存了完整行数据** | 索引顺序与数据物理存储顺序一致，**必须有序，且一张表只能有一个** |
| **二级索引（Secondary Index）** | 索引和数据分开存储，索引结构的**叶子节点存储的是对应的主键值** | **可以存在多个**，查询时需通过主键回表获取完整行数据         |

聚集索引选取规则：

1. 如果存在主键，主键索引就是聚集索引
2. 如果不存在主键，将使用第一个唯一（UNIQUE）索引作为聚集索引
3. 如果表没有主键也没有合适的唯一索引，则InnoDB会自动生成一个rowid作为隐藏的聚集索引

![image-20260727190220898](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260727190220898.png)



### 语法

**创建索引**

```sql
CREATE [UNIQUE | FULLTEXT] INDEX 索引名 ON 表名(字段名1, 字段名2...);
```

**查看索引**

```sql
SHOW INDEX FROM 表名;
```

**删除索引**

```sql
DROP INDEX 索引名 ON 表名;
```



### SQL性能分析

#### SQL执行频率

```sql
SHOW GLOBAL STATUS LIKE 'Com_______';
```

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260727201033061.png" alt="image-20260727201033061" style="zoom: 50%;" />



#### 慢查询日志

慢查询日志记录了所有执行时间超过指定参数（long_query_time，单位：秒，默认10秒）的所有SQL语句的日志

MySQL的慢查询日志默认没有开启，需要在MySQL的配置文件（/etc/my.cnf）中配置如下信息：

```sql
# 开启MySQL慢查询日志开关
slow_query_log = 1
# 设置慢日志的时间为2秒，SQL语句执行时间超过2秒，就会被视为慢查询，记录慢查询日志
long_query_time = 2
```



#### profile详情

show profiles 能够在做SQL优化时帮助我们了解时间都耗费到哪里去了

**配置**

```sql
-- 查看是否支持profile
SELECT @@have_profiling;

-- 查看profiling是否打开
SELECT @@profiling;

-- 开启profiling
SET profiling = 1;
```

**使用**

```sql
-- 查看每一条SQL的耗时基本情况
show profiles;

-- 查看指定query_id的SQL语句各个阶段的耗时情况
show profile for query qurey_id;

-- 查看指定query_id的SQL语句CPU的使用情况
show profile cpu for query query_id;
```



#### explain执行计划

EXPLAIN 或者 DESC 命令获取MySQL如何执行SELECT语句的信息，包括在SELECT语句执行过程中表如何连接和连接的顺序

```sql
-- 直接在SELECT语句前面加上关键字EXPLAIN / DESC
EXPLAIN SELECT 字段列表 FROM 表名 WHERE 条件;
```

![image-20260728161601987](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260728161601987.png)

![image-20260728161639286](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260728161639286.png)

各个字段含义：

id：

​	select查询的序列号，表示查询中执行select子句或者是操作表的顺序（id相同，执行顺序从上到下；id不同，值越大，越先执行）

select_type：

​	表示SELECT的类型，常见的取值有SIMPLE（简单表，即不使用表连接或子查询）、PRIMARY（主查询，即外键的查询）、UNION（UNION中的第二个或者后面的查询语句）、SUBQUERY（SELECT/WHERE 之后包含了子查询）等

type：

​	表示连接类型，性能由好到差的连接类型为NULL、system、const、eq_ref、ref、range、index、all

possible_key：

​	显示可能应用在这张表上的索引，一个或多个

Key：

​	实际使用的索引，如果为NULL，则未使用索引

Key_len：

​	表示索引中使用的字节数，该值为索引字段最大可能长度，并非实际使用长度，在不损失精确性的前提下，长度越短越好

rows：

​	MySQL认为必须要执行查询的行数，在innoDB引擎的表中，是一个估计值，可能并不总是准确的

filtered：

​	表示返回结果的行数占需读取行数的百分比，filtered的值越大越好



### 使用规则

设存在一个user表，id有主键索引，phone、name有普通索引，（profession、age、status）按此顺序有联合索引

#### 最左前缀法则

如果索引了多列（联合索引），要遵守最左前缀法则。

最左前缀法则指的是查询从最左列开始，并且不跳过索引中的列，如果跳跃某一列，**索引将部分失效（后面的字段索引失效）**

```sql
-- 全部生效
select * from user where profession = '软件工程' and age = 31 and status = '0';

-- 全部生效，存在即可，与书写顺序无关
select * from user where age = 31 and status = '0' and profession = '软件工程';

-- 全部不生效
select * from user where age = 31 and status = '0';

-- profession和age的索引生效
select * from user where profession = '软件工程' and age = 31;

-- 只有profession的索引生效，中间跳过了age，后面的就都不生效
select * from user where profession = '软件工程' and status = '0';
```



#### 范围查询

联合索引中，出现范围查询（>,<）[颜文字可爱捏~]，**范围查询右侧的列索引失效**

```sql
-- profession和age的索引生效，status的索引失效
select * from user where profession = '软件工程' and age > 31 and status = '0';

-- 全部生效
select * from user where profession = '软件工程' and age >= 31 and status = '0';
```



#### 索引列运算

不要在索引列上进行运算操作，**索引将失效**

```sql
-- phone的索引失效
select * from user where substring(phone, 10, 2) = '15';
```



#### 字符串不加引号

字符串类型字段使用时，不加引号，**索引将失效**

```sql
-- profession和age的索引生效，status的索引失效
select * from user where profession = '软件工程' and age = 31 and status = '0';

-- phone的索引失效
select * from user where phone = 17799990015;
```



#### 模糊查询

如果仅仅是尾部模糊匹配，索引不会失效

如果是头部模糊匹配，**索引失效**

```sql
-- profession的索引生效
select * from user where profession like '软件%';

-- profession的索引失效
select * from user where profession like '%工程';

-- profession的索引失效
select * from user where profession like '%工%';
```



#### or连接的条件

用or分割开的条件，如果or前的条件中的列有索引，而后面的列中没有索引，那么涉及的索引都不会被用到

```sql
-- 注：age没有索引
-- 全部不生效
select * from user where id = 10 or age = 23;

-- 全部不生效
select * from user where phone = '17799990017' or age = 23;
```



#### 数据分布影响

如果MySQL评估使用索引比全表更慢，则不使用索引

```sql
-- 注：user表中的phone字段范围是17799990001-17799990023

-- 不使用索引
select * from user where phone >= '17799990000';

-- 使用索引
select * from user where phone >= '17799990015';
```



#### SQL提示

SQL提示是优化数据库的一个重要手段

简单来说，就是在SQL语句中加入一些人为的提示来达到优化操作的目的

```sql
-- 假设procession既有和age、status的联合索引，又有自己的单列索引idx_user_pro

-- use index 建议
-- 使用单列索引
select * from user use index(idx_user_pro) where profession = '软件工程';

-- ignore index 忽略
-- 使用联合索引
select * from user use index(idx_user_pro) where profession = '软件工程';

-- force index 强制
-- 使用单列索引
select * from user use index(idx_user_pro) where profession = '软件工程';
```



#### 覆盖索引

尽量使用覆盖索引（查询使用了索引，并且需要返回的列，在该索引中已经全部能够找到），减少select *

```sql
-- 非覆盖索引，需要回表查询，效率相对较低
select * from user where profession = '软件工程' and age = 31 and status = '0';

-- 覆盖索引，无需回表查询，在二级索引中即可返回所需字段，效率相对较高
select id, profession, age, status from user where profession = '软件工程' and age = 31 and status = '0';
```



#### 前缀索引

当字段类型为字符串（varchar，text等）时，有时候需要索引很长的字符串，这会让索引变得很大，查询时，浪费大量的磁盘IO，影响查询效率。此时可以只将字符串的一部分前缀建立索引，这样可以大大节约索引空间，从而提高索引效率

**语法**

```sql
create index idx_xxx on table_name(column(n));
```

**前缀长度**

可以根据索引的选择性来决定，而选择性是指不重复的索引值（基数）和数据表的记录总数的比值，索引选择性越高则查询效率越高

唯一索引的选择性是1，这是最好的索引选择性，性能也是最好的

```sql
select count(distinct email) / count(*) from user;
-- 1.000

select count(distinct substring(email, 1, 10)) / count(*) from user;
-- 1.000

select count(distinct substring(email, 1, 9)) / count(*) from user;
-- 0.995

select count(distinct substring(email, 1, 8)) / count(*) from user;
-- 0.995

select count(distinct substring(email, 1, 6)) / count(*) from user;
-- 0.973

select count(distinct substring(email, 1, 5)) / count(*) from user;
-- 0.973

select count(distinct substring(email, 1, 4)) / count(*) from user;
-- 0.903

-- 此时选择email的前5位作为前缀索引是不错的选择
```

![image-20260728202356319](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260728202356319.png)

注意：

利用前缀索引在B+树底层找到对应的数据后，不会只返回找到的这一条数据，因为前缀索引存在重复，即前面提到的选择性<1

MySQL会顺着链表继续查询是否还有匹配的数据



#### 单列索引与联合索引

单列索引：即一个索引只包含单个列。

联合索引：即一个索引包含了多个列。

在业务场景中，如果存在多个查询条件，考虑针对于查询字段建立索引时，建议建立联合索引，而非单列索引

```sql
-- phone和name都是单列索引，只选择phone索引，对于未覆盖的name字段需要回表查询，效率相对较低
select id, phone, name from tb_user where phone = '17799990010' and name = '韩信';
```



### 设计原则

1. 针对于数据量较大（一百万条以上），且查询比较频繁的表建立索引。 

2. 针对于常作为查询条件（where）、排序（order by）、分组（group by）操作的字段建立索引。 

3. 尽量选择区分度高的列作为索引，尽量建立唯一索引，区分度越高，使用索引的效率越高。 

4. 如果是字符串类型的字段，字段的长度较长，可以针对于字段的特点，建立前缀索引。 

5. 尽量使用联合索引，减少单列索引，查询时，联合索引很多时候可以覆盖索引，节省存储空间，避免回表，提高查询效率。

6. 要控制索引的数量，索引并不是多多益善，索引越多，维护索引结构的代价也就越大，会影响增删改的效率。 

7. 如果索引列不能存储 NULL 值，请在创建表时使用 NOT NULL 约束它。当优化器知道每列是否包含 NULL 值时，它可以更好地确定哪个索引最有效地用于查询

------



## SQL优化

### 插入数据

#### 批量插入

```sql
insert into tb_test values(1,'Tom'),(2,'Cat'),(3,'Jerry');
```

#### 手动提交事务

```sql
start transaction;
insert into tb_test values(1,'Tom'),(2,'Cat'),(3,'Jerry');
insert into tb_test values(4,'Tom'),(5,'Cat'),(6,'Jerry');
insert into tb_test values(7,'Tom'),(8,'Cat'),(9,'Jerry');
commit;
```

#### 主键顺序插入

```sql
-- 主键乱序插入：8 1 9 21 88 2 4 15 89 5 7 3
-- 主键顺序插入：1 2 3 4 5 7 8 9 15 21 88 89
```

#### load指令

如果一次性需要插入大批量数据，使用insert语句插入性能较低，此时可以使用MySQL数据库提供的load指令进行插入：

```sql
-- 客户端连接服务端时，加上参数 --local-infile
mysql --local-infile -u root -p;

-- 设置全局参数local_infile为1，开启从本地加载文件导入数据的开关
set global local_infile = 1;

-- 执行load指令将提前准备好的数据，加载到表结构中
load data local infile '/root/sql1.log' into table 表名 fields terminated by ',' lines terminated by '\n';
```



### 主键优化

#### 数据组织方式

在InnoDB存储引擎中，表数据都是根据主键顺序组织存放的，这种存储方式的表称为**索引组织表**（index organized table **IOT**）

#### 页分裂

页可以为空，也可以填充一半，也可以填充100%

每个页包含了2~N行数据（如果一行数据过大，会行溢出），根据主键排列

![image-20260729193433433](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260729193433433.png)

![image-20260729193453585](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260729193453585.png)

![image-20260729193524193](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260729193524193.png)

#### 页合并

当删除一行记录时，实际上记录并没有被物理删除，只是记录被标记（flaged）为删除并且它的空间变得允许被其他记录声明使用

当页中删除的记录达到 MERGE_THRESHOLD （默认为页的50%），InnoDB会开始寻找最靠近的页（前或后）看看是否可以将两个页

合并以优化空间使用

![image-20260729193915484](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260729193915484.png)

![image-20260729193942276](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260729193942276.png)

注意：MERGE_THRESHOLD：合并页的阈值，可以自己设置，在创建表或者创建索引时指定



#### 主键设计原则

1. 满足业务需求的情况下，尽量降低主键的长度
2. 插入数据时，尽量选择顺序插入，选择使用 AUTO_INCREMENT 自增主键
3. 尽量不要使用 UUID 做主键或者是其他自然主键，如身份证号
4. 业务操作时，避免对主键的修改



### ORDER BY 优化

#### Extra信息

Using filesort：

通过表的索引或全表扫描，读取满足条件的数据行，然后在**排序缓冲区** sort buffer 中完成排序操作，所有不是通过索引直接返回排序结果的排序都叫 FileSort 排序

Using index：通过**有序索引**顺序扫描直接返回有序数据，这种情况即为 using index，不需要额外排序，**操作效率高**

示例

```sql
-- 没有创建索引时，根据 age, phone 进行排序
explain select id,age,phone from tb_user order by age , phone;
-- Using filesort，因为无索引

-- 创建索引
create index idx_user_age_phone_aa on tb_user (age,phone);

-- 创建索引后，根据 age, phone 进行升序排序
explain select id,age,phone from tb_user order by age , phone;
-- Using index，因为有索引

-- 创建索引后，根据 age, phone 进行降序排序
explain select id,age,phone from tb_user order by age desc , phone desc ;
-- Using index，因为有倒排索引

-- 创建索引后，根据 age, phone 进行升序排序
explain select id,age,phone from tb_user order by phone, age;
-- Using filesort，因为违反了最左前缀法则，设置的索引age在phone前面

-- 根据 age, phone 进行排序一个升序，一个降序
explain select id,age,phone from tb_user order by age asc , phone desc;
-- Using filesort，因为创建的索引都是升序

-- 创建索引
create index idx_user_age_phone_ad on tb_user (age asc,phone desc);

-- 根据 age, phone 进行排序一个升序，一个降序
explain select id,age,phone from tb_user order by age asc , phone desc;
-- Using index，因为创建了age升序，phone降序的索引
```



#### 设计原则

1. 根据排序字段建立合适的索引，多字段排序时，也遵循最左前缀法则
2. 尽量使用覆盖索引
3. 多字段排序，一个升序一个降序，此时需要注意联合索引在创建时的规则（ASC / DESC）
4. 如果不可避免的出现filesort，大数据量排序时，可以适当增大排序缓冲区大小 sort_buffer_size （默认256k）



### GROUP BY 优化

在分组操作时，可以通过索引来提高效率

分组操作时，索引的使用也是满足最左前缀法则的

示例

```sql
-- 执行分组操作，根据 profession 字段分组
explain select profession , count (*) from tb_user group by profession ;
-- 没用到索引，因为没有

-- 创建索引
create index idx_user_pro_age_sta on tb_user(profession, age, status);

-- 执行分组操作，根据 profession 字段分组
explain select profession , count (*) from tb_user group by profession ;
-- 用到索引，因为有

-- 执行分组操作，根据 profession 字段分组
explain select profession , count (*) from tb_user group by age ;
-- 没用到索引，因为违法最左前缀法则，没有profession

-- 执行分组操作，根据 profession 字段分组
explain select profession , count (*) from tb_user where profession = '软件工程' group by age ;
-- 用到索引，因为有profession，符合最左前缀法则
```



### COUNT优化

- count () 是一个聚合函数，对于返回的结果集，一行行地判断，如果 count 函数的参数不是 NULL，累计值就加 1，否则不加，最后返回累计值。
- 用法：count (*)、count (主键)、count (字段)、count (1)

#### count（主键）

InnoDB 引擎会遍历整张表，把每一行的主键 id 值都取出来，返回给服务层。服务层拿到主键后，直接按行进行累加 (主键不可能为 null)。

#### count（字段）

没有 not null 约束：InnoDB 引擎会遍历整张表把每一行的字段值都取出来，返回给服务层，服务层判断是否为 null，不为 null，计数累加。

有 not null 约束：InnoDB 引擎会遍历整张表把每一行的字段值都取出来，返回给服务层，直接按行进行累加。

#### count（1）

InnoDB 引擎遍历整张表，但不取值。服务层对于返回的每一行，放一个数字 “1” 进去，直接按行进行累加。

#### count（*）

InnoDB 引擎并不会把全部字段取出来，而是专门做了优化，不取值，服务层直接按行进行累加。

按照**效率排序**的话，count (字段) < count (主键 id) < count (1) ≈ count ( * )，所以**尽量使用 count ( * )**



### UPDATE优化

```sql
-- 有主键索引，只锁住当前行，其他事务可以操作其他行
update student set no = '2000100100' where id = 1 ;

-- 没有索引，锁住整张表，其他事务不能操作这张表
update student set no = '2000100105' where name = '韦一笑';
```

InnoDB 的行锁是针对索引加的锁，不是针对记录加的锁，并且该**索引不能失效**，否则会从**行锁升级为表锁**



## 视图

视图（View）是一种**虚拟存在**的表。视图中的数据并**不在数据库中实际存在**，行和列数据来自定义视图的查询中使用的表，并且是在使用视图时动态生成的

通俗的讲，视图只保存了查询的 SQL 逻辑，不保存查询结果。所以我们在创建视图的时候，主要的工作就落在创建这条 SQL 查询语句上

### 语法

```sql
-- 创建
CREATE [OR REPLACE] VIEW 视图名称 AS SELECT语句 [WITH [CASCADED | LOCAL] CHECK OPTION];

-- 查询
-- 1. 查看创建视图语句
SHOW CREATE VIEW 视图名称;
-- 2. 查看视图数据
SELECT * FROM 视图名称 ...;

-- 修改
-- 方式一
CREATE [OR REPLACE] VIEW 视图名称 AS SELECT语句 [WITH [CASCADED | LOCAL] CHECK OPTION];
-- 方式二
ALTER VIEW 视图名称 AS SELECT语句 [WITH [CASCADED | LOCAL] CHECK OPTION];

-- 删除
DROP VIEW [IF EXISTS] 视图名称 ...;
```



### 检查选项

当使用 WITH CHECK OPTION 子句创建视图时，MySQL 会通过视图检查正在更改的每个行，例如 插入，更新，删除，以使其符合视图的定义。MySQL 允许基于另一个视图创建视图，它还会检查依赖视图中的规则以保持一致性。为了确定检查的范围，mysql 提供了两个选项：CASCADED 和 LOCAL，默认值为 CASCADED 

#### CASCADED

依赖的全部都要检查

```sql
create or replace view stu_v_1 as select id, name from student where id <= 20;
-- 成功，因为未设置检查选项
insert into stu_v_1 values (7, 'Tom');
-- 成功，因为未设置检查选项
insert into stu_v_1 values (23, 'Tom');

create or replace view stu_v_2 as select id, name from stu_v_1 where id >= 10 with cascaded check option ;
-- 失败，因为违反了v2设置的检查选项id >= 10
insert into stu_v_2 values (7, 'Tom');
-- 失败，因为违反了v2级联的v1设置的检查选项id <= 20
insert into stu_v_2 values (23, 'Tom');
-- 成功，因为两个检查选项都通过
insert into stu_v_2 values (15, 'Tom');

create or replace view stu_v_3 as select id, name from stu_v_2 where id <= 15;
-- 成功，因为v2,v1的检查选项都通过而v3未设置检查选项
insert into stu_v_3 values (11, 'Tom');
-- 成功，因为v2,v1的检查选项都通过，而v3未设置检查选项
insert into stu_v_3 values (17, 'Tom');
-- 失败，因为违反了v3级联的v1设置的检查选项
insert into stu_v_3 values (28, 'Tom');
```

#### LOCAL

只检查带有检查选项的

```sql
create or replace view stu_v_4 as select id, name from student where id <= 15;
-- 成功，因为未设置检查选项
insert into stu_v_4 values (5, 'Tom');
-- 成功，因为未设置检查选项
insert into stu_v_4 values (16, 'Tom');

create or replace view stu_v_5 as select id, name from stu_v_4 where id >= 10 with cascaded check option ;
-- 成功，因为通过v5的检查选项id >= 10，而v5依赖的v4没有设置检查选项
insert into stu_v_5 values (13, 'Tom');
-- 成功，因为通过v5的检查选项id >= 10，而v5依赖的v4没有设置检查选项
insert into stu_v_5 values (17, 'Tom');

create or replace view stu_v_6 as select id, name from stu_v_6 where id < 20;
-- 成功，因为v6未设置检查选项，v5的检查选项通过，v4没有设置检查选项
insert into stu_v_6 values (14, 'Tom');
```



### 更新

要使视图可更新，视图中的行与基础表中的行之间必须存在一对一的关系。如果视图包含以下任何一项，则该视图**不可更新**：

1. 聚合函数或窗口函数（SUM ()、MIN ()、MAX ()、COUNT () 等）
2. DISTINCT
3. GROUP BY
4. HAVING
5. UNION 或者 UNION ALL



### 作用

**简单**

视图不仅可以简化用户对数据的理解，也可以简化他们的操作。那些被经常使用的查询可以被定义为视图，从而使得用户不必为以后的操作每次指定全部的条件。

**安全**

数据库可以授权，但不能授权到数据库特定行和特定的列上。通过视图用户只能查询和修改他们所能见到的数据

**数据独立**

视图可帮助用户屏蔽真实表结构变化带来的影响。



## 存储过程

存储过程是**事先经过编译并存储**在数据库中的一段 **SQL 语句的集合**，调用存储过程可以简化应用开发人员的很多工作，减少数据在数据库和应用服务器之间的传输，对于提高数据处理的效率是有好处的

存储过程思想上很简单，就是数据库 SQL 语言层面的**代码封装与重用**

![image-20260803140343452](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260803140343452.png)

### 特点

封装，复用

可以接收参数，也可以返回数据

减少网络交互，效率提升

### 语法

```sql
-- 创建
CREATE PROCEDURE 存储过程名称（[参数列表]）
BEGIN
	SQL语句
END;

-- 调用
CALL 名称（[参数]）;

-- 查看
-- 查询指定数据库的存储过程及状态信息
SELECT * FROM INFORMATION_SCHEMA.ROUTINES WHERE ROUTINE_SCHEMA = 'XXX';
-- 查询某个存储过程的定义
SHOW CREATE PROCEDURE 存储过程名称;

-- 删除
DROP PROCEDURE [IF EXISTS] 存储过程名称;
```
