# PHLPost AI-Driven Development Strategy

Chatwoot Customization + Cursor + OpenAI Codex + AI Orchestration

이번 개발 전략은 기존의 인력 중심 개발 방식에서 벗어나, 2명의 핵심 개발자가 AI Coding Agent를 활용하여 개발하고, 핵심 기술인 AI Orchestration Engine에 개발 역량을 집중하는 방식입니다.

Chatwoot은 상담 플랫폼으로 활용하고, 일반적인 UI, CRUD, API Adapter, 테스트 코드 및 기술 문서는 최대한 Cursor와 Codex를 이용하여 개발합니다.

기존 개발 공수# 180 MD

목표 개발 공수# 70 MD

예비 공수 포함 예산# 80 MD

핵심 개발 인력# 2명

내부 개발 목표# 6 Weeks

공식 납품 일정# 84 Days

목표 개발 공수 절감률# 61.1%

한 가지 일정상 고려할 점은 2명이 주 5일씩 6주간 근무하면 실제 가용 공수는 60 MD라는 것입니다. 따라서 6주 이내에 핵심 시스템을 완성하고, 나머지 10 MD는 이후 통합검증 및 보완에 배정하는 것을 기준으로 설계하겠습니다.

## 1\. AI 중심 시스템 개발 아키텍처

Reuse / AI-assisted coding

Core engineering

Supporting modules

핵심 설계 원칙은 Chatwoot 내부에 AI 기능을 직접 개발하지 않고, 독립적인 AI Orchestrator를 구축하는 것입니다.

Chatwoot은 교체 가능한 고객 상담 인터페이스로 취급하고, 모든 AI 처리 및 업무 로직은 독립된 Python Backend에서 수행합니다.

## 2\. 모듈별 개발 공수 재설계 — 70 MD

| No. | Development Module | 개발환경 | MD |
| --- | --- | --- | --- |
| 01 | AI Orchestration Engine | Python, FastAPI | 12 |
| 02 | AI Guardrails & Validation | Python, Pydantic | 6 |
| 03 | RAG Knowledge Engine | Python, pgvector | 4 |
| 04 | Multilingual Processing | Python, OpenAI SDK | 2 |
| 05 | Postal API Integration | Python, REST API | 5 |
| 06 | Scam Assessment Engine | Python, LLM | 3 |
| 07 | Chatwoot Middleware | FastAPI, Webhook | 4 |
| 08 | Chatwoot Customization | Ruby, Vue.js | 4 |
| 09 | Knowledge Management Portal | React, TypeScript | 3 |
| 10 | Analytics Dashboard | React, PostgreSQL | 3 |
| 11 | Security & Audit | Python, PostgreSQL | 4 |
| 12 | Monitoring & SLA | AWS CloudWatch | 2 |
| 13 | Architecture & Environment Setup | Docker, Git, AWS | 4 |
| 14 | Integration & QA Testing | Pytest, Playwright, k6 | 10 |
| 15 | Documentation & Deployment | Codex, Markdown, CI/CD | 4 |
|  | Total Development |  | 70 |
|  | Contingency Reserve |  | 10 |
|  | Total Budget |  | 80 |

### 개발 공수 배분

Orchestrator & Guardrails

18

RAG, NLP & Postal Tools

14

Chatwoot & Web UI

14

Security & Infrastructure

10

QA & Documentation

14

AI Orchestrator와 Guardrails에만 18 MD를 배정하고, RAG 및 업무별 AI Tool까지 포함하면 전체 개발 공수의 약 46%를 핵심 AI 기술에 집중하게 됩니다.

## 3\. 2인 개발팀 역할 분담

Developer A

AI Architect & Backend Lead# 35 MD

- AI Orchestration
- LLM Integration
- AI Guardrails
- RAG Engine
- Multilingual AI
- Scam Assessment
- Postal API Tools
- AI Evaluation

Primary: Python / FastAPI / Cursor / Codex

Developer B

Full Stack & Integration Lead# 35 MD

- Chatwoot Customization
- Webhook Middleware
- Admin Portal
- Analytics Dashboard
- Database Management
- AWS Deployment
- Security & Monitoring
- Integration Testing

Primary: Cursor / Codex / React / Vue / AWS

두 개발자 모두 직접 코딩하는 시간보다 요구사항 정의, AI Agent 작업 지시, 생성 코드 검토, 통합 테스트에 더 많은 역량을 사용하는 것을 목표로 합니다.

