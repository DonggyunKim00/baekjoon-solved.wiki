## 📖 큐(Queue) 의 개념
1. **FIFO(First In First Out)** 의 구조
2. **처음 위치(front)** 와 **마지막의 위치(rear)** 가 중요하다.

<img width="550" alt="스크린샷 2024-01-04 오후 4 35 55" src="https://github.com/DonggyunKim00/baekjoon-solved/assets/110156792/35a68672-c596-4b36-aef9-248f204fa565">

> Enqueue : 큐 맨 뒤에 어떠한 요소를 추가 <br> Dequeue : 큐 맨 앞쪽의 요소를 삭제

## 🛠️ Tip
> shift() === dequeue <br> push() === enqueue


## 🚀 문제풀이

### 백준 11866 요세푸스 순열
```
const [N, K] = readLine().split(" ").map(Number);

let queue = [];

for (let i = 1; i < N + 1; i++) {
  queue.push(i);
}

let result = [];

while (queue.length > 0) {
  for (let i = 0; i < K - 1; i++) {
    queue.push(queue.shift());
  }
  result.push(queue.shift());
}

// 출처: https://zeus2141.tistory.com/128 [코딩공학:티스토리]
```

<br>

> 참고: https://helloworldjavascript.net/pages/282-data-structures.html