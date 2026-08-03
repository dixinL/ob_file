---
source: https://blog.csdn.net/qq_41280600/article/details/103093116
---
## 一、介绍

什么是邻接矩阵呢？所谓邻接矩阵存储结构就每个顶点用一个一维数组存储边的信息，这样所有点合起来就是用矩阵表示图中各顶点之间的邻接关系。所谓矩阵其实就是二维数组。

对于有 n个顶点的图 G=(V,E) 来说，我们可以用一个 n×n 的矩阵 A来表示 G 中各顶点的相邻关系，如果 vi和 vj 之间存在边（或弧），则 A\[i\]\[j\]=1，否则 A\[i\]\[j\]=0=0。下图为有向图 G 对应的邻接矩阵：
![](./_resources/(1条消息)_邻接矩阵_xiaoxiaoh的博客-CSDN博客_邻接矩阵/20191115222221747.png)\---- ![](./_resources/(1条消息)_邻接矩阵_xiaoxiaoh的博客-CSDN博客_邻接矩阵/20191115222230339.png) 

## 二、不带权图

4 5
1 2
1 3
1 4
2 4
4 3

有向图：

#include <cstdio>
const int N \= 1005;
int g\[N\]\[N\];
int main() {
    int n, m; _//n个点 m条边_
    scanf("%d%d", &n, &m);
    int u, v; _//表示2个点u--->v_
    for (int i \= 0; i < m; i++) {
        scanf("%d%d", &u, &v);
        g\[u\]\[v\] \= 1;_//有向图 u-->v_
    }
    _//输出_
    for (int i \= 1; i <= n; i++) {
        for (int j \= 1; j <= n; j++) {
            printf("%d", g\[i\]\[j\]);
        }
        printf("\\n");
    }
    return 0;
}

无向图：

#include <cstdio>
const int N \= 1005;
int g\[N\]\[N\];
int main() {
    int n, m; _//n个点 m条边_
    scanf("%d%d", &n, &m);
    int u, v; _//表示2个点u--->v_
    for (int i \= 0; i < m; i++) {
        scanf("%d%d", &u, &v);
        _//无向图_
        g\[u\]\[v\] \= 1;
        g\[v\]\[u\] \= 1;
    }
    _//输出_
    for (int i \= 1; i <= n; i++) {
        for (int j \= 1; j <= n; j++) {
            printf("%d", g\[i\]\[j\]);
        }
        printf("\\n");
    }
    return 0;
}

## 三、带权图

![](./_resources/(1条消息)_邻接矩阵_xiaoxiaoh的博客-CSDN博客_邻接矩阵/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.png)

#include <cstdio>
const int N \= 1005;
int g\[N\]\[N\];
int main() {
    int n, m; _//n个点 m条边_
    scanf("%d%d", &n, &m);
    int u, v, w; _//表示2个点u--->v w代表权值_
    for (int i \= 0; i < m; i++) {
        scanf("%d%d%d", &u, &v, &w);
        _//有向图_
        g\[u\]\[v\] \= w;
    }
    _//输出_
    for (int i \= 1; i <= n; i++) {
        for (int j \= 1; j <= n; j++) {
            printf("%d ", g\[i\]\[j\]);
        }
        printf("\\n");
    }
    return 0;
}
