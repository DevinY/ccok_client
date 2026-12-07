# ccok

把 Colab（或任何機器）上的本機服務，開到你電腦的 `localhost`。  
只用 Python 3 標準庫，不用裝套件。

通道與登入由 **ccok.ccc.tc** 提供，一般用戶不必自架 server。

## Colab 合規說明（風險自負）

本工具可在自有機器或 Colab 上使用。若你在 **Google Colab** 執行 `gpu`／`auth` 並開反向隧道，請自行對照官方兩層規範：

| 規範 | 定位 | 與本工具相關的重點 |
|------|------|-------------------|
| [附加服務條款（繁中）](https://research.google.com/colaboratory/intl/zh-TW/tos_v6.html) | 法律／契約底線 | 禁止分享／借用帳號、未經授權存取，以及販售、出租或以其他方式讓第三方直接或間接存取 Colab |
| [FAQ：受限制活動](https://research.google.com/colaboratory/faq.html#disallowed-activities) | 機房風控 | 全體 runtime 禁：無關互動運算的網頁服務、連遠端 proxy、多帳號規避等；**僅免費且無正 CU** 另禁：SSH／遠端桌面、主要繞過 notebook 改走 Web UI（付費並維持正 CU 可解除這段） |

**合理用法（本工具設計情境）：** 執行階段內確實在做 GPU／TPU 互動運算（例如 ComfyUI 生圖／生影），再以反向隧道把 Web UI／API 連回你自己的前端操作，屬「與互動運算相關」的自用開發。附加條款未禁止這類自用反向隧道；FAQ 對「主要改走 Web UI／遠端控制」的額外限制，官方寫明可用付費方案並維持正運算單元餘額拿掉。

**請勿：**

- 把 Colab 當免費 VPS 對外架站、串流、檔案站，或當流量跳板  
- 出售／出租／轉讓算力，或對外開放不特定第三方排隊的共享池  
- 用爬蟲／無頭瀏覽器自動登入、繞過驗證碼操控 Colab 網頁  
- 多組免費帳號聚合繞過單帳號用量上限  
- 挖礦、P2P／Torrent、攻擊、破解、侵權 deepfake 等絕對紅線行為  

**建議檢核：** 單一付費帳號自用、隧道只綁個人控制端不公開給第三方、有真實模型運算負載、結束後手動 Terminate session。

是否合規與後果（runtime 中止、運算單元不退、帳號限制等）由**你自己**負責；作者與通道維護者不保證、也不承擔因此產生的任何損失。正式服務請用你自己控管的主機。使用本軟體即表示你了解並接受以上風險。

## 最快：接進自己的 AiCenter 帳號

Colab 或自己電腦已經跑著 ComfyUI（例如 8188），一行就好：

```bash
git clone --depth 1 https://github.com/DevinY/ccok_client.git
cd ccok_client
python3 ccok auth aicenter 8188
```

畫面會印出 **6 碼配對碼**與確認連結（`https://ai.ccc.tc/colab/pair?code=XXXXXX`）。
打開連結登入 AiCenter 按「確認連接 ComfyUI 通道」，或到 AiCenter「設定 > Colab」輸入 6 碼。
確認後 AiCenter 自動把你的 ComfyUI 主機設成 `http://ccok:17422`，不用開防火牆、不用填網址、不用設 MCP。
程式要留著；網路斷掉會自動重連，配對碼 10 分鐘沒確認會自動換一組。

省略埠時預設 8188；ComfyUI 聽別的位址可寫 `python3 ccok auth aicenter 192.168.1.20:8188`。

## LINE 連線

**Colab**（假設服務聽在本機 80，例如 nginx）：

```bash
git clone --depth 1 https://github.com/DevinY/ccok_client.git
cd ccok_client
chmod +x ccok
./ccok auth line 80
```

打開印出的 Login Page，用 LINE 登入。成功後會顯示**連線碼**（頁面可一鍵複製），Colab 會自動掛上通道。

**你的電腦：**

```bash
./ccok <連線碼> 8088
```

瀏覽器開 http://127.0.0.1:8088/ 。程式要留著，關掉就斷線。

（可選）寫進 `.env`，就不用每次 export：

```bash
cp .env.example .env
```

預設已指向官方通道；`.env` 不要提交。

## Colab 注意

- `%cd` 與 `!指令` 不要寫在同一行  
- 若出現 `Unable to read current working directory`，先 `%cd /content` 再重新 clone  

## 進階：MCP 金鑰（AiCenter）

若你已有 AiCenter MCP 金鑰：

```bash
# .env 內設定 CCOK_TOKEN=aic_mcp_…
./ccok gpu          # Colab，上游預設 127.0.0.1:8188
./ccok 8818         # 本機開埠
```

AiCenter「設定 > ComfyUI 主機」填 `http://ccok:17422`，Token 留空。
