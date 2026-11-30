Chatwoot 코드를 확인한 결과 중요한 사실이 몇 가지 나왔습니다. 이 내용을 바탕으로 **지식관리 포털 제안**과 **5가지 보충 설계안**을 정리했습니다.

---

## 1. 지식관리 포털 제안: **하이브리드(Chatwoot Help Center + Luna 동기화·승인 게이트)** 추천

코드에서 확인한 Chatwoot v4.20.1 커뮤니티 플랜의 실제 동작은 다음과 같습니다.
- `help_center` 기능은 **무료(Community)에서도 켜져 있습니다.**
- `Article` 모델에 `status: draft | published | archived`, `locale` (en/tl 다국어 연결 `associated_article_id`), `meta`(JSONB), `updated_at`, `author_id`가 이미 있습니다.
- `ArticlePolicy`를 보면 **일반 Agent는 조회만 가능하고, 생성·수정·발행·삭제는 `administrator`만 가능**합니다. 유료 커스텀 역할 없이도 작성·발행 권한이 자연스럽게 잠깁니다.
- **한계 3가지:** ① 아티클 변경용 웹훅 이벤트가 없습니다(`ALLOWED_WEBHOOK_EVENTS`에 없음). ② `effective_date`(시행일)·`version` 전용 컬럼이 없습니다. ③ 초안 작성자와 발행 승인자를 분리하는 2단계 결재 역할이 없습니다.

### 두 선택지 비교

| 기준 | A안: Chatwoot Help Center 활용 + Luna 동기화 **(추천)** | B안: 별도 Knowledge Portal 신규 개발 |
|---|---|---|
| 개발 공수 | **약 1.0 ~ 1.5 MD** (에디터·다국어·카테고리 UI 재사용) | **약 3.5 ~ 5.0 MD** (인증·에디터·버전·다국어 UI 전부 제작) |
| 운영 편의성 | 상담원·관리자가 이미 쓰는 Chatwoot 한 화면에서 관리, 고객용 공개 FAQ 페이지도 자동 제공 | 별도 URL·별도 계정 관리 필요 |
| 승인·시행일·버전 | `meta` JSON 또는 문서 상단 YAML 메타 + Luna 측 승인 테이블로 보완 가능 | 처음부터 자유롭게 설계 가능 |
| 8 MD 예산 적합성 | **적합** | Track B 단독으로 예산 절반 이상 소모 |

### 추천 설계 (승인 흐름 + Luna RAG 동기화)
1. **작성(Draft):** 담당자가 Chatwoot Help Center에서 `draft` 상태로 작성합니다. 본문 상단에 간단한 메타 블록(`effective_date: 2026-12-01`, `doc_version: 1.2`, `audience: public`)을 넣거나 Luna Admin UI에서 메타만 지정합니다.
2. **승인(Publish):** 관리자(`administrator`)가 검토 후 `published`로 바꾸면 승인 완료로 간주합니다. (작성자/승인자 2인 분리가 꼭 필요하면 Luna Admin 화면에 `[Sync & Approve]` 버튼을 두어 2차 승인된 문서만 `approved=True`로 색인합니다.)
3. **Luna RAG 동기화 (Pull + 수동 즉시 반영):**
   - Chatwoot에 문서 웹훅이 없으므로, Luna가 **5분 주기 폴링**(`GET /api/v1/accounts/{id}/portals/{slug}/articles`) + Admin 대시보드의 **`[지금 동기화]` 버튼**(`POST /admin/knowledge/sync`) 두 가지를 모두 제공합니다.
   - `status == published`이고 `effective_date <= today`인 문서만 `pgvector`에 `approved=True`로 업서트하고, `archived`/`draft`로 바뀐 문서는 즉시 비활성화합니다. `updated_at` 해시가 바뀐 문서만 재임베딩해 비용을 아낍니다.

---

## 2. 나머지 4개 영역 보충 설계 방향

### ① Enterprise 미구매에 따른 대체 설계 (`roles.yml`, `audit/policy.yml`, `sso.env.example` 개편)

코드 확인 결과 **Google OAuth2와 TOTP 2단계 인증(`two_factor_authenticatable`)은 Community 플랜에도 내장**되어 있습니다. SAML만 유료입니다.

- **역할(`roles.yml` 재설계):**
  - Chatwoot 내부는 무료 기본 역할 2개(`agent`, `administrator`)와 **Team 분리**(`tracking_support`, `rates_branch`, `complaints`, `scam_security`, `general_support`)로 운영합니다.
  - `auditor`(읽기 전용 감사자)와 `supervisor`용 통계·감사 열람 권한은 Chatwoot를 고치지 않고 **Luna Admin Dashboard 쪽 RBAC**으로 분리합니다.
- **감사 로그(`audit/policy.yml` 재설계):**
  - 유료 `audit_logs` 플래그 의존을 제거합니다.
  - 대화 배정·상태 변경·메시지·전환 이벤트는 이미 계정 웹훅(`conversation_updated`, `conversation_status_changed`, `message_created`)으로 Luna에 들어오고 있으므로, **Luna의 PostgreSQL `audit_events` 테이블에 통합 기록**하고 매일 S3(90일 Hot → 7년 Glacier, PII 마스킹 적용)로 내보냅니다.
- **인증/SSO(`sso.env.example` 재설계):**
  - PHLPost가 Google Workspace를 쓰면 내장 `GOOGLE_OAUTH_CLIENT_ID`를 그대로 사용합니다.
  - SAML/OIDC IdP라면 ALB 앞단 **AWS Cognito / OAuth2-Proxy 리버스 프록시 인증** + Chatwoot 계정 사전 생성(`ENABLE_ACCOUNT_SIGNUP=false`) + 전 상담원 **내장 OTP MFA 의무화**로 구성합니다.

