---
name: ai-research-commentary-orchestrator
description: >
  AI Research Commentary(AI 연구 주석) 형식으로 성경 본문을 학술적으로 분석하는
  6인 에이전트 팀 오케스트레이터. 구조분석가·정경신학연구가·학자해석연구가·원어연구가·
  배경연구가·편찬자가 협업하여 개요·구조·정경 위치·핵심 이슈·학자 해석·핵심 단어 연구·
  배경 연구·적용 개요(10개 섹션)를 담은 완전한 연구 주석을 생성하고, .md + HTML TTS 뷰어
  두 파일을 저장한다. 트리거: AI 연구 주석, AI research commentary, 연구 주석, 학술 주석,
  렉섬 주석, lexham commentary(별칭),
  성경 주석 분석, 주석 형식 분석, 본문 연구 주석, 강해 주석, 원어 주석, 학자 해석,
  성경 본문 분석, "주석 형식으로", "렉섬 형식으로", "학술적으로 분석",
  성경 구절 + 주석/분석/연구 키워드 조합. 사용자가 성경 본문과 함께 주석적·학술적
  분석을 요청하면 반드시 이 스킬을 사용한다.
---

# AI Research Commentary 오케스트레이터

6인 에이전트 팀이 협업하여 성경 본문에 대한 AI Research Commentary 형식의
완전한 학술 연구 주석(10개 섹션)과 HTML TTS 뷰어를 생성하는 통합 스킬.

## 아키텍처: 파이프라인 → 팬아웃/팬인

```
[arc-structure-analyst]  §2 개요 · §3 구조 · §4 책 내 위치  + 후보 도출(이슈/단어/배경)
        ↓
팬아웃 (4명 병렬)
  ├─ [arc-canon-theologian]      §5 정경 내 위치
  ├─ [arc-scholar-commentator]   §6 이슈 · §7 학자 해석
  ├─ [arc-wordstudy-researcher]  §8 핵심 단어 연구
  └─ [arc-background-researcher] §9 배경 연구
        ↓ 팬인
[arc-compiler]  §1 헤더 · §10 적용 · 조립 + 교차검증 + .md/.html 발행
        ↓
ARC_[책]_[장절]_[YYYYMMDD].md + .html
```

## 실행 모드: 에이전트 팀

팬아웃/팬인 패턴이므로 에이전트 팀으로 구성한다. 연구가들이 SendMessage로 §6 이슈
목록·§8 단어·§9 주제를 실시간 조율하여 섹션 간 정합성을 확보한다. 모든 에이전트는
`model: "opus"`로 호출한다.

> 이 팀은 설교 준비 팀과 **별개**다 (`arc-` 접두사). 산출물 목적이 다르다: 설교문 ≠ 학술 연구 주석.

## 경로 해석 (플러그인)

번들 참조 파일은 `${CLAUDE_PLUGIN_ROOT}/skills/ai-research-commentary-orchestrator/{references,assets}/`에 있다.
에이전트 정의는 이 경로를 가리키지만 **Read 도구는 환경변수를 확장하지 않는다.** 따라서 오케스트레이터는
에이전트를 디스패치하기 전에 `Bash`로 `echo $CLAUDE_PLUGIN_ROOT`를 실행해 실제 경로를 확인하고,
에이전트 프롬프트에는 `${CLAUDE_PLUGIN_ROOT}`가 아닌 **해석된 절대경로**를 넣어 전달한다.
(`$CLAUDE_PLUGIN_ROOT`가 비어 있으면 프로젝트 로컬 `.claude/skills/ai-research-commentary-orchestrator/`로 폴백.)

## 에이전트 구성

| 팀원 | 타입 | 담당 섹션 | 출력 |
|------|------|----------|------|
| arc-structure-analyst | 커스텀 | §2,3,4 + 후보 | `_workspace/arc/01_structure-analyst_report.md` |
| arc-canon-theologian | 커스텀 | §5 | `_workspace/arc/02_canon-theologian_report.md` |
| arc-scholar-commentator | 커스텀 | §6,7 | `_workspace/arc/03_scholar-commentator_report.md` |
| arc-wordstudy-researcher | 커스텀 | §8 | `_workspace/arc/04_wordstudy-researcher_report.md` |
| arc-background-researcher | 커스텀 | §9 | `_workspace/arc/05_background-researcher_report.md` |
| arc-compiler | 커스텀 | §1,10 + 조립/검증/발행 | 최종 `.md` + `.html` |

## 실행 전 준비

1. **본문 확인**: 구절 범위를 정확히 확인 (예: 디모데후서 1:1-14)
2. **모드 선택**:
   - **전체 주석** (기본): 10개 섹션 전부 → 6인 팀 전체 가동
   - **핵심 이슈만**: §7~§9 집중 → structure-analyst + scholar/wordstudy/background + compiler
   - **특정 섹션만**: 해당 섹션 담당 에이전트만 호출 (단일이면 서브 에이전트로 충분)
3. **워크스페이스 생성**: `_workspace/arc/` 디렉토리 생성

## 팀 구성 및 태스크 할당

