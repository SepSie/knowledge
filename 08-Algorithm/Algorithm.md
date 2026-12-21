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

> 结果：
>
> Length: 13



### 拼接字符串（+ 或 append）：

```c++
std::string str1 = "Hello";
std::string str2 = "World!";
std::string result1 = str1 + ", " + str2; // 使用 + 运算符
std::string result2 = str1.append(", ").append(str2); // 使用 append() 函数
std::cout << "Result 1: " << result1 << std::endl;
std::cout << "Result 2: " << result2 << std::endl;
```

> 结果：
>
> Result 1: Hello, World!
> Result 2: Hello, World!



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

> 结果：
>
> Substring found at position: 7



### 字符串替换（replace）：

```c++
std::string str = "Hello, World!";
str.replace(7, 5, "Universe"); // 替换子字符串
std::cout << "Result: " << str << std::endl;
```

> 结果：
>
> Result: Hello, Universe!



### 提取子字符串（substr）：

```c++
std::string str = "Hello, World!";
std::string subStr = str.substr(7, 5); // 提取子字符串
std::cout << "Substring: " << subStr << std::endl;
```

> 结果：
>
> Substring: World



### 字符串比较（compare）：

```c++
std::string str1 = "Hello";
std::string str2 = "World";
int result = str1.compare(str2); // 比较字符串
if (result == 0) {
    std::cout << "Strings are equal." << std::endl;
} else if (result < 0) {
    std::cout << "String 1 is less than String 2." << std::endl;
} else {
    std::cout << "String 1 is greater than String 2." << std::endl;
}
```

> string 重载了不等号，所以可以直接使用 s1 < s2 的方式来比较 string 的大小，比较的规则是按照字典序大小进行比较。 
>
> 字典序的比较方法是从小到大一个一个比较，一旦遇到不相等的字符就确定大小关系。 
>
> 例如： 
>
> aaaa < bbbb 
>
> azz < baaa 
>
> azzzzzzzzzzzzzz < b
>
> lanqiao == lanqiao



### 遍历

常用的遍历 string 的方法有两种：

1. 循环枚举下标
2. auto 枚举（其中 & 表示取引用类型，如果对 i 修改将会改变原来的值）

```c++
string s = "Hello";
for(int i = 0;i < s.length(); ++ i)cout << s[i];
cout << '\n';
for(auto i : s)
{
    cout << i;
    i = 'a';//此处的修改无效，因为这个i是拷贝出来的，而不是引用s的
}
cout << '\n';
//此时s = "Hello"
for(auto &i : s)
{
    cout << i;
    i = 'a';//此处修改会改变s的字符值
}
cout << '\n';
//此时s = "aaaaa"
cout << s << '\n';
```

> 结果：
>
> Hello
>
> Hello
>
> Hello
>
> aaaaa





## 例题

> lanqiao OJ 250

<img src="D:\Skills\knowledge\assets\image-20261121213853208.png" alt="image-20261121213853208" style="zoom: 67%;" />

### 思路

1. 直接逆序打印
2. 将字符串反转后打印
3. 双指针两两交换（是我了，直接手搓这一块）



### 代码

思路1：

```c++
#include<bits/stdc++.h>
using namespace std;
int main()
{
  // 请在此输入您的代码
  string str1;
  getline(cin, str1);
  int n = str1.length();
  for (int i = n - 1; i >= 0; i--) {
    cout << str1[i];
  }
  return 0;
}
```

思路2：

```c++
#include<bits/stdc++.h>
using namespace std;
int main()
{
  // 请在此输入您的代码
  string str1;
  getline(cin, str1);
  reverse(str1.begin(), str1.end());
  cout << str1;
  return 0;
}
```

思路3：

```c++
#include <iostream>
#include <string>
using namespace std;
int main()
{
  // 请在此输入您的代码
  string str1;
  getline(cin, str1);
  int n = str1.length();
  int left = 0, right = n - 1;
  while (left < right) {
    char tmp;
    tmp = str1[left];
    str1[left] = str1[right];
    str1[right] = tmp;
    left++;
    right--;
  }
  cout << str1;
  return 0;
}
```



### 注意点

1. 由于题目给的输入包含空格，所以使用 `getlint(cin, str1)` 而不是 `cin >> str1` ，否则str1只会赋值为空格前面的串
2. string里面没有 `reverse` 方法，`reverse(first, last)` 接受一对迭代器，把 `[first, last)` 区间原地反转。字符串用 `s.begin(), s.end()` 即可。
3. `bits/stdc++.h` 是 GCC 编译器自带的一个“非标准”头文件，它内部通过 `#include` 把 C++ 标准库里几乎所有的常用头文件（如 `<iostream>`、`<vector>`、`<algorithm>`、`<string>` 等）都一次性包含进来了







# 输入输出

## scanf 和 printf

### 基本使用

```c++
int main()
{
    int a, b;
    scanf("%d %d", &a, &b);
    printf("%d, %d\n", a, b);
    return 0;
}
```

> 输入：12 9 
>
> 输出：2, 9

```c++
int main()
{
    double a, b;
    scanf("%lf %lf", &a, &b);
    printf("%.2lf, %.3lf\n", a, b);
    return 0;
}
```

> 输入：3 5
>
> 输出：3.00, 5.000
>
> 自动四舍五入

```c++
int main()
{
    char c1, c2;
    scanf("%c:%c", &c1, &c2);
    printf("%c, %c", c1, c2);
    return 0;
}
```

> 输入：a:b
>
> 输出：a, b

```c++
int main()
{
    char s[10];
    scanf("%s", s);
    printf("%s", s);
    return 0;
}
```

> 输入：Hello 
>
> 输出：Hello 
>
> 注意：% s 输入遇到空格或回车就会停下

```c++
int main()
{
    char s[15];
    scanf("%[^\n]", s);
    printf("%s", s);
    return 0;
}
```

> 输入：Hello World 
>
> 输出：Hello World 
>
> 其中 [] 中是一个正则表达式，表示只要不是回车就读进去

| 类型      | 对应标识符 |
| --------- | ---------- |
| int       | %d         |
| double    | %lf        |
| char      | %c         |
| char[]    | %s         |
| long long | %lld       |



### 优势

1. 格式化输入和输出
2. 效率高





## cin 和 cout

```c++
int main()
{
    int a, b;
    cin >> a >> b;
    cout << a << ' ' << b << '\n';
    return 0;
}
```

> 输入: 2 3
> 输出: 2 3

```c++
int main()
{
    double a, b;
    cin >> a >> b;
    cout << a << ' ' << b << '\n';
    return 0;
}
```

> 输入: 2 3
> 输出: 2 3

```c++
int main()
{
    double a, b;
    cin >> a >> b;
    cout << fixed << setprecision(3) << a << ' ' << b << '\n';
    return 0;
}
```

> 输入: 2 3
> 输出: 2.000 3.000

```c++
int main()
{
    char ch;
    cin >> ch;
    cout << ch;
    return 0;
}
```

> 输入: a_b
> 输出: a

```c++
int main()
{
    char s[10];
    cin >> s;
    cout << s;
    return 0;
}
```

> 输入: lan qiao
> 输出: lan
> 注意: cin输入字符串也是遇到空格或回车就结束

```c++
int main()
{
    string s;
    getline(cin, s);
    cout << s;
    return 0;
}
```

> 输入: lan qiao
> 输出: lan qiao





## 取消同步流

由于cin和cout需要自动判断变量类型等内部原因，**读写效率**比 scanf 和 printf 更低

当数据量较大时，可能导致程序运行超时。

我们可以通过**取消同步流来加速cin和cout**，加速后效率相差无几

```c++
int main()
{
    //取消同步流
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);

    //其他操作不变
    int x;cin >> x;
    cout << x << '\n';
    return 0;
}
```





## 代码示例

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 150;
int a[N]; //大小为N的int数组
int main()
{
    //取消同步流
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n;cin >> n; //输入数组大小
    for(int i = 1;i <= n; ++ i)cin >> a[i]; //遍历数组并输入
    for(int i = n;i >= 1; -- i)cout << a[i] << ' ';
    return 0;
}
```

> 输入
> 5
> 1 2 3 4 5
> 输出
> 5 4 3 2 1

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 150;
char s[N];
int main()
{
    //取消同步流
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> s + 1; //从s[1]开始输入
    for(int i = 1;s[i]; ++ i)cout << s[i];
    return 0;
}
```

> 输入
> lanqiao
> 输出
> lanqiao







# 大小写转换

## islower/isupper 函数

islower 和 isupper 是 C++ 标准库中的字符分类函数，用于检查一个字符是否为小写字母或大写字母

islower 和 isupper 函数需要包含头文件`<cctype>`，也可用万能头包含，函数返回值为 bool 类型

```c++
char ch1 = 'A';
char ch2 = 'b';

// 使用 islower 函数判断字符是否为小写字母
if (islower(ch1)) {
    cout << ch1 << " is a lowercase letter." << endl;
} else {
    cout << ch1 << " is not a lowercase letter." << endl;
}

// 使用 isupper 函数判断字符是否为大写字母
if (isupper(ch2)) {
    cout << ch2 << " is an uppercase letter." << endl;
} else {
    cout << ch2 << " is not an uppercase letter." << endl;
}
```



## tolower/toupper 函数

tolower (char ch) 可以将 ch 转换为小写字母，如果 ch 不是大写字母则不进行操作，toupper () 同理

```c++
char ch1 = 'A';
char ch2 = 'b';

// 使用 tolower 函数将字符转换为小写字母
char lowercaseCh1 = tolower(ch1);
cout << "Lowercase of " << ch1 << " is " << lowercaseCh1 << endl;

// 使用 toupper 函数将字符转换为大写字母
char uppercaseCh2 = toupper(ch2);
cout << "Uppercase of " << ch2 << " is " << uppercaseCh2 << endl;
```



## ascii 码

在了解了 ascii 码后，我们可以通过直接对英文字母进行加减运算计算出其大小写的字符

在 ASCII 码表中，大写字母的编码范围是 65（'A'）到 90（'Z'），而小写字母的编码范围是 97（'a'）到 122（'z'）

根据这个规则，可以使用 ASCII 码表进行大小写转换

```c++
char ch = 'A'; // 大写字母
char convertedCh;

if (ch >= 'A' && ch <= 'Z') {
    // 大写字母转换为小写字母
    convertedCh = ch - 'A' + 'a';
    cout << "Converted character: " << convertedCh << endl;
} else if (ch >= 'a' && ch <= 'z') {
    // 小写字母转换为大写字母
    convertedCh = ch + 'A' - 'a';
    cout << "Converted character: " << convertedCh << endl;
} else {
    cout << "Invalid character!" << endl;
}
```

> Tips: 
>
> 在程序设计时，尤其是用到 char 类型时，一定要注意 0~9 到底是 “数字 0~9” 还是 “字符 0~9”，它们也可以通过 ascii 进行转换







# 二分查找

## 二分查找的前提

库函数只能对**数组**进行二分查找

 对一个数组进行二分查找的前提是这个**数组中的元素是单调的**，一般为单调不减，当然如果是单调不增也可以（需要修改比较函数）

例如： [1, 5, 5, 9, 18] 是单调的    [1, 9, 9, 7, 15] 不是单调的    [9, 8, 8, 8, 7, 7, 1] 是单调的



## binary_search 函数

binary_search 是 C++ 标准库中的一个算法函数，用于在已排序的序列（例如数组或容器）中查找特定元素

它通过**二分查找算法**来确定序列中**是否存在目标元素**。 

函数返回一个 bool 值，表示目标元素是否存在于序列中

如果需要获取找到的元素的位置，可以使用 std::lower_bound 函数或 std::upper_bound 函数

```c++
vector<int> numbers = {1, 3, 5, 7, 9};
int target = 5;

// 使用 binary_search 查找目标元素
bool found = binary_search(numbers.begin(), numbers.end(), target);
if (found) {
    cout << "Target element " << target << " found." << endl;
} else {
    cout << "Target element " << target << " not found." << endl;
}
```



## lower_bound 和 upper_bound

**前提：数组必须为非降序**。 如果要在非升序的数组中使用，可以通过修改比较函数实现（方法与 sort 自定义比较函数类似）

`lower_bound (st, ed, x)` 返回地址 [st, ed) 中第一个大于等于 x 的元素的地址

`upper_bound (st, ed, x)` 返回地址 [st, ed) 中第一个大于 x 的元素的地址

如果不存在则返回最后一个元素的下一个位置，在 vector 中即 end ()

```c++
//初始化v
vector<int> v = {5, 1, 7, 3, 10, 18, 9};
sort(v.begin(), v.end());

for(auto &i : v) cout << i << ' ';
cout << '\n';

//找到数组中第一个大于等于8的元素的位置
cout << (lower_bound(v.begin(), v.end(), 8) - v.begin()) << '\n';
```



## 例题讲解

> lanqiaoOJ 1389

<img src="D:\Skills\knowledge\assets\image-20261128222643433.png" alt="image-20261128222643433" style="zoom:67%;" />



### 思路

由于数组是升序的，找下标用 `lower_bound()` 函数，内部采用的是二分查找算法



### 代码

```c++
#include <iostream>
#include <bits/stdc++.h>
using namespace std;
int main()
{
  // 请在此输入您的代码
  int data[200];
  for(int i = 0 ; i < 200 ; i++) data[i] = 4 * i + 6;

  int x;
  cin >> x;
  int index = lower_bound(data, data + 200, x) - data;
  cout << index;
  return 0;
}
```



### 注意点

1. `lower_bound()` 使用数组作为参数时，如a数组，传 `(a, a + n)` ， 其中n为数组长度
2. `lower_bound()` 返回的是查找值的地址，需要减去首地址才是下标







# 排序

## sort 简介

sort 函数包含在头文件`<algorithm>`中，在使用前需要`#include <algorithm>`或使用万能头文件

sort 是 C++ 标准库中的一个函数模板，用于对指定范围内的元素进行排序

sort 算法使用的是快速排序（QuickSort）或者类似快速排序的改进算法，具有较好的平均时间复杂度，一般为O(nlog n)\)

> sort(起始地址, 结束地址的下一位, *比较函数);

```c++
int a[1000];
int n;
// 读取数组大小
cin >> n;
// 读取元素
for(int i = 1;i <= n; ++ i)cin >> a[i];
// 对数组进行排序
sort(a + 1, a + n + 1);
//输出
for(int i = 1;i <= n; ++ i)cout << a[i] << ' ';
```

> 输入
>
> 5
> 2 3 6 9 1
>
> 输出
>
> 1 2 3 6 9

```c++
//初始化v
vector<int> v = {5, 1, 3, 9, 11};
// 对数组进行排序
sort(v.begin(), v.end());
//输出
for(int i = 0;i < v.size(); ++ i)cout << v[i] << ' ';
```

> 输出
>
> 1 3 5 9 11



## 自定义比较函数

sort 默认使用小于号进行排序，如果想要自定义比较规则，可以传入第三个参数，可以是函数或 lambda 表达式

```c++
bool cmp(const int &u, const int &v)
{
    return u > v;
}
int main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    //初始化v
    vector<int> v = {5, 1, 3, 9, 11};
    // 对数组进行排序，降序排列
    sort(v.begin(), v.end(), cmp);
    //输出
    for(int i = 0;i < v.size(); ++ i)cout << v[i] << ' ';
}
```

> 输出
>
> 11 9 5 3 1

```c++
//初始化v
vector<int> v = {5, 1, 3, 9, 11};
// 对数组进行排序，降序排列
sort(v.begin(), v.end(), [](const int &u, const int &v)
{
    return u > v;
});
//输出
for(int i = 0;i < v.size(); ++ i)cout << v[i] << ' ';
```

> 输出
>
> 11 9 5 3 1

结构体可以将小于号重载后进行排序，当然用前面的方法也是可行的

```c++
struct Node
{
    int u, v;
    bool operator < (const Node &m)const
    {
        //以u为第一关键字，v为第二关键字排序
        return u == m.u ? v < m.v : u < m.u;
    }
};
```



## 例题讲解

> lanqiaoOJ 1265

<img src="D:\Skills\knowledge\assets\image-20261129173513429.png" alt="image-20261129173513429" style="zoom:67%;" />



### 思路

直接用 `sort()` 对数组升序/降序排序



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 3;
int a[N];

bool cmp(int a, int b) {
  return a > b;
}

