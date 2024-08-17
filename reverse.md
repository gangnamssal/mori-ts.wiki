### 예시 1: 배열에서 요소 가져오기
```tsx
import { reverse } from 'mori-ts'
const result = reverse([1, 2, 3, 4]);

console.log([...result]); // [4, 3, 2, 1]
```

### 예시 2: 비동기 반복자에서 요소 가져오기
```tsx
import { reverse } from 'mori-ts';

const result = reverse(async function* () {
  yield 1;
  yield 2;
  yield 3;
  yield 4;
}());

console.log(await result.next()); // { value: 4, done: false }
```

### 예시 3: 파이프라인과 함께 사용하기
```tsx
import { at, pipe, map, filter, toAsync } from 'mori-ts';

const array = [1, 2, 3];

// 요소들을 두 배로 만든 후, 2보다 큰 요소들 중 첫 번째 요소를 가져옵니다.
const result = pipe(
  array,
  map(x => x * 2),
  filter(x => x > 2),
  at(0)
);
console.log(result); // 출력: 4

// 비동기 반복자에서 요소들을 두 배로 만든 후, 2보다 큰 요소들 중 마지막 요소를 가져옵니다.
const asyncResult = pipe(
  [Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)],
  toAsync,
  map(x => x * 2),
  at(-1)
);

asyncResult.then(element => {
  console.log(element); // 출력: 6
});
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/at/at.spec.ts