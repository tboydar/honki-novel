# 重生之 Debug 博士逆轉台北

> 都市重生 × 科技選戰 × 打詐快意小說。帶著八十年的記憶，再戰一次台北。
> 這個故事有一萬種結局，你正在看的，是之一。

## 專案簡介

2061 年，八十歲的 Debug 博士程一凡死在一個沒有人相信真相的台北。再睜眼，他回到投票前三十三天——
這一世，他帶著一個講台灣國語、畢生心願是吃一碗滷肉飯的洋人 AI 妹妹，要讓「深偽之夜」永遠不會發生。

本 repo 收錄小說原稿、每章分鏡資料，以及把內容產生成 GitHub Pages 靜態網站的程式。

## 功能亮點

- **全書 13 章**：網文節拍——黃金開場、先抑後揚、打臉反轉、章末卡點
- **一分鐘悅讀**：每章 8 格漫劇分鏡（鉤子→蓄勢→蓄勢→轉折→快意→揭曉→動情→懸念），附旁白；另有「五分鐘漫劇版」
- **Debug 小教室**：每章一堂真實可查證的實用課——深偽辨識、語音複製詐騙、假投資紅旗、個資保護、選罷法常識
- **一萬條世界線**：輸入 1～10000 任一編號，看另一個宇宙的故事梗概；#0001 是正史
- **3D 多重世界**：逆轉台北、浮島夜市、星海 2061、五色大陸、一沙一世界，附場景音效與旁白

## 線上閱讀

- 小說：https://tboydar.github.io/honki-novel/
- 漫劇版：https://tboydar.github.io/honki-novel/comic.html
- 3D 多重世界：https://tboydar.github.io/honki-novel/world/

## 三種「像真的」讀法

從[第三章的電話](https://github.com/tboydar/honki-novel/blob/cd441bea75349607e297b5db9f4c1b91edeb8c14/novel/chapters/03.md)開始，先別急著判斷真假。試著記下角色在取得證據以前，已經被什麼打動。

| 章節 | 第一個線索 | 可以帶進討論的問題 |
| --- | --- | --- |
| [第三章](novel/chapters/03.md) | 一聲熟悉的哭喊 | 哪一刻讓阿嬤開始替來電者補上身分？ |
| [第五章](novel/chapters/05.md) | 博士自己的臉 | 當自己成了影像裡的人，還能靠誰來作證？ |
| [第六章](novel/chapters/06.md) | 對手的錄音 | 如果謠言剛好對自己有利，角色願意付出多少代價澄清？ |

想看文字怎麼變成畫面，可以把第三章第一段與[同章分鏡](novel/storyboards/03.json)的第一格並排。先遮住 `caption`，只讀 `scene` 裡的手機、滷肉飯和停在半空的筷子。再補回台詞，看看哪一刻才知道危機跟誰有關。

## 聲明

- 本作為**架空小說**，所有人物、公司、組織與事件皆為虛構，不影射任何真實人物。
- **非競選廣告**：未受任何候選人、政黨或競選團隊出資、委託或授權；書中不出現真實政黨與候選人、不引用民調、不寫開票結果、不呼籲投票給任何人。
- 插圖皆為原創生成，人物皆非真人肖像；旁白為 AI 合成配音，非任何真人聲音。
- 由人類企劃與編輯，搭配 AI 工具協作生成文字、插圖與配音。

## 專案結構

```
novel/00-世界觀與寫作規範.md   世界觀、角色、法規護欄、爆款節拍規範
novel/outlines.md             13 章大綱（章節標題與時間線也供建站程式讀取）
novel/chapters/NN.md          正文（NN 為 00～12）
novel/storyboards/NN.json     每章 8 格分鏡（節拍、台詞、畫面描述）
novel/lessons.md              Debug 小教室（含資料來源）
build_site.py                 產生 docs/ 首頁、章節頁、漫劇版與小教室頁
docs/                         GitHub Pages（main /docs）
docs/images/                  主視覺與 13 章封面圖
docs/images/sb/               104 格分鏡圖
docs/audio/                   旁白音檔
docs/world/                   three.js 3D 多重世界（獨立維護，非 build_site.py 產生）
```

## 安裝與使用方式

環境需求：Python 3。建站程式只使用 Python 標準函式庫，不需要安裝 pip 套件；3D 頁使用瀏覽器原生 ES modules 與已收錄的 three.js，也不需要 npm 安裝。

重建網站：

```sh
python3 -m py_compile build_site.py
python3 build_site.py
```

本地預覽：

```sh
python3 -m http.server --bind 127.0.0.1 --directory docs 8000
```

接著開啟 `http://127.0.0.1:8000/`。3D 頁面是 ES modules，建議透過本機 HTTP 伺服器預覽，不要直接用 `file://` 開啟。

## 常見問題

**修改小說後，網站沒有更新？**

正文、章節大綱與小教室是網站內容來源；改完 `novel/` 後要重新執行 `python3 build_site.py`，再檢查 `docs/` 裡產生的 HTML。

**`build_site.py` 會重新產生插圖、音檔或 3D 場景嗎？**

不會。它只產生 `docs/` 首頁、`s00.html`～`s12.html`、`comic.html`、`lessons.html` 與 `.nojekyll`；`docs/images/`、`docs/audio/` 是靜態資產，`docs/world/` 則是獨立維護的 3D 頁。

## 授權

- 小說文字、插圖與音檔：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh_TW)
- 網站程式碼：MIT（見 [LICENSE](LICENSE)）
- three.js：MIT（見 [docs/world/vendor/THREE-LICENSE.txt](docs/world/vendor/THREE-LICENSE.txt)）

版本 v20261029.4　|　[工作日誌](WORKLOG.md)　|　[結案報告](REPORT.md)
