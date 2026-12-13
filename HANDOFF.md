# kltrip 交接

吉隆坡八天七夜（2027/1/19–1/26）公開版。網址 https://jwwonggg.github.io/KualaLumpur/ （公開 repo jwwonggg/KualaLumpur，GitHub Pages main /，robots.txt 擋索引）。

## 兩個版本
- **編輯來源**：claude.ai artifact「吉隆坡八天七夜」（slug Fx8pwF3JXztXuTn3fkaqSt），保留真名，改行程都改這裡。
- **GitHub 公開版**：去識別化副本。兩位朋友改成 J／H；拿掉航班號碼與艙等字母；住宿名稱改「住處（Bangsar South）」、地址只寫區域、座標四捨五入；H 的辦公大樓與單位號改成「辦公室」。

## 更新步驟
1. 用 read_file（paths: ["index.html"]）把 artifact 存成檔，取第 2 行到內層 `</html>`（去掉 claude.ai 外殼），存成本資料夾的 index.html。
2. 跑 `python3 ~/Projects/kltrip-private/deid.py index.html`（替換腳本放 repo 外面，因為裡面有真名）。
3. 照腳本裡的原字串 grep，結果要是 0 才能推。
4. `git commit` → `git push`，約 1 分鐘後網頁更新。

記帳、清單都存在手機 localStorage（kl- 前綴），不依賴 claude.ai。

## 每日圖卡
`cards/`（沒進 git）：改 data.py 跑 `python3 cards/make.py`，重產中文、韓文各 8 張。改行程時要一起改。

## 文字精簡
12-13 Jw 說不要多餘文字：artifact、中文版、韓文版都刪短了，新增內容照這個寫法。

## 韓文版
`ko/index.html`（https://jwwonggg.github.io/KualaLumpur/ko/）是從公開版翻譯的獨立檔，不會自動跟著更新：中文版改了行程，這份也要手動改同一段。q:、座標、時間、kl- 儲存鍵要和中文版一致。中文頁的「한국어」連結由 deid.py 加上。
