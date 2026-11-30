# 시스템 아키텍처

> **문서 버전**: v1.0 설계 (2026-11 전면 개정)
> **개정 사유**: 프로젝트 목표를 "빠른 MVP 출시"에서 "실무 수준으로 설계하고 1인이 실제로 운영할 수 있는 v1.0"으로 바꿨다 (DEC-8). 이에 따라 기술 선정 기준을 다시 정하고, 모든 기술을 같은 기준으로 재평가했다.
> **표기**: ✅ 확정 · 🔍 검토 중 (8장 "미결정 사항" 참고)

---

## 0. 기술 선정 원칙

### 0.1 프로젝트 성격

| 항목 | v0.1 (이전) | v1.0 (현재) |
| --- | --- | --- |
| 목표 | 2주 내 MVP 출시, 시장 검증 | 실무 수준으로 설계하고 1인이 실제로 운영 |
| 판단 기준 | 무료 티어 여부, 개발 속도 | 아래 5개 평가 축 |
| 일정 | 2주 | 기간보다 설계 완성도를 우선 (마일스톤 기반) |
| 예산 | 0원 지향 | **월 5만 원 상한, 목표 3만 원 이하** |
| 운영 주체 | 1인 | 1인 (변경 없음): 혼자서 장애 대응과 백업이 가능해야 함 |

### 0.2 평가 축 (우선순위 순)

모든 기술은 아래 순서로 평가한다. 앞의 축이 충족되지 않으면 뒤의 축이 아무리 좋아도 채택하지 않는다.

| 순위 | 평가 축 | 질문 |
| --- | --- | --- |
| 1 | **도메인 요구 충족** | REQ / DEC / NFR 중 무엇을 해결하는가? (알림 누락 방지, 금융성 데이터 보호 등) |
| 2 | **1인 운영 가능성** | 혼자서 배포, 백업, 장애 대응, 보안 패치를 감당할 수 있는가? |
| 3 | **비용** | 월 5만 원 상한 안에 들어오는가? 비용이 예측 가능한가? |
| 4 | **실무 이전성** | 실무 표준 기술이거나 표준 인터페이스여서 다른 환경에서도 경험이 통하는가? |
| 5 | **교체 가능성** | 벤더에 종속되지 않고 나중에 이전할 수 있는가? |

### 0.3 기술 표 작성 규칙

이 문서의 모든 기술 표는 같은 칼럼을 쓴다.

| 칼럼 | 의미 |
| --- | --- |
| 해결하는 요구 | 이 기술이 해결하는 REQ / DEC / NFR |
| 선택 이유 | 0.2 평가 축 기준의 근거 |
| 검토한 대안 | 비교한 기술과 탈락 이유 |
| 트레이드오프 | 이 선택으로 감수하는 단점 |
| 재검토 트리거 | **언제** 이 선택을 다시 검토하는지 (측정 가능한 조건) |

> 재검토 트리거를 적어 두면, 비용이나 규모 때문에 타협한 선택도 "언제 바꿀지까지 계획한 의도된 설계"가 된다.

### 0.4 학습 목표와 도메인 문제의 연결

기술은 "배우고 싶어서"가 아니라 **쿠폰집사의 실제 문제를 풀기 위해** 도입한다. 학습 목표는 그 결과로 따라온다.

| 학습 목표 | 쿠폰집사에서 해결하는 실제 문제 | 관련 |
| --- | --- | --- |
| Redis: 세션 관리, JWT | Refresh Token 로테이션, 탈취 토큰 즉시 폐기(강제 로그아웃) | 4.1 |
| Redis: TTL, 원자 연산 | 초대 링크 24h, 1회성. 두 명이 동시에 클릭해도 한 명만 성공 | DEC-3, 5.2 |
| Redis: 캐싱 | 스페이스 목록, 쿠폰 목록 캐시와 쓰기 시 무효화 | 2.3 |
| Redis: 분산 환경 | 레이트 리밋 카운터 (프로세스가 늘어나도 상태 공유) | 4.3 |
| 잠금 (작업 분배) | 알림 작업을 여러 워커가 동시에 가져가도 한 작업은 한 워커만 처리 (`FOR UPDATE SKIP LOCKED`) | 2.5 |
| Docker | 로컬, CI, 운영이 같은 이미지로 동작. `docker compose up` 하나로 개발 환경 구성 | 3.3 |
| 인덱스, 실행 계획 | 미사용 쿠폰 만료순 조회. 부분 인덱스 적용 전후 `EXPLAIN ANALYZE` 비교 | REQ-006, 5.1 |
| 잠금, 격리수준 | 두 멤버가 동시에 "사용완료"를 누르는 경우 | DEC-1, 5.3 |
| 트랜잭션 | 초대 수락 시 멤버 생성과 토큰 소비를 원자적으로 처리 | DEC-3, 5.2 |
| CI/CD | PR 품질 게이트, 이미지 빌드·배포 자동화, 정기 DB 백업 | 3.4 |
| AWS | EC2, IAM 역할, S3, SSM, CloudWatch를 비용 상한 안에서 운영 | 3장 |

---

## 1. 전체 아키텍처 개요

### 1.1 시스템 다이어그램

```mermaid
flowchart LR
    U[사용자<br/>모바일 웹] -->|HTTPS| CF

    subgraph Cloudflare
        CF[DNS · CDN · TLS]
        FE[Next.js<br/>Workers + OpenNext<br/>랜딩 SSG / 앱 CSR]
    end

    CF --> FE
    CF -->|api.도메인| NG

    subgraph AWS["AWS (ap-northeast-2)"]
        subgraph EC2["EC2 t4g.small · Docker Compose"]
            NG[Nginx<br/>리버스 프록시] --> API[NestJS API]
            WK[NestJS Worker<br/>비동기 작업]
            RD[(Redis)]
            API <--> RD
            WK <--> RD
        end
        S3[(S3<br/>쿠폰 이미지 · DB 백업)]
        SSM[SSM Parameter Store<br/>비밀값]
        CW[CloudWatch<br/>로그 · 지표]
    end

    API -->|Presigned URL 발급| S3
    U -.->|Presigned URL로 직접 업로드/조회| S3
    API --> SSM
    WK --> MAIL[Resend<br/>메일 발송]
    API --> PG
    WK --> PG

    subgraph Supabase["Supabase (Seoul)"]
        PG[(PostgreSQL)]
    end

    API --> KAKAO[Kakao OAuth]
    API --> SEN[Sentry]
    WK --> SEN

    GH[GitHub Actions] -->|이미지 push| GHCR[GHCR]
    GH -->|배포 명령| EC2
    GH -->|정기 pg_dump| S3
```

