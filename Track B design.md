# PHLPost LUNA — Track B Supplemental Architecture & Policy Design

- **대상 트랙:** Track B — Application & System Integration (목표 8 MD)
- **연관 저장소:** `philpost-ai-service`, `philpost-chatwoot` (`philpost/v4.20.1`), `philpost-infrastructure`
- **전제 결정사항:**
  1. **Chatwoot Enterprise 유료 라이선스를 구매하지 않는다.** Community 플랜(`pricing_plan=community`)에서 비활성화되는 4개 기능(`custom_roles`, `audit_logs`, `saml`, `sla`)을 아키텍처 수준에서 무중단 대체한다.
  2. **지식관리 포털은 Chatwoot Help Center 하이브리드 모델**을 채택한다 (Chatwoot Help Center 편집/발행 UI + Luna 측 메타데이터·승인·시행일 검증 및 `pgvector` 동기화).
  3. **PHLPost 공식 비즈니스 API 명세**는 차주 정식 수령 후 실 스키마·테스트 환경을 바인딩하되, 타임아웃·서킷브레이커·장애 에스컬레이션 계약은 본 설계에서 확정한다.

---

## 1. Chatwoot Community 플랜 기반 엔터프라이즈 기능 대체 아키텍처

Chatwoot `v4.20.1` 소스(`config/features.yml`, `app/models/user.rb`, `app/policies/article_policy.rb`) 검증 결과, 무료 Community 플랜에서도 **팀(Teams), 라벨(Labels), 업무시간(Working Hours), CSAT, Help Center(`ArticlePolicy` 관리자 전용 편집), 내장 TOTP 2FA(`two_factor_authenticatable`), Google OAuth2**는 기본 제공된다. 유료 전용 기능 4종은 다음과 같이 대체한다.

### 1.1 역할 및 권한 분리 (Custom Roles 대체)

| 직무 역할 | Chatwoot 계정 역할 | 소속 Chatwoot Team | Luna Admin API / Dashboard 역할 | 허용 권한 요약 |
|---|---|---|---|---|
| **1선 상담원 (`luna_operator`)** | `agent` | 도메인별 팀 (`general-support`, `parcel-tracing`, `rates-branch`, `claims-complaints`, `fraud-security`) | 접근 없음 | 배정된 팀/본인 대화 응대, 비공개 인수인계 노트 열람, Help Center 읽기 전용 |
| **수석/팀장 (`supervisor`)** | `agent` (팀 리드) | 전 도메인 팀 소속 | `supervisor` 토큰 | 미배정·에스컬레이션 대화 재배정, Luna 대시보드 지표·SLA 경보 열람, 대화 소유권(AI↔Human) 수동 전환, Help Center 동기화 실행 |
| **감사관 (`auditor`)** | Chatwoot 계정 미부여 (원칙) | 없음 | `auditor` 토큰 (Read-Only) | Chatwoot 대화 수정 불가. Luna Admin Dashboard에서 PII 마스킹된 감사 로그·평가 리포트·비용 현황만 읽기 전용 조회 및 내보내기 |
| **시스템 관리자 (`administrator`)** | `administrator` | 전체 관리 | `admin` 토큰 | 인박스·팀·업무시간 설정, Help Center 문서 최종 발행(`published`), 평가 게이트 실행, 시크릿/봇 설정 관리 (`SuperAdmin` 콘솔은 인프라 운영자만 보유) |

### 1.2 통합 감사 로그 및 7년 보관 (Enterprise `audit_logs` 대체)

Chatwoot 유료 `audit_logs` 플래그 대신 **Luna 측 통합 감사 저장소(`audit_records` + `channel_audit_events`)**를 단일 진실 공급원(SSOT)으로 사용한다.

1. **수집 경로:**
   - **AI 의사결정 감사(`audit_records`):** 모든 고객 턴의 `trace_id`, 의도, 워크플로우, 실행 도구, 참조 문서 버전, 프롬프트 버전, 검증 결과(9개 체크), 토큰·비용, 지연 시간을 기록.
   - **채널·상담원 운영 감사(`channel_audit_events`):** Chatwoot 계정 웹훅(`conversation_created`, `conversation_status_changed`, `conversation_updated`, `message_created`, `inbox_updated`)을 수신해 상태 전환(`pending`→`open`→`resolved`), 팀/상담원 배정 변경, Luna 핸드오버, 관리자 소유권 강제 변경, 지식 동기화 실행, 평가 게이트 실행을 모두 불변(append-only) 레코드로 저장.
