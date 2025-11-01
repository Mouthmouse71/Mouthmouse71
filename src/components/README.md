# Components Directory

이 디렉토리는 재사용 가능한 컴포넌트를 포함합니다.

## 사용 예시

각 컴포넌트는 독립적이고 재사용 가능해야 합니다.

```javascript
// Example: Button.js
export const Button = ({ label, onClick }) => {
  return <button onClick={onClick}>{label}</button>;
};
```

## 컴포넌트 작성 가이드

1. 단일 책임 원칙을 따릅니다
2. Props는 명확하게 정의합니다
3. 재사용 가능하도록 설계합니다
