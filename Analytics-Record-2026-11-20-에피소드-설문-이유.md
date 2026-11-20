# 에피소드 설문 1 ~ 3점 이유 — 2026-11-20

> **한 줄 결론** — 체크리스트를 넣자 1 ~ 3점의 41%가 이유를 남겼다(넣기 전 글 응답 0건). **튜토리얼이 「이해하기 어렵다 · 너무 어렵다」가 가장 많다(이유를 고른 응답의 57%).** 그런데 「너무 쉽다」도 23%라, 실력이 다른 두 무리가 같은 튜토리얼을 받고 있다.

운영 `public.feedback`(`kind = 'episode'`) · 2026-11-17 17:47 UTC(첫 이유 응답) ~ 2026-11-20 06:00 UTC · 이유 체크리스트는 [#485](https://github.com/libitums/FE/pull/485)(ADR-0036)부터, Android 1.4.1 빌드 22 이후 · iOS 1.1.1 빌드 24 이후.

---

## 1. 얼마나 남기나

| | 수 |
|---|--:|
| 에피소드 설문 응답 (11-17 이후) | 847 |
| 그중 1 ~ 3점 | 319 |
| **이유를 고른 응답** | **132 (1 ~ 3점의 41%)** |
| 「Other」 글을 남긴 응답 | 6 |

- 체크리스트를 넣기 전에는 1 ~ 3점 455건 중 글을 남긴 응답이 0건이었다. 고르기만 하면 되니 이유가 모인다.
- 지금까지 이유 응답은 **모두 튜토리얼(u00)** 설문이다. 평균 별점은 2.39다. 다른 에피소드 설문은 아직 체크리스트 빌드 사용자에게 닿지 않았다.

---

## 2. 고른 이유

여러 개를 고를 수 있다. 132건에서 이유 178개가 나왔다.

| 이유 | 수 | 응답 대비 |
|---|--:|--:|
| Hard to understand (`unclear`) | 43 | 33% |
| Too hard (`too-hard`) | 32 | 24% |
| Too easy (`too-easy`) | 31 | 23% |
| Audio problems (`audio`) | 19 | 14% |
| Other (`other`) | 18 | 14% |
| Translation issues (`translation`) | 16 | 12% |
| Too long (`too-long`) | 10 | 8% |
| Got stuck or bug (`stuck`) | 9 | 7% |

「이해하기 어렵다」나 「너무 어렵다」 가운데 하나라도 고른 응답은 **75건(57%)**이다.

**별점별**

| 별점 | 응답 | 어려움 · 이해 안 됨 | 너무 쉬움 | 소리 |
|---|--:|--:|--:|--:|
| 1 | 14 | 9 | 3 | 0 |
| 2 | 53 | 28 | 8 | 7 |
| 3 | 65 | 26 | **20** | 12 |

「너무 쉬움」은 주로 3점에서 나온다. 낮게 줬다기보다 「지루하다」에 가깝다.

**나라별** (응답 5건 이상)

| 나라 | 응답 | 어려움 · 이해 안 됨 | 너무 쉬움 | 소리 |
|---|--:|--:|--:|--:|
| 인도 IN | 34 | 17 | 5 | **8** |
| 인도네시아 ID | 33 | 13 | **9** | 6 |
| 필리핀 PH | 27 | **17** | 6 | 3 |
| 콜롬비아 CO | 8 | 3 | 3 | 0 |
| 멕시코 MX | 7 | 1 | 3 | 1 |
| 브라질 BR | 5 | 5 | 0 | 0 |
| 아르헨티나 AR | 5 | 2 | 1 | 0 |

인도는 소리 문제가 상대적으로 많다. Android 음성 인식 · 재생 문제와 겹쳐 보인다. 필리핀은 「어려움 · 이해 안 됨」이 응답의 63%다.

**「Other」 글** (6건, 원문 요지)
- 한글을 못 읽겠다 (인니어 2건)
- 번역이 딱 맞지 않는 문장이 있다. 쓰기를 이해하게 문법 레슨이 있으면 좋겠다 (스페인어)
- 글자를 조금 더 설명해 달라 (스페인어)
- 말할 수 있는 곳이 있으면 좋겠다 (영어)
- 말하면 발음을 고쳐 주는 기능이 있어야 한다 (스페인어)

---

## 3. 읽는 법

1. **튜토리얼이 한글을 처음 보는 사람에게 버겁다.**
   - 「이해 안 됨 · 어려움」이 57%다. Other 글에도 「한글을 못 읽겠다 · 글자를 설명해 달라」가 반복된다.
   - [iOS 1.2.0 QA](QA-2026-11-20-iOS-1.2.0)에서 찾은 레슨 2 문제와 같은 방향이다. 로마자로 답이 드러나고, 틀려도 정답 · 뜻을 보여 주지 않았다.
   - 이 두 문제는 [#520](https://github.com/libitums/FE/pull/520)(2026-11-20 머지)에서 고쳤다. 다음 판이 나간 뒤 이 비율이 줄었는지 다시 본다.
2. **같은 튜토리얼이 어떤 사람에게는 너무 쉽다(23%).**
   - 한국어를 조금 아는 사람은 지루해서 3점을 준다.
   - 실력에 따라 튜토리얼을 짧게 가거나 건너뛰는 길을 생각해 볼 만하다. 진입 때 「한글을 읽을 수 있나요?」를 묻는 방안이 있다.
3. **소리 문제(14%)** — 인도 · 인도네시아에서 많다. Android 음성 인식 대체 수정과 묶어서 본다.
4. **기능 요청** — 말하기 연습 · 발음 교정 요청이 있다. 채팅 · 음성 기능 안내가 튜토리얼에서 보이지 않는다는 뜻일 수도 있다.

**다음 할 일**
- 다음 판(#520 포함)이 나가고 1주 뒤, 같은 질의로 「어려움 · 이해 안 됨」 비율을 다시 잰다.
- 한글 기초(자모) 안내 · 「한글을 읽을 수 있나요?」 분기를 시안으로 만든다.
- 에피소드 1 이후 설문에 이유가 쌓이면 에피소드별로 나눠 본다.

<details>
<summary><b>어떻게 셌나</b></summary>

```sql
-- 이유 응답 · 이유별 수
select r as reason, count(*) as n
from public.feedback, unnest(string_to_array(context->>'reasons', ',')) as r
where kind = 'episode' and context ? 'reasons'
group by r order by n desc;

-- 별점 · 나라별 (learner_profiles.country_code)
with f as (
  select f.rating, coalesce(p.country_code, '?') as cc,
         string_to_array(f.context->>'reasons', ',') as rs
  from public.feedback f
  left join public.learner_profiles p on p.user_id = f.user_id
  where f.kind = 'episode' and f.context ? 'reasons')
select rating, count(*),
  sum(case when 'too-hard' = any(rs) or 'unclear' = any(rs) then 1 else 0 end) as hard_or_unclear,
  sum(case when 'too-easy' = any(rs) then 1 else 0 end) as too_easy,
  sum(case when 'audio' = any(rs) then 1 else 0 end) as audio
from f group by rating;
```

- 이유는 `submit_feedback`의 `p_context.reasons`(id를 `,`로 이음)로 들어온다. 이유를 하나도 고르지 않고 닫은 응답은 `reasons` 키가 없다.
- PostHog `episode_survey_answered.reasons`에도 같은 값이 있다(없으면 `""`).
- 시험 계정을 따로 빼지 않았다. 나라가 없는 응답(`?`)은 나라별 표에서 뺐다.

</details>
