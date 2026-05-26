# Direct-Build Lessons Learned — BioRegHub 9-Sprint Marathon Retrospective

작성일: 2026-04-30
근거: Sprint 19~22-F (9-sprint marathon, 4-5개월) + Sprint 22-G paradigm shift (외부 전문가 + 팀원 작업)
목적: direct-build skill + planner/plan-evaluator/generator/evaluator agents에 inscribe할 lesson 정리

---

## 0. 한 줄 요약

> "9-sprint marathon이 architectural maturation 정점에 도달했지만 사용자 가치 = 0이었다.
> 그 wrong target이 paradigm shift의 evidence가 됐지만, 더 일찍 도달할 수 있었다."

---

## 1. 5 CRITICAL Lessons (mandate inscribe)

### Lesson 1 — User Journey End-to-End Verification Mandate ⭐
**증상**:
- 9 sprint 동안 한 번도 "rlawodnd1127@gmail.com 로그인 → eutropin 입력 → 메인 dashboard 첫 화면" end-to-end 따라가 보지 않음
- 사용자가 4-27 verbatim "뭘 눌러도 빈칸"이라고 알려준 후에야 결함 인지

**Root cause**:
- 26 hypothetical fixture P/R 0.7 metric에 mooning
- atlas-v2 paradigm shift가 BriefingDashboard 메인 dashboard와 단절
- "ML accuracy benchmark optimization" mode 고착

**Mandate (모든 agent)**:
- **Planner**: 모든 plan에 "이 변화가 어떤 user (이름/이메일/제품/scenario)에 어떤 가치를 전달하는가?" 명시
- **Plan Evaluator**: User Journey Alignment 30% 가중치 적용 (가장 critical)
- **Generator**: 매 sprint Done 기준에 "real-user end-to-end test pass" 포함
- **Evaluator**: User-Facing Deliverable 30% 가중치 적용 (real-user E2E mandate)

### Lesson 2 — Production Deploy Verification Mandate ⭐
**증상**:
- 9 sprint 동안 모든 변경 dev/laptop-sync에 push만, production deploy ❌
- main branch 자체 없음, default branch가 9-sprint 이전 commit
- 사용자가 "이전과 똑같다" verbatim 알려준 후에야 발견

**Root cause**:
- "dev branch push = production 자동 반영" 잘못된 가정
- CLAUDE.md verbatim "프로덕션 배포 전에 로컬 빌드로 타입 체크·빌드 성공·핵심 스모크 테스트를 확인한다" 명시 mandate 9 sprint 동안 우회

**Mandate**:
- **Planner**: plan에 "production deploy target (branch / server / URL)" 명시
- **Generator**: 매 sprint commit 후 "production deploy state" verify (어느 branch가 어디 deploy되는지)
- **Evaluator**: 채점 시 "production-like environment에서 동작 가능 여부" verify

### Lesson 3 — Wrong Target Detection Mandate ⭐
**증상**:
- 7 sprint 동안 Topic-centric ML accuracy (P/R 0.7) 추구가 wrong target인지 검증 안 함
- 외부 동료 paradigm shift 첫 자문 받기 전까지 "더 좋은 algorithm = 더 좋은 product" mental model 유지

**Root cause**:
- Pattern 6 #18 일관 정직 disclosure가 self-justifying되며 "FAIL도 정직이니 괜찮다" 패턴
- "metric 자체가 옳은가?" 메타 question 부재

**Mandate**:
- **Planner**: plan 작성 시 "이 metric이 사용자 가치와 alignment인가?" 검증 step 필수
- **Plan Evaluator**: "Wrong Target Detection" 항목 평가 — 같은 metric으로 3 sprint 정체 시 metric 자체 재검토 mandate
- **Evaluator**: BORDERLINE 90+ 영역에서 같은 패턴 3회 반복 시 "wrong target 가능성 disclosure" mandate

