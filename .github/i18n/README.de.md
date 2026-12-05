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
  <a href="README.ja.md">日本語</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>
</div>

Ein **Codex-inspiriertes Plugin für visuelle Bereichs-Annotationen und Änderungsanfragen** in **DeepSeek Harness (DSH)**. Es ergänzt die offizielle Dokumentvorschau für **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) und Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)** um einen schwebenden Auslöser (`Ctrl+Shift+X` / `⌘+⇧+X`), gestrichelte Mehrfach-Markierungen über mehrere Seiten, automatische HD-Ausschnitt-Screenshots, Textextraktion sowie Ein-Klick-Übergabe an den Chat-Eingabebereich oder den direkten Versand.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Architektur

| Ebene | Komponenten | Aufgaben |
| --- | --- | --- |
| **Nicht-invasiver Mount** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | Überlagert offizielle PDF-, Office- und Excel-Renderer ohne sie zu überschreiben; weicht nativen Zoom-Steuerelementen automatisch aus |
| **Normalisierte Seiten-Layer** | `SurfaceOverlay` + `normalizeSelectionRect` | Speichert Markierungen in `[0, 1]`-Koordinaten, sodass Rahmen, Pins und Popover beim Scrollen und Zoomen exakt verankert bleiben |
| **HD-Zuschnitt & Textextraktion** | `captureSurfaceCrop` + `extractTextInSelection` | Schneidet hochauflösende PNG-Bereiche vom `<canvas>` aus und extrahiert Text aus `[data-pdf-text]` oder Excel-Blatt/Formelleiste |
| **Nativer DSH-Versand** | `conversation.createDrafts` + `conversation.sendSession` | Einfügen in das Eingabefeld (inkl. Anhang-Vorschau) oder Direktversand mit automatischem Text-Fallback |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Installation & Nutzung

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.0.tgz
```

Öffne eine PDF-, Word-, PowerPoint- oder Excel-Datei in der rechten Seitenleiste, aktiviere **Änderungen anfragen** (`Ctrl+Shift+X` / `⌘+⇧+X`), markiere eine oder mehrere Stellen (`Enter` zum Speichern, `Ctrl+Enter` zum sofortigen Senden) und wähle **In Eingabe** oder **Senden (N)**. Lizenz: [MIT](../../LICENSE).