int main()
{
  // 请在此输入您的代码
  int n;

  cin >> n;
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
  }

  sort(a + 1, a + n + 1);
  for (int i = 1; i <= n; i++) {
  	cout << a[i] << " ";
  }
  cout << endl;

  sort(a + 1, a + n + 1, cmp);
  for (int i = 1; i <= n; i++) {
  	cout << a[i] << " ";
  }
  return 0;
}
```



### 注意点

1. `a[N]` 占用内存较大，放入 `main()` 函数会导致栈溢出，解决方法是把这个数组设置为全局数组
2. 这里数组是从下标1开始存入数据的，循环打印时不能用 `for(auto key : a)` 会连同未定义的 `a[0]` 







# 其他库函数

## memset()

memset () 是一个用于设置内存块值的函数。 它的原型定义在<cstring>头文件中，函数的声明如下：

```c++
void* memset(void* ptr, int value, size_t num);
```

memset () 函数接受三个参数： 

1.ptr：指向要设置值的内存块的指针

2.value：要设置的值，通常是一个整数。（8 位二进制数） 

3.num：要设置的字节数

memset () 函数将 ptr 指向的内存块的前 num 个字节设置为 value 的值，它返回一个指向 ptr 的指针

memset () 函数**通常用于初始化内存块，将其设置为特定的值**

例如，如果要将一个整型数组的所有元素设置为 0，可以使用 memset () 函数如下：

```c++
int arr[10];
memset(arr, 0, sizeof(arr));
```

在上述示例中，memset (arr, 0, sizeof (arr)) 将数组 arr 的所有元素设置为 0

需要注意的是，memset () 函数对于非字符类型的数组可能会产生未定义行为。 

在处理非字符类型的数组时，更好使用 C++ 中的其他方法，如循环遍历来初始化数组

memset 会将每个 byte 设置为 value



## swap()

swap (T &a, T &b) 函数接受两个参数： 

1.a：要交换值的第一个变量的引用

2.b：要交换值的第二个变量的引用

swap () 函数通过将第一个变量的值存储到临时变量中，然后将第二个变量的值赋给第一个变量，最后将临时变量的值赋给第二个变量，**实现两个变量值的交换**

swap () 函数可以用于交换任意类型的变量，包括基本类型（如整数、浮点数等）和自定义类型（如结构体、类对象等）

以下是一个示例，展示如何使用 swap () 函数交换两个整数的值：

```c++
int a = 10;
int b = 20;
std::swap(a, b);
```



## reverse()

reverse () 是一个用于**反转容器中元素顺序**的函数。 它的原型定义在<algorithm>头文件中，函数的声明如下：

```c++
template<class BidirIt>
void reverse(BidirIt first, BidirIt last);
```

reverse () 函数接受两个参数：

1.first：指向容器中要反转的第一个元素的迭代器

2.last：指向容器中要反转的最后一个元素的下一个位置的迭代器

reverse () 函数将 [first, last) 范围内的元素顺序进行反转。 也就是说，它会将 [first, last) 范围内的元素按相反的顺序重新排列。

reverse () 函数可用于反转各种类型的容器，包括数组、向量、链表等

以下是一个示例，展示如何使用 reverse () 函数反转一个整型向量的元素顺序：

```c++
#include <iostream>
#include <vector>
#include <algorithm>
int main() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    std::reverse(vec.begin(), vec.end());
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;
    return 0;
}
```

> 输出：
>
> 5 4 3 2 1

在上述示例中，std::reverse (vec.begin (), vec.end ()) 将整型向量 vec 中的元素顺序进行反转

需要注意的是，reverse () 函数**只能用于支持双向迭代器的容器**，因为它需要能够向前和向后遍历容器中的元素

对于只支持单向迭代器的容器（如前向链表），无法使用 reverse () 函数进行反转



## unique()

unique () 是一个用于**去除容器中相邻重复元素**的函数。 它的原型定义在<algorithm>头文件中，函数的声明如下：

```c++
template<class ForwardIt>
ForwardIt unique(ForwardIt first, ForwardIt last);
```

unique (first, last) 函数接受两个参数： 

1.first：指向容器中要去重的第一个元素的迭代器

2.last：指向容器中要去重的最后一个元素的下一个位置的迭代器

unique () 函数将 [first, last) 范围内的相邻重复元素去除，并返回一个指向去重后范围的尾后迭代器

去重后的范围中只保留了第一个出现的元素，后续重复的元素都被移除

unique () 函数可用于去除各种类型的容器中的相邻重复元素，包括数组、向量、链表等

以下是一个示例，展示如何使用 unique () 函数去除一个整型向量中的相邻重复元素：

```c++
int main() {
    std::vector<int> vec = {1, 1, 2, 2, 3, 3, 3, 4, 4, 5};
    auto it = std::unique(vec.begin(), vec.end());
    vec.erase(it, vec.end());
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;
    return 0;
}
```

> 输出：
>
> 1 2 3 4 5

在上述示例中，std::unique (vec.begin (), vec.end ()) 将整型向量 vec 中的相邻重复元素去除

需要注意的是，unique () 函数只能去除**相邻**的重复元素，如果容器中存在非相邻的重复元素，则无法去除

如果需要去除所有重复元素，而不仅仅是相邻的重复元素，可以先对容器进行**排序**，然后再使用 unique () 函数

unique () 时间复杂度为 O (n)







# 全排列

## next_permutation () 

next_permutation 函数用于**生成当前序列的下一个排列**

它按照字典序对序列进行重新排列，如果存在下一个排列，则将当前序列更改为下一个排列，并返回 true；如果当前序列已经是最后一个排列，则将序列更改为第一个排列，并返回 false

```c++
vector<int> nums = {1, 2, 3};
cout << "Initial permutation: ";
for (int num : nums) {
    cout << num << " ";
}
cout << endl;

// 生成下一个排列
while (next_permutation(nums.begin(), nums.end())) {
    cout << "Next permutation: ";
    for (int num : nums) {
        cout << num << " ";
    }
    cout << endl;
}
```

> 输出：
>
> 1 2 3 
>
> 1 3 2 
>
> 2 1 3 
>
> 2 3 1 
>
> 3 1 2 
>
> 3 2 1



## prev_permutation ()

prev_permutation 函数与 next_permutation 函数相反，它用于**生成当前序列的上一个排列**

它按照字典序对序列进行重新排列，如果存在上一个排列，则将当前序列更改为上一个排列，并返回 true；如果当前序列已经是第一个排列，则将序列更改为最后一个排列，并返回 false。

```c++
vector<int> nums2 = {3, 2, 1};
cout << "Initial permutation: ";
for (int num : nums2) {
    cout << num << " ";
}
cout << endl;

// 生成上一个排列
while (prev_permutation(nums2.begin(), nums2.end())) {
    cout << "Previous permutation: ";
    for (int num : nums2) {
        cout << num << " ";
    }
    cout << endl;
}
```

> 输出：
>
> 3 2 1 
>
> 3 1 2 
>
> 2 3 1 
>
> 2 1 3 
>
> 1 3 2 
>
> 1 2 3







# 最值查找

## min 和 max 函数

min (a,b) 返回 a 和 b 中较小的那个值，只能传入两个值，或传入一个列表。 例如： min (3, 5) = 3 min ({1, 2, 3, 4}) = 1

max (a,b) 返回 a 和 b 中较大的那个值，只能传入两个值，或传入一个列表。 例如： max (7, 5) = 7 min ({1, 2, 3, 4}) = 4

时间复杂度为 O (1)，传入参数为数组时时间复杂度为 O (n)，n 为数组大小

min, max 函数是在取最值操作时最常用的操作



## min_element 和 max_element

min_element (st, ed) 返回地址 [st, ed) 中**最小的那个值的地址（迭代器）**，传入参数为两个地址或迭代器

max_element (st, ed) 返回地址 [st, ed) 中**最大的那个值的地址（迭代器）**，传入参数为两个地址或迭代器

时间复杂度均为 O (n)，n 为数组大小（由传入的参数决定）

```c++
//初始化v
vector<int> v = {5, 1, 3, 9, 11};
//输出最大的元素，*表示解引用，即通过地址（迭代器）得到值
cout << *max_element(v.begin(), v.end()) << '\n';
```

> 输出：
>
> 11



## nth_element 函数

nth_element (st, k, ed) 进行**部分排序**，返回值为 void，传入参数为三个地址或迭代器。

其中第二个参数位置的元素将处于正确位置，其他位置元素的顺序可能是任意的，但前面的都比它小，后面的都比它大

时间复杂度 O (n)

```c++
//初始化v
vector<int> v = {5, 1, 7, 3, 10, 18, 9};
//输出最大的元素，*表示解引用，即通过地址（迭代器）得到值
nth_element(v.begin(), v.begin() + 3, v.end());
//这里v[3]的位置将会位于排序后的位置，其他的任意
for(auto &i : v)cout << i << ' ';
```

> 输出：
>
> 3 1 5 7 9 18 10



## 例题讲解

> lanqiaoOJ 497

<img src="D:\Skills\knowledge\assets\image-20261203211625715.png" alt="image-20261203211625715" style="zoom:67%;" />



### 思路

最高最低用max_element函数和min_element函数求出地址然后解引用

平均值累加除长度



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e4 + 3;
int a[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n;
  int sum = 0;
  cin >> n;

  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    sum += a[i];
  }
  cout << *max_element(a + 1, a + n + 1) << endl;
  cout << *min_element(a + 1, a + n + 1) << endl;
  cout << fixed << setprecision(2) << 1.0 * sum / n;
  return 0;
}
```



### 注意点

1. max_element函数返回的是最大值的地址，要解引用才是对应的值
2. 平均值要输出小数，而 sum 是 int 类型，在前面乘上一个 1.0 解决
3. 用 `fixed << setprecision(n)` 控制四舍五入保留n位小数







# list

## list 的定义和结构

list 的使用频率不高，在做题时极少遇到需要使用 list 的情景

list 是一种**双向链表容器**，它是标准模板库（STL）提供的一种序列容器

list 容器以节点（node）的形式存储元素，并使用指针将这些节点链接在一起，形成一个链表结构

list 容器的定义和结构如下：

```c++
template <class T, class Allocator = std::allocator<T>>
class list;
```

list 容器模板接受两个参数： 

1.T：指定容器中存储的元素类型。 2.Allocator（可选）：指定用于分配内存的分配器类型，默认为`std::allocator<T>`



list 容器的特点包括：

- 双向性：每个节点都包含指向前一个节点和后一个节点的指针，因此可以在常数时间内在链表中的任意位置进行插入、删除和访问操作。
- 动态大小：链表的大小可以根据需要动态扩展或收缩，不需要预先指定容器的大小。
- 不连续存储：链表中的节点可以在内存中的任意位置分布，不要求连续存储，因此插入和删除操作不会导致元素的移动。

list 容器提供了一系列成员函数和迭代器来操作和访问链表中的元素，包括插入、删除、访问、反转等操作。可以使用迭代器来遍历链表中的元素。



## list 的常用函数

list 容器提供了多个常用的成员函数来操作和访问链表中的元素

以下是一些常用的 list 函数的解释： 

1.`push_back()`：将元素插入到链表的末尾

2.`push_front()`：将元素插入到链表的开头

3.`pop_back()`：移除链表末尾的元素

4.`pop_front()`：移除链表开头的元素

5.`size()`：返回链表中元素的个数

6.`empty()`：检查链表是否为空

7.`clear()`：清空链表中的所有元素

8.`front()`：返回链表中第一个元素的引用

9.`back()`：返回链表中最后一个元素的引用

10.`begin()`：返回指向链表第一个元素的迭代器

11.`end()`：返回指向链表末尾的下一个位置的迭代器

12.`insert()`：在指定位置之前插入一个或多个元素

13.`erase()`：从链表中移除指定位置的一个或多个元素。



## 代码示例

```c++
//创建一个list<int>对象myList
list<int> myList;

//向myList尾部添加元素
for(int i = 1;i <= 5; ++ i)
{
    myList.push_back(i);
}

//从头到尾输出myList中的元素
for(const auto &i : myList)cout << i << ' ';
cout << '\n';

//将myList中的元素反转
reverse(myList.begin(), myList.end());

for(const auto &i : myList)cout << i << ' ';
cout << '\n';

//在第一个元素的后一个位置加上元素0
myList.insert(++ myList.begin(), 0);

for(const auto &i : myList)cout << i << ' ';
cout << '\n';

myList.erase(++ ++ myList.begin(), -- myList.end());

//输出myList的大小
cout << "链表大小为：" << myList.size() << '\n';

//从头到尾输出myList中的元素
for(const auto &i : myList)cout << i << ' ';
cout << '\n';
```

> 输出：
>
> 1 2 3 4 5
> 5 4 3 2 1
> 5 0 4 3 2 1
> 链表大小为：3
> 5 0 1







# map

## map

map 是一种关联容器，用于**存储一组键值对**（key-value pairs），其中**每个键（key）都是唯一的**

map 容器根据键来**自动进行排序**，并且可以通过键快速查找对应的值。

map 容器使用红黑树（Red-Black Tree）数据结构来实现，具有较快的插入、删除和查找操作的时间复杂度 O (logn)

map 的定义和结构如下：

```c++
template <class Key, class T, class Compare = less<Key>,
          class Allocator = allocator<pair<const Key, T>>>
class map;
```

- Key：表示存储在 map 中的键（key）的类型
- T：表示存储在 map 中的值（value）的类型
- Compare：表示用于比较键的函数对象的类型，**默认为 less**，使用键类型的默认比较函数
- Allocator：表示用于分配内存的分配器类型，默认为 allocator

| 函数        | 功能                                 | 时间复杂度 |
| :---------- | :----------------------------------- | :--------- |
| insert      | 插入元素                             | O(log n)   |
| erase       | 删除元素                             | O(log n)   |
| find        | 查找元素                             | O(log n)   |
| count       | 统计元素个数                         | O(log n)   |
| size        | 返回元素个数                         | O(1)       |
| begin       | 返回指向容器起始位置的迭代器         | O(1)       |
| end         | 返回指向容器末尾位置的迭代器         | O(1)       |
| clear       | 清空容器                             | O(n)       |
| empty       | 判断容器是否为空                     | O(1)       |
| lower_bound | 返回指向第一个不小于指定键的元素位置 | O(log n)   |
| upper_bound | 返回指向第一个大于指定键的元素位置   | O(log n)   |



## multimap

multimap 是一种关联容器，类似于 map，但**允许存储多个具有相同键的键值对**

multimap 容器根据键来**自动进行排序**，并且可以通过键快速查找对应的值

multimap 容器使用红黑树（Red-Black Tree）数据结构来实现，具有较快的插入、删除和查找操作的时间复杂度

multimap 的定义和结构如下：

```c++
template <class Key, class T, class Compare = less<Key>,
          class Allocator = allocator<pair<const Key, T>>>
class multimap;
```

- Key：表示存储在 multimap 中的键（key）的类型。
- T：表示存储在 multimap 中的值（value）的类型。
- Compare：表示用于比较键的函数对象的类型，默认为 less，使用键类型的默认比较函数。
- Allocator：表示用于分配内存的分配器类型，默认为 allocator。

> 在实际做题过程中，multimap 几乎用不到

| 函数   | 功能                         | 时间复杂度 |
| :----- | :--------------------------- | :--------- |
| insert | 插入元素                     | O(log n)   |
| erase  | 删除元素                     | O(log n)   |
| find   | 查找元素                     | O(log n)   |
| count  | 统计元素个数                 | O(log n)   |
| size   | 返回元素个数                 | O(1)       |
| begin  | 返回指向容器起始位置的迭代器 | O(1)       |
| end    | 返回指向容器末尾位置的迭代器 | O(1)       |
| clear  | 清空容器                     | O(n)       |
| empty  | 判断容器是否为空             | O(1)       |



## unordered_map

unordered_map 是一种关联容器，用于存储一组键值对（key-value pairs），其中**每个键（key）都是唯一的** 

与 map 和 multimap 不同，unordered_map **不会根据键的顺序进行排序，而是使用哈希函数将键映射到存储桶中**

这使得 unordered_map 具有**更快**的插入、删除和查找操作的时间复杂度，但**不保证元素的顺序**

unordered_map 的定义和结构如下：

```c++
template <class Key, class T, class Hash = hash<Key>,
          class KeyEqual = equal_to<Key>,
          class Allocator = allocator<pair<const Key, T>>>
class unordered_map;
```

- Key：表示存储在 unordered_map 中的键（key）的类型
- T：表示存储在 unordered_map 中的值（value）的类型
- Hash：表示用于计算键的哈希值的函数对象的类型，默认为 hash，使用键类型的默认哈希函数
- KeyEqual：表示用于比较键的函数对象的类型，默认为 equal_to，使用键类型的默认比较函数
- Allocator：表示用于分配内存的分配器类型，默认为 allocator

| 函数   | 功能                 | 平均时间复杂度 | 最坏时间复杂度 |
| :----- | :------------------- | :------------- | :------------- |
| insert | 插入元素             | O(1)           | O(n)           |
| erase  | 删除元素             | O(1)           | O(n)           |
| find   | 查找元素             | O(1)           | O(n)           |
| count  | 计数指定键的元素个数 | O(1)           | O(n)           |
| size   | 返回元素个数         | O(1)           | O(1)           |
| empty  | 判断容器是否为空     | O(1)           | O(1)           |
| clear  | 清空容器             | O(1)           | O(n)           |

> unordered_map 拥有极好的平均时间复杂度和极差的最坏时间复杂度，所以他的时间复杂度是不稳定的
>
> 一般情况下我们更愿意使用复杂度稳定的 map 而不是 unordered_map



## 代码示例

### map 示例

```c++
#include <iostream>
#include <map>
using namespace std;
int main() {
    // 创建并初始化 map
    map<int, string> myMap = {{1, "Apple"}, {2, "Banana"}, {3, "Orange"}};
    // 插入元素
    myMap.insert(make_pair(4, "Grapes"));
    // 查找和访问元素
    cout << "Value at key 2: " << myMap[2] << endl;
    // 遍历并打印 map 中的元素
    for (const auto& pair : myMap) {
        cout << "Key: " << pair.first << ", Value: " << pair.second << endl;
    }
    // 删除元素
    myMap.erase(3);
    // 判断元素是否存在
    if (myMap.count(3) == 0) {
        cout << "Key 3 not found." << endl;
    }
    // 清空 map
    myMap.clear();
    // 判断 map 是否为空
    if (myMap.empty()) {
        cout << "Map is empty." << endl;
    }
    return 0;
}
```

> 输出：
>
> Value at key 2: Banana
> Key: 1, Value: Apple
> Key: 2, Value: Banana
> Key: 3, Value: Orange
> Key: 4, Value: Grapes
> Key 3 not found.
> Map is empty.



### multimap 示例

```c++
#include <iostream>
#include <map>
using namespace std;
int main() {
    // 创建并初始化 multimap
    multimap<int, string> myMultimap = {{1, "Apple"}, {2, "Banana"}, {2, "Orange"}};
    // 插入元素
    myMultimap.insert(make_pair(3, "Grapes"));
    // 查找和访问元素
    auto range = myMultimap.equal_range(2);
    for (auto it = range.first; it != range.second; ++it) {
        cout << "Key: " << it->first << ", Value: " << it->second << endl;
    }
    // 遍历并打印 multimap 中的元素
    for (const auto& pair : myMultimap) {
        cout << "Key: " << pair.first << ", Value: " << pair.second << endl;
    }
    // 删除元素
    myMultimap.erase(2);
    // 判断元素是否存在
    if (myMultimap.count(2) == 0) {
        cout << "Key 2 not found." << endl;
    }
    // 清空 multimap
    myMultimap.clear();
    // 判断 multimap 是否为空
    if (myMultimap.empty()) {
        cout << "Multimap is empty." << endl;
    }
    return 0;
}
```

> 输出：
>
> Key: 2, Value: Banana
> Key: 2, Value: Orange
> Key: 1, Value: Apple
> Key: 2, Value: Banana
> Key: 2, Value: Orange
> Key: 3, Value: Grapes
> Key 2 not found.
> Multimap is empty.



### unordered_map 示例

```c++
#include <iostream>
#include <unordered_map>
using namespace std;
int main() {
    // 创建并初始化 unordered_map
    unordered_map<string, int> myMap = {{"Apple", 3}, {"Banana", 5}, {"Orange", 2}};
    // 插入元素
    myMap.insert(make_pair("Grapes", 4));
    // 查找和访问元素
    cout << "Value for key 'Banana': " << myMap["Banana"] << endl;
    // 遍历并打印 unordered_map 中的元素
    for (const auto& pair : myMap) {
        cout << "Key: " << pair.first << ", Value: " << pair.second << endl;
    }
    // 删除元素
    myMap.erase("Orange");
    // 判断元素是否存在
    if (myMap.count("Orange") == 0) {
        cout << "Key 'Orange' not found." << endl;
    }
    // 清空 unordered_map
    myMap.clear();
    // 判断 unordered_map 是否为空
    if (myMap.empty()) {
        cout << "Unordered_map is empty." << endl;
    }
    return 0;
}
```

> 遍历顺序不确定







# pair

## pair 的定义和结构

在 C++ 中，pair 是一个模板类，用于表示**一对值的组合**

它位于`<utility>`头文件中，pair 类的定义如下：

```c++
template<class T1, class T2>
struct pair {
    T1 first;  // 第一个值
    T2 second; // 第二个值

    // 构造函数
    pair();
    pair(const T1& x, const T2& y);

    // 比较运算符重载
    bool operator==(const pair& rhs) const;
    bool operator!=(const pair& rhs) const;

    // 其他成员函数和特性
    // ...
};
```

pair 类模板有两个模板参数，T1 和 T2，分别表示第一个值和第二个值的类型

