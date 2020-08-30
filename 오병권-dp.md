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


## 개인문제 - 가장 긴 감소하는 부분 수열

<pre>
<code>
package com.company;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.StringTokenizer;


public class Main {
    public static void main(String[] args) throws IOException {
        //Init
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int size = Integer.parseInt(br.readLine());

        int num[] = new int[size];
        int dp[] = new int[size];
        StringTokenizer tmp = new StringTokenizer(br.readLine());
        int index = 0 ;
        while(tmp.hasMoreTokens()){
            num[index] = Integer.parseInt(tmp.nextToken());
            dp[index] = 1;
            index++;
        }

        //Logic
        int result = 1;
        for(int i = 0; i < size; i++) {
            for (int j = 0; j < i; j++) {
                //i기준으로 감소시에
                if(num[i] < num[j]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }

                result = Math.max(result, dp[i]);
            }
        }
        System.out.println(result);
    }
}
</code>
</pre>

