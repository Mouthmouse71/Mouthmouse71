# Mouthmouse71 Project

## 파일 디렉토리 구조 (File Directory Structure)

이 프로젝트는 확장 가능하고 유지보수가 용이한 구조로 설계되었습니다.
This project is designed with a scalable and maintainable structure.

---

## 📁 디렉토리 구조 개요 (Directory Structure Overview)

```
Mouthmouse71/
├── src/                    # 소스 코드 (Source code)
│   ├── components/         # 재사용 가능한 컴포넌트 (Reusable components)
│   ├── services/           # 비즈니스 로직 및 API 서비스 (Business logic & API services)
│   ├── utils/              # 유틸리티 함수 (Utility functions)
│   ├── models/             # 데이터 모델 및 스키마 (Data models & schemas)
│   └── controllers/        # 컨트롤러 로직 (Controller logic)
│
├── docs/                   # 프로젝트 문서 (Project documentation)
│   ├── api/                # API 문서 (API documentation)
│   ├── guides/             # 사용자 가이드 (User guides)
│   └── examples/           # 예제 코드 (Example code)
│
├── tests/                  # 테스트 파일 (Test files)
│   ├── unit/               # 단위 테스트 (Unit tests)
│   ├── integration/        # 통합 테스트 (Integration tests)
│   └── e2e/                # E2E 테스트 (End-to-end tests)
│
├── config/                 # 설정 파일 (Configuration files)
│
├── scripts/                # 빌드 및 유틸리티 스크립트 (Build & utility scripts)
│
├── assets/                 # 정적 자산 (Static assets)
│   ├── images/             # 이미지 파일 (Image files)
│   ├── styles/             # 스타일시트 (Stylesheets)
│   └── fonts/              # 폰트 파일 (Font files)
│
├── public/                 # 공개 파일 (Public files)
│
└── build/                  # 빌드 출력 (Build output)
```

---

## 📝 각 디렉토리 상세 설명 (Detailed Directory Descriptions)

### `/src` - 소스 코드
애플리케이션의 핵심 소스 코드를 포함합니다.

- **`components/`**: 재사용 가능한 UI 컴포넌트나 모듈을 저장합니다.
- **`services/`**: 외부 API 호출, 데이터 처리 등 비즈니스 로직을 담당합니다.
- **`utils/`**: 날짜 포맷팅, 문자열 처리 등 범용 유틸리티 함수들을 포함합니다.
- **`models/`**: 데이터 구조, 타입 정의, 스키마를 정의합니다.
- **`controllers/`**: 요청/응답 처리 및 비즈니스 로직 조정을 담당합니다.

### `/docs` - 문서
프로젝트 관련 모든 문서를 관리합니다.

- **`api/`**: API 엔드포인트, 요청/응답 형식 등을 문서화합니다.
- **`guides/`**: 설치 가이드, 사용법, 튜토리얼 등을 포함합니다.
- **`examples/`**: 코드 사용 예제와 샘플 코드를 제공합니다.

### `/tests` - 테스트
모든 테스트 코드를 관리합니다.

- **`unit/`**: 개별 함수나 컴포넌트의 단위 테스트
- **`integration/`**: 여러 모듈 간의 통합 테스트
- **`e2e/`**: 전체 시스템의 종단 간 테스트

### `/config` - 설정
환경 설정, 데이터베이스 설정, 앱 설정 파일 등을 저장합니다.

### `/scripts` - 스크립트
빌드, 배포, 데이터 마이그레이션 등의 자동화 스크립트를 포함합니다.

### `/assets` - 정적 자산
이미지, CSS, 폰트 등 정적 파일들을 관리합니다.

- **`images/`**: 로고, 아이콘, 이미지 파일
- **`styles/`**: CSS, SCSS 등 스타일 파일
- **`fonts/`**: 웹 폰트 파일

### `/public` - 공개 파일
웹 서버가 직접 서빙하는 공개 파일들 (index.html, favicon 등)

### `/build` - 빌드 출력
컴파일되거나 번들링된 최종 산출물이 저장됩니다.

---

## 🚀 시작하기 (Getting Started)

1. 저장소 클론:
   ```bash
   git clone https://github.com/Mouthmouse71/Mouthmouse71.git
   cd Mouthmouse71
   ```

2. 의존성 설치:
   ```bash
   npm install
   # or
   yarn install
   ```

3. 개발 서버 실행:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

---

## 📋 디렉토리 구조 모범 사례 (Directory Structure Best Practices)

1. **관심사의 분리**: 각 디렉토리는 명확한 책임을 가집니다.
2. **확장성**: 프로젝트가 성장해도 구조를 유지할 수 있습니다.
3. **일관성**: 팀원 모두가 파일을 쉽게 찾을 수 있습니다.
4. **모듈성**: 컴포넌트와 서비스를 재사용하기 쉽습니다.

---

## 📄 라이선스 (License)

이 프로젝트의 라이선스 정보를 여기에 추가하세요.

---

## 👥 기여하기 (Contributing)

기여를 환영합니다! Pull Request를 제출하거나 이슈를 등록해 주세요.