> 이전 버전의 이미지 다이어그램(Cloudflare Pages + Render + Supabase Storage 구성)은 v0.1 설계 기록이라 이 문서에서 제거했다.

### 1.2 구성 요약

| 영역 | 선택 | 상태 |
| --- | --- | --- |
| 프론트엔드 | Next.js, React, TypeScript, TanStack Query, Zustand, Zod, Tailwind CSS | ✅ |
| 프론트 호스팅 | Cloudflare Workers + OpenNext 어댑터 | ✅ |
| 백엔드 | NestJS, TypeScript, Pino, Helmet, `@nestjs/throttler` | ✅ |
| 서버 | AWS EC2 1대 + Docker Compose (Nginx, API, Worker, Redis) | ✅ |
| DB | PostgreSQL (Supabase, DB 기능만 사용) + Prisma | ✅ |
| 캐시·세션 | Redis (EC2 내 컨테이너) | ✅ |
| 이미지 저장소 | AWS S3 (private 버킷 + Presigned URL) | ✅ |
| 비동기 작업 | cron(`@nestjs/schedule`) + PostgreSQL 상태 테이블 직접 구현 | ✅ |
| 메일 발송 | Resend (`MailService` 인터페이스로 추상화) | ✅ |
| CI/CD | GitHub Actions + GHCR | ✅ |
| 모니터링 | Sentry, CloudWatch, 외부 업타임 모니터 | ✅ |
| 테스트 | Jest + Supertest (백엔드), Vitest (프론트) | ✅ |

### 1.3 v0.1 대비 주요 변경

| 항목 | v0.1 | v1.0 | 변경 이유 |
| --- | --- | --- | --- |
| 백엔드 호스팅 | Render → Fly.io | EC2 + Docker Compose | 콜드스타트 제거, 컨테이너 기반 배포 경험, 비용 상한 내 AWS 실무 경험 |
| 프론트 호스팅 | Cloudflare Pages + `next-on-pages` | Cloudflare Workers + OpenNext | `next-on-pages` 지원 종료, OpenNext가 공식 경로 |
| 이미지 | Supabase Storage | S3 | 전송량 한도, IAM 역할 기반 접근, lifecycle 정책 (2.4) |
| 메일 | SendGrid | Resend | **SendGrid 무료 플랜 종료 (2025-05)**, 다이제스트 기준 발송량이 무료 한도 내 |
| Redis | v1.0 이후 | v1.0 포함 | 초대 TTL, 토큰 폐기, 레이트 리밋, 캐시 등 도메인 요구 (0.4) |
| Docker | v2.0 | v1.0 포함 | 배포 재현성, 롤백 (3.3) |
| CI/CD | 플랫폼 자동 배포에 의존 | GitHub Actions | 품질 게이트, 배포, 백업 자동화 (3.4) |
| 테스트·로깅 | v0.2로 보류 | v1.0 필수 | "운영 가능한 v1.0" 기준에서 생략 불가 |
| Argon2 | 도입 | 제거 | 해싱할 비밀번호가 없음. 용도별 암호화·해시로 대체 (4.2) |
| TSX | 개발 실행 도구 | 제거 | NestJS CLI(`nest start --watch`, SWC 빌더)로 대체 |

---

## 2. 계층별 기술 스택

### 2.1 프레젠테이션 계층 (클라이언트)

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **Next.js** | 서비스 소개 랜딩의 검색 노출(SEO) + 로그인 후 앱 화면 | 랜딩은 SSG로 검색 최적화, 앱 영역은 CSR로 한 프로젝트에서 처리. 채용 시장 표준 | Vite + React SPA: 가볍지만 랜딩 SEO 불리 | SSR/SSG/CSR 렌더링 전략을 페이지별로 설계해야 함 | - |
| **React** | 컴포넌트 기반 UI | Next.js 전제, 생태계·채용 시장 표준 | Vue, Svelte | 보일러플레이트가 상대적으로 많음 | - |
| **TypeScript** | 리뷰어 없는 1인 개발의 오류 사전 차단 | 빌드 타임 타입 검사, 백엔드와 타입 공유 | JavaScript | 초기 타입 설계 비용 | - |
| **TanStack Query** | 쿠폰 목록 등 서버 상태 관리 | 캐싱, 재검증, 로딩·에러 상태 자동 관리. `useEffect` 직접 구현 시 캐시 무효화 버그 위험 | SWR: 더 가볍지만 mutation·무효화 기능이 적음 | 학습 비용 | - |
| **Zustand** | UI 전역 상태 (모달, 선택된 스페이스 등) | 적은 보일러플레이트 | Redux Toolkit: 미들웨어 생태계가 풍부하지만 이 규모엔 과함 | 미들웨어 생태계가 얕음 | 전역 상태가 복잡해져 추적이 어려워질 때 |
| **Zod** | 폼 입력과 API 응답의 런타임 검증 | 스키마에서 TS 타입 자동 추론, React Hook Form 연동 | Yup | - | - |
| **Tailwind CSS** | 모바일 우선 반응형 UI | 유틸리티 클래스 기반, 반응형 문법이 간결 | CSS Modules | 클래스명이 길어지면 가독성 저하 → 컴포넌트 단위 재사용으로 완화 | - |
| **Cloudflare Workers + OpenNext** | 프론트 호스팅, 애드센스 등 상업적 이용 | 무료 플랜에서 상업적 이용 가능, DNS·CDN·TLS를 한 곳에서 관리. OpenNext는 실제 `next build` 결과물을 변환하므로 Next.js 경험이 그대로 남음 | Vercel Hobby: 상업적 이용 금지 / S3 + CloudFront: 정적 export만 가능해 SSR 제약 / vinext: Cloudflare가 신규 앱에 권장하지만 Next.js API를 Vite 위에 새로 구현한 도구라 일부 기능 미지원, 성숙도 낮음 | Vercel 대비 일부 Next.js 기능 지원이 늦을 수 있음 | OpenNext가 필요한 기능을 지원하지 못하거나 지원이 중단될 때 → vinext 호환성 검사(`vinext check`) 또는 Vercel Pro 검토 |

