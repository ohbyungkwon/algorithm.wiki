- 동기화 생략하였음.

```

package com.company;

import java.io.*;
import java.util.*;

class CustStack<E> extends ArrayList<E>{

    CustStack(){ }

    void push(E element){
        this.add(element);
    }

    E pop(){
        E element = this.get(0);
        this.remove(this.size()-1);
        return element;
    }

    E peek(){
        return this.get(0);
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        CustStack<Integer> custStack = new CustStack<>();
        custStack.push(1);
        custStack.push(2);
        custStack.push(3);
        custStack.pop();
        for(int i = 0; i < custStack.size(); i++){
            System.out.println(custStack.get(i));
        }

        System.out.println();

        Stack<Integer> stack = new Stack<>();
        stack.push(1);
        stack.push(2);
        stack.push(3);
        stack.pop();

        for(int i = 0; i < stack.size(); i++){
            System.out.println(stack.get(i));
        }
    }
}

```