# DP

## 공통문제 - 암호코드

<pre>
<code>
package com.company;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Main {
    static final int maxLength = 50000;

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String code = br.readLine();
        int size = code.length();
        if(size == 0 || size > maxLength || code.charAt(0) == '0') {
            System.out.println("0");
            return;
        }
        int dp[] = new int[size + 1];
        dp[0] = 1;

        for(int i = 1; i < size + 1; i++){
            int single = 0;
            int multi = 0;
            if(code.charAt(i-1) > '0' && code.charAt(i-1) <= '9'){
                single = dp[i-1];
            }
            if(i > 1){
                int num = Integer.parseInt(code.substring(i-2, i));
                if( num >= 10 && num <= 26){
                    multi = dp[i-2];
                }
            }

            dp[i] = (single + multi) % 1000000;
        }

        System.out.println(dp[size]);
        return;
    }
}
</code>
</pre>

***