### 2.2 애플리케이션 계층 (백엔드)

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **NestJS** | 인증, 스페이스 인가, 쿠폰, 알림 등 도메인 모듈 분리 | DI와 모듈 구조로 도메인 경계가 명확, Guard·Interceptor로 인가·로깅을 횡단 관심사로 분리, 국내 Node.js 백엔드 공고의 기본 스택 | Express / Fastify: 가볍지만 구조를 직접 설계해야 함 / Hono: 만족도는 높으나 실무 레퍼런스가 적음 | 데코레이터, DI 등 초기 개념 학습 비용 | - |
| **TypeScript** | 2.1과 동일 | 프론트와 DTO·타입 공유 | - | - | - |
| **모듈러 모놀리스 + 프로세스 분리** | API 응답성과 배치 작업 격리 | 코드베이스는 하나, 실행은 API와 Worker 2개 프로세스로 분리. 알림 배치가 API 응답을 막지 않음 | 마이크로서비스: 1인 운영에 과함 | 모듈 간 경계 규칙을 스스로 지켜야 함 | 특정 모듈만 독립 배포·확장이 필요할 때 |
| **Helmet** | 보안 헤더 (CSP, X-Frame-Options 등) | 한 줄 설정으로 기본 보안 헤더 적용 | 직접 헤더 설정 | - | - |
| **`@nestjs/throttler` + Redis 저장소** | 로그인·초대 API 브루트포스 방지 | NestJS 공식 모듈, Redis 저장소로 프로세스 간 카운터 공유 | Nginx `limit_req`: 사용자 단위 제한이 어려움 | - | - |
| **JWT (Access) + Redis (Refresh)** | 로그인 유지, sliding session | 4.1 참고 | 서버 세션 단독 | 4.1 참고 | - |
| **Node.js `crypto`** | 쿠폰 코드 암호화, 토큰 해시 | 내장 모듈이라 의존성 없음. 용도별 알고리즘은 4.2 참고 | Argon2: 비밀번호용 느린 해시라 이 서비스에는 불필요 | - | 사람이 정하는 비밀값(PIN 등)이 생기면 Argon2 도입 |
| **Dayjs** | 만료일 계산, D-day 표시 | 불변 객체, 가벼움, 타임존 플러그인. 프론트와 공통 사용 | date-fns / 네이티브 Temporal: 런타임 지원 확대 시 검토 | moment.js 대비 기능이 적으나 충분 | - |
| **Nanoid** | 외부 노출 ID, 초대 링크 토큰 | URL 친화적이고 짧음, 순차 ID 추측(Enumeration) 방지 | UUID v7: 정렬 가능하지만 링크가 길어짐 | - | - |
| **Pino** | 구조화 로그 (JSON) | 오버헤드가 낮고 `nestjs-pino`로 요청 단위 로그 자동화, CloudWatch 검색에 유리 | Winston: 포맷 자유도가 높지만 느림 | 사람이 바로 읽기 어려움 → 로컬은 `pino-pretty` | - |

### 2.3 데이터 계층

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **PostgreSQL** | 쿠폰, 스페이스, 멤버십, 알림 이력 저장 | 부분 인덱스(미사용 쿠폰 만료순), `timestamptz`로 만료일 타임존 처리, 행 단위 잠금과 격리수준 제어, 점유율 1위 | MySQL: 국내 실무 비중이 높지만 부분 인덱스 미지원 | 국내 공고 중 MySQL 사용 회사와 일부 문법 차이 | - |
| **Prisma** | 타입 안전한 DB 접근, 마이그레이션 이력 관리 | 스키마에서 타입 자동 생성, 마이그레이션 파일로 변경 이력 추적 | TypeORM: 국내 NestJS 실무에서 자주 쓰이나 타입 안정성이 상대적으로 약함 (학습 과제로 이월) / Drizzle | 복잡한 쿼리는 `$queryRaw`로 작성해야 함 | 잠금·격리수준 등 Raw SQL 비중이 커질 때 |
| **Supabase (Postgres 기능만)** | 관리형 PostgreSQL | 무료 플랜, 서울 리전, 표준 PostgreSQL이라 `pg_dump`로 이전 가능. Supabase Auth, Data API는 쓰지 않아 종속성 최소화 | RDS: 크레딧 소진 후 월 약 $20 / Neon: scale-to-zero로 콜드스타트 / EC2 직접 설치: 백업·패치를 직접 책임져야 함 | **무료 플랜에 자동 백업 없음**(→ 3.4 백업 워크플로), 7일 비활성 시 일시정지(매일 도는 알림 배치로 자연 해소), DB 500MB | DB 용량 400MB 도달, 또는 사용자 500명 초과 시 → Supabase Pro 또는 RDS 이전 |
| **Redis** | 초대 링크 TTL, Refresh Token 저장, 레이트 리밋, 캐시 | 0.4 참고. EC2 안의 컨테이너라 추가 비용 0원 | ElastiCache: 월 약 $18로 예산 초과 / Upstash: 무료 명령 수 한도, 외부 네트워크 지연 | 서버와 같은 장애 범위, 메모리 한계 → AOF 영속화 + `maxmemory` 정책 설정 | EC2를 2대 이상으로 늘릴 때 → ElastiCache 이전 |

**Supabase 연결 규칙**
- 앱 런타임은 Supavisor 풀러(transaction mode) 주소를 쓰고, 마이그레이션은 직접 연결(`directUrl`)을 쓴다.
- Data API(PostgREST)를 쓰지 않으므로 비활성화하고, 모든 테이블에 RLS를 켜서 anon 키로 테이블에 접근하는 경로를 차단한다.

