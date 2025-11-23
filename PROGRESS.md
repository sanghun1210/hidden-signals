# Hidden Signals - 진행 상황 로그

## 프로젝트 개요
- **프로젝트명**: Hidden Signals
- **목적**: 저평가된 뉴스 소스에서 인사이트 발굴 및 큐레이션
- **시작일**: 2025-11-23
- **현재 Phase**: Phase 0 완료 → Phase 1 준비

---

## ✅ Phase 0: 프로젝트 기반 구축 (완료)

### 완료 항목

#### 1. Monorepo 구조 설정
- [x] `package.json` (루트) 생성
- [x] `pnpm-workspace.yaml` 설정
- [x] 폴더 구조 생성 (`apps/`, `packages/`)

#### 2. TypeScript 설정
- [x] 루트 `tsconfig.json` (공통 설정)
- [x] 각 패키지별 `tsconfig.json`
- [x] 엄격한 타입 체크 활성화 (`strict: true`)

#### 3. 패키지 초기화
생성된 패키지 (3개):
- [x] `@hidden-signals/core-domain` - 공통 도메인 모델
- [x] `@hidden-signals/core-utils` - 공통 유틸리티
- [x] `@hidden-signals/collector-aws` - AWS What's New 수집기

#### 4. 프로젝트 문서화
- [x] `README.md` (프로젝트 소개, TypeScript 가이드 포함)
- [x] `LICENSE` (MIT)
- [x] `.gitignore`

#### 5. Git 저장
- [x] 첫 커밋 생성: `9012144 chore: initialize Hidden Signals monorepo project`

### 생성된 파일 목록
```
├── .gitignore
├── LICENSE
├── README.md
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.json
├── apps/
├── packages/
│   ├── collector-aws/
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── core-domain/
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── core-utils/
│       ├── package.json
│       └── tsconfig.json
└── scripts/
```

### 기술 스택 결정
- **언어**: TypeScript 5.3+
- **런타임**: Node.js 18+
- **패키지 매니저**: pnpm 8+
- **빌드**: TypeScript Compiler (tsc)
- **Monorepo**: pnpm workspace

---

## 📊 현재 상태

### Git 상태
- **브랜치**: `main`
- **커밋**: 1개
- **Working tree**: Clean (변경사항 없음)

### 설치 필요 항목
- [ ] pnpm 설치 (`npm install -g pnpm`)
- [ ] 의존성 설치 (`pnpm install`)

---

## 🎯 다음 단계: Phase 1

Phase 1에서 구현할 내용:
1. 공통 도메인 모델 작성
2. 기본 유틸리티 구현
3. AWS What's New collector 구현
4. 로컬 데이터 저장 (JSON)

자세한 내용은 `NEXT_STEPS.md` 참조

---

## 📝 메모

### TypeScript 핵심 개념 정리
- `strict: true`: 엄격한 타입 체크로 버그 사전 방지
- `declaration: true`: `.d.ts` 타입 정의 파일 자동 생성
- `workspace:*`: monorepo 내부 패키지 참조

### Monorepo 장점
- 공통 코드 중복 방지
- 일관된 타입 시스템
- 통합된 빌드/테스트
- 패키지 간 의존성 관리 용이

---

**마지막 업데이트**: 2025-11-23
**다음 작업**: Phase 1 시작 (`NEXT_STEPS.md` 참조)
