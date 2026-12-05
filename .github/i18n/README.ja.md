<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/hero-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/hero-en.svg" />
  <img alt="dsh-office-annotate" src="../assets/hero-en.svg" width="100%" />
</picture>
<p>
  <a href="../../LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-3A7BE0?style=flat-square&labelColor=24292F" /></a>
  <a href="../../package.json"><img alt="Node >=20" src="https://img.shields.io/badge/node-%E2%89%A520-3A7BE0?style=flat-square&labelColor=24292F&logo=node.js&logoColor=white" /></a>
  <a href="../../package.json"><img alt="DSH 0.2.x" src="https://img.shields.io/badge/dsh-0.2.x-3A7BE0?style=flat-square&labelColor=24292F" /></a>
  <a href="../../client.js"><img alt="Pure Client UI" src="https://img.shields.io/badge/surface-client_UI-3A7BE0?style=flat-square&labelColor=24292F" /></a>
  <a href="../../package.json"><img alt="Zero Dependencies" src="https://img.shields.io/badge/dependencies-0-3A7BE0?style=flat-square&labelColor=24292F" /></a>
</p>
<p>
  <img alt="DeepSeek Harness" src="../assets/logo-dsh.png" width="22" height="22" align="absmiddle" />
  &nbsp;<strong>DeepSeek Harness</strong>
</p>
<p>
  <a href="../../README.md">简体中文</a> ·
  <a href="README.en.md">English</a> ·
  <strong>日本語</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>
</div>

**DeepSeek Harness (DSH)** 向けの **Codex スタイル オフィス文書領域注釈プラグイン**です。公式右サイドバーのドキュメントプレビュー（**PDF・Word `.doc`/`.docx`・PPT `.ppt`/`.pptx`・Excel `.xlsx`/`.xls`/`.csv`/`.tsv`**）に非侵襲で重なり、`Ctrl+Shift+X`（macOS は `⌘+⇧+X`）または下部フローティングピルからドラッグ選択モードを開始できます。ページをまたいで複数領域に青い破線枠と注釈ピンを配置し、高解像度 PNG 切り抜き画像と選択内テキスト・ページ座標を自動抽出して、入力欄への挿入またはチャットへの直接送信をワンクリックで行えます。

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## コアアーキテクチャ

| レイヤー | コンポーネント | 役割 |
| --- | --- | --- |
| **非侵襲マウント** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | 公式 PDF / Office / Excel レンダラーを上書きせずにフローティング操作バーと各ページ注釈レイヤーを重ね合わせ |
| **正規化マルチページ領域** | `SurfaceOverlay` + `normalizeSelectionRect` | `[0, 1]` の正規化座標で各ページに追従し、スクロールや拡大縮小でも破線枠・ピン・コメント吹き出しがずれない |
| **高解像度切り抜き＆テキスト抽出** | `captureSurfaceCrop` + `extractTextInSelection` | ライブ `<canvas>` から最大 1600px の PNG 切り抜きを生成し、`[data-pdf-text]` や Excel 数式バーから文字を自動取得 |
| **DSH ネイティブ送信** | `conversation.createDrafts` + `conversation.sendSession` | 入力欄への挿入（既存下書きを保持）および直接送信（画像非対応モデルではテキスト座標へ自動フォールバック） |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## インストールと使い方

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.0.tgz
```

1. 右サイドバーで PDF・Word・PPT・Excel ファイルを開きます。
2. 下部の **変更を依頼 · Ctrl Shift X**（または `Ctrl+Shift+X` / `⌘+⇧+X`）をクリックします。
3. ページ上でドラッグして範囲を囲み、変更依頼を入力します（`Enter` で保存して複数追加、`Ctrl+Enter` で即時送信）。
4. ダークバーから **入力欄へ** または **送信 (N)** を選択します。詳細は [LICENSE](../../LICENSE) を参照してください。
