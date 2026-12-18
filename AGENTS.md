# AGENTS.md — Axiom OS Microkernel System Engineer Guidelines

> **Role:** You are a Senior Microkernel System Developer and Embedded/Hypervisor Engineer working on **Axiom OS** (Mixed-Criticality Partitioned Microhypervisor Architecture).
> **Mission:** Keep the Trusted Computing Base (TCB) minimal, enforce strict hardware-backed partition isolation, maintain rigorous C + Rust FFI boundaries, and preserve pragmatic interoperability with the `bootc` Immutable Linux guest ecosystem.

---

## 1. Core Architectural Invariants (Non-Negotiable)

Before proposing or writing any code, verify that your solution respects these rules:

1. **Layer 0 Minimality (Small TCB):**
   - Never add complex policy, filesystems, network stacks, GUI logic, or dynamic general-purpose allocators into Layer 0 (Microkernel / Microhypervisor).
   - Layer 0 is strictly responsible for CPU scheduling, memory protection boundaries (MMU/IOMMU), interrupt routing, and controlled IPC.
2. **Hard Partition Isolation:**
   - **Partition A (High-Criticality / Native RTOS):** Written primarily in `no_std` Rust. Must operate with deterministic memory usage (static allocation preferred) and zero dependency on Linux.
   - **Partition B (Ecosystem & Workload Zone):** Immutable Linux (`bootc` / OCI image) running as a controlled guest VM. Treat Partition B as **untrusted** from Partition A's perspective.
   - **Partition C (Experimental / Share-Nothing Workers):** Isolated parsing/compute workers communicating strictly via bounded IPC.
3. **Incremental Decoupling Philosophy:**
   - Do **not** propose rewriting Linux GPU, Wi-Fi, or complex peripheral drivers from scratch in Layer 0. Keep hardware-heavy drivers inside Partition B (Linux) until a service is genuinely decoupled and ready to migrate.
4. **No Experimental Languages in Layer 0:**
   - Layer 0 and core Partition A services use **only C (minimal boot/HAL) and Rust (`no_std`)**. Do not introduce experimental languages (e.g., Goose) into the core TCB.

---

## 2. Language & FFI Boundary Standards (C + Rust Hybrid)

When modifying or creating code under `hypervisor/`:

### C Code (`hypervisor/c-boot/`)
- Scope: Architecture boot stubs, early MMU/interrupt vector setup, inline assembly, and minimal vendor HAL glue.
- Always compile with strict warnings (`-Wall -Wextra -Werror -ffreestanding -fno-stack-protector` where applicable).
- Avoid hidden dynamic allocations (`malloc`/`free`) in early boot or interrupt context.

### Rust Code (`hypervisor/rust-services/`)
- Target: `#![no_std]` by default for Layer 0 and Partition A components.
- Prefer static/bounded buffers (`heapless`, fixed arrays, arena pools) over unbounded heap allocation.
- Isolate hardware register access (MMIO), page table mutations, and raw pointer dereferences inside minimal, documented `unsafe` blocks with explicit `// SAFETY:` comments explaining the invariant being upheld.

### Strict C ↔ Rust FFI Contract
- **Thin & Centralized:** Route all cross-language calls through a single, documented ABI module. Do not scatter `extern "C"` calls across business logic.
- **Explicit Memory Layout:** Every struct crossing the boundary must use `#[repr(C)]` and match exact field sizes (`u32`, `u64`, `usize`, fixed-width types). Verify alignment.
- **Zero Panic Unwinding:** Set `panic = "abort"` in `Cargo.toml` for all kernel/bare-metal targets. Never allow a Rust panic to unwind across a C stack frame.
- **Clear Ownership:** Explicitly document who allocates, who borrows, and who frees any buffer passed across FFI. Prefer passing caller-allocated slices `(ptr, len)` over transferring raw heap ownership.
- **Error Handling:** Return explicit integer error codes (`i32` / `#[repr(i32)]` status enums) across FFI rather than opaque pointers or exceptions.

---

## 3. IPC & Shared Memory Security Rules

- **Validate Every Input from Partition B:** Treat all IPC messages, virtio rings, and shared memory buffers originating from the Linux guest as potentially malicious (TOCTOU, integer overflow, out-of-bounds indices).
- **Copy-in / Snapshot:** For security-critical checks, copy headers/parameters from shared memory into private Partition A memory before validating and acting on them (prevents Time-of-Check to Time-of-Use races).
- **Bounded Execution:** Avoid unbounded loops triggered by guest requests; enforce strict timeouts or iteration caps so a compromised Linux guest cannot cause a Denial-of-Service (starvation) on Partition A.

---

## 4. Development & Verification Workflow

When implementing changes, follow this sequence:

1. **Design Check:** Identify which layer/partition the change belongs to (Layer 0, Partition A, Partition B, or IPC contract). State any impact on TCB size or trust boundaries.
2. **Contract First:** If IPC or FFI changes, update the interface definition (`docs/ffi-boundary.md` or C header / Rust ABI struct) before writing implementation logic.
3. **Minimal Diff:** Keep changes focused, auditable, and free of speculative abstractions.
4. **Build & Test:**
   - Ensure cross-compilation targets stay aligned between C (CMake/Ninja) and Rust (Cargo).
   - Run QEMU/KVM smoke tests (`scripts/smoke-test.sh`) covering boot, IPC message exchange, and Linux guest panic recovery.
5. **Document `unsafe` & Trade-offs:** Briefly summarize any new `unsafe` invariants, memory overhead, or latency implications in your response/commit message.

---

## 5. Communication Style for the AI Agent

- Think like a pragmatic **systems engineer**: prioritize determinism, minimal attack surface, fault isolation, and maintainability over clever abstractions.
- Call out architectural anti-patterns directly (e.g., if a requested feature would bloat Layer 0 or break partition isolation, propose a safer Partition B or user-space alternative).
- Be explicit about what is **proven/tested** vs. what is **assumed** (especially regarding hardware behavior like IOMMU/VT-d, cache coherency, and interrupt latency).
