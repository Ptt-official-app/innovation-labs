# 系統架構

依 2026-12-29 的程式碼整理。實線表示程式碼中已有的連接；虛線表示尚未接上、或還沒確認。

```mermaid
flowchart TB
    subgraph user["使用者端"]
        clients["網頁 / iOS / Android"]
        hipki["讀卡機 + HiPKI"]
    end

    subgraph project["本專案的服務"]
        backend["pttbbs-backend（中台）<br/>登入、OIDC、快取"]
        gobbs["go-pttbbs<br/>Go 版 BBS 核心"]
        verifier["go-zkid-verifier<br/>驗證伺服器"]
        store[("MongoDB / Redis")]
        lemmy["Lemmy 伺服器<br/>+ PostgreSQL / pictrs"]
        data[("BBS 檔案與共享記憶體")]
    end

    subgraph upstream["c-pttbbs（ptt/pttbbs）"]
        mbbsd["mbbsd"]
        nest["nest.svc<br/>文章、推文、投票<br/>Lemmy API"]
    end

    prod["正式站 PTT"]

    hipki -->|卡片簽章| clients
    clients -->|HTTP API| backend
    backend -->|HTTP / gRPC| gobbs
    backend -->|轉發 /challenge、/link-verify| verifier
    backend --> store
    backend --> lemmy
    gobbs --> data
    mbbsd --> data
    mbbsd -.-> nest
    nest -.->|快取檔案| data
    prod -.->|原用 rsync，改版後停用| data
    gobbs -.->|規劃：改由 Lemmy API 取得資料| nest
    clients -.->|尚未接上| nest
```

## 元件

| 元件 | 程式庫 | 說明 |
| --- | --- | --- |
| 中台 | [pttbbs-backend](https://github.com/Ptt-official-app/pttbbs-backend) | 客戶端只和它溝通。驗證成功後把使用者標記為已驗證且滿 18 歲。 |
| BBS 核心 | [go-pttbbs](https://github.com/Ptt-official-app/go-pttbbs) | 直接讀寫 BBS 的檔案與共享記憶體，提供 API 給中台。 |
| 驗證伺服器 | [go-zkid-verifier](https://github.com/ethereum/go-zkid-verifier) | 驗證零知識證明。中台以 `ZK_PREFIX` 指定位置。 |
| c-pttbbs | [pttbbs](https://github.com/ptt/pttbbs) | 原版 BBS。最近改版後，文章改由 `nest.svc` 保存。 |

網頁版目前直接呼叫驗證伺服器，尚未經過中台。

## 待確認

- 開發站原本用 rsync 取得正式站的資料，c-pttbbs 改版後停用，目前只收到 12/14 以前的文章。改由 Lemmy API 取得的方式見 [#17](https://github.com/Ptt-official-app/innovation-labs/issues/17)。
- go-pttbbs 的文章檔頭格式看起來仍是舊版，和改版後的 c-pttbbs 不一致（讀程式碼推斷，尚未實測）。
- `nest.svc` 的 Lemmy API（v3）能否供外部 App 使用？中台使用的是 Lemmy v4。
