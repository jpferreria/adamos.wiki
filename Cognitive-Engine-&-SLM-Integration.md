# 🧠 Cognitive Engine & SLM Integration — Adamos RTOS

Adamos bridges edge AI decision-making with hard real-time physical control by streaming multimodal sensor data directly into local Small Language Models (SLMs) running under strict safety watchdog boundaries.

---

## 🦙 Local Ollama SLM Decision Engine (`adamos-env`)

Adamos integrates locally with **Ollama** running **Gemma 2 (`gemma:2b`)** over HTTP (`http://localhost:11434`).

### 🔄 Perception-Actuation Loop Sequence
1. **Sensor Ingestion**: The 32-beam 360° LiDAR generator samples obstacle distances and boundary vectors.
2. **Prompt Formatting**: Constructs structured perception prompts containing current pose $(x, y, \theta)$, distance to nearest obstacles, and goal coordinates.
3. **Structured JSON Parsing**: Parses Gemma's response into steering trajectory vectors $(\text{speed}, \text{steer\_angle}, \text{confidence})$.
4. **Safety Interlock**: Before passing actuation vectors to motors, `EmergencyWatchdog` verifies inference time $\le 10,000\mu\text{s}$.

---

## 🌀 2D Artificial Potential Vector Field Engine

To prevent limit cycles and circular spinning loops near walls or sharp corners, Adamos implements a **2D Net Repulsive Vector Field Engine**:

$$\mathbf{F}_{\text{net}} = \sum_{i=1}^{N} \mathbf{F}_{\text{rep, } i} + \sum_{j=1}^{4} \mathbf{F}_{\text{wall, } j}$$

* **Repulsive Force Vector**: Points directly away from obstacles with magnitude inversely proportional to distance:
  $$\mathbf{F}_{\text{rep}} = \frac{k}{(d - r_{\text{robot}})^2} \hat{\mathbf{r}}$$
* **Corner Escape Guarantee**: Net vector $\mathbf{F}_{\text{net}} = (F_x, F_y)$ points diagonally away from intersecting corner walls into open space.
* **Quantitative Reverse Backup Rule**: When stuck in a corner, the robot reverses straight backwards by at least twice its radius ($2 \times r_{\text{robot}} = 40\text{px}$) before re-evaluating forward path safety.

---

## 🛡️ ISO 26262 Emergency Watchdog Interlock

```
[ Cognitive Task (gemma:2b) ] ──( 50ms SLM Delay )──> [ EmergencyWatchdog ]
                                                               │
                                         ┌─────────────────────┴─────────────────────┐
                                         ▼                                           ▼
                            Revoke CAP_NEURAL_EXEC                       Emit CAN Frame 0x000
                            (Task Suspended)                            (Emergency Hard Halt)
```

If an experimental AI perception loop stutters or hangs, the `EmergencyWatchdog` revokes `CAP_NEURAL_EXEC` instantly, preventing unverified trajectory execution while low-level motor actuation safely halts.
