# dp3
## 공통문제 - 등굣길
```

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
    vector<int> movesCnt(30);
    stack<int> outputs;
    int answer = 0;
    int idx = 0;
    int j = 0;
    int pick = 0;
    //int a = movesCnt[30];

    for(int i=0; i<moves.size(); i++){
        idx = moves[i]-1;
        j = movesCnt[idx];
        pick = board[i][j];
        if(pick==0)
            continue;
        if(outputs.empty()==0 && pick==outputs.top()){
            outputs.pop();
            answer+=2;
        }else{
            outputs.push(pick);    
        }
        movesCnt[idx]++;
    }
    return answer;
}
```