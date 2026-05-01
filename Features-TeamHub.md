# TeamHub — multi-agent orchestration

[日本語](#日本語) · [English](#english)

---

## 日本語

TeamHub は vibe-editor の中核機能で、**複数の Claude Code / Codex を 1 ウィンドウから指揮する** 仕組みです。v1.3 で固定ロール制を捨て、Leader が動的にワーカーを採用するモデルに刷新されました。

### Dynamic Team とは

- 1 人の **Leader** (Claude Code または Codex) を **Dynamic Team** プリセットからワンクリック起動
- 自然言語でゴールを伝える
- Leader が `team_recruit(role_definition=…)` を呼んで必要な数のワーカーを生成。テスター・認証専門家・マイグレーション監査担当 — その場で設計して採用する
- 大量採用用の **HR メタロール** も用意
- 振る舞いとツールドキュメントは **`vibe-team` Skill** に集約され、`.claude/skills/vibe-team/SKILL.md` に自動インストール。Claude が説明文ベースで自動ロードするので、ユーザーがプロトコルを暗記する必要はない

### リアルタイム配送 (polling 不要)

Leader が `team_send("worker-3", "rebase onto main")` を呼ぶと、メッセージは **そのワーカーの入力プロンプトに直接 inject** されます。

実装は `src-tauri/src/team_hub/`:

```
 ┌────── Rust ホスト ────────────────────┐
 │  TeamHub                              │
 │   ├─ TCP JSON-RPC on 127.0.0.1:rand   │
 │   ├─ 24-byte auth token               │
 │   ├─ agentId → pty レジストリ          │
 │   └─ team_send → bracketed-paste      │
 │                pty.write inject       │
 └───────────────────────────────────────┘
          ▲                  ▲
    stdio MCP           stdio MCP
 ┌────┴──────┐      ┌────┴──────┐
 │ Claude A  │      │ Claude B  │
 │ bridge.js │      │ bridge.js │ ← ~60 LOC TCP passthrough
 └───────────┘      └───────────┘
```

#### 起動シーケンス

1. アプリ起動時、Rust の `TeamHub` がローカル TCP JSON-RPC サーバを **ランダムポート + 24 バイトトークン** で開く
2. 小さな `team-bridge.js` を `%APPDATA%\vibe-editor\team-bridge.js` に書き出し、`vibe-team` MCP サーバとして `~/.claude.json` と `~/.codex/config.toml` に登録
3. Claude Code が `vibe-team` を spawn すると bridge がトークン認証で TCP 接続
4. `team_send(to, message)` は対象 `agentId` → pty を解決し、`pty.write(message + '\r')` を **bracketed paste で直接 inject**
5. ~32 KiB を超えるペイロードはハブで拒否され、ワーカーは `.vibe-team/tmp/<id>.md` に内容をスタッシュして「要約 + パス」だけ送るよう指示される
6. アプリ終了時にハブ停止 + MCP 設定エントリのクリーンアップ (graceful uninstall)

### 永続化

- 生成されたチームは `~/.vibe-editor/team-history.json` に保存
- 次回起動時にチームを丸ごと復元可能
- 各メンバーは自分の `claude --resume <session-id>` でセッションを継続するので、文脈はそのまま

### ロールプロファイル

組み込みロール (planner / programmer / researcher / reviewer 等) はカスタマイズ可能。`~/.vibe-editor/role-profiles.json` で定義され、スキーマは `src/types/shared.ts` の `RoleProfile` 系を参照。

### TeamHub 関連の MCP ツール (Leader 視点)

| ツール | 用途 |
|---|---|
| `team_recruit` | ワーカー採用 (ロール定義を渡す) |
| `team_send` | 任意のメンバーに直接メッセージ inject |
| `team_assign_task` / `team_update_task` | タスクキューの操作 |
| `team_get_tasks` / `team_status` / `team_info` | チーム状態の取得 |
| `team_read` | 過去メッセージの読み取り |
| `team_dismiss` | ワーカーを解雇 |
| `team_list_role_profiles` | 利用可能なロール一覧 |

実体は MCP server (`mcp__vibe-team__*`) として外部から見えます。

### スコープ・制約

- Leader → ワーカーは **PTY inject** であり、ファイル経由のキューや polling は使わない
- ペイロードは 32 KiB が上限。超える場合はファイルスタッシュ運用
- TCP は `127.0.0.1` 専用。外部ネットワークからは届かない
- アプリ終了で MCP 設定が掃除されるので、システムにゴミが残らない

---

## English

TeamHub is the heart of vibe-editor — it lets you **command multiple Claude Code / Codex agents from one window**. v1.3 dropped fixed roles in favor of a Leader that dynamically recruits workers.

### Dynamic Team

- Launch a single **Leader** (Claude Code or Codex) from the **Dynamic Team** one-click preset
- Tell the Leader your goal in natural language
- The Leader calls `team_recruit(role_definition=…)` to spawn however many workers it needs — testers, auth specialists, migration auditors — designed and hired on the spot
- An **HR meta-role** is available for bulk-hire sprees
- Behavior and tool docs live in a **`vibe-team` Skill** auto-installed at `.claude/skills/vibe-team/SKILL.md`. Claude auto-loads it by description — you don't memorize protocols

### Real-time delivery, no polling

When the Leader calls `team_send("worker-3", "rebase onto main")`, the message is **injected directly into worker-3's input prompt**.

The implementation is in `src-tauri/src/team_hub/` — see the diagram in the Japanese section above.

#### Boot sequence

1. On app start, the Rust `TeamHub` opens a local TCP JSON-RPC server with a **random port + 24-byte token**
2. A tiny `team-bridge.js` is written to `%APPDATA%\vibe-editor\team-bridge.js` and registered as the `vibe-team` MCP server in `~/.claude.json` and `~/.codex/config.toml`
3. When Claude Code spawns `vibe-team`, the bridge connects to the hub via TCP using the token
4. `team_send(to, message)` resolves the target `agentId` → pty and calls `pty.write(message + '\r')` directly **using bracketed paste**
5. Payloads larger than ~32 KiB are rejected; workers are told to stash content into `.vibe-team/tmp/<id>.md` and send a summary + path instead
6. On app shutdown the hub stops and MCP config entries are cleaned up (graceful uninstall)

### Persistence

- Created teams are saved to `~/.vibe-editor/team-history.json`
- Whole teams can be restored on next launch
- Each member resumes its own session via `claude --resume <session-id>`, so context survives

### Role profiles

Built-in roles (planner / programmer / researcher / reviewer, etc.) are customizable via `~/.vibe-editor/role-profiles.json`. Schema lives in `src/types/shared.ts` (`RoleProfile` and friends).

### MCP tools (from the Leader's perspective)

| Tool | Purpose |
|---|---|
| `team_recruit` | Hire a worker with a role definition |
| `team_send` | Inject a message into any member |
| `team_assign_task` / `team_update_task` | Manipulate the task queue |
| `team_get_tasks` / `team_status` / `team_info` | Read team state |
| `team_read` | Read past messages |
| `team_dismiss` | Fire a worker |
| `team_list_role_profiles` | List available roles |

These show up externally as the `mcp__vibe-team__*` MCP server.

### Constraints

- Leader → worker uses **PTY inject** — no file queues, no polling
- 32 KiB payload cap; bigger payloads use the file-stash convention
- TCP is `127.0.0.1`-only — unreachable from outside
- MCP config is cleaned up on shutdown — no leftover system state
