[首頁](../README.md) · [選股](taiwan-equity-ml.md) · [投組](portfolio-construction.md) · [多空](portfolio-hedging.md) · [本金](portfolio-comparison.md) · [市場](market-state-research.md) · **資料**

# 金融資料品質與 FinLab 回報紀錄

我比對原始申報與交易紀錄，向 FinLab 提交可重現的異常案例。**平台回覆歷史財報新增 228,073 個非空值**，股東權益仍有部分季度待處理。

[財報申報來源](https://mops.twse.com.tw/mops/)　·　[三大法人交易資料](https://www.twse.com.tw/zh/trading/foreign/t86.html)　·　[FinLab 討論串](https://discord.com/channels/897386624067969034/1462088675457499268)（需頻道權限）

## 財報回補的回覆紀錄

以 2016 年前三季的申報資料為例，逐季對照 XBRL 與平台欄位，找出已申報但平台缺漏的值。FinLab 於 2026/02/05 回覆，2015 年第一季至 2018 年第四季的歷史財報新增 **228,073 個非空值**。這是平台回報的補值規模，未由我全量複驗。

![平台回覆補值範圍](../assets/evidence/data-quality/financial-report-fix.png)

<details>
<summary>查看平台確認缺值的較早回覆</summary>

![確認財報缺值](../assets/evidence/data-quality/financial-report-ack.png)

</details>

## 從異常值追溯到原始資料

|項目|核對方式|平台回覆|
|---|---|---|
|財報|對照 XBRL 原始申報，逐季找出已有申報值但平台留空的欄位。|平台回報新增 228,073 個非空值。股東權益另列修復 14／53。|
|錯位|檢查買進股數減賣出股數是否等於買賣超，由 AI 輔助篩查，再以證交所 T86 人工核對一筆。|自動支援帳號指出 9 欄錯位，並回覆已回補。|
|負值|法人買進股數為負，確認欄位定義後逐日比對原始紀錄。|平台提及 41 個日期待校正，另說明負值處理進度。回覆未逐日列出負值案例。|

<details>
<summary>查看自動支援帳號對 9 欄錯位的說明</summary>

第二則訊息補齊欄位名稱，最後一則是自動支援帳號回覆已回補的紀錄。

![自動支援帳號說明欄位錯位](../assets/evidence/data-quality/institutional-field-shift-bot.png)

</details>

<details>
<summary>查看平台人員對負股數和校正日期的說明</summary>

![平台人員說明負值校正](../assets/evidence/data-quality/institutional-negative-value-fix.png)

</details>

截圖保留原回覆及各自的日期。討論串需要 Discord 頻道權限，三大法人資料可另透過證交所查詢。

## 特徵計算的交叉驗算

另一項工程工作是為資料管線升級建立獨立驗算流程。這批特徵與選股回測使用的版本不同。我先核對缺值位置，再比較非缺值的計算結果，將差異縮小到可逐欄追查的範圍。

|檢查|欄位數|結果|
|---|---:|---|
|候選特徵|3,145|缺值位置一致，3,126 欄通過數值核對，19 欄有差異。|
|同名特徵定義|100|公式不同 28 欄，缺值規則不同 88 欄，其中 16 欄重疊。|
|依定義重新計算|100|上述 100 欄通過數值與缺值位置核對，僅供歷史分析。|

[查看合成資料的時序切分與標籤到期測試 ↗](https://github.com/sean33885566/quant-ml-research/blob/review/synthetic-model-monitoring/tests/test_validation.py)

> [!NOTE]
> 兩輪檢查分開統計。後一輪的 100 欄通過，無法推論首輪 19 欄差異已消除，或所有特徵在預測當下均可取得。

## 歷史回測如何處理營收修訂

在獨立的合成案例中，營收從 100 修訂為 120。供應商更新後，本機晚一小時才入庫。這段時間內，重建本機模型輸入仍應採用 **100**。我用自動化測試確認後續修訂不會改寫先前的查詢結果。

[查看營收版本對照表、程式與測試 ↗](https://github.com/sean33885566/quant-ml-research/blob/review/synthetic-model-monitoring/docs/data_quality_audit.md)

[回到選股模型與資料時點 →](taiwan-equity-ml.md)

---

[首頁](../README.md) · [選股](taiwan-equity-ml.md) · [投組](portfolio-construction.md) · [多空](portfolio-hedging.md) · [本金](portfolio-comparison.md) · [市場](market-state-research.md) · **資料**

[財經資料來源：FinLab](https://finlab.finance/)
