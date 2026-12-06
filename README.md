# AI Roundtable & AI Company

> 서로 다른 AI, 하나의 목표. 개인 전용 AI 회의·조직 운영 플랫폼.

- 문서: 개발 착수 및 Codex 인수인계 명세 v1.0
- 기준일: 2026-12-05
- 상태: 설계 단계 (실제 구현 및 연동 검증 전)
- 사용자: 본인 1명, 공개 서비스 및 회원 모집 목적 없음
- 최우선 제약: **기존 구독료 외 유료 AI API 추가 지출 0원**
- 운영 목표: Oracle Cloud 무료 제공량 내 상시 실행

## 1. 프로젝트 목적

셋톡(https://gonipro.app/settok/, https://chat.gonipro.app/)의 멀티 AI 채팅, AI 붙이기, 팀장 AI 업무 배분 및 자동 응답 경험을 참고한다. 궁극적으로는 여러 AI를 직원처럼 구성한 개인 회사 시스템을 운영한다. 두 서비스는 독립적인 화면과 사용 목적을 갖되 동일한 백엔드와 오케스트레이션 엔진을 공유한다. 참고 서비스의 비공개 코드나 인증 방식을 복제하는 프로젝트가 아니다.

| 서비스 | 목적 |
|---|---|
| AI 라운드테이블 (AI Roundtable) | 자유로운 대화, 여러 AI 호출, 토론, 비교, 의장 주도 회의 |
| AI 컴퍼니 (AI Company, 가칭) | 개인 조직도, 직원, 부서, 업무 배정, 보고, 결재, 정기 업무 |

AI 컴퍼니의 최종 정식 브랜드는 미확정이다. 통합 브랜드 및 도메인도 변경 가능하다.

## 2. 비용 및 실행 정책 — 반드시 준수

- 유료 모델 API는 기본 비활성화하며 이번 MVP에서는 구현하더라도 실행 경로에서 차단한다. 무료 한도 소진 시 대기/중단하고 유료 모델로 자동 전환하지 않는다.
- 기존 AI 구독을 공식적으로 허용되는 연결 범위 내에서 활용한다. 새 구독, 유료 크레딧 구매, OCI 유료 업그레이드는 사용자 별도 승인 없이는 하지 않는다.
- Gemini는 결제가 연결되지 않은 무료 등급 프로젝트를 우선 검증한다. 무료 모델 여부는 설정 및 공급자 정책으로 확인하며, 알 수 없는 경우 실행을 막는다.
- Codex는 기존 ChatGPT 구독 인증을 사용하는 공식 CLI/SDK/app-server를 우선 검증한다. API 키 인증으로 자동 대체하지 않는다.
- 일반 ChatGPT 웹앱과 Codex는 동일한 서비스 경험이나 기억을 보장하지 않는다. 일반 ChatGPT의 자동 연동이 불가능하면 수동 어댑터를 제공한다.
- Claude의 자체 앱/자동화에서 구독 인증 사용이 허용되는지 공식 문서를 확인한다. 불확실하면 수동 방식으로 유지한다.
- Pickle의 기존 계정/예약 작업 한도 및 외부 페이지 접근 가능성을 검증한다. 5분 자동 확인은 목표이지 확정 기능이 아니다.
- 무료 제공량/구독 한도/연동 정책을 확인한 결과를 `docs/INTEGRATION_STATUS.md`에 날짜와 출처를 포함해 기록한다. 확인하지 않은 기능은 연결 성공으로 표시하지 않는다.
- 비용 정책은 서버에서 강제한다. 알림성 예산은 강제 과금 차단과 구분한다. 유료 인증정보가 등록되었다는 이유만으로 호출하지 않는다.
- 단순 계산, 일정 조회, 마감 판단, 상태 변경, 메시지 전달은 코드로 처리한다. AI 직원 수에 비례해 상시 모델 프로세스를 실행하지 않는다.
- 추가 비용 0원은 목표이며 보장된 가격이 아니다. 기존 구독료, 도메인 갱신, 백업 및 무료 정책 변경은 별도 고려 사항이다.

## 3. 초기 AI 연결 대상

| AI | 기본 역할 | 비용 없는 우선 연결 후보 | 대체 수단 |
|---|---|---|---|
| ChatGPT | 의장, 전략, 종합 | 공식 구독 연동이 실제 지원되는 경우에만 | 수동 질문/답변 등록 |
| Claude | 기획, 반론, 문서 검토 | 허용된 Claude Code 구독 실행 환경 | 수동 |
| Gemini | 총괄 비서, 조사, 일반 업무 | 공식 무료 API | 수동 |
| Codex | 코딩, 기술 검토 | 공식 CLI/SDK, 기존 Plus 인증 | 수동/로컬 워커 |
| Pickle | 일정, 메일, 개인 비서 | 전용 업무 페이지 및 지원되는 예약 작업 | 수동 |

모델과 가상 직원은 분리한다. 한 모델이 여러 역할을 맡을 수 있으며 방마다 역할/의장을 변경할 수 있다. MCP는 도구 연결 규격이며 자체적으로 모델을 실행하거나 예약하지 않는다. 브라우저 쿠키 추출, 비공식 인증 우회, 로그인 세션 탈취 방식은 금지한다.

## 4. 시스템 아키텍처

```mermaid
flowchart TD
 U[사용자 PC/모바일] --> A[Cloudflare Tunnel + Access]
 A --> R[AI Roundtable]
 A --> C[AI Company]
 R <--> C
 R --> B[공통 Backend]
 C --> B
 B --> E[오케스트레이션 엔진 / 정책 검사]
 E --> Q[영속 작업 큐 / 스케줄러]
 E --> D[(PostgreSQL)]
 Q --> G[AI Adapter Manager]
 G --> M[Gemini 무료 API]
 G --> X[Codex 공식 실행 환경]
 G --> H[ChatGPT / Claude 조건부 연동]
 G --> P[Pickle 전용 중계 페이지]
 G --> L[선택적 개인 PC 워커]
```

### 기술 스택 (초기 제안)

- 운영: Oracle Cloud Ubuntu ARM64 VM, Docker Compose
- 프런트: React + TypeScript + Tailwind CSS, 두 앱 또는 두 라우트
- 백엔드: Node.js + Fastify, REST API, WebSocket/SSE
- DB: PostgreSQL, 마이그레이션 및 트랜잭션 지원
- 큐: PostgreSQL 기반 영속 작업 큐 및 lease, 스케줄러 (cron 기반)
- 접속: Cloudflare Tunnel + Access, 허용된 사용자만 접속
- 개발: 로컬 Docker Compose, GitHub Private, Vitest / Playwright
- 주소 후보: `roundtable.oddz.click`, `company.oddz.click`
- 로컬 워커: Windows PC의 파일/CLI 작업이 필요할 때만 실행, 외부 방향 연결

Oracle 서버는 모델 추론 서버가 아니라 업무 조율 서버다. 무료 VM 가용성, 실제 계정의 OCPU/RAM/스토리지 한도, 휴면 회수 정책, ARM64 호환성을 배포 전에 확인한다. 무료 서버의 영구 가동을 보장하지 않는다. Vercel/Supabase는 필수 아님. 초기에는 단일 VM과 단일 DB로 운영한다. 고비용 브라우저 자동화나 GPU 모델 호스팅은 제외한다.

## 5. AI Roundtable 기능

- 방 생성/삭제/이름 변경/복제/즐겨찾기/검색/보관, 방 개수 인위적 제한 없음.
- AI 붙이기: 공급자 선택 → 지원되는 인증/CLI/MCP/수동 방법 안내 → 연결 테스트 → 방에 추가. 연결용 프롬프트나 명령은 검증된 어댑터에만 제공.
- `@ChatGPT`, `@Claude`, `@Gemini`, `@Codex`, `@Pickle`, `@전체`, `@의장` 호출.
- 자연어 전체 호출(예: 다들 의견 줘)은 명시적으로 허용된 의도만 라우팅하며 오인식 시 사용자 확인.
- 답장/인용, Markdown, 코드 표시, 긴 답변 접기, 스트리밍 지원 시 출력, 작성 중/대기/실패 표시, 응답 소요 시간, 재시도/중지.
- 사용자 중간 개입: 실행 중 요청 변경 시 기존 계획을 중단하거나 새 버전으로 명시적 재계획.
- 첨부파일, TXT/Markdown/JSON 내보내기, 보관 기간 1/7/30/90일 또는 직접 설정은 후속 단계.
- 템플릿: 개발실, 공모전 기획실, 개인 비서실, 찬반 토론방, 학업 관리실, 여행 계획실.
- 모바일 대응 UI와 PWA/푸시 알림은 후속 단계. 공개 초대, 친구 목록, 고객 상담방, Slack 연동, 추천인 제한은 MVP 제외.

### 협업 모드

| 모드 | 동작 |
|---|---|
| 개별 | 한 AI만 호출 |
| 병렬 | 같은 질문을 독립적으로 전달, 답변 비교 |
| 순차 | 앞선 결과를 다음 AI에게 전달 |
| 토론 | 찬반 또는 교차 검토 후 종합 |
| 의장(팀장) | 의장이 작업 계획 제안, 엔진이 검증/배정, 최종 보고 |

## 6. AI Company 기능

대표(사용자)는 목표/지시/결재를 담당한다. 아래 조직은 초기 템플릿이며 사용자가 자유롭게 부서와 직원을 추가, 삭제, 변경할 수 있어야 한다. 모든 직원을 동시에 실행하지 않는다.

| 조직 | 팀 및 담당 업무 |
|---|---|
| 대표 직속 비서실 | 총괄 비서, 일정·마감, 뉴스·브리핑, 결재·보고 |
| 학업·진로본부 | 학업, 자격증, 취업(교직원/공공기관), 대외활동 |
| 개발·기획본부 | 서비스 기획, 개발, 품질 검수, 프로젝트 관리 |
| 재무관리본부 | 가계부, 예산, 목표자금, 구독 관리 |
| 생활관리본부 | 건강, 일상, 여행, 개인자료 관리 |

- 조직도 및 사무실 대시보드: 부서/직원 카드, 역할, 연결 모델, 업무 상태, 결재 대기, 사용량.
- 직원 설정: 이름, 직책, 상위 관리자, 역할 프롬프트, 모델, 접근 범위, 실행 한도.
- 사내 메신저: 1:1 직원 간 메시지, 부서 채팅, 업무 협조 요청, 공지, 인수인계. 단순 전달에는 모델 호출하지 않음.
- 업무: 생성/배정/우선순위/마감/진행/완료/실패/재배정/결과물.
- 보고: 일일/주간/월간 보고, 부서 보고, 대표 종합 보고, 원본 근거 링크.
- 결재: 승인/반려/수정 지시, 승인 범위와 실행 결과 감사 기록. AI는 자기 결재 승인 불가.
- 일정: 직접 지시, 예약 실행, 이벤트 기반 트리거. 동일 업무 중복 실행 방지.
- 브리핑 예시: 07:30 일정, 마감, 주요 뉴스 5건 및 업무 현황. 22:00 일일 결산 등은 사용자가 활성화할 때만 실행. 시간대 Asia/Seoul.
- 장기 연동 후보: 카이온, 가계부, GitHub, 캘린더, 쓱-싹, 기존 ODDZ 프로젝트. 기존 서비스 데이터 구조와 권한은 별도 확인 전 변경하지 않는다.

## 7. 두 서비스 양방향 연동

1. 컴퍼니 → 라운드테이블: 부서가 회의를 요청하면 승인된 참가자/안건/업무 ID를 가진 회의방 생성. 회의 결과와 회의록 링크를 원래 업무에 연결하여 보고/결재 대기 상태로 전환.
2. 라운드테이블 → 컴퍼니: 사용자가 대화 결과를 업무로 전환하면 목적, 결과물, 담당 부서, 마감, 원본 방/메시지 ID를 저장. 필요시 대표 승인 후 실행.
3. 직원은 라운드테이블에서도 호출 가능. 직원 ID, 역할, 허용 데이터 범위를 유지한다.
4. 공통 모델 연결, 인증정보, DB, 작업 큐, 호출 한도, 보안 로그를 공유한다. 두 화면에서 같은 업무를 중복 실행하지 않도록 idempotency key 사용.
5. 전체 부서 기록을 모든 AI에게 공개하지 않는다. 업무별 필요한 데이터만 전달한다.

## 8. 오케스트레이션 엔진

의장이나 직원 AI의 자연어를 직접 실행 명령으로 취급하지 않는다. 구조화된 계획을 생성하고 서버가 JSON Schema 및 권한 정책으로 검증한다.

```json
{
  "mode": "leader",
  "leader": "gemini",
  "goal": "신규 서비스 기획 검토",
  "maxRounds": 2,
  "tasks": [
    {"id": "t1", "agentId": "researcher", "instruction": "공개 자료 조사", "dependsOn": [], "permissions": ["text"]},
    {"id": "t2", "agentId": "reviewer", "instruction": "기획 검토", "dependsOn": ["t1"], "permissions": ["text"]}
  ],
  "finalAgent": "gemini"
}
```

- 참가자 존재 및 활성 상태, 권한, 의존성 순환, 실행 횟수, 무료 정책, 데이터 전송 범위를 검증.
- 상태: pending / running / awaiting_approval / awaiting_manual / quota_exhausted / completed / failed / cancelled / timeout.
- 초기 제한 제안: 요청당 모델 호출 최대 12회(의장 계획·종합·재시도 포함), 토론 최대 3라운드, 동시 실행 3개, 일반 응답 120초, Codex 600초, Pickle 900초. 일시 오류 재시도 최대 2회, 외부 부작용 작업 자동 재시도 0회. 실제 검증 후 조정.
- 큐는 원자적 claim, lease 만료, heartbeat, idempotency key를 사용한다. 외부 결과가 불확실한 작업은 자동 재실행하지 않고 확인 대기.
- 취소 시 새 호출 금지, 진행 요청 취소 시도, 취소 이후 늦게 도착한 결과의 후속 작업 실행 금지. 외부 서비스의 이미 실행된 작업까지 되돌릴 수 있다고 주장하지 않는다.
- 스케줄러는 재부팅 후 복구하며 지난 업무 일괄 폭주 방지. 기본적으로 모든 예약 비활성화.
- 프롬프트는 역할/목표/필요한 맥락/출력 규격을 분리하고 전체 대화 전송을 최소화한다.

### 공통 어댑터 계약 (예시)

```ts
interface AIAdapter {
  id: string;
  connect(): Promise<ConnectionResult>;
  disconnect(): Promise<void>;
  healthCheck(): Promise<HealthStatus>;
  getCapabilities(): Promise<Capabilities>;
  sendMessage(request: AIRequest): AsyncIterable<AIEvent>;
  cancelTask(taskId: string): Promise<void>;
}
```

지원하지 않는 스트리밍/취소/사용량 조회는 capability로 명시한다. 상태 이벤트는 `started`, `delta`, `completed`, `error`, `usage`, `approval_required` 등을 사용한다. MockAdapter는 테스트에만 사용하고 실제 연결 UI에서는 모의 응답임을 명시한다.

## 9. Pickle 연동 검증

공식 외부 API 및 예약 실행 가능성은 미확정. 외부 에이전트가 지정 페이지를 방문할 수 있다면 다음 방식 검증:

1. 서버가 승인된 개별 업무를 Pickle 전용 큐에 발행한다.
2. Pickle이 제한된 인증으로 해당 업무만 조회/수락한다.
3. 기존 연결 계정의 허용 범위 내에서 업무를 수행한다.
4. 업무 ID에 결과를 등록한다. 서버는 인증, 상태, 중복을 검증한다.
5. 지원되는 경우에만 5분 단위 확인을 설정한다. 불가능하면 수동 연결로 유지한다.

검증 항목: 웹 접근, 인증 처리, 읽기/제출, 예약 주기, 계정 한도, 중복 방지, 토큰 폐기, 권한 밖 작업 차단. 전용 페이지에 전체 대화, API 키, 관리자 토큰을 노출하지 않는다. Pickle 자체 도구의 권한을 우리 서버가 강제할 수 없으면 민감/실행 업무는 허용하지 않는다.

## 10. 보안 요구사항

- 개인 전용 인증: Cloudflare Access 및 서버 자체 세션/토큰 검증. 방 URL만으로 로그인 불가. Access를 우회하는 원본 서버 직접 접근 차단.
- SSH 키 인증, 필요한 포트만 허용, 비루트 실행, 컨테이너 권한 최소화, DB 외부 공개 금지.
- API 키/구독 인증은 브라우저, 일반 DB, Git, 로그, 프롬프트에 저장하지 않는다. 서버 전용 비밀 저장소 또는 권한 제한 파일을 사용하고 암호화 키를 데이터와 분리한다. Windows 워커는 OS 보안 저장소 사용.
- API 키 노출 방지와 추가 과금 0원은 핵심이다. 결제 미연결 무료 프로젝트 사용, 키 분리/폐기, 공급자 권한 제한, 키 마스킹, 강제 무료 정책을 적용한다.
- 모든 AI 기본 권한은 해당 작업 대화 읽기 및 텍스트 답변 작성만. 파일 읽기/쓰기, 명령 실행, 외부 메일·예약·결제·일정 변경은 별도 범위 및 실제 사용자 승인 필요.
- Codex/CLI는 별도 제한 작업 디렉터리에서 실행. 관리자 홈, 환경변수, 다른 프로젝트, SSH 키, Docker 소켓 접근 금지. 샌드박스가 검증되지 않으면 실행 기능 비활성화.
- 외부 응답과 첨부파일은 신뢰하지 않는 데이터로 취급. 프롬프트 인젝션이 정책을 바꾸지 못하도록 권한 검사를 모델 밖에서 수행.
- Origin/Host 검사, CSRF, 세션 만료, 입력 검증, Markdown/HTML 정화, 첨부파일 크기/유형 제한, 외부 요청 대상 제한, rate limiting 적용.
- 개인정보/인증정보 패턴 탐지 및 전송 전 미리보기. 탐지의 한계를 명시. 민감한 일정/메일/재무 데이터 전송은 명시 승인, 비밀번호/키/인증번호는 차단.
- Pickle 및 워커 전용 토큰은 최소 범위, 만료, 폐기, 재사용 방지. 관리자 인증과 분리. 필요 시 중계 데이터 기본 24시간 TTL.
- 데이터 삭제는 관련 메시지/첨부/업무 기록 및 보관 정책에 맞춰 처리. 백업·외부 AI 제공업체의 보존 데이터는 별도 정책에 따름.
- 비밀정보를 제외한 감사 로그, 암호화 백업, 복원 테스트. 무료 VM 회수 또는 장애에 대비해 서버 외부에도 백업 보관.

## 11. 데이터 및 API 설계

### 주요 테이블

- `providers`, `agents`, `agent_capabilities`: 공급자 및 가상 직원 설정, 비밀 참조 ID만 저장
- `departments`, `department_members`: 조직 계층 및 직원 소속
- `rooms`, `room_agents`, `messages`, `attachments`: 회의/대화
- `workflows`, `tasks`, `task_dependencies`, `task_attempts`: 업무 실행과 의존 관계
- `meetings`, `reports`, `approvals`: 회의↔업무 연결 및 결과/결재
- `schedules`, `usage_logs`, `security_logs`, `settings`: 정기 업무와 운영 기록

모든 핵심 레코드에 UUID, 생성/수정 시각, 상태 및 필요한 외래키/인덱스를 둔다. 메시지는 room_id, sender_id/type, content, reply_to, task_id, duration_ms, visibility, status를 포함한다. 업무에는 source_room_id, department_id, assigned_agent_id, deadline, idempotency_key, lease 정보 포함. 비밀정보는 별도 관리.

### 초기 REST 경로 (제안)

```text
GET/POST   /api/rooms
DELETE     /api/rooms/:id
GET/POST   /api/rooms/:id/messages
GET        /api/agents
POST       /api/agents/:id/connect
POST       /api/agents/:id/test
POST       /api/workflows
POST       /api/workflows/:id/cancel
GET/POST   /api/departments
GET/POST   /api/tasks
POST       /api/tasks/:id/meeting
POST       /api/rooms/:id/convert-to-task
GET/POST   /api/reports
POST       /api/approvals/:id/approve
POST       /api/approvals/:id/reject
GET/POST   /api/schedules
GET        /api/usage
GET        /api/security/logs
GET        /relay/v1/tasks
POST       /relay/v1/tasks/:id/claim
POST       /relay/v1/tasks/:id/result
POST       /relay/v1/tasks/:id/error
```

릴레이 API는 관리자 API와 인증 및 권한을 분리한다. 실시간 이벤트에는 room/workflow/task ID를 포함하고 구독 권한을 검증한다.

## 12. UI 요구사항

한국어 기본, 라이트/다크 모드, PC/모바일 반응형, 둥근 카드와 읽기 쉬운 UI. 셋톡의 직관적인 사용 흐름을 참고하되 디자인 자산은 독립적으로 제작.

- 통합 홈: Roundtable / Company 진입, AI 관리, 사용량, 보안 설정.
- Roundtable: 좌측 방 목록, 중앙 채팅, 우측 참가자/업무 진행 상황(접기 가능), 의장 왕관, 상태/시간, 하단 @호출 및 중지.
- Company: 대표실, 조직도, 가상 사무실, 직원 카드, 업무 보드, 보고함, 결재함, 사내 메신저.
- 공통: 연결 상태(실제/수동/미검증/한도 소진), 비용 정책, 승인 모달, 긴급 중지, 오류/재시도 안내.
- 실제 연결되지 않은 AI가 답변한 것처럼 표시하지 않는다. 예시 데이터는 데모로 명시한다.

## 13. 저장소 구조 제안

```text
ai-workspace/
  apps/
    roundtable/
    company/
    backend/
  packages/
    orchestration/
    adapters/       # mock, gemini, codex, chatgpt, claude, pickle, manual
    security/
    database/
    shared/
  workers/
    local-pc/
    pickle-relay/
  infra/
    docker-compose.yml
  tests/
  docs/
    INTEGRATION_STATUS.md
    ARCHITECTURE.md
    DEPLOYMENT.md
  .env.example
  .gitignore
  README.md
  SECURITY.md
```

실제 기술 검증 결과에 따라 단순화 가능. 비밀정보와 실제 DB/백업 파일은 저장소에 포함하지 않는다.

## 14. 개발 순서 및 완료 기준

| 단계 | 범위 | 완료 기준 |
|---|---|---|
| v0.0.1 | 기술 검증 | 공식 연동 문서, 무료 인증, OCI/ARM64, Pickle 실험 결과 기록 |
| v0.1 | 공통 엔진 및 Roundtable 기본 | Mock/수동 채팅, DB 영속성, 인증, 정책, 중지 |
| v0.2 | 무료 AI 연결 | Gemini 무료 및 Codex 기존 구독 검증 성공 시 연결, 나머지 수동 |
| v0.3 | 회의 엔진 | 개별/병렬/순차/토론/의장, 한도 및 큐 |
| v0.4 | Company 기본 | 조직도/직원/업무/보고/결재/사내 메시지 |
| v0.5 | 양방향 연동 | 회의 소집, 업무 전환, 결과 링크 및 중복 방지 |
| v0.6 | 외부 연동 | 검증된 Claude/ChatGPT/Pickle, PC 워커, 승인 통제 |
| v0.7 | 자동 업무 | 예약/이벤트, 브리핑, 알림, 기존 프로젝트 연동 검토 |
| v1.0 | 운영 안정화 | Oracle 배포, 백업 복구, 모바일, 보안/비용 검수 |

### 필수 검수

- [ ] 앱 재시작 후 대화/업무 복원
- [ ] 두 앱에서 공통 직원/업무 ID 및 동일 사용량 정책 적용
- [ ] 개별/전체 호출, 각 협업 모드, 중간 개입, 중지 정상 동작
- [ ] 잘못된 계획/순환 의존성/권한 위반 거부
- [ ] 작업 중복 실행 방지, 재부팅/오류/한도 소진 처리
- [ ] 무료 정책 불명확 또는 무료 한도 소진 시 유료 호출 0건
- [ ] 미검증 어댑터의 상태 및 수동 대체 경로 정확히 표시
- [ ] 비인가 접속 및 원본 서버 접근 차단
- [ ] API 키/인증 토큰이 프런트/로그/Git/모델 입력에 노출되지 않음
- [ ] 악성 메시지로 파일 수정/명령 실행/권한 확대 불가
- [ ] 결재 없이 외부 부작용 작업 수행 불가
- [ ] Pickle 토큰으로 다른 업무/관리자 데이터 접근 불가
- [ ] 백업 및 복원 테스트, 모바일 화면 검수

## 15. Codex 착수 지시

1. 기존 저장소가 있다면 먼저 파일 구조와 현재 변경 상태를 확인하고 사용자 파일을 임의로 덮어쓰지 않는다.
2. 이 README를 요구사항 기준으로 사용한다. 구현/미구현/검증 실패를 구분한다.
3. 공식 문서에서 연결 정책 및 무료 한도를 확인하고 기술 검증 보고서를 작성한다. 참고 링크의 최신 내용은 재검증 대상이다.
4. 우선 로컬에서 v0.1을 구현한다. MockAdapter와 ManualAdapter로 두 서비스의 공유 데이터 구조와 Roundtable 기본 채팅/정책을 검증한다. 유료 API 키 없이 실행 가능한 개발 환경을 제공한다.
5. 다음으로 Gemini 무료 연결과 Codex 공식 구독 기반 연동을 각각 검증한다. 실패하면 수동 연결을 유지하고 인증 우회를 하지 않는다.
6. Oracle 배포용 Compose와 문서를 준비하되, 사용자 승인 없이 유료 리소스를 생성하거나 실제 배포·외부 공개·예약 실행을 시작하지 않는다.
7. 결과물: 실행 가능한 소스, 마이그레이션, `.env.example`(가짜 값만), 실행 스크립트, 테스트, 보안 문서, 배포 가이드, 기술 검증 기록. 구현 결과와 다음 단계 및 제한사항을 보고한다.

## 16. 참고 자료 및 미확정 사항

- 셋톡: https://gonipro.app/settok/ (공개 기능 설명 기준)
- OpenAI Codex: https://developers.openai.com/codex/
- Claude Code: https://code.claude.com/docs/en/overview
- Gemini API: https://ai.google.dev/gemini-api/docs
- Oracle Cloud Free Tier: https://www.oracle.com/cloud/free/
- Cloudflare Tunnel: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- LLM Council: https://github.com/karpathy/llm-council (교차 검토 설계 참고 후보)

위 링크는 개발 검증 출발점이며 본 문서에서 최신 정책을 다시 실측/검증한 것은 아니다. Pickle 공식 외부 연동, 일반 ChatGPT 구독 자동 호출, Claude 구독 기반 자체 앱 연동, Oracle 계정별 무료 사양 및 ARM64 실행 가능성은 모두 미확정이다. 무료 한도 내에서 동작하지 않는 기능은 수동/비활성 상태로 남기는 것이 요구사항이며, 비용을 발생시켜 억지로 완성하지 않는다.
