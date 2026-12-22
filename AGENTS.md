# AGENTS.md

給所有 agent（Claude、Grok、Muse 等）的入口：先讀 `HANDOVER.md`，再讀 `CLAUDE.md`。

## 這個 repo 是什麼

公開的「聽打小幫手」發佈倉庫：只放安裝檔（GitHub Releases）、README 與 `docs/` 下載頁（GitHub Pages）。**絕不放原始碼**。

## 工作規則

- 開始前先 pull，先讀 `HANDOVER.md`。
- 同一個分支一次只讓一個 agent 改；agent 輪流，不同時跑。
- 沒有志豪同意，不改動既有 Release 或刪除資產，不 force push。
- 建立新 Release 或上傳安裝檔前，先問志豪；檔名照 `HANDOVER.md` 的慣例帶版本號。
- 每輪結束前更新 `HANDOVER.md`，再 push。
- 不把密碼、金鑰、token 明文寫進 repo 或設定檔。

## 目前狀態

- 2026-12-23：最新正式版為 V5.8.0（Release `v5.8.0`），細節見 `HANDOVER.md`。
