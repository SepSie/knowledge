# String

## 简介

string 是 C++ 标准库的重要组成部分，主要用于字符串处理。 

使用 string 库需要在头文件中包括该库 `#include<string>` 

string 与 char [] 不同，string 实现了高度的封装，可以很方便地完成各种字符串的操作，比如拼接、截取、匹配等等。

1）字符串管理：string 封装了字符串的存储和管理。它自动处理字符串的内存分配和释放，避免了手动管理内存的麻烦。 

2）动态大小调整：string 可以根据需要自动调整字符串的大小。在添加或删除字符时，string 会自动调整内部的存储容量，确保足够的空间来容纳字符串。

3）安全性：string 提供了一些方法来确保字符串的安全性。例如，它提供了越界访问检查，以避免访问超出字符串范围的字符。 

4）迭代器支持：string 支持迭代器，可以使用迭代器遍历字符串中的字符，进行字符级别的操作。

5）兼容性：string 是 C++ 标准库的一部分，因此在 C++ 中广泛使用，并且与其他标准库组件和 C++ 语言特性兼容。





## 声明与初始化

```c++
#include <iostream>
#include <string>

int main() {
    // 声明并初始化一个空字符串
    std::string str1;

    // 使用字符串字面量初始化字符串
    std::string str2 = "Hello, World!";

    // 使用另一个 std::string 对象来初始化字符串
    std::string str3 = str2;

    // 使用部分字符串初始化字符串
    std::string str4 = str2.substr(0, 5);

    // 使用字符数组初始化字符串
    const char* charArray = "Hello";
    std::string str5(charArray);

    // 使用重复的字符初始化字符串
    std::string str6(5, 'A');

    // 输出字符串内容
    std::cout << "str1: " << str1 << std::endl;
    std::cout << "str2: " << str2 << std::endl;
    std::cout << "str3: " << str3 << std::endl;
    std::cout << "str4: " << str4 << std::endl;
    std::cout << "str5: " << str5 << std::endl;
    std::cout << "str6: " << str6 << std::endl;

    return 0;
}
```

> 运行结果：
>
> str1:
> str2: Hello, World!
> str3: Hello, World!
> str4: Hello
> str5: Hello
> str6: AAAAA





## 各种基本操作

### 输出C风格字符串（c_str）：

```c++
#include <bits/stdc++.h>
using namespace std;

int main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    char buf[100];//临时变量，用于输入
    scanf("%s", buf);//输入buf
    string str(buf);//用buf来构造str
    printf("str = %s\n", str.c_str());//输出str
    return 0;
}
```

> 在 C++ 中，std::string 类提供了一个成员函数 c_str ()，
>
> 用于返回一个指向以空字符结尾的 C 风格字符串（即 const char * 类型）。 
>
> 在进行 printf 输出时，需要将 string 转换为 C 风格的字符串进行输出。



### 获取字符串长度（length/size）：

```c++
std::string str = "Hello, World!";
int length = str.length(); // 或者 int length = str.size();
std::cout << "Length: " << length << std::endl;
```



### 拼接字符串（+ 或 append）：

```c++
std::string str1 = "Hello";
std::string str2 = "World!";
std::string result1 = str1 + ", " + str2; // 使用 + 运算符
std::string result2 = str1.append(", ").append(str2); // 使用 append() 函数
std::cout << "Result 1: " << result1 << std::endl;
std::cout << "Result 2: " << result2 << std::endl;
```



### 字符串查找（find）：

```c++
std::string str = "Hello, World!";
size_t pos = str.find("World"); // 查找子字符串的位置
if (pos != std::string::npos) {
    std::cout << "Substring found at position: " << pos << std::endl;
} else {
    std::cout << "Substring not found." << std::endl;
}
```



### 字符串替换（replace）：

```c++
std::string str = "Hello, World!";
str.replace(7, 5, "Universe"); // 替换子字符串
std::cout << "Result: " << str << std::endl;
```

