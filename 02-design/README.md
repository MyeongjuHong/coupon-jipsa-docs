# 설계 단계

## 📌 단계 소개

기획을 바탕으로 **"어떻게 만들지"** 를 기술적으로 설계하는 단계입니다.

시스템 아키텍처, 데이터베이스 설계, API 명세, UI/UX 설계 등을
상세히 정의하여 개발팀이 바로 코딩할 수 있도록 준비합니다.

---

## 📋 산출물 목록

| 문서            | 파일명                                     | 설명                                  |
| --------------- | ------------------------------------------ | ------------------------------------- |
| 시스템 아키텍처 | [architecture.md](./architecture.md)       | 전체 시스템 구조 및 기술 스택         |
| 기능 정책서     | [feature-policies.md](./feature-policies.md) | 탈퇴·권한·삭제 등 기능 정책과 선택 이유 |
| DB 설계         | [database-schema.md](./database-schema.md) | ERD, 테이블 정의, 인덱스              |
| API 명세        | [api-design.md](./api-design.md)           | REST API 엔드포인트 및 요청/응답 스펙 |
| UI 설계         | [ui-design.md](./ui-design.md)             | 화면정의서, 와이어프레임, 컴포넌트    |

---

## 🏗️ 아키텍처 방향

### 기술 스택 (v1.0)

> 선정 원칙과 근거는 [architecture.md](./architecture.md) 0장 참고

- **프론트엔드**: Next.js + React + TypeScript (Cloudflare Workers 배포)
- **백엔드**: NestJS + TypeScript (API·Worker 프로세스 분리)
- **데이터베이스**: PostgreSQL (Supabase) + Prisma
- **캐시·세션**: Redis
- **스토리지**: AWS S3
- **인프라**: AWS EC2 + Docker Compose + Nginx
- **CI/CD**: GitHub Actions
- **인증**: 카카오 OAuth + JWT (Refresh Token 로테이션)
- **모니터링**: Sentry, CloudWatch
- **알림**: Resend 이메일 다이제스트, cron + PostgreSQL 상태 테이블로 발송 작업 관리

### 아키텍처 패턴

- **레이어드 아키텍처**: 프레젠테이션 → 비즈니스 로직 → 데이터 접근
- **모듈러 모놀리스**: 하나의 코드베이스를 도메인 모듈(인증, 스페이스, 쿠폰, 알림)로 분리하고, API와 Worker 두 프로세스로 실행
- **REST API**: 클라이언트-서버 통신
- **마이크로서비스**: 채택하지 않음. 특정 모듈의 독립 배포가 필요해질 때 재검토

---

## 🔐 보안 및 비기능 요구사항

자세한 내용은 [기획 단계 NFR](../01-planning/nfr.md) 참고

### 주요 보안 고려사항

- 카카오 OAuth로 인증, Refresh Token은 Redis에서 로테이션·폐기
- 기프티콘 코드는 AES-256-GCM 암호화, 쿠폰 중복은 번호 HMAC으로 판단해 업로드 차단 (DEC-7)
- 스페이스별 멤버 기반 권한 제어
- 전 구간 TLS, 장기 액세스 키 없는 AWS 접근 (IAM 역할, OIDC)

---

## ✅ 체크리스트

- [x] 시스템 아키텍처 v1.0 개정
- [x] 큐(DEC-14), 메일(DEC-15), 알림 단위(DEC-16) 결정
- [x] 이메일 없는 사용자 처리(DEC-18), 쿠폰-스페이스 연결 테이블(DEC-1) 결정
- [x] 쿠폰 중복 차단·공유 권한(DEC-7), 바코드·QR 인식 v1.0 포함(DEC-19) 결정
- [x] 쿠폰번호 정규화 규칙 확정 (아키텍처 2.8.2, QR은 B안)
- [x] v1.0 설계 최종 정합성 검토
- [ ] 스키마 전 기능 정책 13개 결정 ([기능 정책서](./feature-policies.md), 3/13 완료)
- [ ] DB 스키마 설계 (`database-schema.md`)
- [ ] DB ERD 작성
- [ ] API 명세 확정
- [ ] UI/UX 디자인 완성
- [ ] 다음 단계: 개발 시작

---

## 📚 참고 자료

- [기획 단계](../01-planning/) - 요구사항 분석 결과
- [프로젝트 개요](../project-overview.md) - 전체 프로젝트 정보

---
