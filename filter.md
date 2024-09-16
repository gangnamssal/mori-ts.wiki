### 예시 1: 배열에서 사용
```tsx
import { filter } from 'mori-ts';

const items = [
  { name: 'item 1', value: 1 },
  { name: 'item 2', value: 2 },
  { name: 'item 3', value: 3 },
];

const result = filter(item => item.value === 1, items);

console.log([...result]); // 출력: [{ name: 'item 1', value: 1 }]
```

### 예시 2: 비동기 배열에서 사용
```tsx
import { toAsync, filter } from 'mori-ts';

const items = Promise.resolve([1, 2, 3]);

const result = filter(item => item === 1, await items);

console.log([...result]); // 출력: [1]
```

### 예시 3: 파이프라인과 함께 사용하기
```tsx
import { pipe, toAsync, toArray, filter } from 'mori-ts';

const iter = [1, 2, 3];

const res = await pipe(
  iter,
  toAsync,
  filter(item => item === 1),
  toArray,
); // 출력: [1]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/filter/filter.spec.ts