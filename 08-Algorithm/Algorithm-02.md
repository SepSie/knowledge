# 插入排序

## 插入排序的思想

插入排序是一种简单直观的排序算法，其基本思想是将待排序的元素逐个插入到已排序序列的合适位置中，使得已排序序列逐渐扩大，从而逐步构建有序序列，最终得到完全有序的序列

它类似于我们打扑克牌时的排序方式，将一张张牌插入到已经有序的手牌中。 时间复杂度为 O(n^2)



## 插入排序的实现

```c++
//i表示当前要确定的位置
for(int i = 2;i <= n; ++ i)
{
    //此时[1, i - 1]已经为有序的数组
    int val = a[i], j;
    //将val和a[j - 1]比较
    //如果val < a[j - 1]就将a[j - 1]往后移动一格
    //给val留出位置
    for(j = i;j > 1 && val < a[j - 1]; -- j)
    {
        a[j] = a[j - 1];
    }
    //当循环跳出时，j = 1或val >= a[j]，且此时a[j]已经往后移动
    //此时的j为给val腾出的位置
    a[j] = val;
}
```

插入排序一般用双重循环来实现

初始时我们认为长度为1的数组a[1]是有序的（显然），然后将a[2]插入到合适的位置，使得a[1 ~ 2]有序，然后将a[3]插入，使得a[1 ~ 3]有序……直至a[1 ~ n]有序









# 归并排序

## 归并排序的思想

归并排序和快速排序类似，也是一种基于分治法的排序方法

原理是将一个数组分成两个子数组，将子数组向下递归的排序后（当数组中仅有一个元素值无需再排序了，直接返回），得到两个有序数组，然后进行O(n)的合并，最终合并成有序的原数组

快速排序拥有较好的时间复杂度O(nlogn)，但需要额外的空间用于合并数组。



## 归并排序的实现

```c++
void MergeSort(int a[], int l, int r)
{
    if(l == r)return;
    int mid = (l + r) / 2;//注意这里默认会向下取整
    MergeSort(a, l, mid);
    MergeSort(a, mid + 1, r);
    //排序完成后a[l, mid]和a[mid + 1, r]都是分别有序的
    //将a[l, r]两部分一个一个地放入到b[l, r]
    int pl = l, pr = mid + 1, pb = l;
    while(pl <= mid || pr <= r)
    {
        if(pl > mid)
        {
            //左半边已经放完
            b[pb ++] = a[pr ++];
        }
        else if(pr > r)
        {
            //右半边已经放完
            b[pb ++] = a[pl ++];
        }
        else
        {
            //两边都还有元素，取个小的放到b里
            if(a[pl] < a[pr])b[pb ++] = a[pl ++];
            else b[pb ++] = a[pr ++];
        }
    }
    //完成后复制回去
    for(int i = l;i <= r; ++ i)a[i] = b[i];
}
```

这是归并排序的递归主体MergeSort()，传入参数为要排序的数组和区间的左右端点 

递归出口：当区间大小为1时，直接返回即可

在确定了mid的位置之后，可以保证a[l] ~ a[mid]和a[mid + 1] ~ a[r]都是有序的，于是只需要扫一遍将两个有序数组合并即可

合并过程需要分类考虑一下，其中pl表示左半边的下标，pr表示右半边的下标，pb表示临时存放的数组的下标

合并完成后要将b复制回a









# 快速排序

## 快速排序的思想

快速排序是一种基于分治法的排序方法，原理是将一个数组分成两个子数组，其中一个子数组的所有元素都小于另一个子数组的元素，然后递归地对这两个子数组进行排序

快速排序的思想是通过不断地将数组分成两个子数组，递归地对子数组进行排序，最终得到一个有序的数组

这个过程通过选择合适的基准和分区操作来实现

快速排序拥有更好的时间复杂度O(nlogn)，且不需要额外空间



## 快速排序的实现（递归主体）

```c++
void QuickSort(int a[], int l, int r)
{
    if(l < r)
    {
        int mid = Partition(a, l, r);
        QuickSort(a, l, mid - 1);
        QuickSort(a, mid + 1, r);
    }
}
```

这是快速排序的递归主体QuickSort()，传入参数为要排序的数组和区间的左右端点

Partition函数会将数组a[l] ~ a[r]这个区间中某个基准数字放到正确的位置并将这个位置返回

在确定了mid的位置之后，可以保证a[l] ~ a[mid - 1]都 < a[mid] < a[mid + 1] ~ a[r]，于是只需要将左右两边分别向下递归地排序即可



## 快速排序 Partition 分区函数

```c++
int partition(int a[], int l, int r)
{
    //设a[r]为基准，这一次partition会将a[r]放到正确位置上
    int pivot = a[r];
    //设两个下标i，j分别从l，r开始往中间走
    int i = l, j = r;
    while(i < j)
    {
        while(i < j && a[i] <= pivot)i ++;
        //从上面循环出来后有i >= j 或 a[i] > pivot（说明找到了需要交换的位置）

        while(i < j && a[j] >= pivot)j --;
        //从上面循环出来后有i >= j 或 a[j] < pivot（说明找到了需要交换的位置）

        //如果i < j说明存在a[j] < pivot，否则就是a[r] <= pivot，a[i] >= pivot
        if(i < j)swap(a[i], a[j]);
        else swap(a[i], a[r]);
    }
    return i;
}
```

这是Partition函数（分区函数），用于将比pivot小的放到左边，大的放到右边，最后返回pivot所处的位置

这个函数是本节课程的重中之重



# 冒泡排序

## 冒泡排序的思想

冒泡排序的思想是每次将最大的一个运到最右边，然后将最右边这个确定下来，再来确定第二大的，再确定第三大的…… 

对于数组a[]，具体的来说，每次确定操作就是从左往右扫描，如果a[i] > a[i + 1]，我们就执行`swap(a[i],a[i+1])`将两项交换，然后再往右检查，这样可以找出最大的并将其丢到最右边

第一次确定操作是将a[1]~a[n]中最大的放到a[n]; 第二次确定操作是将a[1]~a[n-1]中最大的放到a[n-1]。 依此类推（类似地，如果你想先把最小的放到左边也是可以的），时间复杂度为O(n^2)

由于排序过程中，数字像冒泡泡一样从左往右换过去，故名冒泡排序



## 冒泡排序的实现

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3 + 9;
int a[N];
int main()
{
    int n;cin >> n;
    for(int i = 1;i <= n; ++ i)cin >> a[i];
    //i表示当前要确定的位置
    for(int i = n;i >= 1; -- i)
    {
        //j从左往右扫
        for(int j = 1;j <= i - 1; ++ j)
        {
            if(a[j] > a[j + 1])swap(a[j], a[j + 1]);
        }
    }
    //输出
    for(int i = 1;i <= n; ++ i)cout << a[i] << " \n"[i == n];
    return 0;
}
```

冒泡排序一般用双重循环来实现

在这里i表示每次操作的右边界，也是存放当前操作最大值的位置

虽然j的范围是到i-1，实际上j+1会到i，所以可以使得操作是正确的









# 桶排序

## 什么是桶排序

桶排序（Bucket sort）是一种**非比较**的排序算法

桶排序采用了一些分类和分治的思想，把元素的**值域分成若干段，每一段对应一个桶**

在排序的时候，首先把每一个元素放到其对应的桶中，再对每一个桶中的元素分别排序，再按顺序把每个桶中的元素依次取出，合并成最终答案



## 例1

<img src="D:\Skills\knowledge\assets\image-20261220205524318.png" alt="image-20261220205524318" style="zoom: 33%;" />

首先，将元素的值域分成若干个桶

注意到：
$$
a_i \le n \le 5 \times 10^5
$$
可以将每一个值都对应一个桶，一共 
$$
5 \times 10^5
$$
个桶

然后，将所有待排序的元素放入到对应的桶中 

例如，待排序元素：1, 5, 6, 2, 1, 9, 3, 6, 2, 4, 8, 7, 2

![image-20261220205806019](D:\Skills\knowledge\assets\image-20261220205806019.png)

然后对每个桶内的元素分别排序

在这个例子里，每个桶内的元素只有一个值，所以不用排序

最后依次将所有桶中的元素取出

如果**从大到小排序就从大桶开始取，反之从小桶开始取**

桶排序的步骤： 

① 将值域分成若干段，每段对应一个桶 

② 将待排序元素放入对应的桶中 

③ 将个桶内的元素进行排序 

④ 将桶中的元素依次取出

```c++
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 5e5 + 7;
int n;
int bucket[MAXN];    // 一个值对应一个桶
int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        int x;
        cin >> x;
        bucket[x]++;   // 由于每个桶中只有一个值，我们只需要记录桶中的元素个数
    }
    for (int i = 0; i <= n; i++) {
        for (int j = 1; j <= bucket[i]; j++) {   // 值为i的元素有bucket[i]个
            cout << i << " ";
        }
    }
    cout << endl;
}
```

我们发现，在桶排序的过程中，**元素之间没有发生任何比较，这就是所谓非比较排序**

在刚才的例题中，我们为每个值都对应着一个桶，排序的过程只有将所有元素放入桶中再取出，并没有其他操作。

时间复杂度为 O(n)



## 例2

<img src="D:\Skills\knowledge\assets\image-20261220205915277.png" alt="image-20261220205915277" style="zoom:33%;" />

与上一个例子不同的是，数据范围 
$$
0 \le a_i \le 1e9
$$
我们不能再为每个元素对应一个桶，需要将 1e9 **分为若干个区间，每个区间对应一个桶**

然后，将所有待排序的元素放入到对应的桶中 

例如，待排序元素： 1142, 5745, 2121, 3745, 1769, 2234, 4852, 5168, 2123, 4957, 2412, 4453

![image-20261220210027839](D:\Skills\knowledge\assets\image-20261220210027839.png)

对桶内元素进行排序

![image-20261220210452759](D:\Skills\knowledge\assets\image-20261220210452759.png)

将所有元素依次取出

![image-20261220210547135](D:\Skills\knowledge\assets\image-20261220210547135.png)

```c++
vector<int> bucket[MAXN];
int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        int x;
        cin >> x;
        bucket[x / 1000].push_back(x);
    }
    for (int i = 0; i < MAXN; i++) {
        // 对每个桶进行排序，方法随意
        // sort(bucket[i]);
    }
    for (int i = 0; i < MAXN; i++) {
        for (auto item : bucket[i]) {
            cout << item << " ";
        }
    }
    cout << endl;
}
```

在例2中的排序过程中，我们对每个桶内的元素进行排序，总时间复杂度为对每个桶排序的时间复杂度之和

桶排序的优势： 

① 对于数据量较大但**值域较小**的数据，如 
$$
n>10^7，a_i<10^6
$$
可以做到每个值对应一个桶，桶排序的时间复杂度为 O(n)，推荐使用桶排序

② 对于**值域较大**的数据，桶排序的时间复杂度与每个桶内排序的方法有关，优势不明显，对于这种数据一般不使用桶排序



## 例题

<img src="D:\Skills\knowledge\assets\image-20261220212328083.png" alt="image-20261220212328083" style="zoom: 50%;" />



### 思路

如果每一次成绩评出后，对当前成绩进行排序，再求分数线，总时间复杂度为 
$$
O(n^2\log_2n)
$$
考虑到数据值域的范围很小，可以使用桶排序，每次将新成绩放入桶中，枚举每个桶的大小计算分数线即可

总复杂度 O(600n)



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
int n, perc;
int bucket[607];    // 600种不同成绩对应600个桶
int main() {
    cin >> n >> perc;
    for (int i = 1; i <= n; i++) {
        int x, sum = 0;
        cin >> x;
        bucket[x]++;    // 将新成绩放入对应的桶中
        for (int j = 600; j >= 0; j--) {    // 从大到小枚举每一个桶
            sum += bucket[j];    // 统计当前成绩的人数
            if (sum >= max(1, perc * i / 100)) {
                cout << j << " ";
                break;    // 如果当前人数大于等于获奖比例，那么此时的分数线就为当前分数
            }
        }
    }
}
```









