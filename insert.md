### 예시 1: 배열에서 요소 삽입하기

```ts
import { insert } from 'mori-ts';

const array = [1, 2, 3];

// 인덱스 1에 4를 삽입합니다.
const res = [...insert(1, 4, array)]; // 출력: [1, 4, 2, 3]
const res2 = toArray(insert(1, 4, array)); // 출력: [1, 4, 2, 3]
```

### 예시 2: 파이프라인과 함께 사용하기

```ts
import { insert, pipe, map, filter, toAsync, toArray } from 'mori-ts';

const array = [1, 2, 3, 4, 5];

// 요소들을 두 배로 만든 후, 그 중 3보다 큰 요소들 사이에 10을 삽입합니다.
const result = pipe(
  array,
  map(x => x * 2),
  filter(x => x > 3),
  insert(2, 10),
  toArray
); // 출력: [4, 6, 10, 8, 10]

// 비동기 반복자에서 요소들을 두 배로 만든 후, 그 중 4보다 큰 요소들 사이에 20을 삽입합니다.
const asyncResult = await pipe(
  [Promise.resolve(1), Promise.resolve(2), Promise.resolve(3), Promise.resolve(4)],
  toAsync,
  map(x => x * 2),
  filter(x => x > 4),
  insert(1, 20),
  toArray
); // 출력: [6, 20, 8]
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/test/insert.spec.ts