2. **PII 비식별화 원칙 (RA 10173 준수):**
   - 저장 전 `PrivacyGuard.scrub_outbound()`를 강제 통과시켜 이메일, 전화번호, S10 등기번호, 결제/신분증 번호, 고객 성명을 마스킹 토큰으로 치환.
3. **보존 주기 (Retention):**
   - **Hot (90일):** PostgreSQL(`audit_records`, `channel_audit_events`) 인덱스 조회 및 `/admin/audit` API 실시간 검색.
   - **Cold (2,555일 / 7년):** 일배치 JSONL 내보내기 → S3 버킷(`philpost-<env>-backups/audit-archive/YYYY/MM/DD/`) 저장, 90일 경과 시 S3 Lifecycle이 자동으로 `GLACIER` 전환 후 2,555일 만료.

### 1.3 인증·SSO 및 MFA 정책 (Enterprise SAML 대체)

1. **자체 회원가입 완전 차단:** `ENABLE_ACCOUNT_SIGNUP=false`, `CREATE_NEW_ACCOUNT_FROM_DASHBOARD=false`, `FORCE_SSL=true` 고정.
2. **SSO 연동 경로 (2가지 무중단 옵션):**
   - **옵션 A — Google Workspace 사용 시:** Chatwoot Community 기본 내장 `GOOGLE_OAUTH_CLIENT_ID` / `GOOGLE_OAUTH_CLIENT_SECRET` 활성화.
   - **옵션 B — PHLPost SAML 2.0 / OIDC 사내 IdP 사용 시:** ALB 앞단에 **AWS Cognito User Pool (SAML/OIDC Federation) + ALB `authenticate-oidc` 액션**(또는 `oauth2-proxy` 사이드카)을 배치해 사내 IdP 미인증 요청이 Chatwoot `/app/login` 및 Luna `/admin`에 도달하지 못하도록 게이트웨이 수준에서 통제.
3. **전 상담원 MFA 의무화:** Chatwoot `User` 모델 내장 TOTP(`otp_required_for_login=true`)를 계정 프로비저닝 스크립트로 강제하고, 공유 단말기 대비 세션 유휴 타임아웃을 단축한다.

---

## 2. 상담원 전환(Handover)·업무시간·재오픈·SLA 정책서

### 2.1 전환 사유별 Chatwoot 팀·라벨·우선순위 매핑

Luna `EscalationController`가 전환을 결정하면 `app/chatwoot.py`를 통해 **① 고객 안내 메시지 → ② 상담원용 비공개 요약 노트 → ③ 팀 배정(`assignments`) → ④ 라벨 부착(`labels`) → ⑤ 우선순위 설정(`priority`) → ⑥ 상태 `open` 전환**을 원자적 순서로 수행한다.

| `EscalationTrigger` | 목표 팀 슬러그 (`target_team`) | 자동 부착 라벨 (`labels`) | Chatwoot `priority` | 목표 1차 응답 SLA |
|---|---|---|---|---|
| `HIGH_RISK_SCAM` | `fraud-security` | `["luna-handover", "scam-alert"]` | `urgent` | **15분** |
| `UNAUTHORIZED_OPERATION` | `fraud-security` | `["luna-handover", "security-review"]` | `urgent` | **15분** |
| `SENSITIVE_PERSONAL_DATA` | `privacy-support` | `["luna-handover", "pii-sensitive"]` | `high` | **30분** |
| `FORMAL_COMPLAINT` | `claims-complaints` | `["luna-handover", "formal-complaint"]` | `high` | **60분** |
| `TRACKING_API_UNAVAILABLE` | `parcel-tracing` | `["luna-handover", "tracking-outage"]` | `high` | **60분** |
| `CUSTOMER_REQUESTED_HUMAN` | `general-support` | `["luna-handover", "agent-requested"]` | `medium` | **120분** |
| `REPEATED_AI_FAILURE` | `general-support` | `["luna-handover", "ai-retry-exhausted"]` | `medium` | **120분** |
| `VALIDATION_BLOCKED` | `general-support` | `["luna-handover", "guardrail-blocked"]` | `medium` | **120분** |
| `INSUFFICIENT_EVIDENCE` | `general-support` | `["luna-handover", "needs-clarification"]` | `low` | **240분** |

> Chatwoot 계정에 해당 이름의 Team이 아직 생성되지 않은 환경에서도 전환이 실패하지 않도록, 팀 목록 캐시 조회 후 매칭 팀 ID가 있을 때만 팀 배정을 호출하고 라벨·우선순위·`open` 전환은 항상 완료한다(Graceful Degradation).

### 2.2 업무시간(Business Hours) 및 시간 외 에스컬레이션 정책

