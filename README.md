# claude-direct-build

Claude Code용 **Direct Build 오케스트레이터** — 명확한 변경/개선 요구사항을 95점 이상의 혁신적 플랜 + 프로덕션 수준 코드로 바꿔주는 에이전트 팀 번들.

## 무엇인가

사용자가 "무엇을 바꿔야 하는지" 이미 아는 상태에서, 그 요구사항을 두 개의 품질 게이트(기획 95+, 구현 95+)를 통과시키는 PGE(Planner-Generator-Evaluator) 파이프라인입니다.

```
[사용자 요구사항] ──▶ [Planner] ◀──FAIL──▶ [Plan Evaluator]   (95+ 통과 시)
                                                 │
                                                 ▼
                                           [Generator] ◀──FAIL──▶ [Code Evaluator]
```

- **기획 루프** (Phase 1): Planner가 요구사항을 재해석 → Plan Evaluator가 창의성 25% / 실현가능성 20% / **User Journey Alignment 30%** / UX개선도 15% / 기술적완성도 10% 기준으로 채점 → **95점 이상만 PASS**
- **빌드 루프** (Phase 2): Generator가 스프린트 단위로 구현·배포 → Code Evaluator가 Playwright로 실 UI 검증, 기능성 25% / 완성도 15% / **User-Facing Deliverable 30%** / 디자인 15% / 독창성 15% 기준으로 채점 → **95점 이상만 PASS**
- 두 평가 모두 BioRegHub 9-스프린트 마라톤 회고(`skills/direct-build/LESSONS_LEARNED.md`)에서 도출한 **5대 기준** — real-user value를 가장 큰 가중치로 두어 wrong-target trap을 회피
- 전 과정 `claude-opus-4-7[1m]` (Opus 4.7 · 1M 컨텍스트)로 동작

"이 페이지 좀 더 좋게 만들어줘" 같은 모호한 요청이 아니라 **"Warning Letter 목록에 회사명 필터와 날짜 범위 선택을 추가하고 URL 공유 가능하게"** 처럼 구체적 변경을 전달할 때 사용합니다.

## 구성

### 스킬 (5개)

| 스킬 | 역할 |
|------|------|
| `direct-build` | 오케스트레이터. TeamCreate로 plan-team / build-team 생성, SendMessage로 피드백 루프 운영 |
| `planning` | 요구사항 → 혁신적 제품 스펙 작성 방법론 (근본 원인 분석, AI 통합, 스프린트 분해) |
| `plan-evaluation` | 플랜 심사 5대 기준 + FAIL 피드백 전략(답이 아닌 방향 제시) |
| `building` | 스프린트 계약 → 구현 → 배포 사이클, Evaluator 피드백 처리 |
| `evaluation` | 회의적 기본값 + Playwright 기반 실 UI 검증, 95+ 채점 방법론 |

### 에이전트 (4개)

| 에이전트 | 역할 |
|---------|------|
| `planner` | User Persona 피드백 또는 직접 요구사항 기반 혁신적 제품 스펙 설계자 |
| `plan-evaluator` | 창의성 25% / 실현가능성 20% / User Journey Alignment 30% / UX개선도 15% / 기술적완성도 10% 심사관 |
| `generator` | 스프린트 계약 → 코드 → git 커밋 → 배포까지 수행하는 풀스택 구현자 |
| `evaluator` | Playwright로 실 UI·API 검증하는 회의적 품질 검증자 |

## 설치

### 개인 사용자 (`~/.claude/`)

```bash
git clone https://github.com/jwoongkim11/claude-direct-build.git
cd claude-direct-build

# 스킬 설치
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/

# 에이전트 설치
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/
```

### 프로젝트 단위 (`.claude/`)

팀/레포 단위로 공유하려면 프로젝트 루트의 `.claude/skills/`, `.claude/agents/`에 복사합니다.

## 사용법

Claude Code 세션에서:

```
direct-build 로 Warning Letter 페이지에 회사명 필터 + 날짜 범위 + URL 공유 추가해줘
```

또는 명시적으로:

```
/direct-build <구체적 변경 요구>
```

오케스트레이터는 프로젝트 루트에 `_workspace/` 디렉토리를 만들어 다음 산출물을 저장합니다:

```
_workspace/
├── 00_input/user_requirements.md   (원문 + 리더 맥락 분석)
├── 01_planner_spec.md              (PASS된 95+ 플랜)
├── 01_plan_evaluation.md           (최종 평가 리포트)
├── 02_generator_sprint{N}_contract.md
├── 02_generator_sprint{N}_summary.md
└── 03_evaluator_sprint{N}_report.md
```

## Direct Build vs PGE Orchestrator

| 항목 | Direct Build | PGE Orchestrator |
|------|--------------|------------------|
| 출발점 | 사용자의 명확한 요구사항 | User Persona의 UX 피드백 |
| Persona 탐색 | ✗ (제외) | ✓ (~15분, Playwright) |
| 소요 시간 | 30분~8시간 (스프린트 수에 따라) | Direct Build + 30분~1시간 |
| 적합한 상황 | 무엇을 바꿔야 하는지 이미 아는 경우 | 어떤 문제가 있는지 탐색이 필요한 경우 |

이 레포는 **Direct Build**에 필요한 최소 구성만 번들링했습니다 (user-persona 에이전트/스킬 제외).

## 프로젝트 규모 가이드

| 규모 | 스프린트 | 예상 시간 | 예상 비용 |
|------|---------|----------|----------|
| 소규모 (단일 컴포넌트 수정) | 1~2 | 30분~1시간 | $10~25 |
| 중규모 (페이지 추가/개선) | 2~3 | 1~3시간 | $25~80 |
| 대규모 (다중 페이지 기능) | 3~4 | 3~8시간 | $80~300 |

## 요구사항

- [Claude Code](https://claude.com/claude-code) (CLI 또는 IDE 확장)
- Opus 4.7 1M 컨텍스트 접근 (`claude-opus-4-7[1m]`)
- 선택: Playwright MCP (실 UI 검증 품질 향상)
- 선택: 프로젝트가 웹앱이면 배포 가능한 환경 (Docker/Vercel/Netlify 등)

## 커스터마이징

- **품질 게이트 낮추기**: `skills/plan-evaluation/SKILL.md`와 `skills/evaluation/SKILL.md`의 95점 임계값을 조정 (권장하지 않음 — 이 기준이 핵심 가치)
- **채점 가중치 변경**: 플랜/코드 평가 기준의 5대 가중치(예: 25/20/30/15/10)를 프로젝트 특성에 맞게 조정. 단, User Journey Alignment / User-Facing Deliverable의 30% 비중을 줄이면 wrong-target trap이 다시 발생할 수 있음 (`LESSONS_LEARNED.md` 참고)
- **스프린트 수 조정**: `skills/direct-build/SKILL.md`의 TaskCreate 블록에서 Sprint 1~3 템플릿 수정
- **모델 변경**: SKILL.md의 4개 `model:` 필드를 다른 Claude 모델 ID로 교체

## 라이선스

MIT. 자유롭게 사용/수정/배포 가능합니다.

## 기여

이슈·PR 환영합니다. 특히:
- 실행 로그 기반의 평가 기준 튜닝 제안
- 타 도메인(모바일, CLI, ML 파이프라인 등)에 맞는 가이드 추가
- 다국어 스킬 버전 (영어판 등)
