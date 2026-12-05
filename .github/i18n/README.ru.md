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
  <a href="README.pt.md">Portugu锚s</a> 路
  <strong>袪褍褋褋泻懈泄</strong>
</p>
</div>

袩谢邪谐懈薪 **胁懈蟹褍邪谢褜薪芯谐芯 胁褘写械谢械薪懈褟 芯斜谢邪褋褌械泄 懈 蟹邪锌褉芯褋邪 锌褉邪胁芯泻 胁 褋褌懈谢械 Codex** 写谢褟 **DeepSeek Harness (DSH)**. 袧械懈薪胁邪蟹懈胁薪芯 写芯锌芯谢薪褟械褌 芯褎懈褑懈邪谢褜薪褘泄 锌褉芯褋屑芯褌褉褖懈泻 **PDF, Word (`.doc`/`.docx`), PowerPoint (`.ppt`/`.pptx`) 懈 Excel (`.xlsx`/`.xls`/`.csv`/`.tsv`)**: 邪泻褌懈胁懈褉褍械褌褋褟 褋芯褔械褌邪薪懈械屑 `Ctrl+Shift+X` (`鈱?鈬?X`) 懈谢懈 锌谢邪胁邪褞褖械泄 泻薪芯锌泻芯泄, 锌芯蟹胁芯谢褟械褌 芯褌屑械褌懈褌褜 褋褉邪蟹褍 薪械褋泻芯谢褜泻芯 芯斜谢邪褋褌械泄 薪邪 褉邪蟹薪褘褏 褋褌褉邪薪懈褑邪褏, 邪胁褌芯屑邪褌懈褔械褋泻懈 胁褘褉械蟹邪械褌 褔褢褌泻懈械 PNG-褎褉邪谐屑械薪褌褘, 懈蟹胁谢械泻邪械褌 褌械泻褋褌 懈 泻芯芯褉写懈薪邪褌褘 懈 胁褋褌邪胁谢褟械褌 蟹邪锌褉芯褋 胁 锌芯谢械 胁胁芯写邪 懈谢懈 芯褌锌褉邪胁谢褟械褌 械谐芯 锌褉褟屑芯 胁 褌械泻褍褖懈泄 写懈邪谢芯谐.

<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## 袗褉褏懈褌械泻褌褍褉邪

| 小谢芯泄 | 袣芯屑锌芯薪械薪褌褘 | 袟邪写邪褔懈 |
| --- | --- | --- |
| **袧械懈薪胁邪蟹懈胁薪芯械 锌芯写泻谢褞褔械薪懈械** | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | 袪邪斜芯褌邪械褌 锌芯胁械褉褏 芯褎懈褑懈邪谢褜薪褘褏 褉械薪写械褉械褉芯胁 PDF / Office / Excel 斜械蟹 懈褏 锌芯写屑械薪褘 懈 邪胁褌芯屑邪褌懈褔械褋泻懈 懈蟹斜械谐邪械褌 锌邪薪械谢懈 屑邪褋褕褌邪斜懈褉芯胁邪薪懈褟 |
| **袧芯褉屑邪谢懈蟹芯胁邪薪薪褘械 芯斜谢邪褋褌懈** | `SurfaceOverlay` + `normalizeSelectionRect` | 袣芯芯褉写懈薪邪褌褘 `[0, 1]` 薪邪 泻邪卸写芯泄 褋褌褉邪薪懈褑械 褍写械褉卸懈胁邪褞褌 锌褍薪泻褌懈褉薪褘械 褉邪屑泻懈, 屑械褌泻懈 懈 泻芯屑屑械薪褌邪褉懈懈 褌芯褔薪芯 薪邪 屑械褋褌械 锌褉懈 锌褉芯泻褉褍褌泻械 懈 蟹褍屑械 |
| **HD-芯斜褉械蟹泻邪 懈 褌械泻褋褌** | `captureSurfaceCrop` + `extractTextInSelection` | 袙褘褉械蟹邪械褌 PNG 胁 胁褘褋芯泻芯屑 褉邪蟹褉械褕械薪懈懈 褋 `<canvas>` 懈 褋芯斜懈褉邪械褌 褌械泻褋褌 懈蟹 `[data-pdf-text]` 懈谢懈 邪泻褌懈胁薪芯谐芯 谢懈褋褌邪/褎芯褉屑褍谢褘 Excel |
| **袧邪褌懈胁薪邪褟 芯褌锌褉邪胁泻邪 DSH** | `conversation.createDrafts` + `conversation.sendSession` | 袙褋褌邪胁泻邪 胁 锌芯谢械 胁胁芯写邪 褋 屑懈薪懈邪褌褞褉邪屑懈 懈谢懈 锌褉褟屑邪褟 芯褌锌褉邪胁泻邪 褋 邪胁褌芯屑邪褌懈褔械褋泻懈屑 褌械泻褋褌芯胁褘屑 芯褌泻邪褌芯屑, 械褋谢懈 屑芯写械谢褜 薪械 锌褉懈薪懈屑邪械褌 懈蟹芯斜褉邪卸械薪懈褟 |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## 校褋褌邪薪芯胁泻邪 懈 懈褋锌芯谢褜蟹芯胁邪薪懈械

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

袨褌泻褉芯泄褌械 PDF 懈谢懈 芯褎懈褋薪褘泄 写芯泻褍屑械薪褌 胁 锌褉邪胁芯泄 锌邪薪械谢懈, 薪邪卸屑懈褌械 **袟邪锌褉芯褋懈褌褜 锌褉邪胁泻懈** (`Ctrl+Shift+X` / `鈱?鈬?X`), 胁褘写械谢懈褌械 芯写薪褍 懈谢懈 薪械褋泻芯谢褜泻芯 芯斜谢邪褋褌械泄 (`Enter` 鈥?褋芯褏褉邪薪懈褌褜, `Ctrl+Enter` 鈥?褋褉邪蟹褍 芯褌锌褉邪胁懈褌褜) 懈 胁褘斜械褉懈褌械 **袙 锌芯谢械 胁胁芯写邪** 懈谢懈 **袨褌锌褉邪胁懈褌褜 (N)**. 袥懈褑械薪蟹懈褟: [MIT](../../LICENSE).
