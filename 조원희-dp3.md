# dp3
## 공통문제 - 등굣길
https://programmers.co.kr/learn/courses/30/lessons/42898?language=python3

C++ 풀이
```
#include <string>
#include <vector>

using namespace std;

int solution(int m, int n, vector<vector<int>> puddles) {
    long long arr[101][101]={0};
    for(int i=0;i<puddles.size();i++)
        arr[puddles[i][1]][puddles[i][0]]=-1;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
        {
            if(arr[i][j]==-1)
                arr[i][j]=0;
            else if(i==1&&j==1)
                arr[i][j]=1;
            else
                arr[i][j]=(arr[i-1][j]+arr[i][j-1])%1000000007;
        }
    return arr[n][m];
}
```

python 풀이
```
def solution(m, n, puddles):
    arr=[[0 for _ in range(m+1)] for _ in range(n+1)]
    for x in puddles:
        arr[x[1]][x[0]]=-1
    for i in range(1,n+1):
        for j in range(1,m+1):
            if arr[i][j]==-1:
                arr[i][j]=0
            elif i==1 and j==1:
                arr[i][j]=1
            else:
                arr[i][j]=(arr[i-1][j]+arr[i][j-1])%1000000007
    return arr[n][m]
```

## 개인문제 - 

C++ 풀이
```

```
python 풀이
```

```