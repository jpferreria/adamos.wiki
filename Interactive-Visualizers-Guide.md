# 🕹️ Interactive Visualizers Guide — Adamos RTOS

Adamos features a dual web visualizer suite communicating with the Rust kernel simulator over WebSocket (`ws://127.0.0.1:9002`).

---

## 🛡️ 1. Arena Visualizer (`visualizer/index.html`)

The **Arena Visualizer** demonstrates autonomous obstacle avoidance in an open arena bounded by 4 solid walls.

### Key Features:
* **2D Vector Potential Avoidance**: Smooth 60 FPS motion powered by net repulsive vector steering.
* **Interactive Drag & Drop**: Click and drag obstacles dynamically across the canvas; the robot computes real-time avoidance vectors.
* **Fault Injection Simulation**: Click `⚠️ Inject AI 50ms Fault` to trigger a simulated SLM deadline miss. Observe the `EmergencyWatchdog` revoke `CAP_NEURAL_EXEC` and engage Emergency Hard Halt (`🔴 AEB Engaged`).
* **Quantitative Back-Out**: Automatically reverses straight backwards by $\ge 40\text{px}$ ($2 \times r_{\text{robot}}$) when cornered.

---

## 🕹️ 2. Pac-Man Grid Maze Visualizer (`visualizer/maze.html`)

The **Pac-Man Maze Visualizer** presents a dark blue neon maze grid ($11 \times 17$) with spacious $48\text{px}$ corridors.

### Key Features:
* **Deterministic BFS Shortest-Path Solver (`solveBFS()`)**: Calculates step-by-step corridor paths from spawn cell `(1, 1)` to Exit Goal `(9, 15)`.
* **Pellet Collection**: Collects yellow pellets while streaming live CAN bus packets (`0x210`).
* **Victory Flag Goal (🏁)**: Triggers a glowing victory overlay upon escaping the exit.
* **Teleop D-Pad**: Switch to manual D-Pad control mode anytime using the toolbar toggle.

---

## 🤖 3. LLM Cognitive Log Console View (Slide-Over Drawer)

Available in both visualizer screens via the **`🤖 LLM Cognitive Logs`** toolbar button or by clicking the LLM Model Name card.

### Features:
* **Real-time Cognitive Stream**: Displays vector evaluations, perception prompts, and interlock events from Gemma 2.
* **Structured Metadata**: Includes microsecond monotonic timestamps ($\mu\text{s}$) and category badges (`[OBSTACLE COGNITION]`, `[NOMINAL CRUISE]`).
* **Controls**: Clear log history (`🧹 Clear Stream`), close drawer (`✕` or `Esc` key).
