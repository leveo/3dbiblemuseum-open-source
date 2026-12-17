# 3D 聖經博物館 · 開源 Blender 模型

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

聖經與早期教會歷史地點的可編輯 Blender 模型。模型引用的每一份資料都附有署名和原始連結。線上展館 **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=zh-TW)** 使用的就是這些模型。

**[參觀展館](https://3dbiblemuseum.org/?lang=zh-TW)** · **[走進第二聖殿](https://3dbiblemuseum.org/jerusalem?lang=zh-TW)** · **[查核、指正與貢獻](#查核指正與貢獻)**

![第二聖殿的殿廊與內院](previews/second-temple.jpg)

| 大劇場，1 世紀中葉 | 大劇場，2 世紀中葉 | 聖約翰大殿，6 世紀後期 |
| --- | --- | --- |
| ![保羅時代的以弗所劇場](previews/great-theatre-1st-century.jpg) | ![改建後的羅馬劇場](previews/great-theatre-2nd-century.jpg) | ![阿亞蘇魯克山上的圓頂大殿](previews/basilica-of-st-john.jpg) |

## 模型

| 地點 | 建築 | 連同周圍環境 | 署名 |
| --- | --- | --- | --- |
| 耶路撒冷，約西元 66 年 | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [引用資料](models/01-jerusalem-second-temple/CREDITS.md) |
| 以弗所，1 世紀中葉 | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [引用資料](models/02-ephesus/CREDITS.md) |
| 以弗所，2 世紀中葉 | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [引用資料](models/02-ephesus/CREDITS.md) |
| 以弗所，6 世紀後期 | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [引用資料](models/02-ephesus/CREDITS.md) |

第二聖殿和[以弗所](https://3dbiblemuseum.org/ephesus?lang=zh-TW)都已在網站開放。模型也可以在這裡下載。

網站、語音導覽和影片提供九種語言：英文、希伯來文、希臘文、德文、西班牙文、葡萄牙文、法文、繁體中文和簡體中文。

## 開啟模型

在[儲存庫首頁](https://github.com/leveo/3dbiblemuseum-open-source)點選 **Code › Download ZIP**，可以一次下載全部模型（約 200 MB），不需要會用 Git。只要一個檔案時，在上表選取它，再點選 **Download raw file**。請使用 Blender 5.2 或更新的版本。材質貼圖已打包在建築檔案裡。檔名帶有 `surroundings` 的檔案會連結旁邊的建築檔案，兩者須放在同一個資料夾。

- 1 個單位等於 1 公尺，Z 軸朝上。
- 集合（collections）把復原部分、推測補配和展示部件分開。
- 在建築檔案裡，每個物件的自訂屬性都有編號 `id`、所屬構件 `component` 和名稱 `title`。
- 第二聖殿的殿廊門洞有兩種方案，依據不同的古代記載。每次只顯示一種：`B · 14A`，或兩個 `14B` 集合。開啟時預設顯示 `14A`。
- 在同一個檔案裡，用 **Scene › Custom Properties › Walk openings** 打開殿門，並拉開前面的幔子。
- 至聖所內部依據《米示拿》製作：兩道幔子、貼金片的牆面和一塊低矮的石頭。原文沒有寫明的尺寸和紋樣，由我們提出方案。
- 外面的聖所大廳裡有燈臺、擺著陳設餅的桌子和香壇。擺放次序依據聖經和拉比文獻，具體距離由我們選定。
- 大祭司站在祭壇旁，身邊是獻燔祭的綿羊。大廳裡也有同一位大祭司。另外六種祭物隱藏在 `B · 11B` 集合裡，每次顯示一種，並把綿羊隱藏。
- 周圍環境檔案的時間軸上有季節與日照時刻的標記。

## 可信程度

這些模型是參考研究資料的復原，不是測繪成果。每座建築的大部分都已不存。證據不足之處由我們提出方案，有些部位學界意見不一，我們只能選取其一。周圍環境裡的房屋、樹木和植被僅供示意。署名中的作者和機構沒有審閱或認可本計畫，目前也還沒有獨立專家審閱過這些模型。

模型由 3D 聖經博物館藉助 OpenAI Codex、Anthropic 的 Claude、Blender 和 Python 製作。第二聖殿裡的大祭司、部分動物和盛麵的器皿，最初是用 Tripo Studio 生成的網格。綿羊和公牛改自 Grab3D 的 CC0 模型，各處周圍環境裡的樹木用 ProcThreeTree 生成。[署名頁](models/01-jerusalem-second-temple/CREDITS.md)列出了這些素材和各自的授權。

這份譯文由人工智慧輔助完成，仍待獨立專家及母語人士審校。

## 查核、指正與貢獻

我們期待專業人士來檢驗這些模型。如果你從事考古、古代史、聖經或猶太研究、建築或文物保存，你的判斷對我們最有幫助。也非常歡迎博物館和有經驗的建模者參與。

- **查核。** 對照史料核對一個尺寸、一道牆或一整座建築。站得住腳和站不住腳的地方，都請告訴我們。
- **指正。** 指出哪裡有誤，以及哪份資料可以證明。
- **貢獻。** 提供我們漏掉的論文、你自己的研究、對平面圖更好的解讀，或是新地點的建議。

請[提交 issue](https://github.com/leveo/3dbiblemuseum-open-source/issues/new)，寫明模型、物件的 `id` 和可以查證的出處。不想公開的話，可以使用[網站表單](https://3dbiblemuseum.org/about?lang=zh-TW&kind=review#contribute)，或寫信到 [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org)。

第二聖殿的[研究模式](https://3dbiblemuseum.org/jerusalem?lang=zh-TW&audience=research)逐件列出依據、其他解讀和未知之處。[關於本館](https://3dbiblemuseum.org/about?lang=zh-TW)說明我們的做法和 AI 的分工。

**提交之後。** 我們會對照出處逐條核實。這裡的檔案由博物館的製作工坊匯出，修正會隨下一版發布。因此對 `.blend` 的修改請透過 issue 提出，不要提交 pull request。

如果你願意，我們會把你的名字列入署名。你提交的內容仍歸你所有。提交即表示你同意我們把它用於展覽、出版品和這些模型，並適用它們各自的授權。

## 授權

Copyright (C) 2026 3dbiblemuseum.

模型、材質貼圖和預覽圖採用[創用 CC 姓名標示─相同方式分享 4.0 國際](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant)（CC BY-SA 4.0）授權。你可以分享和改作，也可以用於商業用途，條件是：

- 標示姓名，並附上授權條款的連結
- 說明做了哪些修改
- 改作後的模型以相同條款分享。

可以直接複製的署名：

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**圖片和影片只需署名。** 這是我們額外給予的許可：用模型算繪出來的內容，例如投影片、影片或印刷頁，不必採用相同條款。

以上說明不構成法律意見，以 [`LICENSE`](LICENSE) 為準。

署名中的資料屬於各自的作者，適用各自的授權條款。每個 `.blend` 裡都有名為 `LICENCE AND CREDITS` 的文字區塊，內容是同一份署名。
