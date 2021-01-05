```

package Main;
 
import java.io.*;
import java.util.*;
 
class Node<E>{
	public Node<E> prev;
	public Object value;
	public Node<E> next;
	public Node(Node<E> prev, Object value, Node<E> next) {
		this.prev = prev;
		this.value = value;
		this.next = next;
	}
}
 
class CustLinkedList<E>{
	private int size;
	private Node<E> first;
	private Node<E> last;	
 
	public CustLinkedList() {}
	
	public int size() {
		return this.size;
	}
	
	public void add(E element) {
		addLast(element);
	}
	public void add(int index, E element) {
		if(index > size || index < 0) throw new ArrayIndexOutOfBoundsException();
		if(index == size) addLast(element);
		else {
			Node<E> findedNode = findNode(index);
			Node<E> preNode = findedNode.prev;
			Node<E> newNode = new Node<E>(preNode, element, findedNode);
			
			if(preNode == null) {
				first = newNode;
			} else {
				preNode.next = newNode;
			}
			findedNode.prev = newNode;
		}
		size++;
	}
	public void remove() {
		removeLast();
	}
	public void remove(int index) {
		if(index > size || index < 0) throw new ArrayIndexOutOfBoundsException();
		if(index == size) removeLast();
		else {
			Node<E> findedNode = findNode(index);
			Node<E> preNode = findedNode.prev;
			Node<E> nextNode = findedNode.next;
 
			findedNode.next = null;
			findedNode.value = null;
			
			if(preNode == null) {
				nextNode.prev = null; 
			} else {
				preNode.next = nextNode;
				nextNode.prev = preNode;
			}
		}
		size--;
	}
	public void addLast(E element) {
		Node<E> curLast = last;
		Node<E> newNode = new Node<E>(curLast, element, null);
		last = newNode;
		if(curLast == null) {
			first = newNode;
		}else {
			curLast.next = newNode;
		}
		size++;
	}
	public void addFirst(E element) {
		Node<E> curLast = first;
		Node<E> newNode = new Node<E>(null, element, curLast);
		first = newNode;
		if(curLast == null) {
			last = newNode;
		}else {
			curLast.prev = newNode;
		}
		size++;
	}
	public void removeLast() {
		if(size == 0) throw new ArrayIndexOutOfBoundsException();
		
		Node<E> lastNode = last;
		Node<E> preNode = lastNode.prev;
		last = preNode;
		if(preNode == null) {
			first = null;
		}else {
			preNode.next = null;
		}
		
		lastNode.prev = null;
		lastNode.value = null;
 
		size--;
	}
	public void removeFisrt() {
		if(size == 0) throw new ArrayIndexOutOfBoundsException();
		
		Node<E> fisrtNode = first;
		Node<E> nextNode = fisrtNode.next;
		first = nextNode;
		if(nextNode == null) {
			last = null;
		}else {
			nextNode.prev = null;
		}
		
		fisrtNode.prev = null;
		fisrtNode.value = null;
 
		size--;
	}
	public Node<E> findNode(int index) {
		if(index < (size >> 1)) {
			Node<E> x = first;
			for(int i = 0; i < index; i++) {
				x = x.next;
			}
			return x;
		}else {
			Node<E> x = last;
			for(int i = size-1; i > index; i--) {
				x = x.prev;
			}
			return x;			
		}
	}
	public Object get(int index) {
		return findNode(index).value;
	}
}
 
public class Main {
	public static void main(String[] args) throws IOException {
		LinkedList<Integer> list = new LinkedList<>();
		list.add(0);
		list.add(1);
		list.add(1, 2);
		list.remove(1);
		for(int i = 0; i < list.size(); i++)
			System.out.println(list.get(i));
		
		System.out.println();
		
		CustLinkedList<Integer> list2 = new CustLinkedList<>();
		list2.add(0);
		list2.add(1);
		list2.add(1, 2);
		list2.remove(1);
		for(int i = 0; i < list2.size(); i++)
			System.out.println(list2.get(i));
	}
}


```