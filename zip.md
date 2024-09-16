### 예시 1: 기본 사용법
```tsx
import { zip } from 'mori-ts';

const result = zip([1, 2, 3], ['a', 'b', 'c']);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```

### 예시 2: Promise와 함께 사용
```tsx
import { zip } from 'mori-ts';

const iter1 = Promise.resolve([1, 2, 3]);
const iter2 = ['a', 'b', 'c'];
const result = zip(await iter1, iter2);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```

### 예시 3: 길이가 다른 배열
```tsx
import { zip } from 'mori-ts';

const result1 = zip([1, 2, 3], ['a', 'b']);
// 결과: [[1, 'a'], [2, 'b']]

const result2 = zip([1, 2], ['a', 'b', 'c']);
// 결과: [[1, 'a'], [2, 'b']]
```

### 예시 4: 비동기 iterable 사용
```tsx
import { zip } from 'mori-ts';

const iter1 = toAsync([1, 2, 3]);
const iter2 = toAsync(['a', 'b', 'c']);
const result = zip(iter1, iter2);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```

### 예시 5: 파이프라인과 함께 사용
```tsx
import { zip } from 'mori-ts';

const iter1 = [1, 2, 3];
const iter2 = ['a', 'b', 'c'];

const res = pipe(iter2, zip(iter1), toArray);
// 결과: [[1, 'a'], [2, 'b'], [3, 'c']]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/zip/zip.spec.ts