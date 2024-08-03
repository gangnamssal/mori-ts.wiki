### 예시 1: 두 인수를 더하는 함수

```tsx
import { curry } from 'mori-ts';

// 두 인수를 더하는 함수
const add = curry((a: number, b: number) => a + b);

// 첫 번째 인수 1을 미리 제공하여 부분 적용 함수 생성
const addOne = add(1);

// 두 번째 인수 2를 제공하여 최종 결과 계산
const result = addOne(2);

console.log(result); // 출력: 3
```

### 예시 2: 세 인수를 더하는 함수

```tsx
import { curry } from 'mori-ts';

// 세 인수를 더하는 함수
const add = curry((a: number, b: number, c: number) => a + b + c);

// 첫 번째 인수 1을 미리 제공하여 부분 적용 함수 생성
const addOne = add(1);

// 두 번째 인수 2를 제공하여 부분 적용 함수 생성
const addTwo = addOne(2);

// 세 번째 인수 3을 제공하여 최종 결과 계산
const result = addTwo(3);

console.log(result); // 출력: 6
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/curry/curry.spec.ts