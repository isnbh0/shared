# 공유 Dotfiles & Agent Skills

프로젝트 간 재사용할 수 있는 dotfile, 설정, 휴대 가능한 `SKILL.md` 에이전트 스킬 모음입니다.

[English](README.md)

## 설치

재사용 가능한 원본은 `plugins/<plugin>/skills/<skill>/` 아래의 각 스킬 디렉터리입니다. `SKILL.md`와 필요한 보조 파일을 포함한 디렉터리 전체가 하나의 휴대 가능한 스킬입니다.

### 옵션 A: 스킬 복사 / 심볼릭 링크

`SKILL.md` 스킬을 직접 읽는 에이전트에서 사용합니다. 대상 에이전트의 현재 스킬 루트는 해당 도구의 공식 문서 또는 [docs/cross-platform/README.md](docs/cross-platform/README.md)의 호환성 SSOT에서 확인하세요.

```bash
# 원하는 위치에 클론
git clone <repo-url> ~/shared

# SKILL.md 파일만이 아니라 스킬 디렉터리 전체를 복사
mkdir -p <skill-root>
cp -R ~/shared/plugins/interview/skills/interview <skill-root>/
```

자동 업데이트를 원하면 복사 대신 스킬 디렉터리를 심볼릭 링크하세요.

가능하면 새로 클론한 저장소에서 복사하세요. 한 번 실행된 스킬에는 빌드 산출물이 남을 수 있습니다. whiteboard는 첫 사용 후 `node_modules/`에 약 400 MB를 남깁니다.

### 옵션 B: Claude Code 마켓플레이스

일부 스킬은 Claude Code 마켓플레이스 플러그인으로도 패키징되어 있습니다. 먼저 마켓플레이스를 등록합니다:

```bash
/plugin marketplace add isnbh0/shared
```

그런 다음 개별 스킬을 설치합니다:

```bash
/plugin install interview@isnbh0
/plugin install clone@isnbh0
/plugin install spex@isnbh0
/plugin install critique@isnbh0
/plugin install macros@isnbh0
/plugin install study@isnbh0
/plugin install gimme@isnbh0
/plugin install promptopt@isnbh0
/plugin install doctype@isnbh0
/plugin install labs@isnbh0
/plugin install merbook@isnbh0
/plugin install system1-machine@isnbh0
/plugin install my@isnbh0
/plugin install whiteboard@isnbh0
```

## 스킬

아래에서는 스킬을 일반 이름으로 표시합니다. 활성화 문법은 호스트와 설치 방식에 따라 다르므로 [크로스 플랫폼 가이드](docs/cross-platform/README.md)를 참고하세요.

### 게시됨 (마켓플레이스)

Claude Code에서 `/plugin install <name>@isnbh0`으로 설치 가능:

#### clone

스킬이나 플러그인을 설치하지 않고 수정 가능한 로컬 프로젝트 사본으로 복사합니다.

**입력:** 스킬/플러그인 식별자, 경로 또는 GitHub URL

- 모호한 소스를 검사하고 무엇을 복사할지 사용자에게 확인
- 프로젝트 로컬 대상 경로를 제안하고 복사 전에 확인
- 전체 디렉터리를 보존하며 소스를 활성화하거나 변경하지 않음

#### critique

CLI 도구(Claude, Codex, Gemini, Pi)를 통한 외부 AI 코드 리뷰 도구입니다.

| 스킬 | 선택 입력 |
|------|-----------|
| claude | 파일 경로, 초점 |
| codex | 파일 경로, 초점 |
| gemini | 파일 경로, 초점 |
| pi | 파일 경로, 초점 |

- 명세, 코드, 최근 변경사항에 대한 독립적인 세컨드 오피니언 제공
- **Claude 백엔드:** 리뷰 전용으로 제한된 Claude Code CLI 세션 실행
- **Codex 백엔드:** 설정된 Codex CLI 리뷰 실행
- **Pi 백엔드:** pi에 설정된 모델 제공자를 통해 읽기 전용 리뷰 실행
- **Gemini 백엔드:** Antigravity CLI (`agy`) 사용

#### interview

대화형 인터뷰를 통한 구조화된 요구사항 발굴 도구입니다.

**Claude Code에서 설치 없이 바로 사용:**

```bash
claude --plugin-url https://github.com/isnbh0/shared/releases/download/interview-latest/interview.zip
```

마음에 드신다면, 위의 마켓플레이스 명령어로 설치하세요.

**입력:** 주제, 선택적 참조 경로

