### 예시 1: 기본 사용법
```tsx
import { toArray } from 'mori-ts';

const iter = [1, 2, 3];
const result = toArray(iter);
console.log(result); // [1, 2, 3]
```

### 예시 2: 비동기 iterable 처리
```tsx
async function* asyncIterable() {
  yield 1;
  yield 2;
  yield 3;
}

const result = await toArray(asyncIterable());
console.log(result); // [1, 2, 3]
```