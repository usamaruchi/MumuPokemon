# 小木木會員資料庫

直接以瀏覽器開啟 `index.html`，即可搜尋會員與跨遊戲角色資料。

## 使用方式

- 搜尋帳號、角色名字、里 ID、表 ID、聯絡稱呼、信箱或備註。
- 依 HOME、朱紫、劍盾、珍鑽、ZA、阿爾宙斯、皮伊、GO 分類，搭配國籍與跨遊戲條件篩選。
- 點開會員卡可查看該會員所有遊戲的角色資料，包括本次篩選以外的遊戲。
- 已移除網頁下載及匯入 Excel 的功能。瀏覽器先前已儲存的新增紀錄仍會載入供查詢，不會自動刪除。

## 檔案用途

| 檔案 | 用途 |
| --- | --- |
| `index.html`、`styles.css`、`app.js` | 查詢介面、樣式與互動 |
| `data.js` | 網頁實際使用的完整會員資料 |
| `data-policy.js` | 本人歸屬、帳號關聯、分類與移除規則 |
| `additional-records.json` | 使用者確認的補充角色資料，重建時一併載入 |
| `favicon.ico`、`assets/mumu.jpg` | 網頁分頁圖示與品牌圖片 |
| `extract-workbook.ps1`、`prepare-data.mjs` | 從原始 Excel 重建資料的維護工具 |
| `verify.mjs` | 資料、搜尋、篩選與瀏覽器互動檢查 |

舊的 Excel 匯入程式、下載範本、待確認匯出檔與未引用的圖片已清除。

## 資料整理規則

原始資料來自使用者提供的 `Poke訂單.xlsx` 及後續確認的補充資料，保留來源與列號供維護時回查。密碼不納入網站。

- 帳號去除頭尾空白並忽略英文字母大小寫後整合；其他會員不僅因角色同名而自動合併。
- 使用者已確認「菲蕾德翠卡」「海獺君」「木木」「ムム」「무무」「일월」與原身分「胖丁」為本人，歸入「木木（本人）」。
- Suisei 的空白帳號補為 Suisei Lin；幻亦玉的空白帳號補為 ortiz55。已填不同帳號時不自動覆寫。
- 尚未填帳號且未確認歸屬的角色各自保留。
- 身分中的本人、本帳、主號統一為「本帳」；虛帳、賣號、小號、虛主統一為「虛帳」；其他身分保留。
- 「皮伊&GO」依版本拆分。其他遊戲表中版本標示 GO 的紀錄也歸到 GO，仍保留原始來源資訊。
- 「阿爾」分類統一為「阿爾宙斯」，版本固定為「阿爾宙斯」；ZA 的版本固定為 ZA。
- 排除太陽、白金、究極日、究極月、城都、豐原、關都、Y 版本，以及 `data-policy.js` 中明確列出的移除紀錄。
- 原始工作簿的寶可夢練怪、抽抽屋、龍年閃蛋、IG追蹤領閃蛋、蛇年的阿柏怪不納入資料。
- 里 ID、表 ID 使用文字，保留前導零。缺少的欄位不填入推測值。

## 維護資料

一般新增資料時，維護 `additional-records.json`，並將確認後的紀錄同步至 `data.js`。不要只修改瀏覽器中的資料。

需要從原始工作簿重建時，於專案根目錄執行：

```powershell
./Members/extract-workbook.ps1 -Path '你的 Excel 絕對路徑.xlsx' -Output "$env:TEMP/mumu-workbook.json"
node ./Members/prepare-data.mjs "$env:TEMP/mumu-workbook.json"
Remove-Item -LiteralPath "$env:TEMP/mumu-workbook.json"
```

重建會套用現行資料規則並載入補充紀錄。原始 Excel 不會被修改；擷取的暫存檔包含來源欄位，處理後刪除。

執行資料檢查：`node Members/verify.mjs`。瀏覽器檢查可加 `--browser`，需要現有檢查腳本所設定的 Playwright 與 Chrome 環境。
