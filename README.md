# HK Stock EMA Cross Scanner & Auto-Backtest (1D)

自動化港股日線（1D）EMA 交叉掃描與週末回測系統（移植自 [`EMA-Cross-Scan`](https://github.com/JamesssssW/EMA-Cross-Scan)），於每個港股交易日收市後自動掃描高流動性港股池，將**11 大板塊寬度**、**強勢板塊過濾後嘅金叉／死叉訊號**及 **週末勝率對比報告**以手機友善排版推送至 Discord。

---

## 核心功能

* **貼合港股流動性嘅動態選股池：** 橫跨香港交易所（`HKG`）Yahoo 官方 11 大板塊，按**3 個月日均成交金額（HKD）**排序取前 `500` 隻活躍港股（門檻已按港股成交額校正為 `≥ HK$1,000 萬`、股價 `≥ HK$1.5`、市值 `≥ HK$20 億`），並額外固定納入 **6 隻**港股核心 ETF（`2800.HK`、`2828.HK`、`3033.HK`、`3110.HK`、`2823.HK`、`2840.HK`）。
* **複合 EMA 策略：** 計算 5/8/13/21 複合 EMA 再取 EMA(2)（`AVG_EMA`），偵測上穿／下穿 20 期移動平均線（`BOUND`），演算法與富途牛牛對齊；自動靜默略過 K 線不足 30 支嘅新股。
* **恒指（`^HSI`）相對強弱與強勢板塊過濾：** 預設個股金叉須滿足「所屬板塊多頭佔比高於 50% **或** 板塊中位數 RS（相對 `^HSI`）為正」先推播（核心 ETF 與死叉離場訊號自動豁免）。
* **手機端 Discord 優化：** 內建 200+ 隻常見港股中文簡稱、富途牛牛 5 位數 `-HK` 直達連結、按板塊分組及 5,500 字元自動分批保護。
* **週末 A/B 自動回測：** `signals_log_1d.csv` 同步留底 `PASSED` 與純被弱板塊攔截嘅 `FILTERED_SECTOR_ONLY` 金叉，每逢週六自動統計訊號後 **5 / 10 / 20 個交易日**嘅勝率、均報、盈虧比、相對 `^HSI` 超額報酬（Alpha）、MAE／MFE 及 8 成贏單回撤止損參考。

---

## 排程架構（零額外 Cloudflare Cron 配額）

| Workflow 檔案 | 觸發方式與時間 | 澳門／香港時間（HKT） | 主要用途 |
| :--- | :--- | :--- | :--- |
| `ema_alert_1d.yml` | 搭單 `HK-Stock-RS-Bot` 的 Cloudflare Worker (`hk-stock-rs-scheduler`) `08:40 UTC` | 週一至五 `16:40` | 掃描前 500 隻活躍港股＋6 ETF，推播 1D 報告並更新 `sent_state_1d.json` 及 `signals_log_1d.csv` |
| `weekly_backtest.yml` | GitHub Actions `cron: "30 2 * * 6"` | 週六 `10:30` | 讀取 `signals_log_1d.csv`，計算相對 `^HSI` 的 5/10/20 日勝率與 Alpha 並推送 Discord |
| `syntax_check.yml` | 每次 Push 修改 `*.py` | 即時 | 編譯檢查 `main.py`、`backtest_log.py`、`hk_names.py` |

---

## Discord Secrets 設定

前往 GitHub 儲存庫 **Settings → Secrets and variables → Actions → New repository secret** 設定：

| Secret 名稱 | 是否必填 | 接收內容 | 未設定時嘅退回行為 |
| :--- | :---: | :--- | :--- |
| `DISCORD_WEBHOOK_URL` | **必填** | 港股 1D 日線掃描主報告（支援多個以逗號／換行分隔） | 改為終端機輸出預覽 |
| `DISCORD_WEBHOOK_URL_2` / `_3` / `DISCORD_WEBHOOK_URLS` | 選填 | 額外同步推送頻道 | 只推播至已設定嘅 Webhook |
| `DISCORD_WEBHOOK_URL_BACKTEST` | 選填 | 週末 1D 回測勝率對比報告 | 自動退回發送至 `DISCORD_WEBHOOK_URL` |
| `DISCORD_ERROR_WEBHOOK_URL` | 選填 | 語法失敗、局部抓取失敗與腳本異常警報 | 自動退回主頻道 Webhook |

> 並確認 **Settings → Actions → General → Workflow permissions** 已啟用 **Read and write permissions**，讓 Actions 可自動更新 `sent_state_1d.json` 與 `signals_log_1d.csv`。

---

## 主要篩選參數（`main.py`）

| 參數名稱 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `MAX_TICKERS` | `500` | 全局按日均成交額保留嘅港股上限（另加 6 隻 ETF） |
| `MIN_PRICE` / `MIN_MARKET_CAP` | `HK$1.5` / `HK$2B` | 最低股價與市值門檻（港元） |
| `MIN_DOLLAR_VOL_3M` | `HK$10,000,000` | 3 個月日均成交金額下限（1,000 萬港元） |
| `BUY_MAX_PCT_CHG` | `8.0%` | 金叉當日升幅上限，避免追高急拉股 |
| `BUY_REQUIRE_STRONG_SECTOR` | `True` | 是否啟用強勢板塊金叉過濾（ETF 與死叉豁免） |
| `RS_BENCHMARK` | `"^HSI"` | 相對強弱（RS）與回測 Alpha 基準 |
| `CHART_LINK_PROVIDER` | `"futunn"` | 超連結平台：`"futunn"` / `"tradingview"` / `"yahoo"` / `"none"` |

---

## 本機執行與預覽

```bash
pip install -U -r requirements.txt
python -m py_compile main.py backtest_log.py hk_names.py

# 不設 Webhook 時直接於終端機預覽完整 Discord 報告內容
FORCE_SEND=true python main.py
python backtest_log.py
```