pair 类有两个成员变量，first 和 second，分别表示第一个值和第二个值

pair 类还有一些成员函数和特性，例如默认构造函数、带参数的构造函数、比较运算符重载等

使用 pair 类，你可以方便地将两个值组合在一起，并进行传递、存储和操作

例如，可以将两个整数组合在一起作为返回值，或者将一对值存储在容器中

下面是一些使用 pair 的示例：

```c++
#include <iostream>
#include <utility>

int main() {
    std::pair<int, double> p1(1, 3.14);
    std::pair<char, std::string> p2('a', "hello");

    std::cout << p1.first << ", " << p1.second << std::endl;
    std::cout << p2.first << ", " << p2.second << std::endl;

    return 0;
}
```

以上代码创建了两个 pair 对象，分别包含不同类型的值。 然后，通过访问 first 和 second 成员变量，输出了这些值



## pair的嵌套

pair 可以进行嵌套，也就是说可以将一个 pair 对象作为另一个 pair 对象的成员

通过嵌套 pair，你可以方便地组合多个值，并形成更复杂的数据结构

例如，你可以创建一个三维坐标系的点，其中第 1 个维度由一个整数表示，第 2、3 个维度由一个 pair 表示 

下面是一个示例代码，演示了如何嵌套使用 pair：

```c++
#include <iostream>
#include <utility>

int main() {
    std::pair<int, int> p1(1, 2);
    std::pair<int, std::pair<int, int>> p2(3, std::make_pair(4, 5));
    std::pair<std::pair<int, int>, std::pair<int, int>> p3(std::make_pair(6, 7), std::make_pair(...));

    std::cout << p1.first << ", " << p1.second << std::endl;
    std::cout << p2.first << ", " << p2.second.first << ", " << p2.second.second << std::endl;
    std::cout << p3.first.first << ", " << p3.first.second << ", " << p3.second.first << ", " << ...;

    return 0;
}
```

pair 自带的排序规则是按照 first 成员进行升序排序；如果 first 成员相等，则按照 second 成员进行升序排序

这意味着当你使用标准库中的排序算法（如`std::sort`）对包含 pair 对象的容器进行排序时，会根据 pair 对象的 first 成员进行排序

下面是一个示例代码，演示了如何使用 pair 进行排序：

```c++
#include <iostream>
#include <utility>
#include <vector>
#include <algorithm>

int main() {
    std::vector<std::pair<int, int>> vec;
    vec.push_back(std::make_pair(3, 2));
    vec.push_back(std::make_pair(1, 4));
    vec.push_back(std::make_pair(2, 1));

    std::sort(vec.begin(), vec.end());

    for (const auto& p : vec) {
        std::cout << p.first << ", " << p.second << std::endl;
    }
    return 0;
}
```

在这个示例中，我们创建了一个存储 pair 对象的向量 vec，其中包含三个 pair 对象

然后，我们使用`std::sort`函数对 vec 进行排序；由于 pair 对象的排序规则是按照 first 成员进行升序排序，所以排序后的结果：

> 1, 4
> 2, 1
> 3, 2

最后，我们通过遍历 vec 并输出每个 pair 对象的成员，验证了排序结果

需要注意的是，如果你想按照其他排序规则对 pair 进行排序，可以**自定义比较函数或使用 lambda 表达式**来传递给排序算法

这样，你可以根据自己的需求定义排序规则



## 代码示例

```c++
#include <iostream>
#include <utility>
#include <vector>

// 定义一个结构体，表示一个人的信息
struct Person {
    std::string name;
    int age;
};

int main() {
    // 创建一个存储Person对象的向量
    std::vector<Person> people;

    // 添加一些Person对象到向量中
    people.push_back({"Alice", 25});
    people.push_back({"Bob", 30});
    people.push_back({"Charlie", 20});

    // 创建一个存储pair的向量，每个pair包含一个Person对象和一个评分
    std::vector<std::pair<Person, int>> scores;

    // 添加一些pair到向量中
    scores.push_back({people[0], 90});
    scores.push_back({people[1], 85});
    scores.push_back({people[2], 95});

    // 遍历pair向量，并输出每个人的姓名、年龄和评分
    for (const auto& pair : scores) {
        std::cout << "Name: " << pair.first.name << std::endl;
        std::cout << "Age: " << pair.first.age << std::endl;
        std::cout << "Score: " << pair.second << std::endl;
        std::cout << std::endl;
    }
    return 0;
}
```







# queue

## queue 队列

queue 是一种**先进先出（FIFO）**的数据结构

queue 提供了一组函数来操作和访问元素，但它的功能相对较简单

queue 的定义和结构如下：

```c++
template <class T, class Container = deque<T>>
class queue;
```

- T：表示存储在 queue 中的元素的类型
- Container：表示底层容器的类型，默认为 deque。也可以使用其他容器类型，如 list。 queue 的内部实现使用了底层容器来存储元素，并且只能通过特定的函数来访问和操作元素。

以下是一些 queue 的常用函数：

| 函数    | 描述                 | 时间复杂度 |
| :------ | :------------------- | :--------- |
| push(x) | 在队尾插入元素 x     | O(1)       |
| pop()   | 弹出队首元素         | O(1)       |
| front() | 返回队首元素         | O(1)       |
| back()  | 返回队尾元素         | O(1)       |
| empty() | 检查队列是否为空     | O(1)       |
| size()  | 返回队列中元素的个数 | O(1)       |



## priority_queue 优先队列

priority_queue 与普通队列不同，priority_queue 中的元素是**按照一定的优先级进行排序的**

**默认情况下**，priority_queue 按照元素的值从大到小进行排序，即**最大元素位于队列的前面**

priority_queue 的定义和结构如下（仅做了解即可）：

```c++
template <class T, class Container = vector<T>,
          class Compare = less<typename Container::value_type>>
class priority_queue;
```

- T：表示存储在 priority_queue 中的元素的类型
- Container：表示底层容器的类型，默认为 vector。也可以使用其他容器类型，如 deque
- Compare：表示元素之间的比较函数对象的类型，默认为 less，即按照元素的值进行比较。 priority_queue 的内部实现使用了底层容器来存储元素，并且只能通过特定的函数来访问和操作元素。

以下是一些 priority_queue 的常用函数：

| 函数    | 描述                      | 时间复杂度 |
| :------ | :------------------------ | :--------- |
| push(x) | 将元素 x 插入到优先队列中 | O(logN)    |
| pop()   | 弹出优先队列中的顶部元素  | O(logN)    |
| top()   | 返回优先队列中的顶部元素  | O(1)       |
| empty() | 检查优先队列是否为空      | O(1)       |
| size()  | 返回优先队列中元素的个数  | O(1)       |

*优先队列是一个十分重要的数据结构，考察频率极高*

接下来介绍几种优先队列**修改比较函数**的方法

```c++
struct Compare {
    bool operator()(int a, int b) {
        // 自定义的比较函数，按照逆序排列
        return a > b;
    }
};

int main() {
    std::priority_queue<int, std::vector<int>, Compare> pq;
}
auto compare = [](int a, int b) {
    // 自定义的比较函数，按照逆序排列
    return a > b;
};

std::priority_queue<int, std::vector<int>, decltype(compare)> pq(compare);
```

如果优先队列中的元素类型比较简单，可以直接使用`greater<T>`来修改比较方法

```c++
priority_queue<int, vector<int>, greater<int>> pq;
```

`std::greater`函数对象定义在`<functional>`头文件中



## deque 双端队列

deque（双端队列）是一种容器，它允许**在两端进行高效的插入和删除操作**

deque 是由一系列连续的存储块（缓冲区）组成的，每个存储块都存储了多个元素

这使得 deque 能够在两端进行快速的插入和删除操作，而不需要移动其他元素

deque 的定义和结构如下（仅做了解即可）：

```c++
template <class T, class Allocator = allocator<T>>
class deque;
```

- T：表示存储在 deque 中的元素的类型。
- Allocator：表示用于分配内存的分配器类型，默认为 allocator。 deque 的内部实现使用了一系列的存储块（缓冲区），每个存储块存储了多个元素，并且通过指针进行连接。这种设计使得在两端进行插入和删除操作的时间复杂度为常数时间，即 O (1)。 后续的算法课中的 “单调队列” 将使用双端队列来实现。单纯考察双端队列的并不常见。

| 函数          | 描述                    | 时间复杂度 |
| :------------ | :---------------------- | :--------- |
| push_back(x)  | 在尾部插入元素 x        | 平摊 O (1) |
| push_front(x) | 在头部插入元素 x        | 平摊 O (1) |
| pop_back()    | 弹出尾部元素            | 平摊 O (1) |
| pop_front()   | 弹出头部元素            | 平摊 O (1) |
| front()       | 返回头部元素            | O(1)       |
| back()        | 返回尾部元素            | O(1)       |
| empty()       | 检查 deque 是否为空     | O(1)       |
| size()        | 返回 deque 中元素的个数 | O(1)       |
| clear()       | 清空 deque 中的所有元素 | O(N)       |



## 例题讲解

### CLZ银行问题

> lanqiaoOJ 1113

<img src="D:\Skills\knowledge\assets\image-20261205174921123.png" alt="image-20261205174921123" style="zoom:50%;" /><img src="D:\Skills\knowledge\assets\image-20261205174945531.png" alt="image-20261205174921123" style="zoom:50%;" />



#### 思路

两个队列进行操作，每次循环用三个参数记录（操作类型、人名、队列名），根据参数进行对应的队列操作即可



#### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

queue<string> V;
queue<string> N;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n;
  cin >> n;

  // 读入n次指令
  for (int i = 0; i < n; i++) {
    string type, name, qName; // 指令类型，人名，队列名
    cin >> type;
    if (type == "IN") {
      cin >> name >> qName;
      if (qName == "V") {
        V.push(name);
      } else {
        N.push(name);
      }
    } else {
      cin >> qName;
      if (qName == "V") {
        V.pop();
      } else {
        N.pop();
      }
    }
    
  }

  // 输出
  while (!V.empty()) {
    cout << V.front() << endl;
    V.pop();
  }
  while (!N.empty()) {
    cout << N.front() << endl;
    N.pop();
  }
  return 0;
}
```





### 合并果子

> lanqiaoOJ 741

<img src="D:\Skills\knowledge\assets\image-20261206153125396.png" alt="image-20261206153125396" style="zoom: 45%;" /><img src="D:\Skills\knowledge\assets\image-20261206153157375.png" alt="image-20261206153157375" style="zoom:67%;" />



#### 思路

用优先队列，每次取最小的两个相加，然后把相加的结果放回去



#### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

priority_queue<int, vector<int>, greater<int>> Q;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, x;
  cin >> n;
  for (int i = 0; i < n; i++) {
    cin >> x;
    Q.push(x);
  }

  // 耗费体力值
  int ret = 0;
  // 搬n-1次
  while (--n) {
    int first, second;
    first = Q.top();
    Q.pop();
    second = Q.top();
    Q.pop();
    ret += first + second;
    Q.push(first + second);
  }
  // 输出
  cout << ret;
  return 0;
}
```







# set

## set 集合

set 是一种容器，用于存储一组唯一的元素，并按照一定的排序规则进行排序

set 中的元素是**按照升序排序的，默认情况下**，它使用元素的比较运算符（<）来进行排序

set 的定义和结构如下：

```c++
template <class Key, class Compare = less<Key>,
          class Allocator = allocator<Key>>
class set;
```

- Key：表示存储在 set 中的元素的类型。
- Compare：表示元素之间的比较函数对象的类型，默认为 less，即按照元素的值进行比较
- Allocator：表示用于分配内存的分配器类型，默认为 allocator

set 的内部实现使用了红黑树（一种自平衡的二叉搜索树）来存储元素，并保持元素的有序性

这使得在 set 中插入、删除和查找元素的时间复杂度都是对数时间，即 O (log n)

set 中的元素是**唯一的，即不允许重复的元素存在**；当插入一个重复的元素时，set 会自动忽略该元素。

| 函数        | 描述                             | 平均时间复杂度 | 最坏时间复杂度 |
| :---------- | :------------------------------- | :------------- | :------------- |
| insert      | 向集合中插入元素                 | O(log n)       | O(log n)       |
| erase       | 从集合中移除元素                 | O(log n)       | O(log n)       |
| find        | 查找集合中的元素                 | O(log n)       | O(log n)       |
| lower_bound | 返回第一个不小于给定值的迭代器   | O(log n)       | O(log n)       |
| upper_bound | 返回第一个大于给定值的迭代器     | O(log n)       | O(log n)       |
| size        | 返回集合中元素的数量             | O(1)           | O(1)           |
| empty       | 检查集合是否为空                 | O(1)           | O(1)           |
| clear       | 清空集合                         | O(n)           | O(n)           |
| begin       | 返回指向集合起始位置的迭代器     | O(1)           | O(1)           |
| end         | 返回指向集合末尾位置的迭代器     | O(1)           | O(1)           |
| rbegin      | 返回指向集合末尾位置的逆向迭代器 | O(1)           | O(1)           |
| rend        | 返回指向集合起始位置的逆向迭代器 | O(1)           | O(1)           |

**修改 set 比较方法**的常见手段，后面的 multiset 类似

```c++
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int, greater<int>> mySet;
    mySet.insert(25);
    mySet.insert(17);
    mySet.insert(39);
    mySet.insert(42);
    for (const auto& elem : mySet) {
        cout << elem << " ";
    }
    cout << endl;
    return 0;
}
```

> 输出：
>
> 42 39 25 17

```c++
#include <iostream>
#include <set>
using namespace std;

struct MyCompare {
    bool operator()(const int& a, const int& b) const {
        // 自定义比较逻辑
        return a > b; // 改为逆序
    }
};
int main() {
    set<int, MyCompare> mySet;
    mySet.insert(25);
    mySet.insert(17);
    mySet.insert(39);
    mySet.insert(42);
    for (const auto& elem : mySet) {
        cout << elem << " ";
    }
    cout << endl;
    return 0;
}
```

> 输出：
>
> 42 39 25 17



## multiset 多重集合

multiset 是一种容器，它与 set 类似，用于存储一组元素，并按照一定的排序规则进行排序

不同之处在于，multiset 容器**允许存储重复的元素**

multiset 的定义和结构与 set 类似，如下所示：

```c++
template <class Key, class Compare = less<Key>,
          class Allocator = allocator<Key>>
class multiset;
```

- Key：表示存储在 multiset 中的元素的类型
- Compare：表示元素之间的比较函数对象的类型，默认为 less，即按照元素的值进行比较
- Allocator：表示用于分配内存的分配器类型，默认为 allocator

multiset 的内部实现也使用红黑树来存储元素，并保持元素的有序性

与 set 不同的是，multiset 中的元素可以重复出现

| 函数        | 描述                                 | 平均时间复杂度 | 最坏时间复杂度 |
| :---------- | :----------------------------------- | :------------- | :------------- |
| insert      | 向多重集合中插入元素                 | O(log n)       | O(log n)       |
| erase       | 从多重集合中移除元素                 | O(log n)       | O(log n)       |
| find        | 查找多重集合中的元素                 | O(log n)       | O(log n)       |
| lower_bound | 返回第一个不小于给定值的迭代器       | O(log n)       | O(log n)       |
| upper_bound | 返回第一个大于给定值的迭代器         | O(log n)       | O(log n)       |
| size        | 返回多重集合中元素的数量             | O(1)           | O(1)           |
| empty       | 检查多重集合是否为空                 | O(1)           | O(1)           |
| clear       | 清空多重集合                         | O(n)           | O(n)           |
| begin       | 返回指向多重集合起始位置的迭代器     | O(1)           | O(1)           |
| end         | 返回指向多重集合末尾位置的迭代器     | O(1)           | O(1)           |
| rbegin      | 返回指向多重集合末尾位置的逆向迭代器 | O(1)           | O(1)           |
| rend        | 返回指向多重集合起始位置的逆向迭代器 | O(1)           | O(1)           |



## unordered_set 无序集合

unordered_set 是一种容器，用于存储一组唯一的元素，并且**没有特定的顺序**

unordered_set 容器使用哈希表来实现元素的存储和访问，因此元素的插入、删除和查找的时间复杂度都是常数时间，即 O (1)

unordered_set 的定义和结构如下：

```c++
template <class Key, class Hash = hash<Key>,
          class KeyEqual = equal_to<Key>,
          class Allocator = allocator<Key>>
class unordered_set;
```

- Key：表示存储在 unordered_set 中的元素的类型
- Hash：表示用于计算元素哈希值的哈希函数对象的类型，默认为 hash，使用 Key 类型的默认哈希函数
- KeyEqual：表示用于比较元素是否相等的函数对象的类型，默认为 equal_to，使用 Key 类型的默认相等比较函数
- Allocator：表示用于分配内存的分配器类型，默认为 allocator

unordered_set 中的元素是**唯一的，即不允许重复的元素存在**；当插入一个重复的元素时，unordered_set 会自动忽略该元素。

| 函数   | 描述                       | 平均时间复杂度 | 最坏时间复杂度 |
| :----- | :------------------------- | :------------- | :------------- |
| insert | 向无序集合中插入元素       | O(1)           | O(n)           |
| erase  | 从无序集合中移除元素       | O(1)           | O(n)           |
| find   | 查找无序集合中的元素       | O(1)           | O(n)           |
| count  | 返回元素在集合中的出现次数 | O(1)           | O(n)           |
| size   | 返回无序集合中元素的数量   | O(1)           | O(1)           |

这些时间复杂度是基于哈希函数的性能和哈希冲突的情况来计算的

平均情况下，unordered_set 的插入、查找和移除操作都具有常数时间复杂度 O (1)

然而，在最坏情况下，这些操作的时间复杂度可能为 O (n)，其中 n 是无序集合中的元素数量。最坏情况通常发生在哈希冲突较为严重的情况下，导致需要线性探测或链式解决冲突，从而影响性能

**所以我们一般情况下不会使用 unordered_set，而选择使用复杂度更稳定的 set**



## 代码示例

#### set 示例代码

```c++
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> mySet;
    // 插入元素
    mySet.insert(5);
    mySet.insert(2);
    mySet.insert(8);
    mySet.insert(2); // 重复元素

    // 遍历集合
    cout << "Set elements: ";
    for (const auto& elem : mySet) {
        cout << elem << " ";
    }
    cout << endl;

    // 查找元素
    int searchValue = 5;
    auto it = mySet.find(searchValue);
    if (it != mySet.end()) {
        cout << searchValue << " found in the set." << endl;
    } else {
        cout << searchValue << " not found in the set." << endl;
    }

    // 移除元素
    int removeValue = 2;
    mySet.erase(removeValue);
    // 再次遍历集合
    cout << "Set elements after removal: ";
    for (const auto& elem : mySet) {
        cout << elem << " ";
    }
    cout << endl;

    // 清空集合
    mySet.clear();
    // 检查集合是否为空
    if (mySet.empty()) {
        cout << "Set is empty." << endl;
    } else {
        cout << "Set is not empty." << endl;
    }
    return 0;
}
```

