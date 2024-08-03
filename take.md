### 예시 1: 기본 사용법
```tsx
import { take } from 'mori-ts';

const arr = [1, 2, 3, 4, 5];
const result = take(3, arr);
console.log([...result]); // [1, 2, 3]
```

### 예시 2: 비동기 iterable 처리
```tsx
import { take } from 'mori-ts';

async function* asyncIterable() {
  yield 1;
  yield 2;
  yield 3;
  yield 4;
  yield 5;
}

const result = take(3, asyncIterable());
const values = await toArray(result);
console.log(values); // [1, 2, 3]
```

### 예시 3: 파이프라인과 함께 사용
```tsx
import { pipe, toArray } from 'mori-ts';

const result = pipe([1, 2, 3, 4, 5], take(3), toArray);
console.log(result); // [1, 2, 3]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/take/take.spec.ts