- **표준 상담 운영 시간:** 필리핀 표준시(`Asia/Manila`, UTC+8) **월요일~금요일 08:00 ~ 17:00** (공휴일 제외, 설정값 `BUSINESS_HOURS_TZ`, `BUSINESS_HOURS_START=8`, `BUSINESS_HOURS_END=17`, `BUSINESS_DAYS=0,1,2,3,4`로 조정 가능).
- **AI 상시 응대:** 업무시간 외라도 Luna는 `pending` 상태의 모든 일반 문의를 24×365 정상 응대한다.
- **업무시간 외 상담원 전환 발생 시:**
  1. 대화 상태는 동일하게 `open` 전환 + 담당 팀·라벨·우선순위 배정 + `after-hours` 라벨 추가.
  2. 고객 안내 문구 끝에 EN/TL 업무시간 안내를 자동 첨부한다:
     - EN: *"Our live agents are available Mon–Fri, 08:00–17:00 PHT. Your case is queued for priority follow-up on the next business window."*
     - TL: *"Ang aming live agents ay available Lunes–Biyernes, 08:00–17:00 PHT. Naka-queue na po ang inyong concern para sa unang follow-up sa susunod na oras ng opisina."*
  3. SLA 타이머는 업무시간 외 구간에서는 일시 정지하거나 다음 영업 시작 시각(`08:00 PHT`) 기준으로 기산한다.

### 2.3 해결 완료(`resolved`) 대화의 재오픈(Reopen) 정책

상담원이 대화를 `resolved` 처리한 뒤 고객이 동일 스레드에 새 메시지를 보내면 Chatwoot 설정에 따라 대화가 다시 활성화될 수 있다.

- **24시간 이내 재문의 (`REOPEN_HUMAN_WINDOW_SECONDS = 86400`):** 직전 상담 맥락의 연속으로 판단하여 `ConversationOwner.HUMAN`을 유지하고 상태를 `open`으로 두어 담당 상담원이 이어서 처리한다.
- **24시간 경과 후 재문의:** 새로운 문의로 판단하여 Luna가 상태를 `pending`으로 되돌리고 `ConversationOwner.AI`로 전환해 즉시 1차 응대를 수행한다.

### 2.4 커뮤니티 플랜 SLA 감시기 (`SLAMonitor`)

Chatwoot 유료 `sla` 기능 대신 Luna 내부에 경량 `SLAMonitor`를 둔다.
- 에스컬레이션 시 `(conversation_id, account_id, trigger, priority, target_team, escalated_at, sla_deadline_at)` 티켓을 등록.
- 상담원이 첫 공개 응답(`message_type == "outgoing"` 이고 `private == false`, 발신자가 봇이 아님)을 보내거나 대화가 `resolved` 되면 SLA 준수로 마감(`first_response_at` 기록).
- 기한 초과(`now > sla_deadline_at` & 미응답) 대화가 감지되면:
  1. 해당 대화에 `[SLA BREACH WARNING]` 비공개 노트를 1회 자동 게시하고 `sla-breach` 라벨을 부착.
  2. 채널 감사 로그(`sla_breached`) 및 `/admin/overview` 지표의 `sla_breaches_open` 카운터에 즉시 반영.

---

## 3. Chatwoot Help Center + Luna RAG 하이브리드 지식관리 설계

### 3.1 아키텍처 개요

```
[담당자/관리자] ──(작성: draft → 승인: published)──▶ [Chatwoot Help Center (Articles)]
                                                               │
                    ┌── 1) 주기 폴링 (기본 300초) ───────────────┘
                    ├── 2) 수동 즉시 동기화 (POST /admin/knowledge/sync)
                    ▼
        [Luna HelpCenterSyncService]
          ├─ 메타 파싱 (meta JSON + 본문 상단 YAML front-matter)
          ├─ 승인 게이트: status == "published" AND approved != false
          ├─ 유효기간 게이트: effective_date <= today <= expiry_date
          ├─ 변경 감지: content_hash 비교로 변경분만 임베딩 갱신
          └─ 비활성화: draft/archived 전환 문서는 벡터 스토어에서 즉시 제거
                    │
                    ▼
     [PostgreSQL pgvector / Hybrid VectorStore] ──▶ [KnowledgeRetriever]
```

### 3.2 문서 메타데이터 규약 (Front-Matter 또는 `Article.meta`)

Chatwoot Help Center 에디터 본문 최상단에 선택적 YAML 블록을 두어 별도 DB 스키마 수정 없이 정책 거버넌스 필드를 수용한다 (생략 시 안전한 기본값 적용):

