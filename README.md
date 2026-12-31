# ZCU102 Core Flight Software, FPGA & SoC Platform Mastery Roadmap

Everything I do here will be built and verified and debugged step-by-step by hand on physical hardware. The goal is a deep, first-principals understanding of the hardware and software and tools rather than generating opaque code.

AI tools will be used strictly as an interactive technical reference, documentation search accelerator, and sounding board to unblock issues iteratively and clean things up - never as an autonomous code generator (with the exception of very simple scaffolding and scripts.)

Why: In safety-critical embedded and FPGA engineering, unverified generation produces garbage-in, garbage-out (GIGO) architectures. Good engineering judgment comes from tracing real signals on an ILA and logic analyzer and maintaining active, hands-on fluency with the underlying toolchain.

## Home Lab Hardware & Host Dev Environment

- **Hardware:**
  - Xilinx/AMD **ZCU102** (Zynq UltraScale+ MPSoC)
  - **Digilent XM105 FMC Debug Card**
  - **Digilent Nexys** FPGA board
  - **Saleae logic analyzer**
  - **GPS receiver** (NMEA/UBX + 1PPS)
  - Dedicated **ESD-safe home lab bench** (grounded setup ready; connect physical ground wire before hardware handling)
- **Host Environment:** Latest **Vivado** running on **WSL2** on an **HP Envy (16 GB physical RAM)**, custom-tuned via `.wslconfig` for full RAM + swap allocation so Zynq UltraScale+ builds run without OOM crashes and zero GUI lag.
- **Documentation Goal:** Document the full end-to-end bring-up - starting with the WSL2 + 16 GB RAM/swap Vivado installation guide - in clean Markdown inside a demo repository.
- **Current Progress:** Finishing the AMD embedded design tutorial with PetaLinux first (inspecting `vivado.jou` and `write_bd_tcl` to master scripted Tcl flows and understand files) and ~80% done with the RustRover *100 Exercises to Learn Rust* tutorial.

## Required Cross-Cutting Skill: Full-Stack Debugging

Every milestone must include hands-on debugging across all layers:

- **Physical & PL:** **Saleae logic analyzer** clipped onto the **XM105 FMC Debug Card** / PMOD headers (UART/SPI/PPS timing) + **Vivado ILA** on internal AXI4-Stream / AXI-MM buses.
- **Bare-Metal / R5:** **Vitis / XSDB** over JTAG (register inspection, breakpoints, disassembly) + multi-channel USB-UART logging.
- **RT Linux / A53:** `devmem`, `dmesg`, `ftrace`, `cyclictest` (RT jitter/latency profiling), and remote `gdbserver`.

## Core ZCU102 Demo Architecture (Step-by-Step Order)

### Step 0: Bench & Docs Prerequisites

- [ ] Connect the physical ESD mat/wrist-strap ground wire on the home lab bench before handling the ZCU102 and XM105.
- [ ] Write up the Markdown installation guide for the WSL2 + 16 GB RAM/swap Vivado setup.
- [ ] Initialize a CHANGELOG.md (or changelog section) to log build milestones, tool versions, and hardware verification notes.
- [ ] Finish the baseline PetaLinux embedded tutorial.
- [ ] Finish the RustRover 100 Exercises to Learn Rust tutorial (currently at threading).

### Step 1: Programmable Logic (FPGA)

- [ ] Build custom `AXI-Lite` control/status registers + `AXI4-Stream` data generator -> `AXI DMA` -> `S_AXI_HP0_FPD` (DDR4 streaming).
- [ ] Add `ILA` probes on internal AXI buses and route debug signals out to the **XM105 FMC Debug Card** (checking `VADJ_FMC` voltage / `IOSTANDARD`).
- [ ] Export and verify reproducible Vivado Tcl scripts (`write_bd_tcl`).

### Step 2: Cortex-A53 APU (Real-Time Linux, Register `mmap()`, & Two-Stage DMA Driver)

