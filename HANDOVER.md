# 聽打小幫手 發佈倉庫 交接說明（HANDOVER）

給下一個接手的 agent（Claude、Grok、Muse 等）。開始前先讀完這份，再讀 `CLAUDE.md`。

## 一句話說明

這個公開 repo `j2020533-star/tingda-helper-releases` 只放「聽打小幫手」的桌面版安裝檔（GitHub Releases）、README 與官方下載頁（`docs/`，GitHub Pages）。**絕不放原始碼**。原始碼在私人 repo `j2020533-star/tingda-helper`，那邊的 `HANDOVER.md` 有開發與打包細節。

## 目前版本與最後更新

- 最新正式版：**V5.8.0**，Release `v5.8.0`，2026-12-23 00:05（台北時間）發佈，為 Latest。
  - https://github.com/j2020533-star/tingda-helper-releases/releases/tag/v5.8.0
  - tag 一定寫三段 `v5.8.0`，不能寫 `v5.8`：V5.7.0 的 `updater.js` 只認得三段版號。
  - 安裝檔是 Muse 從 `perf/one-hour-script` `2142982`（內容同 main `3ddfd69`）打包，放在志豪 Google 雲端硬碟（j2020533）「聽打小幫手」資料夾；SHA-256 與 Notion 上 Muse 記的值一致，已改成慣例檔名上傳：
    - `TingdaHelper-5.8.0-win-x64-portable.exe` 104,448,470 bytes `15afd26c3d0024e181331314a65cac23b041787e7be230aad92210ee8ad04df2`
    - `TingdaHelper-5.8.0-mac-arm64.tar.xz` 78,130,272 bytes `caf99e053b1a89061660d4b3c21d079aafcb375d02bf88ddca2106fbf1cc78ed`
    - `TingdaHelper-5.8.0-mac-x64.tar.xz` 88,936,252 bytes `f0bcf53003d906b4a9f3194d7327add55418cf672d54c2771b0dc457fba70898`
  - Release 說明依 V5.7.1 格式，內容取自原始碼 repo `CHANGELOG.md` 的 V5.8.0 段；Mac 小提醒改成與 README、Drive 的「使用說明.txt」相同的系統設定「仍要打開」步驟，`xattr -cr` 留作備援。
- `README.md`、`docs/index.html`（`softwareVersion` 與「目前最新版本」連結）、`docs/sitemap.xml`（lastmod 2026-12-23）已改為 V5.8.0。
- 上一版：V5.7.1（2026-12-21）。
- 不要用的檔案：Drive 上的 `聽打小幫手-5.7.1-b51012d-*` 是測試檔（版號 5.7.1 但內容不同），不能拿去發 Release。

## 分支地圖

| 分支 | 用途 | 狀態 |
| --- | --- | --- |
| `main` | 唯一分支，也是預設分支；GitHub Pages 來源是 `main` 的 `/docs` | 最新 |

Release 的 tag `vX.Y.Z` 打在 `main` 上。

## 架構與重要檔案

- `README.md`：下載說明、第一次開啟說明、授權與贊助。
- `docs/index.html`：官方介紹與下載頁 https://j2020533-star.github.io/tingda-helper-releases/ ；含 JSON-LD `softwareVersion`。
- `docs/sitemap.xml`、`docs/robots.txt`、`docs/og-image.png`、`docs/google89815283ea29bff9.html`（Search Console 驗證）。
- `LICENSE`：PolyForm Noncommercial License 1.0.0。
- `assets/ecpay-qr.png`、`docs/assets/ecpay-qr.png`：綠界贊助 QR Code。
- Release 頁自動產生的 Source code zip/tar.gz 只含本 repo 檔案。

## 發佈慣例（依 v5.7.0／v5.7.1）