### 2.4 파일 스토리지

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **AWS S3** | 쿠폰 이미지(바코드 포함, 민감) 저장, DB 백업 보관 | 현 규모에서 월 100원 수준 (AWS 인터넷 전송 월 100GB 영구 무료), **EC2 IAM 역할로 접근해 비밀키가 필요 없음**, Block Public Access·버킷 정책, lifecycle 규칙으로 30일 후 삭제 정책을 인프라 수준에서 보장 | Cloudflare R2: 비용 0원, S3 호환이지만 IAM 경험이 없고 토큰을 따로 관리해야 함 / Supabase Storage: 무료 전송량 5GB가 가장 먼저 한도에 걸림 | 크레딧 소진 후 소액 과금, 잘못 설정하면 공개 노출 위험 | 월 전송량 80GB 초과 시 → CloudFront(월 1TB 무료) 또는 R2 이전 |
| **sharp** | 장당 200KB 이하 유지 | 업로드 시 리사이즈·압축으로 저장·전송 비용을 통제 | 클라이언트 측 압축 | 서버 CPU 사용 | - |

**이미지 접근 흐름**
1. 클라이언트가 업로드를 요청하면, API가 스페이스 권한을 확인한 뒤 **Presigned PUT URL**(5분)을 발급한다.
2. 클라이언트가 S3에 직접 업로드한다. 서버를 거치지 않으므로 EC2 대역폭과 메모리를 쓰지 않는다.
3. 조회할 때도 권한을 확인한 뒤 **Presigned GET URL**(5분)을 발급한다.
4. 쿠폰이 사용완료되거나 만료되면 객체에 `status=deleted` 태그를 붙이고, lifecycle 규칙이 30일 후 자동 삭제한다.

### 2.5 비동기 작업 (만료 알림 발송)

**담당 기능**: 만료 알림 다이제스트 발송(REQ-004, DEC-16)과 사용완료·만료 쿠폰 30일 후 삭제 배치.

**요구사항**: 만료 알림은 시간 기반 배치이고, 누락되면 서비스 가치가 사라진다.

| 요구 | 설명 |
| --- | --- |
| 영속성 | 서버가 재시작돼도 발송 대기 작업이 유실되지 않음 |
| 재시도 | 메일 API 일시 장애 시 지수 백오프로 재시도, 반복 실패는 별도 상태로 보관 |
| 멱등성 | 재시도해도 같은 알림이 두 번 가지 않음 |
| 예약 실행 | 매일 정해진 시각에 대상 산출 |
| 속도 제한 | 메일 서비스의 요청 제한 준수 (다이제스트 기준 하루 최대 50통 수준이라 부담 낮음) |

**발송 정책**
- **다이제스트(DEC-16)**: 사용자 1명에게 하루 1통, 그날 확인할 쿠폰(만료 7일 전·1일 전)을 묶어서 보낸다. 만료 기준이 "시각"이 아니라 "날짜"이므로 하루 단위로 묶어도 정보 손실이 없다.
- **발송 시각 08:00 (KST)**: 메일을 확인하는 아침 시간대. 이 시각에 서버가 내려가 있었다면 이후 매시 정각에 "오늘 다이제스트를 아직 받지 않은 사용자"를 찾아 따라잡기 발송을 한다.
- **예상 발송량**: 사용자 50명 기준 월 약 1,000통, 하루 최대 50통 이하.

**기술 선택 (DEC-14)**

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **cron(`@nestjs/schedule`) + PostgreSQL 상태 테이블** | 위 5개 요구 | 추가 의존성 없음. 정답 데이터와 작업 상태가 같은 DB에 있어 정합성 문제(DB와 큐의 이중 쓰기)가 없음. 다이제스트로 발송량이 작아 전용 큐의 이점(속도 제한 등)이 작음. 작업 분배를 `FOR UPDATE SKIP LOCKED`로 직접 구현하며 잠금·트랜잭션을 학습 (0.4) | **BullMQ**: 재시도·지연 실행·모니터링 UI 내장, NestJS 공식 모듈. 다만 지금 규모엔 이점이 작고 잠금을 직접 다룰 일이 없음 / **pg-boss**: 같은 원리를 라이브러리로 제공 / **SQS + EventBridge**: 관리형이지만 로컬 개발이 번거로움 / **Kafka, RabbitMQ**: 서비스 간 이벤트 전달용 메시지 브로커라 용도가 다르고 별도 서버 운영 필요 | 재시도·백오프·실패 알림을 직접 구현해야 함, 1분 단위 폴링이 무료 DB에 주는 부하 (작업 수가 적어 미미) | 작업 종류가 늘어날 때(초대 알림, 이미지 후처리 등), 재시도·지연 실행 코드가 복잡해질 때, 발송량이 하루 수천 통을 넘을 때 → BullMQ 이전 |

**동작 방식**
1. **대상 산출** (cron, 매일 08:00 + 이후 매시 정각 따라잡기): 오늘 기준 만료 7일 전·1일 전인 미사용 쿠폰을 조회해, 받을 사용자별로 `notification_log`에 `PENDING` 행을 만든다. `(user_id, digest_date)` 유니크 제약으로 같은 날 같은 사용자의 행은 하나만 생긴다.
2. **작업 가져오기** (worker, 1분마다): `status = 'PENDING' AND next_attempt_at <= now()`인 행을 `FOR UPDATE SKIP LOCKED`로 가져온다. 다른 워커가 잡은 행은 건너뛰므로 워커가 여러 개여도 같은 작업을 두 번 처리하지 않는다.
3. **발송**: 성공하면 `SENT`, 실패하면 `attempt_count`를 늘리고 `next_attempt_at`을 지수 백오프(1분 → 5분 → 30분)로 미룬다.
4. **최종 실패**: 3회 실패하면 `FAILED`로 바꾸고 운영자에게 알린다 (Sentry). 원인 확인 후 수동으로 `PENDING`으로 되돌려 재발송한다.

| `notification_log` 주요 칼럼 | 설명 |
| --- | --- |
| `user_id`, `digest_date` | 유니크 제약 (멱등성) |
| `status` | `PENDING` / `SENT` / `FAILED` |
| `attempt_count`, `next_attempt_at` | 재시도 관리 |
| `last_error`, `sent_at` | 실패 원인, 발송 시각 |

