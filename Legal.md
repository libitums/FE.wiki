# 개인정보처리방침 · 이용약관

App Store에 올리려면 **개인정보처리방침 URL이 필수**다(App Store Connect → 앱 정보 → Privacy Policy URL, 앱 안에서도 닿아야 함).
이용약관(EULA)은 필수가 아니다 — 따로 두지 않으면 Apple 표준 EULA가 적용된다. 이 앱은 계정 · 유료 재화(젬)가 있으니 자체 약관을 두는 편이 낫다.

> ⚠ **법률 자문이 아니다.** 코드와 문서에서 확인한 사실로 쓴 초안이다. 게시 전에 변호사(또는 개인정보 전문가)에게 한 번 보이는 것을 권한다.
> 사실 확인 기준: 2026-09-30 `main`(c46ce62) + `feat/ui-language-catalog`.

## 페이지

| 페이지 | 무엇 | 어디에 |
|---|---|---|
| [Privacy Policy (draft)](Legal-Privacy-Policy) | 영어 개인정보처리방침 초안 | **게시됨** — [Notion](https://gregarious-pharaoh-bb6.notion.site/DURU-Privacy-Policy-3eb0c2540c01802cad91cc0430552402) (2026-09-30) |
| [Terms of Use (draft)](Legal-Terms-of-Use) | 영어 이용약관 초안 | **게시됨** — [Notion](https://gregarious-pharaoh-bb6.notion.site/DURU-Term-of-Use-3eb0c2540c0180ef9072f0b447b3b468) (2026-09-30) |
| [검토 결과](Legal-Review) | 앱 안 약관 화면 영어 초안의 검토 · 심사 전에 막힐 것 | 개발 |

## 게시 전에 채울 자리

⟨2026-09-30⟩ 운영자 · 최소 연령 · 보호책임자 · 위치 · 보존 기간 · 관할은 채웠다. 남은 것은 **효력일 · 문의 이메일 · 방침 URL · 방침 5절(계정 삭제)** 이다. 운영자 · 보호책임자로 이름을 올리는 계정 소유자의 동의를 게시 전에 받는다.

두 초안의 `[대괄호]`는 사실이 없어 비워 둔 자리다.

| 자리 | 무엇을 넣나 |
|---|---|
| `[Operator]` | 운영 주체 — 개인이면 이름, 팀이면 팀 이름. 개발자 계정이 개인 계정(ADR-0028)이라 App Store에 보이는 판매자 이름과 맞춘다 |
| `[Contact email]` | 문의 · 삭제 요청을 받는 이메일 |
| `[Effective date]` | 게시일 |
| `[Privacy officer]` | 개인정보 보호책임자(한국 개인정보 보호법) — 개인이면 본인 |
| `[Minimum age]` | 권장 14세 — 한국은 14세 미만 가입에 법정대리인 동의가 필요하다 |

## 호스팅 뒤 할 일

- [x] Notion 페이지를 공개했다(2026-09-30).
  - Privacy Policy: https://gregarious-pharaoh-bb6.notion.site/DURU-Privacy-Policy-3eb0c2540c01802cad91cc0430552402
  - Terms of Use: https://gregarious-pharaoh-bb6.notion.site/DURU-Term-of-Use-3eb0c2540c0180ef9072f0b447b3b468
- [ ] 방침 URL을 App Store Connect(앱 정보 → 개인정보 처리방침 URL) · Google OAuth 동의 화면 · Meta 앱 설정(개인정보처리방침 URL · 데이터 삭제 안내 URL)에 넣는다.
- [ ] 약관 URL을 App Store Connect 앱 설명 또는 EULA 칸에 넣는다.
- [ ] 위키 초안과 Notion 본문이 다르면 Notion이 정본이다 — 고칠 때 둘 다 고친다.
- [ ] 앱 안에서 닿게 한다 — 지금 로그인 화면의 「User Agreement & Privacy Policy」는 링크가 없고, 설정의 「Privacy and terms」는 자리표 본문이다. 외부 링크를 여는 수단도 없다([검토 결과](Legal-Review) B2).
- [ ] App Store 개인정보 라벨(App Privacy)을 [검토 결과](Legal-Review)의 표대로 채운다.
- [ ] 수집 항목이 바뀌면(학습 기록 서버 저장, 결제, 푸시 등) 방침을 고치고 효력일을 바꾼다.
