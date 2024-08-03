### 예시 1: 기본 사용법
```tsx
import { some } from 'mori-ts';

const arr = [1, 2, 3, 4, 5];
const result = some(item => item > 3, arr);
console.log(result); // true
```

### 예시 2: 비동기 iterable 처리
```tsx
import { some } from 'mori-ts';

async function* asyncIterable() {
  yield 1;
  yield 2;
  yield 3;
  yield 4;
  yield 5;
}

const result = await some(item => item > 3, asyncIterable());
console.log(result); // true
```

### 예시 3: 파이프라인과 함께 사용하기
```tsx
import { pipe, map, filter, some } from 'mori-ts';

const result = pipe(
  [1, 2, 3, 4, 5],
  map(item => item * 2),
  filter(item => item > 5),
  some(item => item > 10)
);

console.log(result); // false
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/some/some.spec.ts