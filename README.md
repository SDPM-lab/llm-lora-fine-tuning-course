# LLM LoRA Fine Tuning

介紹大型語言模型的 LoRA 微調技術，涵蓋理論基礎、訓練流程、Tokenizer 原理與實作 Lab，幫助學員實際微調出能創作歌詞的 LLM 模型。

> **狀態：** 本專案為 2025 年課程教材，最後一次提交為 2025-07-27，之後未再維護。

- [課程簡報 (PPT)](https://github.com/SDPM-lab/llm-lora-fine-tuning-course/blob/main/docs/presentations/2025%E6%99%BA%E6%85%A7%E5%89%B5%E6%96%B0%E9%97%9C%E9%8D%B5%E4%BA%BA%E6%89%8D-%E5%A4%A7%E5%9E%8B%E8%AA%9E%E8%A8%80%E6%A8%A1%E5%9E%8BLoRA%E5%BE%AE%E8%AA%BF%E8%A8%93%E7%B7%B4.pptx)
- [Example Code：歌詞創作 AI - LoRA 微調實戰](https://github.com/SDPM-lab/llm-lora-fine-tuning-course/blob/main/lyrics-llm-lora-demo.ipynb)　[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SDPM-lab/llm-lora-fine-tuning-course/blob/main/lyrics-llm-lora-demo.ipynb)

## 內容

| 檔案 | 說明 |
| --- | --- |
| `lyrics-llm-lora-demo.ipynb` | 實作 Lab：以約 20 首不同風格的歌詞當訓練資料，用 LoRA 微調 `google/gemma-3-1b-it`，並建立 Gradio 網頁介面 |
| `cross-entropy.ipynb` | 補充說明：用 NumPy / Matplotlib 畫出 log、Entropy 曲線，並計算 Cross Entropy 範例 |
| `docs/presentations/` | 課程簡報 |
| `docs/images/` | 簡報用的 log 與 entropy 圖 |

### 實作 Lab 流程

`lyrics-llm-lora-demo.ipynb` 依序包含：

1. 環境設置與套件安裝
2. 準備歌詞創作訓練資料（流行、搖滾、民謠、說唱、古風、爵士等）
3. 從 Hugging Face 下載基底模型 `google/gemma-3-1b-it` 到 `hf_models/gemma-3-1b-it`
4. 載入模型與分詞器
5. 設定 LoRA（`r=8`、`lora_alpha=16`、`lora_dropout=0.1`，目標模組 `q_proj`、`v_proj`）
6. 訓練前先測試模型的作詞能力
7. 資料前處理（85% 訓練 / 15% 驗證，最大長度 384 tokens）
8. 訓練與評估函式
9. 開始訓練（預設 32 epochs、學習率 `5e-5`、batch size 3）
10. 將 LoRA 權重存到 `./output/lyrics_lora`
11. 重新載入微調後的模型
12. 測試訓練後的作詞效果
13. 建立 Gradio Web UI（`demo.launch(share=True)` 會產生公開分享連結）

## Setup

- Python：3.11（Notebook 以 3.11.13 執行）
- 建議使用有 CUDA GPU 的環境；沒有 GPU 時會改用 CPU 與 float32，速度很慢

### 在 Google Colab 執行（Notebook 預設方式）

Notebook 使用 `google.colab.userdata` 讀取 Hugging Face token，請先在 Colab 左側「密鑰」中新增名為 `HF_TOKEN` 的項目，再依序執行每個儲存格。第一個儲存格會自動安裝所需套件。

### 在本機執行

```bash
pip install torch transformers peft gradio tqdm matplotlib
```

下載基底模型：

```bash
pip install -U "huggingface_hub[cli]"

huggingface-cli login --token <your-huggingface-token>

SAVE_PATH="hf_models/gemma-3-1b-it"
MODEL_NAME="google/gemma-3-1b-it"
huggingface-cli download ${MODEL_NAME} --local-dir ${SAVE_PATH}
```

Gemma 模型需要先在 Hugging Face 模型頁面同意使用條款才能下載。在本機執行時，請把 Notebook 中 `from google.colab import userdata` 與 `userdata.get("HF_TOKEN")` 的部分改成你自己的 token 讀取方式（或直接用上面的指令先登入並下載模型）。

`hf_models/`、`output/` 與 `.gradio/` 已列在 `.gitignore` 中，不會被提交。
