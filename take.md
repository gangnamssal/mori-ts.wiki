### 예시 1: 기본 사용법
```tsx
import { take } from 'mori-ts';

const arr = [1, 2, 3, 4, 5];
const result = take(3, arr);

console.log([...result]); // [1, 2, 3]
```

### 예시 2: 파이프라인과 함께 사용
```tsx
import { pipe, toArray, toAsync } from 'mori-ts';

const result = pipe([1, 2, 3, 4, 5], take(3), toArray);
console.log(result); // [1, 2, 3]

const result2 = await pipe([1, 2, 3, 4, 5], toAsync, take(3), toArray);
console.log(result2); // [1, 2, 3]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/take/take.spec.ts