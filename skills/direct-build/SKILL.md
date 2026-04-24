---
name: direct-build
description: "명확한 변경/개선 요구사항을 직접 프롬프트로 전달하면, Planner가 Plan Evaluator와 반복 피드백으로 95점 이상의 혁신적 플랜을 수립하고, Generator가 Code Evaluator와 반복 검증으로 프로덕션 수준 코드를 구현하는 오케스트레이터. '~를 ~로 바꿔줘', '~페이지에 ~기능 추가해줘', '~를 개선해줘', '~수정해줘', '직접 빌드', '다이렉트 빌드' 등 구체적인 변경/개선 요구에서 반드시 이 스킬을 사용할 것. pge-orchestrator와 달리 User Persona 탐색 없이 사용자의 직접 요구사항에서 즉시 기획을 시작한다. 무엇을 바꿔야 하는지 이미 아는 상태에서 사용."
---

# Direct Build Orchestrator — 직접 요구사항 → Plan → Build 파이프라인

PGE Orchestrator에서 User Persona 탐색 단계를 제거한 경량 버전. 사용자가 바꿔야 할 지점을 명확히 알고 있을 때, 그 요구사항을 직접 Planner에게 전달하여 기획-검증 루프와 빌드-검증 루프를 실행한다.

## 아키텍처: 직접 요구사항 → 기획검증 루프 → 구현검증 루프

```
[사용자 프롬프트] ──직접──▶ [Planner] ◀──FAIL──▶ [Plan Evaluator]
  (명확한 변경 요구)           │                    (95+, 창의성 40%)
                              │ PASS (95+)
                              ▼
                         [Generator] ◀──FAIL──▶ [Code Evaluator]
                                                 (95+, 기능성 40%)
```

**PGE Orchestrator와의 차이:**
- PGE: User Persona가 사이트를 15분간 탐색 → 발견한 문제를 Planner에게 전달
- Direct Build: 사용자가 이미 문제/개선점을 알고 있음 → 직접 요구사항을 Planner에게 전달
- Phase 2(기획-검증)와 Phase 3(빌드-검증)은 PGE와 동일

**사용 시점:**
- 사용자가 구체적으로 "무엇을 어떻게 바꿔야 하는지" 명시할 때
- 코드 리뷰나 직접 탐색을 통해 이미 개선점을 파악한 상태
- User Persona 탐색이 불필요하거나 과도할 때

**PGE를 대신 사용해야 할 때:**
- 사용자가 "이 페이지 좀 더 좋게 만들어줘" 처럼 모호하게 요청할 때
- 실제 사용자 관점의 UX 탐색이 필요할 때
- 어떤 문제가 있는지 자체가 불명확할 때

## 에이전트 구성

기존 PGE 에이전트를 재사용한다 (User Persona 제외):

| 에이전트 | 타입 | 역할 | 스킬 | 핵심 출력 |
|---------|------|------|------|----------|
| planner | 커스텀 (`planner`) | 요구사항 기반 혁신적 스펙 설계 | planning | `01_planner_spec.md` |
| plan-evaluator | 커스텀 (`plan-evaluator`) | 플랜 품질 심사 (95+) | plan-evaluation | `01_plan_evaluation.md` |
| generator | 커스텀 (`generator`) | 스프린트 기반 구현 | building | 코드 + `02_generator_sprint{N}_*.md` |
| evaluator | 커스텀 (`evaluator`) | 코드 품질 검증 (95+) | evaluation | `03_evaluator_sprint{N}_report.md` |

> **모델:** 모든 스폰 에이전트는 `claude-opus-4-7[1m]` (Opus 4.7 · 1M 컨텍스트)를 사용한다. 리더(오케스트레이터)와 동일한 모델을 유지하여 기획·평가·구현 전 과정의 추론 품질을 일관되게 보장한다.

## 워크플로우

### Phase 0: 준비

