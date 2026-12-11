# notion-multi-workspace

**Claude Code에서 Notion 워크스페이스 여러 개를 동시에 쓰게 해주는 플러그인입니다.**

공식 Notion 커넥터는 한 번에 워크스페이스 하나만 연결됩니다. 회사와 개인, 팀, 스터디, 클라이언트별로 노션을 나눠 쓰면 오갈 때마다 연결을 끊고 다시 인증해야 합니다.
`notion-router`는 워크스페이스마다 Notion MCP 서버를 하나씩 붙이고, 요청이 들어올 때마다 어느 워크스페이스로 보낼지 자동으로 골라줍니다. 워크스페이스 개수에는 제한이 없습니다.

```
"스터디 모임에 이번 주 발표 자료 정리해줘"  → 스터디 모임
"A사 요구사항 문서 찾아줘"                  → 클라이언트 A
"Redis 관련 문서 다 찾아줘"                 → 전부 검색해서 [개인] / [스터디 모임] / [클라이언트 A]로 나눠서 보여줌
```

> ⚠️ **Claude Code 전용입니다.** claude.ai 웹에서는 Notion 커넥터를 두 개 추가할 수 없어서 이 방식이 동작하지 않습니다.

## 설치

외부 도구 없이 Claude Code 기본 기능만 사용합니다.

**Claude Code 세션 안에서:**

```
/plugin marketplace add Jeric1223/notion-multi-workspace
/plugin install notion-router@notion-multi-workspace
```

**또는 터미널에서:**

```bash
claude plugin marketplace add Jeric1223/notion-multi-workspace
claude plugin install notion-router@notion-multi-workspace
```

## 처음 설정

```
/notion-router:notion-setup
```

또는 그냥 "노션 연결해줘"라고 말해도 됩니다. 설정이 없으면 Claude가 알아서 셋업부터 시작합니다.

사용자가 할 일은 세 가지뿐입니다.

1. **질문 하나에 답하기**: "노션 워크스페이스를 총 몇 개 쓰세요?"
2. **재시작 한 번**: `/exit` → `claude` → "노션 연결 계속"
3. **워크스페이스마다 승인 클릭**: Claude가 주는 링크를 열고, Notion 동의 화면에서 **연결할 워크스페이스를 골라** 승인합니다.

나머지는 Claude가 처리합니다. 서버마다 실제로 어느 워크스페이스에 붙었는지 확인하고, 워크스페이스 이름과 사용자가 만든 페이지 제목을 보고 부르는 이름과 주제를 채워서 `~/.config/notion-router/workspaces.json`에 저장합니다. 마지막에 표로 보여주므로, 바꾸고 싶은 것이 있으면 말로 요청하면 됩니다.

- 다른 Notion 계정(예: 회사 이메일)에 있는 워크스페이스라면, 승인하기 전에 브라우저에서 그 계정으로 먼저 로그인하세요. 동의 화면에는 로그인한 계정의 워크스페이스만 보입니다.
- claude.ai의 Notion 커넥터를 쓰고 있었다면, Claude Code에서는 이 플러그인의 서버가 같은 주소를 쓰기 때문에 커넥터가 자동으로 가려집니다. 그 워크스페이스도 서버를 하나 따로 붙이면 됩니다. claude.ai 웹에는 영향이 없습니다.

이후에 워크스페이스를 추가하거나 빼고 싶을 때도 "노션 하나 더 연결해줘"처럼 말하거나 `/notion-router:notion-setup`을 실행하면 됩니다.

## 라우팅 규칙

설정 파일 예시는 [`examples/workspaces.example.json`](examples/workspaces.example.json)에 있습니다.

| 필드 | 의미 |
|---|---|
| `server` | MCP 서버 이름 (`claude mcp list`에 보이는 이름) |
| `label` | 화면에 보여줄 이름 |
| `aliases` | 이 워크스페이스를 부르는 말 ("스터디", "A사") |
| `use_for` | 이 워크스페이스에 속하는 주제 |
| `default` | 아무것도 맞지 않을 때 쓸 워크스페이스 (`null` 가능) |
| `ambiguous` | 애매한 읽기 요청을 `search_all`(전부 검색)할지 `ask`(물어보기)할지 |

워크스페이스를 고르는 순서는 다음과 같습니다.
**이름을 직접 말함 → Notion 링크/ID → 주제 매칭 → default → 애매하면 전부 검색(읽기) 또는 질문(쓰기)**

쓰기 작업은 항상 대상 워크스페이스를 먼저 밝히고 한 곳에만 씁니다. 사용자가 요청하지 않으면 워크스페이스 사이에 내용을 복사하지 않습니다.

## 알려진 제약

- **OAuth 세션 재사용**: 같은 Notion URL로 서버를 두 개 붙이면, 브라우저에 남은 세션 때문에 둘 다 같은 워크스페이스로 연결될 수 있습니다. 셋업의 확인 단계에서 이를 잡아내고, 계속 해결되지 않으면 [토큰 인증](plugins/notion-router/skills/notion-setup/references/token-auth.md)으로 바꾸도록 안내합니다. 호스팅 서버용 MCP 토큰은 Business/Enterprise 플랜의 워크스페이스 owner만 만들 수 있고, 그 외에는 로컬 서버와 integration token을 써야 합니다.
- **조직 정책**: 워크스페이스 관리자가 외부 AI 연동을 막아뒀다면 인증 단계에서 실패합니다. 이 경우 관리자 승인이 필요합니다.
- **토큰은 채팅에 붙여넣지 마세요.** 토큰 방식을 쓸 때는 셸 프로필의 환경변수에만 넣으세요.

## 삭제

```bash
claude plugin uninstall notion-router
claude mcp remove notion-1 --scope user         # 워크스페이스 서버마다
rm -rf ~/.config/notion-router
```

## 구조

```
notion-multi-workspace/
├── .claude-plugin/marketplace.json        # 이 repo를 플러그인 마켓플레이스로 등록
├── examples/workspaces.example.json       # 라우팅 설정 예시
└── plugins/notion-router/
    ├── .claude-plugin/plugin.json
    └── skills/
        ├── notion-route/SKILL.md          # Notion 요청마다 워크스페이스 선택 (자동)
        └── notion-setup/
            ├── SKILL.md                   # /notion-router:notion-setup — 연결 추가/검증/설정 저장
            └── references/token-auth.md   # OAuth가 꼬일 때 토큰 인증으로 전환
```

## 개발

```bash
claude plugin validate .                         # 마켓플레이스 + 플러그인 검증
claude plugin marketplace add ./                 # 로컬에서 설치 테스트
claude plugin install notion-router@notion-multi-workspace
```

수정한 뒤에는 세션에서 `/reload-plugins`를 실행하면 반영됩니다.

## License

[MIT](LICENSE)
