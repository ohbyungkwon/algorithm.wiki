```

package com.company;

import java.io.*;
import java.util.*;

class CustArrList<E>{
    private Object[] list;
    private int size = 0;

    private int minCapital = 10;

    CustArrList(int newCapital){
        if(newCapital < 0){
            throw new IllegalArgumentException("음수 사이즈 불가");
        }

        this.list = new Object[newCapital];
    }

    int size(){
        return this.size;
    }

    Object get(int index){
        if(index >= this.list.length)
            throw new ArrayIndexOutOfBoundsException("INDEX 초과");
        return list[index];
    }

    void add(E element){
        int addedSize = size + 1;
        int calcuatedSize = addedSize;
        if(this.list == new Object[]{}){
            calcuatedSize = Math.max(addedSize, minCapital);
        }

        if(calcuatedSize - list.length > 0){
            grow(calcuatedSize);
        }
        list[size++] = element;
    }

    void grow(int minCapacity) {
        int oldCapacity = list.length;
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        list = Arrays.copyOf(list, newCapacity);
    }

    void remove(int index){
        if(index < 0 || index >= size){
            throw new ArrayIndexOutOfBoundsException("INDEX 초과");
        }

        int remainLen = size - index - 1;
        if(remainLen > 0)
            System.arraycopy(list, index + 1, list, index, remainLen);
        list[--size] = null;
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        CustArrList<Integer> list = new CustArrList<>(0);

        list.add(1);
        list.add(2);
        list.add(3);
        list.add(4);
        list.add(5);

        list.remove(4);

        for(int i = 0; i < list.size(); i++){
            System.out.println(list.get(i));
        }

        ArrayList<Integer> list2 = new ArrayList<>(5);
        System.out.println(list2.size());
        list2.add(1);
        list2.add(2);
        list2.add(3);
        list2.add(4);
        list2.add(5);

        list2.remove(4);
        for(int i = 0; i < list2.size(); i++){
            System.out.println(list2.get(i));
        }
    }
}


```