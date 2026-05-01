# Sessions

[日本語](#日本語) · [English](#english)

---

## 日本語

vibe-editor は **Claude Code 本体のセッション履歴を読み取り**、過去の会話を再開できます。データソースは Claude Code 自身が書き出している `~/.claude/projects/<encoded-path>/*.jsonl` です。

### 取得元

- **Claude Code セッション**: `~/.claude/projects/<encoded-path>/<session-id>.jsonl`
- **保存済みチーム**: `~/.vibe-editor/team-history.json`

`<encoded-path>` はプロジェクトルートのパスを Claude Code がエンコードしたもの。例えば `/c/Users/me/repo` → `-c-Users-me-repo` のような変換です。

### History タブ (IDE モード)

左サイドバーの History タブで以下が見られます:

- セッションのタイトル / 最終更新日時 / メッセージ数
- 検索フィルタ
- クリックで `claude --resume <session-id>` を起動した新規ターミナルタブを開く

### 保存済みチームの復元

[TeamHub](Features-TeamHub) で作ったチームは `~/.vibe-editor/team-history.json` に丸ごと保存されます。

- メンバー一覧 (Leader / ワーカー)
- それぞれのロール定義
- 個別の `claude --resume <id>` 用 session-id

復元時は **各メンバーが自分の Claude Code セッションを resume** するので、文脈・記憶を保ったまま続きから始められます。

### 実装

- `src-tauri/src/commands/sessions.rs` が JSONL のメタ情報 (最終行 / 件数) を読む
- `src-tauri/src/commands/team_history.rs` がチームスナップショットの読み書き
- レンダラー側は `src/renderer/src/components/` の History 系コンポーネントが消費

### 注意

- セッション履歴は **Claude Code 本体のフォーマット** に依存します。Claude CLI のバージョンが大きく変わると JSONL スキーマが変わって表示できなくなる可能性があります
- セッションの中身 (会話本文) は vibe-editor は触らず、`claude --resume` 経由で本家にリプレイさせます

---

## English

vibe-editor reads **Claude Code's own session log** and lets you resume past conversations. The source of truth is `~/.claude/projects/<encoded-path>/*.jsonl`, which Claude Code writes itself.

### Sources

- **Claude Code sessions**: `~/.claude/projects/<encoded-path>/<session-id>.jsonl`
- **Saved teams**: `~/.vibe-editor/team-history.json`

`<encoded-path>` is Claude Code's encoding of the project path — e.g. `/c/Users/me/repo` becomes `-c-Users-me-repo`.

### History tab (IDE mode)

The History tab in the left sidebar shows:

- Session title / last updated / message count
- A search filter
- Click → spawn a new terminal tab with `claude --resume <session-id>`

### Restoring a saved team

Teams created via [TeamHub](Features-TeamHub) are persisted whole into `~/.vibe-editor/team-history.json`:

- Member list (Leader / workers)
- Each member's role definition
- Each member's `claude --resume <id>` session-id

On restore, **each member resumes its own Claude Code session**, so context and memory survive.

### Implementation

- `src-tauri/src/commands/sessions.rs` reads JSONL metadata (last line / count)
- `src-tauri/src/commands/team_history.rs` reads/writes team snapshots
- Renderer-side History components consume both

### Caveats

- Session history depends on **Claude Code's own format**. Major Claude CLI version bumps could change the JSONL schema and break this view
- vibe-editor does not parse conversation bodies — it lets `claude --resume` replay them in-process
