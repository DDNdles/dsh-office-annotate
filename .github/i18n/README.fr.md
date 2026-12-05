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
  <a href="../../README.md">绠€浣撲腑鏂?/a> 路
  <a href="README.en.md">English</a> 路
  <a href="README.ja.md">鏃ユ湰瑾?/a> 路
  <a href="README.de.md">Deutsch</a> 路
  <a href="README.es.md">Espa帽ol</a> 路
  <strong>Fran莽ais</strong> 路
  <a href="README.pt.md">Portugu锚s</a> 路
  <a href="README.ru.md">袪褍褋褋泻懈泄</a>
</p>
</div>

Un plugin d鈥?*annotation visuelle par zone et de demande de modifications fa莽on Codex** pour **DeepSeek Harness (DSH)**. Superpos茅 sans intrusion 脿 l鈥檃per莽u officiel des documents **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) et Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**, il permet d鈥檃ctiver le mode s茅lection (`Ctrl+Shift+X` / `鈱?鈬?X`), d鈥檈ncadrer une ou plusieurs zones sur plusieurs pages, de capturer automatiquement des extraits PNG haute r茅solution et le texte contenu, puis d鈥檌ns茅rer dans le champ de saisie ou d鈥檈nvoyer directement dans la conversation.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Architecture

| Couche | Composants | R么le |
| --- | --- | --- |
| **Int茅gration non intrusive** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | S鈥檃ttache aux aper莽us officiels PDF / Office / Excel sans remplacer les moteurs de rendu et 茅vite la barre de zoom |
| **Zones multi-pages normalis茅es** | `SurfaceOverlay` + `normalizeSelectionRect` | Coordonn茅es `[0, 1]` par page garantissant l鈥檃ncrage exact des cadres bleus, 茅pingles et bulles au d茅filement comme au zoom |
| **Capture HD & extraction** | `captureSurfaceCrop` + `extractTextInSelection` | D茅coupe PNG haute d茅finition depuis le `<canvas>` et lecture du texte depuis `[data-pdf-text]` ou la feuille Excel active |
| **Envoi natif DSH** | `conversation.createDrafts` + `conversation.sendSession` | Insertion dans le compositeur ou envoi direct avec repli automatique en texte structur茅 si le mod猫le refuse les images |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Installation et utilisation

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

Ouvrez un document PDF ou Office dans le panneau droit, cliquez sur **Demander des modifications** (`Ctrl+Shift+X` / `鈱?鈬?X`), tracez vos zones (`Entr茅e` pour enregistrer, `Ctrl+Entr茅e` pour envoyer imm茅diatement) puis choisissez **Ins茅rer** ou **Envoyer (N)**. Licence : [MIT](../../LICENSE).