# 选择排序

## 选择排序的思想

选择排序的思想和冒泡排序类似，是每次找出最大的然后直接放到右边对应位置，然后将最右边这个确定下来（而不是一个一个地交换过去）再来确定第二大的，再确定第三大的……

对于数组a[]，具体的来说，每次确定操作（假设当前要确定的是i位置）就是从左往右扫描，计算出最大元素的下标max_id，最后执行一次swap(a[max_id],a[i])将两项交换即可

第一次确定操作是将a[1]~a[n]中最大的放到a[n]; 第二次确定操作是将a[1]~a[n-1]中最大的放到a[n-1]

依此类推（类似地，如果你想先把最小的放到左边也是可以的），时间复杂度为O(n^2)



## 选择排序的实现

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3 + 9;
int a[N];

int main()
{
    int n;cin >> n;
    for(int i = 1;i <= n; ++ i)cin >> a[i];

    //i表示当前要确定的位置
    for(int i = n;i >= 1; -- i)
    {
        int max_id = 1;//初始化为1
        //j从左往右扫求出max_id
        for(int j = 1;j <= i; ++ j)
        {
            if(a[j] > a[max_id])max_id = j;
        }
        swap(a[max_id], a[i]);
    }

    //输出
    for(int i = 1;i <= n; ++ i)cout << a[i] << " \n"[i == n];
    return 0;
}
```

选择排序一般用双重循环来实现

max_id表示最大元素的下标

这里要注意的细节是j的范围是[1, i]，而在冒泡排序中j的范围是[1, i − 1]









# 回溯

## 回溯法简介

回溯法一般使用 DFS（深度优先搜索）实现，DFS 是一种遍历或搜索图、树或图像等数据结构的算法，当然这个图、树未必要存储下来（隐式处理就是回溯法），常见的是**通过某种关系构造出的搜索树**，搜索树一般是**排列型搜索树**（总节点个数一般为 n! 级别）和**子集型搜索树**（总节点个数一般为 2^n 级别）

排列型就是**每次枚举选哪个**，子集型就是对于每一个元素**选或不选**（结果与顺序无关）

DFS 从起始节点开始，沿着一条路径**尽可能深入地搜索（一条路走到黑）**，直到无法继续为止，然后回溯到前一个节点，继续探索其他路径，直到遍历完整个图或树。 DFS 使用栈或递归来管理节点的遍历顺序，一般使用**递归**。

很多时候 DFS 和回溯法不必过度区分



## 排列树图解

<img src="D:\Skills\knowledge\assets\image-20261221171912288.png" alt="image-20261221171912288" style="zoom:67%;" />



## 子集树图解

<img src="D:\Skills\knowledge\assets\image-20261221172004831.png" alt="image-20261221172004831" style="zoom:67%;" />



## 回溯法模板

```c++
// 求 1 ~ n 的全排列
int a[N];
bool vis[N];
void dfs(int dep)
{
    if (dep == n + 1)
    {
        for (int i = 1; i <= n; ++ i)
            cout << a[i] << ' ';
        cout << '\n';
        return;
    }
    for (int i = 1; i <= n; ++ i)
    {
        // 排除不合法的路径
        if (vis[i]) continue;
        // 修改状态
        vis[i] = true;
        a[dep] = i;
        // 下一层
        dfs(dep + 1);
        // 恢复现场
        vis[i] = false;
        // a[dep] = 0 可以省略
    }
}
```

这是一个排列型搜索树，实际上的回溯法比较灵活，需要根据题意要求来具体分析

vis [i] 表示数字 i 是否使用过，也经常被用于表示某个元素是否使用过

a [] 存放结果，当 dep 深度 = n + 1 时说明 n 层都已经算完了，直接输出结果

子集型搜索树模板结构类似，就是在往下走的时候只有两条边，表示 “选或不选当前这个元素”



## lanqiaoOJ 1508 N皇后问题

<img src="D:\Skills\knowledge\assets\image-20261221170521060.png" alt="image-20261221170521060" style="zoom:55%;" /><img src="D:\Skills\knowledge\assets\image-20261221170552641.png" alt="image-20261221170521060" style="zoom:60%;" />



### 思路

递归每一行，递归的出口就是到 `n + 1` 行，这时候说明找到了一个放置的方案，`ans++` 

对于每一行，遍历每一列，如果放的位置不冲突，就放在这里，并标记**这一列、这一主对角线、副对角线都处于被占用的状态**

放完就递归下一行

递归结束后进行回溯，

撤回标记**这一列、这一主对角线、副对角线都处于被占用的状态**



### 如何判断被占用？

对于多个 i 行 j 列的元素

如果 j - i 的值相同，说明它们在同一主对角线

如果 j + i 的值相同，说明它们在同一副对角线

如果 j 的值相同，说明它们在同一列

<img src="D:\Skills\knowledge\assets\image-20261221172040180.png" alt="image-20261221172040180" style="zoom: 15%;" />

根据这些，我们可以用3个数组分别存储**列、主对角线、副对角线的占用状态**



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

int n, ans;

const int N = 17;
bool col[N]; // 列是否被占用
bool diag1[N * 2]; // 主对角线是否被占用
bool diag2[N * 2]; // 副对角线是否被占用

void dfs(int dep) {
  if (dep == n + 1) {
    ans++;
    return;
  }

  // 在第dep行选择一列进行放置
  for (int j = 1; j <= n; j++) {
    int d1 = j - dep + N;
    int d2 = j + dep;
    // 判断列、主对角线、副对角线是否被占用
    if (!col[j] && !diag1[d1] && !diag2[d2]) {
      col[j] = true;
      diag1[d1] = true;
      diag2[d2] = true;
      // 继续找下一行放置
      dfs(dep + 1);
      // 回溯
      col[j] = false;
      diag1[d1] = false;
      diag2[d2] = false;
    }
  }
}

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  dfs(1);
  cout << ans;
  return 0;
}
```



### 注意点

1. `int d1 = j - dep + N;` 这里 + N 是为了避免出现负数的情况





## lanqiaoOJ 182 小朋友崇拜链

<img src="D:\Skills\knowledge\assets\image-20261223205549409.png" alt="image-20261223205549409" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261223205615617.png" alt="image-20261223205549409" style="zoom:60%;" />



### 在「基环树森林」里找最大环

### 一、图的模型

每个小朋友 `i` 崇拜 `a[i]`，画一条边 `i → a[i]`（**每个点出度恰好 1**）。

- 入度可多可少（多人崇拜同一人）；
- 每个点出度为 1 的图，叫**基环树森林**：每棵连通分量里有且仅有一个**环**，环上挂着一些树。

**题目要的"圈"**：`i1 → i2 → ... → ik → i1`，即**图中的环**。求**最大环的长度**。

样例 `a = [3,4,2,5,3,8,4,6,9]`（1-based：`a[1]=3, a[2]=4, a[3]=2, a[4]=5, a[5]=3, a[6]=8, a[7]=4, a[8]=6, a[9]=9`）。

- `2→4→5→3→2`：长度 4 的环 ✔（题目说的最大圈 `[2,4,5,3]`）
- `6→8→6`：长度 2 的环
- `9→9`：长度 1（自环）
- `1→3`（汇入 4 环），`7→4`（汇入 4 环）

**最大环长 = 4** ✔

---

### 二、算法：DFS 找环，`dfn` 记录访问时间

![image-20261223210435514](D:\Skills\knowledge\assets\image-20261223210435514.png)

`dfn[x]` = 节点 `x` 第一次被访问的**时间戳**（`idx` 自增）。

**核心**：从某点出发沿 `a[x]` 一直走，每个点出度 1，所以路径**要么走到已访问的点（撞上环/已处理部分），要么无路可走**。

- 如果走到了**本次 DFS 内部的点**（`dfn[a[x]] >= mindfn`），说明**撞上了一个环**，环长 = `dfn[x] - dfn[a[x]] + 1`（从 `a[x]` 到 `x` 的距离 + 1）。
- 如果走到了**之前某次 DFS 的旧点**（`dfn[a[x]] < mindfn`），说明不是新环，`return 0`。

---

### 三、完整代码&逐行拆解

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 7;
int a[N], dfn[N], n, idx, mindfn;

int dfs(int x) {
  dfn[x] = ++idx;  // 打上标记

  // x所崇拜的a[x]是否被打上标记
  if (dfn[a[x]]) {
    // 打上了，看是新的环还是旧的环
    if (dfn[a[x]] >= mindfn) {
      // 新的环
      return dfn[x] - dfn[a[x]] + 1;
    }
    // 旧的环
    return 0;
  }

  // 没打上，继续沿崇拜链打标记
  return dfs(a[x]);
}

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> a[i];

  int ans = 0;
  for (int i = 1; i <= n; i++) {
    // 从没打上标记的开始
    if (!dfn[i]) {
      // 更新最小时间戳，避免走到之前的环里面去
      mindfn = idx + 1;
      ans = max(ans, dfs(i));
    }
  }
  cout << ans;
  return 0;
}
```

拆解：

```cpp
int dfn[N], idx, mindfn;

