<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar：發現、驗證與追蹤外掛生態">
</p>

**發現 DSH 外掛，查看相容性記錄，把生態資料接入你的工具。**

*Discover DeepSeek Harness plugins, explore compatibility records, and integrate ecosystem data into your tools.*

DSH Plugin Radar 持續收集外掛候選、歸併相容性記錄，並發布可瀏覽的目錄與機器可讀資料。你可以用它尋找外掛，也可以把相同資料接入自己的市場、工具或社群清單。

**[瀏覽外掛](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[接入資料](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[登記外掛](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## 選擇你的入口

| 你想做什麼 | 從哪裡開始 |
|---|---|
| 找到合適的外掛 | [雷達站點](https://adamplatin123.github.io/dsh-plugin-radar/)提供瀏覽、篩選、精選與整合包入口 |
| 查看精選與整合包 | [精選與整合包目錄](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md)，成員由人工策展 |
| 在 GitHub 閱讀完整記錄 | [完整目錄](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md)與[分類目錄](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| 將相容性記錄接入自己的工具 | [資料介面與口徑](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| 提交外掛或更正記錄 | [社群登記表](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)與[問題回饋](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| 理解或維護雷達 | [公開引擎](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine)與[架構說明](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## 資料狀態

<!-- AUTO:summary:START -->

快照：`20261105T070000Z` · 快照時間：2026-11-05 15:00:02 UTC+8。此摘要由已合併快照對應的聚合結果自動生成。

| 已定位、按儲存庫去重後的清單 | 條數 |
|---|---:|
| 全量記錄 | 13,663 |
| 可用記錄 | 8,636 |
| 不相容記錄 | 3,479 |
| 待定記錄 | 1,482 |
| 未測記錄 | 66 |

四檔合計等於全量清單條數。儲存庫消亡、定位歧義等監測計數在清單之外，見[資料狀態介面](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)。逐條測試版本證據尚未完整公開。

<!-- AUTO:summary:END -->

## 怎樣理解相容性記錄

公開清單歸併了多輪歷史記錄；狀態是篩選訊號，使用時需要結合外掛自己的安裝說明與目前版本。

| 狀態 | 閱讀方式 |
|---|---|
| 可用 | 歸併記錄中存在執行級可用結論；具體版本與條件需查對應測試證據 |
| 不相容 | 歸併記錄中存在執行級失敗結論；作者更新或環境變化後可能改變 |
| 待定 | 尚未形成確定結論，可能涉及測試環境問題或記錄衝突 |
| 未測 | 沒有相應執行級測試覆蓋 |

公開扁平清單尚未為每條記錄提供完整的外掛 commit、被測版本、時間與日誌。全域版本指標不能替代這些逐條證據，歷史「可用」記錄也不能解釋為已在最新 DSH 版本下驗證。

先閱讀外掛原儲存庫的安裝、權限與解除安裝說明，在測試環境完成最小功能驗證並保留回滾路徑。執行級判定不等同於完整功能、效能或安全稽核。

## 工作原理

雷達把生產測試記錄、歷史基線與社群登記匯入同一個聚合模型，再衍生目錄、資料介面和站點。人工精選、整合包與補採中繼資料補充展示；社群登記未被測試覆蓋的條目以「未測」進入清單。

```mermaid
flowchart TB
    subgraph Production["生產管線 · 組織倉發布快照"]
        direction LR
        Discover["發現外掛候選<br/>GitHub + npm"]
        Test["隔離安裝與驗證<br/>測試引擎未開源"]
        Snapshot["逐輪判定快照"]
        Discover --> Test --> Snapshot
    end

        History["本倉鏡像快照<br/>歷史基線"]
        Register["社群 PR 登記"]
        Identity["儲存庫映射與定位<br/>改名 · 連結稽核<br/>星標重新整理"]
        Canonical["公開聚合引擎<br/>歸一 · 去重<br/>衝突仲裁"]
        History --> Canonical
        Register -->|"未覆蓋條目標為未測"| Canonical
        Identity --> Canonical

        Catalog["Markdown 目錄<br/>完整清單<br/>分類明細"]
        Export["公開 JSON<br/>四檔統計<br/>明細逐條對帳"]
        Curated["展示補充<br/>精選 · 整合包<br/>儲存庫中繼資料"]
        Bake["站點資料烘焙<br/>全量詳情<br/>預設篩選可用"]
        Export --> Bake
        Curated --> Bake

    Production -->|"同步快照：組織倉 → 本倉"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"分類與監測狀態"| Bake
    Catalog --> Readers["外掛使用者<br/>貢獻者"]
    Bake -->|"Pages 站點"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["外掛市場<br/>下游工具"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

發現、聚合、渲染與分發引擎已公開。生產執行級測試引擎尚未開源，完整測試重現仍依賴生產側能力。

目前兩倉分工：[組織管線倉](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins)生產快照，[本倉](https://github.com/AdamPlatin123/dsh-plugin-radar)承載社群登記、公開引擎、資料鏡像與站點。

更多說明：[總覽與路線圖](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [架構](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [資料契約](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## 接入生態資料

公開靜態 JSON 介面無需金鑰；建議下游快取使用，介面可用性受 GitHub 託管平台影響。

- [資料狀態：快照指標與統計](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [外掛明細：儲存庫、判定、星標與描述](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

持續接入時，建議：

- **統一快取**：背景統一重新整理，從每 15 分鐘一次開始並隨機錯峰；若服務提供 HTTP 內容版本識別 `ETag`，使用條件請求減少重複下載。
- **有限重試**：設定逾時，對臨時網路故障、限流或伺服器錯誤退避重試，建議最多嘗試 3 次；收到 `Retry-After` 時按提示安排下次請求。
- **保留可用資料**：只有新資料校驗通過才替換快取；重新整理失敗時繼續使用上次成功的資料，並顯示資料日期和重新整理狀態。
- **按規模分發**：較大規模接入使用自己的快取或鏡像，讓使用者請求讀取下游快取。

下面僅示範一次帶逾時的讀取，持續執行的接入方還需實作上述快取與回退策略。

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

先讀取小型狀態介面識別更新；明細可獨立做條件校驗，不僅憑快照編號推斷檔案未變化。需要跨檔案一致性時，應固定同一完整 Git 提交讀取統計與明細，並逐檔對帳。鏡像可能有更新延遲，切換來源時需核對資料日期。

這些策略降低重複請求並緩解短時故障影響，不能保證抵禦所有攻擊。雷達站點資料已在建置期打包，公開 JSON 暫時不可用通常不影響已經部署的外掛瀏覽。

欄位、快取、故障回退與署名建議見[完整介面文件](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)。

## 貢獻與維護

- **登記外掛**：為公開儲存庫新增 `dsh-plugin` topic，或向[社群登記表](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)提交 PR；登記與自動發現互補。
- **更正判定**：透過 [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) 提供儲存庫位址、外掛版本、DSH 版本與可重現日誌。
- **維護引擎**：從[引擎說明](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md)了解執行環境與公開範圍。
- **維護目錄或站點**：閱讀[分類規則](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md)、[站點說明](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md)與[維運手冊](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md)。

## 社群

[dshfind.com](https://dshfind.com) 提供 DSH 學習、外掛市場與社群資源。

外掛作者、維護者與使用者可加入「DSH-Plugins 社群交流 3 群」：

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="DSH-Plugins 社群交流 3 群微信 QR Code，更新於 2026-10-16，圖片註明 2026-10-23 前有效"></a>

更新於 **2026-10-16**。圖片註明在 **2026-10-23 前有效**；過期請聯絡群主取得新碼。點擊圖片可查看原圖。

## 授權與致謝

程式碼與資料採用 [MIT 授權條款](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE)。引用資料時建議標註 DSH Plugin Radar 與相應快照編號。

這是社群專案，與 DeepSeek 官方無隸屬關係；記錄與推薦不代表官方背書。感謝外掛作者、貢獻者與 DSH 社群。

特別感謝 DSH 內測期間一起參與的夥伴們，以及大家分享的使用回饋、外掛實測與問題回報。

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="DSH 內測成員合影，僅涵蓋部分內測成員">
</p>

*DSH 內測成員合影 · 僅涵蓋部分內測成員，並非完整貢獻者名單。*

如希望補充公開署名或更正致謝資訊，歡迎透過 [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) 或 PR 告訴我們。
