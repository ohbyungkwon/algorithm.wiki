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

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.StringTokenizer;
public class Main {
	public static void main(String[] args) throws IOException {
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		int cnt = Integer.parseInt(br.readLine());

		int nums[] = new int[cnt];
		List<Integer> dp = new ArrayList<>();
		StringTokenizer st = new StringTokenizer(br.readLine());
		for(int i = 0; i < cnt; i++) {
			nums[i] = Integer.parseInt(st.nextToken());
		}
		
		
		for(int i = 0; i < cnt; i++) {
			if(dp.size() == 0 || dp.get(dp.size() - 1) < nums[i]) {
				dp.add(nums[i]);
			}else {
				//int idx = Arrays.binarySearch(dp.toArray(), nums[i]);
				//dp.set(idx, nums[i]); -> 백준에서 컴파일 에러남.
				int start = 0;
				int end = dp.size();
				while(start <= end) {	
					int mid = (start + end) / 2;
					int midValue = dp.get(mid);
					
					if(midValue < nums[i]) {
						start = mid + 1;
					}
					else if(midValue >= nums[i]) {
						end = mid - 1;	
					}
				}
				dp.set(start, nums[i]);
			}
		}
		
		System.out.println(dp.size());
	}
}


```


## 개인문제 - RGB거리

```

package com.company;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.StringTokenizer;

public class Main {
    public static void main(String[] args) throws IOException {

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int cnt = Integer.parseInt(br.readLine());

        int nums[][] = new int[cnt][3];
        int dp[][][] = new int[cnt][3][3];
        int min = 1000000;
        for (int i = 0; i < cnt; i++) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            for (int j = 0; j < 3; j++) {
                nums[i][j] = Integer.parseInt(st.nextToken());
                for(int k = 0; k < 3; k++) {
                    dp[i][j][k] = min;
                }
            }
        }

        for(int i = 0; i < 3; i++){
            for(int j = 0; j < 3; j++) {
                dp[0][i][j] = nums[0][j];
            }
        }

        for (int i = 1; i < cnt; i++) {//행
            for (int j = 0; j < 3; j++) {//열
                for (int k = 0; k < 3; k++) {//색
                    int start = dp[i - 1][j][k];
                    if (k == 0) {
                        dp[i][j][1] = Math.min(dp[i][j][1], start + nums[i][1]);
                        dp[i][j][2] = Math.min(dp[i][j][2], start + nums[i][2]);
                    } else if (k == 1) {
                        dp[i][j][0] = Math.min(dp[i][j][0], start + nums[i][0]);
                        dp[i][j][2] = Math.min(dp[i][j][2], start + nums[i][2]);
                    } else if (k == 2) {
                        dp[i][j][0] = Math.min(dp[i][j][0], start + nums[i][0]);
                        dp[i][j][1] = Math.min(dp[i][j][1], start + nums[i][1]);
                    }
                }
            }
        }

        for (int j = 0; j < 3; j++) {
            for (int k = 0; k < 3; k++) {
                min = Math.min(min, dp[cnt-1][j][k]);
            }
        }

        System.out.println(min);
    }
}

```