계약상 프로젝트 관리자, DPO, 교육 및 운영지원 담당자는 기존 제안서대로 유지하고, 핵심 코딩 개발 인력만 2명으로 운영합니다.

## 4\. Cursor와 Codex 활용 전략

Cursor - AI Code Editor Tool for Faster Development & Developers | itirupati.com

Cursor — Interactive Development

개발자가 직접 소스코드를 검토하면서 AI와 함께 개발하는 환경입니다.

UI 수정, 기능 구현, 실시간 디버깅, Chatwoot 기존 코드 분석, 리팩토링에 집중합니다.

Codex in ChatGPT | AI Coding Agents for Software Engineering | OpenAI

OpenAI Codex — Delegated Development

명확하게 정의된 개발 작업을 위임하고, 코드 및 테스트 결과를 검토하는 방식입니다.

독립 모듈 개발, API Adapter 생성, 테스트 작성, 코드 리뷰, 기술 문서 작성에 집중합니다.

| Development Task | Primary Tool | AI 위임 목표 |
| --- | --- | --- |
| UI Component Generation | Cursor | 90% |
| CRUD API Development | Codex | 90% |
| Database Schema & Migration | Codex | 85% |
| API Adapter Generation | Codex | 85% |
| Unit Test Generation | Codex | 90% |
| Technical Documentation | Codex | 90% |
| Chatwoot Customization | Cursor | 80% |
| Docker & CI/CD Configuration | Codex | 80% |
| RAG Pipeline | Cursor + Codex | 80% |
| AI Orchestration Logic | Cursor + Codex | 60% |
| Security & AI Guardrails | Cursor + Codex | 50% |
| Final Acceptance Validation | Human | 직접 검증 |

위 비율은 AI에 위임할 수 있는 작업 범위의 목표이며, 실제 공수 절감률이나 자동 생성 코드의 정확도를 의미하지 않습니다.

## 5\. 핵심 개발 대상 — AI Orchestration Engine

이번 프로젝트에서 가장 중요한 부분입니다.

단순히 Chatwoot과 OpenAI API를 연결하는 방식이 아니라, 모든 고객 문의를 분류하고 적절한 업무 도구를 선택하여 답변을 검증하는 AI Control Layer를 개발해야 합니다.

### AI Orchestrator 내부 모듈

| Submodule | 주요 기능 |
| --- | --- |
| Intent Router | 문의 유형 및 실행할 Tool 결정 |
| Context Manager | 대화 이력 및 상담 상태 관리 |
| Workflow Controller | AI 처리 순서와 상태 제어 |
| Tool Registry | 업무별 API 및 기능 등록 |
| Tool Executor | API 실행, Timeout, Retry, 오류 처리 |
| LLM Adapter | OpenAI 및 향후 다른 LLM 교체 지원 |
| Prompt Manager | 기관별 Prompt, 정책 및 버전 관리 |
| Knowledge Retriever | 승인된 지식 검색 |
| Response Validator | 근거 확인, 응답 검증, 200토큰 제한 |
| Privacy Guard | 개인정보 보호 및 마스킹 |
| Escalation Controller | 사람 상담원으로 이관 |
| AI Evaluation Engine | 응답 품질 및 실패율 평가 |
| Cost Controller | 토큰 사용량 및 AI 비용 관리 |
| Audit Logger | AI 판단 근거, Tool 실행 및 결과 기록 |

### 권장 AI 개발환경

| Component | Technology |
| --- | --- |
| Language | Python 3.13 |
| Backend Framework | FastAPI |
| AI SDK | OpenAI Python SDK |
| Orchestration | Custom Workflow / State Machine |
| Optional Workflow Framework | LangGraph |
| Data Validation | Pydantic |
| Vector Database | PostgreSQL + pgvector |
| Session & Cache | Redis / Valkey |
| Async Processing | Celery 또는 적합한 Task Queue |
| AI Evaluation | Pytest + Custom Evaluation Dataset |
| API Specification | OpenAPI / Swagger |
| Container | Docker |

이번 규모에서는 처음부터 복잡한 Multi-Agent 시스템을 구축하기보다 하나의 중앙 Orchestrator와 여러 개의 독립적인 Tool을 연결하는 구조를 권장합니다.

