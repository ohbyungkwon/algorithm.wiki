# dp3
## 공통문제 - 등굣길
```
#include <string>
#include <vector>

using namespace std;

int solution(int m, int n, vector<vector<int>> puddles) {
    int answer = 0;
    int check[101][101] = {0, };
    int visited[101][101] = {0, };
    
    for(int i = 0; i < puddles.size(); i++)
        check[puddles[i][1]][puddles[i][0]] = -1;
    
    visited[1][0] = 1;
    
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            if(check[i][j] == -1)
                visited[i][j] = 0;
            else
                visited[i][j] = (visited[i - 1][j] + visited[i][j - 1]) % 1000000007;
        }
    }
    return visited[n][m];
}
```

## 개인문제 - 크레인 인형뽑기 게임
https://programmers.co.kr/learn/courses/30/lessons/64061

```
#include <string>
#include <vector>
#include <stack> //include stack library

using namespace std;

/*
moves[0]=1
moves[1]=5
...
moves[7]=4

board[0][?]
*/

int solution(vector<vector<int>> board, vector<int> moves) {
    //vector<int> movesCnt(30);
    stack<int> outputs;
    int answer = 0;
    int idx = 0;
    int j = 0;
    int pick = 0;

    for(int i=0; i<moves.size(); i++){
        idx = moves[i]-1;
        //j = movesCnt[idx];

        for(int j=0; j<board.size(); j++){
           pick = board[i][j];
           if(pick==0)
               continue;

           if(outputs.empty()==0 && pick==outputs.top()){
               outputs.pop();
               answer+=2;
           }else{
               outputs.push(pick);    
           }
           board[i][j] = 0; // 해당 pick에 대한 작업이 완료되면 그 칸의 수를 0으로 변경
        }
    }
    return answer;
}
```