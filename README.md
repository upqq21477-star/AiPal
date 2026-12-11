# AiPal 通用版 AI 秘書／夥伴

![AiPal 代表圖](assets/avatar.webp)

> 一句話：這是一份「讓別人的 Muse 也能幫那個人做出自己的 AI 秘書／夥伴」的說明書和範本。
> 這不是程式碼，是給你的 Muse 的規格書，夥伴頁面由你的 Muse 照規格重建。
> 你的夥伴可以跟你聊天、記住長期的事，還可以把你交辦的事原封不動傳給主聊天室的 Muse 去做，做完在主聊天室回報。

## 這張代表圖

`assets/avatar.webp` 是 AI 生成的代表圖（親切的 AI 秘書形象：長髮、深藍西裝外套、米白襯衫、白色耳機、明亮辦公室背景），不是真人照片。換成你自己的夥伴形象時，把這張圖換掉就好，檔名保持 `assets/avatar.webp`。

## 這個專案包是給誰用的

- 給想自己做一個「AI 秘書／夥伴」的人：你想要一個固定的人格陪你聊天、幫你記事、幫你把指令傳給主聊天室做事。
- 給你的 Muse：你的 Muse 讀完這份專案包，就能照著裡面的教學、設定檔範本、人格規則和頁面規格，幫你從零建立屬於你自己的版本。

## 它不是什麼

- 它不是一個裝好就能直接用的程式，裡面沒有現成可執行的夥伴頁面程式碼。
- 它不會帶走原作者的夥伴人格、記憶、交辦紀錄、主聊天室授權和排程。每個人都要用自己的設定重新建立一次（見 [general-package/LIMITATIONS.md](general-package/LIMITATIONS.md)）。
- 它不包含任何真實帳號、密碼、token 或真實人物資料。檔案裡的人物資料全部留空待補，不要憑空編造。

## 先補資料，才能建立完整夥伴性格

這個專案包的人物基礎設定目前全部留空，**請先補齊下面這些資料**，補齊後你的 Muse 才能建立完整的夥伴性格：

| 欄位 | 說明 | 狀態 |
| --- | --- | --- |
| 姓名 | 夥伴叫什麼名字 | ☐ 待補（必填） |
| 性別／形象 | 性別、年齡感、外觀描述（代表圖只是參考） | ☐ 待補（必填） |
| 星座 | 依出生日期推算，不要憑空編 | ☐ 待補（選填） |
| 命盤 | 出生年月日＋時（精確到時辰），用來做命盤解析 | ☐ 待補（選填） |
| MBTI 詳細參數 | 四個維度的類型與強弱（例如 E/I 各幾分），不要只寫四個字母 | ☐ 待補（選填） |
| 語言風格 | 說話習慣、句尾、稱呼人的方式、幽默方式 | ☐ 待補（必填） |
| 招牌句 | 夥伴常說的、代表她的句子 | ☐ 待補（必填） |
| 擅長的事 | 她能幫你做什麼（聊天、記事、提醒、查資料、傳話交辦） | ☐ 待補（必填） |
| 不做的事 | 她不做的事（例如不幫你做決定、不碰錢、不對外發言） | ☐ 待補（必填） |

補資料的方法見 [general-package/SETUP.md](general-package/SETUP.md) 第二步。沒補齊之前，夥伴先用留空待初始化的設定聊，性格不會完整。

## 別人怎麼開始用：打開儲存庫，或把網址貼給自己的 Muse

1. **打開儲存庫就知道怎麼做**：儲存庫根目錄的 README.md 是入口，專案包本身放在儲存庫的 `general-package/` 資料夾。
2. **把網址貼給自己的 Muse**：把儲存庫網址貼給自己的 Muse，它會讀這個專案包、一步步指引完成設定：先補人物資料，再選存放模式，最後建立夥伴頁面。

## 快速開始總覽

1. 把這個專案包下載或 fork 到你自己的 GitHub（也可以直接把專案包放在 Muse 資料夾，不用先有 GitHub）。
2. 跟你的 Muse 說：「我要用 AiPal 通用版專案包，建立我自己的 AI 秘書」，把專案包的位置告訴它。
3. 先補人物基礎設定（上表九項），補齊後再往下走。
4. 選存放方式：GitHub 模式或 Muse 資料夾模式（見 [general-package/README.md](general-package/README.md)「兩種存放模式」）。
5. 設定檔照 [general-package/config.example.yaml](general-package/config.example.yaml) 複製一份改成自己的。
6. 先補齊表情與動作照片（照 [general-package/expressions.md](general-package/expressions.md) 清單，自己補或請 Muse 生成），再建夥伴頁面，不要建好頁面再回頭補。
7. 夥伴頁面照 [general-package/web-spec.md](general-package/web-spec.md) 重建；人格與交辦規則照 [general-package/rules.md](general-package/rules.md)。
8. 先試用一個禮拜，再決定要不要調整性格、要不要加功能。

## 目錄

