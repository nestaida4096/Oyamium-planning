# Memory Optimization Strategy

## Priority

RAM usage is the primary optimization objective. CPU, GPU, startup time, responsiveness, compatibility, security, and stability remain guardrails.

## Investigation areas

### 1. Measurement and attribution

First identify which process and subsystem owns the memory. Separate private allocations, shared mappings, caches, memory-mapped files, and GPU allocations. Avoid optimizing based on a single aggregate number without attribution.

### 2. Allocator and object lifetime

Investigate allocation hot spots, fragmentation, retained objects, and delayed reclamation. Any allocator change must be justified by profiles and tested under realistic workloads.

### 3. Cache policy

Measure the memory contribution and hit rate of relevant caches, including Blink, V8, Skia, image, and network caches. Evaluate budgets and eviction policies against reload cost and responsiveness. Do not simply disable caches.

### 4. Background tabs

Measure timers, script activity, rendering resources, and memory retained by inactive tabs. Consider lifecycle policies that preserve user-visible state and correct restoration. Test audio, video, WebRTC, notifications, downloads, and active web applications.

### 5. Process lifecycle

Measure Browser, Renderer, GPU, Network Service, and utility process overhead. Evaluate safe opportunities for lifecycle improvements and reuse. Preserve Site Isolation and other security boundaries; do not merge unrelated sites into shared renderers as a blanket memory shortcut.

### 6. Data movement

Find avoidable copies in IPC, image decoding, and resource pipelines. Validate ownership, lifetime, synchronization, and security implications before changing buffer sharing.

### 7. GPU resources

Track GPU-process memory and resource lifetime separately from system RAM. Any GPU optimization must preserve rendering correctness and handle device loss and driver variation.

## Required workflow for every optimization

1. Capture a reproducible baseline.
2. Identify the specific allocation or retention source.
3. Form a measurable hypothesis.
4. Implement a narrowly scoped patch on a task branch.
5. Run relevant unit, browser, compatibility, and stability tests.
6. Repeat the same benchmark scenarios.
7. Record RAM impact and guardrail metrics.
8. Keep, revise, or revert based on evidence.

## Acceptance criteria

A change is accepted only when:

- the measured improvement is repeatable;
- no security boundary is weakened;
- browser behavior and compatibility remain acceptable;
- memory is not merely shifted into an unmeasured process or metric;
- CPU, responsiveness, and stability regressions are within documented limits;
- results and limitations are recorded in the benchmark report.

No optimization result is claimed until measurements exist.
