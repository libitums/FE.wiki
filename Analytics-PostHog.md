# 사용자 이벤트 분석 (PostHog)

앱이 PostHog로 무엇을 보내는지, 어떻게 켜는지, 무엇을 읽고 무엇을 읽지 않는지 적는다.

## 1. 개요

- **무엇을** — 화면 계약에 이미 있던 이벤트 18개(아래 카탈로그)를 그대로 보낸다. 이 연결로 새로 생긴 이벤트는 없다. 샘플링 없음(100%).
- **어디로** — PostHog **US Cloud**(`https://us.i.posthog.com`). 요청은 `POST /batch/` 하나뿐이다.
- **언제부터** — 분석 전송 PR이 main에 머지된 시점부터. 그 전 빌드는 아무것도 보내지 않는다.
- **어떻게** — `@posthog/core` 1.55.2를 Lynx 어댑터로 감쌌다. background 스레드에서만 돈다. 이벤트마다 곧장 보낸다.
- **저장소의 정본** (경로 — ⚠ PR 머지 뒤 유효)
  - 결정 기록: `docs/adr/0029-product-analytics-posthog.md`
  - 타입 계약: `apps/mobile/src/lib/analytics.contract.ts`
  - 수동 확인 절차: `docs/e2e/analytics.md`

카탈로그의 정본은 저장소 계약이다. 이 페이지와 계약이 다르면 계약이 맞다 — 이벤트가 늘거나 줄면 같은 PR에서 이 페이지를 고친다.

## 2. 키 설정

`apps/mobile/.env.local`에 한 줄을 둔다. 이 파일은 git이 추적하지 않는다.

```sh
PUBLIC_POSTHOG_KEY=phc_<프로젝트 API 키>
```

- 값은 PostHog **Project settings → Project API Key**(`phc_…`)다. 공개 키이고 번들에 그대로 들어간다.
- **개인 API 키(`phx_…`)는 넣지 않는다.** 앱은 `phc_`로 시작하지 않는 키를 거부한다.
- **키가 없거나 틀리면 요청이 0건이다.** 앱 동작은 그대로다.
- 키는 빌드 시점에 들어간다. 바꾸면 다시 빌드한다(`pnpm dev`, 호스트 앱이면 `pnpm bundle:host`).
- 개발 · 시뮬레이터 빌드는 운영과 **별도 프로젝트 키**를 쓴다. 섞이면 운영 지표가 개발 조작으로 오염된다.
- 프로젝트 설정의 **「Discard client IP data」를 켜기를 권한다.** 요청의 출발지 IP는 PostHog에 닿는다. 저장 여부는 이 설정이 정한다.

## 3. 이벤트 카탈로그

한 행 = PostHog 이벤트 이름 하나. 열림 이벤트 셋은 출처(`entrySource`)에 따라 properties가 갈린다 — 한 행 안에 적는다.

