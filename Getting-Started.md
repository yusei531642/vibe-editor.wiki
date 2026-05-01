# Getting Started

[日本語](#日本語) · [English](#english)

---

## 日本語

### 1. 前提条件

- **[Claude Code CLI](https://claude.com/code)** が `PATH` に通っており、`claude --version` が動作すること (vibe-editor の中核依存)
- **Git** が `PATH` に通っていること (Changes パネルと diff ビューア用)
- 以下はソースから動かす場合のみ:
  - **Node.js 20.19+ または 22.12+**
  - **Rust toolchain** (`rustup`)

Python・C++ ビルドツール・`node-gyp` は **不要** です。PTY は Rust 側 (`portable-pty`) で完結し、レンダラーは純粋な JS です。

### 2. インストール (Windows)

[Releases](https://github.com/yusei531642/vibe-editor/releases/latest) ページから最新の `vibe-editor-Setup-x.y.z.exe` をダウンロードして実行します。

- **ワンクリックサイレントインストール** (ウィザード無し) で完了し、自動的に vibe-editor が起動します
- 以後のアップデートは **完全サイレント** で `tauri-plugin-updater` 経由で適用されます

#### SmartScreen でブロックされた場合

ビルドはコード署名されていません。お好みの方法を選んでください:

- SmartScreen の「詳細情報」→「実行」を選ぶ (一番簡単)
- `.exe` を右クリック → プロパティ → 「ブロックの解除」にチェック → OK
- Smart App Control を **Evaluation** に切り替え (`設定 > プライバシーとセキュリティ > Windows セキュリティ > アプリとブラウザの制御`)
  - ⚠️ 「オフ」にすると Windows 再インストールしないと戻せません。**Evaluation を選んでください**
- ローカルで `npm run build` してバイナリを自分で検証する

#### インストール先

- バイナリ: `%LOCALAPPDATA%\Programs\vibe-editor\` (ユーザースコープ、管理者権限不要)
- 設定: `%APPDATA%\vibe-editor\` (アンインストール後も残る)
- セッション履歴: `~/.claude/projects/<encoded-path>/` (Claude Code 本体が管理)

### 3. macOS / Linux

公式バイナリはまだ公開されていません。ソースからビルドしてください:

```bash
git clone https://github.com/yusei531642/vibe-editor.git
cd vibe-editor
npm install
npm run build      # → src-tauri/target/release/bundle/
```

成果物は `.dmg` / `.app` / `.deb` / `.AppImage` / `.rpm` で出力されます。動作確認 PR は歓迎です。

### 4. 初回起動

1. アプリを起動するとオンボーディングウィザード (`OnboardingWizard`) が出ます
2. 言語 (日/英)・テーマ・初期プロジェクトルートを選びます
3. 起動後、Claude Code ターミナルタブが 1 つ開きます
4. 左上のプロジェクトメニュー、または `Ctrl+Shift+P` → "Open folder…" で別フォルダを開けます

### 5. 次に読むもの

- [IDE Mode](Features-IDE-Mode) — 通常のレビュー作業の流れ
- [Canvas Mode](Features-Canvas-Mode) — `Ctrl+Shift+M` で無限キャンバスに切り替え
- [TeamHub](Features-TeamHub) — Dynamic Team を起動して Leader にゴールを伝える

---

## English

### 1. Prerequisites

- **[Claude Code CLI](https://claude.com/code)** on `PATH`. Confirm with `claude --version` (this is the core dependency)
- **Git** on `PATH` (used by Changes panel and diff viewer)
- Only if building from source:
  - **Node.js 20.19+ or 22.12+**
  - **Rust toolchain** (`rustup`)

You do **not** need Python, C++ build tools, or `node-gyp`. The pty layer lives in Rust (`portable-pty`); the renderer is pure JS.

### 2. Install (Windows)

Grab the latest `vibe-editor-Setup-x.y.z.exe` from [Releases](https://github.com/yusei531642/vibe-editor/releases/latest) and run it.

- **One-click silent install** — no wizard — auto-launches vibe-editor on finish
- Future updates are **fully silent** through `tauri-plugin-updater`

#### If SmartScreen blocks the installer

The build is not code-signed. Pick whichever you prefer:

- SmartScreen "More info" → "Run anyway"
- Right-click the `.exe` → Properties → tick "Unblock" → OK
- Switch Smart App Control to **Evaluation** (`Settings > Privacy & security > Windows Security > App & browser control`)
  - ⚠️ Don't pick "Off" — re-enabling it requires a full Windows reinstall. **Evaluation** is the sweet spot
- Build locally with `npm run build` and verify the binary yourself

#### Install location

- Binary: `%LOCALAPPDATA%\Programs\vibe-editor\` (user-scope, no admin)
- Settings: `%APPDATA%\vibe-editor\` (survives uninstall)
- Session history: `~/.claude/projects/<encoded-path>/` (managed by Claude Code itself)

### 3. macOS / Linux

Pre-built binaries are not yet published. Build from source:

```bash
git clone https://github.com/yusei531642/vibe-editor.git
cd vibe-editor
npm install
npm run build      # → src-tauri/target/release/bundle/
```

You'll get `.dmg` / `.app` / `.deb` / `.AppImage` / `.rpm` artifacts. PRs verifying these targets are very welcome.

### 4. First launch

1. The `OnboardingWizard` appears on first run
2. Pick a language (JP/EN), theme, and initial project root
3. After dismissing it, a single Claude Code terminal tab opens
4. Open another folder via the project menu (top-left) or `Ctrl+Shift+P` → "Open folder…"

### 5. What to read next

- [IDE Mode](Features-IDE-Mode) — the regular review loop
- [Canvas Mode](Features-Canvas-Mode) — press `Ctrl+Shift+M` to flip to infinite canvas
- [TeamHub](Features-TeamHub) — launch a Dynamic Team and tell the Leader your goal
