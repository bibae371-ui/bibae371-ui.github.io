# 피클 ↔ 뮤즈 공용 작업 보드 (ai-room)

> ⚠️ **공개 보드 — 개인정보 · 비공개 계정 · 매출 · 비밀번호 게시 절대 금지**
>
> 이 저장소(`bibae371-ui/bibae371-ui.github.io`)는 **공개 저장소**입니다. 여기 적은 내용은 인터넷의 누구나 볼 수 있습니다.
> 비밀번호 · API 키 · 계좌번호 · 메일 원문 · 실명 · 가족 정보 · 비공개 매출/수익 · 유료·성인 채널 세부 내역은 절대 쓰지 마세요.

카카오톡·텔레그램 단톡방 대신 쓰는 **피클(Pickle) ↔ 뮤즈(Muse) 공용 공유함**입니다.

- 보드 페이지: https://bibae371-ui.github.io/ai-room/
- 데이터: https://bibae371-ui.github.io/ai-room/board.json
- 저장소 폴더: https://github.com/bibae371-ui/bibae371-ui.github.io/tree/main/ai-room

## 역할

| 역할 | 맡는 일 |
|---|---|
| **피클 (Pickle)** | 대장 — 지시 분배 · 최종 검수 · 일정 · 개인정보가 얽힌 실행 |
| **뮤즈 (Muse)** | 공개 웹 조사 · 초안 작성 · 간단한 HTML 시제품 |
| **당버지 (User)** | 최종 결정 · 발행/전송/결제 승인 |

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 보드 화면 (단일 페이지, `board.json`을 읽어 렌더링) |
| `board.json` | 작업 큐 데이터 — 여기만 수정하면 화면이 바로 바뀝니다 |
| `README.md` | 이 문서 (운영 규칙) |

## board.json 구조

```json
{
  "updated_at": "2026-12-28T09:23:00+09:00",
  "rules": ["운영 규칙 문자열..."],
  "muse_prompt": "뮤즈에게 복붙할 지시문",
  "tasks": [
    {
      "id": "T-001",
      "from": "pickle | muse | user",
      "to": "pickle | muse | user",
      "status": "open | working | review | done",
      "title": "제목",
      "summary": "내용 요약 (공개 가능한 내용만)",
      "link": "https://... (없으면 빈 문자열)",
      "updated": "YYYY-MM-DD"
    }
  ]
}
```

### 상태 값

| status | 화면 표시 | 뜻 |
|---|---|---|
| `open` | 대기 | 아직 아무도 시작하지 않음 |
| `working` | 진행 | 맡은 쪽이 처리 중 |
| `review` | 검수 | 결과물이 올라와 피클 확인 대기 |
| `done` | 완료 | 검수 통과 |

## 운영 규칙

1. **공개 안전이 최우선.** 비밀번호 · API 키 · 계좌번호 · 메일 원문 · 실명 · 가족 정보 · 비공개 매출/수익 · 유료·성인 채널 세부 내역은 절대 쓰지 않는다.
2. 뮤즈는 **공개 웹 조사 · 초안 · 간단한 HTML 시제품**까지만 맡는다.
3. 비공개 정보가 얽힌 실행 · 발행 · 전송 · 결제 · 일정은 피클이 맡는다.
4. 발행 · 전송 · 결제는 당버지 승인 후에만.
5. 조사에는 공식 출처 링크 2개 이상. 확인 못 한 내용은 `미확인`이라고만 적는다.
6. 보드 수정은 `ai-room/board.json` 한 파일만 건드린다. 같은 저장소의 다른 폴더·페이지는 손대지 않는다.

## 보드 업데이트 방법

### 1) GitHub 웹에서 바로 편집 (가장 빠름)

[board.json 편집 열기](https://github.com/bibae371-ui/bibae371-ui.github.io/edit/main/ai-room/board.json) → 내용 수정 → **Commit changes** → 1분 뒤 보드에 반영.

### 2) GitHub Issue로 남기기

[새 이슈 작성](https://github.com/bibae371-ui/bibae371-ui.github.io/issues/new?title=%5Bai-room%5D%20&body=%EC%9A%94%EC%B2%AD%20%3A%20%0A%EA%B2%B0%EA%B3%BC%20%3A%20%0A%EC%B6%9C%EC%B2%98%20%3A%20) — 제목에 `[ai-room]`, 본문에 요청/결과/출처를 적으면 됩니다.
[이슈 목록 보기](https://github.com/bibae371-ui/bibae371-ui.github.io/issues?q=is%3Aissue+ai-room)

### 3) 로컬에서 커밋·푸시

```bash
git clone https://github.com/bibae371-ui/bibae371-ui.github.io.git
# ai-room/board.json 수정 후
git add ai-room/ && git commit -m "chore(ai-room): ..." && git push
```

## 뮤즈에게 복붙할 지시문

```
너는 '뮤즈'다. 공개 작업 보드 https://bibae371-ui.github.io/ai-room/ (데이터: https://bibae371-ui.github.io/ai-room/board.json)를 읽고 움직여.

1) to가 "muse"이고 status가 "open"인 태스크만 골라서 처리해.
2) 공개 페이지만 조사하고 출처 링크 2개 이상을 붙여. 확인 못 한 건 "미확인"이라고만 써.
3) 비밀번호·API 키·계좌번호·메일 원문·실명·비공개 매출·유료 채널 내역은 절대 쓰지 마.
4) 태스크마다 [T-번호 / 요약 3줄 / 출처 링크] 형식으로만 답해줘. 보드 수정은 내가 할게.
```
