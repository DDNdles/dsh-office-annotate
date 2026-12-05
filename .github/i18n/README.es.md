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
  <strong>Espa帽ol</strong> 路
  <a href="README.fr.md">Fran莽ais</a> 路
  <a href="README.pt.md">Portugu锚s</a> 路
  <a href="README.ru.md">袪褍褋褋泻懈泄</a>
</p>
</div>

Plugin de **anotaci贸n visual de regiones y solicitud de cambios estilo Codex** para **DeepSeek Harness (DSH)**. Se integra de forma no invasiva sobre el visor oficial de **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) y Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**, permitiendo activar con `Ctrl+Shift+X` (`鈱?鈬?X`) el modo de selecci贸n, dibujar m煤ltiples marcos discontinuos en distintas p谩ginas, capturar recortes PNG en alta resoluci贸n con texto extra铆do y enviarlos al editor o directamente a la conversaci贸n.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Arquitectura

| Capa | Componentes | Responsabilidades |
| --- | --- | --- |
| **Montaje no invasivo** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | Se acopla al visor oficial sin reemplazar los renderizadores de PDF, Office o Excel y evita solaparse con los controles de zoom |
| **Regiones normalizadas** | `SurfaceOverlay` + `normalizeSelectionRect` | Coordenadas `[0, 1]` por p谩gina que mantienen los marcos, pines azules y globos perfectamente alineados al desplazarse o hacer zoom |
| **Recorte HD y extracci贸n** | `captureSurfaceCrop` + `extractTextInSelection` | Recorta PNG en alta resoluci贸n desde el `<canvas>` y extrae texto de `[data-pdf-text]` o la hoja/celda activa en Excel |
| **Env铆o nativo a DSH** | `conversation.createDrafts` + `conversation.sendSession` | Inserci贸n en el compositor o env铆o directo con respaldo autom谩tico a solo texto si el modelo rechaza im谩genes |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Instalaci贸n y uso

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

Abre un documento Office o PDF en el panel derecho, pulsa **Pedir cambios** (`Ctrl+Shift+X` / `鈱?鈬?X`), arrastra una o varias 谩reas (`Enter` para guardar, `Ctrl+Enter` para enviar al instante) y elige **Al editor** o **Enviar (N)**. Licencia: [MIT](../../LICENSE).
