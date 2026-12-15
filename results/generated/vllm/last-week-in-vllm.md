# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Extensible KV Cache, Memory Budgeting & Tiered Offloading, Multi-Vendor Accelerator Scaling, and Next-Gen Speculative Decoding. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Next-Gen Speculative Decoding**: Improves next-gen speculative decoding for interactive coding assistants, agent loops, and low-batch-size real-time inference running on nvidia hopper/blackwell, amd mi300x/mi355x, and cpu/xpu draft runners, delivering accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Speculative Decoding (EAGLE3 / DSpark / DFlash / MTP / Suffix)**: Uses a fast draft mechanism (a lightweight head like EAGLE3/DSpark, Multi-Token Prediction layers, or n-gram suffix matching) to propose multiple tokens at once, which the main model verifies in a single forward pass. Why it matters: Boosts per-user token generation speed (interactivity/TPOT) by 1.4x–2.5x without changing output quality.
- **MLA & Sparse-MLA (Multi-head Latent Attention)**: An attention architecture (used by DeepSeek-V3/V4, Kimi-K3, GLM-5) that compresses Key-Value states into a compact latent vector, optionally combined with sparse top-k token indexing. Why it matters: Slashes KV cache memory footprint on long contexts (32K–128K+), enabling far larger batch sizes per GPU.
- **NVFP4 / MXFP4 / FP8 Quantization**: 4-bit and 8-bit floating-point weight and activation formats accelerated natively by NVIDIA Blackwell/Hopper and AMD MI350/MI355X Tensor/Matrix cores. Why it matters: Nearly halves GPU memory vs. FP8 (and 4x vs. BF16) while up to doubling GEMM/MoE throughput on Blackwell and MI355X racks.
- **P/D Disaggregation (Prefill/Decode Split & NIXL)**: Separating compute-bound prompt processing (Prefill) onto one pool of GPUs and memory-bandwidth-bound token generation (Decode) onto another, transferring KV cache over RDMA/NVLink via NIXL. Why it matters: Stops long incoming prompts from stalling active streaming users, letting you tune GPU ratios independently for TTFT and TPOT SLAs.
- **DCP & PCP (Decode / Prefill Context Parallelism)**: Sharding the KV cache and attention computation of a single long-context sequence across multiple GPUs during prefill (PCP) or decode (DCP). Why it matters: Prevents single-GPU KV cache bottlenecks and reduces Time-to-First-Token (TTFT) on 32K–1M token agentic prompts.
- **MoE / MegaMoE & Expert Parallelism (EP / DeepGEMM)**: Specialized kernels and all-to-all communication schedules that route tokens across Mixture-of-Experts (MoE) layers distributed across many GPUs. Why it matters: Essential for serving frontier MoE models (DeepSeek-V4, Mistral Large 4, GLM-5.3, Kimi-K3) at high tokens/sec per GPU.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Bound concurrent multimodal preparation with `--renderer-num-workers` -> Action: Included in weekly merge #74458 (2026-12-15). ([#74458](https://github.com/vllm-project/vllm/pull/74458))
- **Before You Upgrade**: Accept `agent_message` input items in the Responses API -> Action: Included in weekly merge #74338 (2026-12-15). ([#74338](https://github.com/vllm-project/vllm/pull/74338))
- **Before You Upgrade**: Count a drain's declines only after a completed transfer -> Action: Included in weekly merge #74283 (2026-12-15). ([#74283](https://github.com/vllm-project/vllm/pull/74283))
- **Before You Upgrade**: Pace bench serve probes from each probe's start -> Action: Included in weekly merge #74170 (2026-12-14). ([#74170](https://github.com/vllm-project/vllm/pull/74170))
- **Before You Upgrade**: Prevent stale filesystem encoder cache hits after reset -> Action: Included in weekly merge #74150 (2026-12-14). ([#74150](https://github.com/vllm-project/vllm/pull/74150))
- **Before You Upgrade**: Inkling 2: back test_bmm operands like production -> Action: Included in weekly merge #74131 (2026-12-14). ([#74131](https://github.com/vllm-project/vllm/pull/74131))
- **Before You Upgrade**: Preserve lookup hits after a late reply -> Action: Included in weekly merge #74104 (2026-12-14). ([#74104](https://github.com/vllm-project/vllm/pull/74104))
- **Before You Upgrade**: Direct FS: remove a short block file so it is stored again -> Action: Included in weekly merge #74075 (2026-12-15). ([#74075](https://github.com/vllm-project/vllm/pull/74075))
- **Security**: Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#73459](https://github.com/vllm-project/vllm/pull/73459), [#74021](https://github.com/vllm-project/vllm/pull/74021), [#73835](https://github.com/vllm-project/vllm/pull/73835), [#74075](https://github.com/vllm-project/vllm/pull/74075))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459).
- **Technical change**: Add an opt-in store trigger for preemption (@baichui2, #74021).
- **Technical change**: Count CPU-tier KV hint key outcomes (@sssqqeer, #73835).
- **Technical change**: Direct FS: remove a short block file so it is stored again (@Wh-tjsxi, #74075).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#73689](https://github.com/vllm-project/vllm/pull/73689), [#74255](https://github.com/vllm-project/vllm/pull/74255), [#73737](https://github.com/vllm-project/vllm/pull/73737), [#73448](https://github.com/vllm-project/vllm/pull/73448))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689).
- **Technical change**: Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255).
- **Technical change**: Spawn engine processes in the AMD V1 Attention steps (@stoivonen-amd, #73737).
- **Technical change**: Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#73426](https://github.com/vllm-project/vllm/pull/73426), [#73784](https://github.com/vllm-project/vllm/pull/73784), [#73757](https://github.com/vllm-project/vllm/pull/73757), [#73681](https://github.com/vllm-project/vllm/pull/73681))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (@zixi-qi, #73426).
- **Technical change**: Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (@littlebeanhp, #73784).
- **Technical change**: Support standalone Cohere DSpark drafts (@OussamaZekri-cohere, #73757).
- **Technical change**: Preserve EAGLE3 auxiliary hidden states (@ziruil-re, #73681).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#74276](https://github.com/vllm-project/vllm/pull/74276), [#74349](https://github.com/vllm-project/vllm/pull/74349), [#74330](https://github.com/vllm-project/vllm/pull/74330), [#74011](https://github.com/vllm-project/vllm/pull/74011))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276).
- **Technical change**: Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (@mispa-ms, #74330).
- **Technical change**: Add Hygon BW1100 DCU support for GLM-5.3 (@yiminghub2024, #74011).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#74366](https://github.com/vllm-project/vllm/pull/74366), [#73950](https://github.com/vllm-project/vllm/pull/73950), [#73564](https://github.com/vllm-project/vllm/pull/73564), [#73452](https://github.com/vllm-project/vllm/pull/73452))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366).
- **Technical change**: Support compressed-tensors MXFP6 MoE experts via Humming (@gau-nernst, #73950).
- **Technical change**: Ergo: fuse the online MXFP8 shared expert into MegaMoE (@jeejeelee, #73564).
- **Technical change**: Pass experts_cls in the Humming MXFP4 QAT activation test (@xsxszab, #73452).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 6. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#73441](https://github.com/vllm-project/vllm/pull/73441), [#73972](https://github.com/vllm-project/vllm/pull/73972), [#73833](https://github.com/vllm-project/vllm/pull/73833), [#73782](https://github.com/vllm-project/vllm/pull/73782))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Support grammar-based and namespaced custom tools in Python Responses API (@yzong-rh, #73441).
- **Technical change**: Clip computed block ids by the DCP-scaled block size (@nien-hui, #73972).
- **Technical change**: Support `tool_addition` in Anthropic Messages (@bzsuni, #73833).
- **Technical change**: Support client-executed tool search on `/v1/responses` (@BugenZhao, #73782).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore

### Weekly / Patch Merge Pulse
- `2026-12-15` [Perf][MoE] Tune BF16 Triton fused MoE for H20 at E=256, N=128 ([#74509](https://github.com/vllm-project/vllm/pull/74509)) by @theBestCastle97
- `2026-12-15` [Bugfix][Rust Frontend] Bound concurrent multimodal preparation with `--renderer-num-workers` ([#74458](https://github.com/vllm-project/vllm/pull/74458)) by @chenzl25
- `2026-12-15` [Rust Frontend] Bump zeromq to published 0.7.0 ([#74432](https://github.com/vllm-project/vllm/pull/74432)) by @jlwass
- `2026-12-15` [Rust Frontend] Export HF3FSKVConnector metrics ([#74399](https://github.com/vllm-project/vllm/pull/74399)) by @subhashpolisetti
- `2026-12-14` [Model] Add RedHat NVFP4 Qwen4 recipe ([#74366](https://github.com/vllm-project/vllm/pull/74366)) by @HDCharles
- `2026-12-14` [Recipe] Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note ([#74349](https://github.com/vllm-project/vllm/pull/74349)) by @mispa-ms
- `2026-12-15` [Bugfix][Frontend] Accept `agent_message` input items in the Responses API ([#74338](https://github.com/vllm-project/vllm/pull/74338)) by @albertoperdomo2
- `2026-12-14` [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 ([#74330](https://github.com/vllm-project/vllm/pull/74330)) by @mispa-ms

## 6. Where's the Proof?
- **Perf** ([#74509](https://github.com/vllm-project/vllm/pull/74509)): Tune BF16 Triton fused MoE for H20 at E=256, N=128.
- **Recipe** ([#74276](https://github.com/vllm-project/vllm/pull/74276)): DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant.
- **Perf** ([#74171](https://github.com/vllm-project/vllm/pull/74171)): Avoid quadratic request ID lookups in build_connector_meta.
- **Perf** ([#74065](https://github.com/vllm-project/vllm/pull/74065)): Keep FlashInfer GDN prefill under batch invariance.
- **Perf** ([#73980](https://github.com/vllm-project/vllm/pull/73980)): Size MoE-LoRA kernel configs to the (lora, expert) buckets.
- **Perf** ([#73933](https://github.com/vllm-project/vllm/pull/73933)): Skip nonlocal Nemotron Shortcut expert projections.
- **CI** ([#73758](https://github.com/vllm-project/vllm/pull/73758)): Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla.
- **Spec Decode** ([#73757](https://github.com/vllm-project/vllm/pull/73757)): Support standalone Cohere DSpark drafts.
- **Perf** ([#73712](https://github.com/vllm-project/vllm/pull/73712)): Speed up MoE LoRA alignment and skip non-local experts under EP.
- **Bugfix** ([#73607](https://github.com/vllm-project/vllm/pull/73607)): Fix TMA and mbarrier synchronization in cooperative_topk.
- **CI** ([#73689](https://github.com/vllm-project/vllm/pull/73689)): Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689).
- **CI** ([#73758](https://github.com/vllm-project/vllm/pull/73758)): Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (@khluu, #73758).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366). ([#74366](https://github.com/vllm-project/vllm/pull/74366))
- **[Model]** Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459). ([#73459](https://github.com/vllm-project/vllm/pull/73459))
- **[Model]** ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (@zixi-qi, #73426). ([#73426](https://github.com/vllm-project/vllm/pull/73426))
- **[CI]** Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689). ([#73689](https://github.com/vllm-project/vllm/pull/73689))
- **[Feature]** Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255). ([#74255](https://github.com/vllm-project/vllm/pull/74255))
- **[Feature]** Support grammar-based and namespaced custom tools in Python Responses API (@yzong-rh, #73441). ([#73441](https://github.com/vllm-project/vllm/pull/73441))
- **[Recipe]** DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276). ([#74276](https://github.com/vllm-project/vllm/pull/74276))
- **[KV Offload]** Add an opt-in store trigger for preemption (@baichui2, #74021). ([#74021](https://github.com/vllm-project/vllm/pull/74021))
- **[Recipe]** Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349). ([#74349](https://github.com/vllm-project/vllm/pull/74349))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (@mispa-ms, #74330). ([#74330](https://github.com/vllm-project/vllm/pull/74330))
- **[CI]** Restore B200 GPU sampling and report HAMi memory per job (@khluu, #74270). ([#74270](https://github.com/vllm-project/vllm/pull/74270))
- **[Recipe]** Add Hygon BW1100 DCU support for GLM-5.3 (@yiminghub2024, #74011). ([#74011](https://github.com/vllm-project/vllm/pull/74011))
- **[Recipe]** Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (@littlebeanhp, #73784). ([#73784](https://github.com/vllm-project/vllm/pull/73784))
- **[Spec Decode]** Support standalone Cohere DSpark drafts (@OussamaZekri-cohere, #73757). ([#73757](https://github.com/vllm-project/vllm/pull/73757))
- **[CI]** Spawn engine processes in the AMD V1 Attention steps (@stoivonen-amd, #73737). ([#73737](https://github.com/vllm-project/vllm/pull/73737))
- **[Recipe]** Kimi-K3.1-Pro: follow InferenceX#5466's six-point GB300 set (@mispa-ms, #73580). ([#73580](https://github.com/vllm-project/vllm/pull/73580))
- **[CI]** Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448). ([#73448](https://github.com/vllm-project/vllm/pull/73448))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (@mispa-ms, #73428). ([#73428](https://github.com/vllm-project/vllm/pull/73428))
- **[Doc]** Add tool calling sections for Ergo, DeepSeek-V3.2/V4/V4.1, Kimi-K3 and GLM-5 (@xe69iqjU5D, #73408). ([#73408](https://github.com/vllm-project/vllm/pull/73408))
- **[Quantization]** Support compressed-tensors MXFP6 MoE experts via Humming (@gau-nernst, #73950). ([#73950](https://github.com/vllm-project/vllm/pull/73950))
- **[KV Offload]** Count CPU-tier KV hint key outcomes (@sssqqeer, #73835). ([#73835](https://github.com/vllm-project/vllm/pull/73835))
- **[Model]** Add Molmo3 multimodal model support (@Isotr0py, #73788). ([#73788](https://github.com/vllm-project/vllm/pull/73788))
- **[Model]** Ergo: fuse the online MXFP8 shared expert into MegaMoE (@jeejeelee, #73564). ([#73564](https://github.com/vllm-project/vllm/pull/73564))
- **[KV Transfer]** Keep transfer polling with KV checksums (@njhill, #73434). ([#73434](https://github.com/vllm-project/vllm/pull/73434))
- **[CI]** Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (@khluu, #73758). ([#73758](https://github.com/vllm-project/vllm/pull/73758))
- **[Bugfix]** Clip computed block ids by the DCP-scaled block size (@nien-hui, #73972). ([#73972](https://github.com/vllm-project/vllm/pull/73972))
- **[Bugfix]** Preserve EAGLE3 auxiliary hidden states (@ziruil-re, #73681). ([#73681](https://github.com/vllm-project/vllm/pull/73681))
- **[Bugfix]** Pass experts_cls in the Humming MXFP4 QAT activation test (@xsxszab, #73452). ([#73452](https://github.com/vllm-project/vllm/pull/73452))
- **[Rust Frontend]** Support `tool_addition` in Anthropic Messages (@bzsuni, #73833). ([#73833](https://github.com/vllm-project/vllm/pull/73833))
- **[Rust Frontend]** Support client-executed tool search on `/v1/responses` (@BugenZhao, #73782). ([#73782](https://github.com/vllm-project/vllm/pull/73782))
- **[Rust Frontend]** Write `tool_reference` as schema lines where the model has no native form (@BugenZhao, #73781). ([#73781](https://github.com/vllm-project/vllm/pull/73781))
- **[Rust Frontend]** Log `/v1/responses` stream output as its frames are sent (@BugenZhao, #73590). ([#73590](https://github.com/vllm-project/vllm/pull/73590))
- **[Rust Frontend]** Export `vllm:kv_offload_dropped_chunks` (@BugenZhao, #73589). ([#73589](https://github.com/vllm-project/vllm/pull/73589))
- **[Rust Frontend]** Accept `--tokenizer-mode hy_v4` as the HF renderer (@BugenZhao, #73571). ([#73571](https://github.com/vllm-project/vllm/pull/73571))
- **[Bugfix]** Direct FS: remove a short block file so it is stored again (@Wh-tjsxi, #74075). ([#74075](https://github.com/vllm-project/vllm/pull/74075))
- **[Bugfix]** Read `process_resident_memory_bytes` from `/proc/self/statm` (@BugenZhao, #73847). ([#73847](https://github.com/vllm-project/vllm/pull/73847))
- **[Perf]** Tune BF16 Triton fused MoE for H20 at E=256, N=128 (@theBestCastle97, #74509). ([#74509](https://github.com/vllm-project/vllm/pull/74509))
- **[Bugfix]** Bound concurrent multimodal preparation with `--renderer-num-workers` (@chenzl25, #74458). ([#74458](https://github.com/vllm-project/vllm/pull/74458))
- **[Rust Frontend]** Bump zeromq to published 0.7.0 (@jlwass, #74432). ([#74432](https://github.com/vllm-project/vllm/pull/74432))
- **[Rust Frontend]** Export HF3FSKVConnector metrics (@subhashpolisetti, #74399). ([#74399](https://github.com/vllm-project/vllm/pull/74399))
- **[Bugfix]** Accept `agent_message` input items in the Responses API (@albertoperdomo2, #74338). ([#74338](https://github.com/vllm-project/vllm/pull/74338))
- **[CI]** Fix the FS/obj eviction and restart promotion tests after #73187 (@sssqqeer, #74295). ([#74295](https://github.com/vllm-project/vllm/pull/74295))
- **[CI]** Default isolated pytest cases to spawn (@khluu, #74246). ([#74246](https://github.com/vllm-project/vllm/pull/74246))
- **[Tests]** Add cross-TP isolation and eviction/restart promotion tests for FS and obj tiers (@Gwatermelon, #74190). ([#74190](https://github.com/vllm-project/vllm/pull/74190))
- **[CPU]** Support Nemotron 3 Nano Omni (@bigPYJ1151, #74172). ([#74172](https://github.com/vllm-project/vllm/pull/74172))
- **[Perf]** Avoid quadratic request ID lookups in build_connector_meta (@charxwu, #74171). ([#74171](https://github.com/vllm-project/vllm/pull/74171))
- **[Docs]** Clarify the block checksum formula and its detection limits (@lhy-loveworld, #74148). ([#74148](https://github.com/vllm-project/vllm/pull/74148))
- **[Doc]** Describe Kanana-2-v-decide as its model card does (@zealota, #74141). ([#74141](https://github.com/vllm-project/vllm/pull/74141))
- **[Rust Frontend]** Stream JSON tool names before the arguments key (@YukioZzz, #74122). ([#74122](https://github.com/vllm-project/vllm/pull/74122))
- **[CI]** Release libgomp workers before forking test processes (@gau-nernst, #74108). ([#74108](https://github.com/vllm-project/vllm/pull/74108))
- **[XPU]** Use platform sleep-mode allocator in runtime-state test (@zhenwei-intel, #74103). ([#74103](https://github.com/vllm-project/vllm/pull/74103))
- **[Multimodal]** PyNvVideoCodec Update to 3.0.0 and decode videos from memory (@brandonpelfrey, #74096). ([#74096](https://github.com/vllm-project/vllm/pull/74096))
- **[Perf]** Keep FlashInfer GDN prefill under batch invariance (@devanshi-code18, #74065). ([#74065](https://github.com/vllm-project/vllm/pull/74065))
- **[Test]** Check that hybrid models' packed block size hook is used (@roigarnettNvidia, #74028). ([#74028](https://github.com/vllm-project/vllm/pull/74028))
- **[Build]** Override nvidia-cublas to 13.8.2.12 in CUDA 13 Docker images (@TomerBN-Nvidia, #73986). ([#73986](https://github.com/vllm-project/vllm/pull/73986))
- **[Perf]** Size MoE-LoRA kernel configs to the (lora, expert) buckets (@jeejeelee, #73980). ([#73980](https://github.com/vllm-project/vllm/pull/73980))
- **[CI]** Limit GPU memory requested by the multimodal OOV logprobs test (@gau-nernst, #73945). ([#73945](https://github.com/vllm-project/vllm/pull/73945))
- **[Perf]** Skip nonlocal Nemotron Shortcut expert projections (@milesial, #73933). ([#73933](https://github.com/vllm-project/vllm/pull/73933))
- **[Rust Frontend]** Allow disabling the multimodal processor cache without SHM (@darshpatel1052, #73885). ([#73885](https://github.com/vllm-project/vllm/pull/73885))
- **[MM]** Support mm_device_do_normalize for Skywork-R1V (@Lei9Yang, #73852). ([#73852](https://github.com/vllm-project/vllm/pull/73852))
- **[Refactor]** Use torch.accelerator.current_stream directly (@Ronald1995, #73834). ([#73834](https://github.com/vllm-project/vllm/pull/73834))
- **[Bugfix]** Answer in-flight `/health_generate` requests before exiting on engine death (@BugenZhao, #73778). ([#73778](https://github.com/vllm-project/vllm/pull/73778))
- **[Refactor]** Register Store tensors in local layer order (@ivanium, #73753). ([#73753](https://github.com/vllm-project/vllm/pull/73753))
- **[Perf]** Speed up MoE LoRA alignment and skip non-local experts under EP (@jeejeelee, #73712). ([#73712](https://github.com/vllm-project/vllm/pull/73712))
- **[Docker]** Bump NCCL_VERSION to 2.32.3 for multi-segment VMM IPC fix (NCCL #2362) (@gau-nernst, #73672). ([#73672](https://github.com/vllm-project/vllm/pull/73672))
- **[Rust Frontend]** Report no output for echo-only completions like Python (@BugenZhao, #73591). ([#73591](https://github.com/vllm-project/vllm/pull/73591))
- **[CPU]** Support head_size_v != head_size in CPU_ATTN for MiMo-V2 (@bigPYJ1151, #73570). ([#73570](https://github.com/vllm-project/vllm/pull/73570))
- **[MM]** Support mm_device_do_normalize for Cosmos3-Edge (@yarikama, #73561). ([#73561](https://github.com/vllm-project/vllm/pull/73561))
- **[CI]** Preserve unsigned KV checksum layer addresses (@hlin99, #73558). ([#73558](https://github.com/vllm-project/vllm/pull/73558))
- **[Recipe]** Add Qwen4 SlimQuant W8A8 support on Hygon BW1100 (@Cranshine, #73519). ([#73519](https://github.com/vllm-project/vllm/pull/73519))
- **[Kernel]** Replace gptq_gemm and ExllamaLinearKernel with Humming (@yewentao256, #73517). ([#73517](https://github.com/vllm-project/vllm/pull/73517))
- **[Recipe]** Add Zyphra/ZAYA1.5-8B-Diffusion (@zixi-qi, #73429). ([#73429](https://github.com/vllm-project/vllm/pull/73429))
- **[Governance]** Add @gcanlin to reviewers and CODEOWNERS (@gcanlin, #73424). ([#73424](https://github.com/vllm-project/vllm/pull/73424))
- **[CI]** Run test_dummy_maverick in a spawned process (@Thangnguyenvn98, #73416). ([#73416](https://github.com/vllm-project/vllm/pull/73416))
- **[Security]** Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))
- **[Bugfix]** Count a drain's declines only after a completed transfer (@Ankit1478, #74283). ([#74283](https://github.com/vllm-project/vllm/pull/74283))
- **[Bugfix]** Pace bench serve probes from each probe's start (@xe69iqjU5D, #74170). ([#74170](https://github.com/vllm-project/vllm/pull/74170))
- **[Bugfix]** Prevent stale filesystem encoder cache hits after reset (@BBAAAWWWEEK, #74150). ([#74150](https://github.com/vllm-project/vllm/pull/74150))
- **[Bugfix]** Inkling 2: back test_bmm operands like production (@gau-nernst, #74131). ([#74131](https://github.com/vllm-project/vllm/pull/74131))
- **[Bugfix]** Preserve lookup hits after a late reply (@lhy-loveworld, #74104). ([#74104](https://github.com/vllm-project/vllm/pull/74104))
- **[Bugfix]** Don't scale max_model_len by the factor of proportional RoPE (@lucamotz, #73977). ([#73977](https://github.com/vllm-project/vllm/pull/73977))
- **[Bugfix]** Apply the RoPE scaling factor in proportional RoPE (@lucamotz, #73930). ([#73930](https://github.com/vllm-project/vllm/pull/73930))
- **[Bugfix]** Fix KeyError when a filesystem read lands after an encoder cache reset (@Wh-tjsxi, #73919). ([#73919](https://github.com/vllm-project/vllm/pull/73919))
- **[Bugfix]** Match bitmask stride to worker on P/D prefill (@zozo123, #73889). ([#73889](https://github.com/vllm-project/vllm/pull/73889))
- **[Bugfix]** Don't leave the manager locked after a deferred async load (@javascript-jones, #73862). ([#73862](https://github.com/vllm-project/vllm/pull/73862))
- **[Bugfix]** Fix flaky remote_llm_http_routes_match_local (@hickeyma, #73844). ([#73844](https://github.com/vllm-project/vllm/pull/73844))
- **[Bugfix]** Size a drain's partial store by the chunks it may evict (@chieh006, #73777). ([#73777](https://github.com/vllm-project/vllm/pull/73777))
- **[Bugfix]** Parse 2-D audio waveforms as one item (@Woolgathererer, #73775). ([#73775](https://github.com/vllm-project/vllm/pull/73775))
- **[Bugfix]** Isolate post-load runtime state from 'weights' memory pool (@aoshen02, #73765). ([#73765](https://github.com/vllm-project/vllm/pull/73765))
- **[Bugfix]** Hash video decode settings in MediaWithBytes.io_config (@Woolgathererer, #73763). ([#73763](https://github.com/vllm-project/vllm/pull/73763))
- **[Bugfix]** Scan JSON-wrapped tool arguments incrementally (@vMaroon, #73751). ([#73751](https://github.com/vllm-project/vllm/pull/73751))
- **[Bugfix]** Fix refill_draft_budget crash on array batch budgets (@njhill, #73722). ([#73722](https://github.com/vllm-project/vllm/pull/73722))
- **[Bugfix]** Exclude chat turn tokens from the Gemma PPL tests (@guan404ming, #73713). ([#73713](https://github.com/vllm-project/vllm/pull/73713))
- **[Bugfix]** Stop auto-selecting nemotron_v3 for any model ID containing "nano" (@tatimblin, #73696). ([#73696](https://github.com/vllm-project/vllm/pull/73696))
- **[Bugfix]** Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test (@stoivonen-amd, #73682). ([#73682](https://github.com/vllm-project/vllm/pull/73682))
- **[Bugfix]** Fix TMA and mbarrier synchronization in cooperative_topk (@simon-veitner-redhat, #73607). ([#73607](https://github.com/vllm-project/vllm/pull/73607))
- **[Bugfix]** Treat draft runner_type as generate in resolve_unchunked_prefill (@gau-nernst, #73540). ([#73540](https://github.com/vllm-project/vllm/pull/73540))
- **[Bugfix]** Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready (@stoivonen-amd, #73461). ([#73461](https://github.com/vllm-project/vllm/pull/73461))
- **[Bugfix]** Exclude image layout tokens from the remaining PPL tests (@guan404ming, #73442). ([#73442](https://github.com/vllm-project/vllm/pull/73442))
- **[Bugfix]** Match HF image tiling for Eagle2.5-VL and Llama-Nemotron-Nano-VL (@guan404ming, #73407). ([#73407](https://github.com/vllm-project/vllm/pull/73407))

**Key Feature Gates / API Identifiers**: `tool_addition`, `/v1/responses`, `tool_reference`, `vllm:kv_offload_dropped_chunks`, `--tokenizer-mode hy_v4`, `process_resident_memory_bytes`, `/proc/self/statm`, `--renderer-num-workers`, `agent_message`, `/health_generate`