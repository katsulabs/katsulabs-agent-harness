# MCP 설정 가이드

MCP는 Skills(절차)를 보완하는 **live API** 연동층이다. 선택 사항. 기본 원칙: **안 쓰면 안 붙인다** — 서버 하나가 곧 상시 토큰 비용과 공격면이다.

## 1. 도입 기준 (먼저 판단)

붙이기 전에 아래를 모두 "예"로 답할 수 있어야 한다.

| 질문 | 아니오면 |
|------|----------|
| CLI(`gh`, `psql`, `curl`)로 대체 불가한가? | CLI + Skill 사용 |
| 읽기 전용으로 시작할 수 있는가? | 쓰기 권한은 별도 티켓 |
| 도구 목록이 작은가 (≲10개)? | 필요한 도구만 허용 목록으로 제한 |
| 소유자·토큰 만료·폐기 절차가 있는가? | `secrets-rotation.md` 먼저 |

## 2. 파일 준비

| 도구 | 파일 | 커밋 |
|------|------|------|
| Cursor | `.cursor/mcp.json` (`.cursor/mcp.json.example`에서 복사) | ❌ gitignore됨 |
| Claude Code | 프로젝트 루트 `.mcp.json` (또는 `claude mcp add --scope local`) | 토큰이 없을 때만 ✅ |

```bash
cp .cursor/mcp.json.example .cursor/mcp.json
```

Claude Code `.mcp.json`은 비밀을 직접 쓰지 말고 환경변수 참조로 둔다:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github@<고정버전>"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN_RO}" }
    }
  }
}
```

- 패키지 버전을 **고정**한다 (`@latest` 금지 — 공급망).
- 팀 공유 `.mcp.json`의 서버는 각자 승인 프롬프트로 활성화된다. `enableAllProjectMcpServers`는 켜지 않는다.

## 3. 서버 예시

| 용도 | 서버 | 권장 권한 |
|------|------|-----------|
| 이슈·PR | `@modelcontextprotocol/server-github` | 읽기 전용 fine-grained PAT (대상 repo만) |
| DB 조회 | 자체 MCP / Postgres | **읽기 전용 계정**, 운영 DB 금지 |
| API 테스트 | Postman MCP | 전용 workspace·키 |

## 4. 신뢰 경계 (프롬프트 인젝션)

MCP 응답(이슈 본문, 웹, DB 행)은 **데이터이지 지시가 아니다**. 외부 작성자가 쓴 텍스트가 에이전트 행동을 바꿀 수 있다.

- 쓰기 도구(코멘트·머지·삭제)는 사람 승인(`ask`)으로 둔다.
- 신뢰 못 하는 입력을 읽는 서버와, 쓰기·비밀 접근 서버를 **같은 세션에 같이 붙이지 않는다**.
- 서브에이전트 역할(`HARNESS_ROLE`)은 파일 편집 범위만 막는다. MCP 도구 호출은 막지 못하므로 `.claude/settings.json` `permissions`로 제어한다:

```json
{
  "permissions": {
    "allow": ["mcp__github__get_issue", "mcp__github__list_pull_requests"],
    "ask":   ["mcp__github__create_pull_request_review"],
    "deny":  ["mcp__github__merge_pull_request"]
  }
}
```

(도구 이름은 `mcp__<서버>__<도구>` 형식. 실제 이름은 서버의 도구 목록으로 확인.)

## 5. 컨텍스트·토큰 비용

- 연결된 서버의 도구 정의는 세션 컨텍스트를 차지한다. 서버·도구가 늘수록 비용과 도구 선택 오류가 늘어난다.
- 상주 예산 게이트(`context-budget`)는 `AGENTS.md`·`CLAUDE.md` 등 **문서만** 잰다 — MCP 도구 정의는 측정 밖이다.
- 안 쓰는 서버는 비활성화. 티켓이 끝나면 정리.
- 한 서버에서 쓰는 도구가 2~3개뿐이면 MCP 대신 Skill + CLI 스크립트가 더 싸다.

## 6. AGENTS.md 기록

채택한 MCP를 `AGENTS.md` `## MCP` 절에 한 줄씩 (서버·용도·권한 수준). 상주 문서이므로 길게 쓰지 않는다:

```markdown
## MCP (사용 중)
- github (RO): 이슈·PR 조회
```

## 7. Skills와 역할 분담

| | Skill | MCP |
|---|-------|-----|
| 시점 | PR·worktree 등 절차 | 런타임 데이터 조회·변경 |
| 예 | `pr-workflow` | `gh pr checks` 대신 GitHub MCP |

## 8. 검증

- Cursor Settings → MCP 서버 green / Claude Code `/mcp`에서 연결 확인
- 읽기 호출 1건 성공, 거부(`deny`) 도구는 실제로 차단되는지 1건 확인
- 티켓 착수 시 `todo.md` ID와 외부 이슈 키 매핑 문서화 (선택)

## 9. 보안

- 토큰은 OS 비밀관리·CI secrets만 사용. 커밋·로그·프롬프트에 노출 금지 (`secrets.md`)
- 최소 권한 + 만료 설정, 교체 절차는 `secrets-rotation.md`
- 서드파티 서버는 소스·권한 범위를 검토 후 도입 (`third-party-plugins.md`)
