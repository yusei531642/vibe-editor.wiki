# Architecture

[日本語](#日本語) · [English](#english)

---

## 日本語

### 全体像

vibe-editor は **2 層構造** の Tauri 2 アプリです。

```
┌──────────────────────────────────────────────────────┐
│  src/renderer/   React 18 + TypeScript (UI のみ)     │
│  ├─ components/  (canvas / settings / shell / …)     │
│  ├─ layouts/     (CanvasLayout, …)                   │
│  ├─ stores/      zustand (ui / canvas)               │
│  └─ lib/         themes / i18n / tauri-api / …       │
└─────────────────────┬────────────────────────────────┘
              invoke() / listen()  (@tauri-apps/api/core)
┌─────────────────────┴────────────────────────────────┐
│  src-tauri/      Rust ホスト (副作用すべて)          │
│  ├─ commands/    IPC handler                         │
│  ├─ pty/         portable-pty + batcher              │
│  ├─ team_hub/    マルチエージェント TCP JSON-RPC     │
│  ├─ mcp_config/  ~/.claude.json / ~/.codex 書き込み │
│  └─ state.rs     グローバル state                    │
└──────────────────────────────────────────────────────┘
```

**原則**:

- Rust 側がファイル I/O・git・PTY・設定永続化・TeamHub・MCP 設定・updater をすべて所有
- レンダラーは UI 描画専用。副作用はすべて `invoke()` 経由
- 型は `src/types/shared.ts` に集約 (Rust 側は serde の `rename_all = "camelCase"` でマッピング)

### 技術スタック

| 領域 | 採用 |
|---|---|
| デスクトップシェル | Tauri 2 |
| レンダラー | React 18 (※ package.json は実際 19) + TypeScript 5.6 strict |
| バンドラ | Vite 8 |
| Rust runtime | Rust 1.85 / tokio / portable-pty / notify / anyhow / serde / encoding_rs / sha2 |
| エディタ | Monaco Editor (選択的言語インポート) |
| ターミナル | xterm.js + portable-pty |
| キャンバス | @xyflow/react |
| 状態管理 | React hooks + Context + zustand |
| アイコン | lucide-react |
| スタイリング | CSS カスタムプロパティ (Tailwind 不使用) |

### IPC 5 点同期ルール

新しい IPC コマンドを追加するときは **常に 5 ファイルを同期** させる必要があります。1 つでも欠けると runtime エラーや silent 失敗を起こします。

1. `src/types/shared.ts` — TypeScript 型
2. `src-tauri/src/commands/<領域>.rs` — `#[serde(rename_all = "camelCase")]` の Rust 構造体
3. `src-tauri/src/commands/mod.rs` — モジュール宣言
4. `src-tauri/src/lib.rs` — `invoke_handler!` への登録
5. `src/renderer/src/lib/tauri-api.ts` — wrapper 関数

詳しい手順は内部スキル `tauri-ipc-commands` を参照。

### ディレクトリ構成 (詳細)

```
src-tauri/
├── src/
│   ├── main.rs                     アプリエントリ + updater 初期化
│   ├── lib.rs                      invoke handler の配線
│   ├── commands/                   IPC handler 群
│   │   ├── app.rs / git.rs / terminal.rs / settings.rs /
│   │   ├── dialog.rs / sessions.rs / team_history.rs /
│   │   ├── files.rs / fs_watch.rs / atomic_write.rs /
│   │   ├── role_profiles.rs / vibe_team_skill.rs / logs.rs
│   ├── pty/                        portable-pty + batcher (16ms or 32KB)
│   ├── team_hub/                   TCP JSON-RPC + team-bridge.js + inject
│   ├── mcp_config/                 ~/.claude.json / ~/.codex/config.toml writer
│   ├── util/                       共通ユーティリティ
│   └── state.rs                    グローバル state
├── Cargo.toml
└── tauri.conf.json

src/renderer/src/
├── App.tsx
├── components/
│   ├── canvas/                     @xyflow/react インフィニットキャンバス
│   │   └── cards/                  AgentNode / Terminal / Editor /
│   │                               FileTree / Changes / Diff
│   ├── settings/                   設定モーダル
│   ├── shell/                      ウィンドウシェル
│   └── overlays/                   モーダル/トースト類
├── layouts/                        CanvasLayout など
├── stores/                         zustand (ui / canvas)
└── lib/                            themes / i18n / tauri-api /
                                    commands / settings-context /
                                    workspace-presets / monaco-setup
```

### TeamHub データフロー

```
 ┌────── Rust ホスト (src-tauri) ──────┐
 │                                       │
 │  TeamHub                              │
 │   ├─ TCP JSON-RPC on 127.0.0.1:rand   │
 │   ├─ 24-byte auth token               │
 │   ├─ agentId → pty レジストリ          │
 │   └─ team_send → bracketed-paste      │
 │                pty.write inject       │
 │                                       │
 │  commands/terminal.rs が pty を所有 │
 │  (portable-pty)                       │
 └───────────────────────────────────────┘
          ▲                  ▲
    stdio MCP           stdio MCP
 ┌────┴──────┐      ┌────┴──────┐
 │ Claude A  │      │ Claude B  │
 │ bridge.js │      │ bridge.js │ ← ~60 LOC TCP passthrough
 └───────────┘      └───────────┘
```

詳細は [TeamHub](Features-TeamHub) ページを参照。

### 制約

- レンダラーから直接ファイルを触ったり子プロセスを spawn することは禁止 (必ず `invoke()` 経由)
- TypeScript strict mode
- `src-tauri/target/` と `src-tauri/gen/schemas/` は gitignore 済み

---

## English

### High-level shape

vibe-editor is a **two-layer** Tauri 2 application.

```
┌──────────────────────────────────────────────────────┐
│  src/renderer/   React + TypeScript (UI only)        │
│  ├─ components/  (canvas / settings / shell / …)     │
│  ├─ layouts/     (CanvasLayout, …)                   │
│  ├─ stores/      zustand (ui / canvas)               │
│  └─ lib/         themes / i18n / tauri-api / …       │
└─────────────────────┬────────────────────────────────┘
              invoke() / listen()  (@tauri-apps/api/core)
┌─────────────────────┴────────────────────────────────┐
│  src-tauri/      Rust host (every side effect)       │
│  ├─ commands/    IPC handlers                        │
│  ├─ pty/         portable-pty + batcher              │
│  ├─ team_hub/    multi-agent TCP JSON-RPC            │
│  ├─ mcp_config/  ~/.claude.json / ~/.codex writers   │
│  └─ state.rs     global state                        │
└──────────────────────────────────────────────────────┘
```

**Principles**:

- Rust side owns filesystem, git, pty, settings persistence, TeamHub, MCP config, updater
- Renderer is pure UI; every side effect goes through `invoke()`
- Types live in `src/types/shared.ts` (Rust uses serde `rename_all = "camelCase"` to align)

### Stack

| Layer | Choice |
|---|---|
| Desktop shell | Tauri 2 |
| Renderer | React 18 + TypeScript 5.6 strict |
| Bundler | Vite 8 |
| Rust runtime | Rust 1.85 / tokio / portable-pty / notify / anyhow / serde / encoding_rs / sha2 |
| Editor | Monaco Editor (selective language imports) |
| Terminal | xterm.js + portable-pty |
| Canvas | @xyflow/react |
| State | React hooks + Context + zustand |
| Icons | lucide-react |
| Styling | CSS custom properties (no Tailwind) |

### The 5-point IPC sync rule

When adding a new IPC command, **five files must stay in sync**. Missing one causes runtime errors or silent failures.

1. `src/types/shared.ts` — TypeScript types
2. `src-tauri/src/commands/<area>.rs` — Rust structs with `#[serde(rename_all = "camelCase")]`
3. `src-tauri/src/commands/mod.rs` — module declaration
4. `src-tauri/src/lib.rs` — registration in `invoke_handler!`
5. `src/renderer/src/lib/tauri-api.ts` — wrapper function

The internal `tauri-ipc-commands` skill walks through the steps.

### Directory layout

(See the Japanese section above — same tree.)

### TeamHub dataflow

```
 ┌────── Rust host (src-tauri) ──────┐
 │                                       │
 │  TeamHub                              │
 │   ├─ TCP JSON-RPC on 127.0.0.1:rand   │
 │   ├─ 24-byte auth token               │
 │   ├─ agentId → pty registry           │
 │   └─ team_send → bracketed-paste      │
 │                pty.write inject       │
 │                                       │
 │  commands/terminal.rs owns the ptys │
 │  (portable-pty)                       │
 └───────────────────────────────────────┘
          ▲                  ▲
    stdio MCP           stdio MCP
 ┌────┴──────┐      ┌────┴──────┐
 │ Claude A  │      │ Claude B  │
 │ bridge.js │      │ bridge.js │ ← ~60 LOC TCP passthrough
 └───────────┘      └───────────┘
```

See [TeamHub](Features-TeamHub) for details.

### Constraints

- The renderer must not touch the filesystem or spawn child processes directly — go through `invoke()`
- TypeScript strict mode is mandatory
- `src-tauri/target/` and `src-tauri/gen/schemas/` are gitignored