- tag：`vX.Y.Z`（輕量 tag，指向 main）。
- Release 名稱：「聽打小幫手 VX.Y.Z」（三段版號）或「聽打小幫手 VX.Y」（例如 V5.7）。正式版、非 draft、非 prerelease，設為 Latest。
- 資產固定三個，檔名用 ASCII：`TingdaHelper-X.Y.Z-win-x64-portable.exe`、`TingdaHelper-X.Y.Z-mac-arm64.tar.xz`、`TingdaHelper-X.Y.Z-mac-x64.tar.xz`。Google 雲端硬碟上的檔名可能把 `.` 換成 `_` 或把 `.exe` 換成 `.data`，上傳前要改回慣例檔名。
- 過去的 Release 沒有附 `SHA256SUMS.txt`；用它核對即可，不必上傳。
- Release 說明格式：中文標題與修正／新功能條列 → 下載檔名 → Mac 小提醒（`xattr -cr`）→ Windows SmartScreen → English 段 → 「授權與使用限制」 → 「贊助開發者」。
- 發佈後更新 `README.md`「目前最新版本」、`docs/index.html` 的 `softwareVersion` 與最新版本連結。
- 桌面版更新提醒（`updater.js`）查 `releases/latest`。

## 已驗證／未驗證

- 已驗證（2026-12-23）：三個 V5.8.0 檔 SHA-256 與 Notion 上 Muse 的值相符；Mac 兩個 tar.xz 可完整解開，Info.plist 版本 5.8.0，app.asar 內 package.json 為 5.8.0，`index.html`、`main.js`、`asr-main.js`、`asr-text.js`、`updater.js`、`preload.js`、`locales.js` 與原始碼 main `3ddfd69` 逐 byte 相同；Windows exe 的 FileVersion／ProductVersion 為 5.8.0；`releases/latest` 與三個 `releases/latest/download/...` 都導向 `v5.8.0`，HTTP 200，大小與 SHA-256 相同。
- 已驗證（2026-12-21）：三個 V5.7.1 檔 SHA-256 與 Drive 的 `SHA256SUMS.txt` 相符；Mac 兩個 tar.xz 可完整解開，Info.plist 版本 5.7.1；Windows exe 的 FileVersion／ProductVersion 為 5.7.1；`releases/latest/download/...` 三個連結 HTTP 200、大小與 SHA-256 相同。
- 未驗證：V5.8.0 還沒在 Windows 與 Mac 實機上逐項測試（release notes 也這樣寫）；Muse 建議先在 8 GB MacBook 試一小時稿，並把起始時間碼 01:00:00:00 的 SRT 匯入 Final Cut Pro。

## 已知風險與注意事項

- 安裝檔沒有簽章：Mac 需 `xattr -cr`，Windows 可能出現 SmartScreen。
- 舊交接提到的發佈權杖 `GH_RELEASES_TOKEN` 寫明 2026-12-15 到期；2026-12-21 這次用 box 上 `gh` 已登入的 `j2020533-star` 帳號建立 Release 與推送。
- 不可把 token 寫進 repo。

## 待使用者決定的事

- 原始碼 repo `j2020533-star/tingda-helper` 是否補 annotated tag `v5.7.1`（該 repo HANDOVER 建議打在 `0ffa390`）與 `v5.8.0`（main `3ddfd69`）。本輪沒有動原始碼 repo。

## 建議的下一步

1. 志豪在 Windows／Mac 實機試 V5.8.0。
2. 原始碼 repo 補 `v5.7.1`、`v5.8.0` tag（需志豪同意）。

## 變更紀錄

- 2026-12-21 ｜ Grok Bot ｜ 發佈 V5.7.1 Release（三個安裝檔），README 與 docs 下載頁改為 V5.7.1，新增本交接說明與 `CLAUDE.md`、`AGENTS.md`。
- 2026-12-23 ｜ Grok Bot ｜ 依 Notion 交辦發佈 V5.8.0 Release（三個安裝檔），README、docs 下載頁與 sitemap 改為 V5.8.0，更新本交接說明。