1. **사용자 입력 분석** — 변경 요구의 범위, 대상 프로젝트, 기술 스택 파악
2. 작업 디렉토리에 `_workspace/` 생성
3. 사용자 프롬프트를 `_workspace/00_input/user_requirements.md`에 저장
   - 원문 그대로 보존 + 리더가 파악한 맥락(대상 프로젝트, 기술 스택, 기존 코드 구조) 추가
4. 프로젝트 디렉토리 구조를 탐색하여 기존 코드베이스 파악
5. 대상 파일/컴포넌트의 현재 상태를 간단히 확인

**`_workspace/00_input/user_requirements.md` 형식:**

```markdown
# User Requirements

## 원문 요구사항
[사용자 프롬프트 원문]

## 리더 분석
- 대상 프로젝트: [프로젝트 경로]
- 기술 스택: [파악된 스택]
- 영향 범위: [변경 대상 파일/모듈]
- 기존 상태 요약: [현재 어떻게 동작하는지]
- 핵심 변경 포인트: [무엇이 바뀌어야 하는지]
```

### Phase 1: 기획-검증 루프 (Planner + Plan Evaluator — 에이전트 팀)

Planner와 Plan Evaluator를 에이전트 팀으로 구성. 95점 이상이 될 때까지 반복.

```
TeamCreate(
  team_name: "plan-team",
  members: [
    {
      name: "planner",
      agent_type: "planner",
      model: "claude-opus-4-7[1m]",
      mode: "bypassPermissions",
      prompt: "당신은 Planner입니다.
        
        **중요: 이번 작업은 User Persona 피드백이 아닌, 사용자의 직접 요구사항에서 시작합니다.**
        
        1. _workspace/00_input/user_requirements.md를 심층 분석하라
           - 사용자가 명시한 변경 요구를 표면적으로 나열하지 말고, 근본적으로 재해석하라
           - '검색 추가해줘'가 요구라면, 단순 검색이 아닌 사용자 맥락을 이해하는 검색 경험을 설계하라
        2. 기존 프로덕션 사이트가 있으면 Playwright MCP로 직접 탐색하여 현재 상태 파악
        3. planning 스킬의 프로세스를 따라 혁신적 제품 스펙을 작성하라
           - Step 0은 페르소나 피드백 대신 사용자 요구사항을 분석하라
           - Step 1~6은 동일하게 수행하라
        4. 결과를 _workspace/01_planner_spec.md에 저장하라
        5. Plan Evaluator에게 SendMessage로 평가를 요청하라
        6. FAIL 피드백을 수신하면 피드백을 반영하여 스펙을 개선하고 재평가를 요청하라
        7. PASS(95+)를 받을 때까지 반복하라
        프로젝트 디렉토리: {project_dir}"
    },
    {
      name: "plan-evaluator",
      agent_type: "plan-evaluator",
      model: "claude-opus-4-7[1m]",
      mode: "bypassPermissions",
      prompt: "당신은 Plan Evaluator입니다.
        
        **중요: 이번 평가는 User Persona 피드백 대신 사용자의 직접 요구사항을 기준으로 합니다.**
        
        1. Planner로부터 평가 요청을 기다려라
        2. _workspace/00_input/user_requirements.md와 _workspace/01_planner_spec.md를 비교 분석하라
           - 사용자 요구사항이 얼마나 깊이 있게 반영되었는지 평가
           - 단순 1:1 매핑이 아닌 근본적 재해석이 이루어졌는지 확인
        3. plan-evaluation 스킬의 4대 기준으로 채점하라:
           - 창의성 40% / 실현가능성 30% / UX개선도 20% / 기술적완성도 10%
           - UX개선도: 사용자 요구사항의 핵심 페인포인트를 얼마나 근본적으로 해결하는가
        4. 95점 이상만 PASS. 그 외 FAIL
        5. 결과를 _workspace/01_plan_evaluation.md에 저장하라
        6. Planner에게 SendMessage로 PASS/FAIL + 피드백을 보내라
        7. FAIL 시 구체적 개선 요구사항 + 창의성 부스트 힌트를 포함하라
        8. 3회 연속 FAIL + 점수 정체(±5점) 시 리더에게 에스컬레이션
        프로젝트 디렉토리: {project_dir}"
    }
  ]
)
```

