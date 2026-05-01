# Canvas Mode

[日本語](#日本語) · [English](#english)

---

## 日本語

`Ctrl+Shift+M` (macOS は `Cmd+Shift+M` も可) でワークスペース全体を **無限キャンバス** に切り替えます。基盤は [`@xyflow/react`](https://reactflow.dev/) で、6 種類のカードをパン・ズーム・ドラッグで自由配置できます。

### 6 種類のカード

| カード | 内容 |
|---|---|
| **AgentNode** | Claude Code / Codex セッションの **完全なライブターミナル**。チームロックされたグループはまとめて移動・リサイズされる |
| **Terminal** | 単独のシェルペイン |
| **Editor** | 任意のファイルを編集する Monaco エディタ。autosave インジケータ付き |
| **FileTree** | ピン留めしたファイルツリー |
| **Changes** | 現在のブランチの git status |
| **Diff** | 単一ファイル用の Monaco `DiffEditor` |

### 永続化

カードの位置は **プロジェクトごとに記憶** されます (`stores/canvas.ts` の zustand persist)。

- Leader とそのワーカーを左カラムに、ファイルを中央、diff を右に — など好きな空間配置をキャンバスが覚える
- `Ctrl+Shift+M` で IDE モードに戻ると、再度キャンバスに戻ったときも同じ配置が再現される
- 状態は IDE モードと共有されているので、タスク途中での切替も安全

### 新しいカード種を追加するには

`stores/canvas.ts` の `CardType` ユニオンを拡張し、`CardData` 設計、zustand persist との整合、`CARD_TYPES` validator、`addCard` / `removeCard` の挙動 (`cascadeTeam` デフォルト、`teamLocks`、`stageView`) を整える必要があります。詳細は内部スキル `canvas-nodecard-pattern` を参照。

### よく使う操作

- **マウスホイール**: ズーム
- **スペース + ドラッグ** または **中ボタンドラッグ**: パン
- **カードドラッグ**: 単独カード移動
- **チームグループドラッグ**: ロックされたエージェント全員を一括移動
- **`Ctrl+Shift+M`**: IDE モードへ戻る

### Canvas での xterm 表示

Canvas 上の AgentNode/Terminal は xterm.js が WebGL レンダラを使います (Issue #343/#349/#350 で日本語の見た目を安定化済み)。同時アクティブ数 8 を超えると自動で Canvas 2D へフォールバックし、30 ターミナル並列でも GPU を枯渇させない設計です。

---

## English

Press `Ctrl+Shift+M` (or `Cmd+Shift+M` on macOS) to flip the workspace into an **infinite canvas** powered by [`@xyflow/react`](https://reactflow.dev/). Six card types pan, zoom, and drag freely.

### Six card types

| Card | What it is |
|---|---|
| **AgentNode** | Full **live terminal** of a Claude Code / Codex session. Team-locked groups move and resize together |
| **Terminal** | A free-floating shell pane |
| **Editor** | Monaco editor for any project file, with autosave indicator |
| **FileTree** | Pinned file tree card |
| **Changes** | git status of the current branch |
| **Diff** | Monaco `DiffEditor` for a single changed file |

### Persistence

Card positions are remembered **per project** (zustand persist in `stores/canvas.ts`).

- Drag the Leader + workers into a left column, files in the middle, diffs on the right — the canvas keeps that mental model
- Returning from IDE mode preserves the layout
- State is shared with IDE mode, so toggling mid-task is safe

### Adding a new card type

Extend the `CardType` union in `stores/canvas.ts`, design `CardData`, align with zustand persist, update the `CARD_TYPES` validator, and reconcile `addCard` / `removeCard` behavior (`cascadeTeam` default, `teamLocks`, `stageView`). The internal `canvas-nodecard-pattern` skill walks through this.

### Common gestures

- **Wheel**: zoom
- **Space + drag** or **middle-mouse drag**: pan
- **Drag a card**: move it
- **Drag a team group**: move all locked agents together
- **`Ctrl+Shift+M`**: back to IDE mode

### xterm rendering on Canvas

AgentNode / Terminal cards use xterm.js with the WebGL renderer (Issues #343 / #349 / #350 stabilized Japanese glyphs). Beyond 8 simultaneously active panes the system falls back to Canvas 2D — so 30 parallel terminals don't starve the GPU.
