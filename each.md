### 예시 1: 배열에서 사용
```tsx
import { each } from 'mori-ts';

const arr = [1, 2, 3];
let sum = 0;

each(x => sum += x, arr);
console.log(sum); // 출력: 6
```

### 예시 2: 파이프라인에서 사용
```tsx
import { pipe, toArray, each } from 'mori-ts';

const logMessage = (message) => {
  console.log(message);
};

const arr = [1, 2, 3];

const res = pipe(arr, each(logMessage), toArray); // 콘솔 출력: 1, 2, 3

console.log(res); // 출력: [1, 2, 3]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/each/each.spec.ts