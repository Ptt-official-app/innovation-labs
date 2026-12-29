# PTT Innovation Labs

PTT 隱私保護身分驗證的實驗專案。這裡放規格、文件，以及跨程式庫的問題追蹤；程式碼在各自的程式庫。

## 進行中：自然人憑證（MOICA）登入

使用者用自然人憑證產生零知識證明，PTT 只拿到驗證結果與匿名識別，不取得憑證內容。

```
讀卡機 / HiPKI ──> 網頁或 App（產生證明） ──> go-zkid-verifier（驗證）
```

### 目前狀態（2026-12-28）

- 電路已改為兩次卡片簽章（`app_id` 與每次連線的 session message），版本 `RSA-X.509-Cert-v2.1.0`。
- 驗證器的 `main` 已支援 v2.1.0。
- 網頁與 App 的客戶端**尚未**跟上，目前無法直接對新版驗證器完成驗證。網頁版只在開發機上以本機修改跑通。
- 尚無公開的測試站。

### 相關程式庫

| 用途 | 程式庫 |
| --- | --- |
| 電路、證明器、網頁版（`wallet-unit-poc/web`） | [ethereum/zkID](https://github.com/ethereum/zkID/tree/RSA-X.509-Cert)（`RSA-X.509-Cert` 分支） |
| 驗證伺服器 | [ethereum/go-zkid-verifier](https://github.com/ethereum/go-zkid-verifier) |
| 網頁範例 | [PTT-OpenAC-Web](https://github.com/Ptt-official-app/PTT-OpenAC-Web)，fork 自 [web example](https://github.com/ethereum/openac-taiwan-citizen-digital-certificate-web-example) |
| App 範例 | [iOS](https://github.com/privacy-ethereum/openac-taiwan-citizen-digital-certificate-ios-example)、[Android](https://github.com/privacy-ethereum/openac-taiwan-citizen-digital-certificate-android-example) |
| SDK | [Swift](https://github.com/privacy-ethereum/openac-rsa-x509-swift)、[Kotlin](https://github.com/privacy-ethereum/openac-rsa-x509-kotlin)、[JS](https://github.com/privacy-ethereum/openac-rsa-x509-js) |

### 文件

- [系統架構](docs/architecture.md)
- [Demo 與部署注意事項](docs/demo.md)
- [效能數據](docs/benchmarks.md)

## 規格

| 規格 | 狀態 |
| --- | --- |
| [Telecom VC 真人驗證](specs/telecom-vc-personhood/README.md) | raw（草稿） |

## 回報問題

請開 [issue](https://github.com/Ptt-official-app/innovation-labs/issues)。
這是公開程式庫：請勿貼上憑證、卡號、個資或金鑰。安全漏洞請私下聯絡維護者。