> 输出：
>
> Set elements: 2 5 8 
> 5 found in the set.
> Set elements after removal: 5 8 
> Set is empty.



#### multiset 示例代码

```c++
#include <iostream>
#include <set>
using namespace std;

int main() {
    multiset<int> myMultiset;
    // 插入元素
    myMultiset.insert(5);
    myMultiset.insert(2);
    myMultiset.insert(8);
    myMultiset.insert(2); // 允许重复元素

    // 遍历多重集合
    cout << "Multiset elements: ";
    for (const auto& elem : myMultiset) {
        cout << elem << " ";
    }
    cout << endl;

    // 查找元素
    int searchValue = 5;
    auto range = myMultiset.equal_range(searchValue);
    if (range.first != range.second) {
        cout << searchValue << " found in the multiset." << endl;
    } else {
        cout << searchValue << " not found in the multiset." << endl;
    }

    // 移除元素
    int removeValue = 2;
    myMultiset.erase(removeValue);
    // 再次遍历多重集合
    cout << "Multiset elements after removal: ";
    for (const auto& elem : myMultiset) {
        cout << elem << " ";
    }
    cout << endl;

    // 清空多重集合
    myMultiset.clear();
    // 检查多重集合是否为空
    if (myMultiset.empty()) {
        cout << "Multiset is empty." << endl;
    } else {
        cout << "Multiset is not empty." << endl;
    }
    return 0;
}
```

> 输出：
>
> Multiset elements: 2 2 5 8 
> 5 found in the multiset.
> Multiset elements after removal: 5 8 
> Multiset is empty.



#### unordered_set 示例代码

```c++
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<int> myUnorderedSet;
    // 插入元素
    myUnorderedSet.insert(5);
    myUnorderedSet.insert(2);
    myUnorderedSet.insert(8);
    myUnorderedSet.insert(2); // 重复元素

    // 遍历无序集合
    cout << "Unordered set elements: ";
    for (const auto& elem : myUnorderedSet) {
        cout << elem << " ";
    }
    cout << endl;

    // 查找元素
    int searchValue = 5;
    auto it = myUnorderedSet.find(searchValue);
    if (it != myUnorderedSet.end()) {
        cout << searchValue << " found in the unordered set." << endl;
    } else {
        cout << searchValue << " not found in the unordered set." << endl;
    }

    // 移除元素
    int removeValue = 2;
    myUnorderedSet.erase(removeValue);
    // 再次遍历无序集合
    cout << "Unordered set elements after removal: ";
    for (const auto& elem : myUnorderedSet) {
        cout << elem << " ";
    }
    cout << endl;

    // 清空无序集合
    myUnorderedSet.clear();
    // 检查无序集合是否为空
    if (myUnorderedSet.empty()) {
        cout << "Unordered set is empty." << endl;
    } else {
        cout << "Unordered set is not empty." << endl;
    }
    return 0;
}
```

> 输出：
>
> 顺序不固定，哈希表无序







# stack

## stack 的定义和结构 

stack 是一种**后进先出（LIFO）的数据结构**，使用前需要包含头文件`<stack>`

stack 提供了一组函数来操作和访问元素，但它的功能相对较简单

stack 的定义和结构如下（仅作了解即可）：

```c++
template <class T, class Container = deque<T>>
class stack;
```



## stack 的常用函数

| 函数    | 描述               | 时间复杂度 |
| :------ | :----------------- | :--------- |
| push(x) | 在栈顶插入元素 x   | O(1)       |
| pop()   | 弹出栈顶元素       | O(1)       |
| top()   | 返回栈顶元素       | O(1)       |
| empty() | 检查栈是否为空     | O(1)       |
| size()  | 返回栈中元素的个数 | O(1)       |

tips：如果将一个数组的元素依次放入栈，再依次取出，则可以将数组翻转



## 代码示例

```c++
#include <iostream>
#include <stack>

using namespace std;

int main() {
    stack<int> myStack;
    // 向栈中插入元素
    myStack.push(10);
    myStack.push(20);
    myStack.push(30);
    myStack.push(40);

    // 获取栈顶元素
    cout << "栈顶元素：" << myStack.top() << endl;
    // 弹出栈顶元素
    myStack.pop();

    // 再次获取栈顶元素
    cout << "弹出一个元素后的栈顶元素：" << myStack.top() << endl;

    // 检查栈是否为空
    if (myStack.empty()) {
        cout << "栈为空" << endl;
    } else {
        cout << "栈不为空" << endl;
    }

    // 获取栈的大小
    cout << "栈的大小：" << myStack.size() << endl;

    return 0;
}
```

> 输出：
>
> 栈顶元素：40
> 弹出一个元素后的栈顶元素：30
> 栈不为空
> 栈的大小：3







# vector

## vector 的定义和特性

在 C++ 中，vector 是一个动态数组容器，可以存储一系列相同类型的元素，它是标准库`<vector>`中定义的模板类

vector 的定义和结构非常简单，它由以下几个重要的部分组成： 

**模板类声明**：vector 是一个模板类，因此在使用之前需要包含头文件`<vector>`

声明一个 vector 对象的通用语法如下：`std::vector<T> vec;` 这里的 T 是要存储在 vector 中的元素类型

**容器大小**：vector 是一个动态数组，可以根据需要自动调整大小，它会根据元素的数量动态分配内存空间

**元素访问**：可以通过索引来访问 vector 中的元素；索引从 0 开始，最后一个元素的索引是 `size()-1`；可以使用 `[]` 运算符或 `at()` 函数来访问元素。

**元素添加和删除**：可以使用 `push_back()` 函数在 vector 的末尾添加元素，使用 `pop_back()` 函数删除末尾的元素；还可以使用 `insert()` 函数在指定位置插入元素，使用 `erase()` 函数删除指定位置的元素。

**容器大小管理**：可以使用 `size()` 函数获取 vector 中元素的数量，使用 `empty()` 函数检查 vector 是否为空。还可以使用 `resize()` 函数调整 vector 的大小。

**迭代器**：vector 提供了迭代器，可以用于遍历容器中的元素；可以使用 `begin()` 函数获取第一个元素的迭代器，使用 `end()` 函数获取指向最后一个元素之后位置的迭代器。



## vector 的常用函数

| 函数        | 说明                                         |
| :---------- | :------------------------------------------- |
| push_back() | 将元素添加到 vector 的末尾                   |
| pop_back()  | 删除 vector 末尾的元素                       |
| begin()     | 返回指向 vector 第一个元素的迭代器           |
| end()       | 返回指向 vector 最后一个元素之后位置的迭代器 |

示例：

```c++
std::vector<int> vec = {10, 20, 30};
for (auto it = vec.begin(); it != vec.end(); ++it) {
    std::cout << *it << " ";
}
```



## vector 排序去重 

排序： 要对 vector 进行排序，可以使用标准库中的 `std::sort` 函数；该函数位于头文件`<algorithm>`中

```c++
#include <algorithm>
std::vector<T> vec = {...};
std::sort(vec.begin(), vec.end());
```

这里的 T 是 vector 中元素的类型

`std::sort` 函数接受两个迭代器参数，表示要排序的范围

`vec.begin()` 返回指向 vector 第一个元素的迭代器 `vec.end()` 返回指向最后一个元素之后位置的迭代器

排序示例代码：

```c++
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> vec = {5, 2, 8, 1, 9};
    std::sort(vec.begin(), vec.end());

    for (const auto& num : vec) {
        std::cout << num << " ";
    }
    return 0;
}
```

> 输出：
>
> 1 2 5 8 9

去重： 要去除 vector 中的重复元素，可以使用 `std::unique` 函数；该函数位于头文件`<algorithm>`中

```c++
#include <algorithm>
std::vector<T> vec = {...};
std::sort(vec.begin(), vec.end());
auto last = std::unique(vec.begin(), vec.end());
vec.erase(last, vec.end());
```

首先，需要对 vector 进行排序，以便相同的元素相邻

然后，`std::unique` 函数将重复的元素移动到 vector 的末尾，并返回一个指向不重复元素的迭代器

最后，可以使用 `vec.erase` 函数将重复元素从 vector 中删除

去重示例代码：

```c++
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> vec = {2, 1, 3, 2, 4, 1, 5, 4};
    std::sort(vec.begin(), vec.end());
    auto last = std::unique(vec.begin(), vec.end());
    vec.erase(last, vec.end());

    for (const auto& num : vec) {
        std::cout << num << " ";
    }
    return 0;
}
```

> 输出：
>
> 1 2 3 4 5

综合示例：

```c++
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    // 创建一个空的 std::vector 对象
    std::vector<int> numbers;
    // 向向量中添加元素
    numbers.push_back(5);
    numbers.push_back(2);
    numbers.push_back(8);
    numbers.push_back(5);
    numbers.push_back(1);
    numbers.push_back(2);
    numbers.push_back(9);
    numbers.push_back(8);

    // 打印向量中的元素
    std::cout << "原始向量中的元素：";
    for (const auto& number : numbers) {
        std::cout << number << " ";
    }
    std::cout << std::endl;

    // 对向量进行排序
    std::sort(numbers.begin(), numbers.end());
    // 打印排序后的向量
    std::cout << "排序后的向量：";
    for (const auto& number : numbers) {
        std::cout << number << " ";
    }
    std::cout << std::endl;

    // 去除重复元素
    numbers.erase(std::unique(numbers.begin(), numbers.end()), numbers.end());
    // 打印去重后的向量
    std::cout << "去重后的向量：";
    for (const auto& number : numbers) {
        std::cout << number << " ";
    }
    std::cout << std::endl;

    // 向向量中插入元素
    numbers.insert(numbers.begin() + 2, 3);
    // 打印插入元素后的向量
    std::cout << "插入元素后的向量：";
    for (const auto& number : numbers) {
        std::cout << number << " ";
    }
    std::cout << std::endl;

    // 删除向量中的某个元素
    numbers.erase(numbers.begin() + 4);
    // 打印删除元素后的向量
    std::cout << "删除元素后的向量：";
    for (const auto& number : numbers) {
        std::cout << number << " ";
    }
    std::cout << std::endl;

    // 检查向量是否为空
    if (numbers.empty()) {
        std::cout << "向量为空" << std::endl;
    } else {
        std::cout << "向量不为空" << std::endl;
    }

    // 获取向量的大小
    std::cout << "向量的大小：" << numbers.size() << std::endl;
    // 清空向量
    numbers.clear();
    // 检查向量是否为空
    if (numbers.empty()) {
        std::cout << "向量为空" << std::endl;
    } else {
        std::cout << "向量不为空" << std::endl;
    }

    return 0;
}
```

> 输出：
>
> 原始向量中的元素：5 2 8 5 1 2 9 8 
> 排序后的向量：1 2 2 5 5 8 8 9 
> 去重后的向量：1 2 5 8 9 
> 插入元素后的向量：1 2 3 5 8 9 
> 删除元素后的向量：1 2 3 5 9 
> 向量不为空
> 向量的大小：5
> 向量为空







# 总结练习

## 小蓝吃糖果

> lanqiaoOJ 1924

<img src="D:\Skills\knowledge\assets\image-20261206200434802.png" alt="image-20261206200434802" style="zoom:67%;" />



### 思路：鸽巢原理

这是一个经典的"相邻不能相同"重排问题，核心结论是：

> 设糖果总数为 `sum`，数量最多的一种有 `max` 个
> **能吃完的充要条件是：`max <= sum - max + 1`，即 `max <= (sum + 1) / 2`**

*为什么？*

把数量最多的那种糖果先排开：

```
A _ A _ A _ ... _ A
```

假设最多的是 `max` 个 A，它们之间（以及两端）共有 `max + 1` 个"空隙"

为了让 A 不相邻，**其他所有糖果的数量**（`sum - max`）必须足够填满这些空隙（至少 `max - 1` 个空隙即可，因为两端可空）

等价于：`sum - max >= max - 1`，即 `2 * max <= sum + 1`，也就是 `max <= (sum + 1) / 2`



### 验证样例

`4 1 1`：sum = 6，max = 4。
`(6+1)/2 = 3`，而 `4 > 3` → 不满足 → 输出 `No`。✔

再比如 `3 3`：sum = 6，max = 3，`(6+1)/2 = 3`，`3 <= 3` → `Yes`（如 `A B A B A B`）。



### 代码

```c++
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;
    long long sum = 0, mx = 0;
    for (int i = 0; i < n; i++) {
        long long x;
        cin >> x;
        sum += x;
        mx = max(mx, x);
    }
    if (mx <= (sum + 1) / 2)
        cout << "Yes" << endl;
    else
        cout << "No" << endl;
    return 0;
}
```

也可以直接用优先队列取mx

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

priority_queue<int> rq;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  ll sum = 0;
  int n; cin >> n;
  while (n--) {
    int x; cin >> x;
    sum += x;
    rq.push(x);
  }

  int mx = rq.top();
  string ret = (sum - mx >= mx - 1) ? "Yes" : "No";
  cout << ret;
  return 0;
}
```



### 注意点

- `sum` 最大可达 `n * mi ≈ 10^12`，**必须用 `long long`**，`int` 会溢出
- 用 `(sum + 1) / 2` 而不是 `sum / 2` 做整除，避免奇偶误差
- 时间复杂度 `O(n)`，空间 `O(1)`，适合 `n` 到 `10^6` 的规模

一句话总结：**看最多的那种糖果是否超过总数的一半（向上取整），超过就无解**





## 小蓝的括号串1

> lanqiaoOJ 2490

<img src="D:\Skills\knowledge\assets\image-20261206202134185.png" alt="image-20261206202134185" style="zoom:67%;" />



### 思路

用栈，遇见 `(` 就入栈，遇见 `)` 就去看栈顶有没有可以匹配的 `(` ，有就把这个 `(` 出栈继续循环，没有就说明这个串不合法；最后看栈里面还有没有内容，如果有就说明这个串不合法



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

stack<char> st;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  bool flag = true;
  int n; cin >> n;
  for (int i = 0; i < n; i++) {
    char ch; cin >> ch;
    if (ch == '(') {
      st.push(ch);
    } else {
      if (st.empty()) flag = false;
      else st.pop();
    }
  }

  if (!st.empty()) flag = false;
  
  string ret = flag ? "Yes" : "No";
  cout << ret;

  return 0;
}
```





## 快递分拣

> lanqiaoOJ 1531

<img src="D:\Skills\knowledge\assets\image-20261206204752633.png" alt="image-20261206204752633" style="zoom: 67%;" /><img src="D:\Skills\knowledge\assets\image-20261206204821891.png" alt="image-20261206204821891" style="zoom:50%;" />



### 思路

用 `map<string, vector<string>>` 存城市和单号的对应关系，再用一个 `vector<string>` 存输入的城市以便按输入城市顺序输出结果



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

map<string, vector<string>> mp;
vector<string> citys;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n; cin >> n;
  for (int i = 0; i < n; i++) {
    string num, city;
    cin >> num >> city;
    // 如果是第一次见这个city，就把city插入citys
    if (!mp.count(city)) {
      citys.push_back(city);
    }
    mp[city].push_back(num);
  }

  // 按输入顺序输出
  for (auto &city : citys) {
    cout << city << " " << mp[city].size() << endl;
    for (auto &num : mp[city]) {
      cout << num << endl;
    }
  }

  return 0;
}
```







# 差分

## 差分的原理和特点

对于一个数组`a[]`，差分数组`diff[]`的定义是：

\(diff[i] = a[i] - a[i - 1]\)

对差分数组做前缀和可以还原为原数组：
$$
\begin{align*} &diff[1] + diff[2] + diff[3] + \dots + diff[i] \\ =\ &a[1] + (a[2] - a[1]) + (a[3] - a[2]) + \dots + (a[i] - a[i - 1]) \\ =\ &a[i] \end{align*}
$$
利用差分数组可以实现快速的区间修改，下面是将区间\([l, r]\)都加上x的方法：

```c++
diff[l] += x;
diff[r + 1] -= x;
```

在修改完成后，需要做前缀和恢复为原数组，所以上面这段代码的含义是： 

`diff[l] += x` 表示将区间\([l, n]\)都加上x，但是是\([r + 1, n]\)我们并不想加x，所以再将\([r + 1, n]\)减去x即可

但是注意，差分数组不能实现 “边修改边查询（区间和）”，只能实现 “多次修改完次查询”

如果要实现 “边修改边查询” 需要使用树状数组、线段树等数据结构



## 差分的实现

直接用循环 \(O(n)\) 实现即可，注意这里建议使得 \(a[0] = 0\)，下标从 1 开始。

```c++
for(int i = 1; i <= n; ++ i)
    diff[i] = a[i] - a[i - 1];
```

将区间 \([l, r]\) 都加上 x：

```c++
diff[l] += x;
diff[r + 1] -= x;
```



## 例题讲解

### 区间更新

> lanqiaoOJ 3291

<img src="D:\Skills\knowledge\assets\image-20261207195522303.png" alt="image-20261207195522303" style="zoom:67%;" />



#### 思路

对一个数组在[l, r]区间内全部加上某个数，采用差分很方便



#### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 3;
int a[N];
int diff[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  a[0] = diff[0] = 0;

  int n, m;
  while (cin >> n >> m) {
    // 初始化原数组和差分数组
    for (int i = 1; i <= n; i++) {
      cin >> a[i];
      diff[i] = a[i] - a[i - 1];
    }

    // 区间[l, r]加值
    for (int i = 0; i < m; i++) {
      int x, y, z;
      cin >> x >> y >> z;
      diff[x] += z;
      if (y + 1 <= n) diff[y + 1] -= z;
    }

    // 还原
    for (int i = 1; i <= n; i++) {
      a[i] = diff[i] + a[i - 1];
      cout << a[i] << " ";
    }
    cout << endl;
  }

  return 0;
}
```



#### 注意点

1. 这道题是**多组样例输入**，熟悉 `while (cin >> n >> m)` 这种面对多组输入的写法
2. `if (y + 1 <= n)` 的判断实际可以删去，因为 a 数组开得足够大 （y + 1 < N)，不会越界





### 小明的彩灯

> lanqiaoOJ 1276

<img src="D:\Skills\knowledge\assets\image-20261207201443725.png" alt="image-20261207201443725" style="zoom:67%;" />



#### 思路

同前一题，差分 + 前缀和实现区间全部加值



#### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 5e5 + 3;
ll a[N];
ll diff[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  a[0] = 0;
  int n, q; cin >> n >> q;

  // 初始化原数组和差分数组
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    diff[i] = a[i] - a[i - 1];
  }

  // 区间加值
  while (q--) {
    int l, r, x; cin >> l >> r >> x;
    diff[l] += x;
    diff[r + 1] -= x;
  }

  // 还原
  for (int i = 1; i <= n; i++) {
    a[i] = diff[i] + a[i - 1];
    cout << max(0ll, a[i]) << " ";
  }

  return 0;
}
```



#### 注意点

1. 本题数值较大，要开 `long long` 
2. 用 `max(0, a[i])` 实现 a[i] 为负数时输出0，同时 a 数组的数据类型是 `long long` ，所以这里 `0 改为 0ll` ，不然报错







# 递归

## 递归的介绍

概念：递归是指函数直接或间接调用自身的过程

解释递归的两个关键要素： 

基本情况（递归终止条件）：递归函数中的一个条件，当满足该条件时，递归终止，避免无限递归。可以理解为直接解决极小规模问题的方法。 

递归表达式（递归调用）：递归函数中的语句，用于解决规模更小的子问题，再将子问题的答案合并成为当前问题的答案。



## 递归如何实现

递归函数的基本结构如下：

```
返回类型 函数名 (参数列表) {
    // 基本情况（递归终止条件）
    if (满足终止条件) {
    	// 返回终止条件下的结果
    }
    // 递归表达式（递归调用）
    else {
        // 将问题分解为规模更小的子问题
        // 使用递归调用解决子问题
        // 返回子问题的结果
    }
}
```

实现过程：

1. 将大问题分解为规模更小的子问题
2. 使用递归调用解决每个子问题
3. 通过递归终止条件来结束递归

设计时需注意的细节： 

1. 确保递归一定能到递归出口，避免无限递归，这可能导致 TLE（超时）、MLE（超内存）或 RE（运行错误）
2. 考虑边界条件，有时候递归出口不止一个
3. 避免不必要的重复计算，尽可能优化递归函数的性能（例如使用记忆化）



## 递归和循环的比较

递归的特点： 

1. 直观、简洁，易于理解和实现
2. 适用于问题的规模可以通过递归调用不断减小的情况
3. 可以处理复杂的数据结构和算法，如树和图的遍历
4. 存在栈溢出风险（栈空间一般只有 8MB，所以递归层数不宜过深，一般不超过 1e6 层）

循环的特点： 

1. 直接控制流程，效率较高
2. 适用于问题的规模没有明显的缩减，或者需要特定的迭代次数
3. 适合处理大部分的动态规划问题

在部分情况下，递归和循环可以相互转化



## 例题讲解

> lanqiaoOJ 760

<img src="D:\Skills\knowledge\assets\image-20261207212544398.png" alt="image-20261207212544398" style="zoom:67%;" />





### 思路：直接递归定义

设 `f(n)` = 以 `n` 为根能产生的数个数（含 `n` 自己）。则：

- `f(n) = 1`（自己）+ `f(1) + f(2) + ... + f(n/2)`（每个子数 `i` 为根的子树）

因为对 `n`，左边可以放 `i ∈ [1, n/2]` 中任一个，放了 `i` 之后，`i` 左边还能再放，正是 `f(i)` 棵子树。所以：
$$
f(n) = 1 + Σ_{i=1}^{n/2} f(i)
$$
边界：`f(1) = 1`（`1/2 = 0`，没有子节点，只有自己）

### 验证 n = 6

- `f(1) = 1`
- `f(2) = 1 + f(1) = 2`
- `f(3) = 1 + f(1) = 2`
- `f(4) = 1 + f(1) + f(2) = 1 + 1 + 2 = 4`
- `f(5) = 1 + f(1) + f(2) = 4`
- `f(6) = 1 + f(1) + f(2) + f(3) = 1 + 1 + 2 + 2 = 6` ✔

与样例输出 6 一致



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

int f(int n) {
  int ret = 1;
  for (int i = 1; i <= n / 2; i++) {
    ret += f(i);
  }
  return ret;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n; cin >> n;
  cout << f(n);
  return 0;
}
```



### 更优：记忆化 / 递推

观察
$$
f(n) = 1 + Σ_{i=1}^{n/2} f(i)
$$
可以用前缀和递推：

设 `S(k) = f(1) + f(2) + ... + f(k)`，则：

- `f(n) = 1 + S(n/2)`
- `S(n) = S(n-1) + f(n)`

从 `i = 1` 递推到 `n`，`O(n)` 时间，`O(n)` 空间：

```c++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<long long> f(n + 1), S(n + 1);
    f[1] = 1;
    S[1] = 1;
    for (int i = 2; i <= n; i++) {
        f[i] = 1 + S[i / 2];   // i/2 向下取整
        S[i] = S[i - 1] + f[i];
    }
    cout << f[n] << endl;
    return 0;
}
```







# 二分法

## 二分法简介

二分法是一种高效的查找方法，它通过将问题的搜索范围一分为二（两边具有明显的区别），迭代地缩小搜索范围，直到找到目标或确定目标不存在

二分法适用于有序数据集合，并且每次迭代可以将搜索范围缩小一半

二分法本质上也是枚举，但和暴力枚举不同，二分法利用数据结构的单调性减少了很多不必要的枚举，从而极大地提高了效率，一般可以将 `O(n)` 的枚举优化到 `O(logn)`

常见的二分类型有： 1）整数二分 2）浮点二分 3）二分答案（最常见）



## 二分法 - 解题步骤

1. 研究并发现数据结构（或答案变量）的单调性

2. 确定最大区间
   $$
   [\boldsymbol{l},\boldsymbol{r}]
   $$
   确保分界点一定在里面，具体有一些细节：若以
   $$
   \boldsymbol{r}
   $$
   作为答案，那么答案区间在
   $$
   [\boldsymbol{l}+1,\boldsymbol{r}]
   $$
   若以
   $$
   \boldsymbol{l}
   $$
   作为答案，那么答案区间在
   $$
   [\boldsymbol{l},\boldsymbol{r}-1]
   $$
   
3. 确定 check 函数，一般为传入 mid（区间中某个下标），返回 mid 所属区域或返回一个值，当 check 函数较简单时可以直接判断

4. 计算中点
   $$
   \boldsymbol{mid = (l + r) / 2}
   $$
   用 check 判断该移动 l 或 r 指针，具体移动哪个需要根据单调性以及要求的答案来判断

5. 返回 l 或 r，根据题意判断



## 整数二分

找第一个 >= 6 的，即 6 的左边界，返回 right 

找最后一个 >= 6 的，即 6 的右边界，返回 left

<img src="D:\Skills\knowledge\assets\image-20261208152613142.png" alt="image-20261208152613142" style="zoom:50%;" /><img src="D:\Skills\knowledge\assets\image-20261208152650278.png" alt="image-20261208152650278" style="zoom:50%;" />

整数二分就是在一个已有的有序数组上，进行二分查找，一般为找出某个值的位置，或者是找出分界点。 

这个数组肯定是升序的，其数组大小一般在
$$
\boldsymbol{1e6}
$$
以内

区域划分如上图

代码：

```c++
//找到升序数组a中的x第一次出现的位置
int l = 0, r = 1e9;
//注意这里的判断条件，这样可以保证l，r最终一定收敛到分界点
while(l + 1 != r)
{
    int mid = (l + r) / 2;
    //如果a为升序，说明mid偏大了，需要减小mid，就只能将r变小，即r = mid
    if(a[mid] >= x) r = mid;
    else l = mid;
}
cout << r << '\n';
```



## 浮点二分

浮点二分不再是在有序数组上做二分查找，而是在某个实数范围内进行查找，因为实数域本身是单调的，所以也满足单调性，和整数二分的主要区别在于使用的变量类型、退出的判断条件不同

代码：

```c++
//计算单调函数f(x)的零点
double l = 0, r = 1e9, eps = 1e-6;
//注意这里的判断条件，这样可以保证l，r最终一定收敛到分界点
while(r - l >= eps)//eps是一个极小量，设置为1e-6较合适
{
    double mid = (l + r) / 2;
    //f(x)单调递增，f(mid) >= 0，说明mid偏大了，需要减小mid，就只能将r变小，即r = mid
    if(f(mid) >= 0) r = mid;
    else l = mid;
}
//最后返回l，r差别不大
cout << r << '\n';
```



## 二分答案

二分答案是二分法中最常见也最重要的题型，考察的比较灵活，需要选手从题目中**发现某个单调的函数，然后对其进行二分**

常见的模型是： 二分框架（时间复杂度 `O(log m)`)） + check 函数（时间复杂度 `O(n)`）

一般情况下，我们会将答案进行二分，然后在枚举出某个可能解后判断其是否可以更优或者是否合法，从而不断逼近最优解

二分答案的题的特征：如果已知某个答案，很容易判断其是否合法或更优。某些贪心问题可能可以转化成二分答案问题

代码：

```c++
bool check(int mid)
{
    bool res = true;
    //do something to check the authority of mid...
    return res;
}

int main()
{
    int l = 0, r = 1e9;
    while(l + 1 != r)
    {
        int mid = (l + r) / 2;
        //具体写法需要根据题意修改
        if(check(mid)) l = mid;
        else r = mid;
    }
    cout << l << '\n';//具体输出的内容需要根据题意判断
}
```



## lanqiaoOJ 364 跳石头

<img src="D:\Skills\knowledge\assets\image-20261208161801912.png" alt="image-20261208161801912" style="zoom:50%;" /><img src="D:\Skills\knowledge\assets\image-20261208161814815.png" alt="image-20261208161801912" style="zoom:50%;" />



### 一、题目模型

一条河，起点 `0`、终点 `L`，中间 `n` 块石头在 `a[1..n]`（已升序）

至多移走 `m` 块中间石头（起点终点不能移），让**所有相邻跳跃距离的最小值尽量大**，求这个最大值

关键词：**"最小值最大化"** → 二分答案

------

### 二、为什么能二分

设候选答案为 `d`，定义：

> `check(d)` = 要让所有相邻距离都 `≥ d`，**最少需要移走多少块石头**。

- `d` 越大 → 要求越苛刻 → 需要移走的越多 → `check(d)` 越大（**单调不减**）；
- 于是"`check(d) ≤ m`"这个条件对 `d` 是**单调的**：`d` 可行，则更小的 `d` 也可行。

**可行域是一个前缀 `[0, ans]`，答案就是最大的可行 `d`。** 这正是二分的前提。

> 笔记要点：二分答案三件套 —— ①答案有明确范围；②`check` 关于答案单调；③`check` 能高效计算。

------

### 三、`check(d)` 的贪心（本题最核心）

#### 直觉

从左往右跳。维护"**上一块被保留的石头位置** `last`"。遇到下一块 `a[i]`：

- 若 `a[i] - a[last] < d`：这块离上一块太近，**必须移走**它（`res++`），`last` 不动；
- 若 `a[i] - a[last] ≥ d`：留着它，`last = i`。

**为什么"移走当前 `a[i]`"是最优的？** 因为移走它不会让 `last` 后退，对后面的石头"更宽松"；移走 `last` 反而会让间隔更难满足。贪心地"能留就留、留不下就删当前"是标准且正确的。

#### 终点段

中间石头扫完，`last` 是最后保留的中间石头。最后一段是 `L - a[last]`：

- 若 `L - a[last] ≥ d`：合格；
- 若 `L - a[last] < d`：终点**不能删**，只能把 `a[last]` 这块中间石头删掉 → `res++`。

> ⚠️ 这里 `res++` 而非 `return m+1`：终点段短 ≠ 无解，删掉最后保留的那块石头就能救。用 `a[last]` 而不是 `a[n]`，因为 `a[n]` 可能早就被移走了。

#### 代码

```c++
int check(int d) {
    int res = 0, last = 0;          // last 从起点 0 开始
    for (int i = 1; i <= n; i++) {
        if (a[i] - a[last] < d) {
            res++;                   // 移走 a[i]
            continue;
        }
        last = i;                    // 保留 a[i]
    }
    if (L - a[last] < d) res++;      // 终点段不够，删掉最后保留的中间石头
    return res;
}
```

------

### 四、二分框架（找"最后一个满足 check(d) ≤ m"的 d）

```c++
ll l = 0, r = 1e9 + 3;               // l 是可行哨兵，r 是不可行哨兵
while (l + 1 != r) {
    ll mid = (l + r) / 2;
    if (check(mid) > m) r = mid;     // 移太多 → d 太大 → 缩小上界
    else l = mid;                    // 可行 → 尝试更大
}
cout << l;
```

### 这种写法的要点

| 要点                             | 说明                                                         |
| :------------------------------- | :----------------------------------------------------------- |
| **哨兵思想**                     | `l` 恒为"可行"，`r` 恒为"不可行"，循环保证 `l+1 != r`，结束时 `l` 就是答案，`r = l+1` |
| **`l = 0` 为什么可行**           | `check(0)=0 ≤ m` 恒成立，`0` 是合法下界                      |
| **`r = 1e9+3` 为什么不可行**     | `L ≤ 1e9`，取 `d > L` 时所有间隔都 `< d`，`check` 巨大 `> m` |
| **`mid = (l+r)/2` 会不会死循环** | `l+1 != r` 保证 `mid` 严格落在 `(l, r)` 内，且 `mid` 要么赋给 `l` 要么赋给 `r`，区间必缩小 |
| **`l = mid` 而非 `l = mid+1`**   | 因为 `mid` 本身可能就是答案，不能跳过                        |
| **用 `ll`**                      | `L ≤ 1e9`，`l+r` 可能超 `int`；`(l+r)/2` 在 `ll` 下安全（也可写 `l+(r-l)/2`） |

> 对比另一种写法 `while(lo <= hi)` + `ans` 记录：两种都对，但**哨兵法（`l+1!=r`）少一个 `ans` 变量、边界更干净**，推荐固定用这一种，减少出错。

------

### 五、易错点清单（踩过的坑）

1. **终点段用 `a[last]` 不是 `a[n]`**：`a[n]` 可能已被移走，`last` 才是真正的最后保留点。
2. **终点段短时 `res++`，不要 `return m+1`**：终点不能删，但终点前那块能删；"段短"不等于"无解"。
3. **`check` 参数用 `ll`**：`mid` 是 `ll`，传 `int` 会隐式窄化（本题 `≤1e9` 不溢出，但类型一致更稳）。
4. **`a[0] = 0`**：起点放进数组或单独用 `0`，`last` 初值必须是起点。
5. **数组大小**：`a[N]`，`N = 5e4+3`，`n ≤ 5e4`，`a[1..n]` 够。
6. **`m = n` 边界**：可删光中间石头，答案 `L`，上面的哨兵与 `check` 能正确得到。
7. **输出 `l`**：哨兵法结束 `l` 即答案，不要输出 `r`（`r` 是不可行的那个）。

------

### 六、最终完整代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 5e4 + 3;
int a[N], L, n, m;

// 检查函数check(d) 返回最短跳跃长度的最大值为d时要搬走多少石头
// d 与 check(d) 都是单调递增
int check(int d) {
  int res = 0, last = 0;
  for (int i = 1; i <= n; i++) {
    if (a[i] - a[last] < d) {
      // 搬走
      res++;
      continue;
    }

    last = i;
  }

  // 判断终点段是否搬走
  if (L - a[last] < d) res++;

  return res;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> L >> n >> m;
  a[0] = 0;
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
  }

  // 对答案（最短跳跃距离）二分
  ll l = 0, r = 1e9 + 3;
  while (l + 1 != r) {
    ll mid = (l + r) / 2;
    if (check(mid) > m) r = mid;
    else l = mid;
  }

  // 找最后一个<=m的
  cout << l;
  return 0;
}
```





## lanqiaoOJ 3683 肖恩的苹果林

<img src="D:\Skills\knowledge\assets\image-20261208164611701.png" alt="image-20261208164611701" style="zoom:67%;" />



### 思路

同上一题“跳石头”，用 `rm = n - m` 转换为挖了多少个坑，就和前一题移除石头是一样的解法

最大的最近距离越大，要挖的坑就越多，二者具有单调性，二分答案解决

同时这里最后一个点是可以删除的，比上一题更简单



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e5 + 3;
int a[N], n, m, rm;

// check(d) 表示最大最近距离为d 的时候要移除多少个坑
// 二者间具有单调性，移开的坑越多，d 越大
int check(int d) {
  int res = 0, last = 1;
  for (int i = 2; i <= n; i++) {
    if (a[i] - a[last] < d) {
      res++;
      continue;
    }

    last = i;
  }

  return res;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m; rm = n - m;
  for (int i = 1; i <= n; i++) cin >> a[i];
  sort(a + 1, a + n + 1);

  // 二分
  ll l = 0, r = 1e9 + 5;
  while (l + 1 != r) {
    ll mid = (l + r) / 2;
    if (check(mid) > rm) r = mid;
    else l = mid;
  }
  cout << l;
  return 0;
}
```



### 注意点

这里输入用例没有说默认有序，需要 `sort` 对坐标进行排序



## lanqiaoOJ 3404 肖恩的乘法表

<img src="D:\Skills\knowledge\assets\image-20261208204101834.png" alt="image-20261208204101834" style="zoom:67%;" />



### 为什么二分

直接生成 `n*m` 个元素排序，`n,m ≤ 5×10^5`，元素最多 `2.5×10^11` 个，**不可能**。但：

- 值域明确：`[1, n*m]`；
- 能快速数出"`≤ v` 的元素有多少个"（`O(min(n,m))`）；
- "第 k 小" ⇔ "**最小的 v 使 `count(≤v) ≥ k`**"。

→ **二分答案（二分值域）**



### 核心：`count(≤ v)` 怎么算

第 `i` 行是 `i, 2i, 3i, …, m*i`。其中 `≤ v` 的个数 = 满足 `i*j ≤ v` 即 `j ≤ v/i` 的 `j` 个数，而 `j` 只能取 `1..m`：

> **第 i 行贡献 = `min(m, v / i)`**

总计数：

> **`count(v) = Σ_{i=1}^{n} min(m, v / i)`**

**易错点**：

1. **必须 `min(m, ...)`**：`v/i` 可能大于 `m`，但一行只有 `m` 个元素，不能多算



### 完整代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

ll n, m, k;