- 가이드 방식의 Q&A를 통해 요구사항, 제약조건, 설계 결정을 도출
- 기존 산출물을 기반으로 논의를 진행할 수 있는 참조 파일 지원
- 타임스탬프가 포함된 종합 문서를 워크스페이스에 생성

#### study

URL 또는 로컬 파일을 기반으로 한 소크라테스식 학습 세션 도구입니다.

**입력:** URL 또는 로컬 문서 경로

- 사용자의 친숙도에 맞게 세션 방식 조정 (전체 학습, 가이드 학습, 갭 체크)
- 세션 노트를 마크다운 파일로 저장하며 이어서 진행 가능
- 세션 저장 디렉터리 및 페르소나/동작 커스터마이징을 위한 자유형 `instructions` 설정 지원

#### spex

기획과 구현을 분리하는 2단계 명세 및 구현 워크플로우입니다.

독립적인 4개의 스킬:

- **write** — 명세를 작성하고 커밋한 뒤 중단 — 구현하지 않음
- **write-phased** — 복잡한 기능을 위한 다단계 명세 작성
- **write-phased-gradual** — 다음의 유용한 증분 하나만 계획하는 점진적 다단계 명세 작성
- **implement** — 기존 명세를 따라 구현하고 상태를 업데이트한 뒤 커밋

#### macros

서브에이전트 오케스트레이션 워크플로우 및 동작 수정자: map-reduce, 순서 있는 분할 실행, anytime 대량 실행, 영속적 파일시스템 패킷, 점진적 정신 모델 캘리브레이션, 해석상의 재량, 에이전트 환경 조경, 리서치 기반 코드 비평, 합의 리뷰, 순차 패스, 리고 모드.

- **mapreduce** — 작업을 독립적인 청크로 분할, 병렬 서브에이전트 배포, 결과 통합
- **chunked** — 작업을 전체를 덮는 순서 있는 부분들로 분할 실행; 각 반복은 이전 반복의 산출물을 읽을 수 있음
- **anytime** — 부분 결과를 언제든 쓸 수 있고 시간을 들일수록 결과가 늘어나도록 대량 작업을 실행; 중단 조건은 대화에서 정함
- **packet** — 유연한 구조로 작업을 영속적인 파일시스템 핸드오프로 패키징하고, 반환에 의존하는 작업만 일시 중지한 뒤 반환 계약의 실질적 충족 여부를 검증하고 재개
- **calibrate** — 넓은 구조에서 결과에 영향을 주는 세부 구분으로 적응형 패스를 거쳐 정신 모델이나 상태를 정렬; packet과 조합하여 파일 기반 교환 가능
- **leeway** — 사용자가 의도한 범위에서 해석상의 재량을 부여해 불필요한 경직성·문자적 해석을 피하되, 새 프로토콜로 만들지는 않음
- **landscaping** — 진입점·문서·상태·검사 등 정보 환경을 설계해, 누적된 규칙이 아니라 평범한 판단만으로도 유능한 에이전트가 의도한 행동에 이르도록 함
- **doubt** — 블라인드 서브에이전트가 코드를 읽고, 웹 소스를 통해 가정을 검증하며, 수정을 적용하고 심각도 순으로 문제를 보고
- **consensus** — N개의 블라인드 에이전트가 동일 작업을 병렬로 수행한 후, 합의/고유 발견/충돌로 결과를 병합 (동시성 안전을 위해 수정 없음)
- **seq** — N회 직렬 블라인드 패스를 수행하며 라운드 간 커밋; 클린 워크트리 필요
- **rigor** — 활성 중에는 정확성, 철저한 조사, 웹 기반 검증을 최소주의보다 우선시
- **orchestrate** — 활성 중에는 실행을 기본적으로 서브에이전트에 위임하고 높은 수준에서 작업하며, 자신의 컨텍스트는 방향 설정과 종합에 사용; 사소한 작업은 인라인으로 처리하는 예외 장치 포함
- **askme** — 단축 명령: 가정하지 말고 모호한 점이나 결정 사항을 사용자에게 질문
- **delegate** — 단축 명령: 컨텍스트 공간 절약과 독립 하위 작업 병렬화를 위해 서브에이전트 우선 사용
- **tmi** — 작성 당시 맥락 없이는 이해하기 어려운 내용, 방어적 정당화, 묻지 않은 단서 등 독자에게 불필요한 내용을 식별; 기본적으로 리포트, 명시적 지시 시 직접 수정
- **dry-run** — 일회성 안전장치: 활성한 요청을 실행하지 않고 무엇을 할지 설명한 뒤 확인을 기다림
- **timeless** — 단축 명령: 시간 추정(시·일, 달력 날짜, 시간에 매핑되는 크기 버킷) 금지; 복잡도, 구체적 범위, 리스크, 선후 관계로 설명
- **dredge** — 이전 코딩 에이전트 대화 기록에서 문맥을 검색하고, 전체 검색에서는 사용 가능한 프롬프트 기록도 확인해 대화 기록이 사라진 요청을 구분. 기본은 현재 프로젝트이며 쿼리의 힌트에 따라 범위를 넓히고, AgentsView가 없으면 Claude Code, Codex, Pi 기록을 grep으로 검색
- **timestamp** — 단축 명령: `date +%y%m%d-%H%M%S`로 사용자가 지칭한 타임스탬프 값을 결정
- **new** — 커스텀 매크로 스캐폴딩: 프로젝트 또는 사용자 스코프와 대상 에이전트 도구를 선택해 단일 원본에서 스킬을 생성; 사용자 스코프 매크로는 기본적으로 `my-` 이름 접두어 사용

