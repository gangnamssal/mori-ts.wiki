### 예시 1: 동기 iterable에서 사용
```tsx
import { delayIter } from 'mori-ts';

(async () => {
  const iter = delayIter(100, [1, 2, 3]);

  console.log(await iter.next()); // 출력: { value: 1, done: false }
  console.log(await iter.next()); // 출력: { value: 2, done: false }
  console.log(await iter.next()); // 출력: { value: 3, done: false }
})();
```

### 예시 2: 비동기 iterable에서 사용
```tsx
import { delayIter } from 'mori-ts';

(async () => {
  const asyncIter = (async function* () {
    yield 1;
    yield 2;
    yield 3;
  })();

  const iter = delayIter(100, asyncIter);

  console.log(await iter.next()); // 출력: { value: 1, done: false }
  console.log(await iter.next()); // 출력: { value: 2, done: false }
  console.log(await iter.next()); // 출력: { value: 3, done: false }
})();
```

### 예시 3: pipe와 함께 사용
```tsx
import { map, pipe, toArray, delayIter } from 'mori-ts';

(async () => {
  const start = Date.now();

  const res = await pipe(
    [1, 2, 3],
    map(x => x + 1),
    delayIter(300),
    toArray,
  );

  const end = Date.now();

  console.log(res); // 출력: [2, 3, 4]
  console.log(`Elapsed time: ${end - start}ms`); // 출력: 약 300ms
})();
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/delay-iter/delay-iter.spec.ts