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
  <strong>Deutsch</strong> 路
  <a href="README.es.md">Espa帽ol</a> 路
  <a href="README.fr.md">Fran莽ais</a> 路
  <a href="README.pt.md">Portugu锚s</a> 路
  <a href="README.ru.md">袪褍褋褋泻懈泄</a>
</p>
</div>

Ein **Codex-inspiriertes Plugin f眉r visuelle Bereichs-Annotationen und 脛nderungsanfragen** in **DeepSeek Harness (DSH)**. Es erg盲nzt die offizielle Dokumentvorschau f眉r **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) und Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)** um einen schwebenden Ausl枚ser (`Ctrl+Shift+X` / `鈱?鈬?X`), gestrichelte Mehrfach-Markierungen 眉ber mehrere Seiten, automatische HD-Ausschnitt-Screenshots, Textextraktion sowie Ein-Klick-脺bergabe an den Chat-Eingabebereich oder den direkten Versand.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Architektur

| Ebene | Komponenten | Aufgaben |
| --- | --- | --- |
| **Nicht-invasiver Mount** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | 脺berlagert offizielle PDF-, Office- und Excel-Renderer ohne sie zu 眉berschreiben; weicht nativen Zoom-Steuerelementen automatisch aus |
| **Normalisierte Seiten-Layer** | `SurfaceOverlay` + `normalizeSelectionRect` | Speichert Markierungen in `[0, 1]`-Koordinaten, sodass Rahmen, Pins und Popover beim Scrollen und Zoomen exakt verankert bleiben |
| **HD-Zuschnitt & Textextraktion** | `captureSurfaceCrop` + `extractTextInSelection` | Schneidet hochaufl枚sende PNG-Bereiche vom `<canvas>` aus und extrahiert Text aus `[data-pdf-text]` oder Excel-Blatt/Formelleiste |
| **Nativer DSH-Versand** | `conversation.createDrafts` + `conversation.sendSession` | Einf眉gen in das Eingabefeld (inkl. Anhang-Vorschau) oder Direktversand mit automatischem Text-Fallback |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Installation & Nutzung

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

脰ffne eine PDF-, Word-, PowerPoint- oder Excel-Datei in der rechten Seitenleiste, aktiviere **脛nderungen anfragen** (`Ctrl+Shift+X` / `鈱?鈬?X`), markiere eine oder mehrere Stellen (`Enter` zum Speichern, `Ctrl+Enter` zum sofortigen Senden) und w盲hle **In Eingabe** oder **Senden (N)**. Lizenz: [MIT](../../LICENSE).
