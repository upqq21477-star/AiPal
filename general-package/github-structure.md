# 儲存庫結構（github-structure.md）

> 版本：v0.3.2（依 rules.md v0.3.2）

> 原則：專案包放 `general-package/`，代表圖放 `assets/`，不要全部混在一起。

## 儲存庫結構

```text
你的儲存庫名稱/
├── README.md                  # 入口說明：這個儲存庫是什麼、代表圖、先補什麼資料
├── assets/
│   └── avatar.webp            # 代表圖（AI 生成通用圖，非真人照片）
└── general-package/           # 通用版專案包
    ├── README.md
    ├── SETUP.md
    ├── config.example.yaml
    ├── rules.md
    ├── web-spec.md
    ├── github-structure.md
    ├── LIMITATIONS.md
    ├── CHANGELOG.md
    ├── capabilities.md
    ├── test-character.md
    ├── rebuild-test.md
    ├── status-evidence.md
    ├── expressions.md
    ├── publish-whitelist.md  # 白名單發布流程：什麼可以公開、發布前檢查表、歷史清理
    ├── layers.md             # 三層拆分：A 安全政策／B 通用引擎／C 角色包
    ├── personality-schema.md # 人格資料契約：L0–L4 Schema 與人格模組（只做結構，不填內容）
    ├── operations.md         # 運行可靠性：交辦狀態機、量尺雙分量、更新回滾、推演檢查清單
    ├── evolution.md          # 人格演化機制：什麼能變、壓力疲勞、決策風險、漂移量化
    └── sample/                 # 展示網頁樣品（index.html＋README.md）
```

## 什麼可以推、什麼不要推

- 可以推：上面結構圖裡的全部檔案（README、專案包、代表圖）。發布流程見 [publish-whitelist.md](publish-whitelist.md)：只有白名單裡的七類可以公開，發布前要跑完檢查表。
- 不要推：`config.yaml`（你自己的設定檔，複製範本改出來的那份）、夥伴的對話紀錄、長期記憶、交辦紀錄、原始快照、私人筆記。
- 絕對不要推：帳號、密碼、token、金鑰、真實人物資料（姓名、生日、命盤、照片、對話截圖）、創作者私有測試／驗證材料。
- 設定檔範本（`config.example.yaml`）裡的人物基礎設定全部留空，推上去是安全的；你自己的 `config.yaml` 不要推。

## 命名規則

- 檔案用英文小寫加連字號，例如 `config.example.yaml`。
- 代表圖固定叫 `assets/avatar.webp`，換圖時直接覆蓋這個檔，不要改檔名。
- 版本號用 `v0.1.0` 這種三段式，改動一次加一版，紀錄寫進 [CHANGELOG.md](CHANGELOG.md)。

## 分頁改名與系統紀錄

- 這個專案包沒有分頁資料夾，不用管分頁改名同步。
- 重要的系統變動（例如改規則、換儲存方式）在 [CHANGELOG.md](CHANGELOG.md) 記一筆。