#### my

실제 작업에서 반복해서 쓰는 스킬과 매크로를 모은 인큐베이터입니다. 전체 목록은 [플러그인 개요](plugins/my/README.md)에 있습니다.

principles, grounding, layout-grounding, aspects, space-race, tightloop, editorial-ko, editorial-standards, hemingway, slow-down, proofread-ko, gauntlet, design-feedback, findable, debrief-manifesto, deputy, visual-grounding, tractatus, simple-now, crazy-boss, complexity-panel, spex, video-knowhow, codex-image-gen을 포함합니다. 대부분은 명시적으로 요청했을 때만 활성화됩니다. video-knowhow에는 코드로 영상을 만드는 한 사람의 작업 노트와 스타터, 직접 실행해 볼 수 있는 쇼케이스가 들어 있어, 에이전트가 그런 영상을 만들거나 검토할 때 알아서 불러 씁니다. spex 스킬에는 별도의 spex 플러그인이 필요합니다. tractatus는 자체 렌더러를 포함하며, 사용자가 출력 경로를 지정하지 않으면 `.agents/skill-configs/my-tractatus/` 설정을 사용합니다.

#### gimme

사용자 호출 전용 역방향 위임 — 에이전트에게 요청하면 사용자가 처리할 수 있는 파일시스템 번들을 만들어 돌려줍니다.

- 타임스탬프 번들을 생성: `checklist.md`, `notes.md` (붙여넣기 슬롯이 미리 라벨링된 템플릿), 파일 산출물용 빈 `dropbox/` 디렉터리
- 각 체크리스트 항목은 action / why-you / drop-path 형태로, 결과물이 에이전트가 별도 안내 없이 바로 픽업할 수 있는 위치에 떨어지도록 명시
- 시크릿은 번들에 들어가지 않음 — API 키·토큰은 OS 시크릿 저장소 저장 명령으로 안내하고, 번들에는 참조 이름만 기록
- 선택 설정 `launch_command` (예: `cursor {path}`, `code {path}`, `open {path}`)로 번들을 에디터에서 즉시 오픈
- 모델이 자발적으로 호출하지 않음 — gimme 스킬을 명시적으로 활성화할 때만 실행

#### promptopt

애플리케이션 프롬프트, 프롬프트 빌더, 에이전트 지시문, 라우팅 프롬프트, LLM 워크플로우를 위한 산출물 기반 프롬프트 최적화 워크플로우입니다.

- 최적화 전에 사용자가 소유한 목표 동작, 출력 계약, train/val 케이스, 수용 기준을 수집
- 소스 파일을 직접 수정하지 않고 자체 실행 워크스페이스에 최적화 산출물을 기록
- baseline 출력, candidate ledger, optimizer state, decision record를 유지

#### doctype

독립적인 두 문서 스킬 **zoomdoc**과 **tractatus**를 하나의 플러그인으로 제공합니다. 둘 다 설치하려면 `doctype`을 설치하고, 하나만 직접 설치하려면 해당 스킬 디렉터리를 복사하세요:

```bash
cp -R ~/shared/plugins/doctype/skills/zoomdoc <skill-root>/
cp -R ~/shared/plugins/doctype/skills/tractatus <skill-root>/
```

이전 `zoomdoc@isnbh0` 플러그인 식별자는 폐기되었습니다. `doctype@isnbh0`을 사용하세요. 기존 zoomdoc HTML 문서는 계속 사용할 수 있습니다.

**Claude Code에서 두 스킬을 설치 없이 바로 사용:**

```bash
claude --plugin-url https://github.com/isnbh0/shared/releases/download/doctype-latest/doctype.zip
```

