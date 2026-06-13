# 편찬 + HTML TTS 뷰어 생성 가이드 (arc-compiler 전용)

compiler가 팬인 단계에서 5개 보고서를 조립하고 최종 `.md` + `.html`을 생성하는 절차다.

## 1. 마크다운 조립

`_workspace/arc/`의 5개 보고서를 Read로 수집하여 다음 순서로 하나의 `.md`로 조립한다:

1. 섹션 1 헤더 (compiler 직접 작성 — `${CLAUDE_PLUGIN_ROOT}/skills/ai-research-commentary-orchestrator/references/format-spec.md` §1 형식)
2. 섹션 2~4 ← `01_structure-analyst_report.md`
3. 섹션 5 ← `02_canon-theologian_report.md`
4. 섹션 6~7 ← `03_scholar-commentator_report.md`
5. 섹션 8 ← `04_wordstudy-researcher_report.md`
6. 섹션 9 ← `05_background-researcher_report.md`
7. 섹션 10 적용 개요 (compiler 직접 작성 — `${CLAUDE_PLUGIN_ROOT}/skills/ai-research-commentary-orchestrator/references/format-spec.md` §10)

## 2. 교차 검증 (cross-section QA)

조립 중 다음을 점검하고, 문제는 해당 섹션 끝에 `> ⚠️ [검증 메모]`로 남긴다 (삭제하지 않음):

```
[ ] §6 이슈 목록이 §7에서 실제 다룬 이슈와 일치하는가
[ ] §6 핵심 단어 후보가 §8 연구 단어와 일치하는가
[ ] §6 배경 주제가 §9 연구 주제와 일치하는가
[ ] §7 인용 학자/주석 시리즈가 실재하는 것인가 (날조 의심 시 메모)
[ ] §8 원어 표기가 원문 글자 + 음역 + 번역 형식을 지키는가
[ ] §5 정경 연결이 구체적 구절 근거를 갖는가
```

상충 데이터는 출처를 병기하여 두 입장 모두 보존한다.

## 3. 파일 저장 규칙

- 파일명: `ARC_[성경책]_[장절]_[YYYYMMDD].md` / `.html`
  (예: `ARC_2Timothy_1-1-14_20260613.md`)
- **저장 경로(필수): 프로젝트 내부** `output/research-commentary/` (폴더가 없으면 생성한다)
  - compiler는 서브 에이전트로 실행될 때 **프로젝트 디렉토리 밖에 쓰지 못한다**(샌드박스).
    따라서 최종 산출물은 반드시 프로젝트 내부 경로에 저장한다.
  - 외부 보관 폴더(`~/Documents/Claude/Projects/Research Commentary/`)로의 복사는
    샌드박스가 없는 **오케스트레이터(리더)가 발행 후** 수행한다 (SKILL.md Phase C 참조).
- `.md`와 `.html`은 **동일 기본명, 확장자만 다르게** 저장한다.
- **자기 검증**: 두 파일을 쓴 직후 실제로 존재하는지(크기 > 0) 확인하고, 실패 시
  "완료"로 보고하지 말고 에러를 명시한다.

## 4. HTML TTS 뷰어 생성

`${CLAUDE_PLUGIN_ROOT}/skills/ai-research-commentary-orchestrator/assets/viewer-template.html`을 Read로 불러와 아래 플레이스홀더를 치환한 뒤 `.html`로 저장한다.
**템플릿의 CSS·JS·섹션 카드 구조(sec-2~sec-10, data-section-index)는 절대 수정하지 않는다** —
TTS 동작이 이 구조에 의존한다. 치환 대상은 콘텐츠 플레이스홀더뿐이다.

> **성우 선택(내장):** 상단 바에 지안·유나·민수(고품질 한국어) 3종 선택 버튼이 내장돼 있다.
> 기본값은 지안→유나→민수 순 첫 가용 성우이며, 기기에 미설치된 성우 버튼은 자동 비활성화(취소선)된다.
> 이 로직은 템플릿 JS(`VOICE_DEFS`/`resolveVoice`/`applyVoice`)에 포함되므로 건드리지 않는다.

| 플레이스홀더 | 치환 내용 |
|-------------|----------|
| `{{TITLE}}` | 본문 제목 |
| `{{REF}}` | 성경 구절 참조 |
| `{{DATE}}` | 생성일 (YYYY-MM-DD) |
| `{{SEC2_CONTENT}}` | §2 개요 HTML (`<p>…</p>`) |
| `{{SEC3_CONTENT}}` | §3 구조 (`<pre>…</pre>`) |
| `{{SEC4_CONTENT}}` | §4 책 내 위치 |
| `{{SEC5_CONTENT}}` | §5 정경 내 위치 |
| `{{SEC6_CONTENT}}` | §6 이슈 목록 (`<ul><li>…`) |
| `{{SEC7_CONTENT}}` | §7 학자 해석 (`.scholar-block` 사용) |
| `{{SEC8_CONTENT}}` | §8 단어 연구 (`.keyword-block` 사용) |
| `{{SEC9_CONTENT}}` | §9 배경 연구 |
| `{{SEC10_CONTENT}}` | §10 적용 개요 |

### 학자 인용 블록 (§7 HTML)
```html
<div class="scholar-block">
  <span class="scholar-name">[학자명 (연도)]</span>
  [해석 요약 텍스트]
  <span class="scholar-source">▸ [주석 시리즈명]</span>
</div>
```

### 원어 단어 블록 (§8 HTML)
```html
<div class="keyword-block">
  <span class="orig">[원어]</span>
  <span class="translit"> ([음역])</span> — "[번역어]"
  <p style="margin-top:10px">[설명]</p>
</div>
```

## 5. 저장 완료 출력 메시지

```
✅ 저장 완료 (프로젝트 내부):
  📄 [파일명].md    — 학술 주석 마크다운
  🌐 [파일명].html  — TTS 뷰어 (지안·유나·민수 성우 선택, 1.0×/1.25×/1.5×)
  📂 output/research-commentary/

💡 HTML 파일을 브라우저에서 열면 섹션별 TTS 읽기가 가능합니다.
   (상단 바: 성우 선택[지안·유나·민수] → 속도 선택 → 섹션별 ▶ 버튼 또는 '전체 읽기')
   외부 보관 폴더로의 복사는 리더가 수행합니다.
```
