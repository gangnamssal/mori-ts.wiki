### 예시 1: 기본 사용법
```tsx
import { delay } from 'mori-ts';

(async () => {
  // 1초 대기 후 1을 반환
  const result = await delay(1000, 1);
  console.log(result); // 출력: 1
})();
```

### 예시 2: 값 없이 사용
```tsx
import { delay } from 'mori-ts';

(async () => {
  // 1초 대기 후 undefined를 반환
  const result = await delay(1000);
  console.log(result); // 출력: undefined
})();
```

### 예시 3: pipe와 함께 사용
```tsx
import { map, pipe, toArray, toAsync, delay } from 'mori-ts';

(async () => {
  const start = Date.now();

  // 배열의 각 요소를 1초씩 대기 후 처리
  const res = await pipe(
    [1, 2, 3],
    toAsync,
    map(value => delay(1000, value)),
    toArray,
  );

  const end = Date.now();

  console.log(res); // 출력: [1, 2, 3]
  console.log(`Elapsed time: ${end - start}ms`); // time: 약 3000ms
})();
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/delay/delay.spec.ts