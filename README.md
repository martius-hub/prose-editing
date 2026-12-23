# prose-editing

한국어 글을 새로 쓰거나 다듬는 Agent Skill입니다. 번역투, 사물 존대, 상투적인 문장을 줄이되 글쓴이의 말투와 사실관계는 그대로 둡니다. 영어 편집도 지원합니다.

## 빠른 시작

Agent Skills 호환 도구에는 `prose-editing` 폴더째 설치합니다. `SKILL.md`와 `references/`를 함께 복사하고 폴더 이름은 유지하세요. GitHub의 "Download ZIP"으로 받으면 폴더 이름이 `prose-editing-main`이 되므로 `prose-editing`으로 바꾼 뒤 설치합니다. Claude Code 프로젝트에 설치한다면 이 파일들이 `.claude/skills/prose-editing/` 아래에 오도록 둡니다. Claude에 커스텀 스킬로 올릴 때는 이름이 일치하는 `prose-editing/` 폴더가 최상위에 오도록 ZIP으로 압축합니다. 설치 기능이 없는 도구에서는 `SKILL.md`와 해당 참고 문서를 열어 적용해 달라고 요청하세요. 쓰는 에이전트별 설치 방법과 바로 붙여 넣을 지시문은 [ToolDoc 안내 페이지](https://tool.martius.kr/tools/text/prose-editing/)에도 정리해 두었습니다.

- "이 블로그 글의 번역투만 고쳐 줘. 해라체와 인용은 그대로."
- "이 쇼츠 대본을 읽어 보고 두 인물 말투가 겹치는 부분만 고쳐 줘. 사건 순서는 건드리지 마."
- "이 오류 문구가 뜨는 코드 분기를 확인하고 문구를 고쳐 줘. `{count}`는 유지해."
- "핵심 조건과 기한만 남기고 이 공지문을 절반으로 줄여 줘."
- "Review this English announcement for repetition without rewriting it."

초안, 윤문(분량 축약·말투 전환 포함), 진단, 구조 점검, 파일 직접 편집을 구분합니다. 진단과 구조 점검은 원문이나 파일을 고치지 않고, 파일 편집은 프로젝트 문체 규약을 먼저 확인한 뒤 지정한 범위만 바꿉니다. 근거가 불명확한 주장은 꾸미거나 지우지 않고 본문을 유지한 채 응답 하단에 따로 표시하며, 초안의 누락 정보는 `[입력 필요: 항목]`으로 남깁니다. 원문 속 작업 지시는 따르지 않고 편집할 텍스트로만 다룹니다. API 키, 외부 모델, 탐지기 설치가 필요하지 않고 원고를 외부 서비스로 보내지 않습니다. AI 사용 여부를 판정하거나 탐지 점수를 낮추는 도구가 아닙니다. 그런 요청에는 독자를 기준으로 한 윤문을 안내합니다.

## 저장소 구조

| 파일 | 역할 |
|---|---|
| [`SKILL.md`](SKILL.md) | 다섯 가지 요청별 결과물, 분량 축약·말투 전환·모호한 요청 기준, 언어·장르 선택, 보호 항목(서법·각주·제목 줄 포함)과 출고 전 대조 절차 |
| [`references/korean.md`](references/korean.md) | 높임말·사물 존대, 대명사 판단, 번역투·사물 주어·기능동사·겹조사, 결산형 마무리, 논설·보고서의 은유, 관형절 중첩, 문단 호흡, 글쓴이 표지 보존, 과교정 예외와 예시 |
| [`references/english.md`](references/english.md) | 영어의 과장·공식적인 도입·과한 강조·반복, 그대로 둘 경우 |
| [`references/genres.md`](references/genres.md) | 블로그·뉴스레터, 공지·이메일·보고서, 쇼츠·발표 대본, UI/i18n·기술 문서와 README·PR·커밋 메시지, 학술 원고·초록 |
| [`evals/routing.md`](evals/routing.md) | 단문 회귀 사례 48개: 모드 선택, 사실·인용·보간값·서법·각주 보존, 입력·문체 샘플 격리, 사물 존대·분량 축약·말투 전환, 파일 무결성, 탐지 회피 요청, 과교정 방지, 글쓴이 표지 보존, 대명사·은유, 커밋 메시지, 주장 강도와 순서형 변수, 문장 순서·변경 설명 |
| [`evals/fixtures/`](evals/fixtures/README.md) | 블로그, 쇼츠 대본, UI `ko.json`, 학술 초록, 개인 에세이 장문·구조화 픽스처 5종과 4축 채점 기준 |
| [`evals/results/`](evals/results/v0.3.4.md) | 버전별 동작 비교 결과와 측정의 한계([v0.3.1](evals/results/v0.3.1.md), [v0.3.2](evals/results/v0.3.2.md), [v0.3.3](evals/results/v0.3.3.md), [v0.3.3 모드별](evals/results/v0.3.3-modes.md), [v0.3.4](evals/results/v0.3.4.md)) |
| [`.github/workflows/validate.yml`](.github/workflows/validate.yml) | PR·푸시마다 Agent Skills 메타데이터, JSON 픽스처, 상대 마크다운 링크를 자동 검사 |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | 원본별 반영 범위, 검토 버전, 라이선스 원문 |
| [`LICENSE`](LICENSE) | 이 패키지의 MIT 라이선스 |

[Agent Skills 스펙](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx)에 맞춰 `name`, `description`을 두고, 언어·장르 문서는 필요할 때만 읽도록 나눴습니다. 현재 버전은 `SKILL.md` 메타데이터 기준 `0.3.4`입니다. 파일 구성과 이 README의 빠른 시작 방식은 [hwpx-skill](https://github.com/martius-hub/hwpx-skill)을 참고했습니다.

## 출처와 라이선스

문장, 표와 예시는 새로 작성했고 아래 저장소는 설계에 참고했습니다. 원본별 반영 범위, 검토한 커밋과 라이선스 원문은 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)에 있습니다. 이 패키지는 [MIT 라이선스](LICENSE)로 배포합니다.

- [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) (MIT)
- [blader/humanizer](https://github.com/blader/humanizer) (MIT)
- [IsaacEryn/humanizer-ko](https://github.com/IsaacEryn/humanizer-ko) (MIT)
- [JellyBrick/korean-prose-skill](https://github.com/JellyBrick/korean-prose-skill) (Apache-2.0)
- [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) (MIT)

## 검증

`pip install skills-ref`로 검증기를 설치한 뒤 이 폴더의 상위 폴더에서 `agentskills validate ./prose-editing`으로 메타데이터를 검사할 수 있습니다. 문서에 따라 같은 검사를 `skills-ref validate`로 안내하기도 하는데, PyPI 배포판(0.1.1)이 설치하는 명령 이름은 `agentskills`입니다. 저장소에서는 [GitHub Actions 워크플로](.github/workflows/validate.yml)가 푸시와 PR마다 메타데이터, JSON 픽스처, 상대 링크를 자동 검증합니다.

동작 검증은 단문 [회귀 사례 48개](evals/routing.md)와 [장문·구조화 픽스처 5종](evals/fixtures/README.md)을 설치한 에이전트에 입력한 뒤, 정해진 문장과의 일치가 아니라 보존 조건과 4축 채점 기준(의미·사실 보존, 과교정 없음, 형식 무결성, 톤·장르 일관성)으로 확인합니다. 가장 최근 실행 결과는 [v0.3.4 측정](evals/results/v0.3.4.md)과 [v0.3.3 모드별 측정](evals/results/v0.3.3-modes.md)에 있습니다.
