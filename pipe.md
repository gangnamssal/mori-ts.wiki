### 예시 1: 기본 사용법
```tsx
import { pipe } from 'mori-ts';

const result = pipe(
  0, // 초기값
  a => a + 1, // 첫 번째 함수
  a => a + 10, // 두 번째 함수
  a => a + 100 // 세 번째 함수
);

console.log(result); // 111
```

### 테스트 코드 링크
https://github.com/gangnamssal/mori-ts/blob/main/src/core/pipe/pipe.spec.ts