### 2.6 외부 통합 서비스

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **Kakao OAuth** | 로그인 (REQ-001) | 국내 모바일 사용자 친화도 최상, 비밀번호를 저장하지 않아 유출 리스크 제거 | 자체 회원가입: 비밀번호 관리 부담 | 카카오 장애나 정책 변경 시 로그인 불가 | 사용자 요청 시 구글 OAuth를 추가하고 계정 연동 |
| **Resend** | 만료 알림 다이제스트 발송 (REQ-004) | 다이제스트 기준 발송량(월 약 1,000통, 하루 최대 50통)이 무료 한도(월 3,000통, 하루 100통) 안에 들어옴. 설정이 가장 간단해, Redis·Docker·GitHub Actions 등 학습 비중이 큰 기술에 시간을 쓸 수 있음. `MailService` 인터페이스 뒤에 구현해 교체 가능 (DEC-15) | **AWS SES**: 1,000통당 $0.10로 가장 저렴하고 AWS를 쓰는 회사에서 흔하며 EC2 IAM 역할로 키 없이 발송 가능. 다만 샌드박스 해제 신청이 필요하고 거절될 수 있어 v1.0 일정 리스크 / **NCP·NHN Cloud**: 세금계산서·알림톡 통합이 강점이나 사업자등록 전이라 이점이 작음 / **SendGrid**: 무료 플랜 종료 / Brevo·Mailjet 등 | API 키를 SSM에 보관해야 함, AWS 경험이 남지 않음, 무료 플랜 하루 100통 제한. **전제 조건**: 카카오 이메일은 동의항목(`account_email`)에 비즈 앱 설정이 필요하고 사용자가 거부할 수 있어, 이메일 없는 사용자 처리 방안이 필요함 (8.2) | 하루 발송량이 80통(무료 한도의 80%)을 넘을 때 → Resend 유료 또는 SES 이전 / 사업자등록 후 알림톡 도입 시 → 국내 통합 서비스 검토 |
| **Sentry** | 프론트·백엔드 에러 추적 | 무료 플랜, NestJS·Next.js 공식 SDK, 프론트·백엔드 통합 | GlitchTip(자체 호스팅) | 무료 플랜 이벤트 수 제한 | 월 이벤트 한도의 80% 도달 시 샘플링 조정 |

### 2.7 테스트 및 품질

| 기술 | 해결하는 요구 | 선택 이유 | 검토한 대안 | 트레이드오프 | 재검토 트리거 |
| --- | --- | --- | --- | --- | --- |
| **Jest** (백엔드) | 단위·통합 테스트 | NestJS CLI 기본값이고 공식 문서 예제가 모두 Jest | Vitest: 빠르지만 NestJS 데코레이터 메타데이터 처리에 SWC 플러그인 설정이 필요 | Vitest 대비 느림 | - |
| **Supertest** | API 통합 테스트 | NestJS 공식 e2e 예제 구성 | - | - | - |
| **실제 PostgreSQL·Redis로 통합 테스트** | 잠금, 트랜잭션, TTL 동작 검증 | 모킹으로는 동시성·격리수준 동작을 검증할 수 없음. 로컬은 Docker Compose, CI는 GitHub Actions `services` | DB 모킹 | 테스트 실행 시간 증가 | - |
| **Vitest** (프론트) | 컴포넌트·훅 테스트 | Vite 기반으로 빠르고 ESM 친화적, 문법이 Jest와 거의 같음 | Jest | 백엔드와 도구가 둘로 나뉨 (문법이 같아 부담 적음) | - |
| **Playwright** | 핵심 사용자 흐름 E2E | 로그인 → 쿠폰 등록 → 사용완료 흐름 회귀 방지 | Cypress | 느리고 무거움 | v1.0 출시 전 핵심 흐름 3개만 작성 |
| **ESLint + Prettier** | 코드 일관성 | 표준 도구 | Biome | - | - |
| **Lighthouse** | 랜딩 SEO·성능 점검 | NFR 목표 검증 (nfr.md 1장) | - | - | 배포마다 CI에서 실행 검토 |

---

## 3. 인프라 및 배포

### 3.1 배포 구성

| 컴포넌트 | 배포 환경 | 비고 |
| --- | --- | --- |
| 프론트 | Cloudflare Workers (OpenNext) | `main` 머지 시 자동 배포 |
| 백엔드 (API, Worker, Redis, Nginx) | EC2 t4g.small (ARM, 2GB) + Docker Compose | Elastic IP 1개 |
| DB | Supabase PostgreSQL (서울) | EC2와 같은 리전 |
| 이미지·백업 | S3 (서울) | private 버킷 |
| 컨테이너 이미지 | GitHub Container Registry (GHCR) | ARM64 이미지 빌드 |
| 비밀값 | SSM Parameter Store (SecureString) | EC2 IAM 역할로 조회 |
| DNS·TLS | Cloudflare | `도메인` → 프론트, `api.도메인` → EC2 |

### 3.2 서버 실행 환경 선택

| 후보 | 월 비용(대략) | 장점 | 단점 | 판단 |
| --- | --- | --- | --- | --- |
| **EC2 + Docker Compose** | 약 $20 (인스턴스 + EBS + IPv4) | 비용 예측 가능, IAM·보안그룹·VPC 등 AWS 기본기, 컨테이너 원리 학습 | 단일 장애점, OS 패치를 직접 관리 | ✅ 채택 |
| Lightsail | 약 $7~12 | 가장 저렴, IPv4 포함 | AWS 표준 서비스(IAM 역할, VPC)와 분리돼 실무 이전성이 낮음 | 탈락 (4번 축) |
| ECS Fargate + ALB | 약 $35 이상 (ALB 고정비 포함) | 서버 관리 불필요, 실무 표준 | ALB 고정비로 예산 대부분 소진 | 재검토 트리거 대상 |
| Render / Fly.io 유료 | 약 $7~ | 간편함 | AWS 경험이 남지 않음 | 탈락 (4번 축) |

