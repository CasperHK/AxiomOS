# Axiom OS — Partitioned Microhypervisor Architecture

> **Core Thesis:** Don't rebuild the entire OS or driver stack from scratch on a microkernel. Use a **microkernel / microhypervisor as the isolation foundation**, and run **Linux (with `bootc` / OCI immutable images, Flatpak, and containers)** as the controlled driver and application ecosystem. As upper-layer workloads gradually decouple from Linux syscalls (e.g., via WebAssembly, sandboxes, or native services), migrate them incrementally into isolated native partitions.

---

## 1. Project Overview

This architecture defines a pragmatic, commercially viable evolution beyond pure immutable Linux: a **Mixed-Criticality Partitioned Architecture** using a **minimal C + Rust hybrid** implementation strategy.

- **Retained from immutable Linux (`bootc`):** OCI-based OS builds, atomic upgrades, fast rollbacks, sandboxed GUI apps (Flatpak), and isolated dev/container workloads (Podman / Distrobox / Docker).
- **Added from microkernel design:** Hardware-enforced partition isolation at Layer 0 so critical control, safety, and cryptographic functions are strictly separated from high-risk networking, UI, and AI workloads.
- **Explicit non-goal:** Rewriting every hardware driver or recreating a consumer HarmonyOS NEXT-style app ecosystem from zero on day one.

---

## 2. Why Not "Pure Microkernel Everything"?

| Approach | Driver & Ecosystem Reality | Engineering / Commercial Risk | Verdict |
| :--- | :--- | :--- | :--- |
| **Pure Microkernel Desktop** (seL4 / Zircon / MINIX 3 from scratch) | Missing GPU, Wi-Fi, camera, power management, and mainstream app ecosystem | Extremely high (massive user-space & driver rewrite; MINIX 3 stagnant, Zircon hardware support narrow) | Not viable for general OS |
| **QNX** | Strong RTOS/automotive/industrial pedigree | Closed commercial licensing; cannot freely fork/modify as an open base | Licensing only |
| **HarmonyOS NEXT** | Proprietary Huawei stack & kernel | Closed source; OpenHarmony standard systems rely on Linux kernel rather than the proprietary microkernel | Cannot directly fork NEXT |
| **Partitioned Hypervisor + Linux** | Keeps Linux drivers, containers, and tooling | Medium (requires partition IPC design, hypervisor integration, and target-hardware validation) | **Most viable commercial path** |

---

## 3. Target Architecture (3-Layer Partitioning)

```text
+-------------------------------------------------------------------+
| Partition A: High-Criticality / Security Zone (Native / RTOS)     |
|  - Watchdog, HSM/KMS, key signing, sensor safety, data-diode logic |
|  - Primary implementation: Rust (no_std)                          |
+-------------------------------------------------------------------+
| Partition B: Ecosystem & Workload Zone (Immutable Linux VM)       |
|  - bootc / OCI base image (atomic upgrade & rollback)             |
|  - Flatpak desktop apps | Podman / Distrobox / Docker / AI        |
+-------------------------------------------------------------------+
| Partition C (Optional): Experimental / Share-Nothing Workers      |
|  - Isolated parsing, serialization, or batch compute workers      |
+-------------------------------------------------------------------+
                  |  Controlled IPC / Shared Memory / Virtio
                  v
+-------------------------------------------------------------------+
| Layer 0: Microkernel / Microhypervisor                            |
|  - seL4 (e.g., seL4 Microkit) / L4Re / Fiasco.OC / Type-1 VMM    |
|  - CPU scheduling, memory boundaries, interrupt routing           |
|  - Implementation: Minimal C boot/HAL + Rust control logic        |
+-------------------------------------------------------------------+
                  |
                  v
+-------------------------------------------------------------------+
| Hardware (x86_64 / ARM64, IOMMU/VT-d, NVMe, NIC, GPU)             |
+-------------------------------------------------------------------+

```

---

