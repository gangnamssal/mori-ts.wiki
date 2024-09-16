### 예시 1: 배열에서 사용
```tsx
import { every } from 'mori-ts';

const arr = [1, 2, 3];
const result = every(x => x > 0, arr);

console.log(result); // 출력: true
```

### 예시 2: 비동기 배열에서 사용
```tsx
import { toAsync, every } from 'mori-ts';

const arr = [1, 2, 3];
const result = every(x => x > 0, toAsync(arr));

result.then(console.log); // 출력: true
```

### 예시 3: 파이프라인에서 사용
```tsx
import { pipe, map, every, toAsync } from 'mori-ts';

const arr = [1, 2, 3];

const result = pipe(
  arr,
  map(x => x * 2),
  every(x => x > 0),
);

console.log(result); // 출력: true

const result2 = await pipe(
  arr,
  toAsync,
  map(x => x * 2),
  every(x => x > 0),
);

console.log(result); // 출력: true
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/every/every.spec.ts