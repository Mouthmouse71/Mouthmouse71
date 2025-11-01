# Utils Directory

범용 유틸리티 함수들을 포함합니다.

## 사용 예시

```javascript
// Example: formatDate.js
export const formatDate = (date) => {
  return new Date(date).toLocaleDateString('ko-KR');
};

// Example: validateEmail.js
export const validateEmail = (email) => {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return re.test(email);
};
```

## 유틸리티 작성 가이드

1. 순수 함수로 작성
2. 단일 기능에 집중
3. 테스트 용이하도록 설계
