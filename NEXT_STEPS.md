# Hidden Signals - 다음 단계

## 🚀 바로 시작하기

### 1단계: 개발 환경 설정

```bash
# pnpm 설치 (아직 안 했다면)
npm install -g pnpm

# 의존성 설치
pnpm install

# 설치 확인
pnpm --version
```

### 2단계: 프로젝트 구조 확인

```bash
# 전체 구조 보기
ls -R packages/

# 각 패키지 확인
cat packages/core-domain/package.json
cat packages/core-utils/package.json
cat packages/collector-aws/package.json
```

---

## 📋 Phase 1: MVP Collector 구현

### 목표
AWS What's New 뉴스를 수집하는 첫 번째 collector를 완성하고 실제 데이터를 수집한다.

### 작업 순서

#### Step 1: 공통 도메인 모델 작성
**위치**: `packages/core-domain/src/`

생성할 파일:
- `types/NewsItem.ts` - 뉴스 아이템 타입 정의
- `types/Source.ts` - 뉴스 소스 타입 정의
- `types/Tag.ts` - 태그 타입 정의
- `index.ts` - export 통합

**NewsItem 타입 예시**:
```typescript
export interface NewsItem {
  id: string;                    // 고유 ID
  source: SourceType;            // "aws" | "nist" | "arxiv" 등
  title: string;                 // 제목
  url: string;                   // 원문 URL
  summary?: string;              // 요약
  publishedAt: Date;             // 발행일
  tags: string[];                // 태그 목록
  raw?: unknown;                 // 원본 데이터
  createdAt: Date;               // 수집 시각
}
```

#### Step 2: 공통 유틸리티 구현
**위치**: `packages/core-utils/src/`

생성할 파일:
- `http/fetcher.ts` - HTTP 요청 유틸
- `logger/index.ts` - 로깅 유틸
- `date/parser.ts` - 날짜 파싱 유틸
- `hash/generateId.ts` - ID 생성 유틸
- `index.ts` - export 통합

**필요한 npm 패키지**:
```bash
cd packages/core-utils
pnpm add date-fns      # 날짜 처리
pnpm add uuid          # ID 생성
pnpm add -D @types/uuid
```

#### Step 3: AWS Collector 구현
**위치**: `packages/collector-aws/src/`

생성할 파일:
- `fetcher.ts` - AWS What's New RSS 가져오기
- `parser.ts` - RSS → NewsItem 변환
- `index.ts` - 메인 로직
- `cli.ts` - 실행 가능한 CLI

**AWS What's New RSS URL**:
```
https://aws.amazon.com/about-aws/whats-new/recent/feed/
```

**필요한 npm 패키지**:
```bash
cd packages/collector-aws
pnpm add rss-parser     # RSS 파싱
pnpm add -D @types/rss-parser
```

#### Step 4: 데이터 저장 (JSON 파일)
**위치**: `packages/collector-aws/src/`

생성할 파일:
- `storage/JsonStore.ts` - JSON 파일 저장소
- `storage/dedup.ts` - 중복 제거 로직

**저장 위치**:
```
data/
  aws/
    2025-11-23.json
    2025-11-24.json
```

#### Step 5: CLI 실행 및 테스트

```bash
# 빌드
pnpm build

# AWS collector 실행
pnpm --filter @hidden-signals/collector-aws start

# 결과 확인
cat data/aws/$(date +%Y-%m-%d).json | head -n 50
```

---

## 🎯 Phase 1 완료 조건

- [ ] `NewsItem`, `Source` 등 도메인 타입 정의 완료
- [ ] HTTP fetcher, logger 등 기본 유틸 구현
- [ ] AWS collector가 실제 데이터 수집 성공
- [ ] 수집한 데이터가 JSON 파일로 저장됨
- [ ] 중복 제거 로직 작동
- [ ] 최소 20개 이상의 뉴스 아이템 수집

---

## 💡 예상 이슈 및 해결 방법

### 이슈 1: pnpm workspace 패키지를 찾지 못함
```bash
# 해결: pnpm install 실행
pnpm install
```

### 이슈 2: TypeScript 컴파일 에러
```bash
# 각 패키지별로 빌드 확인
pnpm --filter @hidden-signals/core-domain build
pnpm --filter @hidden-signals/core-utils build
pnpm --filter @hidden-signals/collector-aws build
```

### 이슈 3: RSS 파싱 실패
- RSS URL이 변경되었을 수 있음
- 브라우저에서 직접 URL 확인
- User-Agent 헤더 추가 필요할 수 있음

---

## 📚 참고 자료

### AWS What's New
- URL: https://aws.amazon.com/about-aws/whats-new/
- RSS: https://aws.amazon.com/about-aws/whats-new/recent/feed/

### TypeScript 문서
- 공식 문서: https://www.typescriptlang.org/docs/
- Handbook: https://www.typescriptlang.org/docs/handbook/intro.html

### RSS Parser
- npm: https://www.npmjs.com/package/rss-parser
- 예제: https://github.com/rbren/rss-parser#readme

---

## 🔄 Phase 2 미리보기

Phase 1 완료 후:
1. SQLite 데이터베이스 도입
2. 쿼리 인터페이스 구현
3. 검색 & 필터링 기능

---

**작성일**: 2025-11-23
**예상 소요 시간**: 3-5일
**난이도**: ⭐⭐☆☆☆ (중하)

다음 세션에서는 **Step 1: 공통 도메인 모델 작성**부터 시작합니다!
