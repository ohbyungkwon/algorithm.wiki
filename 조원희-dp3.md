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

## 개인문제 - 여행 가자
https://www.acmicpc.net/problem/1976

C++ 풀이
```
#include<iostream>
#include<vector>
using namespace std;

int main()
{
	cin.sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int N, M; cin >> N >> M;
	bool arr[200][200];
	for (int i = 0; i < N; i++)
		for (int j = 0; j < N; j++)
			cin >> arr[i][j];
	for (int i = 0; i < N; i++)
		arr[i][i] = 1;
	for (int k = 0; k < N; k++)
		for (int i = 0; i < N; i++)
			for (int j = 0; j < N; j++)
				if (arr[i][k] && arr[k][j])
					arr[i][j] = 1;

	vector<int> v;
	for (int i = 0; i < M; i++)
	{
		int a; cin >> a;
		v.push_back(a-1);
	}
	for (int i = 0; i < v.size() - 1; i++)
	{
		if (!arr[v[i]][v[i + 1]])
		{
			cout << "NO" << '\n';
			return 0;
		}
	}
	cout << "YES" << '\n';
	return 0;
}
```
python 풀이
```
N=int(input())
M=int(input())
arr=[[0 for _ in range(N)] for _ in range(N)]
for i in range(N):
    a=list(map(int,input().split()))
    for j in range(N):
        if i==j:
            arr[i][j]=1
        else:
            arr[i][j]=a[j]

for k in range(N):
    for i in range(N):
        for j in range(N):
            if arr[i][k]==1 and arr[k][j]==1:
                arr[i][j]=1

c=0
v=list(map(int,input().split()))
for i in range(len(v)-1):
    if arr[v[i]-1][v[i+1]-1]==0:
        print("NO")
        c=1
        break

if c==0:
    print("YES")
```