```markdown
---
version: "2026.2"
section: "Claims & Compensation"
effective_date: "2026-11-01"
expiry_date: "2027-12-31"
keywords: ["lost parcel", "indemnity", "claim"]
audience: "public"
---
문서 본문 내용...
```

### 3.3 승인 및 충돌 방지 규칙

1. **초안 차단:** Chatwoot에서 `status != "published"`(또는 숫자 `1`)인 문서는 절대 색인하지 않으며, 기존에 색인되어 있던 문서가 `draft`/`archived`로 내려가면 동기화 즉시 벡터 스토어에서 삭제(`delete`)한다.
2. **시행일 검증:** `effective_date`가 미래이거나 `expiry_date`가 지난 문서는 검색 결과에서 제외한다.
3. **무중단 부트스트랩:** Chatwoot 포털이 아직 비어 있는 초기 구동 시에는 내장 시드(`phlpost_knowledge.json`)를 유지하고, Help Center에서 발행 문서가 수집되면(`hc:<article_id>`) 함께 서빙하거나 포털 문서를 우선한다.

---

## 4. 관리자 대시보드, Admin API 보안 및 PHLPost API 어댑터 규약

### 4.1 Admin API 인증 및 역할 기반 접근제어 (`app/api/admin_auth.py`)

기존 무인증 `/admin/*` 엔드포인트를 즉시 보호한다.

- **헤더 규약:** `Authorization: Bearer <token>` 또는 `X-Admin-Api-Key: <token>`
- **역할별 키 분리 (`Settings`):**
  - `ADMIN_API_KEY`: 전체 권한 (`admin` — 도구·예산·감사·소유권·지식동기화·평가 실행)
  - `SUPERVISOR_API_KEY`: 운영 감독 권한 (`supervisor` — 대시보드·예산·감사·소유권 전환·지식동기화)
  - `AUDITOR_API_KEY`: 읽기 전용 감사 권한 (`auditor` — 대시보드·예산·감사·도구 목록 조회만 허용, 상태 변경 POST 차단 `403 Forbidden`)
- **개발 편의 및 운영 강제:**
  - `APP_ENV=production` 또는 어느 하나라도 키가 설정된 경우 인증 필수 (`401 Unauthorized` / `403 Forbidden`).
  - 로컬 단위 테스트(`APP_ENV=development` 이고 모든 키가 빈 문자열인 경우)에서는 기존 테스트 호환성을 위해 기본 `admin` 컨텍스트를 허용하되, 키를 설정하면 개발 환경에서도 즉시 강제 검증한다.

### 4.2 관리자 대시보드 화면 및 신규 API

- **`GET /admin/overview`** (`auditor` 이상):
  - 총 처리 턴, AI 직접 응답 수, 에스컬레이션 수, **AI 자동 해결률(Deflection Rate %)**, 검증 차단/재생성 수
  - 사유별(`trigger`) 및 의도별(`intent`) 분포
  - 평균/p95 응답 지연(`latency_ms`), 일일 예산 소진 현황(`BudgetSnapshot`)
  - 활성 SLA 추적 건수 및 **SLA 초과(`sla_breaches_open`) 건수**
  - 지식베이스 색인 문서 수 및 최근 Help Center 동기화 시각
- **`GET /admin/channel-events`** (`auditor` 이상): 채널 상태 변경·핸드오버·SLA 경보·관리자 조치 감사 이벤트 조회
- **`POST /admin/knowledge/sync`** (`supervisor` 이상): Chatwoot Help Center 즉시 동기화 트리거 및 반영 결과 반환
- **`GET /admin/sla`** (`auditor` 이상): 현재 열린 상담원 전환 대화의 SLA 준수/초과 목록 조회
- **`GET /admin/dashboard`** (정적 경량 운영 콘솔 HTML): 별도 프론트엔드 빌드 체인 없이 브라우저에서 API 토큰을 입력해 실시간 지표 카드, 사유 분포, SLA 경보, 감사 로그 테이블, Help Center 동기화 버튼을 바로 조작할 수 있는 내장 운영 콘솔 제공.

### 4.3 차주 PHLPost 공식 API 수령 대비 어댑터 계약

차주 공식 명세 수령 시 비즈니스 워크플로우(`app/workflows/*`) 수정 없이 어댑터만 교체할 수 있도록 다음 계약을 고정한다:
1. 대상 어댑터 4종: `PHLPostTrackingClient`(`track_parcel`), `PostageRateTool`(`calculate_postage`), `BranchLocatorTool`(`find_post_office`), `ComplaintTicketTool`(`create_complaint`).
2. 모든 외부 HTTP 호출은 **타임아웃 5초**, 읽기 전용 최대 **1회 재시도**, 연속 3회 실패 시 `ToolExecutor` 서킷브레이커 오픈 및 `TRACKING_API_UNAVAILABLE` 상담원 전환을 수행한다 (추측 응답 절대 금지).

