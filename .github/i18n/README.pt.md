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
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Português</strong> ·
  <a href="README.ru.md">Русский</a>
</p>
</div>

Um plugin de **anotação visual por região e pedidos de alteração no estilo Codex** para o **DeepSeek Harness (DSH)**. Integrado de forma não invasiva sobre o visualizador oficial de **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) e Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**, permite acionar o modo de seleção (`Ctrl+Shift+X` / `⌘+⇧+X`), marcar múltiplas regiões entre páginas, capturar recortes PNG em alta resolução junto com o texto extraído e preencher o compositor ou enviar diretamente para a conversa.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Arquitetura

| Camada | Componentes | Responsabilidades |
| --- | --- | --- |
| **Montagem não invasiva** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | Atua sobre os renderizadores oficiais de PDF, Office e Excel sem substituí-los e evita sobrepor os controles de zoom |
| **Camada multi-página** | `SurfaceOverlay` + `normalizeSelectionRect` | Coordenadas normalizadas `[0, 1]` que mantêm caixas tracejadas, pinos e chips alinhados durante rolagem e zoom |
| **Recorte HD e texto** | `captureSurfaceCrop` + `extractTextInSelection` | Recorta PNG em alta resolução do `<canvas>` e extrai texto de `[data-pdf-text]` ou da planilha/célula ativa no Excel |
| **Entrega nativa no DSH** | `conversation.createDrafts` + `conversation.sendSession` | Preenche o compositor ou envia diretamente com fallback automático para texto estruturado caso o modelo recuse imagens |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Instalação e uso

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.0.tgz
```

Abra um arquivo Office ou PDF na barra lateral direita, clique em **Pedir alterações** (`Ctrl+Shift+X` / `⌘+⇧+X`), arraste uma ou mais áreas (`Enter` para salvar, `Ctrl+Enter` para enviar na hora) e escolha **No campo** ou **Enviar (N)**. Licença: [MIT](../../LICENSE).