복잡한 상태 전환이나 장시간 실행되는 Workflow가 필요할 때만 LangGraph를 추가하는 것이 개발 공수를 줄이는 데 유리합니다.

## 6\. AI Coding을 위한 Repository 구조

Cursor와 Codex가 프로젝트 전체 구조와 개발 규칙을 이해할 수 있도록 Repository를 표준화합니다.

text

```text
phlpost-ai-platform/
│
├── AGENTS.md
├── .cursor/
│   └── rules/
│
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── api-contracts.md
│   ├── security-policy.md
│   └── acceptance-criteria.md
│
├── ai-orchestrator/
│   ├── core/
│   ├── workflows/
│   ├── routers/
│   ├── context/
│   ├── tools/
│   │   ├── knowledge/
│   │   ├── tracking/
│   │   ├── postal/
│   │   └── scam/
│   ├── llm-adapters/
│   ├── guardrails/
│   ├── evaluation/
│   └── prompts/
│
├── chatwoot-adapter/
├── chatwoot-custom/
├── admin-portal/
├── analytics/
├── security-audit/
├── infrastructure/
├── tests/
└── docker-compose.yml
```

특히 `AGENTS.md`와 `.cursor/rules/`에 개발 표준을 명확하게 정의해야 합니다. 그래야 두 개발자가 각각 AI를 사용하더라도 서로 다른 코딩 패턴이나 아키텍처가 만들어지는 것을 줄일 수 있습니다.

### AI Coding Agent 공통 지시사항

작성

# AI Coding Agent — Project Development Rules

## Project Objective

Develop a modular AI-backed customer support platform for PHLPost using Chatwoot Community Edition and an independent AI Orchestration Engine.

## Development Principles

- Reuse existing Chatwoot functionality whenever possible.
- Minimize modifications to Chatwoot core source code.
- Keep all AI and business logic independent of the customer service platform.
- Use Python and FastAPI for AI and backend services.
- Use documented REST APIs and standardized JSON schemas.
- Implement reusable, independently testable modules.
- Never hardcode API keys, credentials, or sensitive configuration.
- Never send unauthorized customer data to external AI services.
- Never fabricate postal tracking information.
- Treat PHLPost systems as authoritative sources.
- Escalate unsupported or unsafe inquiries to human agents.

## Required Deliverables for Each Development Task

1. Working source code.
2. Unit and integration tests.
3. API documentation.
4. Error handling and security controls.
5. Configuration instructions.
6. Test execution results.

## Quality Requirements

- All changes must pass automated tests.
- AI-generated code requires human review before merging.
- Maintain backward compatibility with approved API contracts.
- Follow the approved architecture and security policies.
- Do not introduce new dependencies without approval.
- Do not modify unrelated modules.
- Use synthetic or authorized test data only.

## Completion Criteria

A task is complete only when its acceptance criteria are satisfied, tests pass, documentation is updated, and the responsible developer approves the changes.

## 7\. AI Coding 개발 프로세스

기존 개발 방식에서는 개발자가 요구사항을 읽고 코드를 직접 작성하지만, 이번 프로젝트에서는 아래의 개발 사이클을 반복합니다.

개발 업무를 가능한 한 0.5\~2 MD 단위로 세분화하고, 각 작업마다 AI Agent가 실행할 수 있는 명확한 완료 기준을 설정하는 것이 중요합니다.

## 8\. 6주 집중 개발 일정

### AI-Accelerated Development Schedule

AI Core

Supporting Modules

Integration & Release

| Week | Developer A | Developer B | MD |
| --- | --- | --- | --- |
| 1 | AI Architecture, Orchestrator PoC | Chatwoot 설치, Webhook, 개발환경 | 10 |
| 2 | Intent Router, RAG, LLM Adapter | Middleware, UI Customization | 10 |
| 3 | Postal Tools, Context, Guardrails | API Integration, Admin Portal | 10 |
| 4 | Scam, Multilingual AI, Validation | Analytics, Security, AWS | 10 |
| 5 | AI Evaluation, Workflow 개선 | Monitoring, Load Testing | 10 |
| 6 | AI 통합검증 및 오류 수정 | 시스템 통합 및 Release | 10 |
| 6주 개발 소계 |  |  | 60 |
| 7–12 | 추가 검증 및 기술 보완 | UAT 대응, 배포 및 문서 | 10 |
| 총 개발 공수 |  |  | 70 |
| 예비 공수 |  |  | 10 |
| 총 예산 공수 |  |  | 80 |

