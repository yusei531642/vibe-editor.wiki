# Development

[日本語](#日本語) · [English](#english)

---

## 日本語

### セットアップ

```bash
git clone https://github.com/yusei531642/vibe-editor.git
cd vibe-editor
npm install
npm run dev          # = cargo tauri dev (Tauri + Vite ホットリロード)
```

必要要件:

- Node.js 20.19+ または 22.12+
- Rust toolchain (`rustup`)
- Windows: Visual Studio Build Tools (Tauri が要求)

### よく使うコマンド

| コマンド | 内容 |
|---|---|
| `npm run dev` | `cargo tauri dev` のエイリアス。開発起動 |
| `npm run build` | 本番ビルド (`src-tauri/target/release/bundle/`) |
| `npm run dev:vite` | レンダラーのみ起動 (Rust なし) |
| `npm run typecheck` | `tsc --noEmit` (strict) |
| `npm run test` | `vitest run` |
| `npm run icons` | `build/icon.svg` から ICO を再生成 |

### ブランチ運用

- `main` への直接 push は **禁止**
- 必ず feature branch を切って PR を出す
- merge は **vibe-editor-reviewer (GitHub bot)** が自動で行う。手動 merge もしない

### Issue ファースト

バグ・改善・リファクタを見つけたら、いきなり PR を出さずまず Issue を作ります:

1. `gh issue create` でラベル付き Issue を作成 (種類ラベル + 領域ラベル必須)
2. ブランチを切って修正
3. PR 提出 (`Closes #<issue>` を本文に含める)
4. bot のレビュー → 修正 → 再レビューを merge まで完走

### コミットメッセージ規約

Conventional Commits 形式必須:

```
<type>: <要約>
<type>(<scope>): <要約>
```

利用 type: `feat:` `fix:` `refactor:` `docs:` `chore:` `test:` `ci:` `style:` `perf:`

破壊的変更は `feat!:` / `fix!:` のように `!` を付ける。

例:
- `fix(canvas): ノード削除時に edge が残るバグを修正`
- `chore: bump tauri to 2.x.y`
- `feat(team_hub): bracketed paste で multi-line inject をサポート`

### 既知の高頻度作業パターン

| やること | 関連 skill |
|---|---|
| 新しい IPC コマンドを追加 | `tauri-ipc-commands` (5 点同期) |
| 新しい Canvas カードを追加 | `canvas-nodecard-pattern` |
| 新しい Monaco 言語サポート追加 | `monaco-language-setup` (2 点同期) |
| 新しいテーマ追加 | `theme-customization` (4 点同期) |
| PTY デバッグ・拡張 | `pty-portable-debugging` |

skill の中身は `.claude/` 以下に格納されています。

### コーディング規約

- TypeScript strict mode
- コンポーネントは `src/renderer/src/components/` 配下
- Rust IPC は `src-tauri/src/commands/` にまとめる
- 型は `src/types/shared.ts` に集約 (Rust は serde で camelCase へマッピング)
- スタイル: `src/renderer/src/styles/components/` に機能別 CSS + CSS 変数でテーマ切替
- 新規パネル/surface 系コンポーネントは `glass-surface` クラスを付ける (Glass テーマ対応)

### テスト

`vitest` を採用。レンダラー側ロジックの単体テストが中心。Rust 側は `cargo test` で `src-tauri/` から実行。

### よくあるハマりどころ

- **Monaco を CDN で読まない** — npm パッケージ + 選択的インポートで bundle に含める
- **node-pty / electron-rebuild は不要** — PTY は Rust 側の `portable-pty`
- **Bash よりも PowerShell** を使う (Windows 環境)。`&&` は使えないので `;` で連結
- **`src-tauri/target/`** と `**src-tauri/gen/schemas/**` は gitignore 済み

---

## English

### Setup

```bash
git clone https://github.com/yusei531642/vibe-editor.git
cd vibe-editor
npm install
npm run dev          # = cargo tauri dev (Tauri + Vite hot reload)
```

Requirements:

- Node.js 20.19+ or 22.12+
- Rust toolchain (`rustup`)
- Windows: Visual Studio Build Tools (required by Tauri)

### Common scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Alias for `cargo tauri dev` |
| `npm run build` | Production build (`src-tauri/target/release/bundle/`) |
| `npm run dev:vite` | Renderer only (no Rust) |
| `npm run typecheck` | `tsc --noEmit` (strict) |
| `npm run test` | `vitest run` |
| `npm run icons` | Regenerate ICO from `build/icon.svg` |

### Branch policy

- **No direct pushes to `main`**
- Always work in a feature branch and open a PR
- Merge is automated by **vibe-editor-reviewer (GitHub bot)** — do not merge manually

### Issue-first workflow

Don't open a PR before an Issue exists:

1. `gh issue create` with labels (type + area, both required)
2. Cut a feature branch
3. Submit a PR (include `Closes #<issue>` in the body)
4. Iterate on bot review until it merges

### Commit message convention

Conventional Commits is required:

```
<type>: <summary>
<type>(<scope>): <summary>
```

Types: `feat:` `fix:` `refactor:` `docs:` `chore:` `test:` `ci:` `style:` `perf:`

Breaking changes use `feat!:` / `fix!:`.

Examples:
- `fix(canvas): keep no orphan edges when deleting a node`
- `chore: bump tauri to 2.x.y`
- `feat(team_hub): support multi-line inject via bracketed paste`

### High-frequency task patterns

| Task | Related skill |
|---|---|
| Add a new IPC command | `tauri-ipc-commands` (5-point sync) |
| Add a new Canvas card | `canvas-nodecard-pattern` |
| Add Monaco language support | `monaco-language-setup` (2-point sync) |
| Add a new theme | `theme-customization` (4-point sync) |
| Debug / extend PTY | `pty-portable-debugging` |

Skill bodies live under `.claude/`.

### Coding conventions

- TypeScript strict mode
- Components in `src/renderer/src/components/`
- Rust IPC in `src-tauri/src/commands/`
- Types in `src/types/shared.ts` (Rust uses serde `camelCase`)
- CSS in `src/renderer/src/styles/components/` per feature; theming via CSS variables
- New panel / surface components must include the `glass-surface` class (for Glass theme)

### Tests

`vitest` for renderer-side unit tests. `cargo test` from `src-tauri/` for Rust.

### Gotchas

- **Don't load Monaco from a CDN** — use the npm package + selective imports
- **No `node-pty` / `electron-rebuild` needed** — pty is Rust's `portable-pty`
- **Prefer PowerShell over Bash** on Windows. Note: `&&` is unsupported in older PS — chain with `;`
- **`src-tauri/target/`** and `src-tauri/gen/schemas/` are gitignored
