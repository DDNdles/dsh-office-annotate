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
  <a href="README.pt.md">Português</a> ·
  <strong>Русский</strong>
</p>
</div>

Плагин **визуального выделения областей и запроса правок в стиле Codex** для **DeepSeek Harness (DSH)**. Неинвазивно дополняет официальный просмотрщик **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) и Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**: активируется сочетанием `Ctrl+Shift+X` (`⌘+⇧+X`) или плавающей кнопкой, позволяет отметить сразу несколько областей на разных страницах, автоматически вырезает чёткие PNG-фрагменты, извлекает текст и координаты и вставляет запрос в поле ввода или отправляет его прямо в текущий диалог.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## Архитектура

| Слой | Компоненты | Задачи |
| --- | --- | --- |
| **Неинвазивное подключение** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | Работает поверх официальных рендереров PDF / Office / Excel без их подмены и автоматически избегает панели масштабирования |
| **Нормализованные области** | `SurfaceOverlay` + `normalizeSelectionRect` | Координаты `[0, 1]` на каждой странице удерживают пунктирные рамки, метки и комментарии точно на месте при прокрутке и зуме |
| **HD-обрезка и текст** | `captureSurfaceCrop` + `extractTextInSelection` | Вырезает PNG в высоком разрешении с `<canvas>` и собирает текст из `[data-pdf-text]` или активного листа/формулы Excel |
| **Нативная отправка DSH** | `conversation.createDrafts` + `conversation.sendSession` | Вставка в поле ввода с миниатюрами или прямая отправка с автоматическим текстовым откатом, если модель не принимает изображения |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## Установка и использование

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.0.tgz
```

Откройте PDF или офисный документ в правой панели, нажмите **Запросить правки** (`Ctrl+Shift+X` / `⌘+⇧+X`), выделите одну или несколько областей (`Enter` — сохранить, `Ctrl+Enter` — сразу отправить) и выберите **В поле ввода** или **Отправить (N)**. Лицензия: [MIT](../../LICENSE).
