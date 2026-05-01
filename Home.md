# vibe-editor Wiki

[日本語](#日本語) · [English](#english)

---

## 日本語

**vibe-editor** は [Claude Code](https://claude.com/code) と [Codex](https://openai.com/codex/) のためのデスクトップ・コントロールルームです。Tauri 2 + React 18 製の単一ウィンドウから、複数の AI エージェントをチームとして起動・指揮し、無限キャンバス上に自由に配置してレビューループを回せます。

### このプロジェクトの位置づけ

vibe-editor は「もう一つの AI コードエディタ」**ではありません**。Claude Code / Codex CLI を **そのまま** 駆動するためのマルチエージェント・ディスパッチャです。

- 1 人の **Leader** に目標を伝える
- Leader が必要に応じて **動的にワーカーを採用 (recruit)**
- メッセージは内蔵の MCP TeamHub を経由して **PTY に直接 inject** される (polling 不要)
- あなたは無限キャンバス上で全員を俯瞰しながらレビュー・軌道修正する

組み込みのエディタ・git diff・ファイルツリー・セッション履歴は、すべてこの **レビューループを支える** ためにあります。本来の IDE と競合する意図はありません。

### このウィキの読み方

| ページ | 内容 |
|---|---|
| [Getting Started](Getting-Started) | インストールから初回起動まで |
| [Architecture](Architecture) | Rust ↔ Renderer の 2 層構造と IPC |
| [IDE Mode](Features-IDE-Mode) | ファイルツリー・エディタ・ChangesPanel |
| [Canvas Mode](Features-Canvas-Mode) | @xyflow/react 無限キャンバス |
| [Terminal & PTY](Features-Terminal-and-PTY) | xterm.js + portable-pty |
| [Sessions](Features-Sessions) | Claude Code セッション履歴・再開 |
| [TeamHub](Features-TeamHub) | マルチエージェントの動作原理 |
| [Settings](Settings) | 設定モーダルと永続化 |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | ショートカット一覧 |
| [Theming](Theming) | 6 テーマと拡張方法 |
| [Development](Development) | 開発者向けガイド |
| [Release Process](Release-Process) | リリース運用 |
| [Troubleshooting](Troubleshooting) | よくある問題と対処 |

### 関連リンク

- [GitHub リポジトリ](https://github.com/yusei531642/vibe-editor)
- [リリース](https://github.com/yusei531642/vibe-editor/releases)
- [Issues](https://github.com/yusei531642/vibe-editor/issues)
- [Discussions](https://github.com/yusei531642/vibe-editor/discussions)

---

## English

**vibe-editor** is a desktop control room for [Claude Code](https://claude.com/code) and [Codex](https://openai.com/codex/). From a single Tauri 2 + React 18 window you can spin up a *team* of AI coding agents, watch them hand off work in real time, drop everything onto an infinite canvas, and stay the reviewer in the loop.

### What this project is — and isn't

vibe-editor is **not** another AI code editor. It is a **multi-agent dispatcher** for Claude Code and Codex *as-is*:

- You tell a single **Leader** what you want.
- The Leader **dynamically recruits** workers tuned for the job.
- Messages are **pty-injected directly** into each agent's input through the embedded MCP TeamHub — no polling, no file queues, no latency.
- You watch and redirect everyone from one window — or rearrange agents, files, diffs, and terminals on an **infinite canvas**.

The built-in editor, git diff, file tree, and session history exist to support that **review loop** — not to compete with your real IDE.

### Wiki map

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Install and first launch |
| [Architecture](Architecture) | Two-layer Rust ↔ Renderer structure |
| [IDE Mode](Features-IDE-Mode) | File tree, editor, ChangesPanel |
| [Canvas Mode](Features-Canvas-Mode) | @xyflow/react infinite canvas |
| [Terminal & PTY](Features-Terminal-and-PTY) | xterm.js + portable-pty |
| [Sessions](Features-Sessions) | Claude Code session history & resume |
| [TeamHub](Features-TeamHub) | How multi-agent works under the hood |
| [Settings](Settings) | Settings modal and persistence |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Hotkey reference |
| [Theming](Theming) | 6 built-in themes + how to add more |
| [Development](Development) | Contributor guide |
| [Release Process](Release-Process) | Release workflow |
| [Troubleshooting](Troubleshooting) | Known issues & fixes |

### Links

- [GitHub repository](https://github.com/yusei531642/vibe-editor)
- [Releases](https://github.com/yusei531642/vibe-editor/releases)
- [Issues](https://github.com/yusei531642/vibe-editor/issues)
- [Discussions](https://github.com/yusei531642/vibe-editor/discussions)
