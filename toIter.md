### 예시 1: 동기 값과 함께 toIter 사용하기

```tsx
import { toIter } from 'mori-ts';

const value = 1;

// 동기 값을 iterable로 변환합니다.
const result = toIter(value);

console.log(result.next()); // 출력: { value: 1, done: false }
console.log(result.next()); // 출력: { value: undefined, done: true }
```

### 예시 2: 비동기 값과 함께 toIter 사용하기
```tsx
import { toIter } from 'mori-ts';

const asyncValue = Promise.resolve(10);

// 비동기 값을 async iterable로 변환합니다.
const asyncIter = toIter(asyncValue);

console.log(await asyncIter.next()); // 출력: { value: 10, done: false }
console.log(await asyncIter.next()); // 출력: { value: undefined, done: true }
```

### 예시 3: 파이프라인과 함께 사용하기
```tsx
import { pipe, map, find, toIter, compact, toValue, range } from 'mori-ts';

const result = pipe(
  range(1, 10),
  map(x => x * 2),
  find(x => x === 16),
  toIter,
  compact,
  map(x => x + 1),
  toValue
);

console.log(result); // 출력: 17
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/test/to-iter.spec.ts