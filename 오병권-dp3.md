# DP

## 공통문제 - 등굣길

```

import java.util.Arrays;

class Solution {
    public int solution(int m, int n, int[][] puddles) {
        int[][] map = new int[n][m];
        for(int j = 0; j < puddles.length; j++) {
            map[puddles[j][1] - 1][puddles[j][0] - 1] = -1;
        }
        
        map[0][0] = 1;
        for(int i = 0; i < n; i++) {
            for(int j = 0; j < m; j++) {
                if(map[i][j] == -1) {
                    map[i][j] = 0;
                    continue;
                }
                if(i != 0)
                    map[i][j] += map[i - 1][j] % 1000000007;
                if(j != 0)
                    map[i][j] += map[i][j - 1] % 1000000007;
            }
        }
        
        int answer = map[n-1][m-1] % 1000000007;
        return answer;
    }
}

```



## 개인문제 - 기능개발

```
package com.company;

import java.io.IOException;
import java.util.*;

public class Main {
    private static int[] progresses = {93, 30, 55};
    private static int[] speeds = {1, 30, 5};

    private static int[] sol() {
        List<Integer> result = new ArrayList<Integer>();

        int std = 0;
        int cnt = 0;
        while(std < progresses.length){
            if(progresses[std] >= 100){//배포 가능할 때
                int skipCnt = 1;//이미 하나는 배포 가능
                for(int i = std + 1; i < progresses.length; i++){
                    progresses[i] += speeds[i] * cnt;
                }//다른 프로그램 작업량 업데이트

                for(int i = std + 1; i < progresses.length; i++){
                    if(progresses[i] >= 100) skipCnt++;//다른 배포 가능한 작업 카운트
                    else break;
                }

                std += skipCnt;
                cnt = 0;
                result.add(skipCnt);
            } else {
                progresses[std] += speeds[std];
                cnt++;
            }
        }
        return result.stream().mapToInt(Integer::intValue).toArray();
    }

    public static void main(String[] args) throws IOException {
        sol();
    }
}

```

## 개인문제 - 전화번호부 목록

```

package Main;

import java.io.IOException;

public class Main {
	public static Boolean sol(String[] strArr) {
		for(int i = 0; i < strArr.length - 1; i++) {
			int stdCode = strArr.hashCode();
			int len = strArr.length;
			
			for(int j = i + 1; j < strArr.length; j++) {
				if(strArr[j].length() >= len && (strArr[j].substring(0, len).hashCode()) == stdCode) {
					return false;
				}else if(strArr[j].length() < len && strArr[i].substring(0, strArr[j].length()).hashCode() == strArr[j].hashCode()) {
					return false;
				}
			}
		}
		return true;	
	}
	public static void main(String[] args) throws IOException {
		//["119", "97674223", "1195524421"]
		String[] strArr = {"119", "97674223", "1195524421"};
		System.out.println(sol(strArr));
	}
}


```
