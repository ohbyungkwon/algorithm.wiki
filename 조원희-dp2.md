# dp2
## 공통문제 - LCS
https://www.acmicpc.net/problem/9251

C++ 풀이
```
#include<iostream>
#include<algorithm>
using namespace std;
int table[1001][1001] = { 0 };

int main()
{
	cin.sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	string s1, s2; cin >> s1 >> s2;
	for (int i = 0; i < s1.size(); i++)
	{
		for (int j = 0; j < s2.size(); j++)
		{
			if (s1[i] == s2[j])
				table[i + 1][j + 1] = table[i][j] + 1;
			else
				table[i + 1][j + 1] = max(table[i + 1][j], table[i][j + 1]);
		}
	}
	cout << table[s1.size()][s2.size()] << '\n';

	return 0;
}
```

python 풀이
```
s1 = list(' '+input())
s2 = list(' '+input())

s1_len=len(s1)
s2_len=len(s2)
table = [[0 for _ in range(s2_len)] for _ in range(s1_len)]

for i in range(1,s1_len):
    for j in range(1,s2_len):
        if s1[i]==s2[j]:
            table[i][j]=table[i-1][j-1]+1
        else:
            table[i][j]=max(table[i-1][j],table[i][j-1])

print(table[s1_len-1][s2_len-1])
```

## 공통문제 - 가장 긴 증가하는 부분 수열 2
https://www.acmicpc.net/problem/12015

C++ 풀이
```
#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;

int main()
{
	cin.sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int N; cin >> N;
	vector<int> v;
	for (size_t i = 0; i < N; i++)
	{
		int a; cin >> a;
		if (v.empty() || v[v.size() - 1] < a)
			v.push_back(a);
		else
		{
			int index = lower_bound(v.begin(), v.end(), a)-v.begin();
			v[index] = a;
		}
	}
	cout << v.size() << '\n';
	return 0;
}
```
python 풀이
```
n=int(input())
data=list(map(int,input().split()))

result=[]

def lowerBound(start, end, key):
    while start < end:
        mid = (start + end) // 2
        if result[mid] == key:
            end = mid
        elif key < result[mid]:
            end = mid
        elif result[mid] < key:
            start = mid + 1
    return end

for i in range(n):
    if result ==[] or result[-1]<data[i]:
        result.append(data[i])
    else:
        idx=lowerBound(0,len(result),data[i])
        result[idx]=data[i]

print(len(result))
```

## 개인문제 - 이친수
https://www.acmicpc.net/problem/2193

C++ 풀이
```
#include<iostream>
using namespace std;
int main()
{
	cin.sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int N; cin >> N;
	long long arr[91] = { 0 };
	arr[1] = 1; arr[2] = 1;
	for (int i = 3; i <= N; i++)
		arr[i] = arr[i - 1] + arr[i - 2];
	cout << arr[N] << '\n';
	return 0;
}
```
python 풀이
```
n=int(input())
arr=[0 for _ in range(91)]
arr[1]=1
arr[2]=1
for i in range(3, n+1):
    arr[i]=arr[i-1]+arr[i-2]
print(arr[n])
```