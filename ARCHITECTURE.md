# Architecture overview

AVRORA is under active development. This describes the intended architecture, not certified capabilities.

ATLAS coordinates specialist agents, model allocation and task execution. Hermes and Hindsight are upstream technologies used for agent execution and persistent memory.

```mermaid
flowchart TD
 U[Owner and Cosmic Glass] --> A[ATLAS]
 A --> S[Security and authorization]
 S --> M[Model pool]
 S --> K[Controlled skills]
 A --> H[Persistent memory]
 M --> L[Local GPU and CPU]
 M --> R[Remote inference]
```

## Universal compute

Targets include NVIDIA CUDA, AMD ROCm/HIP, Intel SYCL/oneAPI, Vulkan, CPU and remote inference. Actual concurrency depends on measured CPU, RAM, per-device VRAM and authorized provider quotas. Hardware compatibility requires separate validation.

AI SHORTS combines speech recognition, visual analysis, text preparation, speech synthesis and rendering. AI CINEMA explores long-form production.

Internal endpoints, credentials and private implementation details are excluded.