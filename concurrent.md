### 예시 1: map과 함께 사용하기
```tsx
import { delay, map, pipe, range, toArray, toAsync, concurrent } from 'mori-ts';

(async () => {
  const start = Date.now();

  const result = await pipe(
    range(0, 6),               // 0부터 6까지의 범위를 생성합니다.
    toAsync,                   // 이를 비동기 iterable로 변환합니다.
    map(x => delay(1000, x)),  // 각 요소에 대해 1초 지연을 적용합니다.
    concurrent(4),             // 동시에 최대 4개의 작업을 병렬로 처리합니다.
    toArray                    // 최종 결과를 배열로 변환합니다.
  );

  const end = Date.now();

  console.log(result);         // 출력: [0, 1, 2, 3, 4, 5]
  console.log(end - start);    // 실행 시간은 대략 2000ms 입니다.
})();
```

### 예시 2: filter와 함께 사용하기
```tsx
import { delay, filter, pipe, range, toArray, toAsync, concurrent } from 'mori-ts';

(async () => {
  const start = Date.now();

  const result = await pipe(
    range(0, 6),                           // 0부터 6까지의 범위를 생성합니다.
    toAsync,                               // 이를 비동기 iterable로 변환합니다.
    filter(x => delay(1000, x % 2 === 0)), // 각 요소에 대해 1초 지연 후 짝수인지 확인합니다.
    concurrent(4),                         // 동시에 최대 4개의 작업을 병렬로 처리합니다.
    toArray                                // 최종 결과를 배열로 변환합니다.
  );

  const end = Date.now();

  console.log(result);                     // 출력: [0, 2, 4]
  console.log(end - start);                // 실행 시간은 대략 2000ms 입니다.
})();
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/concurrent/concurrent.spec.ts