공식 제안서의 설계 승인, UAT, 교육 및 Go-Live 마일스톤은 변경하지 않습니다. 내부적으로만 개발을 앞당겨 진행하되, 공식 승인 전에는 승인 대상 설계를 확정된 것으로 취급하지 않습니다.

## 9\. 개발 비용 시뮬레이션

### AI Development Budget Calculator

Developer A 월 인건비₱80,000

Developer B 월 인건비₱60,000

예비 공수10 MD

전체 AI Coding 도구 예산₱30,000

70 MD 개발 인건비₱222,727

예비 공수 인건비₱31,818

Cursor / Codex 등 AI 도구₱30,000

총 개발 예산 (80 MD)# ₱284,545

기존 180 MD 인건비## ₱572,727

AI 도구 비용 포함 절감액## ₱288,182

월 22근무일을 기준으로 한 직접 개발비입니다. AI 도구 예산은 임의의 편성값이며 실제 구독료 견적이 아닙니다. AWS 운영비, 서비스용 LLM API 비용, PM, 정식 교육, 외부 보안검증 및 장기 유지보수 비용은 제외했습니다.

## 10\. 개발 실패 방지를 위한 핵심 관리 기준

70 MD라는 공격적인 목표를 달성하기 위해서는 최초 개발 5일 동안 다음 사항을 반드시 검증해야 합니다.

Week 1 — PoC Checklist

0/8

[ ]Chatwoot Community Edition 설치 및 기본 기능 검증

[ ]Chatwoot Webhook과 Luna AI 양방향 연동

[ ]AI Orchestrator의 Intent Routing 및 Tool Calling

[ ]RAG 기반 공식 지식 답변 생성

[ ]AI 상담에서 사람 상담원으로 이관

[ ]PHLPost API 명세 및 테스트 접근 권한 확보

[ ]Community Edition 기능 및 라이선스 적합성 확인

[ ]Cursor / Codex 기반 모듈 개발 생산성 측정

PoC가 성공하면 70 MD 계획을 유지하고, Chatwoot의 기능 부족이나 공식 API 연동 문제가 발견되면 10 MD 예비 공수를 사용합니다. 예비 공수로도 해결할 수 없는 경우에는 개발 범위와 일정을 재산정해야 합니다.

## 11\. NTEKSYSTEMS의 장기 기술 전략

이번 PHLPost 프로젝트를 단일 고객용 시스템 개발로만 접근하지 않고, 향후 다른 정부기관에서도 사용할 수 있는 AI Orchestration Platform의 기반으로 발전시키는 것이 좋겠습니다.


향후 Intramuros 관광 AI, 병원 고객상담 AI, 대학 행정지원 AI 등에도 동일한 설계 패턴을 적용할 수 있습니다.

다만 PHLPost 계약에 따라 고객 전용 소스코드 및 개발물의 소유권은 PHLPost에 귀속되므로, NTEKSYSTEMS의 기존 공통 기술 자산과 신규 고객 전용 개발물을 사전에 명확히 구분해야 합니다.

최종 개발 전략 요약

| Item | Strategy |
| --- | --- |
| Development Model | AI-First Development |
| Core Developers | 2 Engineers |
| AI Coding Tools | Cursor + OpenAI Codex |
| Customer Service Platform | Chatwoot Community Edition |
| Core Technology | Independent AI Orchestration Engine |
| Target Development Effort | 70 MD |
| Contingency | 10 MD |
| Total Budget Effort | 80 MD |
| Internal Release Candidate | 6 Weeks |
| Contractual Delivery | 84 Calendar Days |
| Target Effort Reduction | 61.1% |

이번 전략의 핵심은 일반적인 소프트웨어 개발은 최대한 AI에 위임하고, 두 명의 개발자는 AI Orchestration 설계와 시스템 통합 및 품질관리에 집중하는 것입니다.

70 MD는 아직 실측되지 않은 내부 목표입니다. 또한 Chatwoot 활용 방식은 공식 기술 제안서의 자체 개발 조건과 차이가 있으므로 실제 프로젝트에 적용하기 전에 PHLPost의 승인과 라이선스 검토가 필요합니다.

원하시면 다음을 도와드릴 수 있습니다.

- Detail AI Orchestrator module functions
- Outline step-by-step development plan
- Summarize developer roles and AI tool usage
