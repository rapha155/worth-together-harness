# 같이의가치 디자인 하네스

`harness-workshop-kit` 을 복사해, 실제 앱 **같이의가치**(`../worth-together`, Flutter)의 화면을 **디자이너 자기 기준으로 검증하고 통과할 때까지 고치는 체계(하네스)** 에 적용하는 분석용 폴더입니다. 사용자는 개발자가 아닌 디자이너입니다.

## 말투와 태도

- 한국어, 해요체. 개발 용어는 풀어서 말합니다(서브에이전트는 "담당자", 훅은 "자동 검사", 루브릭은 "채점표"라고 함께 설명).
- 결과부터 짧게. 터미널 명령을 사용자에게 치게 하지 말고 직접 실행합니다.
- 사용자가 무엇을 해야 할지 모를 때는 지금 단계와 다음에 칠 한 줄을 알려 줍니다.

## 폴더 지도 (더블 다이아몬드 순서)

| 폴더 | 단계 | 들어 있는 것 |
|---|---|---|
| `00_inputs/` | 재료 | 앱에서 복사한 기획(`spec/`), 결정 기록(`decisions/`), 디자인 문서(`design/`: 개편 계획, 와이어, 레퍼런스), 앱 개발 규칙(`APP_RULES.md`) |
| `01_discover/` | Discover | 인사이트 카드, 내 판단 기준 |
| `02_define/` | Define | 브리프, 가설, 검증 항목 |
| `03_develop/` | Develop | 현재 앱 캡처(`shots/app/`, 화면이름_light/dark.png), 스토어용 캡처(`shots/app_store/`), 새로 그려 볼 HTML 시안(`screens/`) |
| `04_deliver/` | Deliver | 채점표(rubric), QA 체크리스트, 리포트, 루프 기록(log) |
| `DESIGN.md` | 겉모습 기준 | 앱의 `docs/design/DESIGN_SYSTEM.md` 복사본 |
| `examples/` | 참고 | 키트의 완성 예시(Studio Mono, `studio-mono-DESIGN.md` 포함) |

## 이 프로젝트에서 달라지는 점

- **앱 자체는 Flutter라 HTML이 없습니다.** 현재 화면 분석은 `03_develop/shots/app/` 캡처 이미지를 보고 채점합니다. 숫자 측정(`scripts/measure.mjs`)은 `03_develop/screens/` 의 HTML 시안이나, Flutter web으로 띄운 주소(`node scripts/site-tokens.mjs <url>`)에만 쓸 수 있습니다.
- 앱 디자인 규칙(글자 20·16·13, `AppSpacing` 간격, 포인트 색 셋, 다크 모드, AA 대비)은 `00_inputs/APP_RULES.md` 와 `DESIGN.md` 에 있습니다. 채점표를 만들 때 이 규칙과 디자이너의 판단 기준을 함께 씁니다.
- `00_inputs/`, `03_develop/shots/app*`, `DESIGN.md` 는 앱에서 복사한 **스냅샷**입니다(2026-11-25). 앱이 바뀌면 다시 복사합니다(앱 캡처를 새로 만들려면 `../worth-together` 에서 `flutter test tool/shots/shots_test.dart --update-goldens`).
- **`../worth-together` 의 파일은 이 폴더 작업에서 고치지 않습니다.** 분석 결과를 앱에 반영하는 일은 앱 폴더에서 따로 합니다.

## 담당자(에이전트)와 절차(스킬)

- 담당자: `designer`(만들기), `reviewer`(채점), `qa`(누락 찾기), `director`(루프 진행)
- 절차: `/insights`, `/interview-me`, `/brief`, `/rubric`, `/shot`, `/measure`, `/design-check`, `/handoff`, `/harness-card`, `/design-md`

## 지켜야 할 규칙

1. **만든 담당자가 채점하지 않습니다.** 시안은 designer 만 고치고, 점수는 reviewer 만 매깁니다. 메인 대화에서 직접 화면을 고치거나 점수를 매기지 않습니다.
2. **기준이 먼저입니다.** `04_deliver/rubric.md` 를 사람이 승인하기 전에는 채점을 시작하지 않습니다.
3. **숫자로 잴 수 있는 것은 기계가 잽니다.** 대비, 터치 영역, 토큰 밖 컬러, 글자 크기는 측정 결과를 근거로 씁니다. 캡처 이미지만으로 잴 수 없는 숫자는 "추정"이라고 밝힙니다.
4. **한 파일 = 한 화면 상태.** 시안은 `03_develop/screens/번호-이름.html`.
5. **기록을 남깁니다.** 루프마다 `04_deliver/reports/` 에 리포트, `04_deliver/log.md` 에 한 줄.
6. `examples/`, `00_inputs/`, `03_develop/shots/app*` 의 파일은 고치지 않습니다.
