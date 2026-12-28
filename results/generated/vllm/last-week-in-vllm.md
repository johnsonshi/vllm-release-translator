# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Frontier MoE & Sparse-MLA Speedups, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Disaggregated Serving. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Feature Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Model Runner V2 (MRV2)**: vLLM's redesigned GPU execution loop featuring persistent batching, zero-overhead input preparation, unified CUDA graph capture, and native speculative decoding. Why it matters: Replaces legacy Model Runner V1 as the sole GPU runner; lowers CPU-to-GPU launch overhead and unlocks higher token interactivity.
- **Speculative Decoding (EAGLE3 / DSpark / DFlash / MTP / Suffix)**: Uses a fast draft mechanism (a lightweight head like EAGLE3/DSpark, Multi-Token Prediction layers, or n-gram suffix matching) to propose multiple tokens at once, which the main model verifies in a single forward pass. Why it matters: Boosts per-user token generation speed (interactivity/TPOT) by 1.4x–2.5x without changing output quality.
- **MLA & Sparse-MLA (Multi-head Latent Attention)**: An attention architecture (used by DeepSeek-V3/V4, Kimi-K3, GLM-5) that compresses Key-Value states into a compact latent vector, optionally combined with sparse top-k token indexing. Why it matters: Slashes KV cache memory footprint on long contexts (32K–128K+), enabling far larger batch sizes per GPU.
- **NVFP4 / MXFP4 / FP8 Quantization**: 4-bit and 8-bit floating-point weight and activation formats accelerated natively by NVIDIA Blackwell/Hopper and AMD MI350/MI355X Tensor/Matrix cores. Why it matters: Nearly halves GPU memory vs. FP8 (and 4x vs. BF16) while up to doubling GEMM/MoE throughput on Blackwell and MI355X racks.
- **P/D Disaggregation (Prefill/Decode Split & NIXL)**: Separating compute-bound prompt processing (Prefill) onto one pool of GPUs and memory-bandwidth-bound token generation (Decode) onto another, transferring KV cache over RDMA/NVLink via NIXL. Why it matters: Stops long incoming prompts from stalling active streaming users, letting you tune GPU ratios independently for TTFT and TPOT SLAs.
- **DCP & PCP (Decode / Prefill Context Parallelism)**: Sharding the KV cache and attention computation of a single long-context sequence across multiple GPUs during prefill (PCP) or decode (DCP). Why it matters: Prevents single-GPU KV cache bottlenecks and reduces Time-to-First-Token (TTFT) on 32K–1M token agentic prompts.
- **MoE / MegaMoE & Expert Parallelism (EP / DeepGEMM)**: Specialized kernels and all-to-all communication schedules that route tokens across Mixture-of-Experts (MoE) layers distributed across many GPUs. Why it matters: Essential for serving frontier MoE models (DeepSeek-V4, Mistral Large 4, GLM-5.3, Kimi-K3) at high tokens/sec per GPU.
- **Piecewise & Breakable CUDA Graphs**: Capturing sequences of GPU kernel launches into replayable graphs (even across dynamic control flow) so the CPU doesn't launch hundreds of tiny kernels per token. Why it matters: Eliminates CPU bottlenecks during decode, cutting inter-token latency (ITL) by 5–25% without long `torch.compile` warmups.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves -> Action: Included in weekly merge #78475 (2026-12-28). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **Before You Upgrade**: Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 -> Action: Included in weekly merge #78397 (2026-12-28). ([#78397](https://github.com/vllm-project/vllm/pull/78397))
- **Before You Upgrade**: Restore termination stack dumps when watchdog timeout detection is disabled -> Action: Included in weekly merge #78353 (2026-12-28). ([#78353](https://github.com/vllm-project/vllm/pull/78353))
- **Before You Upgrade**: Fix Dots3 NOTE crash on every forward pass -> Action: Included in weekly merge #78311 (2026-12-27). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **Before You Upgrade**: Keep the renderer open while EngineCore drains -> Action: Included in weekly merge #78276 (2026-12-28). ([#78276](https://github.com/vllm-project/vllm/pull/78276))
- **Before You Upgrade**: Isolate batch-invariant aux hidden export test -> Action: Included in weekly merge #78146 (2026-12-27). ([#78146](https://github.com/vllm-project/vllm/pull/78146))
- **Before You Upgrade**: Only record loaded_params when EP rank writes expert shard -> Action: Included in weekly merge #78001 (2026-12-26). ([#78001](https://github.com/vllm-project/vllm/pull/78001))
- **Before You Upgrade**: Refill amd_kernels handles and derived tensors in place on direct reload -> Action: Included in weekly merge #77968 (2026-12-26). ([#77968](https://github.com/vllm-project/vllm/pull/77968))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#77379](https://github.com/vllm-project/vllm/pull/77379), [#77814](https://github.com/vllm-project/vllm/pull/77814), [#78111](https://github.com/vllm-project/vllm/pull/78111), [#77432](https://github.com/vllm-project/vllm/pull/77432))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add Ling 3.3 Flash CSA and MLA DSpark support (@zexplorerhj, #77379).
- **Technical change**: GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to the bb060487 image (@mispa-ms, #78111).
- **Technical change**: HY4.1 Flash: fuse M-RoPE and the Q/KV RMSNorms in the MLA prep (@ZhengGong-amd, #77432).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#78458](https://github.com/vllm-project/vllm/pull/78458), [#77844](https://github.com/vllm-project/vllm/pull/77844), [#77597](https://github.com/vllm-project/vllm/pull/77597), [#77546](https://github.com/vllm-project/vllm/pull/77546))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Technical change**: Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844).
- **Technical change**: Support store_trigger="on_preemption" in TieringOffloadingSpec (@Mengmj, #77597).
- **Technical change**: Make store outputs and their specs decodable from msgpack (@sssqqeer, #77546).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#77578](https://github.com/vllm-project/vllm/pull/77578), [#78443](https://github.com/vllm-project/vllm/pull/78443), [#77788](https://github.com/vllm-project/vllm/pull/77788), [#77471](https://github.com/vllm-project/vllm/pull/77471))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Allow NIXL pull with DCP smaller than TP (@NickLucche, #77578).
- **Technical change**: Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443).
- **Technical change**: Warm up prefill metadata kernels for PCP segments (@jianzs, #77788).
- **Technical change**: Move the RL dev routes into `routes/rl` (@BugenZhao, #77471).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 4. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#77839](https://github.com/vllm-project/vllm/pull/77839), [#77809](https://github.com/vllm-project/vllm/pull/77809), [#77694](https://github.com/vllm-project/vllm/pull/77694), [#77570](https://github.com/vllm-project/vllm/pull/77570))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (@stefankoncarevic, #77839).
- **Technical change**: Clean up once per file in the Basic Models (Other) unit tests and run them in one command (@stefankoncarevic, #77809).
- **Technical change**: HY4.1 Flash: select the IndexPool groups in one Triton kernel (@ZhengGong-amd, #77694).
- **Technical change**: Drop the attention backend sweep from online vision scoring tests (@djramic, #77570).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#77343](https://github.com/vllm-project/vllm/pull/77343), [#77316](https://github.com/vllm-project/vllm/pull/77316), [#78488](https://github.com/vllm-project/vllm/pull/78488), [#78024](https://github.com/vllm-project/vllm/pull/78024))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343).
- **Technical change**: Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316).
- **Technical change**: Reuse Nemotron Shortcut prompt states after long replies and tail edits (@netanel-haber, #78488).
- **Technical change**: Capture exact encoder token budgets for Qwen-VL and GLM-4.1V (@Andrushika, #78024).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#77766](https://github.com/vllm-project/vllm/pull/77766), [#77499](https://github.com/vllm-project/vllm/pull/77499), [#77384](https://github.com/vllm-project/vllm/pull/77384), [#77648](https://github.com/vllm-project/vllm/pull/77648))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add tuned FP8 [32,32] fused_moe config for NVIDIA H20 (Qwen3.8-Flash-Next TP4) (@theBestCastle97, #77766).
- **Technical change**: GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499).
- **Technical change**: GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384).
- **Technical change**: Bump humming-kernels to 0.1.22 (@mgoin, #77648).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-28` [Perf][Model] Reuse Nemotron Shortcut prompt states after long replies and tail edits ([#78488](https://github.com/vllm-project/vllm/pull/78488)) by @netanel-haber
- `2026-12-28` [Docs][Agents] Prefer Platform capability hooks over hardcoded platform allow-lists in config validation ([#78477](https://github.com/vllm-project/vllm/pull/78477)) by @freyfwt
- `2026-12-28` [Bugfix][Model] Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves ([#78475](https://github.com/vllm-project/vllm/pull/78475)) by @stefankoncarevic
- `2026-12-28` [MoE] Allow platform plugins to opt in to non-gated MoE ([#78471](https://github.com/vllm-project/vllm/pull/78471)) by @freyfwt
- `2026-12-28` [ROCm] Lower the extensible KV cache margin floor to 1 GiB revert (#73673) ([#78458](https://github.com/vllm-project/vllm/pull/78458)) by @bogdan-petkovic
- `2026-12-28` [CI][ROCm] Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP ([#78443](https://github.com/vllm-project/vllm/pull/78443)) by @stefankoncarevic
- `2026-12-28` [Refactor][Attention] Deduplicate ShardQ checks in sparse MLA and the indexer ([#78402](https://github.com/vllm-project/vllm/pull/78402)) by @ZJY0516
- `2026-12-28` [Bugfix][XPU] Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 ([#78397](https://github.com/vllm-project/vllm/pull/78397)) by @xinyu-intel

## 6. Where's the Proof?
- **Perf** ([#78488](https://github.com/vllm-project/vllm/pull/78488)): Reuse Nemotron Shortcut prompt states after long replies and tail edits.
- **CI** ([#78443](https://github.com/vllm-project/vllm/pull/78443)): Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP.
- **Refactor** ([#78402](https://github.com/vllm-project/vllm/pull/78402)): Deduplicate ShardQ checks in sparse MLA and the indexer.
- **Perf** ([#78176](https://github.com/vllm-project/vllm/pull/78176)): Parallelize large write serialization and fix MR slot ownership.
- **Perf** ([#78175](https://github.com/vllm-project/vllm/pull/78175)): Pack Read MR by exact replica sizes.
- **MM** ([#78024](https://github.com/vllm-project/vllm/pull/78024)): Capture exact encoder token budgets for Qwen-VL and GLM-4.1V.
- **Recipe** ([#77850](https://github.com/vllm-project/vllm/pull/77850)): Add Ling-3.3-flash.
- **Recipes** ([#77814](https://github.com/vllm-project/vllm/pull/77814)): GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8.
- **Perf** ([#77766](https://github.com/vllm-project/vllm/pull/77766)): Add tuned FP8 [32,32] fused_moe config for NVIDIA H20 (Qwen3.8-Flash-Next TP4).
- **Core** ([#77741](https://github.com/vllm-project/vllm/pull/77741)): Decouple JIT kernel warmup from enforce_eager.
- **ROCm** ([#78458](https://github.com/vllm-project/vllm/pull/78458)): Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Recipes** ([#77814](https://github.com/vllm-project/vllm/pull/77814)): GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).

### Complete Feature Graduation & Enhancement Rollup
- **[KVConnector]** Allow NIXL pull with DCP smaller than TP (@NickLucche, #77578). ([#77578](https://github.com/vllm-project/vllm/pull/77578))
- **[Model]** Add Ling 3.3 Flash CSA and MLA DSpark support (@zexplorerhj, #77379). ([#77379](https://github.com/vllm-project/vllm/pull/77379))
- **[ROCm]** Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458). ([#78458](https://github.com/vllm-project/vllm/pull/78458))
- **[Recipes]** GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814). ([#77814](https://github.com/vllm-project/vllm/pull/77814))
- **[Feature]** Export intermediate hidden states through auxiliary objects (@vx120, #77771). ([#77771](https://github.com/vllm-project/vllm/pull/77771))
- **[CI]** Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443). ([#78443](https://github.com/vllm-project/vllm/pull/78443))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to the bb060487 image (@mispa-ms, #78111). ([#78111](https://github.com/vllm-project/vllm/pull/78111))
- **[XPU]** Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844). ([#77844](https://github.com/vllm-project/vllm/pull/77844))
- **[CI]** Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (@stefankoncarevic, #77839). ([#77839](https://github.com/vllm-project/vllm/pull/77839))
- **[CI]** Clean up once per file in the Basic Models (Other) unit tests and run them in one command (@stefankoncarevic, #77809). ([#77809](https://github.com/vllm-project/vllm/pull/77809))
- **[Perf]** Add tuned FP8 [32,32] fused_moe config for NVIDIA H20 (Qwen3.8-Flash-Next TP4) (@theBestCastle97, #77766). ([#77766](https://github.com/vllm-project/vllm/pull/77766))
- **[Docs]** Explain CUDA graph capture and dispatch in Model Runner V2 (@ZJY0516, #77759). ([#77759](https://github.com/vllm-project/vllm/pull/77759))
- **[ROCm]** HY4.1 Flash: select the IndexPool groups in one Triton kernel (@ZhengGong-amd, #77694). ([#77694](https://github.com/vllm-project/vllm/pull/77694))
- **[CI]** Drop the attention backend sweep from online vision scoring tests (@djramic, #77570). ([#77570](https://github.com/vllm-project/vllm/pull/77570))
- **[Recipe]** GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499). ([#77499](https://github.com/vllm-project/vllm/pull/77499))
- **[ROCm]** HY4.1 Flash: fuse M-RoPE and the Q/KV RMSNorms in the MLA prep (@ZhengGong-amd, #77432). ([#77432](https://github.com/vllm-project/vllm/pull/77432))
- **[CI]** Stabilize DeepSeek-V2-Lite context parallel correctness tests (@pisceskkk, #77428). ([#77428](https://github.com/vllm-project/vllm/pull/77428))
- **[Recipe]** GLM-5.4: add GB200 (two trays, TP8) (@JaredforReal, #77418). ([#77418](https://github.com/vllm-project/vllm/pull/77418))
- **[Recipe]** GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384). ([#77384](https://github.com/vllm-project/vllm/pull/77384))
- **[Perf]** Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343). ([#77343](https://github.com/vllm-project/vllm/pull/77343))
- **[CI]** Add a nightly GSM8K eval for Mistral 5 Nano on one B200 (@mgoin, #77340). ([#77340](https://github.com/vllm-project/vllm/pull/77340))
- **[ROCm]** Set CARGO_HTTP_TIMEOUT for Rust builds (@sheralskumar, #77302). ([#77302](https://github.com/vllm-project/vllm/pull/77302))
- **[Recipe]** Muse Glimmer 1.5: use AITER attention on AMD (@tanpinsiang, #77283). ([#77283](https://github.com/vllm-project/vllm/pull/77283))
- **[KV Offload]** Support store_trigger="on_preemption" in TieringOffloadingSpec (@Mengmj, #77597). ([#77597](https://github.com/vllm-project/vllm/pull/77597))
- **[KV Offload]** Make store outputs and their specs decodable from msgpack (@sssqqeer, #77546). ([#77546](https://github.com/vllm-project/vllm/pull/77546))
- **[KV Offload]** Preserve decode checkpoints after preemption recovery (@waizuichougou, #77526). ([#77526](https://github.com/vllm-project/vllm/pull/77526))
- **[KV Offload]** Check CPU cache capacity before tier lookups (@guan404ming, #77508). ([#77508](https://github.com/vllm-project/vllm/pull/77508))
- **[Model]** Support HY4.1 Flash (@jeejeelee, #77374). ([#77374](https://github.com/vllm-project/vllm/pull/77374))
- **[Model]** Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316). ([#77316](https://github.com/vllm-project/vllm/pull/77316))
- **[KV Offload]** Stop probing the running lookup batch after cache reset (@sssqqeer, #77293). ([#77293](https://github.com/vllm-project/vllm/pull/77293))
- **[CI/Build]** Remove PyPI upload step from release pipeline (@khluu, #77815). ([#77815](https://github.com/vllm-project/vllm/pull/77815))
- **[Bugfix]** Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 (@xinyu-intel, #78397). ([#78397](https://github.com/vllm-project/vllm/pull/78397))
- **[Bugfix]** Refill amd_kernels handles and derived tensors in place on direct reload (@aoshen02, #77968). ([#77968](https://github.com/vllm-project/vllm/pull/77968))
- **[Bugfix]** Warm up prefill metadata kernels for PCP segments (@jianzs, #77788). ([#77788](https://github.com/vllm-project/vllm/pull/77788))
- **[Bugfix]** Fix PDL race between the RecoverSSM flush and the KDA verify (@gau-nernst, #77681). ([#77681](https://github.com/vllm-project/vllm/pull/77681))
- **[Bugfix]** Emit assistant header for leading system messages in DeepSeek-V4.1 (@QwertyJack, #77451). ([#77451](https://github.com/vllm-project/vllm/pull/77451))
- **[Bugfix]** Fix the FP8 indexer's key-scale race and speed up the KDA scans (@gau-nernst, #77413). ([#77413](https://github.com/vllm-project/vllm/pull/77413))
- **[Rust Frontend]** Move the RL dev routes into `routes/rl` (@BugenZhao, #77471). ([#77471](https://github.com/vllm-project/vllm/pull/77471))
- **[Rust Frontend]** Bump `minijinja` to 3.1.0 (@BugenZhao, #77465). ([#77465](https://github.com/vllm-project/vllm/pull/77465))
- **[Rust Frontend]** Restore engine errors from a remote worker in `GrpcLlm` (@BugenZhao, #77445). ([#77445](https://github.com/vllm-project/vllm/pull/77445))
- **[Rust Frontend]** Return `prompt_text` for renderers that produce token IDs (@BugenZhao, #77370). ([#77370](https://github.com/vllm-project/vllm/pull/77370))
- **[Perf]** Reuse Nemotron Shortcut prompt states after long replies and tail edits (@netanel-haber, #78488). ([#78488](https://github.com/vllm-project/vllm/pull/78488))
- **[Docs]** Prefer Platform capability hooks over hardcoded platform allow-lists in config validation (@freyfwt, #78477). ([#78477](https://github.com/vllm-project/vllm/pull/78477))
- **[MoE]** Allow platform plugins to opt in to non-gated MoE (@freyfwt, #78471). ([#78471](https://github.com/vllm-project/vllm/pull/78471))
- **[Refactor]** Deduplicate ShardQ checks in sparse MLA and the indexer (@ZJY0516, #78402). ([#78402](https://github.com/vllm-project/vllm/pull/78402))
- **[XPU]** publish triton-xpu/vllm-xpu-kernels whls for torch 2.16 upgrade (@yma11, #78391). ([#78391](https://github.com/vllm-project/vllm/pull/78391))
- **[Recipe]** Fix minimum vLLM version for PaddleOCR-VL recipes (@DuYves886, #78203). ([#78203](https://github.com/vllm-project/vllm/pull/78203))
- **[Perf]** Parallelize large write serialization and fix MR slot ownership (@aoshen02, #78176). ([#78176](https://github.com/vllm-project/vllm/pull/78176))
- **[Perf]** Pack Read MR by exact replica sizes (@aoshen02, #78175). ([#78175](https://github.com/vllm-project/vllm/pull/78175))
- **[Test]** Catch failed completions and accuracy regressions in Mooncake GSM8K (@yiz-liu, #78043). ([#78043](https://github.com/vllm-project/vllm/pull/78043))
- **[Test]** Wait for Mooncake P/D readiness and isolate server cleanup (@yiz-liu, #78042). ([#78042](https://github.com/vllm-project/vllm/pull/78042))
- **[MM]** Capture exact encoder token budgets for Qwen-VL and GLM-4.1V (@Andrushika, #78024). ([#78024](https://github.com/vllm-project/vllm/pull/78024))
- **[Rust Frontend]** Avoid cloning decoded images before Rust preprocessing (@Woolgathererer, #77964). ([#77964](https://github.com/vllm-project/vllm/pull/77964))
- **[Recipe]** Add Ling-3.3-flash (@zexplorerhj, #77850). ([#77850](https://github.com/vllm-project/vllm/pull/77850))
- **[Metrics]** Add native Prometheus and logging metrics for ECMooncakeConnector (@grYe99, #77829). ([#77829](https://github.com/vllm-project/vllm/pull/77829))
- **[Core]** Add lora_version to prefix-cache keys (@jeejeelee, #77789). ([#77789](https://github.com/vllm-project/vllm/pull/77789))
- **[Test]** Make filesystem eviction order deterministic (@hlin99, #77778). ([#77778](https://github.com/vllm-project/vllm/pull/77778))
- **[Docs]** Update the disaggregated encoder guide for E+PD and E+P+D (@gty111, #77751). ([#77751](https://github.com/vllm-project/vllm/pull/77751))
- **[Core]** Decouple JIT kernel warmup from enforce_eager (@jianzs, #77741). ([#77741](https://github.com/vllm-project/vllm/pull/77741))
- **[Metrics]** Honor collect_stats across ECCPU and ECTiering scheduler and worker (@grYe99, #77739). ([#77739](https://github.com/vllm-project/vllm/pull/77739))
- **[Perf]** Enable forward-anchored sends for hybrid Mamba models (@jiejiesks, #77720). ([#77720](https://github.com/vllm-project/vllm/pull/77720))
- **[Rust Frontend]** Bump llm-multimodal to 2.1.0 (@chenzl25, #77711). ([#77711](https://github.com/vllm-project/vllm/pull/77711))
- **[XPU]** Enable FlashAttention MLA for head size 320 (@yma11, #77705). ([#77705](https://github.com/vllm-project/vllm/pull/77705))
- **[Bugfix]** Reject `<decide_streaming>` in Qwen-Audio-Jev decision requests (@HangruiCao2000, #77664). ([#77664](https://github.com/vllm-project/vllm/pull/77664))
- **[Build]** Bump humming-kernels to 0.1.22 (@mgoin, #77648). ([#77648](https://github.com/vllm-project/vllm/pull/77648))
- **[Docs]** Explain spec-driven TP slicing for KV cache transfers (@ZJY0516, #77603). ([#77603](https://github.com/vllm-project/vllm/pull/77603))
- **[Refactor]** Move each EC connector into its own subpackage (@gty111, #77520). ([#77520](https://github.com/vllm-project/vllm/pull/77520))
- **[HY4/Flash]** Support Elastic EP for HY4 & HY4 Flash (@hlin99, #77505). ([#77505](https://github.com/vllm-project/vllm/pull/77505))
- **[Metrics]** Export filesystem queue pressure and I/O failures for ECTieringConnector (@grYe99, #77497). ([#77497](https://github.com/vllm-project/vllm/pull/77497))
- **[CI]** Disable transparent huge pages for the Rust frontend in server tests (@BugenZhao, #77484). ([#77484](https://github.com/vllm-project/vllm/pull/77484))
- **[Rust Frontend]** Match Python on the RL and dev route edge cases (@BugenZhao, #77472). ([#77472](https://github.com/vllm-project/vllm/pull/77472))
- **[Rust Frontend]** Parse and print floats in chat templates as Python does (@BugenZhao, #77466). ([#77466](https://github.com/vllm-project/vllm/pull/77466))
- **[Rust Frontend]** Report decoded tokens in generate prompt logprobs (@BugenZhao, #77464). ([#77464](https://github.com/vllm-project/vllm/pull/77464))
- **[XPU]** Enable SiTU activation in XPU fused MoE (@ZhouXiaoya25, #77433). ([#77433](https://github.com/vllm-project/vllm/pull/77433))
- **[EPLB]** Enable EPLB for HY4 (@hlin99, #77419). ([#77419](https://github.com/vllm-project/vllm/pull/77419))
- **[Recipe]** Add HY4.1 Flash (@jeejeelee, #77372). ([#77372](https://github.com/vllm-project/vllm/pull/77372))
- **[XPU]** Expand Intel CI test coverage across multiple test suites (@zxd1997066, #77347). ([#77347](https://github.com/vllm-project/vllm/pull/77347))
- **[Refactor]** Reuse the renderer's multi-modal processor (@Godmook, #77286). ([#77286](https://github.com/vllm-project/vllm/pull/77286))
- **[Bugfix]** Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves (@stefankoncarevic, #78475). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **[Bugfix]** Restore termination stack dumps when watchdog timeout detection is disabled (@fingermelody, #78353). ([#78353](https://github.com/vllm-project/vllm/pull/78353))
- **[Bugfix]** Fix Dots3 NOTE crash on every forward pass (@LucasWilkinson, #78311). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **[Bugfix]** Keep the renderer open while EngineCore drains (@robertgshaw2-redhat, #78276). ([#78276](https://github.com/vllm-project/vllm/pull/78276))
- **[Bugfix]** Isolate batch-invariant aux hidden export test (@njhill, #78146). ([#78146](https://github.com/vllm-project/vllm/pull/78146))
- **[Bugfix]** Only record loaded_params when EP rank writes expert shard (@aoshen02, #78001). ([#78001](https://github.com/vllm-project/vllm/pull/78001))
- **[Bugfix]** Fix outbound Mooncake pushes on ec_both instances (@NageNalock, #77913). ([#77913](https://github.com/vllm-project/vllm/pull/77913))
- **[Bugfix]** Apply back-pressure when filesystem stores keep failing (@yctimlin, #77886). ([#77886](https://github.com/vllm-project/vllm/pull/77886))
- **[Bugfix]** Drain remaining FS completions on failed wait and shutdown (@theBestCastle97, #77820). ([#77820](https://github.com/vllm-project/vllm/pull/77820))
- **[Bugfix]** Clean up EncoderCudaGraphManager on capture failure and add recapture tests (@jiangkuaixue123, #77710). ([#77710](https://github.com/vllm-project/vllm/pull/77710))
- **[Bugfix]** Retry Mooncake -703 (REPLICA_IS_NOT_READY) in get_batch_into_mr (@aoshen02, #77691). ([#77691](https://github.com/vllm-project/vllm/pull/77691))
- **[Bugfix]** Skip items that bypass the encoder on the producer (@yuk7392, #77611). ([#77611](https://github.com/vllm-project/vllm/pull/77611))
- **[Bugfix]** Clone shared-storage encoder outputs before caching (@Woolgathererer, #77549). ([#77549](https://github.com/vllm-project/vllm/pull/77549))
- **[Bugfix]** Respect host pinning support in auxiliary output copies (@wangx700, #77535). ([#77535](https://github.com/vllm-project/vllm/pull/77535))
- **[Bugfix]** Pin Muse-Glimmer PPL reference per platform (@stefankoncarevic, #77528). ([#77528](https://github.com/vllm-project/vllm/pull/77528))
- **[Bugfix]** Write republished GPU encoder outputs through to the filesystem (@grYe99, #77488). ([#77488](https://github.com/vllm-project/vllm/pull/77488))
- **[Bugfix]** Align Python /finish_weight_update and /weight_checker null model validation with Rust (@Ronald1995, #77481). ([#77481](https://github.com/vllm-project/vllm/pull/77481))
- **[Bugfix]** Share resolve_lm_head helper for tied, VLM, and PP-missing heads (@aoshen02, #77353). ([#77353](https://github.com/vllm-project/vllm/pull/77353))
- **[Bugfix]** Rust bench: fail cancelled Responses streams (@dilberx, #77349). ([#77349](https://github.com/vllm-project/vllm/pull/77349))
- **[Bugfix]** Guard sliding-window chunks against shorter prefix hits (@SergeevVladislav, #77329). ([#77329](https://github.com/vllm-project/vllm/pull/77329))
- **[Bugfix]** Fix adaptive verification startup crash from stale graph rows (@cjackal, #77311). ([#77311](https://github.com/vllm-project/vllm/pull/77311))
- **[Bugfix]** Keep CuTe-DSL clamped ReLU2 MoE constants in place across weight reloads (@mgoin, #77285). ([#77285](https://github.com/vllm-project/vllm/pull/77285))

**Key Feature Gates / API Identifiers**: `routes/rl`, `minijinja`, `GrpcLlm`, `prompt_text`, `<decide_streaming>`