// check(v) 表示 <= v 的元素个数
// v 越大，<= v的元素个数越多
ll check(ll v) {
  ll res = 0;
  for (int i = 1; i <= n; i++) {
    // 第i行有 v / i 个元素是 <= v的
    res += min(m, v / i);
  }
  return res;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> k;

  // 二分
  ll l = 1, r = n * m + 1;
  while (l + 1 != r) {
    ll mid = (l + r) >> 1;
    if (check(mid) < k) l = mid;
    else r = mid;
  }
  cout << r;
  return 0;
}
```







# 构造

## 什么是构造

构造题在比赛和解决问题的过程中确实是常见的一类题型

它们通常要求解题者通过**观察问题的结构和规律，找到一种通用的方法或模式**，使得在问题规模增大时，依然能够高效地得到答案

在解决构造题时，以下几点思考是很重要的：

- **观察问题规模的增长**：了解问题随着规模的增大，答案的变化趋势。这可以帮助你找到一种通用的解决方案。
- **推广规律**：尝试将你观察到的规律推广到更大的问题规模上。这可能涉及到数学归纳法或者其他类似的思考方式。
- **考虑状态转移**（适用于动态规划等问题）：如果问题可以通过状态转移来求解，那么要仔细考虑从一个状态到另一个状态的转移会带来什么影响。
- **模式识别**：尝试寻找问题中的模式或者特征，这有助于你更好地理解问题的本质。
- **实践和练习**：通过解决大量的构造题，你会逐渐培养出发现规律和应用通用方法的能力。
- **注意特殊情况**：一些构造题在特定的情况下可能会有不同的解法或者规律，要注意考虑这些特殊情况。

总的来说，解决构造题需要一定的观察力、归纳能力和数学思维。随着练习的增多，你会变得越来越熟练在这类问题上。



## 构造的特点

- 构造题的显著特点之一是其**高自由度**： 也就是说一道题的构造方式可能存在多种，但往往会有一种相对简单且能够满足题意的构造方式。这种特性看似降低了难度，使问题更易理解，但实际上，这种高自由度往往会导致考生在面对题目时感到迷茫，难以找到明确的解题思路。
- 构造题的另一个特点在于**其形式的灵活性和多样性**： 并不存在一个通用解法或套路适用于所有构造题，甚至很难找出解题思路的共性。这意味着解决构造题需要考生具备灵活的思维，善于观察和归纳，以便在面对各种不同形式的题目时能够找到切入点和解题方法。

面对构造题的特点，我在做题时一般通过以下方法帮助我更有效地解决这类问题：

- 分析题目要求和条件：
  - 仔细阅读题目，确保你理解了题目的要求和所给的条件。
  - 弄清楚问题的背景和目标，明确你需要构造的内容或解决的问题。
- 尝试特例和极端情况：
  - 试图找出一些特殊情况下的解法，这可以帮助你更好地理解问题的本质。
  - 探索极端情况，看看在极端条件下是否会出现特殊的构造方式或者规律。
- 寻找模式和规律：
  - 观察题目中是否存在一些明显的模式或者规律，这可能是解决问题的关键。
  - 尝试从已知的情况中找到一般性的解法，并推广到更一般的情况。
- 尝试逆向构造：
  - 从问题的反面思考也可以给出有用的线索。尝试反向推导出符合条件的情况。
- 使用数学归纳法：
  - 尝试使用数学归纳法证明某种构造方式在所有情况下都成立。
- 灵活运用已知知识：
  - 将已学的数学、物理、逻辑等知识灵活应用，可能会为你找到新的解法。
- 反复实践和总结：
  - 多做类似的题目，总结解题经验，找出有效的解题方法，虽然不存在通解，但是部分构造题可能会用到相似的套路，如果能够有做题的广度并且经常总结，那么对于你解决构造题目是非常有帮助的。
- 保持耐心和信心：
  - 构造题可能需要时间和多次尝试才能找到合适的解法，保持耐心和信心是很重要的



## 那什么是构造

其实从我前面的描述中，大家也能感受到，构造题目很难找到一个准确的形式化定义，也没有一个通用的解题方法。因此，接下来我们将分享一些经典例题，以帮助大家初步了解构造题的类型。虽然我们不能涵盖所有可能的模式和类型，但可以选择几个比较常见的套路，让大家熟悉一下。



## 构造的应用场景

构造题目在算法竞赛中起着重要的作用，它们旨在考察选手对问题的抽象能力、发现规律的能力以及解决问题的创造性思维。以下是一些构造题目在算法竞赛中的常见应用场景：

- 数学问题：
  - 构造满足一定条件的数列、集合或排列组合。
  - 利用数学关系构造出特定的解。
- 图论问题：
  - 构造特定的图结构，如树、图、有向图等。
  - 根据题意构造出满足条件的图。
- 字符串处理：
  - 构造满足字符串性质的解，如回文串、循环字符串等。
  - 构造满足特定字符串操作的解。
- 组合与排列： 构造出满足一定条件的排列或组合。 根据条件构造特定的排列组合解。
- 游戏策略： 设计游戏规则，构造出有趣的游戏场景，考验选手的策略思维。
- 逻辑推理： 构造逻辑谜题或者推理题，要求选手根据题目信息进行推理，得出正确答案。
- 数据结构： 构造特定的数据结构，如堆、树、图等，要求选手在构造的基础上进行一系列操作。
- 动态规划： 构造状态转移方程，设计合适的状态表示，构造动态规划解。
- 贪心算法： 构造出合适的贪心策略，使得贪心策略能够得到最优解。
- 模拟问题： 设计模拟题，要求选手模拟特定场景或过程，根据模拟的结果得出答案。

这些是一些常见的构造题目应用场景。构造题目的特点是多样化，可以涵盖许多不同的领域和难度级别，有助于培养选手的创造性解决问题的能力。因此，在算法竞赛中，构造题目通常被认为是一种重要的题型。



## 经典例题解析

### 第一题

蓝桥小蓝喜欢数学，他特别喜欢做数学题，有一天他遇到了一个有趣的数学题：
$$
\frac1x+\frac1y+\frac1z=\frac1N
$$
现在给定一个正整数 N，小蓝想知道当 x、y、z 取何值时，上述等式成立

请你帮助小蓝找到满足条件的整数 x、y、z

**输入：** 输入包含一个正整数 N (1<= N <= 1000)

**输出：** 如果存在满足条件的整数 x、y、z，则输出一个满足条件的解，以空格分隔。如果有多组解，请输出任意一组即可。 如果不存在满足条件的解，则输出 "No Solution"。

解析： 
$$
\displaystyle\frac1x+\frac1y+\frac1z=\frac1N
$$
，这个题如果数学题做的多的话，我们能够很快想到： 

当 N=2 时，\(1/2=1/4+1/4\)，\(1/4=3/12=1/12+2/12=1/12+1/6\)，所以 x=4 y=6 z=12 

当 N=3 时，\(1/3=1/6+1/6\)，\(1/6=3/18=1/18+2/18=1/18+1/9\)，所以 x=6 y=9 z=18

这里的答案就跟样例不同了，因为是构造体，答案比较开放，题目的样例是随机出现，一般出题人可能会用一些比较偏的数据误导做题人

当 N=4 时，\(1/4=1/8+1/8\)，\(1/8=1/12+1/24\)，所以 x=8 y=12 z=24 

显然我们可以推导得到，**当 N=n 时，\(x=2n\ \ y=3n\ \ z=6n\) 为原式的一组解**

这个题目可以归类于数学题目，我们需要构造出一组满足某个式子的解

除此之外，有个关于 \(1/n\) 的推论：
$$
\displaystyle\frac1n=\frac1{n+1}+\frac1{n\cdot(n+1)}
$$
原式 
$$
\displaystyle\frac1n=\frac1{n+1}+\frac1{n\cdot(n+1)}=\frac1{n+2}+\frac1{(n+1)\cdot(n+2)}+\frac1{n\cdot(n+1)}
$$
当 n=2 时，x=4 y=6 z=12
$$
\displaystyle\frac12=\frac14+\frac1{12}+\frac16
$$
当 n=3 时，x=5 y=12 z=20
$$
\displaystyle\frac13=\frac15+\frac1{20}+\frac1{12}
$$
我们能看到答案并不唯一，你可以得到任意一组答案即可

------

### 第二题

【题目描述】数学老师给小明出了一道等差数列求和的题目。但是粗心的小明忘记了一部分的数列，只记得其中 N 个整数。现在给出这 N 个整数，小明想知道包含这 N 个整数的最短的等差数列有几项，请输出这几项。

【输入描述】输入的第一行包含一个整数 N。第二行包含 N 个整数 \(A_1,A_2,......,A_N\)。（注意 \(A_1\)~\(A_N\) 并不一定是按等差数列中的顺序给出）

【输出描述】输出一个序列表示答案

所有数字间距离最小的间隔是公差吗？ 

等差数列的最小间隔（实际上不是公差），例如 {2，5，7}，最小的间隔是 2，但公差不是 2，是 1

这其实一个 GCD 构造问题，可以通过计算给定数字间的所有间隔的最大公约数（GCD）来确定 把 n 个数据排序，计算它们的间隔，**对所有间隔做 GCD，结果为公差**

同时，通过最小值、最大值和公差，可以计算出等差数列的最少数量

最少数量等于 =（最大值 - 最小值）/ 公差 + 1。 从最小值到最大值依次输出即可

------

### 第三题

题目描述：给定一个正整数 N，你需要构造一个包含 N 个节点的简单连通图

节点编号从 1 到 N。同时，设任意边的两个节点的编号为 a,b

a,b 需要满足：
$$
\boldsymbol{(a\&1)\texttt{ Xor }(b\&1)=1}
$$
每条边的权值为边所连接的两个节点的编号和，使得的最长边和最短边之间的差值小于等于 3

输入描述： 输入包含一个正整数 N（2 <= N <= 1000\)）

输出描述： 先输出一个 M 表示总共 M 条连边，然后输出包含 M 行，每行包含两个整数，表示图中一条边的两个节点编号

我们先剖析一下含义： 

*奇偶性：*
$$
(a\&1)\texttt{ Xor }(b\&1)=1
$$
 a&1 判断最后一个二进制位是不是 1，如果为 1 则为 1，如果为 0 则为 0

显然为 0 时为偶数，为 1 时为奇数。 

两个数的奇偶性做异或等于 1，那么也就是说 a 和 b 不能同时为奇数或者同时为偶数，即 **a 和 b 一个为奇数另一个为偶数**

回归到题目也就是说一条边两个节点的需要一个为偶数一个为奇数



*权值：*

每条边的权值为边所连接的两个节点的编号和，使得的最长边和最短边之间的差值小于等于 3

这里就比较开放了，连边的方式有很多种，既然是小于等于某个数，那我们让他们最小就好了，或者说不连最小了，没有边按目前的信息是符合题意。 显然出题人早就想到了这一点，不会让我们偷懒钻空子。你需要构造一个包含 N 个节点的简单连通图。

我们虽然不能一个边不连，但是最少的连通图，我们知道是树，最少连 N-1 边，遵循着少连接少出错的原则，我们就构建一个树即可。

剖析完毕： 结论是构建一个棵只由奇偶连边的树，使得最长边和最短边的权值不超过 3。 既然不让超过 3，我们使得连边的权值最小即可，因为最小肯定符合题意（如果有的话），因为最小不符合题意，那么此题无解，因为求的是不超过 3。最小超过了 3 那其他的肯定超过 3。 最小的话就是，让最大值最小，让最小值最大。

假设 N 为偶数的话，那就 1 连 N，3 连 N-2… 此时所有边的值都是 N+1。

可是现在不连通，还需要补充使他们联通。那么所有值为 N+1 的边都连过了，值为 N+2 的有没有（没有，奇偶连边不可能为偶数）。那就考虑 N+3 的，恰好 3 连 N，5 连 N-2，… 此时新的连边值为 N+3。最大最小值差 2。 虽然他符合题意，但其实这并不是唯一解，1 连 N-2，3 连 N-4。此时为 N-1 和 N+1 也相差 2。所以解有开放性，能得到一个即可。

<img src="C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20261209145955565.png" alt="image-20261209145955565" style="zoom:67%;" />

如果 N 为奇数怎么办？ 

那就是在添加一个 N+1 的节点呗，直接挂到 1 上即可，如果求最优解的话其实是这样一个结构，奇数时奇数在左边即可。

------

### 第四题

给定一个正整数 n（n>0）。找到任何一个满足以下条件的整数 s，或者报告没有这样的数字：

在 s 的十进制表示中：

- \(s > 0\)
- s 由 n 位数字组成
- s 中没有任何数字等于 0
- s 不能被它的任何一个数字整除

输入包含多个测试用例。 输入的第一行包含一个整数 t（1<= t <= 400），表示测试用例的数量。 

接下来的 t 行描述了每个测试用例。 每个测试用例包含一个正整数 n（1<= n <= 10^5\)），保证所有测试用例中 n 的总和不超过 \(10^5\)

思路：

1. 首先，我们将最后一位数字设置为 3
2. 然后，我们将前面的位数都设置为 2，这样可以确保数不会被最后一位的 3 整除，由于最后一位是 3 不是偶数所以也没办法被 2 整除
3. 接着，我们检查前面的位数，如果前面的位数的数量是 3 的倍数（一个简单的知识：如果个位数的和能够被 3 整除那么这个数也能被 3 整除），此时那么我们可以将第一位的 2 替换为一个素数（比如 5 或 7），这样就可以确保数不会被整除，同时也满足了题目的条件。

------

### 第五题

给定一个正整数 n，你的任务是找到任意三个整数 a、b 和 c（0 <= a,b,c <= 10^9），使得
$$
(a\oplus b)+(b\oplus c)+(a\oplus c)=n
$$
 或者确定不存在这样的整数。

这里，
$$
a\oplus b
$$
表示 a 和 b 的按位异或运算。例如，
$$
2\oplus4=6，3\oplus1=2
$$
输入：

每个测试包含多个测试用例。第一行包含一个整数 t（1<= t <= 10^4）—— 测试用例的数量

接下来的 t 行包含测试用例的描述。 每个测试用例的唯一一行包含一个整数 n（1 <=  n <= 10^9）

输出：

对于每个测试用例，输出任意三个整数 a、b 和 c（0 <= a,b,c <= 10^9\)），使得
$$
(a\oplus b)+(b\oplus c)+(a\oplus c)=n
$$
如果不存在这样的整数，则输出 -1

解析： 

多组样例，每组样例一个 n，问我们能不能找到三个数满足等式
$$
(a\oplus b)+(b\oplus c)+(a\oplus c)=n
$$
如果能找到就输出 a，b，c，否则输出 -1

首先，我们可以观察到以下性质：

- 奇数与奇数进行异或运算会得到一个偶数
- 偶数与偶数进行异或运算会得到一个偶数
- 奇数与偶数进行异或运算会得到一个奇数

因此，

当 a、b、c 三个数全为奇数或者全为偶数时，得到的结果 n 一定是一个偶数

当 a、b、c 中有两个为奇数时，我们可以假设 a、b 为奇数，那么 n 的结果为偶数 + 奇数 + 奇数 = 偶数

同样地，当 a、b、c 中有两个为偶数时，我们可以假设 a、b 为偶数，那么 n 的结果为偶数 + 奇数 + 奇数 = 偶数

综上所述，**无论 a、b、c 取值如何，都无法得到一个奇数**

因此，当 n 为奇数时，一定无解

而当 n 为偶数时，我们可以取 \(a=b=n>>1,\ c=0\)，这样就构成了一个满足题意的解







# 进制

## 进制的本质

对于一个十进制数字，比如说 153，其本质是每一个数位上的数字乘上这一位上的权重，即： 
$$
153 = (1\times 10^2)+(5\times 10^1)+(3\times 10^0)
$$
 而二进制，只不过是把 10 换成了 2，任意一个非负整数都有唯一的一个二进制表示： 
$$
(153)_{10}=(10011001)_2
$$
在计算机中，数字均通过二进制补码表示，所以学习进制转换尤为重要



## 将任意进制转换为十进制

假设给了一个数组来表示一个 k 进制（假设 k>10）的整数，我们该如何得到它的十进制数？

| k^4   | k^3   | k^2   | k^1   | k^0   |
| :---- | :---- | :---- | :---- | :---- |
| 1     | 3     | 10    | 5     | 7     |
| idx 1 | idx 2 | idx 3 | idx 4 | idx 5 |

```c++
x = 0;
for(int i = 1;i <= n; ++ i)
{
    x = x * k + a[i];
}
cout << x << '\n';
```

$$
i=1，x=1\times k^0 \\i=2，x=1\times k^1+3\times k^0 \\i=3，x=1\times k^2+3\times k^1+10\times k^0 \\i=5，x=1\times k^4+3\times k^3+10\times k^2+5\times k^1+7\times k^0
$$

一般来说，这个 k 进制的数组可以通过对输入字符串的处理得到



## 将十进制转换为任意进制

假设现在有一个十进制数 x，如何转换为 k 进制呢？ 我们可以先假设一个 x 的 k 进制表达式，再逐步地去求解。 
$$
x = a_n\times k^n+\dots+a_1\times k^1+a_0\times k^0 \quad a_na_{n-1}\dots a_2a_1a_0
$$
 对于这个表达式，我们可以快速计算出
$$
a_0 = x \% k
$$
 计算出\(a_0\)之后怎么办，我们只需要将 \(x/=k\)，就可以将原本的\(a_1\)放到\(a_0\)位置上，再同样的求解即可。
$$
x/k = a_n\times k^{n-1}+\dots+a_1\times k^0
$$


```c++
ll x;cin >> x;
while(x) a[++ cnt] = x % k, x /= k;
reverse(a + 1, a + 1 + cnt);//注意要翻转一下，才能使得高位在1的位置
```

例如十进制的 11 转换为二进制，根据这个规则得到的 a 数组为 [1,1,0,1]，而实际上 11 的二进制为 [1,0,1,1]



## lanqiaoOJ 2489 进制

<img src="D:\Skills\knowledge\assets\image-20261209155657719.png" alt="image-20261209155657719" style="zoom:67%;" />



### 代码

```c++
#include <iostream>
using namespace std;
using ll = long long;

const int N = 50;
int a[N];

int main()
{
  string s = "2021ABCD";
  for (int i = 0; i < s.length(); i++) {
    if ('0' <= s[i] && s[i] <= '9') a[i + 1] = s[i] - '0';
    else a[i + 1] = s[i] - 'A' + 10;
  }
  // 进制转换
  ll x = 0;
  for (int i = 1; i <= 8; i++) {
    x = x * 16 + a[i];
  }
  cout << x;
  return 0;
}
```



### 更快的方法

直接输出十六进制的数字

```c++
#include <iostream>
using namespace std;

int main()
{
  unsigned int x = 0x2021ABCD;
  cout << x;
}
```



### 注意点

1. 这题是结果填空，直接设置变量 `s = "2021ABCD"` 即可
2. 字符要先通过如 `- '0'` 或 `- 'A'` 等操作转换为数字
3.  `s` 下标从 0 开始， `a` 下标从 1 开始





## lanqiaoOJ 1230 进制转换

<img src="D:\Skills\knowledge\assets\image-20261209164741367.png" alt="image-20261209164741367" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261209164808403.png" alt="image-20261209164741367" style="zoom:60%;" />



### 思路

套模板，N进制转10进制，10进制转M进制



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e5;
int a[N];
char b[N];

int t, n, m;
string s;

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> t;
  while (t--) {
    cin >> n >> m >> s;
    // N进制转10进制
    for (int i = 0; i < s.length(); i++) {
      if ('0' <= s[i] && s[i] <= '9') a[i + 1] = s[i] - '0';
      else a[i + 1] = s[i] - 'A' + 10;
    }
    ll x = 0;
    for (int i = 1; i <= s.length(); i++) {
      x = x * n + a[i];
    }

    // 10进制转M进制
    int cnt = 0;
    while (x) {
      int num = x % m;
      if (0 <= num && num <= 9) b[++cnt] = '0' + num;
      else b[++cnt] = num - 10 + 'A';
      x /= m;
    }
    reverse(b + 1, b + cnt + 1);

    // 输出
    for (int i = 1; i <= cnt; i++) {
      cout << b[i];
    }
    cout << endl;

  }
  return 0;
}
```



### 注意点

1. 注意字符和数字间的转换，字符转数字用 - '0' ， 数字转字符用 +







# 离散化

## 离散化简介 

把无限空间中有限的个体映射到有限的空间中去，以此提高算法的时空效率

离散化是一种**将数组的值域压缩，从而更加关注元素的大小关系**的算法 