**재검토 트리거**: 서버를 2대 이상으로 늘려야 할 때(CPU 70% 이상 지속, 무중단 배포 필요), 또는 월 예산 여유가 생길 때 → 같은 Docker 이미지로 ECS Fargate 이전.

### 3.3 Docker Compose 구성

| 서비스 | 역할 | 비고 |
| --- | --- | --- |
| `nginx` | TLS 종료(Cloudflare Origin 인증서), 리버스 프록시, 요청 크기 제한 | Cloudflare IP에서 오는 443 요청만 허용 |
| `api` | NestJS HTTP 서버 | 헬스체크 `/health` |
| `worker` | NestJS 비동기 작업 프로세스 | API와 같은 이미지, 실행 명령만 다름 |
| `redis` | 캐시, 세션(Refresh Token), 초대 토큰, 레이트 리밋 | AOF 영속화, 외부 포트 비공개 |

- 로컬 개발은 같은 Compose 파일에 개발용 설정을 덮어써서(`compose.override.yml`) 실행한다. 로컬 DB는 PostgreSQL 컨테이너를 쓴다.
- 모든 서비스에 `restart: unless-stopped`를 설정하고 메모리 한도를 지정한다.

### 3.4 CI/CD (GitHub Actions)

| 워크플로 | 트리거 | 단계 |
| --- | --- | --- |
| `ci.yml` | PR 생성·업데이트 | lint → 타입 체크 → 단위 테스트 → 통합 테스트(`services`: postgres, redis) → 빌드 |
| `deploy.yml` | `main` 머지 | ARM64 Docker 이미지 빌드 → GHCR push(커밋 SHA 태그) → EC2에서 `docker compose pull && up -d` → `prisma migrate deploy` → 헬스체크 |
| `backup.yml` | 6시간마다 (schedule) | `pg_dump` → 압축 → S3 업로드 (lifecycle로 30일 보관). **6시간인 이유**: Supabase 무료 플랜은 자동 백업이 없어 이 주기가 곧 최대 데이터 손실 범위(RPO)가 됨. 매일 1회면 최대 24시간치를 잃지만 6시간이면 6시간치로 줄어들고, 비용은 둘 다 0원(GitHub Actions 월 약 240분, 무료 2,000분 이내). 더 짧게 하면 Supabase 무료 DB에 덤프 부하가 잦아지는 데 비해 이득이 작음 |
| `restore-drill.yml` | 수동 실행 | 최신 백업을 임시 DB에 복원해 검증 (월 1회) |

- **인증**: GitHub Actions는 액세스 키 대신 **OIDC로 AWS IAM 역할을 위임받는다**. 장기 키를 저장하지 않는다.
- **EC2 접속**: SSH 포트(22)를 열지 않고 SSM Run Command로 배포 명령을 실행한다.
- **롤백**: 이전 커밋 SHA 태그로 이미지를 다시 지정하고 `up -d`를 실행한다. DB 마이그레이션은 되돌리기 어려우므로 **확장 후 축소(expand → contract)** 방식으로 작성한다.

### 3.5 월 비용 예산

| 항목 | 월 비용(대략) | 비고 |
| --- | --- | --- |
| EC2 t4g.small | 약 $15 | |
| EBS gp3 20GB | 약 $2 | |
| 퍼블릭 IPv4 (Elastic IP) | 약 $3.6 | |
| S3 (이미지 + 백업) | 1달러 미만 | 전송 월 100GB 무료 |
| SSM Parameter Store, CloudWatch | 0원 | 표준 티어, 무료 한도 내 |
| Cloudflare, Supabase, Sentry, GHCR | 0원 | 무료 플랜 |
| 도메인 | 약 1,500원 | 연 단위 결제를 월로 환산 |
| **합계** | **약 $21 (약 3만 원)** | 상한 5만 원 |

- 2025년 7월 이후 개설한 AWS 계정은 크레딧($100~200, 최대 6개월)으로 초기 비용을 충당한다.
- **AWS Budgets** 알림을 $15(경고), $30(위험)으로 설정한다.
- 금액은 설계 시점 추정치이며, 구축 시 AWS 요금 계산기로 다시 확인한다.

---

## 4. 보안 설계

### 4.1 인증·인가

| 항목 | 구현 방식 | 선택 이유 | 비고 |
| --- | --- | --- | --- |
| **인증** | Kakao OAuth 로그인 후 자체 JWT 발급 | 비밀번호를 저장하지 않음 (REQ-001) | - |
| **Access Token** | JWT, 30분, 서버에 저장하지 않음(stateless) | 요청마다 DB·Redis 조회 없이 검증 | 즉시 폐기가 불가능하므로 만료 시간을 짧게 유지 |
| **Refresh Token** | 랜덤 토큰, 2주, **Redis에 SHA-256 해시로 저장**, 사용할 때마다 새 토큰으로 교체(로테이션) | 탈취 시 Redis에서 즉시 폐기 가능(강제 로그아웃). 이미 사용된 토큰이 다시 오면 탈취로 보고 해당 사용자의 모든 세션 폐기 | v0.1의 "JWT 블랙리스트 필요?" 고민을 이 구조로 해소 |
| **토큰 저장 위치** | 두 토큰 모두 HttpOnly, Secure, SameSite=Lax 쿠키 | JS로 접근할 수 없어 XSS 탈취 방지 | 프론트(`도메인`)와 API(`api.도메인`)가 같은 사이트라 1차 쿠키로 동작 |
| **권한 제어** | 스페이스 멤버십 Guard: 요청한 리소스의 스페이스에 속한 멤버인지 확인 (DEC-3) | 인증(누구인지)과 인가(이 데이터에 접근 가능한지)를 분리 | 이미지 Presigned URL 발급 전에도 동일하게 검사 |
| **모바일 앱 (v2.0)** | 쿠키 대신 Authorization 헤더 방식 추가 | 앱은 브라우저 쿠키를 쓰지 않음 | v2.0에서 설계 |

### 4.2 데이터 보호

