# Settings

[日本語](#日本語) · [English](#english)

---

## 日本語

設定は `Ctrl+,` または左下の歯車アイコンから開く設定モーダルで管理します。永続化先は `~/.vibe-editor/settings.json` で、スキーマは `src/types/shared.ts` の `AppSettings` です。

### 設定カテゴリ

| カテゴリ | 主な項目 |
|---|---|
| **言語** | UI 言語 (`ja` / `en`) |
| **テーマ** | `claude-dark` (既定) / `claude-light` / `dark` / `light` / `midnight` / `glass` |
| **密度** | `compact` / `normal` / `comfortable` |
| **フォント** | UI / Editor / Terminal を別々に。Terminal 未設定時は Editor にフォールバック |
| **Claude Code** | `claudeCommand`, `claudeArgs`, `claudeCwd` |
| **Codex** | `codexCommand`, `codexArgs` |
| **エージェント追加** | `AgentConfig[]` で任意の CLI を登録 (id 予約語: `claude` / `codex`) |
| **MCP 設定** | vibe-team MCP の登録状態確認、再登録 |
| **ロールプロファイル** | planner / programmer / researcher / reviewer 等の編集 |
| **ワークスペース** | `recentProjects` / `workspaceFolders` / `lastOpenedRoot` |
| **レイアウト** | `claudeCodePanelWidth`, `sidebarWidth` (Issue #337) |
| **ログ** | `~/.vibe-editor/logs/vibe-editor.log` を GUI から読む (Issue #326) |

### スキーマバージョン

`AppSettings.schemaVersion` で破壊変更を管理しています (現行 = 8)。古い settings.json はマイグレーションされ、不正値は runtime clamp で既定値にリセット。

例: `sidebarWidth` は default 272、min 200、max 600。範囲外なら 272 にリセット。

### 設定ファイル

- 設定本体: `~/.vibe-editor/settings.json`
- ロールプロファイル: `~/.vibe-editor/role-profiles.json`
- チーム履歴: `~/.vibe-editor/team-history.json`
- ログ: `~/.vibe-editor/logs/vibe-editor.log`
- 一時ファイル (画像ペースト等): `~/.vibe-editor/tmp/`
- TeamHub bridge: `%APPDATA%\vibe-editor\team-bridge.js` (Windows)

### MCP 設定の自動書き込み

vibe-team MCP は `mcp_config/` モジュールが `~/.claude.json` と `~/.codex/config.toml` に自動登録します。アプリ終了時にエントリは削除されます (graceful uninstall)。

### 編集の永続化

設定モーダルでの変更は debounce してから atomic write (`tmp → rename`) で保存されます。複数プロセスからの同時書き込みでも壊れません。

---

## English

Settings live in a modal opened via `Ctrl+,` or the gear icon. They persist to `~/.vibe-editor/settings.json` with the schema defined as `AppSettings` in `src/types/shared.ts`.

### Categories

| Category | Notable fields |
|---|---|
| **Language** | UI language (`ja` / `en`) |
| **Theme** | `claude-dark` (default) / `claude-light` / `dark` / `light` / `midnight` / `glass` |
| **Density** | `compact` / `normal` / `comfortable` |
| **Fonts** | UI / Editor / Terminal independently. Terminal falls back to Editor when unset |
| **Claude Code** | `claudeCommand`, `claudeArgs`, `claudeCwd` |
| **Codex** | `codexCommand`, `codexArgs` |
| **Custom agents** | `AgentConfig[]` registers any CLI (reserved ids: `claude` / `codex`) |
| **MCP** | vibe-team MCP registration status / re-register |
| **Role profiles** | planner / programmer / researcher / reviewer, etc. |
| **Workspace** | `recentProjects` / `workspaceFolders` / `lastOpenedRoot` |
| **Layout** | `claudeCodePanelWidth`, `sidebarWidth` (Issue #337) |
| **Logs** | View `~/.vibe-editor/logs/vibe-editor.log` from the GUI (Issue #326) |

### Schema version

`AppSettings.schemaVersion` (currently 8) tracks breaking changes. Old `settings.json` files are migrated; invalid values get clamped back to defaults at runtime.

Example: `sidebarWidth` defaults to 272, min 200, max 600. Out-of-range values reset to 272.

### File locations

- Settings: `~/.vibe-editor/settings.json`
- Role profiles: `~/.vibe-editor/role-profiles.json`
- Team history: `~/.vibe-editor/team-history.json`
- Logs: `~/.vibe-editor/logs/vibe-editor.log`
- Temp (image paste, etc.): `~/.vibe-editor/tmp/`
- TeamHub bridge: `%APPDATA%\vibe-editor\team-bridge.js` (Windows)

### MCP auto-config

The `mcp_config/` module writes the vibe-team MCP entry into `~/.claude.json` and `~/.codex/config.toml` on launch and removes them on shutdown (graceful uninstall).

### Persistence

Edits in the settings modal are debounced and written atomically (`tmp → rename`), safe against concurrent writes.
