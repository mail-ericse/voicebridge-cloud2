# 聲音之橋 VoiceBridge Cloud

![VoiceBridge logo](https://share.leleai.bond/f/JQ8VGAN6)

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/lcyeric123/VoiceBridge-Cloud)

開源配音翻譯工具雲端版：貼上影片鏈接，用你自己 Kaggle 顯卡橋接，
全自動下載、拆音、STT、分講者、翻譯、原聲克隆配音、合成。

## 部署
1. Cloudflare 新增 Workers，連接 GitHub，選擇本項目，確認。
2. 建立 Cloudflare 數據庫（D1），綁定到 Workers，影片同任務存入數據庫。
3. 首次使用：歡迎 → 用戶協議 → 綁定 Kaggle API → 安裝筆記本 `voicebridge` → 完成。

## 主界面
左上角 logo、設定、任務列表、右下角橙色加號生成新任務；
進階選項：翻譯路線、畫質 1080/720、顯卡數量、開啓動畫、水印、唱歌保留原唱。

## 架構
Workers 界面/用戶/排隊，D1 數據庫存用戶、任務、成片；
顯卡橋接派用戶自己 Kaggle 筆記本，模型存 Kaggle 硬盤掛載，用完熄機唔燒額度。

Apache-2.0 開源。主項目：https://github.com/lcyeric123/VoiceBridge

登錄：只用密碼，喺 Cloudflare 變數設定 `PASSWORD`，唔需要用戶名稱。
