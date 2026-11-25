# Readme — 공동미션 상세 요구사항

> 문서 ID: `00-01` · 상태: **구현용 기획 확정(일부 외부 의존 TBD)** · 버전: `1.1` · 언어: 한국어 / 기술 용어 병기  
> 원칙: [DECISION_LOG.md](../00_PROJECT/DECISION_LOG.md)가 상위 정책이며, 문서 간 차이가 있을 때 이를 우선한다.

## 1. 목적 / 핵심 사용자 가치
개발팀·AI 코딩 도구가 읽는 진입 문서.

- **사용자 관점:** 화면을 열었을 때 현재 상태, 가능한 다음 행동, 완료 결과를 즉시 알 수 있어야 한다.
- **제품 관점:** 개인의 성취는 그룹 집계 및 채팅 콘텐츠와 연결되되, 개인 데이터의 공개 여부를 존중한다.
- **범위 경계:** 그룹 공용 채팅만 지원한다. 1:1 채팅·공개 피드·동영상 인증은 초기 구현에 포함하지 않는다.
- **관련 상위 정책:** `POL-024`.

## 2. 상세 사용자 플로우 (UX Flow)
1. 범위 확인→DECISION_LOG 읽기→관련 기능 문서 확인→구현→테스트.

**동작 수 최소화 기준:** 기존 사용자의 반복 작업은 별도 소개 화면 없이 가능한 한 현재 화면에서 수행한다. 위험한 삭제·계정복구·외부 공개는 명시적 확인 절차를 허용한다. 성공 메시지는 사용자의 진행을 막는 팝업보다 인라인 피드백을 우선한다.

## 3. 기능 요구사항 / 비즈니스 규칙
- **RULE-00-01-01:** 모든 구현은 확정 정책과 보안 규칙 준수.
- **RULE-00-01-02:** 미정 정책을 임의 확정하지 않음.
- **RULE-00-01-03:** 문서 충돌은 DECISION_LOG 우선.
- **RULE-00-01-04:** 구현은 Epic별 작은 변경으로 제출.

### 검증·수락 원칙
- 입력값은 클라이언트에서 빠르게 검증하고, 중요한 완료·보상·권한 변경은 서버에서 다시 검증한다.
- 사용자 입력에 기반한 필드는 문서 ID와 함께 감사 가능한 수정 이력을 설계한다.
- 성공·실패·대기 상태를 시각적 표현과 접근성 레이블 모두에서 구분한다.
- 그룹의 다른 사용자가 의도하지 않은 활동 정보에 접근할 수 없도록 공개 범위를 처리한다.

## 4. 화면 구성 및 상호작용 명세
| 영역 | UI 구성 | 행동/상태 |
|---|---|---|
| 상단 | 화면 제목, 뒤로 가기, 현재 그룹·미션 컨텍스트 | 컨텍스트 바뀌면 내부 화면 캐시 무효화 또는 상태 갱신 |
| 주요 콘텐츠 | 본 문서의 핵심 활동 컴포넌트 | 최초 로딩·빈 화면·정상 표시·오류·오프라인 표시 |
| 기본 행동 | 사용자 활동의 주 CTA | 중복 탭 방지, 제출 중 비활성, 결과 인라인 피드백 |
| 부차 행동 | 수정, 뒤로, 상세·공유, 도움말 | 사용자의 주요 흐름과 시각적으로 분리 |
| 피드백 | 완료 체크/캐릭터 반응/간단 안내 | 0.3~0.7초 반응; 임시 데이터는 확정처럼 표시 금지 |

**UI 규격:** Noto Sans KR, 12px 카드 모서리, 딥그린 기본 톤, 미션별 보조색, 라이트/다크, 선택 탭 채움형 아이콘, 작은 카드 속에도 충분한 터치 영역.

## 5. 데이터 계약 / Firestore 후보 필드
| 필드 | 의미·구현 주의사항 |
|---|---|
| `version` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `owner` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `status` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `dependsOn` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |

**공통 메타데이터:** `id`, `createdAt`(server timestamp), `updatedAt`, `createdBy`, `schemaVersion`, `groupId`(해당 시), `lastModifiedBy` 및 필요 시 `deletedAt`. 실제 컬렉션 이름/쿼리는 [FIRESTORE_DATA_MODEL.md](../12_FIREBASE_BACKEND/FIRESTORE_DATA_MODEL.md)를 따른다.

