### 예시 1: 배열에서 사용
```tsx
import { flatMap } from 'mori-ts';

const iter = flatMap(a => [a, a * 2], [1, 2, 3]);
console.log([...iter]); // 출력: [1, 2, 2, 4, 3, 6]
```

### 예시 2: 빈 배열에서 사용
```tsx
import { flatMap } from 'mori-ts';

const iter = flatMap(a => [a, a * 2], []);
console.log([...iter]); // 출력: []
```

### 예시 3: 프라미스를 포함한 배열에서 사용
```tsx
import { flatMap } from 'mori-ts';

const iter = flatMap(a => [a, a * 2], await Promise.resolve([1, 2, 3]));
console.log([...iter]); // 출력: [1, 2, 2, 4, 3, 6]
```

### 예시 4: 파이프라인과 함께 사용
```tsx
import { pipe, toArray, flatMap, toAsync } from 'mori-ts';

const iter = [1, 2, 3];

const res = pipe(
  iter,
  flatMap(a => [[[a]], [[[[[[a * 2]]]]]]]),
  toArray,
); // 출력: [1, 2, 2, 4, 3, 6]

const res2 = await pipe(
  iter,
  toAsync,
  flatMap(a => [[[a]], [[[[[[a * 2]]]]]]]),
  toArray,
); // 출력: [1, 2, 2, 4, 3, 6]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/flat-map/flat-map.spec.ts