| 檔案 | 說明 |
| --- | --- |
| [README.md](README.md) | 本檔案：專案是什麼、給誰用、先補什麼資料、快速開始。 |
| [assets/avatar.webp](assets/avatar.webp) | 代表圖（AI 生成，非真人照片）。 |
| [general-package/README.md](general-package/README.md) | 專案包入口：是什麼、給誰用、存放模式、快速開始、更新流程。 |
| [general-package/SETUP.md](general-package/SETUP.md) | 教學：補人物資料、選存放模式、填設定、建立夥伴頁面、第一次交辦。 |
| [general-package/config.example.yaml](general-package/config.example.yaml) | 設定檔範本：人物基礎設定（全部留空待補）、存放模式、交辦、隱私。 |
| [general-package/rules.md](general-package/rules.md) | 人格與交辦規則（唯一權威來源，v0.3.2）。 |
| [general-package/capabilities.md](general-package/capabilities.md) | Muse 能力清單。 |
| [general-package/test-character.md](general-package/test-character.md) | 虛構標準測試角色空白範本（只有待填欄位，沒有任何具體內容）。 |
| [general-package/rebuild-test.md](general-package/rebuild-test.md) | 獨立重建實驗流程與十二項測試案例。 |
| [general-package/status-evidence.md](general-package/status-evidence.md) | 確認狀態五種分法。 |
| [general-package/web-spec.md](general-package/web-spec.md) | 夥伴頁面規格：以展示圖為主的版面、對話、表情、交辦按鈕、交辦紀錄。 |
| [general-package/github-structure.md](general-package/github-structure.md) | 儲存庫結構：專案包放哪裡、什麼可以推、什麼不要推。 |
| [general-package/LIMITATIONS.md](general-package/LIMITATIONS.md) | 誠實清單：做不到的事、不能複製的事、待確認事項。 |
| [general-package/CHANGELOG.md](general-package/CHANGELOG.md) | 更新紀錄：每次改動的版本、日期、改了什麼、確認狀態。 |
| [general-package/sample/](general-package/sample/) | 展示網頁樣品：照 web-spec.md 做的單頁範例（先開 sample/index.html），全部假資料；先看成品長什麼樣子、怎麼運行。照片只有一張（assets/avatar.webp），不要再加其他人物照片。 |
| [general-package/expressions.md](general-package/expressions.md) | 表情／動作需求清單：需要哪些表情、哪些動作、分別在什麼心情／劇情下用；照片規格、自己補圖或請 Muse 生成、臉部數據做法（只寫方法，不放真人數據）。 |
| [general-package/layers.md](general-package/layers.md) | 三層拆分：A 安全政策／B 通用引擎／C 角色包。 |
| [general-package/personality-schema.md](general-package/personality-schema.md) | 人格資料契約：L0–L4 Schema 與人格模組（只做結構）。 |
| [general-package/operations.md](general-package/operations.md) | 運行可靠性：交辦狀態機、量尺雙分量、更新回滾、推演檢查清單。 |
| [general-package/evolution.md](general-package/evolution.md) | 人格演化機制：什麼能變、壓力疲勞、決策風險、漂移量化。 |
| [general-package/publish-whitelist.md](general-package/publish-whitelist.md) | 白名單發布流程：預設不公開，只有七類白名單可以進公開版；發布前檢查表、發布後驗證、歷史清理一律刪庫重建。 |

## 更新流程：改好 → 確認沒問題 → 再更新專案包

流程照 Ainews 通用版的做法：先在實際的夥伴頁面上改，改好交給使用者親自確認沒問題，才同步寫進這個專案包，並在 [general-package/CHANGELOG.md](general-package/CHANGELOG.md) 記一筆（版本號、日期、改了什麼、確認狀態）。每一次改動都當成一次「更新」，不是重寫。

## 目前狀態（2026-12-11）

- 專案包 v0.3.2。參考 Ainews 通用版專案包（v0.8.0）的結構與設定方式建立，內容改成 AI 秘書／夥伴：人格、語言風格、長期記憶、交辦給主聊天室 Muse 做事的機制；v0.1.1 加展示網頁樣品，v0.1.2 加表情／動作需求清單與臉部數據做法，v0.1.3 全面檢查＋優化，v0.1.4 展示頁背景圖改鋪滿全螢幕，v0.2.0 改人格分層 L0–L4、三種量尺時間尺度、六類記憶生命週期、交辦狀態回傳、Muse 能力清單、虛構測試角色與重建實驗，v0.2.1 清除所有生日、命盤、星座、人格、性格的具體內容，只留空白待填欄位；v0.2.2 隱私清理：改寫更新紀錄、刪 MBTI 註解範例、時間與展示範例改佔位符、清除代表圖中繼資料、新增白名單發布流程；v0.2.3 解耦＋人格資料契約（三層拆分、L0–L4 Schema、人格模組只做結構），v0.2.4 運行可靠性（交辦狀態機、量尺雙分量、更新回滾、推演檢查清單），v0.3.0 獨立重建＋人格驗證（十個評估面向、消融實驗縮小版，流程已設計、實驗還沒跑），v0.3.1 人格演化機制（核心固定、變更三條件、壓力疲勞離散狀態、決策風險三領域、漂移量化）；v0.3.2 比對修補 15 項（量尺回歸改雙分量、記憶來源識別碼、測試案例改十二項、持久化改待驗證、角色行為下移 C 層等）。
- 人物基礎設定全部留空待補（姓名、性別／形象、語言風格、招牌句、擅長的事、不做的事是必填；星座、命盤、MBTI 是選填），不要憑空編造。
- 交辦機制參考已實作的夥伴範例：夥伴只傳話、不自己動手；對外事項（花錢、按讚、留言）須先在主聊天室經使用者同意；交辦只回傳狀態，不回完整結果。第一次真實交辦才是端到端驗證。
- 尚未確認的事：人物資料尚未補齊、代表圖是否沿用、獨立重建實驗還沒跑過、能力清單裡標「待確認」的四項還沒測。這些在專案包裡都標成「待確認」，不寫成已完成。