int dfs(int x) {
    dfn[x] = ++idx;                    // 给 x 打时间戳（本次 DFS 内）
    if (dfn[a[x]]) {                   // a[x] 已被访问过
        if (dfn[a[x]] >= mindfn)       // 是"本次 DFS"访问的 → 在同一个环/路径上
            return dfn[x] - dfn[a[x]] + 1;   // 环长 = 时间戳差 + 1
        return 0;                      // 是旧 DFS 的点 → 不构成新环
    }
    return dfs(a[x]);                  // 继续沿崇拜链走
}
```

### `mindfn` 是什么？

`mindfn = idx + 1`，在每次**开始新 DFS** 前设置。它标记"**本次 DFS 的时间戳下界**"：

- `dfn[a[x]] >= mindfn`：`a[x]` 是**本次 DFS 期间**访问的（时间戳 ≥ 本次起点），说明在当前路径上 → **成环**；
- `dfn[a[x]] < mindfn`：`a[x]` 是**更早的 DFS** 访问的（时间戳 < 本次起点），说明**不是新环**，而是走进了别人处理过的区域 → 返回 0。

**这就是区分"新环"和"撞旧点"的关键。**

---

### 四、样例走一遍（简化）

`a[1..9] = [3,4,2,5,3,8,4,6,9]`。

**`i=1`**：`dfn[1]=0`，进入 DFS。`mindfn = 1`。

- `dfs(1)`：`dfn[1]=1`；`a[1]=3`，`dfn[3]=0` → `dfs(3)`；
- `dfs(3)`：`dfn[3]=2`；`a[3]=2`，`dfn[2]=0` → `dfs(2)`；
- `dfs(2)`：`dfn[2]=3`；`a[2]=4`，`dfn[4]=0` → `dfs(4)`；
- `dfs(4)`：`dfn[4]=4`；`a[4]=5`，`dfn[5]=0` → `dfs(5)`；
- `dfs(5)`：`dfn[5]=5`；`a[5]=3`，`dfn[3]=2` **已访问**；`dfn[3]=2 >= mindfn=1` ✔ → **环长 = dfn[5]-dfn[3]+1 = 5-2+1 = 4** ✔

**`i=6`**：`dfn[6]=0`，`mindfn=6`（idx 已是 5，+1=6）。

- `dfs(6)`：`dfn[6]=6`；`a[6]=8`，`dfn[8]=0` → `dfs(8)`；
- `dfs(8)`：`dfn[8]=7`；`a[8]=6`，`dfn[6]=6` 已访问；`6 >= mindfn=6` ✔ → **环长 = dfn[8]-dfn[6]+1 = 7-6+1 = 2** ✔

**`i=9`**：`mindfn=8`。`dfs(9)`：`dfn[9]=8`；`a[9]=9`，`dfn[9]=8` 已访问；`8 >= mindfn=8` ✔ → **环长 = 8-8+1 = 1** ✔

**`i=7`**：`dfn[7]=0`，`mindfn=9`。`dfs(7)`：`dfn[7]=9`；`a[7]=4`，`dfn[4]=4` 已访问；`4 >= mindfn=9`? **不满足** → `return 0`（走进旧 DFS 区域，不是新环）✔

`ans = max(4, 2, 1, 0) = 4` ✔

---

### 五、为什么 `dfn[a[x]] >= mindfn` 就一定是"本次 DFS 的环"？

因为 `mindfn` 是本次 DFS 开始时的时间戳下界，本次 DFS 内所有新打的戳都 `≥ mindfn`。而 `a[x]` 若 `≥ mindfn`，说明它**是本次 DFS 访问的**，即当前路径上（或当前 DFS 已走过的点）。

由于每个点出度 1，沿链走**只会是一条简单路径直到撞上已访问点**。撞上的点若在**当前路径**上，就成环，环长 = 时间戳差 + 1。

> 严格说：`dfn[a[x]] >= mindfn` 保证 `a[x]` 在本次 DFS 的访问范围内，而本次 DFS 沿一条链走（无分支），所以 `a[x]` 必在当前链上 → 成环。✔

---

### 六、注意点

1. **`n < 10^5`，递归深度可能到 `10^5`** → **可能栈溢出**！老师用递归 `dfs`，最坏链长 `10^5`，C++ 默认栈可能不够。**稳妥写法是改迭代**（用栈模拟），或开大栈。这是老师代码的隐患（数据不强可能没卡）。
2. **`idx` 全局自增**，跨 DFS 不复位，`mindfn = idx + 1` 保证本次 DFS 的戳都 `≥ mindfn`。
3. **`ans` 取所有 DFS 返回的最大值**，`dfs` 返回 0 表示"没找到新环"，不影响 max。
4. **自环 `a[i]=i`**：`dfn[i]` 打戳后 `a[i]=i` 已访问，`dfn[i] >= mindfn` ✔，环长 `dfn[i]-dfn[i]+1 = 1` ✔。
5. **每个点只访问一次**（`dfn[i]` 非 0 就跳过），总 `O(n)`。

---

### 七、一句话

> 每个点出度 1 → 图是基环树森林，题目要**最大环**。`dfs` 沿 `a[x]` 走并打时间戳 `dfn`；撞到**本次 DFS 内**的点（`dfn[a[x]] >= mindfn`）即成环，环长 = `dfn[x] - dfn[a[x]] + 1`；撞到**旧 DFS 点**（`< mindfn`）返回 0。`mindfn = idx+1` 用来区分"新环"和"旧点"。总 `O(n)`。**注意递归深度可能 `10^5`，有栈溢出风险，实战建议改迭代。**





## lanqiaoOJ 178 全球变暖

<img src="D:\Skills\knowledge\assets\image-20261223221015804.png" alt="image-20261223221015804" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261223221103177.png" alt="image-20261223221015804" style="zoom:60%;" />



### 思路

先用dfs给不同的岛屿**染上不同的颜色**，然后计算最后**剩下的岛屿的颜色有多少种**，总岛屿数（即颜色数）减去剩余颜色数，就是淹没的岛屿的个数



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e3 + 7;
char mp[N][N];
int n, scc, col[N][N];
bool vis[N * N];  // 判断某种颜色是否还存在

int dx[] = {0, 0, 1, -1};
int dy[] = {1, -1, 0, 0};

// 给一个连通的岛屿刷色
void dfs(int x, int y) {
  
  col[x][y] = scc;
  // 上下左右偏移
  for (int i = 0; i < 4; i++) {
    int nx = x + dx[i], ny = y + dy[i];
    if (col[nx][ny] || mp[nx][ny] == '.') continue;

    dfs(nx, ny);
  }
}

int main()
{
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> mp[i] + 1;

  // 用dfs给每个岛屿添加颜色
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= n; j++) {
      if (col[i][j] || mp[i][j] == '.') continue;

      scc++;
      dfs(i, j);
    }
  }

  // 淹没岛屿并计算剩余的岛屿个数
  int ans = 0;
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= n; j++) {
      if (mp[i][j] == '.') continue;

      bool tag = true;
      // 上下左右偏移
      for (int k = 0; k < 4; k++) {
        int nx = i + dx[k];
        int ny = j + dy[k];
        if (mp[nx][ny] == '.') tag = false;
      }

      if (tag) {
        // 标记颜色为col[i][j]的岛屿存在
        if (!vis[col[i][j]]) ans++;
        vis[col[i][j]] = true;
      }
    }
  }

  cout << scc - ans << '\n';
  return 0;
}
```



### 注意点

1. dfs里面 `if (col[nx][ny] || mp[nx][ny] == '.') continue;` 中 `col[nx][ny]` 是为了避免在染过色了的陆地块之间反复横跳，陷入死循环
2. 使用dx和dy数组可以很方便地对上下左右进行遍历，是一个不错的技巧
3. `int k = 0; k < 4; k++` ，在双重循环里面，注意循环变量不要重复，已经在i，j循环里面就不要再用i，j作为循环变量









# 剪枝

## 介绍

所谓剪枝，其实就是将搜索过程当中一些**不必要的部分**直接剔除掉，因为搜索过程构成了一棵树，剔除不必要的部分，就像是在树上将树枝剪掉，故名**剪枝**

剪枝是回溯法的一种重要优化手段，方法往往先写一个暴力搜索，然后找到**某些特殊的数学关系，或者逻辑关系**，通过它们的约束**让搜索树尽可能浅而小**，从而达到降低时间复杂度的目的

一般来说，剪枝的复杂度难以计算



## lanqiaoOJ 2942 数字王国之军训排队

<img src="D:\Skills\knowledge\assets\image-20261224113342211.png" alt="image-20261224113342211" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261224113407907.png" alt="image-20261224113342211" style="zoom:60%;" />



### 思路

因为n比较小，所以我们可以**从小到大枚举“最少队伍的数量”**，然后再判断在这个队伍数量的情况下，是否可以成功分组

这个判断合法性的函数就用搜索来实现，具体地来说，**就是确定总队伍数量，然后对于每一个人，枚举他所属的队伍**，用**回溯法**解决

剪枝策略是，当某个人进入队伍时直接检查是否存在倍系，如果存在就直接跳过



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 17;
int n, a[N];
vector<int> v[N];  // 每一队的人

// dfs判断cnt个队伍是否可以成功分队
bool dfs(int cnt, int dep) {
  // 递归出口
  if (dep == n + 1) {
    return true;
  }

  // 第dep个数尝试放在每一队
  for (int i = 1; i <= cnt; i++) {
    // 剪枝：先判断可不可以放进去
    int tag = true;
    for (const auto &j : v[i]) {
      if (a[dep] % j == 0) {
        tag = false;
        break;
      }
    }
    if (!tag) continue;

    // 放入该队伍
    v[i].push_back(a[dep]);
    // 继续放下一个数
    if (dfs(cnt, dep + 1)) return true;
    // 恢复现场
    v[i].pop_back();
  }

  return false;
}


int main()
{
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> a[i];

  sort(a + 1, a + n + 1);

  // 从小到大遍历队伍数
  for (int i = 1; i <= n; i++) {
    if (dfs(i, 1)) {
      cout << i << '\n';
      break;
    }
  }
  return 0;
}
```



### 注意点

这里对 `a[N]` 进行排序，是为了让后面的数比前面的数大，从而剪枝的时候用要加入队伍的数（较大）模上已经加入队伍的数（较小）即可





## lanqiaoOJ 3008 特殊的三角形

<img src="D:\Skills\knowledge\assets\image-20261225154854096.png" alt="image-20261225154854096" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261225154919905.png" alt="image-20261225154854096" style="zoom:60%;" />

###  思路

不妨规定我们构造出的 **3 元组是递增的**，那么在搜索过程中我们就可以通过**计算得到当前这个位置的上限（剪枝的关键）**

dfs 过程中记录乘积，因为乘得越多数字越大，**当乘积 mul>1e6 时直接返回**（乘积很容易就超过 1e5，数字较大时层数就两三层）

同时还能记录一下 n-1 条边的长度和 sum，**最后一条边必须小于 sum**

最后用前缀和快速进行区间查询



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 7;
int cnt[N], prefix[N];

void dfs(int dep, int st, int sum, int mul) {
  // 剪枝
  if (mul > 1e6) return;
  int up = pow(1e6 / mul, 1.0 / (4 - dep)) + 3;

  if (dep == 4) {
    // 递归出口：找到一个三边乘积为mul的三角形
    cnt[mul]++;
    return;
  }

  // 找下一条边
  for (int i = st + 1; i < (dep == 3 ? sum : up); i++) {
    dfs(dep + 1, i, sum + i, mul * i);
  }


}

int main()
{
  
  dfs(1, 0, 0, 1);
  
  // 前缀和
  for (int i = 1; i <= 1e6; i++) prefix[i] = prefix[i - 1] + cnt[i];

  int t; cin >> t;
  while (t--) {
    int l, r; cin >> l >> r;
    cout << prefix[r] - prefix[l - 1] << '\n';
  }
  return 0;
}
```



### 代码剖析

这段代码的核心思路是**预处理所有合法三角形 + 前缀和回答区间查询**。下面逐步讲解。

---

### 一、整体框架

```
dfs 枚举所有三边互不相等、乘积 ≤ 1e6 的合法三角形
        ↓
cnt[mul]++  记录每个乘积值出现的三角形个数
        ↓
prefix[i] = prefix[i-1] + cnt[i]  前缀和
        ↓
每个询问 [l, r] 输出 prefix[r] - prefix[l-1]
```

因为 `t ≤ 1e5`，`r ≤ 1e6`，如果每次询问都重新枚举三角形会超时，所以采用**离线预处理**：先把所有可能的三角形枚举出来，统计到 `cnt` 数组里，再用前缀和 O(1) 回答每个询问。

---

### 二、DFS 枚举三角形

#### 1. 递归参数的含义

```cpp
void dfs(int dep, int st, int sum, int mul)
```

| 参数  | 含义                                                         |
| ----- | ------------------------------------------------------------ |
| `dep` | 当前正在选第几条边（从 1 开始，选到 4 时结束，即选完 3 条边） |
| `st`  | 上一条选定的边长，下一条边必须 **严格大于** 它（保证三边互不相等且递增枚举，避免重复） |
| `sum` | 已选边的和（用于三角形不等式剪枝）                           |
| `mul` | 已选边的乘积（用于乘积上界剪枝）                             |

#### 2. 为什么从 `st + 1` 开始枚举

```cpp
for (int i = st + 1; i < ...; i++)
```

- 强制 `a < b < c`，这样每个三角形只被枚举一次（比如 `(2,4,5)` 只会以 `2→4→5` 的顺序出现，不会出现 `4→2→5` 等排列）。
- 同时自然保证了**三边互不相等**。

#### 3. 递归出口

```cpp
if (dep == 4) {
    cnt[mul]++;
    return;
}
```

`dep` 从 1 开始，选完第 3 条边后调用 `dfs(4, ...)`，此时三条边都已确定，`mul` 就是三边乘积，`cnt[mul]++` 记录。

