# Troubleshooting

[日本語](#日本語) · [English](#english)

---

## 日本語

### インストール / 起動

#### Windows SmartScreen がインストーラをブロックする

ビルドはコード署名されていません。

- SmartScreen の「詳細情報」→「実行」を選ぶ
- もしくは `.exe` を右クリック → プロパティ →「ブロックの解除」
- Smart App Control を **Evaluation** にする (`設定 > プライバシーとセキュリティ > Windows セキュリティ > アプリとブラウザの制御`)
- 「オフ」にすると Windows 再インストールが必要になるため避ける

#### `claude` コマンドが見つからない

vibe-editor は `PATH` の `claude` を呼び出します。

- ターミナルで `claude --version` が動くか確認
- 動かない場合は [Claude Code CLI](https://claude.com/code) を再インストール
- どうしても見つからない場合は設定モーダルの **Claude Code** で `claudeCommand` に絶対パスを指定

#### 起動直後にクラッシュする

`~/.vibe-editor/logs/vibe-editor.log` を確認 (設定モーダルからも参照可)。

### ターミナル

#### 日本語が文字化けする (Windows)

CP932 / Shift_JIS は自動デコードされます (Issue #120)。それでも崩れる場合:

- ターミナルフォントを **JetBrains Mono Nerd Font** (同梱) に戻す
- フォントサイズを偶数に揃えると行間ズレが起きにくい
- Canvas モードで日本語が滲む場合は xterm の WebGL レンダラ起因。Issue #343 / #349 / #350 で改善済み — 最新版にアップデート

#### `Ctrl+V` での画像ペーストが効かない

- ペースト対象が画像クリップボードであること (テキストでは無効)
- 一時保存先 `~/.vibe-editor/tmp/` の書き込み権限を確認
- ターミナルがフォーカスされていることを確認

#### ConPTY 由来の zombie プロセスが残る

通常は drop ガードで掃除されます。残った場合:

- タスクマネージャで `claude.exe` / `cmd.exe` を確認
- それでも残るなら Issue を立てる (再現手順 + ログ)

### TeamHub

#### `team_recruit` で worker が立ち上がらない

- `~/.claude.json` に `vibe-team` MCP エントリがあるか確認
- アプリを再起動するとエントリが書き直される
- ログに `TeamHub` 関連のエラーが出ていないか `~/.vibe-editor/logs/vibe-editor.log` で確認

#### `team_send` のメッセージがワーカーに届かない

- ワーカー PTY が生きているか (Canvas / IDE モードで存在確認)
- ペイロードが 32 KiB 超なら拒否される — ファイルスタッシュ運用に切り替える
- bridge.js の TCP 接続が切れている可能性 → アプリ再起動

#### チーム復元で過去文脈が戻らない

- `~/.vibe-editor/team-history.json` に該当メンバーの session-id が残っているか
- Claude Code 側でセッションが消されている場合は復元不可
- `~/.claude/projects/<encoded-path>/` に jsonl が存在するか確認

### Canvas

#### カードの位置が飛ぶ / 消える

- `stores/canvas.ts` の zustand persist がプロジェクトキー毎に保存
- プロジェクトルートが変わると別キーになるので、これは仕様
- 設定が壊れた場合は `~/.vibe-editor/canvas-state.json` 相当 (実体はブラウザの IndexedDB) をリセット

#### WebGL が落ちる

- アクティブ 8 個を超えると Canvas 2D に自動フォールバック
- それでもクラッシュする場合は GPU ドライバを更新

### アップデート

#### 自動アップデートが走らない

- アプリ起動後、数十秒〜数分で更新確認が走る
- `tauri-plugin-updater` のチェック先は GitHub Releases の `latest.json`
- GitHub への到達性 (社内プロキシ等) を確認
- `~/.vibe-editor/logs/vibe-editor.log` に updater のエラーが出ていないか

### 報告先

再現可能な問題は [GitHub Issues](https://github.com/yusei531642/vibe-editor/issues) に投げてください。ラベル無しの Issue は受け付けていません — 種類 (bug / enhancement 等) と領域 (canvas / rust 等) ラベルを付けてください。

---

## English

### Install / launch

#### Windows SmartScreen blocks the installer

Builds are not code-signed.

- SmartScreen "More info" → "Run anyway"
- Or right-click `.exe` → Properties → "Unblock"
- Switch Smart App Control to **Evaluation** (`Settings > Privacy & security > Windows Security > App & browser control`)
- Avoid "Off" — re-enabling requires a full Windows reinstall

#### `claude` command not found

vibe-editor invokes `claude` from `PATH`.

- Confirm `claude --version` works in a terminal
- If not, reinstall the [Claude Code CLI](https://claude.com/code)
- As a last resort, set `claudeCommand` to an absolute path in Settings → Claude Code

#### Crashes on launch

Check `~/.vibe-editor/logs/vibe-editor.log` (also viewable from the settings modal).

### Terminal

#### Japanese garbled (Windows)

CP932 / Shift_JIS is auto-decoded (Issue #120). If still broken:

- Reset terminal font to bundled **JetBrains Mono Nerd Font**
- Use even font sizes to avoid line-height drift
- For Canvas-mode glyph blur, that was xterm's WebGL renderer — Issues #343 / #349 / #350 fixed it; update to the latest

#### `Ctrl+V` image paste doesn't work

- Make sure the clipboard contains an image (not text)
- Confirm write permission on `~/.vibe-editor/tmp/`
- Confirm the terminal is focused

#### ConPTY zombie processes linger

Drop guards should clean these up. If they don't:

- Check Task Manager for `claude.exe` / `cmd.exe`
- File an issue with reproduction steps + logs

### TeamHub

#### `team_recruit` doesn't spawn a worker

- Confirm `vibe-team` exists as an MCP entry in `~/.claude.json`
- Restarting the app rewrites the entry
- Look for `TeamHub` errors in `~/.vibe-editor/logs/vibe-editor.log`

#### `team_send` messages don't reach the worker

- Confirm the worker PTY is alive (visible in Canvas / IDE)
- Payload >32 KiB is rejected — switch to file-stash convention
- The bridge's TCP connection may be dead → restart the app

#### Restored team has no prior context

- Confirm the member's session-id still exists in `~/.vibe-editor/team-history.json`
- If Claude Code itself dropped the session, it can't be restored
- Check `~/.claude/projects/<encoded-path>/` for the jsonl

### Canvas

#### Cards jump / disappear

- `stores/canvas.ts` zustand persists per project key
- Changing project root yields a different key — this is by design
- If state is corrupted, reset the IndexedDB-backed store

#### WebGL crashes

- Beyond 8 active panes, the renderer falls back to Canvas 2D automatically
- If it still crashes, update GPU drivers

### Updates

#### Auto-update doesn't trigger

- Check happens within seconds-to-minutes of launch
- `tauri-plugin-updater` polls `latest.json` from GitHub Releases
- Verify reachability to GitHub (corporate proxy, etc.)
- Look for updater errors in `~/.vibe-editor/logs/vibe-editor.log`

### Where to report

File reproducible issues at [GitHub Issues](https://github.com/yusei531642/vibe-editor/issues). Unlabeled issues are not accepted — pick type (bug / enhancement / …) and area (canvas / rust / …) labels.
