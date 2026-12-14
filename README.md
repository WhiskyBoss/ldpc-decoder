# LDPC 信念傳播解碼器 LDPC Decoder

單一自包含 `index.html`（零外部相依），在 Tanner 圖上以訊息傳遞解碼正規 LDPC 碼，並以 Monte Carlo 繪製 BER 瀑布曲線。

## 功能

- 正規 (d_v, d_c) LDPC 隨機建構（固定種子可重現）：n=96/192/384、(3,6)/(2,4)/(3,4) 等碼率；編碼由 H 零空間基底（GF(2) 高斯消去）產生隨機碼字。
- 通道：BPSK+AWGN（LLR=2y/σ²，σ 由 E_b/N₀ 與碼率換算）或 BSC 硬判決 LLR。
- 解碼：sum-product（2·atanh Π tanh 精確校驗更新）、min-sum、normalized min-sum（×0.75）；外在資訊原則、syndrome 提前停止。
- 單幀結果：原始/解碼錯誤數、迭代次數、syndrome 重量，傳送/接收/解碼位元格逐位對照。
- 小碼（n=24）Tanner 圖單步迭代視覺化：變數節點顏色/大小表判決與 |LLR|，校驗節點表是否滿足。
- BER 瀑布曲線 Monte Carlo（每點 60–600 幀）對照未編碼 BPSK 理論值 Q(√(2E_b/N₀))；0 錯誤點以 1/總位元數上限標記。
- `window.__app` 暴露 `makeLDPC`、`encodeRandom`、`decodeLLR`、`simulateBER`、`uncodedBer`、`qFunction` 等核心函數供測試。

## 免責聲明

非營利教育用途之教學模型；LDPC 碼為隨機建構之示意碼（非 DVB-S2 / 5G NR 等標準碼），BER 為本機 Monte Carlo 模擬結果，僅供學習參考，不代表任何實際通訊系統性能。