**zoomdoc**

일반적인 시맨틱 구조를 보존하는 접근 가능한 단일 파일 semantic-zoom HTML 문서를 작성합니다.

- 고정된 글 문서 온톨로지 대신 문서별 순서형 상세도 레벨과 선택적 편집 프로필 사용
- 중첩 섹션, 그림, 정의 목록, 표, 코드, 미디어, 각주 등 임의의 시맨틱 HTML 지원
- 네이티브 라디오·디스클로저 컨트롤과 명시적 `hidden` 상태를 사용하며, JavaScript 없이도 최상세 레벨로 온전히 읽힘
- 접근 가능한 렌더러와 검증기를 포함하고, 소스 전사 모드에서는 선택적으로 엄격한 커버리지 검사 수행

**tractatus**

번호가 붙은 중첩 Markdown 개요를 작성하고 접기, 펼치기, 딥 링크, 키보드 탐색을 지원하는 독립형 읽기 전용 HTML 페이지로 렌더링합니다. 사용자가 지정한 출력 경로를 우선하며, 지정하지 않으면 `.agents/skill-configs/tractatus/` 설정을 읽고 설정이 없을 때 출력 디렉터리를 한 번 묻습니다.

수식이 있는 페이지는 온라인에서 `cdn.jsdelivr.net`의 MathJax 3.2.2와 글꼴을 요청합니다. 오프라인에서는 TeX 원문이 보입니다.

#### labs

결정론적 로컬 도구 체인을 포함하는 실험적 스킬 모음입니다.

- **pictogram** — 제약된 XML 포즈 설명을 작성·검증한 다음 결정론적 SVG로 컴파일
- DSL 소스와 SVG를 타임스탬프 워크스페이스 번들에 함께 저장
- Rust 검증기/컴파일러, RELAX NG 스키마, 버전이 지정된 비주얼 캐논, 예제를 포함

#### merbook

목적 중심 플로우차트를 위한 시맨틱 Mermaid 다이어그램 아키타입과 조합 가능한 패턴 모음입니다.

이름으로 호출하는 네 개의 독립 스킬:

- **action-flow** — 모든 화살표가 소스에서 타깃으로 향하는 단방향 행위를 나타내며, 누가 누구에게 작용하는지 설명
- **artifact-process-flow** — 프로세스가 지속 정보를 소비·참조하고 무엇을 생산하는지 표현
- **multi-view** — 하나의 공유 그래프를 둘 이상의 뷰로 보여주며 무엇이 유지되고 각 뷰에서 무엇이 달라지는지 표현
- **numbered-edges** — 선언된 범위 안에서 선택된 엣지에 명시적 단계, 페이즈, 순서 부여

#### system1-machine

TypeSafe의 Jev를 비롯한 System One 모델처럼, 하나의 비싼 호출 대신 값싸고 지연이 낮은 다수의
판단을 중심으로 시스템을 설계합니다.

- **system1-machine** — 문제를 판단, 결정론적 연산, 그 사이의 아티팩트로 분해하여 어떤 프롬프트를
  쓸지가 아니라 어떤 기계를 만들지를 설계 질문으로 전환
- 연동 스킬이 아닌 설계 스킬입니다. API 계약은 해당 substrate의 문서에 맡기고, Jev 참조 문서는
  설계를 좌우하는 속성만 다룹니다

#### whiteboard

Mermaid 파일을 브라우저의 로컬 화이트보드에서 탭으로 열고, 파일과 양방향으로 동기화합니다. 사용 중인 호스트의 스킬 셀렉터로 직접 시작합니다([크로스 플랫폼 가이드](docs/cross-platform/README.md) 참고). 에이전트가 스스로 불러 오지는 않습니다.

- 열린 모든 파일이 한 페이지에 탭으로 표시되며, 각 탭에 실시간 미리보기와 편집기가 있습니다
- 에이전트와 사용자가 같은 파일을 편집하며, 어느 쪽의 변경도 곧바로 반영됩니다
- 저장되지 않은 초안이 파일 변경과 충돌하면 "Reload from file"(파일에서 다시 불러오기) 또는 "Overwrite file"(파일 덮어쓰기)를 선택합니다
- `wb shot`은 다이어그램을 PNG로 렌더링하여, 에이전트가 설명하기 전에 직접 확인할 수 있게 합니다
- merbook도 설치되어 있으면 에이전트가 merbook의 스킬로 플로우차트의 화살표가 무엇을 뜻하는지 정할 수 있습니다

