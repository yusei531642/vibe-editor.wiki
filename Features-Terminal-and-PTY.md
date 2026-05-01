# Terminal & PTY

[日本語](#日本語) · [English](#english)

---

## 日本語

vibe-editor は最大 **30 個** の Claude Code / Codex ターミナルを同時に走らせる前提で設計されています。

### スタック

- **xterm.js** — レンダラー側の表示・入力
- **portable-pty** (Rust) — プロセスサイドの PTY 抽象。Windows は ConPTY、Unix は posix_openpt を使う
- **batcher** — 16ms または 32KB ごとに stdout を Tauri event として emit (チャタリング防止 + パフォーマンス)
- **Claude session watcher** — `claude_session_id` を stdout から拾って renderer に通知

データフローは `src-tauri/src/pty/` 以下で完結しています。

```
PTY → reader thread → mpsc → batcher (16ms or 32KB) → tauri::emit → xterm.js
```

### 機能

- **2/3/4/5 カラムグリッド** で自動配置
- **ドラッグでペイン並び替え** — 配下の PTY セッションを再起動せず順序だけ変更
- **ロール別カラーラベル + Leader 王冠 + チームグループ表示**
- **画像ペースト**: ターミナルで `Ctrl+V` すると画像を `~/.vibe-editor/tmp/` の一時ファイルに保存し、絶対パスをカーソル位置に挿入 (Claude が読み込める形)
- **WebGL レンダラー**: アクティブ 8 個まで WebGL、それ以上は自動的に Canvas 2D へフォールバック
- **CP932 / Shift_JIS 自動デコード** — Issue #120 で encoding_rs ベースに置き換え済み

### Windows ConPTY の罠

ConPTY は次のような癖があるため `pty/` 内で吸収しています:

- **環境変数のエスケープ** — `cmd.exe` 系の特殊文字に注意
- **親プロセス終了後の zombie pty** — drop ガードで明示的に閉じる
- **パス区切り** — `\` と `/` の混在に注意 (起動コマンドや CWD)

これらは内部スキル `pty-portable-debugging` に詳細が集約されています。

### TeamHub からの inject

TeamHub (`team_send`) はメッセージを **bracketed paste** で `pty.write` します。マルチライン / Unicode が ConPTY を素通りできるようにするためです。32 KiB を超えるペイロードはハブで拒否し、ワーカーに「ファイルにスタッシュして要約 + パスだけ送れ」と促します。詳しくは [TeamHub](Features-TeamHub) を参照。

### 既定フォント

ターミナル既定フォントは **JetBrains Mono Nerd Font** をアプリに同梱しています (PR #347)。`AppSettings.terminalFontFamily` 未設定時は `editorFontFamily` にフォールバック。

---

## English

vibe-editor is built around running up to **30** Claude Code / Codex terminals simultaneously.

### Stack

- **xterm.js** — renderer-side display & input
- **portable-pty** (Rust) — process-side PTY abstraction (ConPTY on Windows, posix_openpt elsewhere)
- **batcher** — flushes stdout every 16ms or 32KB as a Tauri event (debounce + perf)
- **Claude session watcher** — picks `claude_session_id` out of stdout and forwards to renderer

All of this lives under `src-tauri/src/pty/`.

```
PTY → reader thread → mpsc → batcher (16ms or 32KB) → tauri::emit → xterm.js
```

### Features

- **Auto 2/3/4/5-column grid**
- **Drag-to-reorder panes** without restarting the underlying session
- **Per-role colored labels + Leader crown + team group rendering**
- **Image paste**: `Ctrl+V` an image in the terminal — saved to a temp file under `~/.vibe-editor/tmp/`, absolute path injected at the cursor (ready for Claude to read)
- **WebGL renderer**: up to 8 active panes use WebGL; beyond that, automatic fallback to Canvas 2D
- **CP932 / Shift_JIS auto-decoding** — replaced with encoding_rs in Issue #120

### Windows ConPTY pitfalls

ConPTY has rough edges that the `pty/` layer absorbs:

- **Environment-variable escaping** — careful with `cmd.exe`-class special chars
- **Zombie ptys after parent exit** — drop guards close them explicitly
- **Path separators** — `\` vs `/` mismatch in spawn commands and CWDs

The internal `pty-portable-debugging` skill collects the gory details.

### TeamHub injection

TeamHub (`team_send`) writes messages with **bracketed paste** through `pty.write` so multi-line and Unicode payloads survive ConPTY. Payloads larger than 32 KiB are rejected at the hub; workers are told to stash content into a file and send a summary + path. See [TeamHub](Features-TeamHub).

### Default font

The terminal ships with **JetBrains Mono Nerd Font** bundled (PR #347). When `AppSettings.terminalFontFamily` is unset, it falls back to `editorFontFamily`.
