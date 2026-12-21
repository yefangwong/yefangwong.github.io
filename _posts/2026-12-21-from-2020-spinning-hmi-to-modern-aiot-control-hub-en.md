---
layout: post
title: "From a 2020 Spinning-Machine HMI Console to a 2026 AIoT Control Hub: Revisiting 3A1M, Tango Controls, and Dual-Track AI Agent Guardrails"
date: 2026-12-21 16:10:00 +0800
categories: [Technical Logs, Smart Manufacturing, Architecture]
tags: [Smart-Manufacturing, AIoT, ISA-95, Tango-Controls, Cornelius-CPS, Architecture]
author: "Ye-Fang Wong (翁藝芳)"
lang: en
---

> 🌐 **Language / 語言切換**: [繁體中文版 →](/posts/2026-12-21-from-2020-spinning-hmi-to-modern-aiot-control-hub/) &nbsp;•&nbsp; **English (Current)**

---

## 1. Executive Summary

In 2020, I participated in an Industry 4.0 retrofit for a small-to-medium textile factory in Taiwan. Building on the **1M3A layered architecture** defined by our department director and the low-level sensor data acquisition implemented by my colleague Chun Lu, I designed and built the **Application-layer real-time Web HMI Console**. The team's field deployment was subsequently published in Chun Lu's Master's thesis at Tatung University ([hdl.handle.net/11296/qmc693](https://hdl.handle.net/11296/qmc693)), reporting a **+7.9% increase in equipment utilization**, a **+11.7% gain in production efficiency**, and a projected ROI within two years. Six years later, revisiting this work alongside the European Synchrotron Radiation Facility's **Tango Controls** distributed SCADA framework reveals four architectural gates required to evolve a database-backed monitoring console into a multi-plant **AIoT Device Control & Cognitive Decision Hub**: strict hot/cold path separation, eliminating dynamic table-name SQL concatenation, four-gate safety guardrails with parameter snapshots for bidirectional control, and strict dual-track isolation between deterministic OT agents and probabilistic AI models.

---

## 2. Problem Statement & Epistemological Trap

