### 예시 1: 배열을 일정 크기로 나누기

```tsx
import { chunk } from 'mori-ts';

const array = [1, 2, 3, 4, 5, 6, 7, 8, 9];

// 배열을 크기 2로 나누어 반환합니다.
const result = chunk(2, array);
console.log([...result]); // 출력: [[1, 2], [3, 4], [5, 6], [7, 8], [9]]

// toArray를 사용하여 배열로 변환합니다.
const arrayResult = toArray(chunk(2, array));
console.log(arrayResult); // 출력: [[1, 2], [3, 4], [5, 6], [7, 8], [9]]

```

### 예시 2: 비동기 반복자를 일정 크기로 나누기
```tsx
import { chunk, pipe, toAsync, toArray } from 'mori-ts';

const asyncIterable = (async function* () {
  yield* [1, 2, 3, 4, 5, 6, 7, 8, 9];
})();

// 비동기 반복자를 크기 2로 나누어 반환합니다.
pipe(asyncIterable, toAsync, chunk(2), toArray).then(result => {
  console.log(result); // 출력: [[1, 2], [3, 4], [5, 6], [7, 8], [9]]
});

// 비동기 반복자를 사용하여 동일한 작업을 수행합니다.
const asyncResult = await pipe(asyncIterable, toAsync, chunk(2), toArray);
console.log(asyncResult); // 출력: [[1, 2], [3, 4], [5, 6], [7, 8], [9]]
```

### 예시 3: 파이프라인과 함께 사용하기
```tsx
import { chunk, pipe, map, toArray, toAsync } from 'mori-ts';

const array = [1, 2, 3, 4, 5, 6, 7, 8, 9];

// 요소들을 두 배로 만든 후, 크기 2로 나누어 반환합니다.
const result = pipe(
  array,
  map(x => x * 2),
  chunk(2),
  toArray
);
console.log(result); // 출력: [[2, 4], [6, 8], [10, 12], [14, 16], [18]]

// 비동기 반복자를 사용하여 동일한 작업을 수행합니다.
const asyncResult = await pipe(
  [Promise.resolve(1), Promise.resolve(2), Promise.resolve(3), Promise.resolve(4)],
  toAsync,
  map(x => x * 2),
  chunk(2),
  toArray
);
console.log(asyncResult); // 출력: [[2, 4], [6, 8]]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/chunk/chunk.spec.ts