当原数组中的数字很大、负数、小数时（大多数情况下是数字很大），难以将 “元素值” 表示为 “数组下标”，一些依靠下标实现的算法和数据结构无法实现时，我们就可以考虑将其离散化

例如原数组的范围是 [1,1e9]，而数组大小仅为 1e5，那么说明元素值的 “种类数” 最多也就 1e5 种，从而可以利用一个数组（即离散化数组）来表示某个元素值的排名（即第几小），实现值域的压缩，将原数组的元素值作为下标来处理

离散化数组要求内部是有序（一般是去重的，当然也存在不去重的方法，但是比较少见）的，中可以直接通过离散化下标得到值，当然也可以通过值得到离散化下标（通过二分实现）。 

下面是一个离散化的例子： 

a（原数组）：不使用、3、1000、2、99999、2 

L（离散化数组）：2、3、1000、99999 



## 离散化的实现方法

离散化的实现方法比较多样，但原理相同，这里采用 vector 来进行离散化

```c++
#include <bits/stdc++.h>
using namespace std;

vector<int> L;//离散化数组
//返回x在L中的下标
int getidx(int x)
{
    return lower_bound(L.begin(), L.end(), x) - L.begin();
}

const int N = 1e5 + 9;
int a[N];

int main()
{
    int n;cin >> n;
    for(int i = 1; i <= n; ++ i)cin >> a[i];

    //将元素存入L数组中
    for(int i = 1; i <= n; ++ i)L.push_back(a[i]);
    //排序去重
    sort(L.begin(), L.end());
    L.erase(unique(L.begin(), L.end()), L.end());

    return 0;
}
```



## 代码示例

离散化不会单独考察，**一般会结合其他算法或数据结构一起考察**，例如树状数组、线段树、二维平面的计算几何等等

例题： 给定 a 数组，求 a 的离散化数组，并可以通过值找到下标

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 9;
int a[N];

vector<int> L;

int getidx(int x)
{
    return lower_bound(L.begin(), L.end(), x) - L.begin();
}

int main()
{
    int n;cin >> n;
    for(int i = 1;i <= n; ++ i)cin >> a[i];
    for(int i = 1;i <= n; ++ i)L.push_back(a[i]);

    sort(L.begin(), L.end());
    L.erase(unique(L.begin(), L.end()), L.end());

    cout << "离散化数组为：";
    for(const auto &i : L)cout << i << ' ';
    cout << '\n';

    int val;cin >> val;
    cout << getidx(val) << '\n';
    return 0;
}
```







# 枚举

## 枚举算法介绍

枚举算法是一种基本的算法思想，它通过**穷举所有可能的情况**来解决问题

它的基本思想是将问题的解空间中的每个可能的解都枚举出来，并进行验证和比较，找到满足问题条件的最优解或者所有解

枚举算法**适用于问题规模较小、解空间可穷举的情况**。

它的优点是简单直观，不需要复杂的数学推导，易于实现

但是，由于需要穷举所有可能的情况，对于问题规模较大的情况，枚举算法的时间复杂度可能会非常高，效率较低



## 解空间的类型

解空间可以是一个范围内的所有数字（或二元组、字符串等数据），或者满足某个条件的所有数字

当然也可以是解空间树，一般可分为子集树和排列树，针对解空间树，需要使用回溯法进行枚举（在后面讲到搜索的时候会讲到）

我们目前仅使用循环去暴力枚举解空间，具体的解空间类型需要根据题目来理解构造



## 循环枚举解空间 

1. 首先确定解空间的维度，即问题中需要枚举的变量个数。 例如当题目要求的是满足条件的数字时，我们可以循环枚举某个范围内的数字。 如果要求的是满足条件的二元组，我们可以用双重循环分别枚举第一个和第二个变量，从而构造出一个二元组

2. 对于每个变量，确定其可能的取值范围。这些范围可以根据问题的性质和约束条件来确定。 这一步往往是时间复杂度优化的关键

3. 在循环体内，针对每个可能解进行处理。可以进行问题的验证、计算、输出等操作



## lanqiaoOJ 3227 找到最多的数

<img src="D:\Skills\knowledge\assets\image-20261213111244147.png" alt="image-20261213111244147" style="zoom:67%;" />



### 思路

遍历，用 `map` 存，然后遍历 `map` 输出符合的答案



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

map<int, int> mp;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, m; cin >> n >> m;
  for (int i = 1; i <= n * m; i++) {
    int x; cin >> x;
    if (mp.count(x)) mp[x]++;
    else mp[x] = 1;
  }

  for (auto &[k, v] : mp) {
    if (v > (n * m) / 2) {
      cout << k;
    }
  }

  return 0;
}
```



### 注意点

1. 遍历输入可以直接从 1 到 n * m，不用套两层循环，代码更加简洁
2. 判断一个 map 中是否存在某个值，一般用 `count()` 而不是 `find()` ，后者返回迭代器
3. 题目说了，只有一个数字出现超过了一半，所以不用排序找最大的值
4. 遍历 `map` 的形式 `for (const auto &[k, v])` 





## lanqiaoOJ 551 灌溉

<img src="D:\Skills\knowledge\assets\image-20261213150258145.png" alt="image-20261213150258145" style="zoom:50%;" /><img src="D:\Skills\knowledge\assets\image-20261213150328715.png" alt="image-20261213150258145" style="zoom:50%;" />



### 思路

用 `vector<pair<int, int>>` 存已经被灌溉号的方格坐标，每分钟遍历此 `vector` 中的坐标对二维数组中的上下左右进行更新



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 150;
int a[N][N];
vector<pair<int, int>> v;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, m; cin >> n >> m;
  for (int i = 0; i <= n + 1; i++) {
    for (int j = 0; j <= m + 1; j++) {
      a[i][j] = 0;
    }
  }
  // 输入水管位置
  int t; cin >> t;
  for (int i = 1; i <= t; i++) {
    int x, y; cin >> x >> y;
    a[x][y] = 1;
    v.push_back(make_pair(x, y));
  }

  // 开始扩展
  int k; cin >> k;
  while (k--) {
    for (auto &p : v) {
      int i = p.first, j = p.second;
      a[i - 1][j] = a[i + 1][j] = a[i][j - 1] = a[i][j + 1] = 1;
    }    
  }

  // 数被灌溉的格子数
  int cnt = 0;
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
      if (a[i][j] == 1) cnt++;
    }
  }
  cout << cnt;

  return 0;
}
```





## lanqiaoOJ 498 回文日期

<img src="D:\Skills\knowledge\assets\image-20261215102416375.png" alt="image-20261215102416375" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261215102441047.png" alt="image-20261215102416375" style="zoom:57%;" />



### 思路

编写以下函数：

1. 数字转字符串
2. 字符串转数字
3. 是否是闰年
4. 日期是否合法
5. 是否回文
6. 是否是ABABBABA型回文

从题目给的日期遍历到9999年12月31日，符合就输出



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

// 字符串转数字
int s2i(string s) {
  int x = 0;
  for (auto &i : s) {
    x = x * 10 + (i - '0');
  }
  return x;
}

// 数字转字符串
string i2s(int x, int w) {
  string res;
  while (x) {
    res += (x % 10) + '0';
    x /= 10;
  }
  while (res.length() < w) {
    res += '0';
  }
  reverse(res.begin(), res.end());
  return res;
}

// 判断是否是闰年
bool isLeapYear(int y) {
  return (y % 4 == 0 && y % 100 != 0) || (y % 400 == 0);
}

// 判断日期是否合法，因为day是直接从1到31遍历的
bool dayIsOk(int year, int month, int day) {
  int days[13] = { 0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
  if (isLeapYear(year)) days[2] = 29;
  return day <= days[month];
}

// 判断回文1
bool isPa(string s) {
  for (int i = 0; i < s.length(); i++) {
    if (s[i] != s[s.length() - 1 - i]) return false;
  }
  return true;
}

// 判断回文2
bool isPa2(string s) {
  if (!isPa(s)) return false;
  return s[0] == s[2] && s[1] == s[3];
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);

  string s; cin >> s;

  bool ans1 = false, ans2 = false;

  int year = s2i(s.substr(0, 4)), month = s2i(s.substr(4, 2)), day = s2i(s.substr(6, 2));
  for (int i = year; i <= 9999; i++) {
    for (int j = 1; j <= 12; j++) {
      if (i == year && j < month) continue;
      for (int k = 1; k <= 31; k++) {
        if (i == year && j == month && k <= day) continue;
        // 日期不合法
        if (!dayIsOk(i, j, k)) continue;

        string date;
        date = i2s(i, 4) + i2s(j, 2) + i2s(k, 2);
        if (!ans1 && isPa(date)) {
          cout << date;
          ans1 = true;
          cout << endl;
        }
        if (!ans2 && isPa2(date)) {
          cout << date;
          ans2 = true;
        }

      }
    }
  }
  
}
```



### 注意点

1. 函数数字转字符串 `i2s` 要多一个位数 `w` 的参数用于前面补0
2. `if (i == year && j < month) continue;` 和 `if (i == year && j == month && k <= day) continue;` 保证循环的日期在输入日期之后
3. 由于每个月或是闰年的天数不同，要用 `dayIsOk` 判断是否闰年并判断日期是否在这个月合法







# 前缀和

## 前缀和原理和特点

prefix 表示前缀和，前缀和由一个用户输入的数组生成

对于一个数组 a []（下标从 1 开始），我们定义一个前缀和数组 prefix []，满足：
$$
prefix[i]=\sum_{j=1}^{i}a[j]
$$
 prefix 有一个重要的特性，可以用于快速生成 prefix：
$$
prefix[i]=\sum_{j=1}^{i-1}a[j]+a[i]=prefix[i-1]+a[i]
$$


## 实现前缀和

利用前面讲过的特性： prefix [i] = prefix [i - 1] + a [i] 

我们的数组下标均从 1 开始，a [0] = 0，从前往后循环计算即可

 for (int i = 1;i <= n; ++ i) prefix [i] = prefix [i - 1] + a [i];

求区间和： sum (L, R) = prefix [R] − prefix [L − 1]



## lanqiaoOJ 3382 区间次方和

<img src="D:\Skills\knowledge\assets\image-20261215112043138.png" alt="image-20261215112043138" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261215112341379.png" alt="image-20261215112043138" style="zoom:60%;" />



### 思路

由于 k 比较小，所以我们可以处理出五个数组分别表示不同的次方，例如 a3 [] 中的元素都是数组 a 中元素的 3 次方

再对五个数组预处理出前缀和，对于每次询问利用前缀和的性质可 O (1) 解决



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const ll p = 1e9 + 7;
const int N = 1e5 + 5;
ll a[6][N], prefix[6][N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, m; cin >> n >> m;
  for (int j = 1; j <= n; j++) cin >> a[1][j];

  for (int i = 2; i <= 5; i++) {
    for (int j = 1; j <= n; j++) {
      a[i][j] = a[i - 1][j] * a[1][j] % p;
    }
  }

  // 对每行数组进行前缀和
  for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= n; j++) {
      prefix[i][j] = (prefix[i][j - 1] + a[i][j]) % p;
    }
  }

  // 取区间和
  while (m--) {
    int l, r, k; cin >> l >> r >> k;
    cout << (prefix[k][r] - prefix[k][l - 1] + p) % p << endl;
  }
}
```



### 注意点

1. prefix 数组可能会溢出，用 long long
2. `(prefix[k][r] - prefix[k][l - 1] + p) % p` 这里 + p 是因为后面 `prefix[k][l - 1]` 可能因为对p取模而比前面的 `prefix[k][r]` 导致产生负数





## lanqiaoOJ 3419 小郑的蓝桥平衡串

<img src="D:\Skills\knowledge\assets\image-20261215160835458.png" alt="image-20261215112043138" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261215160854996.png" alt="image-20261215112043138" style="zoom:60%;" />



### 思路

L当做-1，Q当作1，做前缀和，O(n^2)遍历区间，区间和为零且比之前记录的区间长度大就更新



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int a[N], prefix[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  string s; cin >> s;
  for (int i = 0; i < s.length(); i++) {
    a[i + 1] = s[i] == 'L' ? -1 : 1;
  }

  // 求前缀和
  prefix[0] = a[0];
  for (int i = 1; i <= s.length(); i++) {
    prefix[i] = prefix[i - 1] + a[i];
  }

  // 暴力遍历
  int mx = 0;
  for (int i = 1; i <= s.length(); i++) {
    for (int j = i; j <= s.length(); j++) {
      if (prefix[j] - prefix[i - 1] == 0) {
        mx = max(mx, j - i + 1);
      }
    }
  }

  cout << mx;
}
```







# 双指针

## 双指针简介 

双指针算法是一种常用的算法技巧，它通常用于在**数组或字符串中进行快速查找、匹配、排序或移动操作**

双指针并非真的用指针实现，一般**用两个变量来表示下标**（在后面都用指针来表示）

双指针算法使用两个指针在数据结构上进行迭代，并根据问题的要求移动这些指针

双指针往往也和单调性、排序联系在一起，在数组的区间问题上，暴力法的时间复杂度往往是 O (n^2) 的，但双指针利用 “单调性” 可以优化到 O (n)。 常见的双指针模型有： 1）对撞指针 2）快慢指针



## 对撞指针

### 简介

指的是两个指针 left、right（简写为 l, r）分别指向序列第一个元素和最后一个元素。 然后 l 指针不断递增，r 不断递减，直到两个指针的值相撞或错开（即 l>=r），或者满足其他要求的特殊条件为止

对撞指针一般用来解决有序数组或者字符串问题（常见于区间问题）： 查找有序数组中满足某些约束条件的一组元素问题：比如二分查找、数字之和等问题。 字符串反转问题：反转字符串、回文数、颠倒二进制等问题

### 求解步骤

1. 使用两个指针 left，right。left 指向序列第一个元素，即：left = 1，right 指向序列最后一个元素，即：right = n
2. 在循环体中将左右指针相向移动，当满足一定条件时，将左指针右移，left ++。当满足另外一定条件时，将右指针左移，right --
3. 直到两指针相撞（即 left == right），或者满足其他要求的特殊条件时，跳出循环体

<img src="D:\Skills\knowledge\assets\image-20261217113327074.png" alt="image-20261217113327074" style="zoom: 50%;" />



## 快慢指针

### 简介

快慢指针一般比对撞指针更难想，也更难写。 指的是两个指针从同一侧开始遍历序列，且移动的步长一个快一个慢。 移动快的指针被称为快指针，移动慢的指针被称为慢指针。 为了方便理解，我们称快指针为 r，慢指针为 l，这样慢指针和快指针构成区间 [l, r]。 两个指针以不同速度、不同策略移动，直到快指针移动到数组尾端，或者两指针相交，或者满足其他特殊条件时为止。

### 求解步骤 

1. 使用两个指针 l、r；l 一般指向序列第一个元素，即：l = 1，r 一般指向序列第零个元素，即：r = 0。即初始时区间 [l, r] = [1, 0] 表示为空区间
1. 在循环体中将左右指针向右移动。当满足一定条件时，将慢指针右移，即 l ++。当满足另外一定条件时（也可能不需要满足条件），将快指针右移，即 r ++，保持 [l, r] 为合法区间
1. 到指针移动到数组尾端（即 l == n 且 r == n），或者两指针相交，或者满足其他特殊条件时跳出循环体

<img src="D:\Skills\knowledge\assets\image-20261217113413606.png" alt="image-20261215112043138" style="zoom:45%;" /><img src="D:\Skills\knowledge\assets\image-20261217113429943.png" alt="image-20261215112043138" style="zoom:45%;" />



## lanqiaoOJ 1372 美丽的区间

<img src="D:\Skills\knowledge\assets\image-20261217115242849.png" alt="image-20261215112043138" style="zoom:65%;" /><img src="D:\Skills\knowledge\assets\image-20261217115336227.png" alt="image-20261215112043138" style="zoom:55%;" />



### 思路

1. **识别信号**：求"最短/最长满足某条件的连续子区间"、序列非负（这题 `a[i] ≥ 1`，窗口和单调，才能用双指针）。**若元素有负，窗口和不再单调，双指针失效**，得用前缀和 + 二分或 map。
2. **三要素**：
   - `i`（左端）、`j`（右端）**都只增不减**，保证 `O(n)`；
   - `sum` 与窗口同步：`j` 扩就 `+= a[j]`，`i` 右移就 `-= a[i]`；
   - 找"最短"时，**每轮 `i` 固定，`j` 扩到刚好够**，记录长度，再移 `i`。
3. **模板**：

```c++
int i = 1, j = 0, sum = 0, ans = n + 1;
for (; i <= n; i++) {
    while (j + 1 <= n && sum < S) sum += a[++j];  // 扩右
    if (sum >= S) ans = min(ans, j - i + 1);     // 记录
    sum -= a[i];                                  // 缩左
}
```



### 版本一：前缀和 + 双指针

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e5 + 7;
ll a[N], prefix[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n; cin >> n;
  ll S; cin >> S;

  for (int i = 1; i <= n; i++) cin >> a[i];

  // 前缀和
  for (int i = 1; i <= n; i++) prefix[i] = prefix[i - 1] + a[i];

  // 双指针
  int left = 1, right = 1, len = 0;
  while (right <= n && left <= right) {
    if (prefix[right] - prefix[left - 1] < S) right++;
    else {
      int cur = right - left + 1;
      len = len == 0 ? cur : min(len, cur);
      left++;
    }
  }

  cout << len;
  return 0;
}
```



### 版本二：滑动窗口 + 实时维护 `sum`

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 9;
int a[N];

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n, S;
    cin >> n >> S;
    for (int i = 1; i <= n; ++i) cin >> a[i];

    int ans = n + 1;

    for (int i = 1, j = 0, sum = 0; i <= n; ++i) {
        // 右端点 j 扩张到：窗口和 >= S，或 j 到 n
        while (i > j || (j + 1 <= n && sum < S))
            sum += a[++j];

        if (sum >= S) ans = min(ans, j - i + 1);

        sum -= a[i];   // 左端点右移，同步从 sum 里减
    }

    cout << (ans > n ? 0 : ans) << '\n';
    return 0;
}
```





## lanqiaoOJ 1621 挑选字串

<img src="D:\Skills\knowledge\assets\image-20261217173830922.png" alt="image-20261215112043138" style="zoom:58%;" /><img src="D:\Skills\knowledge\assets\image-20261217173928926.png" alt="image-20261215112043138" style="zoom:60%;" />



### 关键观察：对固定左端 `l`，满足条件的右端 `r` 是"后缀"

若 `[l, r]` 内 `≥ m` 的个数 `cnt ≥ k`，那么 `[l, r+1], [l, r+2], ..., [l, n]` **都满足**（窗口更大，计数只增不减）。

所以对每个 `l`，只需找**最小的 `r`** 使 `cnt ≥ k`，则右端点取 `r..n` 共 `n - r + 1` 个都合法，累加到答案。

### 双指针结构

- `l`：左端，`for` 从 `1` 扫到 `n`；
- `r`：右端，**只增不减**，`while` 往右扩；
- `cnt`：当前窗口 `[l, r]` 内 `≥ m` 的个数。



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 2010;
int a[N];