#### 4. 乘积上界剪枝

```cpp
if (mul > 1e6) return;
```

题目询问的 `r ≤ 1e6`，所以乘积超过 `1e6` 的三角形永远不会被查询到，直接剪掉。

#### 5. 枚举上界 `up` 的计算

```cpp
int up = pow(1e6 / mul, 1.0 / (4 - dep)) + 3;
```

这是本题最精妙的地方。含义是：

- 当前已经选了 `dep - 1` 条边，乘积为 `mul`。
- 还要选 `4 - dep` 条边（因为总共选 3 条边，`dep` 从 1 开始，选到 `dep == 4` 结束）。
- 为了让最终乘积不超过 `1e6`，剩余每条边的平均值不能超过  
  $$
  \sqrt[4-dep]{\frac{10^6}{mul}}
  $$
  
- 因为边是递增的，当前这条边 `i` 不可能超过这个平均值太多（否则后面更大的边会让乘积爆炸），所以用这个值作为枚举上界。
- `+3` 是留一点余量，防止浮点误差漏掉边界情况。

举例：`dep = 1, mul = 1`，`up = pow(1e6, 1/3) + 3 ≈ 100 + 3 = 103`。第一条边最多枚举到 102 左右，因为如果 `a ≥ 103`，那么 `b > a ≥ 103, c > b`，乘积至少 `103 × 104 × 105 > 1e6`。

#### 6. 三角形不等式剪枝

```cpp
i < (dep == 3 ? sum : up)
```

- 当 `dep == 3` 时，正在选**第三条边**（最后一条边）。
- 三角形不等式要求：**两条短边之和 > 最长边**，即 `a + b > c`。
- 此时 `sum = a + b`，所以第三条边 `c` 必须满足 `c < sum`，循环上界用 `sum` 而不是 `up`。
- 注意：因为枚举顺序是 `a < b < c`，`c` 自动是最长边，所以只需检查 `a + b > c` 这一个不等式即可（另外两个 `a + c > b`、`b + c > a` 在 `a < b < c` 下自动成立）。

#### 7. 递归调用

```cpp
dfs(dep + 1, i, sum + i, mul * i);
```

选定了边 `i`，进入下一层：`dep+1`，下一条边从 `i+1` 开始（`st = i`），和加上 `i`，乘积乘以 `i`。

---

### 三、为什么这样枚举不会遗漏也不会重复

- **不遗漏**：任何合法三角形 `a < b < c`，都会在 `dep=1` 选 `a`、`dep=2` 选 `b`、`dep=3` 选 `c` 时被枚举到（只要 `a` 不超过第一层的 `up`，而 `up` 的推导保证了合法三角形一定满足这个上界）。
- **不重复**：强制递增枚举 `a < b < c`，每个三角形只有一种排列被枚举。
- **剪枝正确**：乘积上界剪枝和三角形不等式剪枝都只剪掉**不可能合法**或**不可能被查询到**的分支。

---

### 总结

这段代码的解题思路可以概括为：

1. **有序枚举**：用 DFS 按 `a < b < c` 递增枚举，保证不重不漏且三边互不相等。
2. **双重剪枝**：乘积上界剪枝（`mul > 1e6` 和 `up` 计算）+ 三角形不等式剪枝（第三条边 `< sum`）。
3. **桶计数 + 前缀和**：把每个乘积值的三角形个数存入 `cnt`，做前缀和后 O(1) 回答区间查询。





## lanqiaoOJ 3075 特殊的多边形

<img src="D:\Skills\knowledge\assets\image-20261225161333218.png" alt="image-20261225161333218" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261225161405177.png" alt="image-20261225161333218" style="zoom:60%;" />



### 思路

同前面一题，从三角形推广到多边形，记住多边形边长的结论即可



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 7;
int t, n, cnt[N], prefix[N];

void dfs(int dep, int st, int sum, int mul) {
  // 剪枝
  if (mul > 1e5) return;
  int up = pow(1e5 / mul, 1.0 / (n + 1 - dep)) + 3;

  // 递归出口
  if (dep == n + 1) {
    cnt[mul]++;
    return;
  }

  // 选下一条边
  for (int i = st + 1; i < (dep == n ? sum : up); i++) {
    dfs(dep + 1, i, sum + i, mul * i);
  }
}

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> t >> n;

  dfs(1, 0, 0, 1);

  // 前缀和
  for (int i = 1; i <= 1e5; i++) prefix[i] = prefix[i - 1] + cnt[i];

  while (t--) {
    int l, r; cin >> l >> r;
    cout << prefix[r] - prefix[l - 1] << '\n';
  }
  return 0;
}
```



### n 边形的合法条件

n 条边能构成（非退化）n 边形的充要条件是：

> **最长边 < 其余所有边之和**

即若边按递增排列
$$
a1<a2<⋯<an
$$
则
$$
a_n < \sum_{i=1}^{n-1} a_i
$$
这是三角形不等式 
$$
c<a+b
$$
的直接推广

注意只需要检查**最长边**这一个不等式，其余不等式自动成立（因为最长边最大，它被剩下边之和超过，其他边更不会被超过）









# 记忆化

## 所谓记忆化

就是将搜索过程中会**重复计算且结果相同的部分**保存下来，作为一个**状态**，下次访问到这个状态时直接将这个子搜索的结果返回，而不需要再重新算一遍

通常会使用数组或 map 来进行记忆化，**下标一般和 dfs 的参数表对应**

注意使用记忆化需要**保证重复计算的结果是相同的**，否则可能产生**数据失真**



## 斐波那契数列

例题：设 F [1] = 1，F [2] = 1，F [n] = F [n - 1] + F [n - 2]，求 F [n]，结果对 1e9 + 7 取模。 1 <= n <= 10000 

样例输入： 5000 样例输出： 976496506

如果直接采用递归来做，时间复杂度将接近 O (2ⁿ)

但是我们会发现有大部分的重复计算，比如 F [n - 2] 在求 F [n] 的时候算过，在求 F [n - 1] 的时候又被算了一次，而 F [1] 计算次数更多了，但它们在重复的时候的结果是相同的，所以可以采用记忆化（也叫带备忘录的搜索）

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const ll p = 1e9 + 7;
const int inf = 1e9, N = 1e5 + 3;

ll dp[N];

ll f(int n)
{
    if(n <= 2)return 1;
    if(dp[n] != -1)return dp[n];
    return dp[n] = (f(n - 1) + f(n - 2)) % p;
}

int main()
{
    memset(dp, -1, sizeof dp);
    int n;cin >> n;
    cout << f(n) << '\n';
    return 0;
}
```



## lanqiaoOJ 3820 混境之地5

<img src="D:\Skills\knowledge\assets\image-20261226170434583.png" alt="image-20261226170434583" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261226170511616.png" alt="image-20261226170434583" style="zoom:60%;" />



### 思路

用dfs去从起点去上下左右探索，`dfs(x, y, used) ` 返回bool值，标识从 `(x, y)  ` 出发并且以used的背包使用状态能不能抵达

这里 `dfs函数` 参数列表里面还包含 used 是因为用喷气背包和不用是两个状态

从一个点出发，可能不用背包就不能抵达，如 `dfs(x, y, 0) = true` 而 `dfs(x, y, 1) = false` 的情况

所以记忆化数组也包含这个第三维元素



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1007;
int n, m, k, A, B, C, D, mp[N][N];
int dp[N][N][2]; // 记录该状态是否能到达终点

int dx[] = { 0, 0, 1, -1 };
int dy[] = { 1, -1, 0, 0 };

// 返回值表示能否到达终点(fx, fy)，used表示当前是否使用过喷气背包
bool dfs(int x, int y, int used) {

  // 递归出口
  if (x == C && y == D) {
    return true;
  }
  // 记忆化存储
  if (dp[x][y][used] != -1) return dp[x][y][used];

  // 尝试四个方向
  for (int i = 0; i < 4; i++) {
    int nx = x + dx[i], ny = y + dy[i];
    // 考虑边界
    if (nx < 1 || ny < 1 || nx > n || ny > m) continue;

    // 是否用过背包
    if (!used) {
      // 不用
      if (mp[x][y] > mp[nx][ny] && dfs(nx, ny, 0)) return dp[x][y][used] = true; 
      // 用
      if (mp[x][y] + k > mp[nx][ny] && dfs(nx, ny, 1)) return dp[x][y][used] = true;
    } else {
      // 用过了
      if (mp[x][y] > mp[nx][ny] && dfs(nx, ny, 1)) return dp[x][y][used] = true; 
    }
  }

  return dp[x][y][used] = false;
}

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> k >> A >> B >> C >> D;

  // 初始化
  memset(dp, -1, sizeof(dp));

  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
      cin >> mp[i][j];
    }
  }

  cout << (dfs(A, B, 0) ? "Yes" : "No") << '\n';
  return 0;
}
```



### 代码剖析

### 一、题目抽象

**状态**：`(x, y, used)`  
- `x, y`：当前位置  
- `used ∈ {0, 1}`：是否已使用过喷气背包  

**转移**：从 `(x, y, used)` 出发，向四个方向走一格 `(nx, ny)`：
- 若 `used == 0`：
  - 不用背包：`h[x][y] > h[nx][ny]` → 转移到 `(nx, ny, 0)`
  - 用背包：`h[x][y] + k > h[nx][ny]` → 转移到 `(nx, ny, 1)`
- 若 `used == 1`：
  - 只能普通走：`h[x][y] > h[nx][ny]` → 转移到 `(nx, ny, 1)`

**目标**：问 `(sx, sy, 0)` 能否到达 `(fx, fy)`。

这是一个**有向无环图上的可达性问题**（高度严格递减保证无环，背包使用后高度不变但 `used` 从 0 变 1，整体状态图无环）。直接 DFS 会重复搜索大量子问题，需要记忆化。

---

### 二、记忆化搜索的本质

> **记忆化搜索 = 递归 + 备忘录**  
> 把"递归函数的返回值"按状态存起来，下次遇到同一状态直接查表，不再重复计算。

它和动态规划的关系：

|      | 记忆化搜索（top-down DP）        | 递推 DP（bottom-up）         |
| ---- | -------------------------------- | ---------------------------- |
| 方向 | 从大问题递归到子问题             | 从子问题递推到的大问题       |
| 顺序 | 按递归调用顺序，自动确定         | 需要手动确定枚举顺序         |
| 存储 | 备忘录数组                       | dp 数组                      |
| 优点 | 只算用到的状态，代码贴近递归思路 | 无递归开销，便于滚动数组优化 |
| 缺点 | 递归栈开销，可能爆栈             | 需要想清楚状态转移顺序       |

**记忆化搜索适合**：状态转移天然递归、状态数不大、部分状态用不到的场景。

---

### 三、老师代码逐行解剖

```cpp
int dp[N][N][2];
```
**备忘录**：三维数组，`dp[x][y][t]` 存"从 `(x, y)` 出发、背包使用状态为 `t` 时，能否到达终点"。

为什么是 `int` 而不是 `bool`？因为需要**三态**：
- `-1`：未计算
- `0`：计算过，不能到达
- `1`：计算过，能到达

`bool` 只有两态，无法区分"未计算"和"计算过且为 false"，这是记忆化搜索最常见的坑。

```cpp
memset(dp, -1, sizeof dp);
```
**初始化**：把所有状态标为"未计算"。`memset` 按字节填充，`-1` 的补码是全 `1`，所以每个 `int` 都变成 `-1`。**这一步不能省**，否则默认 0 会被误认为"已计算且为 false"。

```cpp
bool dfs(int x, int y, int t)
```
**返回值语义**：`true` = 从 `(x, y, t)` 能到达终点，`false` = 不能。  
**关键设计**：返回值就是"子问题的答案"，这样才能被记忆化。如果像最初版本那样用全局 `ans` 且返回 `void`，就无法记忆"这个状态走不通"。

```cpp
if (x == fx && y == fy) return true;
```
**递归出口（成功）**：到达终点直接返回 `true`。注意这里**不查备忘录**——终点是显然的成功状态，不需要记忆，也避免终点状态被 `-1` 干扰。

```cpp
if (dp[x][y][t] != -1) return dp[x][y][t];
```
**查备忘录**：如果这个状态算过，直接返回答案。这是记忆化的核心——**避免重复计算**。

```cpp
for (int i = 0; i < 4; ++i) {
    int nx = x + dx[i], ny = y + dy[i];
    if (!inmp(nx, ny)) continue;
```
**枚举转移**：四个方向，越界跳过。`inmp` 封装边界判断，比手写 `nx < 1 || nx > n || ...` 更清晰不易错。

```cpp
    if (!t) {
        if (h[x][y] > h[nx][ny] && dfs(nx, ny, 0)) return dp[x][y][t] = true;
        if (h[x][y] + k > h[nx][ny] && dfs(nx, ny, 1)) return dp[x][y][t] = true;
    } else {
        if (h[x][y] > h[nx][ny] && dfs(nx, ny, 1)) return dp[x][y][t] = true;
    }
}
```
**状态转移**：
- `!t`（没用过背包）：两种选择——不用（保持 `t=0`）或用（`t` 变 `1`），都试一遍。
- `t`（用过了）：只能普通走，`t` 保持 `1`。

**短路技巧**：`&&` 左边是条件，右边是递归。条件满足才递归，递归返回 `true` 就立刻 `return dp[x][y][t] = true`，**一旦找到一条成功路径就停止搜索**，不用把四个方向全试完。这是"可达性"问题的常见优化。

```cpp
return dp[x][y][t] = false;
```
**递归出口（失败）**：四个方向都走不通，说明该状态不能到达终点，**存入备忘录**再返回 `false`。这一步和"查备忘录"配对，保证每个状态只算一次。

---

### 四、记忆化搜索的通用模板

```cpp
int dp[状态维度...];  // 三态：-1 未算, 0/1 答案

