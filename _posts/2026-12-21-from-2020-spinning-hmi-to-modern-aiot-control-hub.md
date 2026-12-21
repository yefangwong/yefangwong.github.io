---
layout: post
title: "從 2020 紡織廠精紡機即時中控台到 2026 AIoT 設備控制中樞：六年後重看 3A1M、Tango Controls 與雙軌 AI Agent 護欄"
date: 2026-12-21 16:10:00 +0800
categories: [Technical Logs, Smart Manufacturing, Architecture]
tags: [Smart-Manufacturing, AIoT, ISA-95, Tango-Controls, Cornelius-CPS, Architecture]
author: "Ye-Fang Wong (翁藝芳)"
lang: zh
---

> 🌐 **Language / 語言切換**: **繁體中文 (Current)** &nbsp;•&nbsp; [English Version →](/posts/2026-12-21-from-2020-spinning-hmi-to-modern-aiot-control-hub-en/)

---

## 1. Executive Summary (執行摘要)

2020 年，我參與了一項台灣中小型紡織廠精紡機工業 4.0 升級專案，在當時部門處長定調的 **1M3A 分層架構** 與同事魯峻先生完成的底層感測採集之上，負責設計與實作 **Application 層的現場即時中控台（Web HMI Console）**；該團隊專案成果後續由魯峻先生發表於大同大學資工所碩士論文（[hdl.handle.net/11296/qmc693](https://hdl.handle.net/11296/qmc693)），公開實測顯示工廠設備稼動率提升 **+7.9%**、生產效率提升 **+11.7%**，且預估 2 年內即可回本。六年後回頭復盤，並對照歐洲同步輻射光源（ESRF）的 **Tango Controls** 分散式工控框架，我發現一個「從資料庫讀表呈現」的監控中控台若要進化為跨廠可複製的 **AIoT 設備控制與認知決策中樞**，必須跨越四道架構門檻：熱／冷路徑徹底分離、根除動態分表 SQL 拼接風險、為雙向控制建立狀態機與參數快照護欄，以及將「確定性工控 Agent」與「機率性 AI Model」做嚴格雙軌隔離。

---

## 2. Problem Statement & Epistemological Trap (問題意識與認知陷阱)

### 2.1 誠實的團隊分工與當年的務實取捨
在討論架構演進前，先如實交代 2020 年該案的分工脈絡：
* **整體架構（1M3A 分層）**：由當時部門處長規劃定調（參考 MTConnect 之 `Machine → Adapter → Agent → Application` 思想）。
* **底層機台採集（RS-485 / Modbus 落庫）**：由論文作者魯峻先生負責，將精紡機感測訊號穩定寫入資料庫。
* **我的實際角色（Application / 現場中控台）**：承接採集表中的即時數據，負責設計與實作中控台後端查詢、多軸（數百顆平行紗錠）異常點位視覺化、稼動率統計與 24 小時現場看板呈現。

在當時「單一中小紡織廠、低規 Windows IoT 工控機、純監控（Read-Only）、追求 2 年內回本」的商業約束下，以輕量 Spring Web MVC 搭配 2–5 秒輪詢與推播直接從資料庫讀表，是非常務實且成功的解法。

### 2.2 六年後浮現的三個認知陷阱
然而，當同樣的中控台試圖**產品化、跨機型擴充、導入雙向控制，甚至掛載 AI Model** 時，實務上會連續撞上三個典型的認識論陷阱：

1. **陷阱一：「資料庫當作即時狀態快取」與「動態分表字串拼接」**
   為了避免高頻採集塞爆單一資料表，現場常見做法是按機台動態分表（例如 `telemetry_{deviceId}`），再由中控台每 2–5 秒對資料庫執行 `ORDER BY created_at DESC LIMIT 1` 或逐軸迴圈查詢。這會同時引發 **N+1 查詢風暴**、**寫入與看板輪詢搶鎖**，以及更危險的 **表名無法參數化綁定（`PreparedStatement` `?` 不支援表名）所導致的 SQL Injection 字串拼接風險**。
2. **陷阱二：把「3A1M 的 Agent」與現代「AI Agent」混為一談**
   MTConnect / 3A1M 裡的 Agent 是傳統系統工程意義上的**確定性收集代理（Daemon / Collector）**；現代 AI Agent 則是具備機率性推論能力的認知代理。若直接把 LLM 或預測模型塞進原本負責收發 PLC 訊號的邊緣代理中，一次推論逾時或幻覺就可能干擾 24 小時產線採集，甚至誤觸設備寫入。
3. **陷阱三：只看見工控框架的歷史技術棧，而忽略背後的「標準控制流程」**
   回過頭來非常感謝當年的專案與解決方案架構師的期許，讓我有機會認識源自歐洲大科學裝置（ESRF）的 **Tango Controls**。雖然當年面對它 2010 年代基於 CORBA / `omniNotify` 的厚重技術棧時覺得極為難懂，但六年後重新拆解才深刻體會到，架構師當年看重的是它背後沉澱的一套嚴謹工業控制流程（設備抽象、輪詢緩衝、狀態機門禁與參數快照）。真正的工程關鍵不在於照搬舊技術棧，也不在於全面強換 WebSocket，而是把這套歷經極端現場驗證的控制流程與思想借鏡下來，用現代輕量技術棧務實落地。

---

## 3. Theoretical Foundations (數學與理論根基)

要讓中控台從「單廠純監控」安全跨越到「跨廠 AIoT 控制中樞」，底層必須建立三個可量化的工程約束：

### 3.1 硬體保護與輪詢餘裕法則（源自 Tango Polling 調校準則）
設底層硬體／PLC 完成一次實體讀取之耗時為 $T_{\text{hw}}$，採集層輪詢週期為 $T_{\text{poll}}$。為保留至少 50% 的硬體頻寬餘裕給突發指令與外部控制請求，防止輪詢打死脆弱的工業控制器，必須滿足：

$$T_{\text{poll}} \ge 2 \cdot T_{\text{hw}}$$

同時，所有前端看板的查詢請求應與硬體輪詢徹底解耦——採集端僅對硬體維持固定 $1 / T_{\text{poll}}$ 的常數負載，而 $K$ 個同時在線的戰情看板只讀取記憶體快取（時間複雜度 $O(1)$），避免對關聯式資料庫產生 $O(K \cdot S)$ 的讀壓（其中 $S$ 為單機平行子單元數，如數百顆紗錠）。

### 3.2 熱／冷路徑分離與時序掃描邊界
若直接對累積 $M$ 筆歷史紀錄的感測表執行無時間邊界之全表排序，單次查詢成本將隨運轉天數線性膨脹至 $O(M \log M)$，極易在記憶體聚合階段引發 OOM。將最新狀態抽離至記憶體 Ring Buffer 或 Redis Hash 後，熱路徑讀取降階為常數時間 $O(1)$，冷路徑時序庫（如 TimescaleDB Hypertable）則專注承載非同步批次寫入與有界時間窗分析。

### 3.3 AI 介入工控的雙軌安全模型（Candidate Generator × Acceptance Oracle）
當 AI Model 參與製程異常預警或參數建議時，機率性模型 $G_{\text{AI}}$ 僅允許作為**候選解產生器（Candidate Generator）**，任何寫入設備的動作 $a$ 必須通過確定性驗收神諭（Acceptance Oracle）$V_{\text{det}}$ 與人工確認（HITL）雙重門禁：

$$\text{Execute}(a) \iff V_{\text{state}}(s, a) \land V_{\text{bound}}(a) \land \text{Lock}(d) \land \text{Snapshot}(d) \land \text{HITL}(a)$$

其中 $V_{\text{state}}(s, a)$ 驗證機台當前狀態 $s$ 是否允許動作 $a$，$V_{\text{bound}}(a)$ 驗證物理上下限，$\text{Lock}(d)$ 確保單機序列化鎖定，$\text{Snapshot}(d)$ 強制變更前留存可一鍵回滾之參數快照。

---

## 4. Architectural & Algorithmic Blueprint (架構設計與演算法藍圖)

基於上述理論，我在 **Cornelius CPS（Cornelius Cyber-Physical System）** 的智慧製造藍圖中，將系統重構為 **4 層 × 雙軌 Agent × 熱冷分離** 的開源潔淨室架構：

```mermaid
flowchart TD
    subgraph L12 ["L1/L2 邊緣採集層 (Deterministic OT Edge)"]
        PLC["現場機台 / PLC / 感測器<br/>(OPC UA / MQTT Sparkplug B / Modbus)"]
        EDGE["Deterministic Edge Agent<br/>(統一命名 site/line/device + 斷網緩衝 + AES)"]
        PLC --> EDGE
    end

    subgraph DATA ["熱／冷資料分流層 (Hot / Cold Separation)"]
        HOT["🔥 熱路徑快取 (O(1) 讀取)<br/>Ring Buffer / Redis Hash"]
        COLD[("❄️ 冷路徑時序與關聯庫<br/>TimescaleDB / 單表時間分區 (零動態拼表)")]
        EDGE -->|"即時覆寫最新快照"| HOT
        EDGE -->|"非同步批次歸檔"| COLD
    end

    subgraph L3 ["L3 Cornelius CPS 核心業務層 (Pure POJO BaseBL)"]
        FACADE["薄入口 Controller / PureMVC Facade<br/>(強型別 DTO, 零裸 Map)"]
        BL["純 POJO BaseBL (零 Spring 污染)<br/>• DeviceTelemetryBL<br/>• AlarmPolicyBL (DB 動態門檻)<br/>• DeviceControlBL (狀態機 + 單機鎖 + 稽核)<br/>• ParameterSnapshotBL (SNAP 回滾)"]
        FACADE --> BL
        BL --> HOT
        BL --> COLD
    end

    subgraph AI_UI ["雙層 AI 認知與戰情展示層"]
        AI_S["🤖 掛載點 A：工業小模型 (ONNX / Python)<br/>熱路徑旁路異常偵測 & 預測性維護"]
        ALERT["警報中心 (SSE 即時推播)"]
        AI_L["🧠 掛載點 B：LLM 認知副駕<br/>(llm-sql-guard 查冷庫 + Lucene 9 維修手冊)"]
        GATE{"🛡️ Acceptance Oracle + HITL<br/>狀態機 / 上下限 / 人工核准"}
        UI["Vue 3 雙模式戰情中控台<br/>(2–5s AJAX 輪詢 + 指數退避 + SSE 警報)"]

        HOT -.->|"旁路訂閱 (AI 故障 100% 隔離)"| AI_S
        AI_S --> ALERT
        COLD -.->|"受治理唯讀查詢"| AI_L
        ALERT --> AI_L
        AI_L -->|"Candidate 建議參數"| GATE
        GATE -->|"核准後拍快照並執行"| FACADE
        UI -->|"AJAX 輪詢 / SSE"| FACADE
        UI -->|"參數設定"| GATE
    end

    BL -->|"受控指令下發"| EDGE
```

---

## 5. Empirical Verification & Architectural Comparison (實證數據與架構對照)

將 2020 年公開論文實證基準、傳統手刻架構擴張時暴露的瓶頸，以及 2026 年 Cornelius CPS 目標架構並排對照如下：

| 評估維度 | 2020 單廠實戰基準（公開論文案例） | 擴張多廠／雙向控制時的瓶頸 | 2026 Cornelius CPS 智慧製造目標架構 |
| :--- | :--- | :--- | :--- |
| **業務成效實證** | 稼動率 **+7.9%**、生產效率 **+11.7%**、預估 2 年回本 | 跨廠牌機台需重寫解析與改 Schema | 統一 `site/line/device` 與 0D/1D/2D 強型別遙測 DTO |
| **熱路徑查詢** | 中控台每 2–5 秒直查關聯式 DB | 逐軸 N+1 查詢、歷史累積後排序 OOM 風險 | 記憶體 Ring Buffer / Redis Hash（$O(1)$、0 DB 讀壓） |
| **分表與 SQL 安全** | 按機台動態分表（字串拼接表名） | 存在表名 SQL Injection 風險 | TimescaleDB 單表時間分區 ＋ 100% 參數化查詢 |
| **即時通訊模式** | AJAX 輪詢與 WebSocket 並存 | 若每連線手動 `new Thread()` 易觸發執行緒洩漏 | 雙模式：無狀態 AJAX 指數退避為主 ＋ 託管執行緒池 SSE/WS 警報 |
| **雙向控制與 AI** | 以純監控與人工現場處置為主 | 缺乏併發寫入鎖、狀態防呆與一鍵還原 | 14 狀態機 ＋ 單機鎖 ＋ `SNAP` 快照 ＋ 雙軌 AI（HITL 核准） |

---

## 6. Production Implementation (工程實作核心切片)

為了確保系統易於維護且可做毫秒級純單元測試（無 `@SpringBootTest` 依賴），Cornelius CPS 要求所有工控核心邏輯寫在**零 Spring 污染的純 Java POJO `BaseBL`** 中，並嚴格遵守強型別契約（禁用裸 `Map`、禁用基本型態 `boolean`）。以下為「受控設備參數下發＋狀態機門禁＋快照留底」的核心潔淨室切片：

```java
public final class DeviceControlBL {

    private final DeviceStatePort statePort;
    private final DeviceLockPort lockPort;
    private final ParameterSnapshotPort snapshotPort;
    private final CommandAuditPort auditPort;

    public ControlResultDTO executeParameterChange(ControlCommandDTO cmd) {
        // 1. 狀態機白名單檢查 (Acceptance Oracle - State Guard)
        DeviceState currentState = statePort.getCurrentState(cmd.getDeviceId());
        if (!currentState.isActionAllowed(cmd.getActionCode())) {
            auditPort.recordRejected(cmd, currentState, "STATE_NOT_ALLOWED");
            return ControlResultDTO.rejected("Device state " + currentState + " forbids " + cmd.getActionCode());
        }

        // 2. 物理安全上下限檢核 (Bound Guard)
        if (!Boolean.TRUE.equals(cmd.isWithinSafeBounds())) {
            auditPort.recordRejected(cmd, currentState, "OUT_OF_SAFE_BOUNDS");
            return ControlResultDTO.rejected("Target value exceeds configured safety bounds");
        }

        // 3. 單機粒度序列化鎖，防止併發寫爆底層控制器
        return lockPort.executeWithLock(cmd.getDeviceId(), () -> {
            // 4. 變更前強制拍攝參數快照 (SNAP)，確保異常可一鍵回滾
            String snapshotId = snapshotPort.captureBeforeChange(cmd.getDeviceId(), cmd.getOperatorId());
            CommandReceipt receipt = statePort.dispatchToEdge(cmd);
            auditPort.recordCommitted(cmd, snapshotId, receipt);
            return ControlResultDTO.committed(snapshotId, receipt.getTimestampEpochMs());
        });
    }
}
```

> **工程防禦要點**：
> 1. **零容器侵入**：四個 Port 皆為純介面，單元測試可直接注入記憶體 Stub，毫秒內驗證所有非法狀態、超限值與併發鎖行為。
> 2. **防 AI 越權**：無論呼叫來源是人工戰情室還是 LLM 副駕生成的 Candidate，一律走同一條 `DeviceControlBL` 管線，絕不留任何繞過狀態機與快照的後門。

---

## 7. Failure Modes & Boundary Conditions (失敗模式與邊界條件)

任何架構都有其適用邊界，誠實盤點以下四個限制條件：

1. **中小工廠單廠純監控不需要過度設計**：若專案僅需監控單一廠牌幾十台機台且無雙向控制需求，輕量採集＋單表時序庫＋AJAX 輪詢即可快速回本，切勿為了架構美感硬上重型分散式框架（如舊版 CORBA 架構）或過早維護 DB 主從讀寫分離。
2. **「自我描述 Attribute」無法自動消滅行業業務邏輯**：通用元件只能自動畫出工程儀表板（數字、波形、熱像）；涉及「400 顆紗錠平面視覺配置」、「紡紗磅數效率公式」或「MES 工單關聯」等高密度領域畫面，依然需要客製化前端與跨廠牌語意對齊契約。
3. **工業現場網路不適合「純 WebSocket 單一依賴」**：工廠 Wi-Fi 與老舊交換器常出現連線半開（Half-Open）與閃斷；無狀態 AJAX 輪詢（2–5 秒＋指數退避）在 24 小時長開場景下往往比純 WebSocket 更具韌性，應保留雙模式互補。
4. **AI 模型在冷啟動期缺乏負樣本**：工廠初期通常只有正常運轉數據、缺乏足夠的斷紗或軸承損壞標籤；P3 階段應先以無監督異常偵測（偏移預警）與 LLM 維修手冊檢索切入，而非一開始就承諾高精準度全自動閉環控制。

---

## 8. Takeaways & Future Horizons (核心心智模型與後續探索)

如果你也正在從傳統 Web / 企業應用跨足智慧製造與 AIoT，這六年的復盤可以濃縮成三個帶得走的心智模型：

1. **借鏡框架的架構思想，不扛它的歷史技術債**：讀懂並學習 Tango Controls 的設備抽象、輪詢餘裕、14 狀態機與參數快照，然後用現代 OPC UA + MQTT (Sparkplug B) + TimescaleDB + 純 POJO 落地，就能兼具工業可靠度與現代開發效率。
2. **「熱讀快取、冷寫分區、控制過四關」**：只要熱路徑不打 DB、冷路徑不拼表名、寫入必過「狀態機 → 單機鎖 → 快照 → 稽核」，中控台就能穩定撐過 24 小時現場考驗。
3. **讓確定性 Agent 守住產線，讓 AI Agent 站在旁路當副駕**：AI 掛掉時產線必須毫無感覺地繼續運轉；AI 有效時，工業小模型除了即時抓異常，也呼應當年解決方案架構師對產品的期待——進一步用於**預測品管指標（虛擬量測，Virtual Metrology）**（例如在染整製程管理中，結合溫控曲線與材質規格於製程中提早預測**水洗牢度**；目前我們正基於過往專案推演「遇異常優先鎖定下一步加料並採 Fail-Closed 轉人工品檢」的優化方案），再搭配「LLM 查冷庫與手冊 ＋ HITL (Human-In-The-Loop) 確認執行」，朝這個產品願景穩步驗證與落地。

---

## References (公開文獻引用)
* 魯峻（Chun Lu），《基於工業4.0之精紡機再造：實際案例報告》（*Enhancement of Spinning Machines Based on Principles of Industry 4.0: A Case Report*），指導教授：高一統（Yi-Tung Kao），大同大學資訊工程學系（所）碩士論文，2020 年 7 月。國家圖書館永久網址：[https://hdl.handle.net/11296/qmc693](https://hdl.handle.net/11296/qmc693)
* Tango Controls Official Documentation & Training Materials (ESRF / SOLEIL / ALBA / ELETTRA Collaboration): [https://www.tango-controls.org](https://www.tango-controls.org)
* ISA-95 (IEC 62264) Enterprise-Control System Integration Standard.

---

> *✍️ **協作聲明 (Colophon)**：本文之工廠實戰經歷、架構取捨與全文最終審校皆由作者本人負責；文章結構編排、Mermaid 架構圖與中英雙語翻譯由 AI 輔助協作完成。*