int main() {
  ios::sync_with_stdio(0), cout.tie(0), cin.tie(0);
  int n, m, k;
  cin >> n >> m >> k;

  for (int i = 1; i <= n; i++) cin >> a[i];

  int ans = 0, cnt = 0, r = 0;
  for (int l = 1; l <= n; l++) {
    // 扩右
    while (r < n && cnt < k) {
      r++;
      if (a[r] >= m) cnt++;
    }
    // 记录
    if (cnt == k) ans += n - r + 1;
    // 缩左
    if (l <= r && a[l] >= m) cnt--;
  }

  cout << ans;
}
```



### 易错点清单

1. **扩右用 `while` 不是 `if`**：`cnt < k` 时要**一直扩到够**，`if` 只扩一格会漏。
2. **`r < n` 不是 `r <= n`**：先 `r++` 再访问 `a[r]`，`r == n` 时再 `r++` 会越界访问 `a[n+1]`。
3. **缩左要判 `l <= r`**：`a[l]` 必须在窗口内才 `cnt--`，窗口为空（`l > r`）时减了会错。
4. **累加的是 `n - r + 1`**：是"右端点从 `r` 到 `n` 的个数"，不是 `r - l + 1`（那是区间长度）。
5. **1-based 下标**：`a[1..n]`，`r` 初值 `0`，`l` 从 `1` 开始。







# 贪心

## 贪心算法介绍

贪心的**基本原理**：每一步都选择局部最优解，而尽量不考虑对后续的影响，最终达到全局最优解

贪心的**局限性**：贪心算法不能保证获得全局最优解，但在某些问题上具有高效性

贪心的**特征**：贪心选择性质、最优子结构性质（根据我的观察，很多贪心的题目会出现 “**不同的操作产生的贡献相同**” 的特征，在此特征下我们每次选择代价最小的）

贪心的类型多且杂，难以划分，需要不断练习和积累



## 贪心算法实现步骤

1. 确定问题的最优子结构（贪心往往和排序、优先队列等一起出现）
2. 构建贪心选择的策略，可能通过 “分类讨论”、“最小代价”、“最大价值” 等方式来思考贪心策略。简单验证贪心的正确性，采用句式一般是：这样做一定不会使得结果变差、不存在比当前方案更好的方案等等
3. 通过贪心选择逐步求解问题，直到得到最终解



## lanqiaoOJ 545 谈判

<img src="D:\Skills\knowledge\assets\image-20261217180456943.png" alt="image-20261217180456943" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261217205121875.png" alt="image-20261217180456943" style="zoom:60%;" />



### 思路

总操作数一定情况下的最小代价模型

我们知道这里一共需要进行的操作次数一定是 n−1 次，那么贪心地想，如果**每次选择代价最小的两个部落合并**，不仅可以使得当前代价最小，还可以使得后续合并的代价也尽可能小

部落大小通过优先队列来维护



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

priority_queue<int, vector<int>, greater<int>> pq;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n; cin >> n;
  for (int i = 1; i <= n; i++) {
    int x; cin >> x;
    pq.push(x);
  }

  // 合并n-1次
  int ans = 0;
  for (int i = 1; i <= n - 1; i++) {
    int first = pq.top();
    pq.pop();
    int second = pq.top();
    pq.pop();
    int cost = first + second;
    ans += cost;
    pq.push(cost);
  }

  cout << ans;
}
```





## lanqiaoOJ 532 纪念品分组

<img src="D:\Skills\knowledge\assets\image-20261218193554816.png" alt="image-20261218193554816" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261218193620368.png" alt="image-20261218193554816" style="zoom:60%;" />



### 思路

最少数目的贪心模型

为了使得组数最小，我们应该使得每一组内尽可能装两件礼物（最多只能装两件），尽量占满一组的容量

所以贪心策略是，**每一个贵的礼物，带一个便宜的**，因为带也是一组，不带也是一组，肯定选择带，且最贵的和最便宜的最容易占满一组



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 3e4 + 7;
int a[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int w, n; cin >> w >> n;

  for (int i = 1; i <= n; i++) cin >> a[i];

  sort(a + 1, a + n + 1);

  int l = 1, r = n;
  int ans = 0;
  while (l < r) {
    if (a[l] + a[r] <= w) l++;
    r--;
    ans++;
  }

  if (l == r) ans++;

  cout << ans;
}
```





## lanqiaoOJ 2928 分糖果

<img src="D:\Skills\knowledge\assets\image-20261218212149265.png" alt="image-20261218212149265" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261218212220470.png" alt="image-20261218212149265" style="zoom:60%;" />



### 思路

找规律的贪心，考验思维，将字符串分类讨论，设计贪心策略

先给字符串排序，然后我们可以分为三类讨论： 

1) 字符串全相等（假设全 a），那就是尽量使得每个人分到的字符串的最大长度尽可能小就行
2) s [x] == s [1]，说明第 x 个是最小的字符，带着后面所有的字符一起输出
3) s [x] != s [1]，后面一坨字符可以直接丢到 s [1] 后面，分给第一个同学



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 7;
char s[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, x; cin >> n >> x;
  cin >> s + 1;

  sort(s + 1, s + n + 1);
  
  if (s[1] == s[n]) {
    // 全部相等的字符串，尽量均分
    for (int i = 1; i <= n / x + (n % x == 0 ? 0 : 1); i++) cout << s[i];
  }
  else if (s[1] == s[x]) {
    // 够一人一个最小字符
    for (int i = x; i <= n; i++) cout << s[i];
  }
  else {
    // 最后一个不是最小字符，把后面的一堆扔到s[1]后面
    cout << s[x];
  }
  
}
```



### + 剩余全同均分（更优，但测评不过）

> 当x=4, 字符串为aaaabbbb时，这一版答案为ab但上一版为abbbb

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 7;
char s[N];

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n, x;
    cin >> n >> x;
    cin >> s + 1;

    sort(s + 1, s + n + 1);

    string ans;
    if (s[x] != s[1]) {
        // 分支 3：最小字符不够 → s[x]
        ans += s[x];
    } else {
        // 最小字符够 x 人
        ans += s[1];
        if (n == x) {
            cout << ans;
            return 0;
        }
        if (s[n] == s[x + 1]) {
            // 剩余全同 → 均分（更优）
            int num = n - x;
            int cnt = (num + x - 1) / x;      // ceil((n-x)/x)
            ans += s[n] * cnt;
        } else {
            // 剩余不全同 → 全给一人
            for (int i = x + 1; i <= n; i++) ans += s[i];
        }
    }
    cout << ans;
    return 0;
}
```







# 位运算

## 位运算简介

### 位运算的概念和作用

位运算是一种对二进制数的位进行操作的运算方式

它直接对二进制数的每一位进行逻辑操作，而不考虑整个数的数值大小，一般情况下，位运算中每一位都相互独立，各自运算得出结果（左右移除外）。 在计算机科学和编程中，位运算常用于优化算法、位掩码操作、位字段处理等领域。 在竞赛中，位运算经常考察异或的性质、状态压缩、与位运算有关的特殊数据结构、构造题等。 

注意：位运算**只能应用于整数，且一般为非负整数**，不能应用于字符、浮点等类型

### 整数的二进制表示

在计算机中，整数是通过补码表示的，但是一般情况下，我们对负数进行位运算意义不大，99% 情况下都是对正整数进行处理，而正数的原码 = 补码，所以我们直接考虑二进制数的原码，也就是直接地表示二进制数。 

例如整数 10，在计算机中存储如下（按照书写习惯，一般认为右边为低位，在左右移时尤为重要）：

![image-20261219113003016](D:\Skills\knowledge\assets\image-20261219113003016.png)



## 常见的位运算

### 按位与 AND（&） 

按位与运算符（&）用于对两个操作数的对应位进行逻辑与操作

它的运算规则是，只有当两个位都为 1 时，结果位才为 1，否则为 0

**两个数字做与运算，结果不会变大**

<img src="D:\Skills\knowledge\assets\image-20261219113305484.png" alt="image-20261219113305484" style="zoom: 50%;" />

### 按位或 OR（|）

按位或运算符（|）用于对两个操作数的对应位进行逻辑或操作

它的运算规则是，只要两个位中有一个为 1，结果位就为 1，否则为 0

**两个数字做或运算，结果不会变小**

<img src="D:\Skills\knowledge\assets\image-20261219113507832.png" alt="image-20261219113507832" style="zoom:50%;" />

### 按位异或 XOR（^）

按位异或运算符（^）用于对两个操作数的对应位进行逻辑异或操作

它的运算规则是，当两个位不同时，结果位为 1，否则为 0

两个数字做异或运算，结果可能变大也可能变小，也可能不变

<img src="D:\Skills\knowledge\assets\image-20261219113650253.png" alt="image-20261219113650253" style="zoom:50%;" />

异或的性质： 

交换律：x ^ y = y ^ x 

结合律：x ^ (y ^ z) = (x ^ y) ^ z 

自反性：x ^ x = 0 

零元素：x ^ 0 = x 

逆运算：x ^ y = z，则有 z ^ y = x（两边同时异或 y，抵消掉）

### 按位取反（~）

用于对操作数的每一位进行取反操作，即将 0 变为 1，将 1 变为 0

按位取反操作通常用于无符号整数（unsigned int/long long），这是为了避免符号位取反造成干扰

假设某个无符号整数只有 4 位，结果如下（长度不同结果也会不同，需要具体情况具体分析）：

<img src="D:\Skills\knowledge\assets\image-20261219113750266.png" alt="image-20261219113750266" style="zoom:50%;" />

### 按位左移（<<）

左移（<<）操作将一个数的二进制表示向左移动指定的位数

移动后，低位补 0，如果数据类型为有符号整型，注意移动的时候不要移动到符号位上，或者干脆使用无符号整型

1 会移动到符号位上。 左移操作相当于对原数进行乘以 2 的幂次方的操作

例如，对于整数 5（二进制表示为 00000101），执行左移 3 位操作，相当于执行 5 * (2 ^ 3)

<img src="D:\Skills\knowledge\assets\image-20261219113919353.png" alt="image-20261219113919353" style="zoom:50%;" />

### 按位右移（>>）

右移（>>）操作将一个数的二进制表示向右移动指定的位数

移动后，一般情况高位补 0，如果数据类型为有符号整型，注意移动的时候让符号位为 0，或者干脆使用无符号整型

如果符号位上有 1 不会被移走，这是负数位移的规则

右移操作相当于对原数进行除以 2 的幂次方的操作

例如，对于整数 13（二进制表示为 00001101），执行右移 2 位操作，相当于执行 13 / 4 向下取整

<img src="D:\Skills\knowledge\assets\image-20261219114039612.png" alt="image-20261219114039612" style="zoom:50%;" />



## 位运算技巧

### 判断数字奇偶性

公式：x & 1 

如果结果为 1 说明是奇数，结果为 0 说明是偶数

### 获取二进制数的某一位

公式：x >> i & 1

结果必然为 0 或 1，表示 x 的二进制表示中的第 i 位

### 修改二进制中的某一位为 1

公式：x | (1 << i) 

将 x 的第 i 位或上 1，则 x [i] 变为 1，其他位上或上 0 没有影响

修改为 0 就类似地用与运算即可，就是构造出只有第 i 位为 0，其他位都为 1 的一个二进制数然后和 x 做与运算

### 快速判断一个数字是否为 2 的幂次方

公式：x & (x - 1) 

如果 x 为 2 的幂次方，则 x 的二进制表示中只有一个 1，x − 1 就有很多个连续的 1 并且和 x 的 1 没有交集，两者与运算一定为 0，可以证明其他情况必然不为 0

### 获取二进制位中最低位的 1 

公式：lowbit (x) = x & -x 

如果 x = (010010)，则 lowbit (x) = (000010)

常用于数据结构树状数组中



## lanqiaoOJ 1331 二进制中1的个数

<img src="D:\Skills\knowledge\assets\image-20261219115213247.png" alt="image-20261219115213247" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261219115302935.png" alt="image-20261219115213247" style="zoom:60%;" />



### 思路

一个一个比较即可，注意用 `unsigned int` 负数右移最高位会补1



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  unsigned int x; cin >> x;

  int cnt = 0;
  for (int i = 0; i <= 31; i++) {
    if ((x >> i) & 1) cnt++;
  }

  cout << cnt;
}
```





## lanqiaoOJ 3691 区间或

<img src="D:\Skills\knowledge\assets\image-20261220122614607.png" alt="image-20261220122614607" style="zoom:67%;" /><img src="D:\Skills\knowledge\assets\image-20261220122659380.png" alt="image-20261220122614607" style="zoom:50%;" />



### 思路

**拆位算贡献**

将整个问题划分为 31 个部分，分别表示数组元素二进制表示的第 0 位、第 1 位… 第 30 位

计算每一个部分的**前缀和**，对于每次询问，扫描每一个部分，判断这一位是否是 1（即前缀和 > 0），如果是就算上这一位对答案的求和的贡献



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 7;
int a[N], prefix[35][N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, q; cin >> n >> q;

  for (int i = 1; i <= n; i++) cin >> a[i];

  for (int w = 0; w <= 31; w++) {
    for (int i = 1; i <= n; i++) {
      prefix[w][i] = prefix[w][i - 1] + (a[i] >> w & 1);
    }
  }

  while (q--) {
    int l, r; cin >> l >> r;

    int ans = 0;
    for (int w = 0; w <= 30; w++) {
      ans += (1 << w) * (prefix[w][r] - prefix[w][l - 1] >= 1 ? 1 : 0);
    }
    cout << ans << '\n';
  }
}
```



### 注意点

**`1 << w` 用 `int`，`w=31` 时 `1<<31` 是 UB/负数**：

- `a[i] ≤ 10^9 < 2^30`，实际用不到第 31 位，循环 `w <= 31` 偏大；
- 安全写法：`(1LL << w)` 或循环 `w <= 30`。





## lanqiaoOJ 3400 异或森林

<img src="D:\Skills\knowledge\assets\image-20261220165935303.png" alt="image-20261220165935303" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261220165957740.png" alt="image-20261220165935303" style="zoom:60%;" />



### 总子数组数 − 异或值为"平方数"的子数组数

先给结论：题目要"异或结果的**因数个数为偶数**"，而**因数个数为奇数 ⇔ 该数是完全平方数**（含 0，题目特意说"0 的因数个数视为奇数"）。所以：

> **答案 = 总子数组数 − 异或值为完全平方数的子数组数**

------

### 因数个数为奇数 ⇔ 完全平方数

一个数 `x` 的因数成对出现（`d` 和 `x/d`），只有 `d = x/d` 即 `x` 是平方数时，中间那个因数"落单"，总数才是奇数。

- `x = 0`：题目规定"因数个数视为奇数"（补上这个特例）；
- `x = 1,4,9,16,...`：奇数个因数；
- 其余：偶数个因数。

**题目要"偶数个因数" → 排除掉"异或值是平方数（含 0）"的子数组。**

------

### 子数组异或 → 前缀异或

设 `prexor[i] = a[1] ^ a[2] ^ ... ^ a[i]`（`prexor[0] = 0`）。

区间 `[l, r]` 的异或 = `prexor[r] ^ prexor[l-1]`。

所以"区间异或 = `sq`（某平方数）" ⇔ **`prexor[r] ^ prexor[l-1] = sq`** ⇔ **`prexor[l-1] = prexor[r] ^ sq`**。

------

### 计数：`cnt[x]` 记录"之前出现过多少个前缀异或值 = x"

cpp

```c++
cnt[0] = 1;                       // prexor[0] = 0 先算一个
int ans = n * (n + 1) / 2;        // 总子数组数

for (int i = 1; i <= n; i++) {
    for (int j = 0; j <= 200; j++) {
        int sq = j * j;
        ans -= cnt[prexor[i] ^ sq];   // 减去"异或为 sq"的子数组
    }
    cnt[prexor[i]]++;                 // 把当前前缀异或加入计数
}
```

#### 逐行解释

- `ans` 初值 = 全部子数组数 `n(n+1)/2`；
- 对每个右端点 `i`，枚举所有平方数 `sq = j²`，查 `cnt[prexor[i] ^ sq]`——这表示"**有多少个 `l-1` 使得 `prexor[l-1] = prexor[i] ^ sq`**"，即"以 `i` 为右端、异或值 = `sq` 的子数组个数"；
- 这些子数组的异或值是平方数 → **因数个数奇数 → 不满足题目**，从 `ans` 里减去；
- 最后 `cnt[prexor[i]]++`，把 `i` 作为"未来的 `l-1`"登记。

**遍历完所有 `i`，`ans` 剩下的就是"异或值不是平方数"（因数偶数个）的子数组数**，即答案。

------

### 为什么 `j` 枚举到 200？

`a[i] ≤ n ≤ 10^4`，异或值最大 `< 2^14 = 16384`（因为 `a[i] ≤ 10^4 < 2^14`，异或不会超 14 位）。平方数最大 `≤ 16384`，`sqrt(16384) ≈ 128`，枚举到 `j=200`（`200² = 40000`）足够覆盖，**多枚举无害**（`prexor[i] ^ sq` 若超范围，`cnt` 数组下标越界风险？）。

⚠️ **潜在越界**：`prexor[i] ^ sq` 当 `sq = 40000` 时可能 `> N`，访问 `cnt[...]` 越界。但 `prexor[i] < 2^14 = 16384`，`sq ≤ 40000`，异或结果 `< 2^16 = 65536`，而 `cnt[N]` 的 `N = 1e5+9 > 65536`，**下标不越界** ✔（数组开得够大）。这是"数组开大兜底"的写法。

------

### 复杂度和注意点

- **复杂度**：`O(n × 200)` ≈ `2×10^6`（`n ≤ 10^4`），轻松过。
- **`cnt` 数组大小**：要能装下 `prexor[i] ^ sq` 的最大值（`< 2^16`），`N = 1e5+9` 够。
- **`prexor[i]` 范围**：`a[i] ≤ 10^4 < 2^14`，`prexor` 也在 `< 2^14`，`cnt` 开 `2^14` 就够，开大无害。
- **`0` 的处理**：题目说"0 的因数个数视为奇数"，所以 `sq=0` 也要排除（`j=0` 时 `sq=0`，`prexor[i] ^ 0 = prexor[i]`，查 `cnt[prexor[i]]`——正好数"异或为 0 的子数组"）。✔ 代码 `j` 从 0 开始就覆盖了。

------

### 完整代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 7;
int a[N], prexor[N], cnt[N];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n; cin >> n;

  for (int i = 1; i <= n; i++) cin >> a[i];

  // 前缀异或和
  for (int i = 1; i <= n; i++) prexor[i] = prexor[i - 1] ^ a[i];

  int ans = n * (n + 1) / 2;
  cnt[0] = 1;
  for (int i = 1; i <= n; i++) {
    for (int j = 0; j <= 200; j++) {
      int sq = j * j;
      ans -= cnt[prexor[i] ^ sq];
    }

    cnt[prexor[i]]++;
  }

  cout << ans << '\n';
}
```

