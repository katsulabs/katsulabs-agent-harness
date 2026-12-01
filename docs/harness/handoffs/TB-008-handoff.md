---
ticket: TB-008
from: Contract
to: [Backend]
status: ready
breaking: false
---

## API 변경
- `GET /api/users` — 선택 쿼리 `q` 추가 (이름 부분 일치, 대소문자 무시). 200만 반환, 불일치 시 빈 `items`

## DTO
```json
{ "id": "uuid", "name": "string", "email": "string" }
```

## DB
- migration: none · additive only · rollback: n/a

## Backend TODO
- [ ] `listUsers`에 `q` 필터 적용 후 페이지네이션 (필터 → 슬라이스 순서)
- [ ] 테스트: 부분 일치·대소문자·무일치·`q`+페이지

## Frontend TODO
- [ ] 없음 (범위 밖)

## Breaking change
없음 / none
