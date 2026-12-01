# Lossless Network (RDMA / RoCEv2) — Article Audit, Knowledge Gaps & SONiC Deep Dive

> **Source article**: [无损网络面试必背60题：PFC、ECN、DCQCN 一次讲透](https://mp.weixin.qq.com/s/yPZ1s5zcs26zhKnp8X1nag) (算力网络人才站, 2026.11)
>
> **Related local notes**:
> - [buffer_management.md](../../sonic/qos/buffer_management.md) — ASIC MMU cells, Ingress PG vs Egress Queue, `BUFFER_POOL` / `BUFFER_PROFILE` / `WRED_PROFILE` / watermarks
> - [buffer_triage.md](../../sonic/qos/buffer_triage.md) — Hands-on MMU watermark & drop triage on a live SONiC T0
> - [pcbb.md](../../sonic/qos/pcbb.md) — DualToR `tunnel_qos_remap` (PCBB) vendor comparison & how priority remapping breaks bounce-path PFC deadlocks

---

## 1. Technical Audit: What Is Wrong or Misleading in the Article

The article is a useful high-level interview outline, but it contains **several hard factual errors** (wrong protocol opcode, inverted buffer math, wrong deadlock conditions, wrong DCBX scope) and **important oversimplifications** that will trip up a SONiC engineer in real debugging or senior interviews.

### 1.1 High-Severity Factual Errors

| Q# | Article Claim | Why It Is Wrong / Ground Truth |
| --- | --- | --- |
| **Q17** | PFC uses PAUSE frames with `EtherType 0x8808, opcode 01` | **Wrong opcode.** Legacy IEEE 802.3x global PAUSE is `0x0001`. IEEE 802.1Qbb PFC is **`0x0101`** (dst MAC `01:80:C2:00:00:01`, EtherType `0x8808`, 8-bit `class_enable_vector`, `8 × 16-bit` pause quanta). |
| **Q16, Q20, Q37** | "XOFF water-level must be higher than headroom so buffer can hold in-flight packets" (`XOFF 水线要高于 headroom`); "queue triggers PFC"; "send PAUSE (`XON=0`) to resume" | **Three stacked errors:**<br>1. **Ingress PG vs Egress Queue:** Egress queues *never* generate PFC. PFC TX is triggered by **Ingress Priority Group (PG)** occupancy; PFC RX pauses the **Egress Queue** (via `MAP_PFC_PRIORITY_TO_QUEUE`).<br>2. **Headroom sits *above* the XOFF trigger, not below it:** In occupancy-from-0 terms, the invariant is `PG_limit - XOFF >= headroom` (not `XOFF > headroom`; on long 400G/800G cables headroom can easily exceed the shared XOFF trigger). In **SAI/SONiC**, `xoff` (`SAI_BUFFER_PROFILE_ATTR_XOFF_TH`) *is* the headroom size itself, while `dynamic_th`/`static_th` sets the XOFF trigger.<br>3. **XON framing & refresh:** There is no "XON=0" field; resuming sends a PFC frame with the priority's enable bit set and **`time[p] = 0` quanta**. While congested, the switch must also **periodically re-send** PFC frames before `time[p]` expires (max `0xFFFF` quanta = ~335 µs @ 100G, ~84 µs @ 400G, ~42 µs @ 800G). |
| **Q25** | Headroom estimation: `link_rate × PFC_reaction_time + port_count` (`+ 端口数量`) | **Dimensionally invalid.** Adding a dimensionless port count to bytes makes no sense. Per-PG headroom is a **single-port** calculation: `2 × cable_len / v_fiber × rate + peer_response_time + local_MAC/PHY/gearbox/pipeline_delay + MTU` adjusted for ASIC cell quantization. Port count (× lossless PGs per port) scales the **Shared Headroom Pool (SHP)** total size (`sum / oversubscription_ratio`), not per-PG headroom. Also, "往返时延" here means **1-hop cable propagation RTT** (~10 ns/m in fiber), *not* end-to-end network RTT. |
| **Q27, Q28, Q38, Q41** | Deadlock requires 4 simultaneous conditions including **(1) multiple lossless priorities** and **(2) buffer sharing**; "isolate lossless buffer from lossy buffer to prevent deadlock"; "enabling deadlock detection avoids deadlock"; "lossless queues use static threshold" | **Major misconception:**<br>1. **A single lossless priority is enough to deadlock.** Classic Clos routing-loop deadlocks and DualToR bounce deadlocks happen with just *one* lossless priority (e.g., priority 3).<br>2. **Buffer sharing with lossy queues is NOT a necessary condition for deadlock**, and giving lossless queues a dedicated buffer does **not** prevent deadlocks. In SONiC, `ingress_lossy_profile` and lossless PGs routinely share `ingress_lossless_pool`. The actual necessary & sufficient condition for PFC deadlock is a **cycle in the Channel/Buffer Dependency Graph (CDG)** among lossless buffers (e.g., transient routing loop during link flap/BGP convergence, or U-turn bounce without priority remap).<br>3. **PFCWD does not *prevent* deadlock** — it is a *reactive* safety valve that detects a stuck paused queue and **drops** (or forwards lossily) packets to break the cycle after it occurs.<br>4. **Dynamic vs Static:** In SONiC/real ASICs, ingress lossless PGs predominantly use **dynamic** shared-pool thresholds (`dynamic_th`, alpha-based) + a **Shared Headroom Pool** (`BUFFER_POOL.xoff`), not purely static buffers (while `egress_lossless_pool` typically uses `static`). |
| **Q43** | DCBX negotiates "PFC, ETS, **DCQCN parameters**, etc." | **False.** DCBX (IEEE 802.1Qaz, carried over L2 LLDP TLVs) only negotiates L2 DCB capabilities: **PFC** (802.1Qbb), **ETS** (802.1Qaz bandwidth/scheduling groups), and **Application Priority** (e.g., UDP 4791 -> priority). DCBX has **no TLV for ECN/WRED or DCQCN** (which are L3/L4 end-to-end). |
| **Q29, Q50** | "Limit PFC pause propagation hop count" (`限制 pause 传播跳数`) | **No such mechanism exists.** PFC frames are strictly L2 link-local (never forwarded) and carry **no TTL or hop-count field**. Pause "propagation" happens indirectly via upstream buffer backpressure. You bound propagation by tuning ECN/DCQCN (preventing XOFF), enabling **PFCWD**, or terminating the lossless domain at tier boundaries. |

### 1.2 Medium-Severity Oversimplifications & Outdated Claims

| Q# | Article Claim | Missing Nuance / Correction |
| --- | --- | --- |
| **Q4** | "RDMA has 3 implementations: InfiniBand, RoCEv1, RoCEv2" | Omits **iWARP** (RDMA over TCP/IP — runs on lossy Ethernet without PFC), which is the third classic RDMA standard alongside IB and RoCE. Also omits modern AI transports like **AWS SRD** and **Ultra Ethernet Transport (UET)**. |
| **Q6, Q7, Q11** | "RDMA uses Go-Back-N and lacks fine-grained congestion control / selective retransmission" | Accurate for legacy IB/early RoCEv2 RC, but **outdated in 2026**. Modern NICs (NVIDIA ConnectX-6 DX/7, BlueField-3, Broadcom Thor) support **Selective Repeat** (and Out-of-Order delivery) plus hardware congestion control (DCQCN, RTTCC/ZTR, HPCC, TIMELY). Losslessness/ultra-low loss still matters for AI collectives because even a single retransmission's tail latency stalls synchronous AllReduce barriers. |
| **Q19, Q22, Q23** | ECN marks CE "when queue exceeds waterline"; DCQCN rate increase has "fast recovery + additive increase" | Missing key mechanics:<br>1. Switch **only marks `CE` (`11`)** on packets already carrying **`ECT(0)` (`10`) or `ECT(1)` (`01`)**; `Not-ECT` (`00`) packets must never be marked.<br>2. Marking is **probabilistic (WRED)** between `K_min` and `K_max` (linearly from `0` to `P_max`, 100% above `K_max`), evaluated on the **egress queue**.<br>3. **CNP** is a RoCEv2 packet (`BTH opcode 0x81`, UDP 4791), rate-limited at the receiver (e.g., 1 per 50 µs per QP) and sent in a **high-priority queue (typically DSCP 48)** so CNPs aren't stuck behind congested data.<br>4. DCQCN rate increase has **three stages** — Fast Recovery, Additive Increase, and **Hyper Increase** — driven by both a byte counter (`BC`) and a timer (`T`), alongside EWMA congestion factor `α` decay. |
| **Q33** | "Map RoCE traffic to DSCP 26 / 48" | **Dangerous conflation.** `DSCP 26` (`AF31`) is a common vendor default for **RoCEv2 data** (while Azure/SONiC uses **DSCP 3 and DSCP 4**). **`DSCP 48` (`CS6`)** is reserved for **CNP and/or control plane (BGP)** — putting bulk RoCE data into DSCP 48 starves control plane or collides with CNPs. |
| **Q36** | "SRH/IP encapsulation adds overhead; use 9000B Jumbo Frame for RDMA" | 1. **SRH** is SRv6 Segment Routing Header — not used in standard RoCEv2 fabrics. Real RoCEv2 overhead is `Eth/VLAN (18B) + IP (20/40B) + UDP (8B) + BTH (12B) + RETH/AETH (4-16B) + ICRC (4B)` (plus VXLAN/IPinIP if tunnelled).<br>2. **IB/RoCE payload MTU maxes out at 4096 bytes** (valid IB MTUs: 256, 512, 1024, 2048, 4096). Setting Ethernet MTU to 9100B does *not* generate 9000B RDMA packets; it just ensures the 4096B RoCE payload + all headers fit without fragmentation. |
| **Q44** | "Headroom must be configured on both switch and NIC" | Switch-side headroom (`xoff`, SHP) is explicitly configured for cable/speed. On the NIC side, you do not configure switch-style `xoff` headroom; what matters is NIC **PFC RX response time** (meeting IEEE 802.3 31B.3.7 pause quanta so switch headroom isn't overrun) and ensuring **host/PCIe backpressure** doesn't cause a buggy NIC to spew continuous PFC TX frames ("rogue NIC PFC storm"). |

### 1.3 Minor Issues

- **Q51**: Calls the congested queue a "DSCP 队列" — hardware queues are indexed `0–7` (after `DSCP -> TC -> Queue`), not by DSCP (`0–63`).
- **Q59**: Typo (`若与皖其他任务时间重合` → `若与其他任务时间重合`), and omits physical-layer/host contributors to fluctuating training throughput (optical CRC/FEC errors, link flap, PCIe Gen downgrade/throttling, incast).

---

## 2. Knowledge Gaps for a Junior SONiC Engineer

To actually design, configure, or debug a lossless network on SONiC, you need seven foundational mental models that interview Q&A lists usually gloss over.

### 2.1 One Shared MMU, Fixed-Size Cells, and Ingress PG vs Egress Queue

A switch does **not** copy a packet from an "ingress buffer" to an "egress buffer". There is **one** shared packet memory managed by the **MMU**, divided into fixed-size **cells** (typically 208 B, 256 B, or 384 B depending on ASIC; a 64B packet still occupies 1 full cell, wasting the rest — that is why small packets inflate buffer usage).

Each admitted packet is stored **once** and simultaneously charged to **two accounting counters**:
1. **Ingress Priority Group (PG)** — indexed by `(ingress_port, pg_index)` → drives **ingress drop (lossy)** or **PFC PAUSE TX (lossless)**.
2. **Egress Queue** — indexed by `(egress_port, queue_index)` → drives **egress drop**, **WRED/ECN marking**, **scheduling (DWRR/STRICT)**, and **PFC PAUSE RX reaction**.

```mermaid
flowchart LR
    subgraph Ingress["Ingress Port (RX)"]
        DSCP["IP DSCP (0-63)<br/>or 802.1p (0-7)"] --> TC["Internal TC (0-7)<br/>DSCP_TO_TC_MAP"]
        TC --> PG["Ingress PG (0-7)<br/>TC_TO_PRIORITY_GROUP_MAP"]
        PG -- "occ > shared limit<br/>(enters headroom xoff)" --> PFCTX["Emit PFC PAUSE TX<br/>802.1Qbb opcode 0x0101"]
    end

    subgraph MMU["Shared Switch MMU (Single Copy, Fixed Cells)"]
        BUF["Packet stored ONCE<br/>charged to BOTH<br/>Ingress PG & Egress Queue"]
    end

    subgraph Egress["Egress Port (TX)"]
        TC --> Q["Egress Queue (0-7)<br/>TC_TO_QUEUE_MAP"]
        Q -- "K_min <= occ < K_max<br/>(ECT only)" --> ECN["WRED ECN Mark<br/>IP ECN -> CE (11)"]
        PFCRX["RX PFC PAUSE<br/>from downstream"] -- "MAP_PFC_PRIORITY_TO_QUEUE" --> Q
        Q --> SCH["Scheduler<br/>(DWRR / STRICT)"]
    end

    PG -. "account" .-> BUF
    Q -. "account" .-> BUF
    SCH --> WIRE["Wire TX"]
```

> **Why this matters when debugging:**
> - **A PG is a counter, not a FIFO.** Packets arriving on `Ethernet0` PG3 bound for `Ethernet4` (congested) and `Ethernet8` (healthy) share the *same* `(Ethernet0, PG3)` counter. Even though `Ethernet8` drains normally, the stuck packets for `Ethernet4` keep `(Ethernet0, PG3)` above XOFF, so `Ethernet0` pauses *all* prio-3 traffic from its upstream neighbor (**Head-of-Line / Victim Flow blocking**).
> - **PFC TX** on port `X` means port `X`'s **ingress PG** is backed up. **PFC RX** on port `Y` means port `Y`'s **downstream peer** is backed up and pausing port `Y`'s **egress queue**.
> - See [buffer_management.md](../../sonic/qos/buffer_management.md) for deep details on cell accounting and live switch dumps.

### 2.2 The 5 QoS Index Spaces & Why L3 Clos Uses DSCP Trust

| Identifier | Range | Where It Lives | How It Is Set / Used |
| --- | --- | --- | --- |
| **DSCP** | `0–63` | IPv4/IPv6 header (upper 6 bits of TOS/TC byte) | Set by sender NIC/app; **survives L3 routing** across ToR/Leaf/Spine hops |
| **802.1p (PCP)** | `0–7` | 802.1Q VLAN tag (L2) | Stripped/rewritten at every L3 router hop — unusable end-to-end across L3 Clos unless re-marked every hop |
| **TC (Traffic Class)** | `0–7` | Internal to switch pipeline only | Derived via `DSCP_TO_TC_MAP` (or `DOT1P_TO_TC_MAP`) |
| **PG (Priority Group)** | `0–7` | Ingress MMU accounting | `TC_TO_PRIORITY_GROUP_MAP`; hardware **PFC TX priority == PG index** |
| **Queue** | `0–7` | Egress MMU + Scheduler + WRED | `TC_TO_QUEUE_MAP`; incoming **PFC RX** maps to queue via `MAP_PFC_PRIORITY_TO_QUEUE` |

**Common DSCP conventions (don't mix them up!):**
- **Microsoft Azure / SONiC default (`AZURE` profile):**
  - `DSCP 3 → TC 3 → PG 3 / Q 3` (lossless)
  - `DSCP 4 → TC 4 → PG 4 / Q 4` (lossless)
  - `DSCP 48 → TC 6 → Q 6` (control plane / high-priority, e.g. BGP / CNP)
  - `DSCP 0` (and most others) → `TC 1 → PG 0 / Q 1` (lossy best-effort); `DSCP 8 → TC 0 → PG 0 / Q 0`
  - DualToR PCBB shadow priorities on uplinks: `DSCP 2 → PG 2 / Q 2`, `DSCP 6 → PG 6 / Q 6` (see [pcbb.md](../../sonic/qos/pcbb.md)).
- **NVIDIA / Mellanox & many enterprise RoCEv2 guides:**
  - `DSCP 26` (`AF31`, binary `011010`) → `TC 3` (RoCEv2 data)
  - `DSCP 48` (`CS6`, binary `110000`) → `TC 6` (CNP)

### 2.3 Wire-Level Formats & Real Numbers

#### (a) IEEE 802.1Qbb PFC Frame
```text
+-------------------+-------------------+----------+--------+----------------------+-------------------+-------+
| Dst MAC           | Src MAC           | EtherType| Opcode | Class Enable Vector  | Time[0..7]        | Pad / |
| 01:80:C2:00:00:01 | <port MAC>        | 0x8808   | 0x0101 | 2B (high byte 0,     | 8 x 16-bit quanta | FCS   |
| (link-local MC)   |                   | (MAC Ctl)| (PFC)  | low byte = 8-bit map)| (1 q = 512 bits)  |       |
+-------------------+-------------------+----------+--------+----------------------+-------------------+-------+
```
- **Pause quantum = time to transmit 512 bits** on the link:

| Link Speed | 1 Quantum (512 bits) | Max Pause (`0xFFFF` = 65,535 quanta) |
| --- | --- | --- |
| 10 Gbps | 51.2 ns | 3.36 ms |
| 100 Gbps | 5.12 ns | 335.5 µs |
| 400 Gbps | 1.28 ns | 83.9 µs |
| 800 Gbps | 0.64 ns | 41.9 µs |

- Because max pause at 400G is only **83.9 µs**, a congested switch must emit **continuous refresh PAUSE frames** to keep the peer paused. That is why a jammed queue produces thousands of `PFC_RX` frames per second (and why SONiC's PFC Watchdog checks for increasing `PFC_RX` with zero `ON2OFF` transitions).

#### (b) IP Header ECN 2-Bit Field (RFC 3168)
The IPv4 TOS byte (IPv6 Traffic Class byte) splits into **DSCP (upper 6 bits)** + **ECN (lower 2 bits)**:

| ECN Bits | Codepoint | Meaning | Switch Action When Congested |
| --- | --- | --- | --- |
| `00` | `Not-ECT` | Sender is not ECN-capable | **Must NOT mark CE** (drop if tail/WRED drop enabled) |
| `10` | `ECT(0)` | ECN-Capable Transport (default for RoCEv2 & TCP) | Mark to `11` (`CE`) per WRED probability |
| `01` | `ECT(1)` | ECN-Capable Transport (used by L4S / some DC transports) | Mark to `11` (`CE`) per WRED probability |
| `11` | `CE` | Congestion Experienced | Leave as `11` |

#### (c) RoCEv2 & CNP Encapsulation
- **RoCEv2 data packet:** `Ethernet (14-18B) | IPv4/v6 (20/40B, DSCP+ECT) | UDP (8B, dst=4791, src=flow entropy for ECMP) | IB BTH (12B: opcode, dest QP, PSN) | [RETH/AETH] | Payload (≤ 4096B IB MTU) | ICRC (4B) | FCS (4B)`.
  - Notice **UDP source port** is randomized per QP/flow by the NIC so switches can ECMP-hash RoCEv2 flows across spine links!
  - **IB MTU cap = 4096B** regardless of whether Ethernet MTU is 9000 or 9100B.
- **CNP (Congestion Notification Packet, IBTA Annex A17):** RoCEv2 packet with **`BTH opcode = 0x81`**, sent from receiver back to sender's IP/QP, typically marked with `DSCP 48` (high priority) and `ECN = Not-ECT` (`00`), rate-limited per QP (e.g. `N_cnp = 50 µs`).

### 2.4 Buffer Admission Math: Dynamic Thresholds & Headroom Sizing

#### (a) Anatomy of a Lossless Ingress PG
```text
  +-------------------------------+ <- hard limit (drops if exceeded = lossless violation!)
  |       Headroom (xoff)         | <- absorbs in-flight bytes AFTER PAUSE TX
  +-------------------------------+ <- XOFF trigger = size + dynamic_th/static_th ceiling
  |      Shared Pool Region       | <- ceiling = alpha × free_pool  (alpha = 2^dynamic_th)
  +-------------------------------+ <- guaranteed / reserved (size)
  |     Reserved / Guaranteed     | <- private per-PG bytes, never contended
  +-------------------------------+ 0

  XON resume condition:  occupancy <= max(xon, XOFF_trigger - xon_offset)
```
- **Dynamic threshold (`mode = dynamic`):**
  $$\alpha = 2^{\text{dynamic\_th}}, \qquad \text{ceiling} = \alpha \times \text{free\_pool}$$
  With a single active PG on a pool of size $S$, steady-state max occupancy is $\frac{\alpha}{1 + \alpha} S$ (e.g., `dynamic_th = 0` → $\alpha = 1$ → $50\%$ of pool; `dynamic_th = -2` → $\alpha = 1/4$ → $20\%$; `dynamic_th = 3` → $\alpha = 8$ → $88.9\%$). As more PGs become active, `free_pool` shrinks so every PG's ceiling shrinks fairly.

#### (b) Real Headroom Calculation (from SONiC's `buffer_headroom_mellanox.lua`)
Headroom must absorb all bytes arriving during the pause reaction loop:
1. **Wire propagation (2× one-way):** $2 \times \text{cable\_length} \times \frac{\text{port\_speed}}{v_{\text{fiber}}}$ ($v_{\text{fiber}} \approx 1.98 \times 10^8\text{ m/s}$, i.e. ~5 ns/m one-way, ~10 ns/m RTT → **125 B/m @ 100G, 500 B/m @ 400G, 1000 B/m @ 800G**).
2. **In-flight MTU frame:** 1 max-size frame (`port_mtu`) already mid-transmission when PAUSE arrives at the peer.
3. **Peer PFC reaction latency** (`peer_response_time`, per IEEE 802.3 Clause 31B.3.7 pause quanta budget: e.g., 394 quanta @ 100G, 905 quanta @ 400G/800G).
4. **Local switch MAC/PHY + gearbox (2×) + ASIC pipeline latency.**
5. **Cell quantization amplification** (`cell_occupancy` factor): a burst of 64B frames wastes `cell_size - 64` bytes per cell (e.g., 4× amplification on 256B cells!).
6. **Shared Headroom Pool (SHP):** Instead of statically reserving `num_ports × num_lossless_pgs × xoff`, `BUFFER_POOL.xoff` creates a shared pool of headroom oversubscribed by `over_subscribe_ratio` (e.g. 2×–4×), relying on statistical multiplexing that not every port hits headroom simultaneously.

### 2.5 ECN/WRED + DCQCN Closed-Loop Tuning

On the **egress queue**, WRED evaluates queue occupancy $Q$ on `ECT` packets:
- $Q < K_{\min}$: 0% CE mark
- $K_{\min} \le Q < K_{\max}$: mark CE with probability $P(Q) = P_{\max} \cdot \frac{Q - K_{\min}}{K_{\max} - K_{\min}}$
- $Q \ge K_{\max}$: 100% CE mark

On the **sender NIC (DCQCN, SIGCOMM 2015)**:
- **On CNP arrival (rate decrease):**
  - Save target rate $R_T \leftarrow R_C$ (only on first CNP in a decrease interval)
  - Cut current rate: $R_C \leftarrow R_C \cdot (1 - \alpha / 2)$
  - Increase congestion estimate: $\alpha \leftarrow (1 - g)\alpha + g$ (default $g = 1/256$)
- **Every $\alpha$-update timer without CNP:** $\alpha \leftarrow (1 - g)\alpha$
- **Rate increase (driven by byte counter `BC` AND timer `T`, threshold `F` stages, default `F = 5`):**
  1. **Fast Recovery (stages $\le F$):** $R_C \leftarrow (R_T + R_C) / 2$
  2. **Additive Increase (one of BC/T $> F$):** $R_T \leftarrow R_T + R_{AI}$; $R_C \leftarrow (R_T + R_C) / 2$
  3. **Hyper Increase (both BC and T $> F$):** $R_T \leftarrow R_T + (\min(\text{bc\_stage}, \text{t\_stage}) - F) \cdot R_{HAI}$; $R_C \leftarrow (R_T + R_C) / 2$

**Golden tuning rule:** `K_min < K_max < effective XOFF threshold` (in steady state).
- If `K_min` is too **high** (close to or above XOFF): PFC fires before DCQCN reacts → pause spreading and throughput oscillation.
- If `K_min` is too **low**: NICs throttle unnecessarily on benign microbursts → link underutilization.

### 2.6 PFC Failure Modes: HOL, Pause Spreading, and True Deadlock

1. **Head-of-Line (HOL) Blocking / Victim Flows:** One slow receiver fills an egress queue → upstream ingress PG fills → PFC pauses the entire `(port, priority)` → innocent flows sharing that ingress link & priority toward *uncongested* destinations are halted.
2. **Congestion Spreading (Pause Tree):** Paused upstream switch buffers up its own ingress PGs and emits PFC to *its* upstream neighbors, turning a single congested port into a tree of stalled links across the fabric.
3. **PFC Deadlock (Cyclic Buffer Dependency):** Occurs when the directed graph of lossless buffer dependencies (`B1 -> B2` means packets in `B1` must exit through `B2`) forms a **cycle** (`B1 -> B2 -> ... -> B1`).
   - Can occur with **just ONE lossless priority** and **even with completely dedicated buffers**.
   - Common real-world triggers: (a) **transient routing loops** during link flap / BGP withdrawal convergence (Clos valley-free violation), (b) **DualToR bounce-back** when standby ToR U-turns traffic back to T1 on the *same* lossless priority (fixed by PCBB priority remap, see [pcbb.md](../../sonic/qos/pcbb.md)), (c) buggy NICs emitting perpetual PFC TX.
   - Once formed, a deadlock is **self-sustaining even if all senders stop sending**. Only dropping packets *inside* the cycle (PFCWD) or breaking the priority cycle (PCBB) resolves it.

### 2.7 Modern Evolution Beyond Basic RoCEv2 + PFC

- **Selective Repeat & Out-of-Order (OoO) Delivery:** Supported on modern RDMA NICs (ConnectX-6 DX/7, BlueField-3, Thor) so a single lost packet no longer triggers Go-Back-N full-window retransmission.
- **Packet Spraying / Adaptive Routing (AR):** Distributes packets of a single flow across all ECMP paths to eliminate ECMP hash polarization (huge for AI All-to-All / MoE workloads), requiring NIC OoO reassembly.
- **Packet Trimming (e.g. EQDS / NDP / SONiC `packet-trimming`):** Instead of dropping a congested packet silently (causing slow RTO), the switch trims the payload and forwards just the tiny header on a high-priority queue to notify the receiver immediately. (SONiC already has `packet_discard_action` in `buffermgrdyn` and `sonic-trimming` CLI plugins!)
- **Ultra Ethernet Transport (UET):** Standardized by Ultra Ethernet Consortium (UEC) to deliver RDMA-class performance over *lossy* or lightly-buffered Ethernet using packet spraying, receiver-driven / RTT-based congestion control, and selective reliability.

---

## 3. How SONiC Works for Lossless Networking

### 3.1 End-to-End Architecture (Control Plane → Redis → SAI → ASIC)

```mermaid
flowchart TB
    subgraph Config["Config Layer"]
        J2["HWSKU templates<br/>qos.json.j2 / buffers.json.j2"] --> CDB["CONFIG_DB (DB 4)<br/>PORT_QOS_MAP, WRED_PROFILE,<br/>BUFFER_POOL/PROFILE/PG/QUEUE,<br/>PFC_WD, CABLE_LENGTH"]
        CLI["CLI: config pfc / pfcwd / ecn / mmu<br/>ecnconfig, mmuconfig"] --> CDB
    end

    subgraph SWSS["swss Container"]
        BMGR["buffermgrd<br/>Traditional: buffermgr.cpp<br/>Dynamic: buffermgrdyn.cpp + vendor Lua"]
        QORCH["orchagent: QosOrch<br/>QoS Maps, Scheduler, WRED/ECN"]
        BORCH["orchagent: BufferOrch<br/>Pools, Profiles, PG, Queue"]
        PORCH["orchagent: PortsOrch<br/>pfc_enable, pfc_asym"]
        WDORCH["orchagent: PfcWdSwOrch / PfcWdHwOrch<br/>Action: ZeroBuffer / ACL / Lossy / DLR"]
    end

    subgraph DBs["Redis DBs"]
        ADB["APPL_DB (DB 0)"]
        ASDB["ASIC_DB (DB 1)"]
        CNDB["COUNTERS_DB (DB 2)<br/>+ FLEX_COUNTER_DB (DB 5)"]
    end

    subgraph HW["syncd Container & Silicon"]
        SYNCD["syncd + Vendor SAI SDK<br/>+ FlexCounter Poller"]
        ASIC["Switch ASIC<br/>MMU / QoS / WRED / PFC"]
    end

    CDB --> BMGR --> ADB
    CDB --> QORCH
    CDB --> PORCH
    CDB --> WDORCH
    ADB --> BORCH
    QORCH --> ASDB
    BORCH --> ASDB
    PORCH --> ASDB
    WDORCH --> ASDB
    ASDB --> SYNCD --> ASIC
    ASIC --> SYNCD --> CNDB
    CNDB -- "pfc_detect_*.lua / pfc_restore.lua<br/>PUBLISH PFC_WD_ACTION" --> WDORCH
```

### 3.2 Pillar 1: QoS Maps & PFC Enable (`QosOrch` + `PortsOrch`)

Defined in `sonic-swss/orchagent/qosorch.cpp` and `portsorch.cpp`:

| `CONFIG_DB` Table | Bound Via `PORT_QOS_MAP` Field | SAI Object / Attribute | Role |
| --- | --- | --- | --- |
| `DSCP_TO_TC_MAP` | `dscp_to_tc_map` | `SAI_PORT_ATTR_QOS_DSCP_TO_TC_MAP` | IP DSCP (0–63) → internal TC (0–7) |
| `DOT1P_TO_TC_MAP` | `dot1p_to_tc_map` | `SAI_PORT_ATTR_QOS_DOT1P_TO_TC_MAP` | L2 802.1p (0–7) → internal TC (0–7) |
| `TC_TO_PRIORITY_GROUP_MAP` | `tc_to_pg_map` | `SAI_PORT_ATTR_QOS_TC_TO_PRIORITY_GROUP_MAP` | TC → Ingress PG (0–7) |
| `TC_TO_QUEUE_MAP` | `tc_to_queue_map` | `SAI_PORT_ATTR_QOS_TC_TO_QUEUE_MAP` | TC → Egress Queue (0–7) |
| `MAP_PFC_PRIORITY_TO_QUEUE` | `pfc_to_queue_map` | `SAI_PORT_ATTR_QOS_PFC_PRIORITY_TO_QUEUE_MAP` | Received PFC priority → Egress Queue to pause |
| `PORT_QOS_MAP` | `pfc_enable` (e.g. `"3,4"`) | `SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL` | Bitmap of priorities allowed to TX/RX PFC |
| `PORT` | `pfc_asym` (`"on"`/`"off"`) | `SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_MODE` | **Asymmetric PFC:** when `SEPARATE`, sets `SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_RX = 0xff` (honors RX pause on all 8 priorities) while TX pause only fires for `pfc_enable` |
| `SCHEDULER` | `QUEUE\|<port>\|<q>\|scheduler` | `SAI_QUEUE_ATTR_SCHEDULER_PROFILE_ID` | `DWRR` / `WRR` / `STRICT` weights & `cir`/`pir` shaping |

> **Important SONiC rule:** A PG is truly lossless **only if BOTH** (1) its `BUFFER_PROFILE` defines `xoff`, **and** (2) its priority is included in `PORT_QOS_MAP|pfc_enable`. Missing either one causes silent drops.

### 3.3 Pillar 2: Buffer Management — Traditional vs Dynamic Model (`buffermgrd` + `BufferOrch`)

Selected by `DEVICE_METADATA|localhost|buffer_model` (`sonic-swss/cfgmgr/buffermgrd.cpp`):

1. **Traditional model (`traditional`, `buffermgr.cpp`):**
   - Buffer pools, profiles, and per-port PG/queue bindings are **pre-rendered** at boot from per-HWSKU Jinja templates (`device/<vendor>/<platform>/<hwsku>/buffers.json.j2` + `qos.json.j2`).
   - `buffermgrd` matches port speed and `CABLE_LENGTH` against `pg_profile_lookup.ini` and pushes `BUFFER_POOL_TABLE`, `BUFFER_PROFILE_TABLE`, `BUFFER_PG_TABLE`, `BUFFER_QUEUE_TABLE` to `APPL_DB`.
   - Simple and deterministic, but static: changing speed/MTU/cable length requires matching pre-baked profile entries.

2. **Dynamic model (`dynamic`, `buffermgrdyn.cpp`):**
   - `buffermgrd` (`BufferMgrDynamic`) **computes headroom (`xoff`, `xon`, `size`) and pool sizes at runtime** using vendor Lua scripts (`cfgmgr/buffer_headroom_mellanox.lua`, `buffer_headroom_barefoot.lua`, `buffer_pool_*.lua`).
   - Inputs read dynamically from Redis:
     - `STATE_DB.ASIC_TABLE`: `cell_size`, `pipeline_latency`, `mac_phy_delay`, `peer_response_time`
     - `CONFIG_DB.PORT`: `speed`, `mtu`, lane count, `admin_status` (admin-down ports release their lossless PGs)
     - `CONFIG_DB.CABLE_LENGTH`: per-port cable length (e.g. `40m`, `300m`)
     - `CONFIG_DB.LOSSLESS_TRAFFIC_PATTERN`: `mtu`, `small_packet_percentage`
     - `CONFIG_DB.DEFAULT_LOSSLESS_BUFFER_PARAMETER`: `over_subscribe_ratio`
   - Automatically recalculates and updates `APPL_DB` whenever port speed, MTU, cable length, or lossless PG set changes!
   - `BufferOrch` (`sonic-swss/orchagent/bufferorch.cpp`) consumes `APPL_DB` and creates/updates `SAI_OBJECT_TYPE_BUFFER_POOL`, `SAI_OBJECT_TYPE_BUFFER_PROFILE`, `SAI_OBJECT_TYPE_INGRESS_PRIORITY_GROUP`, and `SAI_OBJECT_TYPE_QUEUE`.

### 3.4 Pillar 3: ECN / WRED (`QosOrch` + `WRED_PROFILE`)

- Configured in `CONFIG_DB.WRED_PROFILE` (e.g. `AZURE_LOSSLESS`) and attached to lossless egress queues via `QUEUE|<port>|<idx>|wred_profile`:
  ```json
  "WRED_PROFILE": {
    "AZURE_LOSSLESS": {
      "ecn": "ecn_all",
      "wred_green_enable": "true",
      "green_min_threshold": "2000000",
      "green_max_threshold": "10000000",
      "green_drop_probability": "5",
      "wred_yellow_enable": "true",
      "yellow_min_threshold": "1048576",
      "yellow_max_threshold": "2097152",
      "yellow_drop_probability": "5",
      "wred_red_enable": "true",
      "red_min_threshold": "1048576",
      "red_max_threshold": "2097152",
      "red_drop_probability": "5"
    }
  }
  ```
- `QosOrch` (`WredMapHandler`) translates `ecn` (`ecn_none` / `ecn_green` / ... / `ecn_all`) to `SAI_WRED_ATTR_ECN_MARK_MODE` and attaches the WRED profile via `SAI_QUEUE_ATTR_WRED_PROFILE_ID`.
- **Crucial detail:** With `ecn = ecn_all` and `wred_green_enable = true`, green packets exceeding `green_min_threshold` are **ECN-marked (`CE`), NOT dropped**. Any color enabled for WRED but *excluded* from `ecn` mode will be **dropped**!
- Tuned at runtime via `ecnconfig` / `config ecn` (without reboot).

### 3.5 Pillar 4: PFC Watchdog — PFCWD (`PfcWdSwOrch` vs `PfcWdHwOrch`)

SONiC protects fabrics from PFC storms and deadlocks via **PFC Watchdog** (`CONFIG_DB.PFC_WD`, timers: `detection_time` 100–5000 ms, `restoration_time` 100–60000 ms):

1. **Software PFCWD (`PfcWdSwOrch`, `sonic-swss/orchagent/pfcwdsworch.cpp`):**
   - `orchagent` registers lossless queues (`PORT_QOS_MAP.pfcwd_sw_enable`) into `FLEX_COUNTER_DB` under group `PFC_WD`.
   - `syncd`'s FlexCounter thread periodically polls the ASIC and writes into `COUNTERS_DB`, then runs a vendor Lua detection plugin inside Redis (e.g., `pfc_detect_broadcom.lua`, `pfc_detect_mellanox.lua`, `pfc_detect_cisco-8000.lua`) and restoration plugin (`pfc_restore.lua`).
   - **Detection condition (Broadcom example, `pfc_detect_broadcom.lua`):**
     ```lua
     pfc_rx_packets - pfc_rx_packets_last > 0
       and pfc_on2off - pfc_on2off_last == 0
       and queue_pause_status_last == 'true'
       and queue_pause_status == 'true'
     ```
     (Requires at least **2 consecutive polls** agreeing so a single burst straddling counter reads cannot false-trigger; decrements `PFC_WD_DETECTION_TIME_LEFT` by actual monotonic elapsed time.)
   - When `time_left <= 0`, Lua executes `PUBLISH PFC_WD_ACTION '["<queue_oid>","storm"]'`.
   - **Restoration (`pfc_restore.lua`):** Once mitigated, if `SAI_PORT_STAT_PFC_<q>_RX_PKTS` stops incrementing for `restoration_time`, Lua publishes `"restore"`.

2. **Hardware PFCWD (`PfcWdHwOrch`, `sonic-swss/orchagent/pfcwdhworch.h`):**
   - Offloads detection & restoration timers directly to ASIC hardware using SAI DLDR (`enableDldrOnLosslessQueues`), receiving async `onQueuePfcDeadlock` notifications from `syncd` without software polling jitter.

3. **Mitigation Actions (`sonic-swss/orchagent/pfcactionhandler.cpp`):**
   - **`drop` (default):** Stops the queue from honoring PFC and drops all queued/incoming packets on that priority to break the deadlock cycle — implemented via:
     - `PfcWdZeroBufferHandler` (attaches a 0-size buffer profile to the jammed queue so ASIC drains/drops it), or
     - `PfcWdAclHandler` (installs ingress/egress drop ACL rules for that port/queue), or
     - `PfcWdDlrHandler` (ASIC hardware DLR drop).
   - **`forward`:** `PfcWdLossyHandler` disables PFC on that queue so traffic forwards lossily without honoring incoming PAUSE frames.
   - **`alert`:** Logs syslog + increments storm counters without altering data-plane forwarding (observe-only).
   - **`big_red_switch`:** Global emergency toggle (`config pfcwd big_red_switch enable`) that immediately puts *all* lossless queues into mitigation mode across the switch.

### 3.6 Pillar 5: DualToR Bounce-Back Deadlock Prevention (`tunnel_qos_remap` / PCBB)

In DualToR active-standby topologies, traffic arriving at the standby ToR on lossless `DSCP 3/4` must be IPinIP-encapsulated and bounced back up to T1 toward the active ToR. Without remapping, `T1 -> standby ToR (PG 3) -> T1 (Q 3)` creates a **U-turn inside priority 3** → instant PFC deadlock cycle.

SONiC solves this via **PCBB (`SYSTEM_DEFAULTS|tunnel_qos_remap = enabled`)**:
- Standby ToR remaps bounced outer packets to shadow lossless priorities on uplinks (`inner DSCP 3 → outer DSCP 2 / PG 2 / Q 2`; `inner DSCP 4 → outer DSCP 6 / PG 6 / Q 6`).
- Active ToR decapsulates back to inner `DSCP 3/4` toward the server downlink.
- Because `PG 3 -> Q 2` changes priority at the U-turn, the buffer dependency graph becomes a DAG (acyclic). Full vendor comparison (Cisco 8000, Broadcom, Mellanox) in [pcbb.md](../../sonic/qos/pcbb.md).

### 3.7 SONiC Operational & Troubleshooting CLI Playbook

#### Verification & Config Commands
```bash
# 1. PFC configuration & counters
show pfc priority                         # per-port lossless priorities (pfc_enable)
show pfc asymmetric                       # per-port asymmetric PFC status
show pfc counters                         # per-port, per-priority PFC RX/TX frame counts (wraps pfcstat)
show pfc counters --history               # recent pause duration stats (if pfc_stat_history enabled)
config pfc priority Ethernet0 3 on        # enable PFC on priority 3
config pfc asymmetric Ethernet0 on        # enable asymmetric PFC on Ethernet0

# 2. PFC Watchdog
show pfcwd config                         # detection_time, restoration_time, action, poll_interval
show pfcwd stats                          # storm/restore counts, TX/RX drops, current status (operational/stormed)
show pfcwd stats --history                # recent PFC storm history
config pfcwd start --action drop --restoration-time 2000 ports all 200
config pfcwd stop

# 3. ECN / WRED
ecnconfig -l                              # list all WRED_PROFILE thresholds & drop/mark probabilities
ecnconfig -q 3                            # show ECN on/off status for queue 3
ecnconfig -p AZURE_LOSSLESS -gmin 2000000 -gmax 10000000 -gdrop 5

# 4. Buffers & Watermarks
mmuconfig -l                              # list BUFFER_POOL & BUFFER_PROFILE settings
show priority-group watermark shared      # peak ingress PG shared occupancy (bytes)
show priority-group watermark headroom    # peak ingress PG headroom usage (how close to xoff!)
show priority-group drop                  # non-zero = HEADROOM EXHAUSTED (lossless violated!)
show queue counters                       # per-queue TX packets/bytes + ECN marked + drops
show queue watermark unicast              # peak egress unicast queue occupancy (bytes)
show buffer_pool watermark                # peak pool occupancy (shared & shared headroom pool)
show dropcounters counts                  # switch-wide L2/L3/ACL/buffer drop counters
```

#### Symptom → SONiC Triage Matrix

| Symptom | First Commands to Run | What to Look For |
| --- | --- | --- |
| **Lossless traffic is dropping (RDMA retransmits)** | `show priority-group drop`<br>`show queue counters`<br>`show pfc priority` | • `PG drop > 0` → headroom (`xoff`) exhausted, wrong `CABLE_LENGTH`, or peer ignoring PFC RX.<br>• `Queue drop > 0` on lossless queue → egress profile misconfigured, `ecn` not `ecn_all`, or `pfc_enable` missing.<br>• `PFC_WD` `stormed` → PFCWD intentionally dropped packets to break a storm. |
| **Where did the PFC storm start?** | `show pfc counters` across hops | Follow the **`PFC_x_RX`** trail *downstream*. The root-cause switch has **high `PFC_x_TX` and `PFC_x_RX == 0`** (or points directly at a slow/rogue host NIC sending PFC TX). |
| **PFC deadlock vs ordinary congestion** | `show priority-group watermark shared/headroom`<br>`show queue counters`<br>`show pfc counters`<br>`show pfcwd stats` | **Deadlock signature:** PG watermark pinned constant, `PFC_TX` & `PFC_RX` steadily climbing, `QUEUE_STAT_PACKETS` delta = **0** (zero forward progress), followed by `PFC_WD` storm trigger (`PFC_WD_QUEUE_STATS_DEADLOCK_DETECTED`). |
| **ECN/DCQCN not throttling before PFC fires** | `ecnconfig -l`<br>`show queue counters`<br>`show queue watermark unicast` | Check `ECN_MARKED` counter on the lossless queue. If `PFC_TX` climbs while `ECN_MARKED == 0`: WRED `green_min_threshold` is set too high, WRED profile isn't bound to the queue, or packets arrived as `Not-ECT` (`00`). If `ECN_MARKED` is high on switch but host doesn't slow down → check NIC CNP counters (`ethtool -S`) & DSCP 48 CNP path. |
| **PFCWD slow to detect / false positives** | `sonic-db-cli COUNTERS_DB HGETALL PFCWD_POLL_STATS` | Check `effective_us_max`, `collect_over_interval`, `poll_overrun_2x` (Broadcom SW PFCWD poll telemetry from `pfc_detect_broadcom.lua`). |

---

## 4. Curated Archive of the 60 Q&As (With Inline Corrections)

Preserved from the source article for quick review; items flagged with **`[⚠ Fix: §1]`** had errors or omissions corrected in Section 1 above.

### Part 1: 认知篇 · 为什么需要无损 (Q1–Q15)

1. **什么是无损网络？核心目标？** — 通过流控与拥塞控制让以太网在拥塞时接近零丢包；为 RDMA/RoCE 提供高带宽、低时延、接近零丢包的数据面。
2. **传统以太网为什么“有损”？** — Best-effort 转发，出口缓存满时 tail drop，靠上层 TCP 检测丢包并重传。
3. **RDMA 是什么？相比 TCP 的优势？** — 远程直接内存访问：内核旁路（kernel bypass）、零拷贝（DMA 直写应用内存）、远端 CPU 不参与，时延从毫秒降到微秒级。
4. **RDMA 有哪三种实现方式？** — `[⚠ Fix: §1.2]` 原文列了 IB、RoCEv1、RoCEv2，遗漏了基于 TCP/IP 的 **iWARP**（以及现代的 AWS SRD / Ultra Ethernet UET）。标准三大 RDMA 协议为 **InfiniBand、RoCE (v1/v2)、iWARP**。
5. **RoCEv1 和 RoCEv2 的核心区别？** — ① 封装层次：RoCEv1 在 L2（EtherType `0x8915`），RoCEv2 在 UDP/IP（目的端口 `4791`）；② 路由能力：v1 仅 L2 广播域，v2 可跨 L3 路由；③ 拥塞控制：v2 支持 L3 ECN/DCQCN，v1 主要靠 PFC。
6. **为什么 RDMA 对丢包极其敏感？Go-Back-N 机制？** — `[⚠ Fix: §1.2]` 传统 IB/早期 RoCEv2 RC 采用 Go-Back-N 整窗重传，丢 1 包导致大量后续包重传、有效吞吐暴跌；注：现代网卡（CX-6 DX/7、BF-3 等）已支持 **Selective Repeat** 与硬件拥塞控制，但丢包重传的尾部时延仍严重拖慢同步集合通信。
7. **“丢包率 0.1% 让 RDMA 吞吐腰斩”成立吗？** — 在传统 Go-Back-N RoCE 下基本成立，工程上通常追求无损队列丢包率 `< 10⁻⁶` 或零丢包。
8. **IB 为什么天然无损？与以太网的本质区别？** — IB 在链路层使用基于 **credit（信用）** 的流控，接收端按可用缓存发 credit，机制上不溢出；以太网是尽力而为网络，需额外叠加 PFC + ECN/DCQCN。
9. **“无损”是绝对零丢包吗？** — 工程上指极低丢包率且仅针对**指定的无损优先级队列**，普通有损队列仍允许丢包（且触发 PFCWD 兜底时也会主动丢包破环）。
10. **为什么 AI 大模型训练特别需要无损网络？** — All-Reduce / All-to-All 等集合通信强同步、大流量，单点丢包重传引发木桶效应（straggler），直接拉低 GPU 利用率（MFU）。
11. **TCP 和 RDMA 丢包容忍度差异的根源？** — `[⚠ Fix: §1.2]` TCP 具备 SACK、快速重传和成熟拥塞控制；传统 RDMA 用 Go-Back-N 代价极高（现代 RDMA 网卡逐步引入 Selective Repeat 缩小差距，但强同步低时延需求仍要求极低丢包）。
12. **内核旁路与零拷贝？** — 内核旁路绕过 OS socket/协议栈减少上下文切换；零拷贝由网卡 DMA 直读写应用注册内存（MR），避免内核态与用户态间多次拷贝。
13. **无损网络三大目标？** — 零丢包、低时延（压低队列排队）、高吞吐（跑满带宽），三者需在“不丢包”与“不过早限速/停流”间权衡。
14. **为什么 RoCE 成为智算中心主流而非 IB 一统天下？** — 成本、开放生态、兼容现有以太网运维与 IDC 基础设施、RoCEv2 跨三层易扩展；IB 侧重极致性能但生态封闭成本高。
15. **如何判断网络是否“无损”？** — 三层验证：① 端到端配置一致（DSCP 映射、PFC、ECN、MTU）；② 交换机与网卡计数（无损 PG/队列 drop 为 0、ECN/CNP 正常、无异常 PFC 死锁）；③ `perftest` / `nccl-tests` 压测接近线速、零重传、低尾时延。

### Part 2: 机制篇 · 怎么做到无损 (Q16–Q30)

16. **PFC 工作原理？XOFF / XON 是什么？** — `[⚠ Fix: §1.1]` IEEE 802.1Qbb 按 8 个优先级逐跳流控。**入方向 PG（Ingress PG）** 占用超过 XOFF 触发点时，向上游发 PFC PAUSE 帧（携带 `time[p] > 0` quanta，并定期刷新）；回落到 XON 恢复线以下时，发 **`time[p] = 0`** quanta 的 PFC 帧恢复。
17. **PFC 工作在哪一层？与 802.3x 的区别？** — `[⚠ Fix: §1.1]` 数据链路层，dst MAC `01:80:C2:00:00:01`，EtherType `0x8808`，**PFC opcode 为 `0x0101`**（802.3x 全局 PAUSE 才是 `0x0001`）。802.3x 停整个端口，PFC 按 8 个优先级独立暂停。
18. **为什么 PFC 要基于优先级而非全局暂停？** — 数据中心混合承载无损 RDMA 与普通有损业务，按优先级暂停可保护无损队列同时不影响其他队列转发与带宽利用率。
19. **ECN 工作原理？CE 和 CNP 是什么？** — `[⚠ Fix: §1.2]` **出口队列**启用 WRED/ECN，队列长度介于 `K_min` 与 `K_max` 间按概率（超过 `K_max` 则 100%）将携带 **`ECT(0)/ECT(1)`** 的 IP 包 ECN 字段标为 **`CE` (`11`)**（不标 `Not-ECT`）；接收端收到 CE 后按限速间隔回发高优先级 **CNP**（RoCEv2 BTH opcode `0x81`）；发送端降速。
20. **ECN 和 PFC 的核心区别？** — `[⚠ Fix: §1.1]` ① 层次：PFC 是 L2 逐跳，ECN 是 L3 端到端；② 位置：PFC 由 **Ingress PG** 触发、暂停对端 **Egress Queue**，ECN 由 **Egress Queue** 触发打标、端侧 NIC 响应；③ 动作：PFC 强硬停流（易致 HOL/死锁），ECN 温和提前降速。
21. **有了 PFC 为什么还需要 ECN？** — 只用 PFC 是事后急刹，易引发 HOL 阻塞、pause 逐级扩散与吞吐震荡；ECN 在队列填满前从源头降速，大幅减少 PFC 触发。
22. **DCQCN 完整工作链路？** — `[⚠ Fix: §1.2]` 交换机出口队列 WRED 概率打标 CE → 接收端 NIC 生成高优先级 CNP（限速回送）→ 发送端 NIC 收到 CNP 降速（并更新拥塞因子 α）→ 无 CNP 周期逐步提速恢复。
23. **DCQCN 发送端如何调速？** — `[⚠ Fix: §1.2]` 收到 CNP 按 $R_C \leftarrow R_C(1 - \alpha/2)$ 降速；无 CNP 时由字节计数器 `BC` 与定时器 `T` 驱动三阶段恢复：**Fast Recovery（快速恢复）→ Additive Increase（加性增）→ Hyper Increase（超增）**，同时定时衰减 $\alpha$。
24. **headroom 是什么？为什么必须预留？** — 为无损 Ingress PG 预留的专用/共享 headroom 空间，专门吸收从发出 XOFF 到上游真正停包这段反应延迟窗口内的**在途报文**，防止丢包。
25. **headroom 不足会怎样？如何估算？** — `[⚠ Fix: §1.1]` 不足则在途报文溢出丢弃（`PG drop > 0`），无损失效。单 PG headroom = `2 × 线缆单程传播时延 × 链路速率 + peer_response_time + 本地 MAC/PHY/gearbox/pipeline 时延 + MTU` 乘以 cell 对齐放大系数（**不是** `+ 端口数量`；端口数用于算 Shared Headroom Pool 总池大小）。
26. **什么是 PFC 死锁？** — 多个交换机/无损缓冲区形成环状等待依赖（A 等 B、B 等 C、C 等 A），相关无损流量永久卡死归零，即使发送端停发也无法自愈。
27. **PFC 死锁形成的必要条件？** — `[⚠ Fix: §1.1]` **真正充要条件是无损缓冲依赖图（CDG）出现环路**（例如路由震荡瞬时环路、DualToR 折返未改优先级等）。**单无损优先级即可死锁**，且**与是否和有损队列共享 buffer 无关**；PFCWD 是事后丢包破环而非事前防环。
28. **工程中如何避免/治理 PFC 死锁？** — `[⚠ Fix: §1.1]` ① 路由/拓扑无环设计（valley-free Clos、BGP 防瞬时环）；② 折返路径改写优先级打破同优先级环（如 SONiC DualToR PCBB）；③ 用 ECN/DCQCN 压低队列避免频繁触发 PFC；④ 开启 **PFC Watchdog（PFCWD）** 检测并自动丢包破环兜底。
29. **什么是 PFC 风暴（Pause 扩散）？如何抑制？** — `[⚠ Fix: §1.1]` 局部拥塞导致上游 Ingress PG 满并层层反压，形成大面积 pause 树。注：PFC 帧无跳数字段、不能“限制跳数”；治理靠 ECN 提前限速、合理配置水线/buffer、开启 PFCWD 隔离故障端口、控制无损域边界。
30. **如何理解“ECN 提前调速、PFC 兜底止丢”？** — 第一道防线 ECN（`K_min < K_max < XOFF`）温和压速，第二道防线 PFC 在突发冲高时强硬兜底止丢，第三道安全阀 PFCWD 在死锁/异常网卡风暴时丢包保全局。

### Part 3: 部署篇 · 怎么落地 (Q31–Q45)

31. **端到端部署需要哪些环节配合？** — 服务器 NIC（RoCEv2、DCQCN、PFC/ECN、DSCP 标记）、接入 ToR、汇聚/核心交换机全路径配置一致。
32. **DSCP / 802.1p 优先级映射为什么必须端到端一致？** — L3 Clos 跨跳路由会剥离/重写 VLAN 802.1p，因此 RoCEv2 普遍 trust DSCP；若某跳映射不一致，流量掉入有损队列即丢包。
33. **RoCE 流量应映射到哪个优先级？** — `[⚠ Fix: §1.2]` 全网统一映射到专用无损队列（如 Azure/SONiC 用 `DSCP 3/4 → Q3/Q4`，NVIDIA 常用 `DSCP 26 → Q3`）；**`DSCP 48`（Q6）留给 CNP 与控制面，切勿把 RoCE 数据混入 DSCP 48**。
34. **交换机侧需要开启哪些特性？** — Trust DSCP/802.1p 及 QoS 映射、无损优先级 PFC（`pfc_enable`）、Buffer Pool/Profile/PG（headroom & 阈值）、Egress Queue WRED/ECN 标记、调度器（DWRR/STRICT）与 **PFCWD**。
35. **网卡侧（NIC）需要配置什么？** — 固件/驱动开启 RoCEv2 + DCQCN、trust DSCP、为数据流打指定 DSCP & `ECT(0)`、CNP 高优先级 DSCP、开启 PFC 响应、设置合理 MTU 与队列。
36. **MTU 为什么要调大？Jumbo Frame 的意义？** — `[⚠ Fix: §1.2]` 减少分包与中断开销；但注意 **IB/RoCE 载荷 MTU 上限为 4096B**，将以太网 MTU 设为 4200+/9100B 是为容纳 `4096B + Eth/IP/UDP/BTH/ICRC`（及可选 VXLAN/IPinIP 隧道头）不分片，而非发 9000B RDMA 包。
37. **PFC 的 XOFF / XON 水线设置原则？** — `[⚠ Fix: §1.1]` 确保 `XOFF` 之**上**预留足额 headroom（覆盖链路速率 × 1 跳传播 RTT + 反应时延 + MTU + cell 放大），`XON` 留出滞回区间（`xon_offset`）防频繁开关震荡，且 `WRED K_max < 有效 XOFF`。
38. **Buffer 静态阈值 vs 动态阈值如何选？** — `[⚠ Fix: §1.1]` 静态阈值（固定字节上限）简单但易浪费；动态阈值（`alpha × free_pool`）随空闲池自适应伸缩、抗多端口并发突发。在 SONiC 中，**Ingress 无损 PG 常用动态阈值 + Shared Headroom Pool**，而 Egress 无损池常设为静态。
39. **为什么端到端 PFC 配置必须一致？** — 逐跳生效存在短板效应：中间任一跳未开 PFC 或映射错队列，拥塞即在该跳丢包。
40. **多厂商设备混合组网注意事项？** — 核对 DSCP/TC/PG/Queue 编号差异、ECN/WRED 阈值单位（字节 vs cell）与标记行为、关闭或固定 DCBX 防自动覆盖配置、先小规模打流验证互通。
41. **无损队列和有损队列能否共存？如何规划？** — `[⚠ Fix: §1.1]` 可共存：仅对无损优先级开 PFC 并配置 headroom 与 ECN-only WRED，有损队列走普通丢包/tail-drop，用 DSCP 严格隔离分类，并用 DWRR 权重保障各自带宽（注意共享 pool 本身不是死锁根因，但需防有损队列挤占公共池导致过早触发无损 XOFF）。
42. **部署后如何验证 PFC / ECN 生效？** — 核对配置、看交换机 PFC/ECN/PG drop 计数与网卡 CNP/重传计数、用 `perftest`（`ib_write_bw`/`ib_send_lat`）压测并人为构造多打一 incast 拥塞验证 ECN 优先触发、PFC 兜底零丢包。
43. **DCBX 的作用与生产注意事项？** — `[⚠ Fix: §1.1]` 基于 LLDP 自动协商 **L2 DCB 参数（PFC、ETS、App Priority）**（**不协商 DCQCN/ECN**）；生产环境多关闭 DCBX 采用静态确定性配置，避免跨厂商协商改写配置。
44. **headroom 交换机和网卡都要配吗？** — `[⚠ Fix: §1.2]` headroom（`xoff`/SHP）是交换机 MMU 配置；网卡侧重点保证 PFC RX 及时停发（满足 802.3 31B.3.7 响应时延）并避免主机/PCIe 瓶颈导致网卡持续误发 PFC TX 风暴。
45. **小规模测试 vs 大规模生产部署差异？** — 小规模验功能连通；大规模核心挑战在防 Pause 树扩散、防路由/折返死锁、统一全网模板（如 SONiC dynamic buffer model）、完善 PFCWD + 水位/丢包监控告警。

### Part 4: 排障篇 · 出了问题怎么查 (Q46–Q60)

46. **训练吞吐上不去，如何判断是否网络问题？** — 分层定界：看 GPU 利用率与 NCCL 日志（是否卡通信原语）→ 单独跑 `perftest`/`nccl-tests` 测线速 → 查交换机 drop/PFC/ECN 与网卡重传计数。
47. **无损排障四类核心指标？** — ① PFC（RX/TX 计数、pause 时长、PFCWD 状态）；② ECN/CNP（交换机 CE 标记、网卡 CNP 收发）；③ 队列/缓存（PG shared/headroom watermark、egress queue watermark）；④ 业务（PG/queue drop、NIC 重传、吞吐与尾时延）。
48. **PFC pause 计数很高说明什么？** — 说明长期拥塞或水线过低/ECN 未生效/存在下游反压或异常网卡风暴；需结合 `PFC_RX` vs `PFC_TX`、队列水位和实际吞吐综合判断。
49. **ECN/CE 与 CNP 计数如何解读？** — 轻拥塞有少量 CE & CNP 属正常；CE 很高仍持续拥塞说明调速不足或真带宽瓶颈；有 CE 但无 CNP/不降速则排查网卡 DCQCN 配置或 CNP 高优先级通道丢包。
50. **PFC 风暴排查思路？** — `[⚠ Fix: §1.1]` 沿 `PFC_RX` 向下游溯源找源头交换机（高 `PFC_TX`、低/零 `PFC_RX`）或异常主机网卡 → 查源头队列拥塞原因（水线/ECN/incast/故障 NIC）→ 用 PFCWD 隔离、调优 ECN 治本。
51. **PFC 死锁典型现象与定位？** — `[⚠ Fix: §1.3]` 吞吐归零、相关端口 `PFC_RX`/`PFC_TX` 持续暴涨、**Ingress PG 水位恒定不动**、**Egress Queue 发包增量为 0**、触发 PFCWD storm 告警；画出端口 pause 依赖环路，先靠 PFCWD 破环，再修路由环或开启 PCBB 治本。
52. **如何查看队列长度/缓存占用并找拥塞点？** — 查 PG shared/headroom watermark 与 egress queue watermark，定位持续触顶的瓶颈端口，再结合链路利用率区分真带宽瓶颈 vs 微突发/ECMP 哈希不均。
53. **如何逐跳定位丢包点？** — 沿路径逐跳查无损 PG drop、queue drop 及接口 CRC/FCS 错误，首个计数增长的设备即丢包点，随后核对映射、headroom、ECN、`pfc_enable` 与 MTU。
54. **RoCE 出现重传，如何区分网络丢包 vs 主机侧原因？** — 交换机 drop 计数 + 网卡 `ethtool -S` / RDMA counters + 主机 CPU/内存/PCIe 监控三方对照：交换机零丢包而主机重传多半在端侧/NIC/PCIe 或链路物理误码。
55. **常用无损压测工具？** — `perftest`（`ib_write_bw`/`ib_read_bw`/`ib_send_lat`）、`nccl-tests`（`all_reduce_perf` 等），配合交换机/网卡 counters 交叉验证。
56. **时延抖动大如何区分是否网络拥塞？** — 看时延长尾是否与队列水位冲高、ECN/PFC 触发同步；若网络指标平稳则排查 GPU/CPU 调度或主机侧抖动。
57. **交换机日志重点关键字？** — `PFC_WD` / deadlock detect & restore、queue/PG drop、ECN threshold、link flap / FEC / CRC error、buffer exhausted、QoS/PFC 配置变更，按时间戳与业务异常对齐。
58. **网卡侧排障 counters？** — RDMA 收发包/字节、重传/out-of-sequence/RNR NACK、ECN/CE 接收、CNP 收发、PFC pause 收发、物理层 CRC/symbol error（`ethtool -S`、`rdma statistic`、厂商工具如 `mlnx_qos`）。
59. **吞吐“时快时慢”排查顺序？** — `[⚠ Fix: §1.3]` 查是否周期性噪声邻居 → 队列/PFC/ECN 是否同步波动 → ECMP 哈希极化 / incast → 物理链路 FEC/CRC/flap 或路由振荡 → DCQCN 参数震荡 → 主机/PCIe 降速。
60. **完整无损故障定位流程？** — 定现象与影响面 → 分层定界（应用/主机 vs 网络）→ 查四类核心指标（PFC/ECN/Buffer/Drop）→ 沿 `PFC_RX` 或丢包逐跳溯源并核对全链路一致性 → 定位根因 → 修复后用 `perftest`/`nccl-tests` 验证零重传 → 补齐监控与 PFCWD 告警。
