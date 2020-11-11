# dp3
## 공통문제 - 등굣길
https://programmers.co.kr/learn/courses/30/lessons/42898?language=python3

```
def solution(m, n, puddles):
    answer = 0
    #외곽지역을 None로 설정
    memo=[[0 if i !=0 else None for i in range(m+1)] for j in range(n+1)] 
    for i in range(len(memo[0])): 
        memo[0][i] = None
    memo[1][1] = 1 #집       
    for i in puddles: #웅덩이 None로 설정'
        memo[i[1]][i[0]] = None
    # 윗칸과 왼쪽칸까지의 최적 경로의 수 합이 현재칸까지의 최적 경로의 수   
    for k in range(1,n+1):
        for j in range(1,m+1):
            if memo[k][j] is None: #웅덩이를 만났을때    
                continue
            if memo[k][j-1] is None and memo[k-1][j] is None: #윗쪽과 왼쪽이 None라면 현재칸도 None
                memo[k][j] is None
            elif memo[k-1][j] is None: #위쪽칸이 None일때 왼쪽칸이 현재칸의 경로의 수
                memo[k][j] =memo[k][j-1]
            elif memo[k][j-1] is None: #왼쪽칸이 None일때 위쪽칸이 현재칸의 경로의 수
                memo[k][j] =memo[k-1][j]
            else:
                memo[k][j] = memo[k-1][j] + memo[k][j-1] # 현재칸의 경로 = 윗칸과 왼쪽칸까지의 최적 경로의 수 합
    return memo[-1][-1] % 1000000007
```

## 개인문제 - 단어 수학
https://www.acmicpc.net/problem/1339

```
wordNum = input()
word = []
for i in range(int(wordNum)):
    temp = input()
    word.append(list(temp))
number = [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
 
charDic = {}
for i in range(len(word)):
    for j in range(len(word[i])):
        if word[i][j] not in charDic:
            charDic[word[i][j]] = pow(10, len(word[i])-j-1)
        else:
            charDic[word[i][j]] += pow(10, len(word[i])-j-1)
 
keyList = list(charDic.keys())
for i in range(len(keyList)-1):
    big = i
    for j in range(len(keyList)-i-1):
        if charDic[keyList[j]] < charDic[keyList[j+1]]:
            keyList[j], keyList[j+1] = keyList[j+1], keyList[j]
 
result = 0
for i in keyList:
    result += number.pop(0) * charDic[i]
 
print(result)

```