---
layout: post
title: "為什麼企業級 AI 應該留在 Build-Time，而不是放進 Runtime：從 ATSG (arXiv:2612.17405) 到確定性 MDL 編譯器"
date: 2026-12-15 19:30:00 +0800
categories: [Technical Logs, AI, Architecture]
tags: [Build-Time-LLM, MDL, Compiler, Responsible-AI, SQL-Guard, Spec-Code-Drift]
author: "Ye-Fang Wong (翁藝芳)"
lang: zh
---

> 🌐 **Language / 語言切換**: **繁體中文 (Current)** &nbsp;•&nbsp; [English Version →](/posts/2026-12-15-why-llms-belong-at-build-time-not-runtime-en/)

> **摘要 (Executive Summary)**：  
> 在金融與企業核心系統中，直接讓大語言模型（LLM）於線上執行期（Runtime）裸寫 SQL 或執行交易決策，會引入不可稽核的幻覺、高延遲與越權風險。近期發表的論文 **ATSG**（*LLMs as Automated Trading Strategy Generators*, [arXiv:2612.17405](https://arxiv.org/abs/2612.17405)）提出了一條與我們高度共鳴的路線：**「設計期用 LLM，執行期零 LLM」**，透過 `reflect–debug–retest` 迴圈在離線階段生成可執行策略。  
> 然而，批判性拆解該論文實證數據後可發現兩項關鍵盲點：① 「樣本外 12/19 資產勝出」存在 **Best-of-5 多重檢定選擇偏差**；② 讓 LLM 同時產出「自然語言規格」與「機器程式碼」的一致性評分僅達 **3.53 / 5**，證實雙軌生成必然引發 **Spec–Code Drift（規格與程式漂移）**。  
> 本文結合金融現場「SA 以 AI 產出規格給 PG 實作」的真實痛點，提出更嚴謹的 **SSOT 單向派生架構**：以 **MDL（Modeling Definition Language）** 為唯一事實來源，僅在建置期（Build-Time）借鏡 `reflect–debug–retest` 進行真實 Schema Dry-Run 驗證；人類文件直接由程式從 MDL **單向自動渲染**（類似 Swagger 從 API 定義自動產出文件，杜絕手動雙份維護），線上執行期則完全交由確定性編譯器（`nlp2sqldk`）與 AST 安全防爆門（`llm-sql-guard`）把關。

---

## 🏛️ 一、 問題意識與認知陷阱：金融現場的雙重漂移

在企業導入 Generative AI 的第一線，我們反覆目睹兩類看似無關、本質同源的工程失控：

1. **線上執行期（Runtime）的機率失控**：讓 LLM 在使用者發問時直接生成 SQL 並打向核心資料庫。面對企業內網老舊代碼表、複雜多表 `JOIN` 與權限隔離，機率採樣本質上無法保證 100% 可重現與零越權。
2. **需求與實作之間的 Spec–Code Drift（規格漂移）**：在真實金融專案協作中，當系統分析師（SA）使用 AI 撰寫規格書給程式設計師（PG）實作時，往往會因組織誘因落入兩個極端：
   * **過度控制（寫太細）**：AI 越界干涉實作細節（How），產出與既有系統框架衝突的偽代碼，導致 PG 綁手綁腳。
   * **規格留白（寫太粗）**：AI 僅吐出工整的大綱口號，漏掉 DB 欄位對照、狀態機邊界與例外處理，將龐大的確認與返工成本全數轉嫁給下游 PG。

這兩種失控背後的共同根源，都是 **「讓機率模型承擔了確定性契約（Deterministic Contract）的職責」**。

---

## 📐 二、 理論根基：批判性檢視 ATSG (arXiv:2612.17405)

Niv Vaknin 與 Daniel Yellin 在 [arXiv:2612.17405](https://arxiv.org/abs/2612.17405) 中提出 **ATSG** 框架，將系統生命週期明確切割為兩個階段：

$$\mathcal{S}_{\text{build}} : (\mathcal{D}_{\text{hist}}, \mathcal{C}) \xrightarrow{\text{LLM + Reflect-Debug-Retest}} (\text{Spec}_{\text{NL}}, \text{Code}_{\text{exec}})$$

$$\mathcal{S}_{\text{runtime}} : x_t \xrightarrow{\text{Code}_{\text{exec}} \text{ (Zero LLM)}} y_t$$

這個設計極具啟發性：**LLM 只存在於離線建置期，上線執行時完全移除 LLM**，讓執行結果具備可重現性與低延遲。然而，若以嚴謹工程標準審視其論文數據，必須正視兩項限制：

1. **Best-of-5 多重檢定偏差（Selection Bias）**：ATSG 對 19 個資產各生成 `K = 5` 個候選策略，並以「至少 1 個凍結候選在樣本外擊敗 Momentum / SMA 基準線」計算勝率（12/19）。在真實生產環境中，事後挑出最佳候選並不等於事前預測能力。
2. **雙軌並寫的語意漂移（3.53 / 5 的警訊）**：當 LLM 同時負責輸出 Spec<sub>NL</sub> 與 Code<sub>exec</sub> 時，兩者之間並無數學上的同構保證（Isomorphism）。獨立評判僅給出 **3.53 / 5** 的一致性分數——意味著在嚴格的金融稽核下，**「同時產出」本身就是漂移的溫床**。

---

## 🏗️ 三、 架構藍圖：以 MDL 為唯一真實來源（SSOT）的單向派生

為了吸收 ATSG 的精華（Build-Time `reflect–debug–retest`）並根除其漂移缺陷，我們在 `ADR-0008` 與 `ADR-0009` 中確立了 **「單一契約、單向派生、執行期零幻覺」** 的雙階段架構：

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin: 24px 0;">
  <div style="background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 12px; padding: 18px 20px;">
    <div style="font-size: 0.85em; font-weight: 700; color: #1e40af; text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 12px;">Phase 1｜離線建置期 (Build-Time · 允許 LLM 探索)</div>
    <div style="display: flex; flex-direction: column; gap: 8px; font-size: 0.92em;">
      <div style="background: #fff; border: 1px solid #cbd5e1; border-radius: 8px; padding: 10px 12px;"><strong>1. 真實資料庫 Schema</strong> → LLM 探勘生成 MDL 草案</div>
      <div style="text-align: center; color: #64748b; font-weight: 700;">↓</div>
      <div style="background: #eff6ff; border: 1px solid #93c5fd; border-radius: 8px; padding: 10px 12px;"><strong>2. 內網小腦 Reflect–Debug–Retest 迴圈</strong><br><span style="color: #475569; font-size: 0.9em;">確定性 Schema 修正優先 ＋ 地端小模型輔助（實體報錯絕不出內網），歧義交人類 SA 拍板</span></div>
      <div style="text-align: center; color: #64748b; font-weight: 700;">↓ 人類 SA 簽核凍結</div>
      <div style="background: #fef3c7; border: 1.5px solid #f59e0b; border-radius: 8px; padding: 10px 12px;"><strong>3. 凍結 MDL 語意契約（唯一 SSOT）</strong><br><span style="color: #92400e; font-size: 0.9em;">→ 確定性單向自動渲染「人類可讀業務規格文件」</span></div>
    </div>
  </div>
  <div style="background: #f0fdf4; border: 1.5px solid #86efac; border-radius: 12px; padding: 18px 20px;">
    <div style="font-size: 0.85em; font-weight: 700; color: #166534; text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 12px;">Phase 2｜線上執行期 (Runtime · 零 LLM 確定性執行)</div>
    <div style="display: flex; flex-direction: column; gap: 8px; font-size: 0.92em;">
      <div style="background: #fff; border: 1px solid #86efac; border-radius: 8px; padding: 10px 12px;"><strong>1. 讀取凍結 MDL 契約</strong> + 結構化查詢意圖</div>
      <div style="text-align: center; color: #15803d; font-weight: 700;">↓</div>
      <div style="background: #fff; border: 1px solid #86efac; border-radius: 8px; padding: 10px 12px;"><strong>2. 確定性編譯器 (nlp2sqldk)</strong><br><span style="color: #475569; font-size: 0.9em;">毫秒級展開參數化 SQL，零機率幻覺</span></div>
      <div style="text-align: center; color: #15803d; font-weight: 700;">↓</div>
      <div style="background: #dcfce7; border: 1.5px solid #22c55e; border-radius: 8px; padding: 10px 12px;"><strong>3. llm-sql-guard AST 防爆門 → 核心 RDBMS / SQLite</strong><br><span style="color: #166534; font-size: 0.9em;">僅放行唯讀白名單 SQL，100% 可稽核</span></div>
    </div>
  </div>
</div>

核心差異在於形式化約束：

$$\text{Doc}_{\text{human}} = \mathcal{R}_{\text{det}}(\text{MDL}), \quad \text{SQL}_{\text{exec}} = \mathcal{C}_{\text{det}}(\text{MDL}, q_{\text{structured}})$$

其中各符號的白話定義如下：
* **MDL**：經離線 Dry-Run 驗證通過並凍結的語意契約（唯一真實來源，記錄合法資料表、欄位、關聯與業務定義）。
* **q<sub>structured</sub>（結構化查詢意圖）**：使用者發問後，經受控解析抽出的「純 JSON 查詢條件」（例如 `{ "metric": "總保費", "period": "上個月" }`），**不含任何手寫 SQL 語法**。
* **R<sub>det</sub>（確定性文件渲染器）**：讀取 MDL 後自動產出給人類看的規格文件（Doc<sub>human</sub>），類似 Swagger 自動生成 API 文件。
* **C<sub>det</sub>（確定性 SQL 編譯器）**：吃進同一份 MDL 與 q<sub>structured</sub>，以確定性規則組裝出最終執行的參數化 SQL（SQL<sub>exec</sub>）。

因為 R<sub>det</sub> 與 C<sub>det</sub> 皆為**確定性純函數**且共享同一份凍結 MDL，只要 MDL 不變，人類看到的業務規格與機器執行的 SQL 在結構上就達到 **100% 同源對齊**，徹底消滅 Spec–Code Drift。

---

## 📊 四、 實證與架構模式對照

| 比較維度 | 傳統 Runtime LLM 裸寫 SQL | ATSG 雙軌產出 (`arXiv:2612.17405`) | 本架構：Build-Time MDL ＋ 確定性編譯 |
| :--- | :--- | :--- | :--- |
| **LLM 介入時機** | 每次線上查詢（Runtime） | 僅設計期（Design-Time） | 僅建置期探勘與驗證（Build-Time） |
| **規格與程式一致性** | 無正式規格（高度漂移） | LLM 同時產出（實測 **3.53 / 5**） | **MDL 為唯一 SSOT，確定性單向派生** |
| **驗證與容錯機制** | 線上撞錯才報警 | 離線 `reflect–debug–retest` 迴圈 | 建置期真實 Schema Dry-Run 迴圈 ＋ 簽核凍結 |
| **執行期延遲與資安** | 秒級延遲、高越權與注入風險 | 毫秒級確定性執行 | **毫秒級確定性編譯 ＋ `llm-sql-guard` AST 白名單** |
| **離線／地端部署能力** | 高度依賴雲端大模型 | 執行期可離線 | **100% 離線就緒（企業內網 / Edge SQLite）** |

---

## 💻 五、 工程實作核心切片：建置期 MDL Dry-Run 驗證閉環

在離線建置期，我們借鏡 ATSG 的 `reflect–debug–retest` 精神，但不直接產出不受控的腳本，而是以 **MDL 契約** 作為唯一迴圈迭代對象：

```python
def build_and_verify_mdl(schema_metadata, sample_questions, max_retries=3):
    mdl_draft = llm_propose_mdl(schema_metadata)

    for attempt in range(max_retries):
        failures = []
        for q in sample_questions:
            # 1. 確定性編譯器依 MDL 展開參數化 SQL（不讓 LLM 手寫 SQL）
            sql = deterministic_compiler.compile(mdl_draft, q.intent_json)
            # 2. AST 安全閘門預檢（唯讀白名單、禁止跨表未授權欄位）
            guard_result = llm_sql_guard.validate_ast(sql, allowed_tables=mdl_draft.tables)
            # 3. 對唯讀測試庫執行 EXPLAIN / Dry-Run
            dry_run_ok, err = db_client.explain_dry_run(sql)

            if not (guard_result.passed and dry_run_ok):
                failures.append({"question": q.id, "sql": sql, "error": err or guard_result.reason})

        if not failures:
            return freeze_and_render_docs(mdl_draft)  # 100% 通過後才凍結並單向渲染文件

        # Reflect & Debug（嚴限企業內網小腦，實體 DB 報錯絕不外流雲端大腦）：
        # 結構錯誤由確定性 Schema 探勘修正；語意歧義由地端小模型標註 # TODO，逾上限交人類 SA 拍板
        mdl_draft = intranet_small_brain.patch_mdl(mdl_draft, failures)

    raise RuntimeError("MDL Dry-Run failed to converge; human SA review required.")
```

---

## ⚠️ 六、 失敗模式與邊界條件 (Failure Modes)

任何架構都有其適用邊界，本設計必須誠實揭露三項限制：

1. **高頻變動的 Ad-Hoc 探索分析**：若業務需求屬於「完全未定義過的新資料表臨時探勘」，仍需由資料分析師在沙盒環境探索後，再將穩定指標收斂回 MDL。
2. **建置期測試集覆蓋率盲區**：`reflect–debug–retest` 迴圈的收斂品質高度仰賴 `sample_questions` 的代表性；若範例問句未涵蓋邊界代碼表（如無效狀態碼或歷史 `NULL` 值），仍需搭配 SA 人工審查（如 `/review-spec`）補齊。
3. **極端巢狀方言相容性**：老舊企業資料庫（如舊版 Oracle）面對自動展開的多層巢狀 Subquery，其最佳化器可能無法化簡而放棄索引、退化為全表掃描（即「執行計畫退化」，導致查詢從毫秒暴增至數十秒）；編譯器端需視目標庫補齊 **SQL Flatten Pass**（輸出前自動將多層巢狀子查詢拆平合併為單層標準 SQL 的最佳化階段）。

---

## 🧭 七、 核心心智模型與後續探索 (Takeaways)

1. **把不確定性鎖在離線，把確定性留給線上**：LLM 是極佳的建置期探勘助手，卻是最危險的線上交易執行引擎。
2. **消滅 Spec–Code Drift 的唯一解法是「單向派生」**：不要讓 AI 同時寫兩份文件再祈禱它們一致；讓機器契約（MDL）成為唯一真相，人類規格由程式自動渲染。
3. **好 SA 的價值在於「鎖死契約邊界，放手實作手法」**：無論面對甲方或乙方協作，開工前先以結構化契約與 Dry-Run 驗證把盲區攤在陽光下，才是消除返工債的治本之道。

---

### 參考文獻
* Niv Vaknin, Daniel Yellin (2026). *LLMs as Automated Trading Strategy Generators*. [arXiv:2612.17405](https://arxiv.org/abs/2612.17405).
* Cornelius CSP Architecture Decision Records: `ADR-0008` (Build-Time MDL & SQL Guard) & `ADR-0009` (Edge Dual-Track Deterministic Compiler).
