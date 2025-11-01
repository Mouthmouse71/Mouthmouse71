# Services Directory

비즈니스 로직과 API 통신을 담당하는 서비스 레이어입니다.

## 사용 예시

```javascript
// Example: api.service.js
export class ApiService {
  async fetchData(endpoint) {
    const response = await fetch(endpoint);
    return response.json();
  }
}
```

## 서비스 작성 가이드

1. API 호출은 서비스 레이어에서 처리
2. 에러 핸들링 포함
3. 비즈니스 로직과 UI 로직 분리
