# Firestore Data Model — 공동미션 상세 요구사항

> 문서 ID: `12-02` · 상태: **구현용 기획 확정(일부 외부 의존 TBD)** · 버전: `1.1` · 언어: 한국어 / 기술 용어 병기  
> 원칙: [DECISION_LOG.md](../00_PROJECT/DECISION_LOG.md)가 상위 정책이며, 문서 간 차이가 있을 때 이를 우선한다.

## 1. 목적 / 핵심 사용자 가치
그룹·미션·기록·채팅 관계형 의미를 Firestore에 설계.

- **사용자 관점:** 화면을 열었을 때 현재 상태, 가능한 다음 행동, 완료 결과를 즉시 알 수 있어야 한다.
- **제품 관점:** 개인의 성취는 그룹 집계 및 채팅 콘텐츠와 연결되되, 개인 데이터의 공개 여부를 존중한다.
- **범위 경계:** 그룹 공용 채팅만 지원한다. 1:1 채팅·공개 피드·동영상 인증은 초기 구현에 포함하지 않는다.
- **관련 상위 정책:** `POL-003`, `POL-015`.

## 2. 상세 사용자 플로우 (UX Flow)
1. 그룹 생성→미션·참여 생성→수행일/기록 저장→채팅 카드 참조→집계.

**동작 수 최소화 기준:** 기존 사용자의 반복 작업은 별도 소개 화면 없이 가능한 한 현재 화면에서 수행한다. 위험한 삭제·계정복구·외부 공개는 명시적 확인 절차를 허용한다. 성공 메시지는 사용자의 진행을 막는 팝업보다 인라인 피드백을 우선한다.

## 3. 기능 요구사항 / 비즈니스 규칙
- **RULE-12-02-01:** ID는 불변.
- **RULE-12-02-02:** 서버 timestamps.
- **RULE-12-02-03:** 작은 문서·쿼리 인덱스 설계.
- **RULE-12-02-04:** 민감 전화번호와 프로필 분리.
- **RULE-12-02-05:** 일별 유효 참가자 스냅샷.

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
| `users` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `groups` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `memberships` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `missions` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `participants` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `occurrences` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `records` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |
| `messages` | 해당 도메인 상태/식별자. 서버 검증·타입·nullable·인덱스 여부를 구현 시 확정 |

**공통 메타데이터:** `id`, `createdAt`(server timestamp), `updatedAt`, `createdBy`, `schemaVersion`, `groupId`(해당 시), `lastModifiedBy` 및 필요 시 `deletedAt`. 실제 컬렉션 이름/쿼리는 [FIRESTORE_DATA_MODEL.md](../12_FIREBASE_BACKEND/FIRESTORE_DATA_MODEL.md)를 따른다.

## 6. 상태 전이와 오류·예외 처리
- 상태 집합: `idle → loading → ready → submitting → pending/confirmed` 및 `error`, `forbidden`, `offline`.
- 비동기 요청은 멱등키를 적용할 수 있는 영역에서 중복 실행하지 않는다.
- **핫스팟**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- **대규모 채팅**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- **동시 목표 변경**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
- **문서 크기 제한**: 발생 조건, 사용자에게 보여줄 메시지, 복구 가능 여부, 로그(민감정보 제거), 서버 처리 결과를 명시한다.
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
- **TEST-12-02-01:** 인덱스 생성.
- **TEST-12-02-02:** 쿼리 성능.
- **TEST-12-02-03:** 참조 무결성 함수 테스트.
- **TEST-12-02-90:** 그룹 외 계정이 관련 읽기/쓰기/파일 접근을 시도하면 서버가 거부한다.
- **TEST-12-02-91:** 중복 탭·재전송·재진입으로 데이터나 보상이 중복 생성되지 않는다.
- **TEST-12-02-92:** 라이트/다크, 큰 글씨, 오프라인, 느린 네트워크에서 사용자 흐름이 안전하다.

## 10. AI 개발용 구현 프롬프트
```text
역할: Flutter + Firebase 시니어 개발자.
이번 작업: 그룹·미션·기록·채팅 관계형 의미를 Firestore에 설계.
읽을 문서: 00_PROJECT/DECISION_LOG.md, 12_FIREBASE_BACKEND/FIRESTORE_DATA_MODEL.md,
           01_DESIGN_SYSTEM/UI_COMPONENTS.md,
           12_FIREBASE_BACKEND/SECURITY_RULES.md,
           13_DEVELOPMENT_QA/ACCEPTANCE_TESTS.md.
조건:
- ID는 불변.
- 서버 timestamps.
- 화면/상태관리/도메인 모델/Firestore 어댑터/보안/테스트를 분리한다.
- 불명확하거나 TBD인 외부 조건은 가정하지 말고 인터페이스로 격리한다.
- 기능 구현 전에 이 문서의 TEST-12-02-xx 수락 조건을 테스트로 작성한다.
- 기존 그룹 채팅 외 1:1 채팅이나 공개 피드를 추가하지 않는다.
결과: 변경 파일 목록, 코드, 규칙·인덱스, 실행한 테스트 결과,
      마이그레이션/비용/보안 위험, 남은 TODO를 보고한다.
```

## 11. 의존성과 관련 문서
- [`FIREBASE_ARCHITECTURE.md`](../12_FIREBASE_BACKEND/FIREBASE_ARCHITECTURE.md)
- [`SECURITY_RULES.md`](../12_FIREBASE_BACKEND/SECURITY_RULES.md)
- [전체 정책](../00_PROJECT/DECISION_LOG.md)
- [수락 테스트](../13_DEVELOPMENT_QA/ACCEPTANCE_TESTS.md)

## 12. 구현 전 확인(TBD) 및 릴리즈 체크
- 외부 공급자 비용·성경 번역본 라이선스·개인정보 보관 법적 요건은 실제 계약/검증 결과에 따라 갱신한다.
- 빈 화면 / 실패 / 접근 불가 / 중복 요청 / 오프라인 / 복구 시나리오가 완료되기 전 배포하지 않는다.
- 기능의 화면과 API가 합의된 수락 조건을 만족했는지 리뷰한다.

## 13. 기능별 심화 설계
### 권장 컬렉션 구조(초안)
```text
users/{uid}
users/{uid}/private/security
users/{uid}/groupPersonas/{groupId}
groups/{groupId}
groups/{groupId}/members/{uid}
groups/{groupId}/invites/{inviteId}
groups/{groupId}/missions/{missionId}
groups/{groupId}/missions/{missionId}/participants/{uid}
groups/{groupId}/missions/{missionId}/occurrences/{occurrenceId}
groups/{groupId}/missions/{missionId}/records/{recordId}
groups/{groupId}/messages/{messageId}
groups/{groupId}/messages/{messageId}/comments/{commentId}
groups/{groupId}/events/{eventId}
groups/{groupId}/reports/{reportId}
```
실제 쿼리 및 권한 모델에 따라 최종 위치를 조정할 수 있다. 전화번호·복구 코드 해시는 공개 `users/{uid}` 문서에 두지 않는다.

### 권장 인덱스
- 그룹 미션: `status + createdAt`.
- 그룹 메시지: `createdAt` 최신순, `missionId + createdAt` 필터.
- 참여자 기록: `uid + occurrenceDate`.
- 동기화: `uid + syncStatus` (로컬 저장소 중심).

