### 예시 1: 문자열의 길이 구하기
```tsx
import { length } from 'mori-ts';

const str = "Hello, Mori!";
const result = length(str);
console.log(result); // 출력: 12
```

### 예시 2: 숫자 배열에서 사용
```tsx
import { join } from 'mori-ts';

const result = join('-', [1, 2, 3]);
console.log(result); // 출력: '1-2-3'
```

### 예시 3: 다른 구분자 사용
```tsx
import { join } from 'mori-ts';

const result = join('..', ['a', 'b', 'c']);
console.log(result); // 출력: 'a..b..c'
```

### 예시 4: 파이프라인과 함께 사용
```tsx
import { pipe, range, map, join } from 'mori-ts';

const res = pipe(range(1, 4), map(String), join(','));
console.log(res); // 출력: '1,2,3'
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/length/length.spec.ts