| # | 이벤트 | 출처 sink | properties(값 집합) | 발생 시점 |
|---|---|---|---|---|
| 1 | `entry_screen_viewed` | entry | `screen`: `onboarding`·`login`·`verification-code`·`language-select`·`journey-entry` | 진입 화면이 열릴 때 — 스플래시 종료(토큰 없을 때만) · 온보딩 완료 · 수단 선택 · 코드 확인 · 언어 `다음` |
| 2 | `entry_login_method_selected` | entry | `method`: `phone`·`google`·`apple`·`facebook` | 로그인 수단 tap |
| 3 | `entry_completed` | entry | — | 여정 입장 `여정 시작하기` |
| 4 | `messenger_unit_opened` | messenger | `unitId` · `entrySource`: `journey`면 `entryStatus`(`available`·`completed`) 추가 / `roleplay`면 없음 | 여정 맵 진입 · 롤플레이 목록 진입 |
| 5 | `messenger_unit_completed` | messenger | `unitId` · `entrySource`(`journey`·`roleplay`) | 메신저 완료 |
| 6 | `messenger_unit_exited_incomplete` | messenger | `unitId` · `entrySource` | 완료 전 나가기 |
| 7 | `visual_novel_unit_opened` | visualNovel | `unitId` · `entrySource`: `journey`면 `entryStatus` · `entryBeatId`(`arrive`·`find`·`enter`) 추가 / `roleplay`면 없음 | 여정 맵 진입 · 롤플레이 목록 진입 |
| 8 | `visual_novel_unit_completed` | visualNovel | `unitId` · `entrySource` | 마지막 장면 완료 |
| 9 | `visual_novel_unit_exited_incomplete` | visualNovel | `unitId` · `beatId` · `entrySource` | 완료 전 나가기 |
| 10 | `visual_novel_unit_replay_started` | visualNovel | `unitId` · `entrySource` | 완료한 유닛 다시 보기 |
| 11 | `phone_call_unit_opened` | phoneCall | `unitId` · `entrySource`: `journey`면 `entryStatus` 추가 / `roleplay`면 없음 | 여정 맵 진입 · 롤플레이 목록 진입. **완료 · 이탈 이벤트는 없다** |
| 12 | `notifications_opened` | notification | — | 머리의 알림 버튼 tap |
| 13 | `notification_item_tapped` | notification | `notificationId` · `target`: `messenger`·`phone-call`·`visual-novel`·`roleplay-list` | 알림 항목 tap |
| 14 | `notification_item_deleted` | notification | `notificationId` · `target` | 알림 항목 삭제 |
| 15 | `settings_opened` | settings | — | 설정 탭으로 **바뀔 때**(같은 탭 재탭은 제외) |
| 16 | `profile_opened` | settings | — | 설정의 「사용자 프로필」 tap |
| 17 | `terms_opened` | settings | — | 설정의 「개인정보 보호 및 약관」 tap |
| 18 | `session_option_changed` | settings | `option`: `auto-play-audio`·`show-transcript` · `value`: 불리언(바뀐 뒤 값) | 설정 토글 tap |

property 값은 전부 문자열 · 불리언이다. 숫자 property는 없다.

## 4. 자동으로 붙는 속성

SDK가 모든 이벤트에 붙이는 것은 여섯뿐이다.

| 속성 | 값 | 뜻 |
|---|---|---|
| `$lib` | `libitums-lynx` | 이 앱의 어댑터에서 왔다는 표시. 필터에 쓴다 |
| `$lib_version` | `1.55.2` | `@posthog/core` 버전 |
| `$session_id` | uuidv7 | 30분 무활동이면 SDK가 새로 끊는다. 메모리에만 있어 앱을 다시 켜면 새 세션이다 |
| `$process_person_profile` | `false` | 익명 이벤트라 person profile을 만들지 않는다 |
| `$is_identified` | `false` | 아직 `identify`를 부르지 않는다(5절) |
| `$geoip_disable` | `true` | 위치 추정을 끈다(7절) |

이벤트 바깥에는 `distinct_id`(uuidv7)가 있다. 한 번의 앱 실행 안에서 같고 실행마다 다르다.

## 5. 식별 정책

