### 예시 1: 배열에서 사용
```tsx
import { filter } from 'mori-ts';

const items = [
  { name: 'item 1', value: 1 },
  { name: 'item 2', value: 2 },
  { name: 'item 3', value: 3 },
];

const result = filter(item => item.value === 1, items);

console.log([...result]); // 출력: [{ name: 'item 1', value: 1 }]
```

### 예시 2: 비동기 배열에서 사용
```tsx
import { toAsync, filter } from 'mori-ts';

const items = Promise.resolve([1, 2, 3]);

const result = filter(item => item === 1, await items);

console.log([...result]); // 출력: [1]
```

### 예시 3: 비동기 iterable에서 사용
```tsx
import { filter } from 'mori-ts';

const items = [
  { name: 'item 1', value: 1 },
  { name: 'item 2', value: 2 },
  { name: 'item 3', value: 3 },
];

const result = filter(
  async item => item.value === 1,
  (async function* () {
    for (const item of items) {
      yield item;
    }
  })(),
);

result.next().then(console.log); // 출력: { done: false, value: { name: 'item 1', value: 1 } }
result.next().then(console.log); // 출력: { done: true, value: undefined }
```

### 