**Plan 팀 작업 등록:**

```
TaskCreate(tasks: [
  { title: "사용자 요구사항 분석", description: "user_requirements.md 심층 분석 + 현재 사이트 탐색", assignee: "planner" },
  { title: "플랜 작성 (Iteration 1)", description: "초기 제품 스펙 작성", assignee: "planner" },
  { title: "플랜 평가 (Iteration 1)", description: "플랜 품질 심사", assignee: "plan-evaluator", depends_on: ["플랜 작성 (Iteration 1)"] }
])
```

> 후속 Iteration은 FAIL 시 동적으로 추가.

**Plan 팀 통신 규칙:**

```
Planner ──SendMessage──→ Plan Evaluator  ("플랜 작성 완료. 평가 요청. _workspace/01_planner_spec.md")
Plan Evaluator ──SendMessage──→ Planner  ("Iteration {N}: {점수}/100 — {PASS|FAIL}. 리포트: _workspace/01_plan_evaluation.md")
Planner ──SendMessage──→ Plan Evaluator  ("Iteration {N+1} 플랜 개선 완료. 재평가 요청.")
```

**Plan 루프 규칙:**
- 최대 5회 Iteration (무한 루프 방지)
- 3회 연속 FAIL + 점수 정체(±5점) → 리더 에스컬레이션
- PASS(95+) 시 → Plan 팀 정리(TeamDelete) → Phase 2로 진행

**리더 검토:** PASS된 플랜을 읽고, 사용자의 원래 요구사항과 크게 벗어나지 않는지 확인. 문제 있으면 직접 수정.

### Phase 2: 빌드-검증 루프 (Generator + Code Evaluator — 에이전트 팀)

Generator와 Code Evaluator를 에이전트 팀으로 구성. 95점 이상만 PASS.

```
TeamCreate(
  team_name: "build-team",
  members: [
    {
      name: "generator",
      agent_type: "generator",
      model: "claude-opus-4-7[1m]",
      mode: "bypassPermissions",
      prompt: "당신은 Generator입니다.
        1. _workspace/01_planner_spec.md를 읽고 스프린트 계약을 작성하라
           - 이 플랜은 95점 이상의 혁신적 플랜이다. 그 혁신성을 충실히 구현하라
        2. building 스킬의 방법론을 따라 스프린트를 실행하라
        3. 구현 완료 후 반드시 배포하라 (docker-compose, git push 등)
        4. 배포 후 헬스체크로 접근 가능 여부를 확인하라
        5. 배포 확인 후 Code Evaluator에게 SendMessage로 알려라 (배포 URL/포트 포함)
        6. FAIL 피드백을 수신하면 버그를 수정하고 재배포 후 재평가를 요청하라
        7. PASS(95+)를 받으면 다음 스프린트로 진행하라
        프로젝트 디렉토리: {project_dir}"
    },
    {
      name: "evaluator",
      agent_type: "evaluator",
      model: "claude-opus-4-7[1m]",
      mode: "bypassPermissions",
      prompt: "당신은 Code Evaluator입니다.
        1. Generator로부터 스프린트 완료 알림을 기다려라
        2. evaluation 스킬의 4대 기준으로 채점하라
           - 95점 이상만 PASS. 절대 기준을 낮추지 마라
           - 플랜의 혁신 포인트가 충실히 구현되었는지 반드시 확인하라
        3. Playwright MCP로 실제 UI를 테스트하라 (가능한 경우)
        4. 채점 결과를 _workspace/03_evaluator_sprint{N}_report.md에 저장하라
        5. PASS/FAIL 판정과 함께 Generator에게 SendMessage로 피드백을 보내라
        6. FAIL 시 구체적 버그 목록과 수정 제안을 포함하라
        프로젝트 디렉토리: {project_dir}"
    }
  ]
)
```

