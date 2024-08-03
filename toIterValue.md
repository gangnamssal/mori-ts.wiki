### 예시 1: 기본 사용법
```tsx
import { toIterValue } from 'mori-ts';

const iter = [1, 2, 3];
const res = map(x => x * 2, iter);

console.log(toIterValue(res)); // 2
console.log(toIterValue(res)); // 4
console.log(toIterValue(res)); // 6
```

### 예시 2: 비동기 iterable 처리
```tsx
import { map, toAsync, toIterValue } from 'mori-ts';

const iter = [1, 2, 3];
const res = toAsync(map(x => x * 2, iter));

console.log(await toIterValue(res)); // 2
console.log(await toIterValue(res)); // 4
console.log(await toIterValue(res)); // 6
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/to-iter-value/to-iter-value.spec.ts