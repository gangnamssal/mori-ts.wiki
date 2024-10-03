### 예시 1: 배열에서 사용
```ts
import { findIndex } from 'mori-ts';

const array = [1, 2, 3, 4, 5];

// 첫 번째로 3을 만족하는 요소의 인덱스를 반환
const result = findIndex(x => x === 3, array); // 출력: 2

// 만족하는 요소가 없으면 -1을 반환합니다.
const result2 = findIndex(x => x === 6, array); // 출력: -1
```

### 예시 2: 비동기 iterable에서 사용
```ts
import { findIndex, pipe, toAsync } from 'mori-ts';

const array = [1, 2, 3, 4, 5];

// 비동기 iterable에서 조건을 만족하는 요소의 인덱스를 찾습니다
const result = await pipe(
  array,
  toAsync,
  findIndex(x => x > 3),
); // 출력: 3
```

### 예시 3: 파이프라인과 함께 사용하기
```ts
import { pipe, map, findIndex, toAsync } from 'mori-ts';

const array = [1, 2, 3, 4, 5];

// 파이프라인을 이용해 변형된 데이터에서 첫 번째로 조건을 만족하는 요소의 인덱스를 찾습니다
const result = pipe(
  array,
  map(x => x * 2),
  findIndex(x => x > 5),
); // 출력: 2

// 비동기 iterable에서도 사용 가능
const asyncResult = await pipe(
  array,
  toAsync,
  map(x => x * 2),
  findIndex(x => x > 5),
); // 출력: 2
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/test/find-index.spec.ts