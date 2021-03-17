```java	

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

class AB{
    private int a;
    private int b;
    public AB(int a, int b){
        this.a = a;
        this.b = b;
    }
    public int getA(){
        return this.a;
    }
    public int getB(){
        return this.b;
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        // Init
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int k = Integer.parseInt(br.readLine());

        AB dp[] = new AB[k + 1];
        dp[0] = new AB(1, 0);
        dp[1] = new AB(0, 1);

        for(int i = 2; i < k + 1; i++){
            dp[i] = new AB(dp[i - 1].getA() + dp[i - 2].getA(),
                    dp[i - 1].getB() + dp[i - 2].getB());
        }

        System.out.println(dp[k].getA() + " " + dp[k].getB());
    }
}

```