返回类型 dfs(状态参数) {
    // 1. 递归出口（边界/终止条件）
    if (终止条件) return 基础答案;

    // 2. 查备忘录
    if (dp[状态] != -1) return dp[状态];

    // 3. 枚举所有转移，合并子问题答案
    返回类型 res = 初始值;
    for (每个转移) {
        if (转移合法) res = 合并(res, dfs(新状态));
    }

    // 4. 存备忘录并返回
    return dp[状态] = res;
}
```

**四个关键点**：
1. **状态要能唯一确定子问题**（本题是 `(x, y, used)`）。
2. **备忘录要能区分"未计算"和"已计算"**（用 `-1` 或额外 `vis` 数组）。
3. **函数返回值就是子问题答案**，不要依赖全局变量。
4. **初始化备忘录为"未计算"**（`memset(dp, -1, ...)`）。

---

### 五、常见坑（从你的调试过程总结）

| 坑                         | 现象                           | 修正                         |
| -------------------------- | ------------------------------ | ---------------------------- |
| `bool dp` 判 `!= -1`       | 恒真，直接返回默认 false       | 改用 `int`                   |
| 忘记 `memset(dp, -1)`      | 默认 0 被当成"已算且 false"    | 加初始化                     |
| 用全局 `ans` 且返回 `void` | 无法记忆"走不通"的状态         | 改为返回 `bool`              |
| 背包分支写 `k > h[nx][ny]` | 应为 `h[x][y] + k > h[nx][ny]` | 用局部变量 `h = h[x][y] + k` |
| 背包分支漏边界检查         | 越界访问垃圾值                 | 加边界判断                   |
| 修改 `h[x][y] += k`        | 污染原地图，影响其他路径       | 用局部变量，不改原数组       |

---

### 六、记忆化 vs 普通 DFS 的本质区别

|          | 普通 DFS                   | 记忆化搜索                |
| -------- | -------------------------- | ------------------------- |
| 重复状态 | 重复搜索，指数级           | 查表 O(1)                 |
| 返回值   | 常用全局变量记录答案       | 返回子问题答案            |
| 标记数组 | `vis` 防重复访问（只防环） | `dp` 存答案（防重复计算） |
| 适用     | 状态空间小、无重复子问题   | 有大量重叠子问题          |

**一句话总结**：普通 DFS 的 `vis` 是"别再来"，记忆化的 `dp` 是"答案给你，别再算"。前者只防环，后者防重复计算——这就是为什么记忆化能把指数级降到多项式级。

---

### 七、这道题的记忆化要点提炼

1. **状态设计**：`(x, y, used)` 三维，`used` 只有 0/1，因为背包只能用一次。
2. **无环性**：高度严格递减保证普通移动无环；背包使用使 `used` 从 0→1，状态图整体无环，所以记忆化不会遇到"循环依赖"。
3. **返回值语义**：`dfs` 返回"能否到达终点"，而非"是否访问过"，这是能记忆化的前提。
4. **短路优化**：找到一条成功路径就返回，不必枚举完所有转移。
5. **三态备忘录**：`int` + `-1` 初始化，是记忆化搜索的标准配置。





## lanqiaoOJ 216 地宫取宝

<img src="D:\Skills\knowledge\assets\image-20261227113414220.png" alt="image-20261227113414220" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261227113442424.png" alt="image-20261227113414220" style="zoom:60%;" />



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int p = 1e9 + 7;
const int N = 57;
int n, m, k, c[N][N];
int dp[N][N][13][14];

int dx[] = { 0, 1 };
int dy[] = { 1, 0 };

// dfs(x, y, cnt, maxc)表示(x, y)已经确定是否拿取，从(x, y)开始有多少种方案到终点
int dfs(int x, int y, int cnt, int maxc) {
  if (x == n && y == m) return cnt == k ? 1 : 0;

  // 记忆化查表
  int &res = dp[x][y][cnt][maxc + 1]; // 偏移 + 1
  if (res != -1) return res;
  res = 0;

  // 向右或向下
  for (int i = 0; i < 2; i++) {
    int nx = x + dx[i], ny = y + dy[i];
    // 边界判断
    if (nx < 1 || ny < 1 || nx > n || ny > m) continue;
    // 不拿
    res = (res + dfs(nx, ny, cnt, maxc)) % p;
    // 拿
    if (c[nx][ny] > maxc && cnt < k) res = (res + dfs(nx, ny, cnt + 1, c[nx][ny])) % p;
  }

  return res;
}

int main()
{
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> k;

  memset(dp, -1, sizeof(dp));
  for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
      cin >> c[i][j];

  int ans = 0;
  // 不拿起点
  ans = (ans + dfs(1, 1, 0, -1)) % p;
  // 拿起点
  ans = (ans + dfs(1, 1, 1, c[1][1])) % p;
  cout << ans;
  return 0;
}
```



### 一、题目抽象

**网格**：`n × m`，从 `(1,1)` 走到 `(n,m)`，只能向右或向下。  
**规则**：走过格子时，若宝物价值 `> 手中任意宝物价值`，可以拿（也可不拿）。  
**目标**：到达终点时恰好拿 `k` 件的方案数，对 `1e9+7` 取模。

---

### 二、核心洞察：状态压缩

#### 1. 为什么不能记"拿了哪些宝物"

如果记"拿了哪些"，状态数爆炸（`2^(nm)`）。但仔细看规则：

> 当前宝物能拿 ⟺ 当前价值 > 手中**最大值**

所以**未来能否拿，只取决于"手中宝物的最大值"**，不需要知道具体拿了哪些。

> **状态压缩的关键**：找到"影响未来决策的最小信息集"。本题中，这个信息集就是 `(已拿件数, 当前最大值)`。

#### 2. 状态设计

```
dfs(x, y, cnt, maxc)
```

| 维度   | 含义           | 范围                        |
| ------ | -------------- | --------------------------- |
| `x, y` | 当前位置       | `1..n, 1..m`                |
| `cnt`  | 已拿宝物件数   | `0..k`                      |
| `maxc` | 手中宝物最大值 | `-1..12`（`-1` 表示还没拿） |

**语义约定**：`dfs(x, y, cnt, maxc)` 表示 **`(x, y)` 的宝物已经决定过拿不拿**，从 `(x, y)` 出发到终点的方案数。

这个语义约定很重要——它决定了起点、转移、终点各自怎么处理。

#### 3. 状态总数

`50 × 50 × 13 × 14 ≈ 45.5 万`，记忆化完全可行。

---

### 三、转移逻辑

从 `(x, y)` 出发，走向 `(nx, ny)`（右或下），**在进入 `(nx, ny)` 时决定拿不拿**：

```
不拿：dfs(nx, ny, cnt, maxc)
拿：  若 c[nx][ny] > maxc 且 cnt < k
      dfs(nx, ny, cnt+1, c[nx][ny])
```

两种选择都累加到 `res`，取模。

---

### 四、代码逐行解剖

```cpp
int dp[N][N][13][14];
```

**备忘录**：四维数组。第三维 `cnt` 范围 `0..12`（`k ≤ 12`），第四维 `maxc+1` 范围 `0..13`（`maxc` 从 `-1` 到 `12`）。

**为什么第四维是 14 而不是 13**：`maxc` 有 14 种取值（`-1, 0, 1, ..., 12`），偏移 `+1` 后是 `0..13`，共 14 个。

**为什么用 `int` 而不是 `bool`**：需要三态（`-1` 未算 / `≥0` 方案数），`bool` 存不了方案数，也区分不了"未算"。

```cpp
memset(dp, -1, sizeof(dp));
```

**初始化**：所有状态标为"未计算"。**不能省**，否则默认 0 会被当成"已算且方案数为 0"。

```cpp
int dfs(int x, int y, int cnt, int maxc) {
    if (x == n && y == m) return cnt == k ? 1 : 0;
```

**递归出口**：到达终点，`(n,m)` 的宝物已在上一层决定过，直接判断 `cnt == k`。是则 1 种方案，否则 0 种。

```cpp
    int &res = dp[x][y][cnt][maxc + 1];
    if (res != -1) return res;
    res = 0;
```

**查备忘录**：注意 `maxc + 1` 的偏移。算过直接返回，没算过初始化为 0 再累加。

```cpp
    for (int i = 0; i < 2; i++) {
        int nx = x + dx[i], ny = y + dy[i];
        if (nx < 1 || ny < 1 || nx > n || ny > m) continue;
```

**枚举转移**：右和下两个方向，越界跳过。

```cpp
        // 不拿
        res = (res + dfs(nx, ny, cnt, maxc)) % p;
        // 拿
        if (c[nx][ny] > maxc && cnt < k)
            res = (res + dfs(nx, ny, cnt + 1, c[nx][ny])) % p;
```

**两种选择**：
- **不拿**：`cnt`、`maxc` 都不变。
- **拿**：需要满足两个条件——价值更大（`c[nx][ny] > maxc`）且件数没超（`cnt < k`）。拿了之后 `cnt+1`，`maxc` 更新为 `c[nx][ny]`。

**为什么必须检查 `cnt < k`**：否则 `cnt` 可能变成 `k+1`，越界或进入无效状态（终点判断 `cnt == k` 永远 false，白搜）。

```cpp
    return res;
}
```

**存备忘录并返回**：`res` 是引用，赋值即写入 `dp`。

```cpp
    int ans = 0;
    ans = (ans + dfs(1, 1, 0, -1)) % p;       // 不拿起点
    if (k >= 1) ans = (ans + dfs(1, 1, 1, c[1][1])) % p;  // 拿起点
```

