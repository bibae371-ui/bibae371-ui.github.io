# 🛒 쿠팡 실시간 핫딜 스토어프론트

쿠팡 파트너스 OpenAPI로 수집한 실시간 핫딜을 보여주는 정적 페이지입니다.
GitHub Pages(`https://bibae371-ui.github.io/hotdeal/`)에 올리면 그대로 동작합니다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 페이지 본체. `./data.json`을 읽어 카드 렌더링 (검색·카테고리 필터) |
| `data.json` | 수집 결과. `updated_at`, `count`, `categories`, `items` |

## 데이터 갱신

```bash
export COUPANG_ACCESS_KEY=...      # 절대 파일에 저장하지 않습니다
export COUPANG_SECRET_KEY=...
python3 work/coupang_hotdeal/update_hotdeal.py
```

- 호출: 골드박스 1회 + 베스트카테고리 6회 = 실행당 **7회** (시간당 30회 제한 안전)
- 호출 간 1초 대기, 카테고리별 `rCode != 0`이면 그 카테고리만 건너뜀
- `productId` 기준 중복 제거, 골드박스 상품은 `goldbox: true` 유지
- 이미지 주소는 용량이 큰 원본 대신 `thumbnail.coupangcdn.com/.../492x492ex/...`로 변환해 저장

## data.json 구조

```json
{
  "updated_at": "2026-12-14T01:43:00+09:00",
  "updated_at_display": "2026.12.14 01:43",
  "count": 138,
  "categories": [{"label": "골드박스 특가", "count": 25, "id": "goldbox"}],
  "items": [{
    "productId": "9039379842",
    "productName": "…",
    "productPrice": 14690,
    "productImage": "https://thumbnail.coupangcdn.com/...",
    "productUrl": "https://link.coupang.com/re/AFFSDP?...",
    "categoryName": "뷰티",
    "keyword": "Gold box",
    "rank": 1,
    "isRocket": true,
    "isFreeShipping": false,
    "goldbox": true,
    "cat": "골드박스 특가"
  }]
}
```

## 필터

`categories[].label` 값이 그대로 필터 pill이 됩니다. 라벨은 응답의 `categoryName`
최빈값에서 자동으로 뽑고(예: 1012 → `로켓프레시` → `신선식품`), 상품이 없으면
`update_hotdeal.py`의 예비 라벨을 씁니다. 카테고리를 바꾸려면 `CATEGORIES` 목록을 수정하세요.

## 배포

`work_pages/` 저장소(`bibae371-ui/bibae371-ui.github.io`)에 이 폴더를 커밋·푸시하면
`/hotdeal/` 경로로 게시됩니다. 상대경로(`./data.json`)를 쓰므로 하위 경로에서 그대로 동작합니다.

## 주의

- 쿠팡 파트너스 필수 문구가 푸터에 고정되어 있습니다. 문구를 지우지 마세요.
- 가격·재고는 수집 시점 기준이며 실제 결제 가격과 다를 수 있습니다.