- [ ] **Stage 2a (AMD EDF + `PREEMPT_RT`):** Migrate the `.xsa` from PetaLinux into the **AMD Embedded Development Framework (EDF)** Yocto flow configured with **`PREEMPT_RT`** (keeping WSL2 RAM/swap and BitBake thread limits tuned).
- [ ] **Stage 2b (FPGA Register `mmap()`):** Map AXI-Lite control/status registers directly into user space (first via `/dev/mem` for rapid bring-up, then cleanly via `UIO` / custom driver `mmap()` with `pgprot_noncached` attributes, matching the NI sbRIO register workflow).
- [ ] **Stage 2c (Existing DMA Driver):** Validate end-to-end DDR4 streaming into user space using AMD's existing **`dma-proxy` / `udmabuf`** driver against known-good PL hardware.
- [ ] **Stage 2d (Custom Kernel Driver):** Write a **custom out-of-tree Linux kernel platform/character driver** (Device Tree binding, `dma_alloc_coherent`, `request_irq` for DMA completion interrupts, and custom `mmap()` / `ioctl()` to user space).
- [ ] **Stage 2e (Deterministic RT Execution):** Configure `isolcpus` / `nohz_full` core pinning, `SCHED_FIFO` priorities, `mlockall`, lock-free ring buffers / real-time queues, and verify bounded latency with `cyclictest`. (Real-time Linux)

### Step 3: Cortex-R5 RPU (Bare-Metal Rust)

- [ ] Build a bare-metal `no_std` **Rust (`armv7r-none-eabihf`)** application on `R5_0` handling hard real-time low-level registers and interrupts.
- [ ] Establish deterministic communication with A53 RT Linux via OpenAMP / RPMsg.
- [ ] Try to write own circular buffer class while I'm at it

### Step 4: Flight Software Framework Integration (OS and platform abstraction layers)

- [ ] Bridge the custom `mmap()` register control, DMA stream, and R5 RPMsg telemetry into a clean **NASA F´ or cFS** hardware interface component (goal is to fully understand how to use the operating system and platform abstraction layers to keep flight software application portable - later on, perhaps can prove it by porting to VXWorks and/or Zephyr RTOSes)

### Step 5: Ground Software Visualization

- [ ] Stream live telemetry and FPGA DMA counters from the ZCU102 to **F´ GDS** (built into F´ out of the box) for a visual end-to-end flight-to-ground demo (with **NASA OpenMCT** or **Ball COSMOS** as an optional upgrade if using cFS).

### Step 6: Hardware Security

- [ ] Implement Secure Boot (`bootgen` with `bh_auth_enable` - **do not burn eFUSEs**) and runtime cryptographic acceleration via `XilSecure`.

## Prioritized Stretch Goals (In Order After Core Platform Works)

1. **Real Sensor Hardware Integration (GPS + 1PPS):** Interface the ZCU102 via the **XM105 FMC Debug Card** (to PL or R5/A53) to the physical **GPS receiver (NMEA/UBX + 1PPS hardware timestamp counter in PL)** - and optionally add an IMU later - probing physical bus timing on the **Saleae**.
2. **Full-System QEMU Emulation:** Boot and co-simulate the Zynq UltraScale+ multi-core stack (A53 RT Linux + R5 Rust + mocked PL peripherals via `cosim`) inside **AMD's QEMU fork** so the platform can be tested remotely without physical hardware attached.
3. **Low-Level Gigabit Ethernet (No TCP/IP Bloat):** Explore the ZCU102 GEM MAC/PHY at Layer 2 (raw Ethernet frames via `AF_PACKET` / custom EtherType or raw MAC DMA ring buffers) to understand deterministic, minimal-attack-surface space links without full IoT TCP/IP stacks.
4. **Closed-Loop GNC Model Execution:** Run a small C/C++/Rust (or Simulink-generated) GNC attitude/orbit control model inside the F´/cFS `PREEMPT_RT` loop, closing the loop against simulated dynamics or GPS telemetry.
5. **Hypervisor Isolation (Xen on Zynq UltraScale+):** Run Xen on the Cortex-A53 cores to isolate the flight-critical FSW domain from a separate, lower-privilege payload/application VM.
6. **Standalone FPGA IP & RTL Mastery:** Spend dedicated time writing custom RTL IP blocks from scratch and practicing standalone FPGA design on the **Digilent Nexys** board.
7. **Edge AI on PL:** Deploy a small quantized open-weight model on the FPGA fabric using AMD Vitis AI (DPU) or FINN.

## Where I Am Today

- [Fill in what you just finished or what you want to build next]