| 데이터 | 방식 | 이유 |
| --- | --- | --- |
| 기프티콘 코드 | **AES-256-GCM 암호화** | 사용할 때 원문을 보여 줘야 하므로 복호화 가능해야 함. GCM은 변조 여부도 검증 |
| 쿠폰 중복 체크 (DEC-7) | 코드 해시를 쓰지 않음. 저장 직전 같은 스페이스에서 `브랜드 + 금액 + 만료일`이 같은 쿠폰을 조회해 경고 | v0.1에서 코드 해시 컬럼을 검토했으나, 코드 없이 이미지만 올리거나 오타가 있으면 잡지 못해 비용 대비 효과가 낮다고 판단해 기각 (DEC-7). 반복 문제가 생기면 HMAC 블라인드 인덱스나 이미지 유사도 검사를 재검토 |
| Refresh Token, 초대 토큰 | **SHA-256 해시** | 서버가 만든 256비트 랜덤값이라 추측이 불가능해 느린 해시가 필요 없음. DB나 Redis가 유출돼도 원문 토큰은 노출되지 않음 |
| 전송 구간 | TLS (Cloudflare ↔ 사용자, Cloudflare ↔ EC2 Origin 인증서, Full Strict) | 전 구간 암호화 |
| 로그 | 쿠폰 코드, 토큰, 이메일 마스킹 (Pino `redact`, Sentry `beforeSend`) | 로그에 원문이 남으면 DB 암호화가 무의미해짐 |
| 암호화 키 | SSM Parameter Store SecureString | 코드나 `.env`에 키를 두지 않음. 키 버전을 기록해 로테이션 가능하게 설계 |

### 4.3 API 보안

| 항목 | 구현 방식 | 이유 |
| --- | --- | --- |
| **CORS** | 허용 origin을 `https://도메인` 하나로 제한, `credentials: true` | 같은 사이트 구조라 v0.1의 Cloudflare Workers 프록시가 불필요 |
| **레이트 리밋** | `@nestjs/throttler` + Redis. 로그인·초대 수락 1분 5회, 일반 API 1분 100회 | 브루트포스 방지, 프로세스 간 카운터 공유 |
| **입력 검증** | DTO + `class-validator` (전역 ValidationPipe, `whitelist: true`) | 예상하지 않은 필드 차단 |
| **보안 헤더** | Helmet | 2.2 참고 |
| **CSRF** | SameSite=Lax 쿠키 + 상태 변경 요청(POST/PATCH/DELETE)에 Origin 헤더 검증 | 쿠키 인증은 브라우저가 쿠키를 자동으로 보내므로 CSRF 대책이 따로 필요. **Helmet과 CORS는 CSRF 방어 수단이 아님** (CORS는 응답을 읽을 수 있는지를 정할 뿐, 요청 자체를 막지 못함) |

### 4.4 인프라 보안

| 항목 | 구현 방식 |
| --- | --- |
| 계정 | 루트 계정 MFA, 일상 작업은 IAM 사용자(또는 Identity Center) 사용 |
| 키 관리 | **장기 액세스 키를 발급하지 않음**. EC2는 IAM 역할, GitHub Actions는 OIDC |
| 네트워크 | 보안그룹 인바운드는 Cloudflare IP 대역의 443만 허용, SSH 미개방 (SSM Session Manager 사용) |
| EC2 | IMDSv2 강제, 자동 보안 업데이트(`unattended-upgrades`) |
| S3 | Block Public Access, 서버 측 암호화(SSE-S3), 버킷 정책으로 EC2 역할만 접근 |
| Supabase | Data API 비활성화, 전 테이블 RLS 활성화, DB 비밀번호는 SSM에 보관 |
| 의존성 | Dependabot, CI에서 `npm audit`, 이미지 취약점 스캔(Trivy) |
| 비용 | AWS Budgets 알림 (3.5) |

---

## 5. 데이터 일관성·동시성 설계

| # | 시나리오 | 위험 | 설계 | 검증 방법 |
| --- | --- | --- | --- | --- |
| 5.1 | 미사용 쿠폰 만료순 조회 (REQ-006) | 쿠폰 증가 시 전체 스캔 | `(space_id, expires_at) WHERE status = 'UNUSED'` 부분 인덱스 (쿠폰-스페이스 관계가 연결 테이블로 정해지면 연결 테이블 기준으로 조정, 8.2 참고) | 시드 데이터 10만 건으로 인덱스 전후 `EXPLAIN ANALYZE` 비교 기록 |
| 5.2 | 초대 링크 동시 수락 (DEC-3) | 1회성 링크로 두 명이 가입 | Redis `GETDEL`로 토큰을 원자적으로 소비 → DB 트랜잭션에서 멤버 생성. 트랜잭션 실패 시 보상 처리 | 동시 요청 통합 테스트 |
| 5.3 | 사용완료 동시 처리 (DEC-1) | 두 멤버가 동시에 누름, 상태 덮어쓰기 | **낙관적 락**(`version` 컬럼, `UPDATE ... WHERE version = ?`). 실패 시 "이미 사용 처리됨" 응답 | 비관적 락(`SELECT ... FOR UPDATE`)과 비교 실험 후 결과 기록 |
| 5.4 | 알림 재시도 중복 발송 | 같은 다이제스트 2회 발송 | `notification_log (user_id, digest_date)` 유니크 제약, 발송 전 선점 기록 | 재시도·따라잡기 발송 시나리오 테스트 |
| 5.5 | 쿠폰 중복 등록 (DEC-7) | 같은 쿠폰이 두 개가 되어 사용완료가 연동되지 않음 | 강제 차단 대신 경고: 같은 스페이스에서 `brand, amount, expires_at`이 같고 삭제되지 않은 쿠폰을 조회해 "비슷한 쿠폰이 있습니다" 모달 표시. 브랜드는 드롭다운(주요 브랜드 + 기타 직접 입력)으로 표기 차이를 줄임 | 조회 범위(스페이스, 삭제 상태) 테스트 |
| 5.6 | 격리수준 | 조회 중 변경으로 인한 불일치 | 기본 `READ COMMITTED`. 정산성 조회가 생기면 `REPEATABLE READ` 검토 | 격리수준별 동작 실험 기록 |

---

## 6. 확장성 및 재검토 트리거