**起点处理**：起点 `(1,1)` 也要决定拿不拿。`dfs` 的语义是"`(x,y)` 已决定过"，所以起点在 `main` 里分两种情况调用：
- 不拿：`cnt=0, maxc=-1`（`-1` 表示还没拿任何宝物）。
- 拿：`cnt=1, maxc=c[1][1]`（`c[1][1] > -1` 恒成立，一定能拿）。

---

### 五、关键易错点（从调试过程总结）

| 坑                    | 现象                                                         | 修正                                                         |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `maxc = 0` 表示"没拿" | 价值 0 的宝物拿不了（`0 > 0` 不成立）；"没拿"和"拿了价值 0"状态混淆 | 用 `-1` 表示没拿，数组偏移 `+1`                              |
| 没检查 `cnt < k`      | `cnt` 可能超过 `k`，越界/无效搜索                            | 拿之前加 `cnt < k`                                           |
| 第四维大小            | `maxc+1` 范围 `0..13`，需要 14                               | `dp[N][N][13][14]`                                           |
| 忘记 `memset(dp, -1)` | 默认 0 被当成"已算且方案数为 0"                              | 加初始化                                                     |
| 起点/终点语义混乱     | 起点没决定、终点重复决定                                     | 统一语义：`dfs` 表示"当前格子已决定"，起点在 `main` 分情况，终点直接判断 |

---

### 六、记忆化搜索通用模板

```cpp
int dp[状态...];  // 三态：-1 未算，≥0 答案

int dfs(状态参数) {
    // 1. 递归出口
    if (终止条件) return 基础答案;

    // 2. 查备忘录（注意偏移）
    int &res = dp[状态];
    if (res != -1) return res;
    res = 0;

    // 3. 枚举转移，合并子问题答案
    for (每个转移) {
        if (转移合法) {
            res = (res + dfs(新状态)) % MOD;
        }
    }

    // 4. 存备忘录并返回
    return res;
}
```

**四个关键点**：
1. **状态要能唯一确定子问题**：`(x, y, cnt, maxc)`。
2. **备忘录要能区分"未计算"和"已计算"**：`int` + `-1` 初始化。
3. **函数返回值就是子问题答案**：方案数，不要依赖全局变量。
4. **初始化备忘录为"未计算"**：`memset(dp, -1, ...)`。

---

### 八、本题的记忆化要点提炼

1. **状态设计**：`(x, y, cnt, maxc)`，`maxc` 压缩了"拿了哪些"的信息——这是**状态压缩**的核心技巧。
2. **`maxc` 的边界**：用 `-1` 表示"没拿"，数组偏移 `+1`，避免价值 0 的歧义。
3. **`cnt` 的边界**：拿之前检查 `cnt < k`，防止越界和无效搜索。
4. **语义约定**：`dfs` 表示"当前格子已决定"，起点在 `main` 分情况，终点直接判断。
5. **方案数累加**：每个转移把子问题答案累加，取模。
6. **三态备忘录**：`int` + `-1` 初始化，是记忆化搜索的标准配置。

**一句话总结**：记忆化搜索的关键是**设计出"能唯一确定子问题、且状态数可控"的状态**，然后用"三态备忘录 + 返回子问题答案"把指数级搜索降到多项式级。本题的难点在于发现"只需记最大值"这个状态压缩技巧。









# 01背包

## 01背包模型

有一个体积为V的背包，商店有n个物品，每个物品有一个价值v和体积w，每个物品只能被拿一次，问能够装下物品的最大价值

这里每一种物品只有两种状态即“拿”或“不拿”

设状态dp[i] [j]表示**到第 i 个物品为止，拿的物品总体积为 j 的情况下的最大价值**

我们**并不关心某个物品有没有被拿，只关心当前体积下的最大价值**

转移方程为：`dp[i][j] = max(dp[i-1][j], dp[i-1][j-w] + v)`

这个转移方程的含义是：

如果不拿物品i，那么最大价值就是`dp[i-1][j]`，如果拿了就是从体积j-w转移过来，体积会变大w，价值增加v

最后输出`dp[n][V]`;



## lanqiaoOJ 1174 小明的背包1

<img src="D:\Skills\knowledge\assets\image-20261227162547338.png" alt="image-20261227162547338" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261227162944655.png" alt="image-20261227162547338" style="zoom:60%;" />



### 思路

最基础的01背包模型，套公式



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int N = 105, M = 1005;
int n, V;
ll dp[N][M];

int main()
{
  cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    ll w, v; cin >> w >> v;
    for (int j = 0; j <= V; j++) {
      if (j >= w) dp[i][j] = max(dp[i - 1][j], dp[i - 1][j - w] + v);
      else dp[i][j] = dp[i - 1][j];
    }
  }
  
  cout << dp[n][V] << '\n';
  return 0;
}
```



### 注意点

1. 遍历 `j` 时，`j - w` 有可能出现负数



## 01背包的优化

首先有 `dp[i][j] = dp[i-1][j]`，相当于将 `dp[i-1]` 复制给 `dp[i]`，然后 `dp[i][j]=max(dp[i][j],dp[i-1][j-w]+v)`，每次 j 的下标都是从小的转移到大的，于是我们可以将第一维度给优化掉，直接当做个数组，然后每次更新时，从后往前更新，这样避免了用新数据来更新新数据

![image-20261227164421037](D:\Skills\knowledge\assets\image-20261227164421037.png)

即变为：`dp[j]=max(dp[j],dp[j-w]+v)`，`dp[j]` 表示此时物品总重量为 j 的情况下的最大价值



### 优化后上一题的代码

```c++
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int N = 105, M = 1005;
int n, V;
ll dp[M];

int main()
{
  cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    ll w, v; cin >> w >> v;
    for (int j = V; j >= w; j--) {
      dp[j] = max(dp[j], dp[j - w] + v);
    }
  }
  
  cout << dp[V] << '\n';
  return 0;
}
```



## lanqiaoOJ 2223 背包与魔法

<img src="D:\Skills\knowledge\assets\image-20261227171128797.png" alt="image-20261227171128797" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261227171252802.png" alt="image-20261227171128797" style="zoom:60%;" />



### 思路

设状态 `dp[i][j]` 表示物品总重量为 i ，且使用了 j 次魔法的情况下的最大价值

没有魔法的情况下对于每个物品有2种选择，可以不选、选但不用魔法

有魔法的情况下对于每个物品有3种选择，**可以不选、选但不用魔法、选且用魔法**

`dp[i][0]=max(dp[i][0],dp[i-w][0]+v)` 

`dp[i][1]=max(dp[i][1], dp[i-w][1]+v,dp[i-w-k][0]+2*v)`

最后输出 `max(dp[V][0],dp[V][1])`



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e4 + 5;
int n, m, k;
ll dp[N][2];

int main()
{
  cin >> n >> m >> k;
  for (int i = 1; i <= n; i++) {
    int w, v; cin >> w >> v;
    for (int j = m; j >= 0; j--) {
      // 没有魔法的两个状态：选或不选
      // 有魔法的三个状态：不选或选了不用魔法或选且用了魔法
      if (j >= w) {
        dp[j][0] = max(dp[j][0], dp[j - w][0] + v);
        dp[j][1] = max(dp[j][1], dp[j - w][1] + v);
      }
      if (j >= w + k) {
        dp[j][1] = max(dp[j][1], dp[j - w - k][0] + v * 2);
      }
    }
  }

  cout << max(dp[m][0], dp[m][1]) << '\n';
  return 0;
}
```



### 注意点

1. 注意 `j` 的范围，保证下标合法，同时 `max()` 一次只能比较两个值，不接受多个参数，要比较多个值除非传一个列表









# 多重背包

## 多重背包基础模型

有一个体积为V的背包，商店有n种物品，每种物品有一个价值v和体积w，每种物品有s个，问能够装下物品的最大价值

这里每一种物品只有s+1种状态即“拿0个、1个、2个…s个”。

在基础版模型中，多重背包就是将**每种物品的s个摊开，变为s种相同的物品**，从而退化成01背包处理。

只需要在01背包的基础上稍加改动，**对每一个物品循环更新s次即可**



## lanqiaoOJ 1176 小明的背包3

<img src="D:\Skills\knowledge\assets\image-20261228144719378.png" alt="image-20261228144719378" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261228144746520.png" alt="image-20261228144719378" style="zoom:60%;" />



### 思路

套用多重背包基础模型，在01背包的基础上对物品循环s(物品的个数)次



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int M = 1005;
int n, V;
ll dp[M];

int main()
{
  cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    int w, v, s; cin >> w >> v >> s;
    while (s--) {
      for (int j = V; j >= w; j--) {
        dp[j] = max(dp[j], dp[j - w] + v);
      }
    }
  }
  
  cout << dp[V] << '\n';
  return 0;
}
```





## 二进制优化模型

多重背包基础模型的时间复杂度为
$$
\boldsymbol{O(n*s*V)}
$$
**当s较大时，容易超时**

为了解决这个问题，我们可以在“拆分”操作时进行一些优化，我们不再是拆分成均为1个物品的组，而是每一组的物品个数为1、2、4、8…，最后剩下的单独为一组，这样一定存在一种方案来表示0~s的所有情况（想象二进制数的表示方法）。

在经典模型中，一种物品将被拆分为s组，每组一个，而二进制优化模型中，一种物品将被拆分为约
$$
\boldsymbol{\log_2(s)}
$$
组，其中每组个数为1、2、4、8…，例如s=11，将被拆为s=1+2+4+4

这样对拆分后的物品跑一遍01背包即可，时间复杂度为
$$
\boldsymbol{O(n*\log(s)*V)}
$$




## lanqiaoOJ 4059 新一的宝藏搜寻加强版

<img src="D:\Skills\knowledge\assets\image-20261228151321651.png" alt="image-20261228151321651" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261228151356058.png" alt="image-20261228151321651" style="zoom:60%;" />



### 思路

套用二进制优化多重背包模型即可



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int N = 2e4 + 7;
int n, V;
ll dp[N];

int main()
{
  cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    int v, w, s; cin >> v >> w >> s;
    for (int k = 1; k <= s; s -= k, k *= 2) {
      // k = 1, 2, 4...
      for (int j = V; j >= v * k; j--) {
        dp[j] = max(dp[j], dp[j - v * k] + w * k);
      }
    }
    // 剩余的
    for (int j = V; j >= v * s; j--) {
      dp[j] = max(dp[j], dp[j - v * s] + w * s);
    }
  }
  
  cout << dp[V] << '\n';
  return 0;
}
```









# 二维费用背包&分组背包

## 二维费用背包模型

有一个体积为V的背包，商店有n种物品，每种物品有一个价值v、体积w、重量m，每种物品仅有1个，问能够装下物品的最大价值

这里每一种物品只有2种状态即“拿0个、1个”，但是需要同时考虑体积和重量的限制

只需要在01背包的基础上稍加改动，**将状态转移方程修改为二维的即可，同样是倒着更新**

dp[i][j]表示当前体积为i，重量为j的情况下所能拿的物品的最大价值

状态转移方程为
$$
\boldsymbol{dp[i][j]=max(dp[i][j],dp[i-w][j-m]+v)}
$$


## lanqiaoOJ 3937 小蓝的神秘行囊

<img src="D:\Skills\knowledge\assets\image-20261228153755187.png" alt="image-20261228153755187" style="zoom:50%;" /><img src="D:\Skills\knowledge\assets\image-20261228153818202.png" alt="image-20261228153755187" style="zoom:50%;" />



### 思路

套用二维费用背包模型即可



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int n, V, M, dp[N][N];

