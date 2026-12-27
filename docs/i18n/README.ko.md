# 영어 글쓰기 AI 투 줄이기 (`lower-english-ai-rate`)

> 🌐 **언어 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | **한국어**

영어 아티클, 에세이, 영상 스크립트, 이메일, 뉴스레터 등의 초안에서 기계적이거나 천편일률적으로 느껴지는 **‘AI 투(AI-like tone)’를 진단하고 자연스러운 문장으로 교정하는 Codex Skill**입니다. 원문의 의도, 사실관계, 인용문, 전문 용어, 상황에 맞는 문체(레지스터)는 철저히 보존하면서 공허한 상투어, 템플릿화된 문장 구조, 과도하게 정형화된 서식, 글쓴이의 관점 부재 문제를 해결합니다.

> [!NOTE]
> ‘AI율 낮추기(`lower-english-ai-rate`)’라는 이름은 용도를 직관적으로 알아보기 쉽게 붙인 약칭입니다. **이 Skill은 AI 생성 확률(%)을 계산하거나 임의로 지어내지 않으며, AI 탐지기(Detector) 점수 하락이나 통과를 보장하지 않습니다.**

---

## 핵심 특징

- **상황에 맞춘 3가지 작업 모드**:
  - **진단 전용 모드 (Diagnosis Only)**: 본문을 직접 고쳐 쓰지 않고, 원문의 구체적인 문장을 인용해 AI처럼 느껴지는 원인을 근거 중심으로 분석합니다.
  - **리라이트 및 교정 모드 (Rewrite & Revise)**: 수리 우선순위에 따라 군더더기와 기계적인 패턴을 걷어내고 독자층과 매체에 어울리는 자연스러운 영어 문장으로 다듬습니다.
  - **원문 고정·수정 제안 모드 (Locked-Wording Suggestions)**: 확정된 대본이나 인용문처럼 원문 문구를 직접 바꿀 수 없는 경우, 원문을 그대로 유지한 채 구체적인 수정 제안만 별도로 정리해 드립니다.
- **7계층(Seven-Layer) 진단 및 교정 프레임워크**: 단순한 ‘금지어 단어장’ 수준을 넘어, 실전 가이드 [*How to Stop Writing Like an AI: A Practical Guide*](../../references/article-en-dsv-v2.md)를 바탕으로 30초 만에 정리할 수 있는 표면적 흔적부터 가장 핵심적인 ‘내용의 구체성’과 ‘저자의 목소리’까지 7단계 우선순위에 따라 체계적으로 접근합니다.
- **엄격한 사실 보존 및 품질 가드레일**:
  - **할루시네이션(사실 날조) 제로**: 입력에 없는 사실, 통계, 고유명사, 가짜 일화를 절대 임의로 만들어내지 않습니다. 뒷받침할 근거가 부족한 부분은 `[NEEDS: ...]`로 명확히 표시합니다.
  - **전문 용어 및 필수 격식 보존**: 학술·실무 전문 용어(예: 통계학의 *robust statistics*, 보안 분야의 *attack surface landscape* 등), 인용 출처, 기능적으로 필요한 목록 및 격식 있는 어조를 훼손하지 않습니다.
  - **억지 ‘인간 흉내’ 지양**: 사람처럼 보이려고 일부러 오타를 넣거나, 허위 경험담을 꾸며내거나, 짧은 문장과 긴 문장을 기계적으로 번갈아 배치하는 꼼수를 쓰지 않습니다.

---

## 7계층 교정 프레임워크 (수리 우선순위 기준)

많은 작성자가 개별 단어를 바꾸는 데(L1)만 시간을 쏟지만, 문장 골격과 공허한 주장이 그대로라면 AI 특유의 느낌은 사라지지 않습니다. 이 Skill은 투입 대비 효과가 가장 큰 순서대로 교정을 진행합니다.

