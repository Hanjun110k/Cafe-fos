# 가족 아침 브리핑 페이지

횡성 가족에게 매일 아침 보여 주는 브리핑 페이지입니다.

- 페이지: `morning.html` → https://hanjun110k.github.io/Cafe-fos/morning.html
- 내용: `morning-data.json` (이 파일만 갈아끼우면 페이지 내용이 바뀝니다)

## 매일 아침 업데이트 방법

1. `morning-data.json` 을 아래 구조대로 새 값으로 채웁니다. `updated_at` 은 그날 아침 시각(예: `2026-12-16T08:00:00+09:00`).
2. `main` 브랜치에 커밋·푸시합니다. GitHub Pages가 1분 안에 새 파일을 내보냅니다.
3. 페이지는 열 때마다 `morning-data.json` 을 새로 받아 그리므로, 가족은 링크를 새로고침하면 새 내용을 봅니다.

## 구조

```json
{
  "updated_at": "2026-12-16T08:00:00+09:00",
  "date_label": "2026년 12월 16일 수요일",
  "weather": {
    "now": {"temp": 3, "feels": 1, "condition": "비", "humidity": 88, "wind": "남서풍 6km/h"},
    "high": 7, "low": 3, "sky": "비", "precip": 90,
    "sunrise": "07:35", "sunset": "17:11",
    "comment": "한 줄 요약",
    "dust": {"station": "횡성읍 측정소", "observed": "08:00",
             "pm10": 12, "pm10_grade": "좋음", "pm25": 7, "pm25_grade": "좋음", "comment": ""},
    "tomorrow": {"date": "12/17 (목)", "condition": "비", "low": 0, "high": 5, "precip": 93, "comment": ""},
    "dayafter": {"date": "12/18 (금)", "condition": "맑음", "low": -3, "high": 3, "precip": 0, "comment": ""}
  },
  "news": [
    {"title": "제목", "summary": "한 줄 핵심 요약", "source": "연합뉴스 12/16"}
  ],
  "fx": {
    "rate": "1,344.4", "unit": "원", "change": 22.1, "direction": "up",
    "percent": "+1.67", "previous": "1,322.3", "base_rate": "1,341.70", "comment": ""
  },
  "traffic": {
    "as_of": "08:00",
    "items": [
      {"road": "영동고속도로", "badge": "원활", "status": "한 줄 상태",
       "detail": "구간별 속도", "incident": "사고·통제 없음"}
    ],
    "comment": ""
  },
  "fuel": {
    "as_of": "오피넷 2026-12-16 공시",
    "diesel": [{"rank": 1, "name": "주유소명", "brand": "상표", "price": "1,759",
                "address": "안흥면 영동고속도로 153-1", "phone": "033-000-0000"}],
    "diesel_avg": "1,842.3", "diesel_extra": "",
    "kerosene": [{"rank": 1, "name": "주유소명", "brand": "상표", "price": "1,420",
                  "address": "횡성읍 한우로 323", "phone": "033-000-0000"}],
    "kerosene_avg": "1,484.8", "kerosene_extra": "",
    "comment": ""
  },
  "footer_note": "이 페이지는 매일 아침 8시에 새 내용으로 바뀝니다."
}
```

- `direction` 은 `up` 이면 빨간 ▲, `down` 이면 초록 ▼로 표시됩니다.
- `badge` 는 `원활` / `주의` / `정체` 를 씁니다.
- `news` 는 4~5개, `fuel.diesel`·`fuel.kerosene` 은 각 3곳을 권장합니다.
- 자료 출처: 날씨 Apple Weather(Apple WeatherKit), 미세먼지 AirKorea, 유가 오피넷(한국석유공사), 도로 로드플러스(한국도로공사).

## 파일

- `morning.html` — 페이지 본체(디자인·렌더링). 내용은 `morning-data.json` 에서 읽습니다.
- `morning-data.json` — 그날의 브리핑 데이터.
- `index.html`, `drinks.html` — 카페 포스·음료 계수기 페이지(건드리지 마세요).