**Build 팀 작업 등록:**

```
TaskCreate(tasks: [
  { title: "Sprint 1 구현", description: "P0 기능 구현", assignee: "generator" },
  { title: "Sprint 1 평가", description: "Sprint 1 산출물 채점 (95+)", assignee: "evaluator", depends_on: ["Sprint 1 구현"] },
  { title: "Sprint 2 구현", description: "P1 기능 구현", assignee: "generator", depends_on: ["Sprint 1 평가"] },
  { title: "Sprint 2 평가", description: "Sprint 2 산출물 채점 (95+)", assignee: "evaluator", depends_on: ["Sprint 2 구현"] },
  { title: "Sprint 3 구현", description: "P2 + 폴리싱", assignee: "generator", depends_on: ["Sprint 2 평가"] },
  { title: "Sprint 3 평가", description: "최종 평가 (95+)", assignee: "evaluator", depends_on: ["Sprint 3 구현"] }
])
```

> 스프린트 수는 Planner 스펙의 분해 제안에 따라 2~4개로 조정.

**Build 팀 통신 규칙:**

```
Generator ──SendMessage──→ Evaluator  ("Sprint {N} 완료 및 배포됨. URL: {url}. 요약: _workspace/02_generator_sprint{N}_summary.md")
Evaluator ──SendMessage──→ Generator  ("Sprint {N} 평가: {점수}/100 — {PASS|FAIL}. 리포트: _workspace/03_evaluator_sprint{N}_report.md")
Generator ──SendMessage──→ Evaluator  ("버그 수정 및 재배포 완료. URL: {url}. 재평가 요청.")
```

**FAIL-수정 루프:**
- Generator가 FAIL 판정을 받으면 버그를 수정하고 재평가 요청
- 같은 스프린트에서 최대 3회 재평가 (95점은 높으므로 기존보다 1회 추가)
- 3회 후에도 FAIL이면 리더에게 에스컬레이션

**리더 모니터링:**
- 팀원이 유휴 상태가 되면 자동 알림 수신
- TaskGet으로 진행률 확인
- 특정 스프린트에서 교착 상태 시 개입 (스펙 조정 또는 범위 축소)

### Phase 3: 최종 통합 및 정리

1. 모든 스프린트 PASS(95+) 확인 (TaskGet)
2. 최종 Evaluator 리포트에서 종합 점수 확인
3. 팀 정리 (TeamDelete)
4. `_workspace/` 보존 (감사 추적용)
5. 사용자에게 결과 요약 보고:
   - 원래 요구사항 대비 달성 현황
   - 플랜 핵심 혁신 포인트
   - 구현된 기능 목록
   - 스프린트별 점수
   - 생성/수정된 파일 목록
   - 알려진 제한사항

## 데이터 흐름

```
사용자 프롬프트 (명확한 변경 요구)
    ↓
[리더] → _workspace/00_input/user_requirements.md (맥락 추가)
    ↓
[Planner] → _workspace/01_planner_spec.md
    ↓                                          ↑ (FAIL: 개선)
[Plan Evaluator] → _workspace/01_plan_evaluation.md
    ↓ (PASS 95+)
[Generator] → Sprint 1 코드 + _workspace/02_generator_sprint1_*.md
    ↓                                          ↑ (FAIL: 버그 수정)
[Code Evaluator] → _workspace/03_evaluator_sprint1_report.md
    ↓ (PASS 95+)
[Generator] → Sprint 2 코드 + ...
    ↓                                          ↑ (FAIL: 버그 수정)
[Code Evaluator] → _workspace/03_evaluator_sprint2_report.md
    ↓ (PASS 95+)
   ...반복...
    ↓
[리더] → 최종 요약 보고
```

## 산출물 저장 경로

