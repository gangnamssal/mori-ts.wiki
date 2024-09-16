### 예시 1: 배열에서 요소 가져오기
```tsx
import { reverse } from 'mori-ts'

const result = reverse([1, 2, 3, 4]);

console.log([...result]); // [4, 3, 2, 1]
```

### 예시 2: 파이프라인과 함께 사용하기
```tsx
import { pipe, range, toAsync, map, reverse, toArray } from 'mori-ts'

const result = await pipe(
  range(1, 5),
  toAsync,
  map(a => a * 2),
  reverse,
  toArray
);

console.log(result); // [8, 6, 4, 2]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/reverse/reverse.spec.ts