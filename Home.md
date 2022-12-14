# 問題:Uva 674 
## 題意:給定金額n，有50,25,10,5,1這五種幣值，共有幾種不同找錢法
![image](https://user-images.githubusercontent.com/46275486/207523825-24b713f0-675a-4f45-9e1a-49122528588b.png)

CODE:
```
#include <cstdio>
#include <algorithm>
using namespace std;
int method[10000] = {0};
int cent[5] = {1, 5, 10, 25, 50};
int main()
{
    method[0] = 1;//找0元有1種方法
    for (int i = 0; i < 5; ++i) {//找1、5、10、25、50的方法
        for (int j = 0; j + cent[i] <= 7490; ++j)//每個幣值找出的方法
            method[j+cent[i]] += method[j];//方法數相加
    }
    int n;
    while (scanf("%d", &n) != EOF)
        printf("%d\n", method[n]);
}
```
這題會使用到演算法:動態規劃:(DP)，以前學的時候還幫他取了 depression poin的別稱哈哈(
概念就是將找1源的方法+加上5元的方法+加上10元的方法+25元的方法+50元的方法
我是參考這篇文章去做的:
[DP教學](https://mycollegenotebook.medium.com/%E6%BC%94%E7%AE%97%E6%B3%95-%E5%8B%95%E6%85%8B%E8%A6%8F%E5%8A%83-dp-2-86d9a740791)