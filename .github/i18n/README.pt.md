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
  <a href="README.fr.md">Fran莽ais</a> 路
  <strong>Portugu锚s</strong> 路
  <a href="README.ru.md">袪褍褋褋泻懈泄</a>
</p>
</div>

Um plugin de **anota莽茫o visual por regi茫o e pedidos de altera莽茫o no estilo Codex** para o **DeepSeek Harness (DSH)**. Integrado de forma n茫o invasiva sobre o visualizador oficial de **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) e Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**, permite acionar o modo de sele莽茫o (`Ctrl+Shift+X` / `鈱?鈬?X`), marcar m煤ltiplas regi玫es entre p谩ginas, capturar recortes PNG em alta resolu莽茫o junto com o texto extra铆do e preencher o compositor ou enviar diretamente para a conversa.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Arquitetura

| Camada | Componentes | Responsabilidades |
| --- | --- | --- |
| **Montagem n茫o invasiva** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | Atua sobre os renderizadores oficiais de PDF, Office e Excel sem substitu铆-los e evita sobrepor os controles de zoom |
| **Camada multi-p谩gina** | `SurfaceOverlay` + `normalizeSelectionRect` | Coordenadas normalizadas `[0, 1]` que mant锚m caixas tracejadas, pinos e chips alinhados durante rolagem e zoom |
| **Recorte HD e texto** | `captureSurfaceCrop` + `extractTextInSelection` | Recorta PNG em alta resolu莽茫o do `<canvas>` e extrai texto de `[data-pdf-text]` ou da planilha/c茅lula ativa no Excel |
| **Entrega nativa no DSH** | `conversation.createDrafts` + `conversation.sendSession` | Preenche o compositor ou envia diretamente com fallback autom谩tico para texto estruturado caso o modelo recuse imagens |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Instala莽茫o e uso

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

Abra um arquivo Office ou PDF na barra lateral direita, clique em **Pedir altera莽玫es** (`Ctrl+Shift+X` / `鈱?鈬?X`), arraste uma ou mais 谩reas (`Enter` para salvar, `Ctrl+Enter` para enviar na hora) e escolha **No campo** ou **Enviar (N)**. Licen莽a: [MIT](../../LICENSE).
