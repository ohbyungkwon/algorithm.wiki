# dp2
## 공통문제 - LCS
https://www.acmicpc.net/problem/9251

```
import sys 

S1 = sys.stdin.readline().strip().upper() 
S2 = sys.stdin.readline().strip().upper() 
len1 = len(S1) 
len2 = len(S2) 
matrix = [[0] * (len2 + 1) for _ in range(len1 + 1)] 

for i in range(1, len1 + 1): 
    for j in range(1, len2 + 1): 
        if S1[i - 1] == S2[j - 1]: 
            matrix[i][j] = matrix[i - 1][j - 1] + 1 
        else: 
            matrix[i][j] = max(matrix[i - 1][j], matrix[i][j - 1]) 
            
print(matrix[-1][-1])


https://suri78.tistory.com/11
```

## 공통문제 - 가장 긴 증가하는 부분 수열 2
https://www.acmicpc.net/problem/12015

```
<최장 증가 부분 수열>
https://namu.wiki/w/%EC%B5%9C%EC%9E%A5%20%EC%A6%9D%EA%B0%80%20%EB%B6%80%EB%B6%84%20%EC%88%98%EC%97%B4

  
import sys
 
N=int(sys.stdin.readline())
A=list(map(int,sys.stdin.readline().split()))
DP=[0]
 
 
 
for i in range(N):
 
    low=0
    high=len(DP)-1
 
 
    while low<=high:#A[i]보다 작거나 같은수중에 제일 큰거 위치 찾기
        mid=(low+high)//2
        if DP[mid]<A[i]:
            low=mid+1
        else:
            high=mid-1
 
    if low>=len(DP):#위치가 배열보다 크다면 넣어준다
        DP.append(A[i])
    else:#해당 위치의 숫자를 바꿔준다.항상 작거나 같은수를 반환하기때문에 비교하지 않아도된다.
        DP[low]=A[i]
 
print(len(DP)-1)
```

## 개인문제 - 포도주 시식
https://www.acmicpc.net/problem/2156

```
n = int(input())
w = [0]
for i in range(n):
    w.append(int(input()))
dp = [0]
dp.append(w[1])
if n > 1:
    dp.append(w[1] + w[2])
for i in range(3, n + 1):
    dp.append(max(dp[i - 1], dp[i - 3] + w[i - 1] + w[i], dp[i - 2] + w[i]))
print(dp[n])
```

## 개인문제 - 쉬운 계단 수
https://www.acmicpc.net/problem/10844

```
n = int(input())
dp = [[0 for i in range(10)] for j in range(101)]
for i in range(1, 10):
    dp[1][i] = 1
for i in range(2, n + 1):
    for j in range(10):
        if j == 0:
            dp[i][j] = dp[i - 1][1]
        elif j == 9:
            dp[i][j] = dp[i - 1][8]
        else:
            dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j + 1]
print(sum(dp[n]) % 1000000000)
```