```python
TeamCreate(
  team_name="ai-research-commentary-team",
  members=["arc-structure-analyst", "arc-canon-theologian", "arc-scholar-commentator",
           "arc-wordstudy-researcher", "arc-background-researcher", "arc-compiler"]
)

TaskCreate([
  {id: "T1", title: "구조 분석 + 후보 도출", assignee: "arc-structure-analyst",   dependencies: []},
  {id: "T2", title: "정경 내 위치",          assignee: "arc-canon-theologian",   dependencies: ["T1"]},
  {id: "T3", title: "이슈 + 학자 해석",       assignee: "arc-scholar-commentator", dependencies: ["T1"]},
  {id: "T4", title: "핵심 단어 연구",         assignee: "arc-wordstudy-researcher", dependencies: ["T1"]},
  {id: "T5", title: "배경 연구",              assignee: "arc-background-researcher", dependencies: ["T1"]},
  {id: "T6", title: "조립 + 교차검증 + 발행", assignee: "arc-compiler",            dependencies: ["T2","T3","T4","T5"]}
])
```

## 단계별 실행

### Phase A: 구조 분석 (T1)
리더가 structure-analyst에게 본문 범위·모드를 전달한다. 산출물 `01_…report.md`에
§2~4 + 후보(이슈/단어/배경/정경 단서)가 포함되어야 한다.
**완료 트리거:** T1 완료 → 리더가 T2,T3,T4,T5 **동시** 시작.

### Phase B: 병렬 연구 (T2+T3+T4+T5 동시)
리더가 4명에게 동시 메시지 전송 — `01_…report.md` 경로 + 각자 후보 목록 전달.
연구가들은 SendMessage로 §6 이슈/§8 단어/§9 주제를 서로 맞춘다(정합성 사전 확보).
**완료 트리거:** 4명 모두 완료 → 리더가 T6 시작.

### Phase C: 조립·검증·발행 (T6)
리더가 compiler에게 5개 보고서 경로를 전달한다. compiler는 §1·§10을 작성하고,
`${CLAUDE_PLUGIN_ROOT}/skills/ai-research-commentary-orchestrator/assets/viewer-template.html`로 HTML을 채우며, 교차 검증 후 **프로젝트 내부**
`output/research-commentary/`에 `.md` + `.html`을 발행한다 (서브 에이전트 샌드박스).

**발행 후 (리더):** 샌드박스가 없는 리더가 두 파일을 외부 보관 폴더
`~/Documents/Claude/Projects/Research Commentary/`로 복사한다(폴더 없으면 생성). 이는
선택 단계이며, 사용자가 외부 보관을 원치 않으면 프로젝트 내부 경로만 보고한다.

## 데이터 전달 프로토콜

| 파일 | 생성자 | 소비자 |
|------|-------|-------|
| `_workspace/arc/01_structure-analyst_report.md` | structure-analyst | 4명 fan-out + compiler |
| `_workspace/arc/02_canon-theologian_report.md` | canon-theologian | compiler |
| `_workspace/arc/03_scholar-commentator_report.md` | scholar-commentator | compiler |
| `_workspace/arc/04_wordstudy-researcher_report.md` | wordstudy-researcher | compiler |
| `_workspace/arc/05_background-researcher_report.md` | background-researcher | compiler |
| `output/research-commentary/*.md` + `*.html` | compiler (프로젝트 내부) | 리더 → 외부 복사 → 사용자 |

데이터 전달은 **태스크 기반(조율) + 파일 기반(산출물) + 메시지 기반(정합성 조율)** 조합을 사용한다.

## 에러 핸들링

| 시나리오 | 처리 방식 |
|---------|---------|
| 연구가 1명 무응답 | 5분 대기 후 재요청, 재실패 시 해당 섹션 "(미완성)" 표시 후 진행 |
| 연구가 과반 실패 | 사용자에게 알리고 진행 여부 확인 |
| 학자/자료 날조 의심 | compiler가 검증 메모로 표시 (삭제하지 않음) |
| 두 연구 충돌 | compiler가 출처 병기하여 두 입장 모두 보존 |
| §6↔§7/§8/§9 불일치 | compiler가 해당 연구가에 1회 보완 요청 후 메모 남기고 발행 |

## 팀 정리

1. (리더) compiler가 발행한 프로젝트 내부 `.md`/`.html`을 외부 보관 폴더로 복사 (선택)
2. 최종 경로(프로젝트 내부 + 외부) + 교차 검증 요약을 사용자에게 보고
3. `_workspace/arc/` 보존 (감사 추적·재편집용)
4. 팀 해체

## 테스트 시나리오

### 정상 흐름
- 입력: "디모데후서 1:1-14 AI 연구 주석 형식으로 분석해줘"
- 처리: Phase A(구조+후보) → Phase B(4인 병렬 연구) → Phase C(조립+검증+발행)
- 기대 출력: `ARC_2Timothy_1-1-14_[date].md` + `.html` (10개 섹션, TTS 뷰어 동작)
- 검증: §6 이슈가 §7에서 실제 다뤄졌는지, §8 원어 표기가 원문+음역+번역을 갖췄는지

### 에러 흐름
- 시나리오: wordstudy-researcher 무응답
- 처리: 5분 대기 → 재요청 → 재실패 시 §8 "(단어 연구 미완성)" 표시
- 기대: 나머지 9개 섹션으로 발행, compiler 검증 메모에 "§8 미완성" 명시, 사용자에게 부분 완료 알림
