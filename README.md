# AI Research Commentary

성경 본문을 **학술 연구 주석(research commentary)** 형식으로 분석하는 Claude Code 플러그인.
6인 전문 에이전트 팀이 협업하여 10개 섹션의 완전한 연구 주석과 한국어 TTS HTML 뷰어를 생성한다.

> 섹션 구조는 Douglas Mangum의 *Lexham Research Commentary*(Lexham Press) 형식을 **모델로** 한
> 독립 브랜드다. 본 산출물은 AI 에이전트 팀이 생성한다.

---

## 무엇을 만드나

입력: 성경 본문 구절 (예: `창세기 12:1-9`, `디모데후서 1:1-14`)
출력: 동일 기본명의 두 파일을 `output/research-commentary/` 에 발행

- `ARC_<책>_<장절>_<YYYYMMDD>.md` — 10개 섹션 학술 주석 + 교차 검증 요약
- `ARC_<책>_<장절>_<YYYYMMDD>.html` — 섹션별 TTS 뷰어 (성우 **지안·유나·민수** 선택, 속도 1.0/1.25/1.5×)

10개 섹션: ①헤더 ②개요 ③구조 ④책 내 위치 ⑤정경 내 위치 ⑥핵심 이슈 ⑦학자 해석 ⑧핵심 단어 연구(원어) ⑨배경 연구 ⑩적용 개요.

---

## 아키텍처 — 파이프라인 → 팬아웃/팬인

```
[arc-structure-analyst]  §2·§3·§4 + 후보 도출(이슈/단어/배경/정경 단서)
        ↓
팬아웃 (4명 병렬)
  ├─ [arc-canon-theologian]      §5 정경 내 위치
  ├─ [arc-scholar-commentator]   §6 이슈 · §7 학자 해석
  ├─ [arc-wordstudy-researcher]  §8 핵심 단어 연구
  └─ [arc-background-researcher] §9 배경 연구
        ↓ 팬인
[arc-compiler]  §1·§10 + 조립 + 섹션 간 교차 검증 + .md/.html 발행
```

구성: 스킬 1개(`ai-research-commentary-orchestrator`) + 에이전트 6개(`arc-*`) + 참조 3종 + HTML 뷰어 템플릿(`assets/`).

---

## 설치

```bash
# 1) 마켓플레이스 등록 (이 디렉터리 또는 배포 git URL)
/plugin marketplace add /path/to/ai-research-commentary
#   또는  /plugin marketplace add <your-org>/ai-research-commentary   (GitHub)

# 2) 플러그인 설치
/plugin install ai-research-commentary@ai-research-commentary-marketplace
```

설치 후 Claude Code를 재시작하면 스킬과 6개 에이전트가 로드된다.

---

## 사용

다음과 같이 본문과 함께 주석/분석을 요청하면 스킬이 트리거된다:

- "창세기 12:1-9 AI 연구 주석으로 분석해줘"
- "디모데후서 1장 학술 주석 형식으로 작성해줘"
- "로마서 8:28-39 연구 주석 만들어줘"

오케스트레이터가 팀을 구성(또는 서브 에이전트로 폴백)하여 단계별로 진행한 뒤 두 파일을 발행한다.

### 모드
- **전체 주석**(기본): 10개 섹션 전부
- **핵심 이슈만**: §7~§9 집중
- **특정 섹션만**: 해당 섹션 담당 에이전트만 호출

---

## 동작 요건

- **에이전트 팀(권장):** `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 설정 시 `TeamCreate`/`SendMessage`로
  팀원이 §6 이슈·§8 단어·§9 주제를 실시간 조율하여 정합성이 높아진다.
- **서브 에이전트 폴백:** Agent Teams가 비활성이면 오케스트레이터가 `Agent` 도구로 순차/병렬 디스패치한다
  (조율은 오케스트레이터 + 편찬자의 교차 검증이 담당). 두 모드 모두 동일한 산출물을 낸다.
- 산출물은 **프로젝트 내부** `output/research-commentary/`에 저장된다(서브 에이전트 샌드박스 대응).
  외부 보관 폴더 복사가 필요하면 오케스트레이터(리더)가 발행 후 수행한다.

## TTS 뷰어 성우

`.html`을 브라우저에서 열면 상단 바에서 성우(지안·유나·민수, 한국어 고품질)와 속도를 선택할 수 있다.
기기에 설치된 성우만 활성화되며(미설치는 비활성·취소선), 기본값은 지안→유나→민수 순 첫 가용 성우다.
macOS: *시스템 설정 → 손쉬운 사용 → 음성 콘텐츠*에서 고품질 한국어 음성을 추가할 수 있다.

---

## 품질 원칙

- 학술적 정확성 + 보수/비평 균형 서술, 핵심 원어는 원문 표기(헬라어/히브리어) 포함
- **날조 금지**: 실재하는 학자·주석 시리즈만 인용, 불확실한 부분은 명시
- 편찬자가 §6↔§7↔§8↔§9 일관성을 교차 검증하고 문제는 `⚠️ 검증 메모`로 병기(삭제하지 않음)

---

## 배포 전 체크리스트

- [ ] `.claude-plugin/plugin.json` 및 `marketplace.json`의 `author` / `homepage` / `repository` 를 실제 값으로 변경
- [ ] git 저장소로 초기화 후 원격(GitHub 등)에 push
- [ ] (선택) `version` 갱신, `CHANGELOG` 추가

## 크레딧 / 라이선스

- 섹션 구조 모델: Douglas Mangum, *Lexham Research Commentary*, Lexham Press
- 본 플러그인은 [bkit/harness](https://github.com/revfactory/harness) 메타 스킬로 구성됨
- License: Apache-2.0 (see `LICENSE`)
