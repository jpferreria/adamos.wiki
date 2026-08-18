# 🧠 Welcome to the Adamos RTOS Wiki

**Adamos** (derived from *Adaptive Autonomous Operating System*) is a safety-critical, hard real-time operating system (RTOS) microkernel and cognitive runtime environment engineered specifically for **autonomous thinking machines**, **embodied AI robotics**, **cyber-physical systems**, and **edge neuromorphic hardware**.

---

## 🏛️ System Architecture Overview

```mermaid
graph TD
    subgraph CognitiveLayer ["Cognitive & Perception Layer (Thinking Engine)"]
        LLM_REASON["Local Ollama SLM / LLM Decision Engine (Gemma 2 / gemma:2b)"]
        PERCEPTION["32-Beam 360° LiDAR Raycast & Sensor Ingestion"]
        NEURAL_MEM["2D Artificial Potential Vector Field & BFS Path Planner"]
    end

    subgraph RTOSEngine ["Hard Real-Time Microkernel Core (Deterministic Engine)"]
        SCHEDULER["Earliest Deadline First (EDF) Preemptive Scheduler"]
        ZERO_COPY_IPC["Zero-Copy Lock-Free Ring Buffer IPC"]
        SAFETY_CAP["seL4-Style Object Capability Boundary & AEB Watchdog Interlock"]
        WEBSOCKET["Live Telemetry WebSocket Stream (ws://127.0.0.1:9002)"]
    end

    subgraph VisualizerSuite ["Interactive Dual Web Visualizer Suite"]
        ARENA_VIS["🛡️ Arena Visualizer (visualizer/index.html)"]
        MAZE_VIS["🕹️ Pac-Man Maze Solver (visualizer/maze.html)"]
        LLM_DRAWER["🤖 LLM Cognitive Log Slide-Over Drawer"]
    end

    CognitiveLayer <-->|Bounded IPC Queue| RTOSEngine
    RTOSEngine <-->|Live WebSocket Broadcast| VisualizerSuite
```

---

## ⚡ Quick Navigation

| Topic | Description |
| :--- | :--- |
| **[🏛️ Architecture Overview](Architecture-Overview)** | Deep-dive into microkernel crates (`adamos-core`, `adamos-sched`, `adamos-ipc`, `adamos-hal`, `adamos-target-qemu`). |
| **[🧠 Cognitive Engine & SLM Integration](Cognitive-Engine-&-SLM-Integration)** | Details on local Ollama Gemma 2 integration, 2D Artificial Potential Fields, LiDAR raycasting, and safety watchdogs. |
| **[🕹️ Interactive Visualizers Guide](Interactive-Visualizers-Guide)** | Walkthrough of the **Arena Visualizer**, **Pac-Man Maze Solver**, and **LLM Cognitive Log Drawer**. |
| **[🏆 Milestones & Verification Matrix](Milestones-&-Verification)** | Complete breakdown of completed Milestones 1 through 11 and workspace unit test suite results. |

---

## 🚀 Getting Started

```bash
# 1. Clone the Main Repository
git clone https://github.com/jpferreria/adamos.git
cd adamos

# 2. Run Workspace Unit Tests (20/20 Passed)
cargo test --workspace

# 3. Launch Full Stack (Ollama Gemma + Rust Kernel Simulator + HTML Visualizers)
./scripts/start_adamos_stack.sh

# 4. Stop Full Stack
./scripts/stop_adamos_stack.sh
```