---

## 5. AWS 운영 배포 아키텍처 및 CI/CD 설계 (`philpost-infrastructure`)

### 5.1 네트워크·보안·컴퓨팅 토폴로지 (`ap-southeast-1`)

```
Internet ──▶ [WAFv2 + ACM TLS] ──▶ [Application Load Balancer (Public Subnets x2)]
                                        ├─ Host: chat.phlpost...  ──▶ TargetGroup(chatwoot:3000)
                                        └─ Path: / luna internal  ──▶ Private Service Discovery / Internal
[NAT Gateway (Public)] ◀── [Private Subnets x2]
                              ├─ ECS Service: chatwoot-web (Fargate, min 2)
                              ├─ ECS Service: chatwoot-sidekiq (Fargate, min 1)
                              ├─ ECS Service: philpost-ai-service / luna (Fargate, min 2)
                              ├─ RDS PostgreSQL 16.4 (pgvector, Multi-AZ prod, Encrypted, PITR)
                              └─ ElastiCache Redis 7.1 (Replication Group, TLS + Auth Token)
```

### 5.2 기존 Terraform 골격 결함 수정 목록

1. **네트워크 완비 (`vpc.tf`):** IGW 라우트 테이블, EIP + NAT Gateway, 프라이빗 라우트 테이블 및 서브넷 연결 추가.
2. **보안 그룹 체인 (`security.tf`):** `alb_sg`(80/443) → `ecs_sg`(3000/8080 from ALB 및 내부 서비스 간 통신) → `rds_sg`(5432 from `ecs_sg`) / `redis_sg`(6379 from `ecs_sg`).
3. **시크릿·IAM·ECR (`iam_secrets.tf`):** ECR 리포지토리 2종(`philpost-chatwoot`, `philpost-ai-service`), ECS Task Execution Role & Task Role(S3 감사 아카이브 쓰기 권한 포함), Secrets Manager 시크릿 번들(`DB_PASSWORD`, `REDIS_AUTH_TOKEN`, `SECRET_KEY_BASE`, `OPENAI_API_KEY`, `CHATWOOT_BOT_TOKEN`, `WEBHOOK_SECRET`, `ADMIN_API_KEY`).
4. **RDS/Redis 실제 기동 가능화 (`rds.tf`, `redis.tf`):** RDS `username = "chatwoot"`, `manage_master_user_password = true`(AWS 관리형 KMS 암호화 마스터 시크릿) 및 `vpc_security_group_ids = [aws_security_group.rds.id]` 연결; Redis `security_group_ids` 연결.
5. **ALB + ECS Services + CloudWatch Logs (`alb.tf`, `ecs.tf`):** 태스크 정의만 있던 상태에서 실제 `aws_ecs_service`(`chatwoot`, `sidekiq`, `ai_service`), 헬스체크 타겟 그룹, `/ecs/philpost-*` 로그 그룹(보존 90일) 추가.
6. **백업 선택 연결 (`recovery.tf`):** 누락되어 있던 `aws_backup_selection` + 전용 IAM Role을 추가해 RDS 인스턴스가 실제로 일일 백업되도록 수정.
7. **알람 카탈로그 일치 (`monitoring.tf`):** `monitoring/alerts.yml`에 정의된 ALB 5xx, Luna 5xx 로그 메트릭 필터, RDS 여유 스토리지(<10GB), AWS Backup 실패 알람을 실제 리소스로 구현.

### 5.3 커스텀 이미지 빌드 및 CI/CD 파이프라인

- **`vite-override` 폐기 로드맵:** 운영 환경에서는 JS 해시 파일 마운트 대신 `philpost-chatwoot` 브랜치(`philpost/v4.20.1`)에서 정식 Docker 이미지를 빌드해 ECR에 배포하고 기동 후 `philpost/scripts/apply_branding.rb`를 실행한다.
- **GitHub Actions 파이프라인:**
  1. `philpost-ai-service/.github/workflows/ci.yml`: Python 환경 구성 → 4계층 `pytest` 전체 실행 → Evaluation Release Gate 검증 → Docker 이미지 빌드 검증.
  2. `philpost-infrastructure/.github/workflows/infra-validate.yml`: `terraform fmt -check` 및 `terraform init -backend=false && terraform validate` 자동 검증.
