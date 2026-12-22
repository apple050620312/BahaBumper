# Bahamut Bumper

在 Pterodactyl Generic Python Egg 執行的巴哈自推程式。一個帳號對應一篇自己的文章，預設每天台北時間 20:30 依序處理。程式確認當天回覆後，才會清理符合條件的舊回覆。

## 快速開始

需要 Python 3.11 以上。

1. 將 `main.py`、`bahamut_bumper/`、`requirements.txt` 和 `.env.example` 上傳到伺服器根目錄，然後安裝套件。

   ```sh
   python -m pip install --user -r requirements.txt
   ```

2. 將 Pterodactyl 的啟動指令設為 `python main.py`，啟動一次。程式會建立 `.env` 設定檔，然後結束。

3. 打開 `.env`，填好最上方三項。

   ```dotenv
   BAHAMUT_ACCOUNT=alice123
   BAHAMUT_PASSWORD=你的密碼
   BAHAMUT_TARGET_URL=https://forum.gamer.com.tw/C.php?bsn=60&snA=12345
   ```

4. 重新啟動，在 Console 輸入 `check`。看到「檢查通過」就完成了，之後每天會自動執行。

如果啟動時已過當天的執行時間，程式會立刻補推一次。不想補推時，先在 `.env` 設定 `RUN_MISSED_ON_START=false`。

`.env` 含有密碼，請勿分享或上傳到公開的地方。密碼含有空格、`#` 或引號時，請依 `.env` 內的說明加上引號。

## 多個帳號

在 `.env` 加入這一行，原本的帳號、密碼和網址三項就不會使用。

```dotenv
BAHAMUT_ACCOUNTS_FILE=data/accounts.json
```

接著建立 `data/accounts.json`，每個帳號填一篇文章。

```json
[
  {
    "account": "alice123",
    "password": "alice 的密碼",
    "target_url": "https://forum.gamer.com.tw/C.php?bsn=100&snA=101"
  },
  {
    "account": "bob456",
    "password": "bob 的密碼",
    "target_url": "https://forum.gamer.com.tw/C.php?bsn=60&snA=12345"
  }
]
```

## Console 指令

| 指令 | 用途 |
|---|---|
| `check` | 驗證各帳號登入、文章擁有權和回覆表單 |
| `status` | 查看各帳號最近一次執行結果 |
| `once` | 立即執行正式發文與舊文清理 |
| `next` | 查看下次排程 |
| `login-test [帳號]` | 單獨測試密碼登入 |
| `help` | 查看全部指令 |

一般 Shell 可執行 `python main.py --check` 或 `python main.py --status`。`data/status.json` 記錄最近一次結果。某個帳號失敗時，其餘帳號仍會執行，排程只重試符合重試條件的帳號。

## 登入失敗

若登入 API 回傳 HTTP 403、429 或暫時無法連線，程式會先驗證已保存的 Cookie。論壇確認帳號與文章擁有權後才會繼續。403 或 429 且 Cookie 也無法使用時，該帳號會停止當天的自動重試。主機商可用日誌中的 HTTP 狀態與 Cloudflare Ray ID 協助排查。

需要補上備用 Cookie 時，可在瀏覽器登入後，將匯出的巴哈 Cookie 保存到該帳號資料夾的 `cookies.json`，再執行 `check`。若要直接使用匯出的 Cookie，可為該組設定 `"auto_mobile_login": false`。單帳號模式使用 `AUTO_MOBILE_LOGIN=false`。

## 常用設定

排程、回覆、重試和登入等完整設定都列在 [.env.example](.env.example)。

需要 Discord 通知時，把 Webhook URL 放在 `data/discord_webhook.txt`。若要在失敗通知中標註使用者，可設定 `DISCORD_ATTENTION_USER_ID`。可用 Console 的 `test-notification` 確認。

### 同一天只回覆一篇文章

若板規要求同帳號一天只在其中一篇文章回覆，單帳號可將其他文章網址填入 `BAHAMUT_GUARD_URLS`，以逗號分隔。多帳號則在該組加入 `"guard_urls": ["文章網址"]`。

### 使用密碼檔

不想把密碼寫在設定裡時，可改用只含密碼的純文字檔。若設定裡也填了密碼，以設定為準。

- 單帳號：`data/bahamut_password.txt`
- 多帳號：`data/accounts/account-帳號/bahamut_password.txt`，資料夾名稱中的帳號使用小寫

多帳號可用 `password_file` 和 `cookie_file` 指定其他位置，相對路徑以 `accounts.json` 所在資料夾為準。

## 專案結構

| 檔案 | 責任 |
|---|---|
| `main.py`、`bahamut_bumper/cli.py` | 啟動與 Console 指令 |
| `bahamut_bumper/config.py` | 服務設定與帳號設定 |
| `bahamut_bumper/scheduler.py` | 每日排程、逐帳號執行與重試 |
| `bahamut_bumper/workflow.py` | 每篇文章的檢查、發文與舊文清理 |
| `bahamut_bumper/auth.py`、`forum.py` | 登入、論壇請求與頁面解析 |
| `bahamut_bumper/state.py`、`notifications.py` | 狀態檔、執行鎖和 Discord 通知 |
| `tests/` | 離線測試 |

執行離線測試使用 `python -B -m unittest`。`.env` 和存放執行資料的 `data/` 都由 Git 忽略。

需要部署用的 ZIP 時，可從 Git 封裝。

```sh
git archive --format=zip --output=BahamutBumper.zip HEAD main.py bahamut_bumper requirements.txt .env.example
```