### 2.1 Honest Team Attribution and Pragmatic 2020 Trade-Offs
Before examining the architectural evolution, it is important to state the exact division of responsibilities in the 2020 deployment:
* **Overall System Architecture (1M3A Layering)**: Defined by our department director (adapted from MTConnect's `Machine → Adapter → Agent → Application` model).
* **Edge Sensor Acquisition (RS-485 / Modbus Ingestion)**: Implemented by thesis author Chun Lu, reliably capturing spinning-machine telemetry into the database.
* **My Role (Application / Real-Time HMI Console)**: Consuming the ingested tables to build the backend query endpoints, multi-spindle anomaly visualization across hundreds of parallel spindles, efficiency rollups, and 24/7 shop-floor dashboards.

Under the commercial constraints of a single SME textile plant—low-spec Windows IoT industrial PCs, read-only telemetry, and a 2-year payback window—using lightweight Spring Web MVC with 2–5 second polling/push directly over relational tables was pragmatic and commercially successful.

### 2.2 Three Epistemological Traps Encountered Six Years Later
When attempting to productize the same console across heterogeneous machines, add bidirectional PLC control, and attach AI models, three classic traps surface immediately:

1. **Trap 1: Treating an RDBMS as a Real-Time State Cache + Dynamic Table Concatenation**
   To prevent high-frequency writes from bloating a single table, teams often shard tables dynamically by machine ID (e.g., `telemetry_{deviceId}`), while the HMI polls `ORDER BY created_at DESC LIMIT 1` every 2–5 seconds—sometimes inside a per-spindle loop. This causes **N+1 query storms**, **read/write lock contention**, and a severe **SQL Injection surface** because JDBC `PreparedStatement` `?` placeholders cannot bind table names.
2. **Trap 2: Conflating a 3A1M "Agent" with a Modern "AI Agent"**
   In MTConnect/3A1M, an *Agent* is a deterministic system daemon/collector. A modern *AI Agent* is a probabilistic reasoning loop. Embedding an LLM or ML model directly inside the deterministic OT edge agent means a single inference timeout or hallucination can disrupt 24/7 telemetry or trigger unsafe equipment writes.
3. **Trap 3: Seeing Only a Legacy Stack While Missing the Disciplined Control Workflow Beneath**
   Looking back, I am genuinely grateful to that project and to our solution architect's vision for introducing me to **Tango Controls** (born in European big-science facilities such as ESRF). Although its 2010-era CORBA/`omniNotify` stack felt dauntingly hard to grasp at the time, revisiting it six years later revealed what our architect valued most: a deeply disciplined industrial control workflow underneath—covering unified device abstraction, polling buffers, state-machine guards, and parameter snapshots. The real engineering lesson is neither copying legacy transport debt verbatim nor forcing WebSockets everywhere, but learning from that battle-tested control workflow and implementing it pragmatically on modern stacks.

---

## 3. Theoretical Foundations

### 3.1 Hardware Protection & Polling Headroom Rule (Adapted from Tango Controls)
Let $T_{\text{hw}}$ be the round-trip latency required for a PLC or hardware controller to answer a single read, and $T_{\text{poll}}$ be the edge polling interval. To reserve at least 50% headroom for burst commands and external requests without overwhelming fragile industrial controllers:

$$T_{\text{poll}} \ge 2 \cdot T_{\text{hw}}$$

Furthermore, dashboard reads must be completely decoupled from hardware polling: the edge collector imposes a constant $1 / T_{\text{poll}}$ load on hardware, while $K$ concurrent HMI clients read from an in-memory cache in $O(1)$ time instead of generating $O(K \cdot S)$ relational queries (where $S$ is the number of parallel sub-units such as spindles).

### 3.2 Hot/Cold Separation & Bounded Time-Series Scans
Sorting an unbounded telemetry table of $M$ historical rows on every poll degrades toward $O(M \log M)$ and risks JVM out-of-memory failures when aggregated in application memory. Separating latest-state reads into a Ring Buffer or Redis Hash reduces hot-path reads to $O(1)$, while a time-partitioned cold store (e.g., TimescaleDB Hypertable) handles asynchronous batch writes and bounded-window analytics.

### 3.3 Dual-Track Safety Model for AI in Industrial Control (Candidate Generator × Acceptance Oracle)
When an AI model $G_{\text{AI}}$ proposes parameter adjustments or anomaly actions, it is strictly restricted to the role of a **Candidate Generator**. Any write action $a$ targeting physical equipment $d$ in state $s$ must pass a deterministic **Acceptance Oracle** $V_{\text{det}}$ and Human-in-the-Loop (HITL) approval:

$$\text{Execute}(a) \iff V_{\text{state}}(s, a) \land V_{\text{bound}}(a) \land \text{Lock}(d) \land \text{Snapshot}(d) \land \text{HITL}(a)$$

where $V_{\text{state}}(s, a)$ enforces the equipment state machine, $V_{\text{bound}}(a)$ enforces physical safety limits, $\text{Lock}(d)$ serializes per-device commands, and $\text{Snapshot}(d)$ captures a pre-change parameter snapshot for one-click rollback.

---

## 4. Architectural Blueprint

Grounded in these principles, the **Cornelius CPS (Cornelius Cyber-Physical System)** smart-manufacturing blueprint organizes the platform into four clean-room layers with dual-track agent isolation:

```mermaid
flowchart TD
    subgraph L12 ["L1/L2 OT Edge Layer (Deterministic)"]
        PLC["Shop-Floor PLC / Sensors<br/>(OPC UA / MQTT Sparkplug B / Modbus)"]
        EDGE["Deterministic Edge Agent<br/>(site/line/device + Local Buffer + AES)"]
        PLC --> EDGE
    end

    subgraph DATA ["Hot / Cold Data Separation"]
        HOT["🔥 Hot Cache (O(1) Reads)<br/>Ring Buffer / Redis Hash"]
        COLD[("❄️ Cold Time-Series & RDBMS<br/>TimescaleDB / Time-Partitioned Table (Zero Concat)")]
        EDGE -->|"Overwrite Latest Snapshot"| HOT
        EDGE -->|"Async Batch Archive"| COLD
    end

    subgraph L3 ["L3 Cornelius CPS Core (Pure POJO BaseBL)"]
        FACADE["Thin Controller / PureMVC Facade<br/>(Strongly-Typed DTOs, Zero Raw Map)"]
        BL["Pure POJO BaseBL (Zero Spring Pollution)<br/>• DeviceTelemetryBL<br/>• AlarmPolicyBL (DB-Driven Thresholds)<br/>• DeviceControlBL (State Machine + Lock + Audit)<br/>• ParameterSnapshotBL (SNAP Rollback)"]
        FACADE --> BL
        BL --> HOT
        BL --> COLD
    end

    subgraph AI_UI ["Dual-Layer AI & HMI Console"]
        AI_S["🤖 Hook A: Industrial ML Sidecar (ONNX / Python)<br/>Hot-Path Bypass Anomaly Detection & PdM"]
        ALERT["Alert Center (SSE Push)"]
        AI_L["🧠 Hook B: LLM Cognitive Copilot<br/>(llm-sql-guard Cold Query + Lucene 9 Manuals)"]
        GATE{"🛡️ Acceptance Oracle + HITL<br/>State Guard / Bounds / Human Approval"}
        UI["Vue 3 Dual-Mode HMI Console<br/>(2–5s AJAX Polling + Backoff + SSE Alerts)"]

        HOT -.->|"Async Bypass (100% Fault Isolated)"| AI_S
        AI_S --> ALERT
        COLD -.->|"Governed Read-Only Query"| AI_L
        ALERT --> AI_L
        AI_L -->|"Candidate Parameter Proposal"| GATE
        GATE -->|"Approved → Snapshot & Execute"| FACADE
        UI -->|"AJAX Polling / SSE"| FACADE
        UI -->|"Parameter Settings"| GATE
    end

    BL -->|"Guarded Command Dispatch"| EDGE
```

---

## 5. Empirical Verification & Architectural Comparison

| Dimension | 2020 Single-Plant Baseline (Published Thesis) | Scaling / Bidirectional Bottlenecks | 2026 Cornelius CPS Target Architecture |
| :--- | :--- | :--- | :--- |
| **Field Impact** | **+7.9%** utilization, **+11.7%** efficiency, <2 yr ROI | Custom parsers & schemas per machine vendor | Unified `site/line/device` + 0D/1D/2D typed telemetry DTOs |
| **Hot-Path Reads** | Direct relational DB polling every 2–5s | Per-spindle N+1 loops & unbounded sort OOM risk | In-memory Ring Buffer / Redis Hash ($O(1)$, 0 DB read load) |
| **Sharding & SQL Safety** | Per-machine dynamic table-name concatenation | Table-name SQL Injection surface | TimescaleDB time-partitioned table + 100% parameterized SQL |
| **Real-Time Transport** | Mixed AJAX polling & WebSocket | Ad-hoc `new Thread()` per WS session risks leaks | Dual-mode: stateless AJAX backoff + managed thread-pool SSE/WS |
| **Control & AI** | Read-only monitoring + manual intervention | No concurrency locks, state guards, or rollback | 14-state machine + per-device lock + `SNAP` + Dual-Track AI (HITL) |

---

## 6. Production Implementation Slice

To guarantee millisecond pure unit tests (zero `@SpringBootTest` overhead) and strict type safety (no raw `Map`, no primitive `boolean` in POJOs), Cornelius CPS isolates all industrial control logic inside framework-free Java POJOs (`BaseBL`):

```java
public final class DeviceControlBL {

    private final DeviceStatePort statePort;
    private final DeviceLockPort lockPort;
    private final ParameterSnapshotPort snapshotPort;
    private final CommandAuditPort auditPort;

    public ControlResultDTO executeParameterChange(ControlCommandDTO cmd) {
        // 1. State Machine Allowlist Check (Acceptance Oracle - State Guard)
        DeviceState currentState = statePort.getCurrentState(cmd.getDeviceId());
        if (!currentState.isActionAllowed(cmd.getActionCode())) {
            auditPort.recordRejected(cmd, currentState, "STATE_NOT_ALLOWED");
            return ControlResultDTO.rejected("Device state " + currentState + " forbids " + cmd.getActionCode());
        }

        // 2. Physical Safety Bounds Verification (Bound Guard)
        if (!Boolean.TRUE.equals(cmd.isWithinSafeBounds())) {
            auditPort.recordRejected(cmd, currentState, "OUT_OF_SAFE_BOUNDS");
            return ControlResultDTO.rejected("Target value exceeds configured safety bounds");
        }

        // 3. Per-Device Serialization Lock to Protect Fragile Controllers
        return lockPort.executeWithLock(cmd.getDeviceId(), () -> {
            // 4. Mandatory Pre-Change Snapshot (SNAP) for One-Click Rollback
            String snapshotId = snapshotPort.captureBeforeChange(cmd.getDeviceId(), cmd.getOperatorId());
            CommandReceipt receipt = statePort.dispatchToEdge(cmd);
            auditPort.recordCommitted(cmd, snapshotId, receipt);
            return ControlResultDTO.committed(snapshotId, receipt.getTimestampEpochMs());
        });
    }
}
```

---

## 7. Failure Modes & Boundary Conditions

1. **Avoid Over-Engineering Single-Plant Read-Only Deployments**: For a single SME factory monitoring dozens of homogeneous machines with no bidirectional control, lightweight ingestion + time-partitioned storage + stateless AJAX polling delivers the fastest ROI without heavy distributed SCADA stacks or premature DB read replicas.
2. **Self-Describing Attributes Do Not Eliminate Domain UI Logic**: Generic widgets render scalars, waveforms, and images automatically, but plant-floor views—such as a 400-spindle spatial layout tied to work orders and textile efficiency formulas—still require domain-specific UI and cross-vendor semantic contracts.
3. **Unstable Shop-Floor Networks Punish Pure WebSocket Architectures**: Half-open TCP connections and Wi-Fi dropouts are routine on factory floors. Stateless AJAX polling (2–5s with exponential backoff) often outperforms pure WebSockets for 24/7 displays; keep both modes complementary.
4. **Cold-Start Label Scarcity for Industrial AI**: Early deployments mostly contain normal operating data and very few failure labels. Start with unsupervised drift detection and LLM-assisted maintenance manual retrieval before promising closed-loop AI optimization.

---

## 8. Takeaways & Future Horizons

1. **Learn from the Architectural Patterns, Not the Legacy Transport Debt**: Study and adapt Tango Controls' device abstraction, polling headroom, 14-state machine, and parameter snapshots—then implement them cleanly on OPC UA, MQTT (Sparkplug B), TimescaleDB, and pure Java POJOs.
2. **Hot Cache Reads, Partitioned Cold Writes, Four-Gate Control**: Keep dashboards off the database, eliminate dynamic table-name concatenation, and route every write through `State Guard → Per-Device Lock → Snapshot → Audit`.
3. **Deterministic Agents Run the Line; AI Agents Ride Shotgun**: The production floor must remain 100% unaffected if an AI service crashes. When healthy, isolated ML sidecars can go beyond anomaly detection and answer our solution architect's original product vision—extending into **Virtual Metrology (predicting QC metrics)**, such as predicting **washing fastness** mid-batch in textile dyeing process management from thermal curves and fabric specs (an optimization approach we are actively refining from past projects: holding the next dosing step on early warnings and failing closed to manual QC)—paired with governed LLM diagnostics and HITL (Human-In-The-Loop) approval, steadily validating toward that product vision.

---

## References
* Chun Lu (魯峻), *Enhancement of Spinning Machines Based on Principles of Industry 4.0: A Case Report* (《基於工業4.0之精紡機再造：實際案例報告》), Advisor: Prof. Yi-Tung Kao (高一統), Master's Thesis, Department of Computer Science and Engineering, Tatung University, July 2020. National Central Library Permanent URL: [https://hdl.handle.net/11296/qmc693](https://hdl.handle.net/11296/qmc693)
* Tango Controls Official Documentation & Training Materials (ESRF / SOLEIL / ALBA / ELETTRA Collaboration): [https://www.tango-controls.org](https://www.tango-controls.org)
* ISA-95 (IEC 62264) Enterprise-Control System Integration Standard.

---

> *✍️ **Author's Note (Colophon)**: The field experience, architectural trade-offs, and final editorial review are entirely the author's own; structural drafting, Mermaid diagrams, and bilingual translation were assisted by AI.*