| 우선순위 | 계층 (Layer) | 핵심 문제 | 수리 비용 | Skill의 처리 방식 |
| :---: | :--- | :--- | :---: | :--- |
| **1순위** | **L7 잔여 흔적 (Residue)** | 최종 원고에 남아선 안 될 챗봇 응답 흔적 | 최저 | 대화형 인사말, 프롬프트 잔재 등 불필요한 생성 흔적을 가장 먼저 제거합니다. |
| **2순위** | **L6 과도한 서식 (Formatting)** | 시각적으로 지나치게 구조화된 레이아웃 | 낮음 | 남용된 소제목, 기계적인 글머리 기호, 불필요한 구분선을 덜어내고 꼭 필요한 목록만 남깁니다. |
| **3순위** | **L1 어휘 (Vocabulary)** | 기계 지문이 묻어나는 단골 AI 어휘 | 낮음 | Tier 1 상투어(`delve into`, `utilize`, `tapestry`, `testament` 등), 한 문단에 몰려 있는 Tier 2 단어(`robust`, `seamless`, `pivotal` 등), 정보량 없는 Tier 3 군더더기(`It's worth noting that…` 등)를 유의어 사전식 치환이 아닌 담백한 일상 표현으로 바꿉니다(전문 용어는 유지). |
| **4순위** | **L2 통사·구문 (Syntax)** | 템플릿에서 찍어낸 듯한 문장 구조 | 중간 | 부정 대구 구문(*"It isn't just X, it's Y"*), 문미 `-ing` 분사구문(*"…, highlighting its importance"*), 기계적인 3요소 나열(Rule of three), 거짓 범위 표현(*"From X to Y"*), 과도한 수동태와 명사화를 풀어냅니다. |
| **5순위** | **L3 구조 (Structure)** | 뼈대가 훤히 드러나는 획일적 문단 전개 | 중상 | 매번 똑같은 공식으로 진행되는 문단 구성과 대칭 구조를 깨고 논지 흐름에 맞게 재구성합니다. |
| **6순위** | **L5 목소리 (Voice)** | 글 뒤에 사람이 느껴지지 않는 무색무취 어조 | 높음 | 독자와 장르에 맞는 분명한 관점과 균형 잡힌 저자의 판단을 살려냅니다. |
| **7순위** | **L4 내용 (Content)** | 구체적인 알맹이 없이 두루뭉술한 주장 | **최고 (가장 중요)** | 막연한 일반론을 사용자가 제공한 고유명사, 사례, 작동 원리, 결과, 명확한 판단으로 대체하거나 `[NEEDS: ...]`로 보강이 필요한 근거를 표시합니다. |

---

## 설치 방법

이 저장소를 Codex Skill로 직접 설치하거나, `~/.codex/skills/lower-english-ai-rate/` 경로에 클론/복사하세요.

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/zhenghuiyu06/lower-english-ai-rate.git ~/.codex/skills/lower-english-ai-rate
```

Skill 진입점 파일은 [`SKILL.md`](../../SKILL.md)이며, 7계층 영문 원본 실전 가이드는 [`references/article-en-dsv-v2.md`](../../references/article-en-dsv-v2.md)에 저장되어 있습니다.

---

## 사용 예시

설치 후 Codex에서 자연어 프롬프트(영어, 중국어, 한국어 등)로 바로 호출할 수 있습니다.

- **문제점 진단만 요청 (본문 수정 없음)**
  - `"Use lower-english-ai-rate to review this English draft—only point out the issues with examples, do not rewrite."`
  - `"lower-english-ai-rate로 이 영어 초안을 검토해 줘. 본문은 고치지 말고 문제점과 예시만 짚어 줘."`
  - `"用降低英文ai率检查这段英文，只指出问题，不改写。"`
- **사실과 인용문을 유지하며 자연스럽게 리라이트**
  - `"Use lower-english-ai-rate to revise this English article while preserving all facts, technical terms, and quotes."`
  - `"lower-english-ai-rate를 사용해서 사실관계와 인용문은 그대로 유지하고 이 영어 글을 자연스럽게 다듬어 줘."`
  - `"用降低英文ai率改写这篇英文文章，保留事实和引文。"`
- **원문 수정 불가 텍스트에 대한 교정 제안**
  - `"The wording of this English video script is locked—please list specific revision suggestions separately."`
  - `"이 영어 영상 스크립트는 원문을 직접 수정할 수 없으니, 개선 제안만 따로 정리해 줘."`
  - `"这份英文视频脚本不能改动原文，请列出修改建议。"`

> [!TIP]
> 요청할 때 **예상 독자(Audience)**, **글의 장르**(학술 에세이, 기술 블로그, 영상 대본, 비즈니스 이메일 등), **반드시 유지해야 할 전문 용어나 인용문**을 함께 알려주시면 첫 작업부터 훨씬 정확한 톤으로 교정할 수 있습니다.

---

## 저장소 구조

```text
lower-english-ai-rate/
├── README.md                        # 메인 문서 (중국어 간체)
├── SKILL.md                         # Codex Skill 정의, 작업 절차 및 가드레일
├── references/
│   └── article-en-dsv-v2.md         # 영문 실전 가이드 "How to Stop Writing Like an AI: A Practical Guide"
└── docs/
    └── i18n/
        ├── README.en.md             # 영어 문서
        ├── README.ja.md             # 일본어 문서
        └── README.ko.md             # 한국어 문서
```

---

## 참고 및 주의사항

- **AI 탐지기 관련 한계**: 이 Skill은 허구의 ‘AI 생성 비율(%)’을 보고하지 않으며, 탐지기 점수가 실제 작성자 여부를 입증한다고 암시하거나 점수 하락을 보장하지 않습니다. 사용자가 탐지기 결과를 함께 제공하더라도 이를 문체 피드백의 참고 자료 중 하나로만 활용하며 불확실성을 간략히 안내합니다.
- **참고 문헌 검증 안내**: [`references/article-en-dsv-v2.md`](../../references/article-en-dsv-v2.md)에 수录된 참고 아티클은 사용자가 제공한 원본 원고입니다. 해당 문서에 언급된 연구 결과, 통계 수치, 외부 링크 등을 공식적으로 인용하기 전에는 반드시 직접 출처를 재확인하시기 바랍니다.
