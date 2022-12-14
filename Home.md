# 問題:Uva 674 
## 題意:給定金額n，有50,25,10,5,1這五種幣值，共有幾種不同找錢法
![image](https://user-images.githubusercontent.com/46275486/207523825-24b713f0-675a-4f45-9e1a-49122528588b.png)

CODE:
`#include <cstdio>`
`#include <algorithm>`
`using namespace std;`
`int method[10000] = {0};`
`int cent[5] = {1, 5, 10, 25, 50};`
`int main()`
`{`
    `// 建表`
    `method[0] = 1;`
    `for (int i = 0; i < 5; ++i) {`
        `for (int j = 0; j + cent[i] <= 7490; ++j)`
            `method[j+cent[i]] += method[j];`
    `}`
    `// input & output`
    `int n;`
    `while (scanf("%d", &n) != EOF)`
        `printf("%d\n", method[n]);`
`}`