int main()
{
  cin >> n >> V >> M;
  for (int i = 1; i <= n; i++) 
  {
    int v, m, w; cin >> v >> m >> w;
    for (int j = V; j >= v; j--) {
      for (int k = M; k >= m; k--) {
        dp[j][k] = max(dp[j][k], dp[j - v][k - m] + w);
      }
    }
  }

  cout << dp[V][M] << '\n';
  return 0;
}
```





## 分组背包模型

有一个体积为V的背包，商店有n组物品，每组物品有若干个价值v、体积w，每组物品中至多选1个，问能够装下物品的最大价值

前面已经见过这么多背包了，在这里就直接给出分组背包的定义

设状态 `dp[i][j]` 表示**到第 i 组，体积为 j 的最大价值**，在这里不能忽略第一维，否则可能导致状态转移错误！

状态转移方程为：
$$
\boldsymbol{dp[i][j]=max(dp[i][j],dp[i-1][j-w]+v)}
$$


## 分组背包和 01 背包的本质区别

|          | 01 背包         | 分组背包                     |
| :------- | :-------------- | :--------------------------- |
| 物品组织 | 所有物品平铺    | 物品**分组**                 |
| 每组限制 | 无              | **每组至多选 1 个**          |
| 决策     | 每个物品选/不选 | 每组选哪个物品（或一个不选） |

**关键约束**：同一组的物品**互相排斥**，选了组里的 A 就不能选组里的 B



## 为什么需要二维 `dp[i][j]`

你老师强调"不能忽略第一维"，原因是：

`dp[i][j]` 表示 **只考虑前 i 组**、体积为 `j` 时的最大价值。

为什么必须保留 `i` 这一维？因为分组背包的转移需要**"上一组"的状态**：

- 第 `i` 组选了一个物品 `(w, v)`，体积变成 `j`，那么它**必须**从 `dp[i-1][j-w]` 转移过来（前 `i-1` 组、体积 `j-w` 的最优解）。
- 不能从 `dp[i][j-w]` 转移——那会导致**同一组选多个物品**，违反"每组至多选 1 个"的约束。

**如果压掉第一维**，就分不清"当前状态是第几组算出来的"，容易在同一组里反复选，逻辑错乱。



## lanqiaoOJ 1178 小明的背包5

<img src="D:\Skills\knowledge\assets\image-20261228163249024.png" alt="image-20261228163249024" style="zoom:63%;" /><img src="D:\Skills\knowledge\assets\image-20261228163312604.png" alt="image-20261228163249024" style="zoom:60%;" />



### 思路

套用分组背包模型



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int dp[N][N];

int main()
{
  int n, V; cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    int s; cin >> s;
    // 初始化全都不选
    for (int j = 0; j <= V; j++) dp[i][j] = dp[i - 1][j];

    while (s--) {
      int w, v; cin >> w >> v;
      for (int j = V; j >= w; j--) {
        dp[i][j] = max(dp[i][j], dp[i - 1][j - w] + v);
      }
    }
  }

  cout << dp[n][V] << '\n';
  return 0;
}
```



### 代码逐行解剖

```c++
for (int i = 1; i <= n; i++) {
    int s; cin >> s;
    for (int j = 0; j <= V; j++) dp[i][j] = dp[i - 1][j];
```

**初始化第 i 组**：先把 `dp[i][j]` 全部设为 `dp[i-1][j]`，表示"第 i 组一个都不选"的情况。这一步是**必须的**，因为"不选第 i 组任何物品"也是一种合法决策。

```c++
    while (s--) {
        int w, v; cin >> w >> v;
        for (int j = V; j >= w; j--) {
            dp[i][j] = max(dp[i][j], dp[i - 1][j - w] + v);
        }
    }
```

**枚举组内每个物品**：对物品 `(w, v)`，尝试"选它"：

- `dp[i][j]` 当前值 = 不选这个物品（可能是之前物品选的，或一个都不选）。
- `dp[i-1][j-w] + v` = 选这个物品，从前 `i-1` 组、体积 `j-w` 转移。
- 取 max。

**关键点**：`j` 从 `V` 倒序到 `w`——为什么倒序？虽然这里转移用的是 `dp[i-1]`（不是 `dp[i]`），倒序其实不是必须的（因为不会覆盖同一组的状态），但**倒序是 01 背包的惯例**，保持一致性，也防止未来改成其他写法时出错。实际上这里正序也可以，因为 `dp[i-1]` 不会被 `dp[i]` 的更新影响。

**为什么用 `dp[i-1][j-w]` 而不是 `dp[i][j-w]`**：如果用 `dp[i][j-w]`，就可能"第 i 组已经选了一个物品，又选第二个"，违反每组至多选 1 个的约束。









# 完全背包

## 完全背包模型

完全背包也叫无穷背包，即每种物品有无数个的背包

有一个体积为V的背包，商店有n个物品，每个物品有一个价值v和体积w，每个物品有无限多个，可以被拿无穷次，问能够装下物品的最大价值

这里每一种物品只有无穷种状态即“拿0个、1个、2个…无穷多个”

设状态dp[j]**表示拿的物品总体积为j的情况下的最大价值**

我们**并不关心某个物品拿了几个，只关心当前体积下的最大价值**

转移方程为：dp[i]=max(dp[i],dp[i-w]+v)，现在就必须使用**“新数据”来更新“新数据”**，因为新数据中包括了拿当前这个物品的状态，而当前这个物品是可以被拿无数次的

最后输出dp[V]即可



## 核心差异：转移时用的是"旧数据"还是"新数据"

### 01 背包（倒序）

```c++
for (int j = V; j >= w; j--)
    dp[j] = max(dp[j], dp[j-w] + v);
```

**倒序**保证：计算 `dp[j]` 时，`dp[j-w]` 还是**上一轮（没考虑当前物品）的旧值**。所以 `dp[j-w] + v` 表示"在**不含当前物品**的最优解上，再加一个当前物品"——当前物品只被加了**一次**。

### 完全背包（升序）

```c++
for (int j = w; j <= V; j++)
    dp[j] = max(dp[j], dp[j-w] + v);
```

**升序**保证：计算 `dp[j]` 时，`dp[j-w]` 是**本轮已经更新过的新值**。而 `dp[j-w]` 本身可能已经包含了当前物品，再加一个 `v` 就表示"**再拿一个当前物品**"。这样当前物品被**反复使用**，正好符合"无限个"的语义。



## 用一个具体例子看区别

假设 `V = 5`，物品 `(w=1, v=2)`，只有这一个物品。

### 01 背包（倒序）

初始 `dp = [0, 0, 0, 0, 0, 0]`

```
j=5: dp[5] = max(dp[5], dp[4]+2) = max(0, 0+2) = 2
j=4: dp[4] = max(dp[4], dp[3]+2) = max(0, 0+2) = 2
j=3: dp[3] = max(dp[3], dp[2]+2) = max(0, 0+2) = 2
j=2: dp[2] = max(dp[2], dp[1]+2) = max(0, 0+2) = 2
j=1: dp[1] = max(dp[1], dp[0]+2) = max(0, 0+2) = 2
```

结果 `dp[5] = 2`——**只拿了一个**物品，因为倒序时 `dp[j-w]` 都是旧值 0，加一个就停了。符合 01 背包"每个物品最多一次"。

### 完全背包（升序）

初始 `dp = [0, 0, 0, 0, 0, 0]`

```
j=1: dp[1] = max(dp[1], dp[0]+2) = max(0, 0+2) = 2
j=2: dp[2] = max(dp[2], dp[1]+2) = max(0, 2+2) = 4   ← dp[1] 已是新值 2
j=3: dp[3] = max(dp[3], dp[2]+2) = max(0, 4+2) = 6   ← dp[2] 已是新值 4
j=4: dp[4] = max(dp[4], dp[3]+2) = max(0, 6+2) = 8
j=5: dp[5] = max(dp[5], dp[4]+2) = max(0, 8+2) = 10
```

结果 `dp[5] = 10`——**拿了 5 个**物品，因为升序时 `dp[j-w]` 是刚更新的新值，每次都"再拿一个"，滚雪球式叠加。符合完全背包"无限个"。



## lanqiaoOJ 1175 小明的背包2

<img src="D:\Skills\knowledge\assets\image-20261228172116502.png" alt="image-20261228172116502" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261228172138022.png" alt="image-20261228172116502" style="zoom:60%;" />



### 思路

套用完全背包的模型



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int dp[N];

int main()
{
  int n, V; cin >> n >> V;
  for (int i = 1; i <= n; i++) {
    int w, v; cin >> w >> v;
    for (int j = w; j <= V; j++) {
      dp[j] = max(dp[j], dp[j - w] + v);
    }
  }

  cout << dp[V] << '\n';
  return 0;
}
```









# LCS

## LCS 算法模型

LCS（Longest Common Subsequence 最长公共子序列）是一个经典的DP模型。 

这节课我们讲解**O(n^2)时间复杂度的LCS模型**

LCS问题是给定两个序列A和B，求它们的最长公共子序列

在求解LCS时，一般我们会设 `dp[i][j]` 表示 A[1...i] 序列和 B[1...j] 序列中（不规定结尾）的最长公共子序列的长度，状态转移方程为： `if a[i]==b[j]:dp[i][j] = dp[i-1][j-1]+1 `

`else dp[i][j] = max(dp[i-1][j], dp[i][j-1])`

解释一下：

当a[i]=b[j]时，可以将他们作为插入到LCS的后面，使得长度变长1

当a[i]!=b[j]说明此时LCS不会延长，那就要从 `dp[i-1][j]` 和 `dp[i][j-1]` 中取大的作为最长的长度

<img src="D:\Skills\knowledge\assets\image-20261229121322313.png" alt="image-20261229121322313" style="zoom:67%;" />





## lanqiaoOJ 1189 最长公共子序列

<img src="D:\Skills\knowledge\assets\image-20261229161948891.png" alt="image-20261229161948891" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261229162013035.png" alt="image-20261229161948891" style="zoom:60%;" />



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int a[N], b[N];
int dp[N][N];

int main()
{
  int n, m; cin >> n >> m;
  for (int i = 1; i <= n; i++) cin >> a[i];
  for (int i = 1; i <= m; i++) cin >> b[i];

  for (int i = 1; i <= n; i++)
  {
    for (int j = 1; j <= m; j++)
    {
      if (a[i] == b[j]) dp[i][j] = dp[i - 1][j - 1] + 1;
      else dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
    }
  }

  cout << dp[n][m] << '\n';
  return 0;
}
```





## 如何求出具体子序列

(i ,j) 从 (n, m) 往回走，当 `a[i]=b[j]` 时，往左上角走变为 (i - 1, j - 1)，此时找到了一个公共元素`a[i]`或`b[j]`)，否则往左边或上边走（**选择较大的方向**）

走到新位置后重复以上判断，直到走出边界

![image-20261229164545086](D:\Skills\knowledge\assets\image-20261229164545086.png)



```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int a[N], b[N];
int dp[N][N];

int main()
{
  int n, m; cin >> n >> m;
  for (int i = 1; i <= n; i++) cin >> a[i];
  for (int i = 1; i <= m; i++) cin >> b[i];

  for (int i = 1; i <= n; i++)
  {
    for (int j = 1; j <= m; j++)
    {
      if (a[i] == b[j]) dp[i][j] = dp[i - 1][j - 1] + 1;
      else dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
    }
  }

  vector<int> v;
  int x = n, y = m;
  while (x && y) {
    if (a[x] == b[y]) {
      v.push_back(a[x]);
      x--, y--;
    } else if (dp[x - 1][y] > dp[x][y - 1]) x--;
    else y--;
  }

  reverse(v.begin(), v.end());
  for (const auto& i : v) {
    cout << i << " ";
  }

  return 0;
}
```









# LIS

## LIS 算法模型

