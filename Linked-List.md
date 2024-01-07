## 📖 연결 리스트(Linked List) 의 개념
1. index를 사용하는 배열과 달리 **연결(link)을 이용**해 구현한 리스트 
2. 값들이 서로 연결되어 있다. (노드들의 연결을 의미)

3. Node = Date Field + Link Field
> Data Field = 노드의 실제 값이 저장된 곳 <br>
Link Field = 다음 노드의 주소가 저장된 곳 <br>
HEAD = 첫번째 노드 <br> 
TAIL = 마지막 노드

<br>

<img width="505" alt="스크린샷 2024-01-07 오후 4 43 36" src="https://github.com/DonggyunKim00/baekjoon-solved/assets/110156792/5c25dad0-42ea-4c4a-ae18-01c98c64694a">

출처 : https://valueengine.tistory.com/6

## 🛠️ Tip
> 노드의 삭제, 추가가 용이하기 때문에 리스트의 구조적인 변화가 많다면, 연결리스트 사용을 지향한다.

> 리스트의 구조에 따라 단일 연결리스트, 이중 연결리스트 두가지로 나뉜다.
>> 1.단일 연결리스트 : 노드의 구조 = data + link(next) , 다음 노드의 주소만 가진다. <br>
2.이중 연결리스트 : 노드의 구조 = link(prev) + data + link(next), 이전,다음 노드의 주소를 전부 가진다.<br>
3.원형 연결리스트 : 이중 연결리스트에서 마지막 노드가 첫번째 노드를 가리킨다.

<br>

<img width="680" alt="스크린샷 2024-01-07 오후 5 54 00" src="https://github.com/DonggyunKim00/baekjoon-solved/assets/110156792/6f1771bc-99e0-4083-88d2-c74a68012ea8">

출처: https://carrotweb.tistory.com/197

## 🚀 문제풀이

### [백준 2164 카드2](https://www.acmicpc.net/problem/2164)
```
const fs = require("fs");

const filePath = process.platform === "linux" ? "/dev/stdin" : "input.txt";
const input = Number(fs.readFileSync(filePath, "utf8").toString().trim());

class Node {
  constructor(data) {
    this.prev = null;
    this.data = data;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
    this.tail = null;
    this.length = 0;
  }

  addNodeLast(data) {
    const newNode = new Node(data);
    if (!this.head) {
      this.head = newNode;
      this.tail = newNode;
    } else {
      this.tail.next = newNode;
      newNode.prev = this.tail;
      this.tail = newNode;
    }
    this.length++;
  }

  deleteHead() {
    if (this.head === null) {
      return;
    }
    if (this.head.next !== null) {
      this.head.next.prev = null;
    }
    this.head = this.head.next;
    this.length--;
  }
  getHead() {
    return this.head.data;
  }
  getSize() {
    return this.length;
  }
}

const logic = () => {
  const linkedList = new LinkedList();

  for (let i = 1; i <= input; i++) {
    linkedList.addNodeLast(i);
  }
  while (linkedList.getSize() > 1) {
    linkedList.deleteHead();
    const head = linkedList.getHead();
    linkedList.deleteHead();

    linkedList.addNodeLast(head);
  }

  console.log(linkedList.getHead());
};
```

<br>

> 참고1: https://carrotweb.tistory.com/197 <br>
> 참고2: https://valueengine.tistory.com/6