| 항목 | 현재 (v1.0) | 재검토 트리거 | 다음 단계 |
| --- | --- | --- | --- |
| 서버 | EC2 1대 | CPU 70% 이상 지속, 무중단 배포 필요 | 인스턴스 상향 → ECS Fargate + ALB |
| DB | Supabase 무료 | 용량 400MB, 사용자 500명 | Supabase Pro 또는 RDS |
| Redis | EC2 내 컨테이너 | 서버 2대 이상 | ElastiCache |
| 이미지 전송 | S3 직접 | 월 전송 80GB | CloudFront 또는 R2 |
| 메시지 브로커 | 없음 | 서비스 분리, 이벤트 기반 연동 필요 | Kafka / RabbitMQ |
| 실시간 알림 | 없음 | v2.0 앱 출시 | WebSocket 또는 푸시 알림 |
| 인프라 관리 | 콘솔 수동 구성 (구성 과정을 문서로 기록) | v2.0 앱 출시 | Terraform 등 IaC |

---

## 7. 에러 처리 및 모니터링

### 7.1 에러 처리

| 상황 | 대응 방식 | 도구 |
| --- | --- | --- |
| 백엔드 예외 | 전역 Exception Filter에서 표준 에러 응답 `{ code, message, traceId }`으로 변환, 5xx만 Sentry 전송 | NestJS Filter, Sentry |
| 비즈니스 에러 | 도메인별 에러 코드 체계 (예: `COUPON_ALREADY_USED`, `INVITE_EXPIRED`) | api-design.md에 목록화 |
| 외부 API 실패 (카카오, 메일) | 타임아웃 설정, 알림 작업은 지수 백오프 재시도 후 `FAILED` 상태로 보관 및 알림 | 2.5 |
| 네트워크 에러 (프론트) | TanStack Query 재시도, 사용자에게 재시도 버튼 제공 | TanStack Query |
| 사용자 입력 에러 | 프론트 Zod 검증 + 서버 DTO 검증 이중 적용 | Zod, class-validator |

### 7.2 모니터링

| 항목 | 방식 | 알림 기준 |
| --- | --- | --- |
| 에러 추적 | Sentry (프론트·백엔드) | 새 에러 유형 발생 시 즉시 |
| 서버 로그 | Pino JSON → Docker 로그 → CloudWatch Logs (보존 30일) | - |
| 서버 지표 | CloudWatch (CPU, 메모리, 디스크) | CPU 80% 10분 지속, 디스크 80% |
| 가용성 | 외부 업타임 모니터 (예: UptimeRobot 무료)로 `/health` 확인 | 2회 연속 실패 |
| 비즈니스 지표 | 일일 알림 발송 성공·실패 수, `FAILED` 건수, 오래 머문 `PENDING` 건수 | 실패율 1% 초과, `FAILED` 1건 이상, 1시간 넘은 `PENDING` 존재 |
| 백업 | `backup.yml` 실패 알림 | 실패 즉시 |

---

## 8. 주요 결정 요약 및 미결정 사항

### 8.1 확정된 결정

| 결정 | 선택 | 핵심 근거 | 포기한 대안 | DEC |
| --- | --- | --- | --- | --- |
| 목표 전환 | 운영 가능한 v1.0 | 실무 수준 설계, 1인 실운영 | 2주 MVP | DEC-8 |
| 인프라 구성 | Cloudflare + EC2 + Supabase + S3 하이브리드 | 비용 상한 내에서 표준 인터페이스 기반, 이전 경로 확보 | AWS 전면 관리형 (월 10만 원 이상) | DEC-9 |
| 프론트 | Next.js + Cloudflare Workers | 랜딩 SEO, 상업적 이용 가능 | Vercel Hobby | DEC-9 |
| 백엔드 | NestJS 모듈러 모놀리스 (API·Worker 분리) | 도메인 경계, 국내 실무 표준 | Express, 마이크로서비스 | - |
| DB | PostgreSQL + Prisma | 부분 인덱스, 타입 안정성 | MySQL, TypeORM | DEC-12 |
| Redis | v1.0 도입 | 초대 TTL, 토큰 폐기, 레이트 리밋 | 도입 연기 | DEC-10 |
| 배포 | Docker Compose + GitHub Actions | 재현성, 롤백, 품질 게이트 | 플랫폼 자동 배포 | DEC-11 |
| 이미지 | S3 | IAM 역할, lifecycle, 사실상 무료 | R2, Supabase Storage | DEC-9 |
| 해시·암호화 | 용도별 알고리즘(코드는 AES-256-GCM, 토큰은 SHA-256), Argon2 제거 | 비밀번호가 없는 서비스 | Argon2 일괄 적용 | DEC-13 |
| 비동기 작업 | cron + PostgreSQL 상태 테이블 직접 구현 | 발송량이 작아 전용 큐 이점이 작음, 의존성 최소화, 잠금 학습 | BullMQ, pg-boss, SQS, Kafka | DEC-14 |
| 메일 | Resend | 무료 한도 내, 설정 간단해 핵심 기술 학습에 집중 | AWS SES (샌드박스 거절 리스크), 국내 클라우드 | DEC-15 |
| 알림 발송 단위 | 하루 1통 다이제스트 (08:00 KST) | 만료 기준이 날짜라 묶어도 손실 없음, 메일 수와 피로도 감소 | 쿠폰별 개별 발송 | DEC-16 |

### 8.2 미결정 사항 🔍

| 항목 | 후보 | 결정에 필요한 것 | DEC |
| --- | --- | --- | --- |
| 이메일 없는 사용자 처리 | 이메일 동의 필수화 / 알림 미수신 안내 / 알림 이메일 별도 입력 | 카카오 비즈 앱 설정 가능 여부 확인 | - |
| 쿠폰-스페이스 관계 | 쿠폰 1개가 여러 스페이스에 노출(연결 테이블) / 쿠폰은 한 스페이스에만 소속(`space_id`) | DEC-1(여러 스페이스 공유 전제)과 기존 스키마 예시(`space_id` 하나)가 어긋남. 스페이스 삭제 시 쿠폰 처리 방식도 함께 결정 | - |

---

*작성일: 2026-07-20* *마지막 업데이트: 2026-11-30 (v1.0 전면 개정, 알림 다이제스트·백업 주기·v0.1 검토 결과 반영)*
