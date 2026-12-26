# TODO

## 활성

| 티켓 | 상태 | DoD |
|------|------|-----|
| TB-011 | 진행 | harness-smoke: main 푸시 CI에서 verify-dispatch 건너뜀 (머지 직후 harness-gate test 실패 해소) |
| TB-010 | 진행 | llm-eval을 katsulabs-llm로 전환(ANTHROPIC_BASE_URL + secret FAILURE_API_KEY), 키 누락 가드, run-llm-ci stderr·오류 출력 |
| TB-001 | 진행 | (예시) 첫 티켓 — `first-ticket.md` 따라 DoD를 적는다 |

## 완료

| 티켓 | DoD |
|------|-----|
| TB-009 | 가드 역할 범위에 `sample/**` 추가 — HARNESS_ROLE로 sample 편집 가능 |
| TB-008 | E2E 연습: users 목록 `q` 검색 — Contract→Backend, handoff·eval 완주 |
| TB-007 | MCP 가이드 보강 — 도입 기준·신뢰 경계·권한·토큰 비용 |
| TB-006 | LLM eval A/B(`--ab`/`--bare`) — 컨텍스트 유무 효과 측정 |
| TB-005 | Claude 권한(deny/ask) 추가 + 가드 차단 감사 로그(JSONL) |
| TB-004 | AGENTS.md 프로젝트 정보 채움 |
| TB-003 | README에 한계 명시 — LLM 실호출 미검증·플랫폼 범위 |

## 보류

| 항목 | 비고 |
|------|------|
