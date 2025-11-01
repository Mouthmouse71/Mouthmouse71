# Tests Directory

모든 테스트 코드를 관리합니다.

## 테스트 유형

### Unit Tests (`/unit`)
개별 함수나 컴포넌트를 테스트합니다.

```javascript
// Example: button.test.js
import { Button } from '../src/components/Button';

test('버튼 클릭 이벤트', () => {
  const handleClick = jest.fn();
  const button = render(<Button onClick={handleClick} />);
  button.click();
  expect(handleClick).toHaveBeenCalled();
});
```

### Integration Tests (`/integration`)
여러 모듈 간의 상호작용을 테스트합니다.

### E2E Tests (`/e2e`)
전체 애플리케이션 흐름을 테스트합니다.

## 테스트 실행

```bash
npm test           # 모든 테스트 실행
npm test:unit      # 단위 테스트만
npm test:e2e       # E2E 테스트만
```