### Lesson 9 — Architecture Maturation vs User Value Delivery 분리 ⭐
**증상**:
- Engineering culture maturation (Pattern 6 #18 정점) ⭐⭐⭐⭐⭐
- User value delivery (= 0) ⭐
- 두 측정 단위가 misaligned된 채로 9 sprint 진행

**Root cause**:
- "engineering excellence = product excellence" 잘못된 등치
- architecture only sprint 허용

**Mandate**:
- **Planner**: 모든 sprint에 "user-facing deliverable" 1개 이상 mandate (architecture only sprint ❌)
- **Generator**: Done 기준에 "사용자가 직접 볼 수 있는 변화" 명시 mandate
- **Evaluator**: User-Facing Deliverable 가중치 30% (가장 큰 가중치)

### Lesson 11 — External Expert Consultation Timing ⭐
**증상**:
- 7-sprint 동안 외부 동료 자문 안 받음 (S22-A·B·C·D·E·F)
- S22-F 마감 후에야 첫 자문 → paradigm shift 도달
- 만약 S21-A 또는 S22-B 시점에 자문 받았다면 5-6 sprint marathon 회피 가능

**Root cause**:
- "내부 팀이 더 잘 안다" 잘못된 가정
- 정체 신호 (P/R +0% × 5 sprint)에도 외부 자문 mandate ❌

**Mandate**:
- **All agents**: 3-4 sprint 정체 (점수 ±5p, metric 변화 marginal) 발생 시 외부 전문가 자문 mandate
- **Direct-build SKILL.md**: Phase 1·2 모두에 "정체 escalation path" 명시

---

## 2. 7 Supporting Lessons

### Lesson 4 — Single-Rater Gold Trap
**증상**: 26 fixture × 1-rater RA gold annotation = single-rater bias
**Root cause**: Inter-Annotator Agreement 측정 안 함
**Mandate**: gold/benchmark 데이터 사용 시 IAA 측정 또는 single-rater limitation 명시

### Lesson 5 — Oracle Metric Layer Blind Spot
**증상**: M22D.1 +557% Oracle Recall이 Layer 2 (branch_evidence) only, Layer 3 (final_candidate) 미verify
**Root cause**: 7 sprint 동안 wrong layer 측정
**Mandate**: 모든 metric에 "어느 layer를 측정하는가?" 명시 + counterfactual A/B/C 측정

### Lesson 6 — High-Capacity Ranker Trap
**증상**: LambdaMART (26 query group + single-rater + overlapping taxonomy) → regression -0.039 + sanity 5/5 → 2/5
**Root cause**: small data + ambiguous taxonomy에서 high-capacity ML 시도
**Mandate**: 26 query group 이하 + IAA 미측정 + taxonomy ambiguity > 50% 환경에서 GBDT/LambdaMART/neural reranker 시도 ❌, conservative gate 우선

### Lesson 7 — Atlas/Dashboard Disconnection Risk
**증상**: Sprint 19 atlas-v2 paradigm shift가 main dashboard (BriefingDashboard)와 단절
**Root cause**: 새 paradigm을 별도 page로 mount, main user entry point 통합 안 함
**Mandate**: paradigm shift sprint에서 "main user entry point 통합 검증" mandate

### Lesson 8 — Pattern 6 Rationalization Risk
**증상**: 정직 disclosure가 maturate되면서 "FAIL도 정직이니 괜찮다" self-justifying pattern 형성
**Root cause**: 정직 disclosure가 audit이 아닌 self-protection으로 변질
**Mandate**: 정직 disclosure는 audit only, action mandate 필수 (단순 disclosure로 sprint 계속 ❌)

### Lesson 10 — Conservative Gate vs Score-Based Ranking Choice
**증상**: ML score-based ranking → overclaim risk (regulatory/safety domain에서 위험)
**Root cause**: domain의 본질 (overclaim 회피) vs ML benchmark optimization 충돌 인지 부족
**Mandate**: regulatory/safety/medical/legal domain에서는 conservative gate paradigm 우선 검토

### Lesson 12 — Sample Size & Diversity Mandate
**증상**: 26 fixture는 systematic하지만 hypothetical persona, real-user diversity ❌
**Root cause**: benchmark optimization mode에서 real-user sample 도외시
**Mandate**: fixture/test data는 real-user sample 최소 1개 포함 mandate

---

## 3. 새 5-Criteria Framework (4 → 5 expansion)

### Plan Evaluator (이전 4 → 신규 5)

| 기준 | 이전 | 신규 | 변화 |
|------|------|------|------|
| 창의성 | 40% | **25%** | -15% (유일 우선순위 ❌) |
| 실현가능성 | 30% | **20%** | -10% |
| **User Journey Alignment (NEW)** | — | **30%** | NEW — 가장 큰 가중치 |
| UX 개선도 | 20% | **15%** | -5% |
| 기술적 완성도 | 10% | **10%** | 유지 |
| **합계** | 100% | **100%** | — |

→ 핵심 변화: **창의성 단독 우선 → User Journey Alignment 30%로 사용자 가치 우선**

### Code Evaluator (이전 4 → 신규 5)

| 기준 | 이전 | 신규 | 변화 |
|------|------|------|------|
| 기능성 | 40% | **25%** | -15% |
| 완성도 | 25% | **15%** | -10% |
| **User-Facing Deliverable (NEW)** | — | **30%** | NEW — 가장 큰 가중치 |
| 디자인 품질 | 20% | **15%** | -5% |
| 독창성 | 15% | **15%** | 유지 |
| **합계** | 100% | **100%** | — |

→ 핵심 변화: **기능성 단독 우선 → User-Facing Deliverable 30%로 real-user value 우선**

---

## 4. Wrong Target Detection Protocol (3-Sprint Stagnation Rule)

```text
Trigger: 동일 metric에서 3 연속 sprint 점수 ±5p 정체

Step 1: Pattern 검증
  - "metric 자체가 사용자 가치와 alignment인가?"
  - "이 metric이 fixture-side / model-side에서만 측정되는가?"
  - "real-user value와 misaligned 가능성?"

Step 2: 정체 시 외부 자문 mandate
  - 3-sprint 정체 + Pattern 6 disclosure만 반복 시 외부 전문가 자문 escalation
  - "내부 팀이 못 본 paradigm shift 있는가?"

Step 3: Paradigm Shift 가능성 검토
  - high-capacity ranker → conservative gate
  - score-based → workflow-based
  - hypothetical fixture → real-user E2E
  - global state → jurisdiction-scoped state

Step 4: Pattern 6 #19 mandate
  - "이전 marathon이 wrong target이었다"는 정직 disclosure 가능
  - rationalization 회피 (단순 "diagnostic foundation"이라 framing ❌)
```

---

## 5. Engineering Culture Pattern 6 Evolution

### #15 (Sprint 21-A)
"FAIL 회피 ❌, 정직 disclosure"

### #16 (Sprint 21-B)
"정직 disclosure 정점 + audit trail 영구 inscribe"

### #17 (Sprint 22-A·B prep / 본격)
"자기 한계 정직 인정 + 회차 누적"

### #18 (Sprint 22-C·D·E·F)
"외부 동료 paradigm shift 100% 수용 + 자기 진단 결함 정직 inscribe"

### #19 (Sprint 22-G, **현재**)
**"이전 marathon이 wrong target이었다는 사실의 정직 인정"**
- rationalization ❌
- self-justifying ❌
- 7-sprint marathon이 wrong target이었음 정직 disclosure
- 그 wrong target이 paradigm shift 발판이었다는 retrospective rationalization도 일부 self-serving 인정
- 진정한 honest answer: **"더 일찍 paradigm shift 도달 가능했다"**

→ Pattern 6 #19는 **"마라톤 자체의 정당화"**를 회피하는 단계.

---

## 6. Direct-Build Skill 강화 포인트 (5 핵심)

### 6.1 Phase 0 — User Journey 입력 mandate
**user_requirements.md 형식 강화**:
```markdown
## User Journey (NEW MANDATE)
- 대표 사용자: [이름/이메일/페르소나]
- 사용자 입력: [예: "eutropin 제품 등록"]
- 사용자 기대: [예: "내 제품 관련 규제 top-5 보기"]
- End-to-End scenario: [login → input → expected output 단계별]
- Production deploy target: [branch / server / URL]
- Main user entry point: [어떤 page/component가 첫 화면]
```

### 6.2 Phase 1 — Plan Evaluator 5 criteria 적용
- User Journey Alignment 30% 가중치 적용
- Wrong target detection question
- Single-rater gold + high-capacity ML warning

### 6.3 Phase 2 — Generator + Evaluator 강화
- Generator Done 기준에 "production deploy verified" 포함
- Generator Done 기준에 "main user entry point 통합 검증" 포함
- Evaluator User-Facing Deliverable 30% 가중치 적용
- Evaluator real-user E2E test mandate

### 6.4 Stagnation Escalation Protocol
- 3-sprint 점수 정체 시 외부 자문 mandate
- Pattern 6 rationalization 감지 시 wrong target detection

### 6.5 Architecture-Only Sprint 금지
- 모든 sprint에 user-facing deliverable 1개 이상 mandate
- "paradigm shift sprint"라도 main user entry point 통합 검증 mandate

---

## 7. Lesson Application Priority

| Lesson | Priority | Inscribe Target |
|--------|---------|----------------|
| #1 User Journey End-to-End | ⭐⭐⭐ | All 5 files |
| #2 Production Deploy | ⭐⭐⭐ | SKILL.md, planner, generator, evaluator |
| #3 Wrong Target Detection | ⭐⭐⭐ | SKILL.md, plan-evaluator, evaluator |
| #4 Single-Rater Gold Trap | ⭐⭐ | plan-evaluator |
| #5 Oracle Metric Layer | ⭐⭐ | planner, evaluator |
| #6 High-Capacity Ranker | ⭐⭐ | plan-evaluator |
| #7 Atlas/Dashboard Disconnection | ⭐⭐ | generator, evaluator |
| #8 Pattern 6 Rationalization | ⭐⭐ | evaluator |
| #9 Architecture vs User Value | ⭐⭐⭐ | All 5 files |
| #10 Conservative Gate Choice | ⭐⭐ | planner, plan-evaluator |
| #11 External Expert Timing | ⭐⭐⭐ | SKILL.md (Stagnation Protocol) |
| #12 Sample Size & Diversity | ⭐⭐ | plan-evaluator |

---

## 8. 결론 (Pattern 6 #19 정직)

이 lessons는 **9-sprint marathon이 wrong target이었다는 사실의 정직 인정**으로부터 도출됐습니다. 이전 작업이 wasted였다고 가짜 위안 ❌, retrospective rationalization ❌. 진정한 engineering honesty는:

> "더 일찍 user journey end-to-end 검증을 mandate로 두었다면 paradigm shift 더 일찍 도달했을 것이다."

이 lessons를 direct-build skill + 4 agents (planner / plan-evaluator / generator / evaluator)에 inscribe하여, **미래 sprint에서 같은 wrong target 함정 repeat ❌**.