LIS（最长上升子序列）是一个经典的 DP 模型

子序列指的是一个序列中，按照原顺序选出若干个不一定连续的元素所组成的序列

这节课我们讲解 **O(n^2) 时间复杂度的朴素 LIS 模型**，LIS 还有一种利用二分实现的 O(nlog n) 时间复杂度的模型，大家可以自行去学习，理解起来略有难度

在求解 LIS 时，一般我们会设 **dp [i] 表示 1~i 序列中以 a [i] 结尾的最长上升子序列的长度**，

状态转移方程为：
$$
\text{dp}[i] = \max(\text{dp}[i],\text{dp}[j] + 1), \text{if } a[i] > a[j]
$$
 表示 a [i] 要插入到不同子序列后面的情况

![image-20261229171547294](D:\Skills\knowledge\assets\image-20261229171547294.png)



## lanqiaoOJ 2049 蓝桥勇士

<img src="D:\Skills\knowledge\assets\image-20261230115415117.png" alt="image-20261230115415117" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261230115436866.png" alt="image-20261230115415117" style="zoom:60%;" />



### 思路

模板题，套用LIS算法模型即可，最终输出 `max(dp[1~n])` 即可



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int a[N], dp[N];

int main()
{
  int n; cin >> n;
  for (int i = 1; i <= n; i++) cin >> a[i];

  for (int i = 1; i <= n; i++) {
    // 初始状态
    dp[i] = 1;

    for (int j = 0; j < i; j++) {
      if (a[i] > a[j]) dp[i] = max(dp[i], dp[j] + 1);
    }
  }

  cout << *max_element(dp + 1, dp + n + 1) << '\n';

  return 0;
}
```





## lanqiaoOJ 742 合唱队形

<img src="D:\Skills\knowledge\assets\image-20261230121842772.png" alt="image-20261230121842772" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261230121906795.png" alt="image-20261230121842772" style="zoom:60%;" />



### 思路

设状态 **dpl[i] 表示 1~i 的最长上升子序列的长度**，**dpr[i] 表示反向的从 n~i 的最长上升子序列的长度**

求出两个 dp 数组后，计算出最大的 dpl[i] + dpr[i] − 1 即可

<img src="D:\Skills\knowledge\assets\image-20261230144328463.png" alt="image-20261230144328463" style="zoom: 67%;" />



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int a[N], dpl[N], dpr[N];

int main()
{
  int n; cin >> n;

  for (int i = 1; i <= n; i++) cin >> a[i];

  // 左边的最长上升子序列
  for (int i = 1; i <= n; i++) {
    dpl[i] = 1;
    for (int j = 1; j < i; j++) {
      if (a[i] > a[j]) dpl[i] = max(dpl[i], dpl[j] + 1);
    }
  }
  // 右边的反向最长上升子序列
  for (int i = n; i >= 1; i--) {
    dpr[i] = 1;
    for (int j = n; j > i; j--) {
      if (a[i] > a[j]) dpr[i] = max(dpr[i], dpr[j] + 1);
    }
  }
  // 遍历顶点
  int ans = n;
  for (int i = 1; i <= n; i++) ans = min(ans, n - (dpl[i] + dpr[i] - 1));
  cout << ans;
  return 0;
}
```









# 二维dp

## 二维dp

二维dp就是指**dp数组的维度为二维**的dp（当然有时候可能会三维四维，或者存在一些优化使得它降维成一维），广义的来讲就是**有多个维度的dp**，即**用于描述dp状态的变量不止一个**



## 两类 DP 的初始化

| DP 类型                      | 初始化的含义        | 常见做法                               |
| :--------------------------- | :------------------ | :------------------------------------- |
| **最值类**（背包求最大价值） | 边界状态的值        | `dp[0][j] = 0`（不选任何物品价值为 0） |
| **计数类**（求方案数）       | "空方案"算 1 种方案 | `dp[0][0] = 1`，其余 `dp[0][j] = 0`    |

**关键差异**：计数类 DP 里，"什么都不做"本身是**一种合法方案**，所以方案数记 1，不是 0



## 二维 DP 都是这样初始化的吗？

**不是所有二维 DP 都这样**，取决于 DP 类型：

| DP 类型             | 初始化                           | 例子                           |
| :------------------ | :------------------------------- | :----------------------------- |
| 计数类（方案数）    | `dp[0][0] = 1`                   | 摆花、走格子路径数、硬币组合数 |
| 最值类（最大/最小） | `dp[0][j] = 0` 或 `INF`          | 背包、最长上升子序列           |
| 存在性（能否到达）  | `dp[0][0] = true`                | 走迷宫、可达性                 |
| 棋盘类（路径数）    | `dp[0][0] = 1` 或 `dp[1][1] = 1` | 机器人走格子                   |

**共同规律**：初始化的值 = "空状态"的答案。

- 空状态的价值 → 0（最值类）
- 空状态的方案数 → 1（计数类）
- 空状态的可达性 → true（存在性）



## lanqiaoOJ 389 摆花

<img src="D:\Skills\knowledge\assets\image-20261230154046127.png" alt="image-20261230154046127" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261230154108433.png" alt="image-20261230154046127" style="zoom:60%;" />



### 思路

设状态 **dp[i] [j] 表示到第 i 种花为止（不一定以第 i 种花结尾），到第 j 个位置为止（1~j 都放了花）的情况下的总方案数**

那么状态转移可以表示为（k 表示第 i 种花的数量） 
$$
dp[i][j]=\sum_{k=0}^{a[i]} dp[i-1][j-k]
$$
最后输出 `dp[n][m]`

![image-20261230154919496](D:\Skills\knowledge\assets\image-20261230154919496.png)



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 105;
const int p = 1e6 + 7;
ll a[N], dp[N][N];

int main()
{
  int n, m; cin >> n >> m;
  for (int i = 1; i <= n; i++) cin >> a[i];

  // dp[i][j] = 前 i 种花摆 j 盆的方案数
  // 初始化：dp[0][0] = 1（0 种花摆 0 盆，1 种方案）
  dp[0][0] = 1;

  for (int i = 1; i <= n; i++)
  {
    for (int j = 0; j <= m; j++)
    {
      ll sum = 0;
      // j - k >= 0 && k <= a[i]
      for (int k = 0; k <= min(j, (int)a[i]); k++) sum = (sum + dp[i - 1][j - k]) % p;
      dp[i][j] = sum;
    }
  }
  cout << dp[n][m];
  return 0;
}
```





## lanqiaoOJ 3711 选数异或

<img src="D:\Skills\knowledge\assets\image-20261231155744593.png" alt="image-20261231155744593" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261231155807679.png" alt="image-20261231155744593" style="zoom:60%;" />



### 思路

设状态
$$
\boldsymbol{dp[i][j]}
$$
**表示到第  i  个数字为止（但不一定以第  i  个数字结尾），异或和为  j  的子序列个数**

对于第  i  层的状态，转移的方式有“选第  i  个”和“不选第  i  个”两种，转移方程为
$$
\boldsymbol{dp[i][j] = dp[i - 1][j] + dp[i - 1][j \land a[i]]}
$$
最后结果就是
$$
\boldsymbol{dp[n][x]}
$$


### 代码

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e5 + 7;
const int p = 998244353;
int a[N];
ll dp[N][70];

int main()
{
  int n, x; cin >> n >> x;
  for (int i = 1; i <= n; i++) cin >> a[i];

  dp[0][0] = 1;

  for (int i = 1; i <= n; i++)
  {
    for (int j = 0; j < 64; j++)
    {
      // 不选和选两种方案
      dp[i][j] = (dp[i - 1][j] + dp[i - 1][j ^ a[i]]) % p;
    }
  }
  cout << dp[n][x];
  return 0;
}
```





## lanqiaoOJ 505 数字三角形

<img src="D:\Skills\knowledge\assets\image-20261231163722390.png" alt="image-20261231163722390" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261231163752913.png" alt="image-20261231163722390" style="zoom:60%;" />



### 思路

和线性dp中的简单的数字三角形类似，但增加一个维度k，**表示从该点 (i, j) 出发一共进行了k次右移（自然就有 n - i - k 次左移）**

状态转移考虑一下k的影响即可： 
$$
\boldsymbol{dp[i][j][k] = a[i][j] + \max(dp[i+1][j][k], dp[i+1][j+1][k-1])}
$$
最后的结果需要根据总移动次数
$$
(n-1)
$$
的**奇偶性**分类讨论



### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int dp[N][N][N], a[N][N]; // 第三维记录往右走的次数

int main()
{
  int n; cin >> n;
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= i; j++) {
      cin >> a[i][j];
    }
  }

  for (int i = n; i >= 1; i--) {
    for (int j = 1; j <= i; j++) {
      // 第i层可能右移 0 ~ (n - i) 次
      for (int k = 0; k <= n - i; k++) {
        if (k >= 1) dp[i][j][k] = a[i][j] + max(dp[i + 1][j][k], dp[i + 1][j + 1][k - 1]);
        else dp[i][j][k] = a[i][j] + dp[i + 1][j][k];
      }
    }
  }

  // 奇偶性判断
  // 如果右移奇数次 如 5次 则最长路径右移3次或2次
  // 如果右移偶数次 如 6次 则最长路径只能右移3次
  if ((n - 1) & 1) cout << max(dp[1][1][(n - 1) / 2], dp[1][1][(n - 1) / 2 + 1]);
  else cout << dp[1][1][(n - 1) / 2];

  return 0;
}
```









# 线性DP

## 什么是 DP（动态规划）

DP（动态规划）全称 Dynamic Programming，是运筹学的一个分支，是一种将复杂问题分解成很多**重叠的子问题**，并通过**子问题的解得到整个问题的解**的算法

在动态规划中有一些概念： 

状态：就是形如 `dp[i][j] = val` 的取值，其中 i，j 为下标，也是**用于描述、确定状态所需的变量**，val 为状态值

状态转移：状态与状态之间的转移关系，一般可以表示为一个数学表达式，**转移方向决定迭代或递归方向**

最终状态：也就是题目所求的状态，最后的答案



## 动态规划的分析步骤

1. 确定状态，一般为 “到第 i 个为止，xx 为 j（xx 为 k）的方案数 / 最小代价 / 最大价值”，可以根据数据范围和复杂度来推理
2. 确定状态转移方程，即**从已知状态得到新状态的方法**，并确保按照这个方向一定可以正确地得到最终状态                                            根据状态转移的方向来决定使用迭代法还是递归法（记忆化）
3. 确定最终状态并输出



## lanqiaoOJ 1536 简单数字三角形

<img src="D:\Skills\knowledge\assets\image-20261231165022099.png" alt="image-20261231165022099" style="zoom:60%;" /><img src="D:\Skills\knowledge\assets\image-20261231165054618.png" alt="image-20261231165022099" style="zoom:60%;" />



### 思路

设状态
$$
\boldsymbol{dp[i][j]}
$$
**表示从第 i 行第 j 列的元素往下走的所有路径当中最大的和**

状态转移方程为
$$
\boldsymbol{dp[i][j] = \max(dp[i + 1][j], dp[i + 1][j + 1])}
$$
因为这里需要用下面的状态更新上面的，所以我们应该从下往上进行状态转移

最后输出
$$
\boldsymbol{dp[1][1]}
$$


### 代码

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int dp[N][N], a[N][N]; 

int main()
{
  int n; cin >> n;
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= i; j++) {
      cin >> a[i][j];
    }
  }

  for (int i = n; i >= 1; i--) {
    for (int j = 1; j <= i; j++) {
      dp[i][j] = a[i][j] + max(dp[i + 1][j], dp[i + 1][j + 1]);
    }
  }

  
  cout << dp[1][1];
  return 0;
}
```

