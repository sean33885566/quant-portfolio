# 林宇軒｜台股量化研究與機器學習

**首頁** · [選股](projects/taiwan-equity-ml.md) · [投組](projects/portfolio-construction.md) · [多空](projects/portfolio-hedging.md) · [本金](projects/portfolio-comparison.md) · [市場](projects/market-state-research.md) · [資料](projects/financial-data-quality.md)

**個人研究**　以 Python 與 LightGBM 建立台股選股排名，將成交量、交易成本與交割限制納入投組模擬，逐日核對帳戶淨值。

[合成資料與測試 ↗](https://github.com/sean33885566/quant-ml-research/tree/review/synthetic-model-monitoring) · [金融資料異常查核](projects/financial-data-quality.md)

<picture>
  <source media="(max-width: 740px) and (prefers-color-scheme: light)" srcset="assets/overview-mobile-light.svg">
  <source media="(max-width: 740px) and (prefers-color-scheme: dark)" srcset="assets/overview-mobile-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/overview-light.svg">
  <img src="assets/overview-light.svg" alt="2019/02–2026/05 各天期日均 RankIC 0.138–0.166。千萬元 66 日純多模擬（事後選例）在 2019/05–2026/11 費後年化 24.49%。相對成交金額的分布預測誤差（CRPS）較近三年歷史分布降低 52.8%。FinLab 回覆新增 228,073 個財報非空值。" width="100%">
</picture>

## 從選股排名到費後報酬

**[1,000 萬元純多模擬](projects/portfolio-construction.md)**　以[個人費率](projects/portfolio-construction.md#回測設定)模擬 28,278 筆成交，依交易及股務紀錄重建 1,846 個交易日的淨值，逐日核對相符。66 日為事後選例，2026/08–11 沿用同版模型。

<picture>
  <source media="(max-width: 740px) and (prefers-color-scheme: light)" srcset="assets/scorecard-mobile-light.svg">
  <source media="(max-width: 740px) and (prefers-color-scheme: dark)" srcset="assets/scorecard-mobile-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/scorecard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/scorecard-light.svg">
  <img src="assets/scorecard-light.svg" alt="1,000 萬元、66 日純多費後模擬。全期年化 24.49%，夏普 1.384，索提諾 1.873，最大回撤 −27.90%，大盤 β 0.626。下方連結提供三段數值。" width="100%">
</picture>

**相較 0050 含息，純多投組的費後年化報酬前段高 8.59 個百分點，後段低 43.54 個百分點，全期低 1.52 個百分點。** 全期夏普、索提諾高於兩項基準，最大回撤較小，這三項差異均未達統計顯著。

以 2025 年 4 月為界事後分段。與 0050 比較平均對數報酬，前段與全期差異未達顯著，後段顯著落後。檢定未校正多重比較。

**大盤 β** 衡量投組日報酬對加權含息指數的敏感度。藍色粗體標示各段前四項指標的最佳值。0050 含息扣進出成本，加權含息指數未扣成本，差額以未捨入值計算。

[三段數據（前段、後段、全期）](projects/portfolio-construction.md#市場環境與回撤) · [淨值與年報酬](projects/portfolio-construction.md) · [本金與建倉](projects/portfolio-comparison.md) · [多空與避險成本](projects/portfolio-hedging.md)

## 研究成果

### [01　選股排名與訊號衰減](projects/taiwan-equity-ml.md)

以 LightGBM 預測 22、44、66、126 日報酬排名，四個天期各完成 90 次滾動驗證。2019/02–2026/05 的 1,770 個共同預測日中，日均 RankIC 為 **0.138–0.166**。2025 年 4 月後，四種天期的平均相關都下降。

[查看排名走勢與模型追蹤方法 →](projects/taiwan-equity-ml.md)

### [02　資金規模與投組風險](projects/portfolio-comparison.md)

比較五種本金的純多投組。使用同一組 66 日排名，本金從 1,000 萬增至 1 億元，日均持股從 **85 檔增至 137 檔**。

**[1 億元多空模擬](projects/portfolio-hedging.md)　避險效果與成本**

以事後選列的 66 日排名為例，保留同一帳戶的多單，計入空單損益與成本後，全期大盤 β 從 0.295 降至 **0.048**，最大回撤從 −13.29% 縮至 **−4.60%**，年化報酬從 8.21% 降至 3.94%。

|期間|費後年化|夏普|索提諾|最大回撤|大盤 β|
|---|---:|---:|---:|---:|---:|
|全期|3.94%|1.427|2.076|−4.60%|0.048|
|前段|3.64%|1.470|2.124|−3.59%|0.038|
|後段|5.03%|1.392|2.048|−4.60%|0.060|

2019/05–2026/11，以 2025/04 分段。採個人費率，含借券費與特殊結算。表中夏普與索提諾以零利率計算。改用年率 1.5% 時，多空全期分別為 **0.898、1.275**，低於 0050 含息的 **1.084、1.623**。

七種本金、三種天期共 21 組，加入空單後有 16 組回撤縮小，21 組年化報酬均下降。

### [03　市場量能與個股分化](projects/market-state-research.md)

以線性迴歸與歷史殘差預測未來 22 日的市場環境，尚未接入選股投組。相較近三年歷史分布，相對成交金額與個股分化的分布預測誤差（CRPS）分別降低 **52.8%** 和 **37.0%**，市場廣度誤差增加 2.1%。

### [04　金融資料品質與驗算](projects/financial-data-quality.md)

比對 XBRL 財報與交易資料，向 FinLab 回報缺值及欄位錯位。法人交易欄位由 AI 輔助篩查，再人工核對一筆證交所 T86 紀錄。平台回覆財報新增 **228,073 個非空值**。另以獨立計算流程核對 3,145 欄候選特徵，定位 19 欄數值差異。

## 研究工程與自動化測試

[合成資料程式範例 ↗](https://github.com/sean33885566/quant-ml-research/tree/review/synthetic-model-monitoring)　以 Ridge 示範投組權重與成本，以 LightGBM 展示逐月訓練和排名追蹤。預測當天檢查資料時點，等報酬到期後再評估排名。範例與台股研究使用不同資料。

[預測時點測試 ↗](https://github.com/sean33885566/quant-ml-research/blob/review/synthetic-model-monitoring/tests/test_prediction_availability.py) · [模型追蹤測試 ↗](https://github.com/sean33885566/quant-ml-research/blob/review/synthetic-model-monitoring/tests/test_model_monitor.py) · [部位與成本測試 ↗](https://github.com/sean33885566/quant-ml-research/blob/review/synthetic-model-monitoring/tests/test_portfolio.py)

> [!NOTE]
> 開發與驗算使用 AI 工具輔助。研究採歷史模擬，未實盤部署。部分財報含事後修訂，部分交易限制使用盤後資訊。策略與基準均未扣股利所得稅及二代健保補充保費。

---

**首頁** · [選股](projects/taiwan-equity-ml.md) · [投組](projects/portfolio-construction.md) · [多空](projects/portfolio-hedging.md) · [本金](projects/portfolio-comparison.md) · [市場](projects/market-state-research.md) · [資料](projects/financial-data-quality.md)

[財經資料來源：FinLab](https://finlab.finance/)