## 4. Language & FFI Boundary Strategy (C + Rust Hybrid)

Rather than mixing multiple experimental languages inside the same kernel binary, keep the Trusted Computing Base (TCB) small and auditable using a strict **C + Rust** split:

* **C (Minimal, hardware-adjacent & legacy glue):**
* Architecture boot stubs, early MMU/interrupt initialization, and inline assembly glue.
* Existing vendor HALs or formally verified C cores (where rewriting provides negative ROI).


* **Rust (`no_std` / Safe-by-default system logic):**
* IPC routing, capability/permission enforcement, VMM/partition managers, configuration parsing, and isolated user-space services.


* **Strict FFI Guardrails:**
* Keep FFI surfaces thin, centralized, and documented as explicit contracts (`#[repr(C)]`, clear ownership/lifetime rules).
* Never allow Rust panics to unwind across C frames (`panic = "abort"`).
* Unify C (CMake/Ninja) and Rust (Cargo) cross-compilation inside CI pipelines to prevent target drift.
* Experimental languages (e.g., Goose) are kept out of Layer 0 and only evaluated inside isolated, share-nothing worker partitions if ever needed.



---

## 5. Practical Trade-offs

* **Storage & memory overhead:** Active + rollback deployments, container/Flatpak runtimes, and VM boundaries consume more RAM/disk than a single monolithic install.
* **Desktop ergonomics:** Wayland/PipeWire, IME/fonts, GPU passthrough, and Flatpak portals require validation; sandboxed tools often need explicit permissions (e.g., Flatseal) or dev-container workflows.
* **Update cadence:** Base OS/kernel changes follow image rebuild + reboot cycles; user-space apps and containers update independently.
* **Security boundary honesty:** Isolation shrinks blast radius—it does not eliminate app-layer exploits, supply-chain risks, or misconfigured permissions.

---

## 6. Best-Fit Commercial Targets

1. **Industrial Edge & Infrastructure Gateways:** Telemetry/control loops isolated from network uplinks and analytics (e.g., power, weather/environmental stations, site safety/fire-risk monitors).
2. **Automotive & Robotics Domains:** Hard-isolated actuation/safety partitions alongside Linux IVI or vision compute.
3. **High-Security Enterprise / Finance Terminals:** Separating signing/secrets handling from browsing and productivity environments.

---

## 7. Suggested Repository Layout

```text
.
├── README.md
├── docs/
│   ├── architecture.md          # Partition map, trust boundaries, IPC contracts
│   ├── ffi-boundary.md          # C <-> Rust ABI rules, ownership, panic policy
│   ├── bootc-vs-microvisor.md   # Trade-off notes & failure modes
│   └── threat-model.md          # Blast-radius & recovery procedures
├── images/
│   └── Containerfile            # Immutable Linux guest image (bootc)
├── hypervisor/
│   ├── c-boot/                  # Minimal C boot stub / HAL glue
│   ├── rust-services/           # no_std Rust partition & IPC managers
│   └── partitions.example.yaml  # Memory, IRQ, and VM assignment specs
└── scripts/
    └── smoke-test.sh            # Boot, rollback, and isolation checks

```

---

## 8. Roadmap (MVP -> Incremental Decoupling)

1. **Baseline (`bootc` Linux):** Lock down reproducible OCI builds, atomic upgrades, rollback drills, and Flatpak/container conventions.
2. **Partition Prototype:** Bring up a microhypervisor in QEMU/KVM with one tiny native Rust service (minimal C boot glue) and one Linux guest VM.
3. **Hardware Gate:** Validate IOMMU/interrupt isolation, storage/network throughput, and recovery time after a simulated Linux guest panic.
4. **Packaging & Ops:** Automate image signing, SBOM/attestation, and fleet rollback telemetry.
5. **Incremental Migration (Long-term):** As target workloads decouple from Linux-specific syscalls, move them out of Partition B into native Partition A/C services one piece at a time.