### ② 상담원 전환(Handover) 정책서 설계안
- **사유별 팀·라벨·우선순위 자동 매핑** (`app/chatwoot.py`에 팀 배정·라벨·우선순위 API 호출 추가):
  - `CONFIRMED_SCAM` / `SUSPECTED_SCAM` → 팀 `fraud-security`, 라벨 `scam-alert`, 우선순위 `urgent`
  - `COMPLAINT_OR_CLAIM` → 팀 `claims-complaints`, 라벨 `formal-complaint`, 우선순위 `high`
  - `TRACKING_ANOMALY` → 팀 `parcel-tracing`, 라벨 `tracking-exception`, 우선순위 `high`
  - `CUSTOMER_REQUESTED` / `REPEATED_FAILURE` / `LOW_CONFIDENCE` → 팀 `general-support`, 우선순위 `medium`
- **업무시간 외(After-hours) 처리:** Chatwoot Inbox `working_hours`를 활성화(예: 월–금 08:00–17:00 PHT)하고, 업무시간 외 에스컬레이션 시에는 상태는 `open` + 팀 배정을 유지하되 고객에게 *"상담 가능 시간(평일 08:00–17:00 PHT)에 우선 순위로 연락드리며 접수번호는 #…입니다"* 안내를 보냅니다.
- **재오픈(Reopen) 정책:** 상담원이 `resolved` 처리한 대화에 고객이 새 메시지를 보내면 **24시간 이내면 직전 상담원(`open`) 유지**, **24시간 경과 시 새 문의로 보고 `pending`(Luna 응대) 복귀**.
- **응답 SLA (커뮤니티 대체 구현):** 유료 `sla` 기능 대신 Luna 워커가 `open` 전환 후 미응답 경과 시간을 감시해(`urgent` 15분, `high` 1시간, `medium` 4시간) 초과 시 대화 비공개 노트 경고 + CloudWatch/SNS 알림을 발송합니다.

### ③ 관리자 대시보드 및 Admin API 인증 설계안
- **Admin API 인증:** `/admin/*` 전체에 Bearer API Key(내부 서비스용) + JWT/OIDC 세션(`supervisor`, `auditor`, `admin` 역할 구분) 미들웨어를 즉시 추가합니다.
- **화면 구성 (경량 웹 UI — Luna 내 정적 SPA 또는 별도 라우트):**
  1. **실시간 운영 현황:** 총 대화 수, AI 자동 해결률(Deflection Rate), 상담원 전환율 및 사유별 분포, SLA 초과 건수
  2. **비용·성능:** 일/월 OpenAI 토큰·비용 추이, 예산 소진율, 평균 응답 지연(p50/p95)
  3. **품질·감사:** 골든셋 평가 실행 결과(Release Gate), PII 마스킹된 감사 로그 검색 및 CSV/S3 내보내기
  4. **지식·제어:** Help Center 즉시 동기화 버튼, 특정 대화 AI/상담원 소유권 강제 전환
- **PHLPost API 연동 대비:** 다음 주 명세 수령 즉시 끼워 넣을 수 있도록 추적·요금·지점·민원 4개 어댑터의 인터페이스 계약, 타임아웃/서킷브레이커, 장애 시 자동 에스컬레이션 규칙만 이번 주에 먼저 고정합니다.

### ④ 운영 배포 아키텍처 보완 설계안 (`philpost-infrastructure`)
- **네트워크·컴퓨팅:** Public Subnet(ALB + NAT Gateway) / Private Subnet(ECS Fargate `chatwoot-web`, `chatwoot-sidekiq`, `luna` + RDS Postgres 16 `pgvector` + ElastiCache Redis 7). 모든 보안 그룹 최소 권한 연결.
- **시크릿·보안:** AWS Secrets Manager(`OPENAI_API_KEY`, `CHATWOOT_BOT_TOKEN`, `WEBHOOK_HMAC_SECRET`, DB/Redis 암호, Admin 키), ACM TLS 인증서, ALB WAF 기본 룰셋.
- **이미지 빌드 방식 전환:** 깨지기 쉬운 `vite-override` 마운트를 폐기하고 `philpost-chatwoot`에서 정식 커스텀 Docker 이미지를 빌드해 ECR에 푸시.
- **CI/CD (GitHub Actions):** PR 시 `pytest`(59+ 테스트) 및 `terraform validate/plan` → `main` 머지 시 ECR 이미지 빌드·푸시 → Staging ECS 배포 및 `/admin/evaluate` 게이트 통과 시 Prod 승인 배포.

---

## 확인 후 바로 작업할 순서 제안

위 방향(특히 **Help Center 하이브리드 채택**)에 동의하시면 다음 순서로 바로 진행하겠습니다.

1. **보충 설계 문서 작성:** 위 5개 영역(Community 대체 아키텍처, 전환·SLA 정책서, Help Center+RAG 동기화, Admin 대시보드·인증, AWS 배포·CI/CD)을 상세 설계서(`docs/TRACK-B-SUPPLEMENTAL-DESIGN.md`)로 정리
2. **`philpost-chatwoot/philpost/` 오버레이 개편:** 유료 기능 전제를 제거한 `roles.yml`, `audit/policy.yml`, `sso.env.example`, `luna-agent-bot.yml` 수정
3. **코드 구현 착수:** Admin API 인증 → Chatwoot 팀/라벨/업무시간 전환 고도화 → Redis/Postgres(pgvector·감사로그) 영속성 연결 → Help Center 동기화기 → Terraform 완비 순으로 진행

Help Center 하이브리드 방식과 위 진행 순서로 바로 시작할까요?
