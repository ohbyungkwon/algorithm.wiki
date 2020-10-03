# DP

## 공통문제 - LCS

```
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        // Init
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String str1 = br.readLine();
        String str2 = br.readLine();

        int strLen1 = str1.length();
        int strLen2 = str2.length();

        String charSeq1[] = new String[strLen1 + 1];
        String charSeq2[] = new String[strLen2 + 1];
        int dp[][] = new int[strLen1 + 1][strLen2 + 1];

        for(int i = 0; i <= strLen1; i++)
            charSeq1[i] = i == 0 ? "" : str1.substring(i - 1, i);
        for(int i = 0; i <= strLen2; i++)
            charSeq2[i] = i == 0 ? "" : str2.substring(i - 1, i);

        for(int i = 1; i <= strLen1; i++){
            for(int j = 1; j <= strLen2; j++){
                if(charSeq1[i].equals(charSeq2[j])){
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else{
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j-1]);
                }
            }
        }

        System.out.println(dp[strLen1][strLen2]);
    }
}

```


## 공통문제 - LIS

```


```


## 개인문제 - 가장 긴 감소하는 부분 수열

```
```