## 6. 상태 전이와 오류·예외 처리
- 상태 집합: `idle → loading → ready → submitting → pending/confirmed` 및 `error`, `forbidden`, `offline`.
- 비동기 요청은 멱등키를 적용할 수 있는 영역에서 중복 실행하지 않는다.
- **선행문서 누락**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- **상충하는 AI 제안**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- **라이선스 미확정**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- 권한 실패는 데이터 존재 여부를 노출하지 않는 안전한 안내로 처리한다.

## 7. Firebase / API / 이벤트 요구사항
1. **조회:** 인증된 사용자 및 유효한 그룹 멤버를 확인하고 최소 필드만 읽는다. 공개 프로필과 전화번호·복구 관련 정보는 분리한다.
2. **변경:** 중요한 상태 변경은 인증·권한·버전 검증을 거친다. 최종 서버 확정 시간과 클라이언트 낙관 상태를 혼동하지 않는다.
3. **실시간:** 화면에 필요한 문서만 구독하고 화면 종료 시 구독을 해제한다. 중복 이벤트는 안전하게 처리한다.
4. **파일:** 사진은 업로드 직전 압축/EXIF 제거와 파일 검증을 한다. 클라이언트에서 임의 Storage 경로를 신뢰하지 않는다.
5. **운영:** Firebase Emulator로 읽기/쓰기 거부 사례를 검증하고, 요청량과 비용을 추적한다.

## 8. 개인정보·보안·접근성
- 전화번호는 그룹원에게 공개하지 않는다. 그룹 데이터는 멤버 권한으로 제한하고 차단/탈퇴 후 접근을 차단한다.
- 삭제·정정 시 카드/기록/통계/보상의 관계를 정책에 따라 따로 처리한다.
- 스크린리더 레이블, 글자 확대, 명확한 오류 메시지, 다크모드 대비, 큰 터치 영역을 요구한다.
- 미정인 라이선스·SMS 가격·복구 위험 판정·보관 기간의 법적 적합성을 검증 없이 확정하지 않는다.

## 9. 테스트 및 수락 기준
- **TEST-00-01-01:** 관련 문서 링크 유효.
- **TEST-00-01-02:** 금지 기능 추가 없음.
- **TEST-00-01-03:** 미정 기능 TODO 표기.
- **TEST-00-01-90:** 그룹 외 계정이 관련 읽기/쓰기/파일 접근을 시도하면 서버가 거부한다.
- **TEST-00-01-91:** 중복 탭·재전송·재진입으로 데이터나 보상이 중복 생성되지 않는다.
- **TEST-00-01-92:** 라이트/다크, 큰 글씨, 오프라인, 느린 네트워크에서 사용자 흐름이 안전하다.

## 10. AI 개발용 구현 프롬프트
```text
역할: Flutter + Firebase 시니어 개발자.
이번 작업: 개발팀·AI 코딩 도구가 읽는 진입 문서.
읽을 문서: 00_PROJECT/DECISION_LOG.md, 00_PROJECT/README.md,
           01_DESIGN_SYSTEM/UI_COMPONENTS.md,
           12_FIREBASE_BACKEND/SECURITY_RULES.md,
           13_DEVELOPMENT_QA/ACCEPTANCE_TESTS.md.
조건:
- 모든 구현은 확정 정책과 보안 규칙 준수.
- 미정 정책을 임의 확정하지 않음.
- 화면/상태관리/도메인 모델/Firestore 어댑터/보안/테스트를 분리한다.
- 불명확하거나 TBD인 외부 조건은 가정하지 말고 인터페이스로 격리한다.
- 기능 구현 전에 이 문서의 TEST-00-01-xx 수락 조건을 테스트로 작성한다.
- 기존 그룹 채팅 외 1:1 채팅이나 공개 피드를 추가하지 않는다.
결과: 변경 파일 목록, 코드, 규칙·인덱스, 실행한 테스트 결과,
      마이그레이션/비용/보안 위험, 남은 TODO를 보고한다.
```

