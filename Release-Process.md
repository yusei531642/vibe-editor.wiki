# Release Process

[日本語](#日本語) · [English](#english)

---

## 日本語

リリースは「version 三点同期 + CHANGELOG + `v*` タグ push で `release.yml` 発火」の流れです。

### Version 三点同期

リリース時は **3 ファイルの version を完全一致** で bump する必要があります。1 つでもズレると updater が壊れます。

| ファイル | フィールド |
|---|---|
| `package.json` | `version` |
| `src-tauri/Cargo.toml` | `package.version` |
| `src-tauri/tauri.conf.json` | `version` |

### リリースフロー

1. **Issue / PR がすべて merge されている** ことを確認
2. Conventional Commits ログから CHANGELOG 草案を作成
3. version を 3 ファイル同期で bump
4. `chore(release): bump version to X.Y.Z` コミット
5. `vX.Y.Z` タグを切って push
6. `tauri-action` が GitHub Actions で全 OS ビルドを実行
   - Windows: `.exe` (NSIS) インストーラ
   - macOS: `.dmg`
   - Linux: `.AppImage` / `.deb`
7. `tauri-action` が updater 用の `latest.json` を生成
8. GitHub Releases に **draft** として作成される
9. リリースノートを整えて publish (auto-update が有効化)

### 自動アップデート

- `tauri-plugin-updater` が GitHub Releases の `latest.json` を polling
- 新バージョン検出時はバックグラウンドでダウンロード → 完了後に静かに再起動
- updater の manifest は CI で署名 (Tauri 鍵) されているため、改ざんは検知される
- ユーザー側ダイアログは出ない (silent update)

### CI 設定

- ワークフロー: `.github/workflows/release.yml`
- トリガー: `v*` タグの push
- 走査対象: Windows / macOS / Linux の 3 マトリックス
- 成果物: GitHub Releases に自動 upload

### 内部スキル

リリース手順は内部スキル `release-automation` に集約されています。skill を起動すれば bump → CHANGELOG → タグ push まで自動化できます。

### 注意事項

- Windows ビルドは **コード署名されていません** (Authenticode 証明書なし)。SmartScreen ブロックの説明は [Getting Started](Getting-Started) を参照
- macOS / Linux のバイナリはまだ公式公開していない (ローカルビルドは可)
- updater の鍵は GitHub Secrets で管理。鍵をローテートする場合はユーザー側に再インストールを促す必要がある

---

## English

Releases follow: "version-triple sync + CHANGELOG + push `v*` tag → fires `release.yml`."

### Version-triple sync

Three files must hold the **exact same version** at release time. A drift breaks the updater.

| File | Field |
|---|---|
| `package.json` | `version` |
| `src-tauri/Cargo.toml` | `package.version` |
| `src-tauri/tauri.conf.json` | `version` |

### Flow

1. Confirm all relevant Issues / PRs are merged
2. Draft a CHANGELOG entry from the Conventional Commits log
3. Bump version across all 3 files together
4. Commit as `chore(release): bump version to X.Y.Z`
5. Tag `vX.Y.Z` and push
6. `tauri-action` runs in GitHub Actions and builds for all OSes
   - Windows: `.exe` (NSIS) installer
   - macOS: `.dmg`
   - Linux: `.AppImage` / `.deb`
7. `tauri-action` produces the updater `latest.json`
8. A **draft** GitHub Release is created
9. Polish notes and publish (auto-update goes live)

### Auto-update

- `tauri-plugin-updater` polls `latest.json` from GitHub Releases
- New versions download in the background and the app silently restarts
- The updater manifest is signed in CI (Tauri key); tampering is detected
- No user-facing dialog (silent update)

### CI

- Workflow: `.github/workflows/release.yml`
- Trigger: push of a `v*` tag
- Matrix: Windows / macOS / Linux
- Artifacts: uploaded automatically to the GitHub Release

### Internal skill

The full procedure is encoded in the internal `release-automation` skill — invoke it to automate bump → CHANGELOG → tag push.

### Caveats

- Windows builds are **not code-signed** (no Authenticode cert). See [Getting Started](Getting-Started) for SmartScreen workarounds
- No official macOS / Linux binaries yet (local build works)
- Updater keys live in GitHub Secrets. Rotating keys forces users to reinstall
