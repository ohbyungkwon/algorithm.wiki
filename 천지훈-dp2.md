# DP

## 공통문제 - LCS

```
#include<cstdio>
#include<algorithm>
using namespace std;
char s1[1002], s2[1002];
int dp[1001][1001], i, j;
int main() {
    scanf("%s %s", s1 + 1, s2 + 1);
    for (i = 1; s1[i]; i++)
        for (j = 1; s2[j]; j++)
            dp[i][j] = max({ dp[i][j - 1], dp[i - 1][j],
                             dp[i - 1][j - 1] + (s1[i] == s2[j]) 
                           });
    printf("%d", dp[i - 1][j - 1]);
    return 0;
}

```


## 공통문제 - LIS

```
#include <iostream>
#include <algorithm>
using namespace std;
 
int main(){
    
    int n,length=1;
    cin>>n;
    
    int A[1000]={0};
    int dp[1000]={0};
    
    for(int i=0;i<n;i++)
        scanf("%d",&A[i]);
    
    dp[0]=1;
 
    for(int i=1;i<n;i++){
        
        dp[i]=1; //각 자리의 숫자 길이를 1로
        
        for(int j=0;j<i;j++){
            if(A[i]>A[j] && dp[i]<dp[j]+1){ //비교할 때 dp[j]+1로
                dp[i]=dp[j]+1;
            }
        }
        length=max(length,dp[i]);
    }
 
    
    cout<<length<<endl;
    return 0;
}

```


## 개인문제 - RGB거리

```
#include <iostream>
#include <algorithm>
using namespace std;

int main()
{
	int d[1001][3] = { 0, };
	int cost[1001][3] = { 0, };
	int iInput = 0;

	cin >> iInput;
	for (int i = 1; i <= iInput; ++i)
	{
		cin >> cost[i][0] >> cost[i][1] >> cost[i][2];
	}
	for (int i = 1; i <= iInput; ++i)
	{
		d[i][0] = cost[i][0] + min(d[i - 1][1], d[i - 1][2]);
		d[i][1] = cost[i][1] + min(d[i - 1][0], d[i - 1][2]);
		d[i][2] = cost[i][2] + min(d[i - 1][0], d[i - 1][1]);
	}
	
	cout << min(d[iInput][0],min(d[iInput][1], d[iInput][2]) ) << endl;

	return 0;

}
```