## 11. 의존성과 관련 문서
- [`PRODUCT_VISION.md`](../00_PROJECT/PRODUCT_VISION.md)
- [`PRODUCT_REQUIREMENTS.md`](../00_PROJECT/PRODUCT_REQUIREMENTS.md)
- [전체 정책](../00_PROJECT/DECISION_LOG.md)
- [수락 테스트](../13_DEVELOPMENT_QA/ACCEPTANCE_TESTS.md)

## 12. 구현 전 확인(TBD) 및 릴리즈 체크
- 외부 공급자 비용·성경 번역본 라이선스·개인정보 보관 법적 요건은 실제 계약/검증 결과에 따라 갱신한다.
- 빈 화면 / 실패 / 접근 불가 / 중복 요청 / 오프라인 / 복구 시나리오가 완료되기 전 배포하지 않는다.
- 기능의 화면과 API가 합의된 수락 조건을 만족했는지 리뷰한다.

## 전체 문서 탐색

### 00_PROJECT (5개)
- [README.md](../00_PROJECT/README.md) — 개발팀·AI 코딩 도구가 읽는 진입 문서
- [PRODUCT_VISION.md](../00_PROJECT/PRODUCT_VISION.md) — 서비스 목표와 사용자·가치 제안
- [PRODUCT_REQUIREMENTS.md](../00_PROJECT/PRODUCT_REQUIREMENTS.md) — 제품 기능 경계와 수락 조건
- [DECISION_LOG.md](../00_PROJECT/DECISION_LOG.md) — 최상위 확정 정책의 단일 기준
- [GLOSSARY.md](../00_PROJECT/GLOSSARY.md) — 도메인 및 기술 용어 정의
### 01_DESIGN_SYSTEM (6개)
- [COLOR_THEMES.md](../01_DESIGN_SYSTEM/COLOR_THEMES.md) — 딥그린·미션 보조색·다크모드 색상 토큰
- [TYPOGRAPHY_SPACING.md](../01_DESIGN_SYSTEM/TYPOGRAPHY_SPACING.md) — Noto Sans KR 글자 및 밀집형 레이아웃 규격
- [ICONOGRAPHY.md](../01_DESIGN_SYSTEM/ICONOGRAPHY.md) — 라인 아이콘과 선택 시 채움형 전환
- [UI_COMPONENTS.md](../01_DESIGN_SYSTEM/UI_COMPONENTS.md) — 공통 버튼·카드·시트·입력·뱃지 컴포넌트 계약
- [MOTION_FEEDBACK.md](../01_DESIGN_SYSTEM/MOTION_FEEDBACK.md) — 짧은 성취 애니메이션 및 햅틱
- [ACCESSIBILITY.md](../01_DESIGN_SYSTEM/ACCESSIBILITY.md) — 스크린리더·큰 글씨·키보드·대비 정책
### 02_APP_UX (7개)
- [INFORMATION_ARCHITECTURE.md](../02_APP_UX/INFORMATION_ARCHITECTURE.md) — 하단 5탭과 그룹·미션 진입 경로
- [HOME_SCREEN.md](../02_APP_UX/HOME_SCREEN.md) — 상단 작은 캐릭터와 미완료 우선 오늘 할 일
- [MISSION_TAB.md](../02_APP_UX/MISSION_TAB.md) — 그룹을 찾아 관리하고 모든 미션 탐색
- [CHAT_TAB.md](../02_APP_UX/CHAT_TAB.md) — 그룹 공용 대화와 카드 공유 UX
- [RECORD_TAB.md](../02_APP_UX/RECORD_TAB.md) — 개인 기록·보충·통계와 수정 진입
- [MY_PAGE.md](../02_APP_UX/MY_PAGE.md) — 캐릭터·닉네임·배지·설정과 계정관리
- [GLOBAL_UI_STATES.md](../02_APP_UX/GLOBAL_UI_STATES.md) — 로딩·빈 상태·오류·권한·오프라인 공통 화면
### 03_CHARACTER_PROFILE (5개)
- [CHARACTER_SPEC.md](../03_CHARACTER_PROFILE/CHARACTER_SPEC.md) — 동물·식물 혼합 6종 캐릭터의 정체성·상태
- [CHARACTER_ASSET_GUIDE.md](../03_CHARACTER_PROFILE/CHARACTER_ASSET_GUIDE.md) — PNG/WebP 캐릭터 이미지 제작·명명·최적화
- [AVATAR_CUSTOMIZATION.md](../03_CHARACTER_PROFILE/AVATAR_CUSTOMIZATION.md) — 캐릭터 변경·액세서리 착용 화면
- [GROUP_PERSONA_NICKNAME.md](../03_CHARACTER_PROFILE/GROUP_PERSONA_NICKNAME.md) — 기본 프로필과 그룹별 부캐·닉네임 규칙
- [CHARACTER_REWARDS.md](../03_CHARACTER_PROFILE/CHARACTER_REWARDS.md) — 개인 꾸준함과 그룹 공동 성공에 따른 액세서리 보상
### 04_AUTH_ACCOUNT (4개)
- [PHONE_AUTHENTICATION.md](../04_AUTH_ACCOUNT/PHONE_AUTHENTICATION.md) — 비밀번호 없는 휴대폰 번호 인증 계정 개설
- [ACCOUNT_RECOVERY.md](../04_AUTH_ACCOUNT/ACCOUNT_RECOVERY.md) — 번호 변경·번호 재할당·기기 교체 시 안전한 계정 복구
- [ACCOUNT_SETTINGS.md](../04_AUTH_ACCOUNT/ACCOUNT_SETTINGS.md) — 계정 설정·자동 로그인·로그아웃·생체잠금
- [PRIVACY_DELETION.md](../04_AUTH_ACCOUNT/PRIVACY_DELETION.md) — 개인정보 처리·탈퇴·그룹 탈퇴 데이터 처리
### 05_GROUP_MANAGEMENT (3개)
- [GROUP_CREATE_INVITE.md](../05_GROUP_MANAGEMENT/GROUP_CREATE_INVITE.md) — 초대형 비공개 그룹 생성·참여·링크 관리
- [GROUP_MEMBERS_ROLES.md](../05_GROUP_MANAGEMENT/GROUP_MEMBERS_ROLES.md) — 그룹 소유자·관리자·멤버·미션 생성자 권한
- [GROUP_SETTINGS_LIFECYCLE.md](../05_GROUP_MANAGEMENT/GROUP_SETTINGS_LIFECYCLE.md) — 그룹 설정·공지·일시정지·탈퇴·해산
### 06_MISSION_CORE (5개)
- [MISSION_CREATION.md](../06_MISSION_CORE/MISSION_CREATION.md) — 모든 멤버가 생성하는 공통 미션 생성기
- [PERSONAL_GOALS.md](../06_MISSION_CORE/PERSONAL_GOALS.md) — 각자 다른 미션 목표 및 변경 이력
- [COMPLETION_ATTENDANCE.md](../06_MISSION_CORE/COMPLETION_ATTENDANCE.md) — 즉시 완료 UX와 서버 확정 출석 처리
- [GROUP_ACHIEVEMENT.md](../06_MISSION_CORE/GROUP_ACHIEVEMENT.md) — 개인 목표 달성 인원 기반 공동 성공
- [RECORD_CORRECTION.md](../06_MISSION_CORE/RECORD_CORRECTION.md) — 과거 기록 정정과 안전한 재집계
### 07_BIBLE_MISSION (4개)
- [BIBLE_READING_UX.md](../07_BIBLE_MISSION/BIBLE_READING_UX.md) — 성경 본문 읽기·장 이동·완료의 최소 플로우
- [BIBLE_PLAN_PROGRESS.md](../07_BIBLE_MISSION/BIBLE_PLAN_PROGRESS.md) — 개인 진도와 공통 본문 병행 읽기 스케줄
- [BIBLE_VERSE_SELECTION.md](../07_BIBLE_MISSION/BIBLE_VERSE_SELECTION.md) — 여러 절 선택·메모·공유 카드 생성
- [BIBLE_CONTENT_LICENSING.md](../07_BIBLE_MISSION/BIBLE_CONTENT_LICENSING.md) — 번역본 사용권·오프라인 캐시·구절 인용 관리
### 08_OTHER_MISSIONS (3개)
- [EXERCISE_MISSION.md](../08_OTHER_MISSIONS/EXERCISE_MISSION.md) — 운동 시간·거리·횟수·사진 기록 및 공유
- [BOOK_READING_MISSION.md](../08_OTHER_MISSIONS/BOOK_READING_MISSION.md) — 책·페이지·짧은 감상 기록
- [CUSTOM_MISSION.md](../08_OTHER_MISSIONS/CUSTOM_MISSION.md) — 체크·숫자·시간·사진·글 인증 자유 목표
### 09_CHAT_SOCIAL (5개)
- [GROUP_CHAT.md](../09_CHAT_SOCIAL/GROUP_CHAT.md) — 비공개 그룹 공용 채팅 실시간 동작
- [MISSION_SHARE_CARDS.md](../09_CHAT_SOCIAL/MISSION_SHARE_CARDS.md) — 완료 사실·선택한 상세 기록을 카드로 공유
- [FOLLOW_ALONG_CHALLENGE.md](../09_CHAT_SOCIAL/FOLLOW_ALONG_CHALLENGE.md) — 공유 카드에서 동일 미션 수행으로 연결
- [REACTIONS_COMMENTS.md](../09_CHAT_SOCIAL/REACTIONS_COMMENTS.md) — 이모지 응원과 카드 댓글·답글
- [CHAT_PRIVACY_MODERATION.md](../09_CHAT_SOCIAL/CHAT_PRIVACY_MODERATION.md) — 그룹 채팅 신고·삭제·비식별화·권한
### 10_ENGAGEMENT (3개)
- [NOTIFICATIONS.md](../10_ENGAGEMENT/NOTIFICATIONS.md) — 부담 없는 푸시·그룹 알림 운영
- [ACHIEVEMENT_BADGES.md](../10_ENGAGEMENT/ACHIEVEMENT_BADGES.md) — 개인·그룹 달성 배지 정책 및 지급
- [RETURN_ENGAGEMENT.md](../10_ENGAGEMENT/RETURN_ENGAGEMENT.md) — 재방문·이탈 방지와 부담 없는 복귀 UX
### 11_EVENTS_REPORTS (3개)
- [GROUP_EVENTS.md](../11_EVENTS_REPORTS/GROUP_EVENTS.md) — 비공개 그룹 모임 일정·참석/불참
- [PERSONAL_GROUP_STATISTICS.md](../11_EVENTS_REPORTS/PERSONAL_GROUP_STATISTICS.md) — 개인 기록과 그룹 성과 지표·정정 반영
- [WEEKLY_REPORTS.md](../11_EVENTS_REPORTS/WEEKLY_REPORTS.md) — 그룹별 자동 주간 리포트와 정정 표시
### 12_FIREBASE_BACKEND (6개)
- [FIREBASE_ARCHITECTURE.md](../12_FIREBASE_BACKEND/FIREBASE_ARCHITECTURE.md) — Flutter와 Firebase 기반 서비스 경계·환경 분리
- [FIRESTORE_DATA_MODEL.md](../12_FIREBASE_BACKEND/FIRESTORE_DATA_MODEL.md) — 그룹·미션·기록·채팅 관계형 의미를 Firestore에 설계
- [SECURITY_RULES.md](../12_FIREBASE_BACKEND/SECURITY_RULES.md) — 그룹 비공개 정책과 Firestore/Storage 권한 검사
- [CLOUD_FUNCTIONS_EVENTS.md](../12_FIREBASE_BACKEND/CLOUD_FUNCTIONS_EVENTS.md) — 서버 권위적 완료·정정·집계·보상 이벤트 흐름
- [OFFLINE_SYNC.md](../12_FIREBASE_BACKEND/OFFLINE_SYNC.md) — Flutter 로컬 임시 완료·본문 캐시·Firebase 재동기화
- [STORAGE_MEDIA.md](../12_FIREBASE_BACKEND/STORAGE_MEDIA.md) — 인증 사진과 캐릭터 자산의 안전한 저장
### 13_DEVELOPMENT_QA (3개)
- [DEVELOPMENT_ROADMAP.md](../13_DEVELOPMENT_QA/DEVELOPMENT_ROADMAP.md) — Epic→Story→Task와 기능 의존성·릴리즈 정책
- [ACCEPTANCE_TESTS.md](../13_DEVELOPMENT_QA/ACCEPTANCE_TESTS.md) — 공통 기능 및 교차 기능 E2E 시나리오
- [AI_IMPLEMENTATION_PROMPTS.md](../13_DEVELOPMENT_QA/AI_IMPLEMENTATION_PROMPTS.md) — AI 코딩 도구에 문서 단위로 안전하게 작업시키는 통합 지침