Node 24 이상과 pnpm 9 이상이 필요합니다. 첫 `wb open`에서 약 400 MB의 의존성을 내려받고 작은 로컬 서버를 시작하며, 서버는 세션 뒤에도 계속 돌다가 페이지가 열려 있지 않은 채로 30분이 지나면 종료됩니다. 첫 `wb shot`은 약 100 MB의 헤드리스 브라우저를 내려받습니다. 열린 탭은 서버가 돌아가는 동안에만 유지됩니다.

### 기타 (복사 / 심볼릭 링크)

저장소에 포함되어 있지만 마켓플레이스에는 게시되지 않은 스킬입니다. 심볼릭 링크 또는 복사로 설치:

```bash
cp -R ~/shared/plugins/<plugin>/skills/<skill> <skill-root>/
```

직접 설치한 스킬은 프론트매터의 `name`을 사용하며, 이 저장소에서는 소스 디렉터리 이름과 같습니다.

#### phaser

Phaser 3 게임 개발을 위한 검증된 패턴과 모범 사례 모음입니다.

Phaser 작업 시 의미 기반으로 활성화되는 패시브 지식 베이스입니다.

- 멀티 씬 흐름, 오브젝트 풀링, 물리 엔진 패턴
- 성능 최적화 및 자주 발생하는 실수 방지
- 게임 프로젝트를 위한 아키텍처 가이드

#### report-writer

표준화된 섹션 구조를 갖춘 기술 분석 및 디버깅 리포트 생성 도구입니다.

**선택 입력:** 주제

- 타임스탬프 기반 리포트 생성 (디버깅, 분석, 구현)
- 표준 섹션: 요약, 주요 발견사항, 근본 원인 분석, 권장사항
- 코드 참조가 포함된 근거 기반 문서화

#### rigorous-debug

과학적 방법론에 기반한 체계적 디버깅 프로토콜입니다.

- 최초 사용 전 프로젝트별 일회성 초기화 필요
- 가설 → 실험 → 결론의 순환 구조 적용
- 구조화된 근거 수집으로 가정 기반 디버깅 방지

## 워크스페이스 설정

파일을 생성하는 스킬(interview, spex, report-writer, macros, study, gimme, promptopt, pictogram, tractatus, codex-image-gen 및 my 플러그인의 tractatus)은 계층적 우선순위를 가진 워크스페이스 디렉터리 설정을 지원합니다 (먼저 발견된 항목 우선):

1. **명시적 오버라이드** — 이번 실행에 사용할 워크스페이스 디렉터리를 요청
2. **로컬 설정** (`.agents/skill-configs/<skill>/config.local.yaml`) — gitignore 대상, 개인 오버라이드
3. **프로젝트 설정** (`.agents/skill-configs/<skill>/config.yaml`) — 커밋 대상, 팀 공유
4. **레거시 폴백** (`.claude/skill-configs/<skill>/`) — 오래된 설정 경로를 배포한 스킬에만 해당

대부분의 파일 생성 스킬에는 기본값이 없습니다. 요청과 기존 설정에서 출력 위치를 정할 수 없을 때만 설정을 묻습니다. 출력은 `.agent-workspace/<folder>` 규칙을 따릅니다 (`specs`, `reports`, `interviews`, `macros`, `study`, `gimme`, `promptopt`, `pictograms`).

새 설정은 `.agents/skill-configs/`를 사용하세요. 이는 Agent Skills 생태계 표준이 아니라 이 저장소에서 정의한 제공자 중립 규칙입니다. `.claude/skill-configs/` 경로는 이전에 해당 경로를 사용했던 스킬의 마이그레이션 지원용으로만 유지되며, 새 스킬은 이 폴백을 추가할 필요가 없습니다. 2027-01-31 이후 레거시 폴백 제거를 검토합니다.

codex-image-gen은 명시적으로 요청했을 때 번들 실행기로 인증된 Codex의 이미지 생성 기능을 사용해 새 이미지를 만들거나 로컬 참조 이미지를 편집합니다. 원본 바이트를 보존하고 실제 이미지 정보를 측정하며, 중단된 작업은 다시 생성하지 않고 복구합니다. 출력 설정은 `.agents/skill-configs/codex-image-gen/`에 두며 사용자가 지정한 출력 경로를 우선합니다.

## 다른 에이전트 도구

이 스킬들은 Agent Skills `SKILL.md` 형식을 사용합니다. 제공자별 설치 루트와 활성화 메모는 [크로스 플랫폼 가이드](docs/cross-platform/README.md)에만 유지하고, 다른 문서에는 복사하지 마세요.

## 라이선스

개인 사용 — 필요에 따라 자유롭게 수정하여 사용하세요.
