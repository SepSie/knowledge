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
- Compare：表示用于比较键的函数对象的类型，默认为 less，使用键类型的默认比较函数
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



#### unordered_map 示例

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



