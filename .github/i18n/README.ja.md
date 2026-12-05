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
  <strong>鏃ユ湰瑾?/strong> 路
  <a href="README.de.md">Deutsch</a> 路
  <a href="README.es.md">Espa帽ol</a> 路
  <a href="README.fr.md">Fran莽ais</a> 路
  <a href="README.pt.md">Portugu锚s</a> 路
  <a href="README.ru.md">袪褍褋褋泻懈泄</a>
</p>
</div>

**DeepSeek Harness (DSH)** 鍚戙亼銇?**Codex 銈广偪銈ゃ儷 銈儠銈ｃ偣鏂囨浉闋樺煙娉ㄩ噲銉椼儵銈般偆銉?*銇с仚銆傚叕寮忓彸銈点偆銉夈儛銉笺伄銉夈偔銉ャ儭銉炽儓銉椼儸銉撱儱銉硷紙**PDF銉籛ord `.doc`/`.docx`銉籔PT `.ppt`/`.pptx`銉籈xcel `.xlsx`/`.xls`/`.csv`/`.tsv`**锛夈伀闈炰镜瑗层仹閲嶃仾銈娿€乣Ctrl+Shift+X`锛坢acOS 銇?`鈱?鈬?X`锛夈伨銇熴伅涓嬮儴銉曘儹銉笺儐銈ｃ兂銈般償銉亱銈夈儔銉┿儍銈伴伕鎶炪儮銉笺儔銈掗枊濮嬨仹銇嶃伨銇欍€傘儦銉笺偢銈掋伨銇熴亜銇ц鏁伴牁鍩熴伀闈掋亜鐮寸窔鏋犮仺娉ㄩ噲銉斻兂銈掗厤缃仐銆侀珮瑙ｅ儚搴?PNG 鍒囥倞鎶溿亶鐢诲儚銇ㄩ伕鎶炲唴銉嗐偔銈广儓銉汇儦銉笺偢搴ф銈掕嚜鍕曟娊鍑恒仐銇︺€佸叆鍔涙瑒銇搞伄鎸垮叆銇俱仧銇儊銉ｃ儍銉堛伕銇洿鎺ラ€佷俊銈掋儻銉炽偗銉儍銈仹琛屻亪銇俱仚銆?
<p align="center">
  <img alt="dsh-office-annotate preview" src="../../docs/preview.svg" width="100%" />
</p>

<img alt="01" src="../assets/route-01.svg" width="100%" />

## 銈炽偄銈兗銈儐銈儊銉?
| 銉偆銉ゃ兗 | 銈炽兂銉濄兗銉嶃兂銉?| 褰瑰壊 |
| --- | --- | --- |
| **闈炰镜瑗层優銈︺兂銉?* | `sidebar.right.tab.document.actions` + `ReactDOM.createPortal` | 鍏紡 PDF / Office / Excel 銉兂銉€銉┿兗銈掍笂鏇搞亶銇涖仛銇儠銉兗銉嗐偅銉炽偘鎿嶄綔銉愩兗銇ㄥ悇銉氥兗銈告敞閲堛儸銈ゃ儰銉笺倰閲嶃伃鍚堛倧銇?|
| **姝ｈ鍖栥優銉儊銉氥兗銈搁牁鍩?* | `SurfaceOverlay` + `normalizeSelectionRect` | `[0, 1]` 銇瑕忓寲搴ф銇у悇銉氥兗銈搞伀杩藉緭銇椼€併偣銈儹銉笺儷銈勬嫛澶х府灏忋仹銈傜牬绶氭灎銉汇償銉炽兓銈炽儭銉炽儓鍚广亶鍑恒仐銇屻仛銈屻仾銇?|
| **楂樿В鍍忓害鍒囥倞鎶溿亶锛嗐儐銈偣銉堟娊鍑?* | `captureSurfaceCrop` + `extractTextInSelection` | 銉┿偆銉?`<canvas>` 銇嬨倝鏈€澶?1600px 銇?PNG 鍒囥倞鎶溿亶銈掔敓鎴愩仐銆乣[data-pdf-text]` 銈?Excel 鏁板紡銉愩兗銇嬨倝鏂囧瓧銈掕嚜鍕曞彇寰?|
| **DSH 銉嶃偆銉嗐偅銉栭€佷俊** | `conversation.createDrafts` + `conversation.sendSession` | 鍏ュ姏娆勩伕銇尶鍏ワ紙鏃㈠瓨涓嬫浉銇嶃倰淇濇寔锛夈亰銈堛伋鐩存帴閫佷俊锛堢敾鍍忛潪瀵惧繙銉儑銉仹銇儐銈偣銉堝骇妯欍伕鑷嫊銉曘偐銉笺儷銉愩儍銈級 |

<img alt="02" src="../assets/route-02.svg" width="100%" />

## 銈ゃ兂銈广儓銉笺儷銇ㄤ娇銇勬柟

```bash
git clone https://github.com/DDNdles/dsh-office-annotate.git
cd dsh-office-annotate
npm test
npm pack --pack-destination ~/.dsh/plugin-cache
dsh plugin --profile web add ~/.dsh/plugin-cache/dsh-office-annotate-0.1.1.tgz
```

1. 鍙炽偟銈ゃ儔銉愩兗銇?PDF銉籛ord銉籔PT銉籈xcel 銉曘偂銈ゃ儷銈掗枊銇嶃伨銇欍€?2. 涓嬮儴銇?**澶夋洿銈掍緷闋?路 Ctrl Shift X**锛堛伨銇熴伅 `Ctrl+Shift+X` / `鈱?鈬?X`锛夈倰銈儶銉冦偗銇椼伨銇欍€?3. 銉氥兗銈镐笂銇с儔銉┿儍銈般仐銇︾瘎鍥层倰鍥层伩銆佸鏇翠緷闋笺倰鍏ュ姏銇椼伨銇欙紙`Enter` 銇т繚瀛樸仐銇﹁鏁拌拷鍔犮€乣Ctrl+Enter` 銇у嵆鏅傞€佷俊锛夈€?4. 銉€銉笺偗銉愩兗銇嬨倝 **鍏ュ姏娆勩伕** 銇俱仧銇?**閫佷俊 (N)** 銈掗伕鎶炪仐銇俱仚銆傝┏绱般伅 [LICENSE](../../LICENSE) 銈掑弬鐓с仐銇︺亸銇犮仌銇勩€?