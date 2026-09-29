# 사용자 이벤트 분석

Duru 앱의 사용 데이터를 PostHog로 모아 **무엇을 알고 싶은지 · 무엇을 알아냈는지** 남기는 곳이다.

## 지금 상태

| 항목 | 상태 |
|---|---|
| 수집 | 2026-09-29 main에 머지(#152 · #155 · #156). 운영 앱은 키와 `PUBLIC_ANALYTICS_ENVIRONMENT=production`을 넣은 배포부터 보낸다 — 그전까지 운영 이벤트 0건 |
| 수신 확인 | 2026-09-29 시뮬레이터에서 실제 키로 확인(응답 200) |
| 사용자 식별 | 로그인한 사용자는 식별된다(2026-09-29, #160). 로그인 전 구간은 여전히 실행마다 새 사람이다 ([한계](Analytics-Limits)) |
| 대시보드 | [Duru 제품 분석](https://us.posthog.com/project/632540/dashboard/2147914) — 인사이트 12개. 질문과 인사이트 이름의 대응은 [분석 질문](Analytics-Questions)의 표에 있다. 운영 이벤트가 들어오기 전까지 비어 있다 |

## 페이지

| 페이지 | 무엇이 있나 | 누가 읽나 |
|---|---|---|
| [분석 질문](Analytics-Questions) | 알고 싶은 질문과 PostHog에서 보는 법 | 분석하는 사람 |
| [분석 기록](Analytics-Records) | 돌려 본 분석의 결과 모음 | 모두 |
| [이벤트 사전](Analytics-Events) | 앱이 보내는 이벤트 23개 | 분석 · 개발 |
| [한계](Analytics-Limits) | 지금 믿으면 안 되는 수치, 결정 대기 | 모두 |
| [설정 · 운영](Analytics-Setup) | 키 설정, 개발 · 운영 분리, 확인 이력 | 개발 |

## 처음이라면

1. [한계](Analytics-Limits)를 먼저 읽는다 — 지금은 사용자 수 · 리텐션을 믿을 수 없다.
2. [분석 질문](Analytics-Questions)에서 답하려는 질문을 고른다.
3. 분석을 돌렸으면 [분석 기록](Analytics-Records)에 남긴다.

## 규칙

- 이벤트 이름과 값의 정본은 저장소 코드다. 이 위키와 다르면 코드가 맞다.
- 앱에 이벤트가 늘거나 줄면 **같은 PR에서** [이벤트 사전](Analytics-Events)을 고친다.
- 결정 배경은 저장소 `docs/adr/0029-product-analytics-posthog.md`에 있다.
