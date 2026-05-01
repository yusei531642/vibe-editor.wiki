# IDE Mode

[日本語](#日本語) · [English](#english)

---

## 日本語

IDE モードは vibe-editor の既定レイアウトです。VSCode に近い 3 ペイン構成で、Claude Code/Codex のレビューループを支えます。

### レイアウト

```
┌─────────┬──────────────────────────┬─────────────┐
│ Sidebar │  Editor / Diff Tabs      │  Terminals  │
│ Files   │                          │  (multi)    │
│ Changes │                          │             │
│ History │                          │             │
└─────────┴──────────────────────────┴─────────────┘
```

`Ctrl+Shift+M` で [Canvas Mode](Features-Canvas-Mode) に切り替えられます。両モードは状態を共有しているのでタスク途中で自由にトグルできます。

### Files タブ

- 遅延ロードのファイルツリー
- 既定除外: `.git`, `node_modules`, `out`, `dist`, ほか
- クリックで Monaco タブとして開く
- `Ctrl+S` でアトミック保存 (`tmp → rename`)
- 未保存差分インジケータ + 閉じる確認ダイアログ
- 外部変更検知: sha2 ハッシュ + サイズ + mtime (Issue #119)

#### 複数ワークスペースフォルダ

メインの `projectRoot` とは別に、**複数フォルダをサイドバーに並べて表示** できます (VSCode の "フォルダーをワークスペースに追加" 相当)。`AppSettings.workspaceFolders` で永続化されます。git/terminal/MCP は引き続き `projectRoot` 基準で動作します。

### Changes タブ

`git status --porcelain=v1 -z` ベース。

- 行クリック → Monaco の `DiffEditor` で side-by-side / inline diff 表示
- 右クリックメニュー: "Ask Claude Code to review this diff" — アクティブターミナルにレビュー依頼プロンプトを送信
- バイナリファイルは plaintext を出さずプレースホルダ表示
- CP932 / Shift_JIS は自動デコード (Issue #120)

### History タブ

2 系統を統合表示します。

- **Claude Code セッション** — `~/.claude/projects/<encoded>/*.jsonl` を一覧。クリックで `claude --resume <id>` 付きの新規ターミナルを起動 → 続きから再開
- **保存済みチーム** — `~/.vibe-editor/team-history.json`。チームを丸ごと復元

詳細は [Sessions](Features-Sessions) を参照。

### エディタ

- Monaco Editor を npm パッケージとして同梱 (CDN ではない)
- 言語ハイライトは選択的インポート方式 — 新規言語追加時は `monaco-setup.ts` と `language.ts` の `EXT_MAP` の **2 ファイル同期** が必要
- Markdown プレビューを横並び表示可能
- フォントは設定モーダルから変更可能 (UI / Editor / Terminal を別々に指定)

### キーボード操作

`Ctrl+Shift+P` でコマンドパレット (ファジー検索) が開きます。タブ系のショートカットは [Keyboard Shortcuts](Keyboard-Shortcuts) を参照。

---

## English

IDE mode is the default layout — a familiar three-pane shape that supports the Claude Code / Codex review loop.

### Layout

```
┌─────────┬──────────────────────────┬─────────────┐
│ Sidebar │  Editor / Diff Tabs      │  Terminals  │
│ Files   │                          │  (multi)    │
│ Changes │                          │             │
│ History │                          │             │
└─────────┴──────────────────────────┴─────────────┘
```

Press `Ctrl+Shift+M` to flip to [Canvas Mode](Features-Canvas-Mode). Both modes share state — you can toggle freely mid-task.

### Files tab

- Lazy-loading file tree
- Default excludes: `.git`, `node_modules`, `out`, `dist`, …
- Click → opens as a Monaco tab
- `Ctrl+S` saves atomically (`tmp → rename`)
- Dirty indicator + unsaved-edit confirm
- External-change detection: sha2 hash + size + mtime (Issue #119)

#### Multi-folder workspaces

Beyond the main `projectRoot`, you can pin **multiple folders side-by-side** in the sidebar (VSCode "Add Folder to Workspace" equivalent). Persisted as `AppSettings.workspaceFolders`. git / terminal / MCP still operate on `projectRoot`.

### Changes tab

Powered by `git status --porcelain=v1 -z`.

- Click a row → side-by-side or inline diff in Monaco `DiffEditor`
- Right-click → "Ask Claude Code to review this diff" sends a prompt to the active terminal
- Binary files render as a placeholder, not garbled bytes
- CP932 / Shift_JIS auto-decoded (Issue #120)

### History tab

Unifies two streams:

- **Claude Code sessions** — lists `~/.claude/projects/<encoded>/*.jsonl`. Click → spawns a terminal with `claude --resume <id>`
- **Saved teams** — `~/.vibe-editor/team-history.json`; restores a whole team

See [Sessions](Features-Sessions).

### Editor

- Monaco Editor bundled as an npm package (not via CDN)
- Language highlighting uses selective imports — adding a language requires syncing `monaco-setup.ts` and the `EXT_MAP` in `language.ts` (two files)
- Markdown preview can sit alongside the editor
- Fonts for UI / Editor / Terminal are independently configurable

### Keyboard

`Ctrl+Shift+P` opens the fuzzy command palette. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the rest.
