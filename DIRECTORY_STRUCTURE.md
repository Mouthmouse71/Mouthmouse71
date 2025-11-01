# 프로젝트 디렉토리 구조 상세 설명
# Detailed Project Directory Structure

## 목차 (Table of Contents)

1. [개요 (Overview)](#개요-overview)
2. [전체 구조도 (Full Structure)](#전체-구조도-full-structure)
3. [각 디렉토리 상세 설명 (Detailed Descriptions)](#각-디렉토리-상세-설명-detailed-descriptions)
4. [파일 명명 규칙 (File Naming Conventions)](#파일-명명-규칙-file-naming-conventions)
5. [모범 사례 (Best Practices)](#모범-사례-best-practices)

---

## 개요 (Overview)

이 프로젝트는 **모듈화**, **확장성**, **유지보수성**을 고려한 디렉토리 구조를 따릅니다.
각 디렉토리는 명확한 책임을 가지며, 개발자가 직관적으로 파일을 찾을 수 있도록 설계되었습니다.

This project follows a directory structure designed for **modularity**, **scalability**, and **maintainability**.
Each directory has a clear responsibility and is designed for developers to intuitively find files.

---

## 전체 구조도 (Full Structure)

```
Mouthmouse71/
│
├── 📁 src/                           # 소스 코드 디렉토리 (Source Code)
│   ├── 📁 components/                # UI 컴포넌트 (UI Components)
│   │   ├── Button.js
│   │   ├── Header.js
│   │   ├── Footer.js
│   │   └── README.md
│   │
│   ├── 📁 services/                  # 서비스 레이어 (Service Layer)
│   │   ├── api.service.js
│   │   ├── auth.service.js
│   │   ├── data.service.js
│   │   └── README.md
│   │
│   ├── 📁 utils/                     # 유틸리티 함수 (Utility Functions)
│   │   ├── formatDate.js
│   │   ├── validation.js
│   │   ├── helpers.js
│   │   └── README.md
│   │
│   ├── 📁 models/                    # 데이터 모델 (Data Models)
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── schemas/
│   │
│   ├── 📁 controllers/               # 컨트롤러 (Controllers)
│   │   ├── user.controller.js
│   │   ├── product.controller.js
│   │   └── auth.controller.js
│   │
│   ├── index.js                      # 메인 엔트리 포인트 (Main Entry)
│   └── app.js                        # 앱 설정 (App Configuration)
│
├── 📁 docs/                          # 문서 (Documentation)
│   ├── 📁 api/                       # API 문서 (API Docs)
│   │   ├── endpoints.md
│   │   ├── authentication.md
│   │   └── examples.md
│   │
│   ├── 📁 guides/                    # 가이드 (Guides)
│   │   ├── installation.md
│   │   ├── development.md
│   │   ├── deployment.md
│   │   └── troubleshooting.md
│   │
│   ├── 📁 examples/                  # 예제 (Examples)
│   │   ├── basic-usage.md
│   │   ├── advanced-features.md
│   │   └── code-samples/
│   │
│   └── README.md
│
├── 📁 tests/                         # 테스트 (Tests)
│   ├── 📁 unit/                      # 단위 테스트 (Unit Tests)
│   │   ├── components/
│   │   ├── services/
│   │   └── utils/
│   │
│   ├── 📁 integration/               # 통합 테스트 (Integration Tests)
│   │   ├── api/
│   │   └── database/
│   │
│   ├── 📁 e2e/                       # E2E 테스트 (End-to-End Tests)
│   │   ├── user-flows/
│   │   └── scenarios/
│   │
│   ├── setup.js                      # 테스트 설정 (Test Setup)
│   └── README.md
│
├── 📁 config/                        # 설정 파일 (Configuration)
│   ├── database.config.js
│   ├── app.config.js
│   ├── env.config.js
│   └── .env.example
│
├── 📁 scripts/                       # 스크립트 (Scripts)
│   ├── build.sh
│   ├── deploy.sh
│   ├── migrate.js
│   └── seed.js
│
├── 📁 assets/                        # 정적 자산 (Static Assets)
│   ├── 📁 images/                    # 이미지 (Images)
│   │   ├── logo.png
│   │   ├── icons/
│   │   └── backgrounds/
│   │
│   ├── 📁 styles/                    # 스타일 (Styles)
│   │   ├── main.css
│   │   ├── variables.scss
│   │   └── components/
│   │
│   └── 📁 fonts/                     # 폰트 (Fonts)
│       ├── custom-font.woff
│       └── custom-font.woff2
│
├── 📁 public/                        # 공개 파일 (Public Files)
│   ├── index.html
│   ├── favicon.ico
│   ├── robots.txt
│   └── manifest.json
│
├── 📁 build/                         # 빌드 출력 (Build Output)
│   └── .gitkeep
│
├── 📄 README.md                      # 프로젝트 소개 (Project Introduction)
├── 📄 DIRECTORY_STRUCTURE.md         # 이 파일 (This File)
├── 📄 .gitignore                     # Git 무시 파일 (Git Ignore)
├── 📄 package.json                   # 프로젝트 메타데이터 (Package Metadata)
└── 📄 LICENSE                        # 라이선스 (License)
```

---

## 각 디렉토리 상세 설명 (Detailed Descriptions)

### 1️⃣ `/src` - 소스 코드

애플리케이션의 핵심 코드가 위치합니다.

#### 📂 `src/components/`
**목적**: 재사용 가능한 UI 컴포넌트
**예시**: Button, Header, Footer, Modal, Card
**규칙**:
- 각 컴포넌트는 독립적으로 작동해야 함
- PascalCase 명명 사용 (예: `UserProfile.js`)
- 관련 스타일과 테스트 파일을 함께 배치 가능

#### 📂 `src/services/`
**목적**: 비즈니스 로직 및 API 통신
**예시**: `api.service.js`, `auth.service.js`, `data.service.js`
**규칙**:
- API 호출 및 데이터 처리 로직
- 외부 서비스와의 통신 담당
- `.service.js` 접미사 사용

#### 📂 `src/utils/`
**목적**: 범용 유틸리티 함수
**예시**: `formatDate.js`, `validation.js`, `stringHelpers.js`
**규칙**:
- 순수 함수로 작성
- 프로젝트 전반에서 재사용 가능
- 단일 책임 원칙 준수

#### 📂 `src/models/`
**목적**: 데이터 모델 및 스키마 정의
**예시**: `User.js`, `Product.js`, `Order.js`
**규칙**:
- 데이터 구조 정의
- 유효성 검사 규칙 포함 가능
- TypeScript 사용 시 타입 정의

#### 📂 `src/controllers/`
**목적**: 요청/응답 처리 및 비즈니스 로직 조정
**예시**: `user.controller.js`, `product.controller.js`
**규칙**:
- HTTP 요청 처리
- 서비스 레이어 호출
- 응답 포맷팅

---

### 2️⃣ `/docs` - 문서

프로젝트 문서화를 위한 디렉토리입니다.

#### 📂 `docs/api/`
- API 엔드포인트 문서
- 요청/응답 스펙
- 인증 방법 설명
- 에러 코드 정의

#### 📂 `docs/guides/`
- 설치 가이드
- 개발 환경 설정
- 배포 가이드
- 트러블슈팅

#### 📂 `docs/examples/`
- 코드 사용 예제
- 튜토리얼
- 베스트 프랙티스

---

### 3️⃣ `/tests` - 테스트

모든 테스트 코드를 관리합니다.

#### 📂 `tests/unit/`
**목적**: 단위 테스트
- 개별 함수/컴포넌트 테스트
- 빠른 실행 속도
- 높은 코드 커버리지 목표

#### 📂 `tests/integration/`
**목적**: 통합 테스트
- 여러 모듈 간 상호작용 테스트
- API 통합 테스트
- 데이터베이스 연동 테스트

#### 📂 `tests/e2e/`
**목적**: E2E 테스트
- 전체 사용자 플로우 테스트
- 브라우저 자동화 (Selenium, Cypress 등)
- 실제 사용 시나리오 검증

---

### 4️⃣ `/config` - 설정

환경 및 애플리케이션 설정 파일입니다.

**포함 파일**:
- `database.config.js` - DB 연결 설정
- `app.config.js` - 앱 설정
- `env.config.js` - 환경 변수
- `.env.example` - 환경 변수 템플릿

**주의사항**:
- `.env` 파일은 `.gitignore`에 추가
- 민감한 정보는 절대 커밋하지 않음

---

### 5️⃣ `/scripts` - 스크립트

자동화 스크립트를 포함합니다.

**예시**:
- `build.sh` - 빌드 스크립트
- `deploy.sh` - 배포 스크립트
- `migrate.js` - DB 마이그레이션
- `seed.js` - 초기 데이터 생성

---

### 6️⃣ `/assets` - 정적 자산

이미지, 스타일, 폰트 등 정적 파일을 관리합니다.

#### 📂 `assets/images/`
- 로고, 아이콘
- 배경 이미지
- 일러스트레이션

#### 📂 `assets/styles/`
- CSS/SCSS 파일
- 테마 설정
- 변수 정의

#### 📂 `assets/fonts/`
- 웹 폰트 (.woff, .woff2)
- 폰트 라이선스

---

### 7️⃣ `/public` - 공개 파일

웹 서버가 직접 서빙하는 파일입니다.

**포함 파일**:
- `index.html` - HTML 엔트리 포인트
- `favicon.ico` - 파비콘
- `robots.txt` - 검색 엔진 크롤러 설정
- `manifest.json` - PWA 매니페스트

---

### 8️⃣ `/build` - 빌드 출력

컴파일/번들링된 최종 산출물이 저장됩니다.

**특징**:
- `.gitignore`에 포함 (Git 추적 제외)
- 배포 시 사용
- 자동 생성 디렉토리

---

## 파일 명명 규칙 (File Naming Conventions)

### JavaScript/TypeScript 파일
- **컴포넌트**: PascalCase (예: `UserProfile.js`)
- **유틸리티**: camelCase (예: `formatDate.js`)
- **서비스**: camelCase + `.service.js` (예: `auth.service.js`)
- **컨트롤러**: camelCase + `.controller.js` (예: `user.controller.js`)
- **테스트**: 원본 파일명 + `.test.js` (예: `Button.test.js`)

### 문서 파일
- **Markdown**: kebab-case (예: `installation-guide.md`)
- **README**: 대문자 `README.md`

### 설정 파일
- **설정**: camelCase + `.config.js` (예: `database.config.js`)
- **환경**: `.env`, `.env.example`, `.env.development`

---

## 모범 사례 (Best Practices)

### 1. 관심사의 분리 (Separation of Concerns)
각 디렉토리와 파일은 하나의 명확한 책임을 가져야 합니다.

```
❌ 나쁜 예:
src/
  ├── everything.js  (모든 코드가 한 파일에)

✅ 좋은 예:
src/
  ├── components/
  ├── services/
  └── utils/
```

### 2. 모듈화 (Modularity)
재사용 가능한 작은 모듈로 분리합니다.

```javascript
// ❌ 나쁜 예
function doEverything() {
  // 100줄의 코드...
}

// ✅ 좋은 예
function validateInput(input) { /* ... */ }
function processData(data) { /* ... */ }
function saveToDatabase(data) { /* ... */ }
```

### 3. 일관성 (Consistency)
팀 전체가 동일한 명명 규칙과 구조를 따릅니다.

### 4. 문서화 (Documentation)
각 디렉토리에 README.md를 추가하여 목적과 사용법을 설명합니다.

### 5. 테스트 (Testing)
소스 코드와 동일한 구조로 테스트를 작성합니다.

```
src/
  └── components/
      └── Button.js

tests/
  └── unit/
      └── components/
          └── Button.test.js
```

### 6. 확장성 (Scalability)
프로젝트가 성장해도 구조를 유지할 수 있도록 설계합니다.

---

## 추가 리소스 (Additional Resources)

- [프로젝트 README](./README.md)
- [API 문서](./docs/api/)
- [개발 가이드](./docs/guides/)
- [코드 예제](./docs/examples/)

---

## 질문 및 피드백 (Questions & Feedback)

이 구조에 대한 질문이나 개선 제안이 있다면 이슈를 등록하거나 PR을 제출해 주세요.

**마지막 업데이트**: 2025-11-01
