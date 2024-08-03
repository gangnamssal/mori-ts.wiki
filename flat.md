### 예시 1: 배열에서 사용
```tsx
import { flat } from 'mori-ts';

const iter = flat([[1], [2], [3]]);
console.log([...iter]); // 출력: [1, 2, 3]
```

### 예시 2: 문자열 배열에서 사용
```tsx
import { flat } from 'mori-ts';

const iter = flat([['1'], ['b'], ['c']]);
console.log([...iter]); // 출력: ['1', 'b', 'c']
```

### 예시 3: 다양한 깊이의 배열에서 사용
```tsx
import { flat } from 'mori-ts';

const iter = flat([[[1]], [2, 3], [4, [5]], [6]]);
console.log([...iter]); // 출력: [1, 2, 3, 4, 5, 6]
```

### 예시 4: 비동기 iterable에서 사용
```tsx
import { flat } from 'mori-ts';

const items = [[[1]], [2], [3]];

const res = flat(
  (async function* () {
    for (const item of items) {
      yield item;
    }
  })(),
);

res.next().then(console.log); // 출력: { done: false, value: 1 }
res.next().then(console.log); // 출력: { done: false, value: 2 }
res.next().then(console.log); // 출력: { done: false, value: 3 }
res.next().then(console.log); // 출력: { done: true, value: undefined }
```

### 예시 5: 파이프라인과 함께 사용하기
```tsx
import { pipe, toAsync, toArray, flat } from 'mori-ts';

const iter = [[1], [2], [3]];
const iter2 = [Promise.resolve([1]), Promise.resolve([2]), Promise.resolve([3])];

const res = pipe(iter, flat, toArray);
res.then(console.log); // 출력: [1, 2, 3]

const res2 = pipe(iter2, toAsync, flat, toArray);
res2.then(console.log); // 출력: [1, 2, 3]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/flat/flat.spec.ts