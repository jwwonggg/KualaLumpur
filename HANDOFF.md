# kltrip 交接

吉隆坡八天七夜（2027/1/19–1/26）公開版。網址 https://jwwonggg.github.io/KualaLumpur/ （公開 repo jwwonggg/KualaLumpur，GitHub Pages main /，robots.txt 擋索引）。

## 兩個版本
- **編輯來源**：claude.ai artifact「吉隆坡八天七夜」（slug Fx8pwF3JXztXuTn3fkaqSt），保留真名，改行程都改這裡。
- **GitHub 公開版**：去識別化副本。兩位朋友改成 A／B；拿掉航班號碼與艙等字母；住宿名稱改「住處（Bangsar South）」、地址只寫區域、座標四捨五入；B 的辦公大樓與單位號改成「辦公室」。

## 更新步驟
1. 用 read_file（paths: ["index.html"]）把 artifact 存成檔，取第 2 行到內層 `</html>`（去掉 claude.ai 外殼），存成本資料夾的 index.html。
2. 跑 `python3 ~/Projects/kltrip-private/deid.py index.html`（替換腳本放 repo 外面，因為裡面有真名）。
3. 照腳本裡的原字串 grep，結果要是 0 才能推。
4. `git commit` → `git push`，約 1 分鐘後網頁更新。

記帳、清單都存在手機 localStorage（kl- 前綴），不依賴 claude.ai。