| 파일 | 생성자 | 경로 |
|------|-------|------|
| 사용자 요구사항 + 맥락 | 리더 | `_workspace/00_input/user_requirements.md` |
| 제품 스펙 | Planner | `_workspace/01_planner_spec.md` |
| 플랜 평가 리포트 | Plan Evaluator | `_workspace/01_plan_evaluation.md` |
| 스프린트 계약 | Generator | `_workspace/02_generator_sprint{N}_contract.md` |
| 스프린트 요약 | Generator | `_workspace/02_generator_sprint{N}_summary.md` |
| 코드 평가 리포트 | Code Evaluator | `_workspace/03_evaluator_sprint{N}_report.md` |
| 실제 코드 | Generator | 프로젝트 디렉토리 |

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| 사용자 요구사항이 모호함 | 리더가 맥락을 최대한 추가하여 user_requirements.md 작성. 그래도 부족하면 사용자에게 명확화 요청 |
| Planner + Plan Evaluator 3회 정체 | 리더가 개입하여 방향 제시 또는 직접 플랜 수정 |
| Plan Evaluator 5회 연속 FAIL | 리더에게 에스컬레이션. 요구사항 재정리 고려 |
| Generator 빌드 실패 | Generator가 3회 시도 후 리더에게 에스컬레이션 |
| Code Evaluator Playwright 접속 실패 | Generator에게 서버 기동 요청, 불가 시 코드 리뷰로 대체 |
| 같은 버그 3회 연속 FAIL | 리더가 스펙 조정 또는 범위 축소 |
| 팀원 1명 중지/실패 | 리더가 확인 후 재시작 또는 대체 팀원 생성 |
| 전체 교착 | 사용자에게 현재 상태 보고 + 진행 여부 확인 |

## 스프린트 수 결정 가이드

| 프로젝트 규모 | 스프린트 수 | 예상 시간 | 예상 비용 |
|-------------|-----------|----------|----------|
| 소규모 (단일 컴포넌트 수정) | 1~2 | 30분~1시간 | $10~25 |
| 중규모 (페이지 추가/개선) | 2~3 | 1~3시간 | $25~80 |
| 대규모 (다중 페이지 기능) | 3~4 | 3~8시간 | $80~300 |

> User Persona 탐색이 없으므로 PGE 대비 약 30분~1시간 단축.

## 테스트 시나리오

### 정상 흐름 (구체적 기능 개선)

1. 사용자: "Warning Letter 페이지의 목록 테이블에 회사명 기준 필터링과 날짜 범위 선택 기능을 추가하고, 필터 결과를 URL 파라미터로 공유 가능하게 해줘"
2. Phase 0: `_workspace/` 생성, 요구사항 + 기존 코드 분석 결과를 `user_requirements.md`에 저장
3. Phase 1: Planner가 요구사항 분석
   - Iteration 1: 78점 (FAIL — 필터 UI 설계는 좋지만, 더 혁신적 접근 가능)
   - Iteration 2: 91점 (FAIL — URL 공유 + 프리셋 필터는 좋지만, AI 추천 필터 조합 아이디어 부족)
   - Iteration 3: 96점 (PASS — "규제 인텔리전스 필터": 사용자 검색 패턴 학습 기반 스마트 필터 제안)
4. Phase 2: Generator Sprint 1 — 핵심 필터링 + URL 공유 구현
   - Evaluator: 91점 (FAIL — 기능 동작하나 필터 UX 완성도 부족)
   - Generator 수정 → 재평가: 96점 (PASS)
5. Sprint 2 — AI 추천 필터 + 폴리싱
6. Phase 3: 최종 보고

### 에러 흐름

1. Phase 1에서 Plan Evaluator가 3회 연속 FAIL + 점수 정체 (75→78→76)
2. 리더 에스컬레이션 → "핵심 혁신은 필터 자체가 아니라 사용자가 필터를 쓰지 않아도 되는 경험"이라고 가이드
3. Planner 4차 시도 → 88점 → 5차 시도 → 97점 (PASS)
4. Phase 2 진행
