# Chapter 1
## 基本知识点
1. 机考里一般用 #include <bits/stdc++.h>, 工程项目里千万不要使用！！
2. 机考直接用"using namespace std;",工程项目里不要直接使用
3. int -> 10^9, long long -> 10^18, 指定整型常量为long long时，后加LL,机考一般直接用long long
4. INT_MAX, INT_MIN
5. 科学计数法 double a = -2e3, (-2000)
6. 求 2 的次幂数：2^a = 1 << a;
   乘或除 2 的次方： num << a,相当于乘 2^a, num >> a, 相当于除 2^a;
   求临近的自然数：x xor 1 (奇数减1,偶数加1）
7. while(cin>>n),到达文件尾部返回假
### 完全使用C++替代C的几点注意事项：
  1) 使用代码 "ios::sync_with_stdio(false);" 取消C++输入输出流和stdio流的同步；
  2) 使用代码 "cin.tie(0);" 解除cin和cout的绑定;
  3) 使用 "\n" 换行，不要使用endl和 flush

## 机考代码基本模板
```
#include <bits/stdc++.h>
using namespace std;
using gg = long long;
int main() {
   ios::sync_with_stdio(false);
   cin.tie(0);
   // 要执行的代码
   return 0;
}
```