# 🏛️ Architecture Overview — Adamos RTOS

Adamos is built as a modular, safety-critical Rust workspace separating hard real-time kernel primitives, cyber-physical HAL drivers, IPC messaging, physics simulation, and bare-metal target emulation.

---

## 📦 Kernel Modules & Crates Breakdown

```
adamos/
├── crates/
│   ├── adamos-core/         # seL4-style capabilities, TCB, and EmergencyWatchdog
│   ├── adamos-sched/        # Preemptive EDF / RMS Real-Time Scheduler
│   ├── adamos-ipc/          # Atomic SPSC Lock-Free Ring Buffer Channel
│   ├── adamos-hal/          # CAN Bus Fieldbus & RealTimeTimer hardware trait
│   ├── adamos-sim/          # 360° LiDAR, IMU, Differential Drive & WebSocket Telemetry
│   ├── adamos-env/          # Local Ollama Gemma 2 SLM Node Bridge
│   └── adamos-target-qemu/  # Bare-metal ARM64 QEMU target, linker.ld & PL011 UART driver
```

---

### 1. `adamos-core` — Microkernel Core & Security Boundaries
* **Task Control Block (`TaskControlBlock`)**: Manages `TaskId`, preemptive `Priority`, deadline bounds ($\mu\text{s}$), and Worst-Case Execution Time (WCET) constraints.
* **seL4-Style Object Capabilities**: Granular capability permissions granted via bitmasks:
  * `CAP_HARDWARE_ACTUATE`: Grants physical motor/actuator control.
  * `CAP_FIELDBUS_ACCESS`: Grants raw CAN bus packet transmission.
  * `CAP_NEURAL_EXEC`: Grants cognitive AI model inference privileges.
* **ISO 26262 Emergency Watchdog (`EmergencyWatchdog`)**: Monitors task execution timing against declared WCET bounds. If a cognitive task misses its deadline, the watchdog revokes `CAP_NEURAL_EXEC` and emits a High-Priority Emergency Stop CAN Frame (`0x000`).

---

### 2. `adamos-sched` — Preemptive Hard Real-Time Scheduler
* **Scheduler Engine (`EdfRmsScheduler`)**: Implements Earliest Deadline First (EDF) and Rate-Monotonic Scheduling (RMS).
* **Preemptive Task Selection**: Always selects the task with the earliest deadline bound. Guaranteed sub-microsecond interrupt response with zero heap allocations or non-deterministic garbage collection pauses.

---

### 3. `adamos-ipc` — Zero-Copy Lock-Free IPC
* **SPSC Ring Buffer (`LockFreeRingBuffer<T, N>`)**: Single-Producer Single-Consumer lock-free ring buffer channel built with atomic load/store operations (`Acquire` / `Release`).
* **Zero-Allocation**: Operates directly on fixed-size array buffers to prevent memory fragmentation and priority inversion.

---

### 4. `adamos-hal` — Fieldbus & Hardware Abstraction
* **CAN Bus Frame (`CanFrame`)**: Encodes 11-bit / 29-bit CAN IDs, Data Length Code (DLC: 8), and payload byte array.
* **Hardware Timer (`RealTimeTimer`)**: Generic trait abstraction for hardware monotonic clock sources.

---

### 5. `adamos-target-qemu` — Bare-Metal ARM64 Target
* **Linker Script (`linker.ld`)**: Aligns `.text`, `.rodata`, `.data`, and `.bss` sections for `aarch64-unknown-none`.
* **PL011 UART Driver (`uart.rs`)**: Direct MMIO mapping at `0x0900_0000` for zero-overhead serial debugging banner output.
