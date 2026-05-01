# Theming

[日本語](#日本語) · [English](#english)

---

## 日本語

vibe-editor は CSS カスタムプロパティ (Tailwind 不使用) でテーマを管理します。組み込みは 6 種類です。

### 組み込みテーマ

| テーマ ID | 説明 |
|---|---|
| `claude-dark` | **既定**。Claude.ai 本体の CSS 変数実測値に準拠したダーク (#171716 系) |
| `claude-light` | Claude.ai ライト (#f8f8f6 系) |
| `dark` | 標準的なダーク |
| `light` | 標準的なライト |
| `midnight` | より深いダーク |
| `glass` | Acrylic / Mica 効果を活かす半透明テーマ。Windows 11 でとくに見栄え良し |

すべてのテーマでアクセントは Claude のテラコッタ系 `#d97757` を基準に揃えています。

### テーマシステムの 4 層同期

新規テーマや色の調整には **4 ファイルを必ず同期** させる必要があります。1 つでも欠けると `undefined` フォールバックや配色崩れが発生します。

1. `src/types/shared.ts` — `ThemeName` ユニオン
2. `src/renderer/src/lib/themes.ts` — `THEMES` オブジェクトと `ThemeVars` インターフェイス
3. `src/renderer/src/styles/tokens.css` — CSS 変数 (`--bg`, `--accent`, ...)
4. `src/renderer/src/lib/monaco-setup.ts` — Monaco 用テーマ定義 (`claude-dark` / `claude-light` など)

詳細は内部スキル `theme-customization` を参照。

### `ThemeVars` の主なフィールド

```ts
interface ThemeVars {
  bg: string;           // メインの背景
  bgPanel: string;      // パネル背景
  bgSidebar: string;    // サイドバー
  bgToolbar: string;    // ツールバー (半透明可)
  bgElev: string;       // 持ち上げ要素
  border: string;
  borderStrong: string;
  bgHover: string;
  bgActive: string;
  accent: string;
  accentHover: string;
  accentSoft: string;
  accentTint: string;
  warning: string;
  warningHover: string;
  text: string;
  textDim: string;
  textMute: string;
  surfaceGlass: string; // Glass テーマ用
  focusRing: string;
  monacoTheme: 'vs-dark' | 'vs' | 'hc-black' | 'claude-dark' | 'claude-light';
}
```

### Glass テーマと `glass-surface` クラス

Issue #260 PR-3 以降、新規パネル / surface 系コンポーネントのルート要素には `glass-surface` クラスを付与するルールです。

- Glass テーマ時のみ `backdrop-filter` が自動適用
- 他テーマでは no-op
- `tokens.css` 側で完結するので `index.css` の `[data-theme='glass']` ホワイトリスト追記は不要

### typography

日本語をファーストクラスで扱います (Notion JP スタイル):

- Yu Gothic スタック
- 1.75 行間
- カーニング有効

ターミナルの既定フォントは **JetBrains Mono Nerd Font** をアプリに同梱 (PR #347)。

---

## English

vibe-editor uses CSS custom properties (no Tailwind). Six themes ship out of the box.

### Built-in themes

| Theme ID | Description |
|---|---|
| `claude-dark` | **Default**. Matches Claude.ai's measured CSS variables (`#171716` family) |
| `claude-light` | Claude.ai light (`#f8f8f6` family) |
| `dark` | Standard dark |
| `light` | Standard light |
| `midnight` | Deeper dark |
| `glass` | Translucent theme tuned for Acrylic / Mica on Windows 11 |

All themes use Claude's terracotta accent `#d97757` for consistency.

### The 4-file theme sync

Adding a theme or tweaking colors requires **four files to stay in sync** — missing one yields `undefined` fallbacks or broken palettes.

1. `src/types/shared.ts` — the `ThemeName` union
2. `src/renderer/src/lib/themes.ts` — `THEMES` object and `ThemeVars` interface
3. `src/renderer/src/styles/tokens.css` — CSS variables (`--bg`, `--accent`, ...)
4. `src/renderer/src/lib/monaco-setup.ts` — Monaco custom theme definitions

The internal `theme-customization` skill walks through this.

### Key `ThemeVars` fields

(See the TypeScript snippet in the Japanese section above.)

### Glass theme & `glass-surface` class

Since Issue #260 PR-3, new panels / surface components must put `glass-surface` on the root element.

- Glass theme automatically applies `backdrop-filter`
- Other themes are a no-op
- All wired in `tokens.css` — no `[data-theme='glass']` whitelist edits needed in `index.css`

### Typography

Japanese is treated as first-class (Notion JP style):

- Yu Gothic stack
- 1.75 line-height
- Kerning enabled

The terminal's default font is **JetBrains Mono Nerd Font**, bundled with the app (PR #347).
