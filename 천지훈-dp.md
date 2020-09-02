# DP

## 공통문제 - 암호코드

<pre>
<code>
#include <cstring>
#include <cstdio>
int d[5001];
int mod = 1000000;
char s[5002];
int main() {
    scanf("%s",s+1);
    int n = strlen(s+1);
    d[0] = 1;
    for (int i=1; i<=n; i++) {
        int x = s[i] - '0';
        if (1 <= x && x <= 9) {
            d[i] += d[i-1];
            d[i] %= mod;
        }
        if (i==1) {
            continue;
        }
        if (s[i-1] == '0') {
            continue;
        }
        x = (s[i-1]-'0')*10 + (s[i]-'0');
        if (10 <= x && x <= 26) {
            d[i] += d[i-2];
            d[i] %= mod;
        }
    }
    printf("%d\n",d[n]);
    return 0;
}
</code>
</pre>


***


## 개인문제 - 2xn 타일링 (11726)

<pre>
<code>
#include<stdio.h>
#define SZ 1001
 
int ans_square[SZ];
 
void solution(int n) {
    ans_square[1] = 1; ans_square[2] = 2;
    for (int i = 3; i <= n; i++) {
        ans_square[i] = (ans_square[i - 1] + ans_square[i - 2])%10007;
    }
    printf("%d", ans_square[n]);
}
 
int main() {
    int n;
    scanf("%d", &n);
    solution(n);
}
</code>
</pre>