- **실행마다 새 익명 ID다.** `distinct_id`는 SDK가 메모리에서 만들고 어디에도 저장하지 않는다. 앱을 다시 켜면 새 사람으로 보인다.
- **왜 저장하지 않나** — 로그인 없이는 앱을 쓸 수 없어 익명 구간이 온보딩 · 로그인뿐이다. 기기 저장소에는 로그인 토큰만 둔다는 규칙도 지킨다.
- **`identify` 자리** — 코드에 `identify(userId)` 자리만 있고 부르는 곳은 없다. 전화번호 · 소셜 로그인 PR(#149 · #150)이 main에 들어와 사용자 ID가 생기면 로그인 직후에 부른다. 그때부터 실행을 넘어 같은 사람으로 이어진다.
- 그 전까지는 **사용자 수 · 리텐션 · 코호트를 읽지 않는다.** 세션 단위로만 읽는다.

## 6. 퍼널 · 지표 제안

대시보드 · 인사이트는 아직 만들지 않았다. 아래는 제안이다.

| 인사이트 | 유형 | 정의 | 읽지 않는 것 |
|---|---|---|---|
| 진입 퍼널 | Funnel(한 세션) | `entry_screen_viewed`(`screen=onboarding`) → `entry_screen_viewed`(`screen=login`) → `entry_login_method_selected` → `entry_completed` | 사용자 수 전환율 — 실행마다 새 ID라 세션 단위로만 읽는다 |
| 로그인 수단 비율 | Trends, breakdown `method` | `entry_login_method_selected` | — |
| 스페셜 유닛 완주율 | Funnel, breakdown `entrySource` | `messenger_unit_opened` → `messenger_unit_completed`, 비주얼 노벨도 같은 모양 | 전화 — 열림만 있고 완료 이벤트가 없다 |
| 이탈 지점 | Trends, breakdown `beatId` | `visual_novel_unit_exited_incomplete` | — |
| 다시 보기 | Trends | `visual_novel_unit_replay_started`와 `visual_novel_unit_completed`를 나란히 | — |
| 알림 탭률 | Funnel, breakdown `target` | `notifications_opened` → `notification_item_tapped` | — |
| 설정 변경 | Trends, breakdown `option` · `value` | `session_option_changed` | 현재 켜 둔 사람의 비율 — 영속 ID가 없어 상태를 알 수 없다 |
| 롤플레이 경유 | Trends, breakdown `entrySource` | 열림 이벤트 셋 | — |

PostHog에서 만드는 법.

- **Funnel** — Product analytics → New insight → Funnels. 단계마다 이벤트를 고르고, 필요한 단계에 property 필터(예: `screen = onboarding`)를 건다. 전환 기간(conversion window)은 짧게(예: 1시간) 잡는다. `distinct_id`가 실행마다 달라 퍼널의 「사람」은 곧 「한 번의 실행」이다.
- **Trends** — New insight → Trends. 이벤트를 고르고 **Breakdown by**에 property(예: `method`)를 건다.
- 개발 트래픽을 빼려면 운영 프로젝트만 본다(2절 — 키를 나눈다). 같은 프로젝트라면 `$lib = libitums-lynx` 필터로 다른 출처를 뺀다.

## 7. 한계

1. **실행마다 새 사용자** — 사용자 수 · 리텐션 · 코호트를 읽지 않는다. `identify`가 불리기 전까지.
2. **background 전환 flush 없음** — 전송 중이거나 재시도 대기 중인 이벤트는 앱이 죽으면 잃는다. 이벤트마다 곧장 보내 잃는 창을 이벤트 1건 · 요청 1회로 좁혔을 뿐이다. Lynx가 앱 생명주기 신호를 JS에 주지 않아 지금은 고칠 수 없다.
3. **오프라인 이벤트는 실행을 넘지 못한다** — 큐가 메모리뿐이다. 재시도(3회 · 3초) 안에 연결되지 않으면 버린다.
4. **GeoIP 없음 · 기기 · OS 속성 없음** — 나라별 · 플랫폼별 비교를 못 한다.
5. **옵트아웃 수단 없음** — 설정에 수집 끄기가 없다.
6. **화면 조회 · 앱 시작 이벤트 없음** — 퍼널의 분모가 진입 이벤트 · 유닛 열림에 한정된다.
7. **전송 실패는 앱 로그 한 줄로만 남는다** — 화면에 드러나지 않는다(의도).

⚠ 아래는 결정이 사용자 확인을 기다리는 항목이다(ADR-0029 「사용자 확인 필요」).

- 이벤트마다 곧장 보내기 · background flush 없음
- 번들 상한 상향(1,171,000 → 1,259,000 bytes)
- GeoIP를 끈 채 시작
- 약관 화면의 「수집한 정보는 … 콘텐츠를 보여 주는 데만 사용한다」 문구와 외부 분석 전송이 맞는지
- 프로젝트 키가 아직 없다 — 실제 수신은 아직 확인하지 않았다
- 이 PR만 main에 있는 동안 실행마다 새 사용자로 집계된다

## 8. 개인정보

보내지 않는 것.

- 대화 본문 · 답장 문구 · transcript · 음원
- 전화번호 · 인증 토큰 · 사용자 식별자
- 기기 모델 · OS 버전 · 화면 크기
- 위치(GeoIP를 끈다)

이벤트의 필드는 화면 계약이 타입으로 막는다 — 계약에 없는 필드는 컴파일되지 않는다. IP는 요청의 출발지로 PostHog에 닿는다. 저장하지 않으려면 2절의 「Discard client IP data」를 켠다.

## 9. 다음 후보

모두 이번 범위 밖이다.

- 화면 조회 이벤트 · 앱 시작 이벤트 — 퍼널의 분모를 넓힌다
- 로그인 뒤 `identify` — #149 · #150 뒤
- 호스트가 생명주기 신호를 보내게 해 background flush
- 오류 추적
