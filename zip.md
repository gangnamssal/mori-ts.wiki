### 예시 1: 기본 사용법
```tsx
import { zip } from 'mori-ts';

const result = zip([1, 2, 3], ['a', 'b', 'c']);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```

### 예시 2: Promise와 함께 사용
```tsx
const iter1 = Promise.resolve([1, 2, 3]);
const iter2 = ['a', 'b', 'c'];
const result = zip(await iter1, iter2);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```