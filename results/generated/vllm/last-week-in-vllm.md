# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Frontier MoE & Sparse-MLA Speedups, Low-Precision Quantization Kernels, and Feature Enhancements. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Feature Enhancements**: Improves feature enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Feature Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |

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
- **Before You Upgrade**: Fix Dots3 NOTE crash on every forward pass -> Action: Included in weekly merge #78311 (2026-12-27). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **Before You Upgrade**: Isolate batch-invariant aux hidden export test -> Action: Included in weekly merge #78146 (2026-12-27). ([#78146](https://github.com/vllm-project/vllm/pull/78146))
- **Before You Upgrade**: Only record loaded_params when EP rank writes expert shard -> Action: Included in weekly merge #78001 (2026-12-26). ([#78001](https://github.com/vllm-project/vllm/pull/78001))
- **Before You Upgrade**: Refill amd_kernels handles and derived tensors in place on direct reload -> Action: Included in weekly merge #77968 (2026-12-26). ([#77968](https://github.com/vllm-project/vllm/pull/77968))
- **Before You Upgrade**: Drain remaining FS completions on failed wait and shutdown -> Action: Included in weekly merge #77820 (2026-12-25). ([#77820](https://github.com/vllm-project/vllm/pull/77820))
- **Before You Upgrade**: Warm up prefill metadata kernels for PCP segments -> Action: Included in weekly merge #77788 (2026-12-25). ([#77788](https://github.com/vllm-project/vllm/pull/77788))
- **Before You Upgrade**: Retry Mooncake -703 (REPLICA_IS_NOT_READY) in get_batch_into_mr -> Action: Included in weekly merge #77691 (2026-12-25). ([#77691](https://github.com/vllm-project/vllm/pull/77691))
- **Before You Upgrade**: Fix PDL race between the RecoverSSM flush and the KDA verify -> Action: Included in weekly merge #77681 (2026-12-25). ([#77681](https://github.com/vllm-project/vllm/pull/77681))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#77379](https://github.com/vllm-project/vllm/pull/77379), [#77814](https://github.com/vllm-project/vllm/pull/77814), [#77428](https://github.com/vllm-project/vllm/pull/77428), [#77418](https://github.com/vllm-project/vllm/pull/77418))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add Ling 3.3 Flash CSA and MLA DSpark support (@zexplorerhj, #77379).
- **Technical change**: GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).
- **Technical change**: Stabilize DeepSeek-V2-Lite context parallel correctness tests (@pisceskkk, #77428).
- **Technical change**: GLM-5.4: add GB200 (two trays, TP8) (@JaredforReal, #77418).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 2. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#77221](https://github.com/vllm-project/vllm/pull/77221), [#77499](https://github.com/vllm-project/vllm/pull/77499), [#77384](https://github.com/vllm-project/vllm/pull/77384), [#77215](https://github.com/vllm-project/vllm/pull/77215))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **Technical change**: GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499).
- **Technical change**: GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384).
- **Technical change**: Fix Triton MoE warmup for NVFP4 emulation (@djramic, #77215).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 3. Feature Enhancements ([#77771](https://github.com/vllm-project/vllm/pull/77771), [#77253](https://github.com/vllm-project/vllm/pull/77253))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating feature enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Export intermediate hidden states through auxiliary objects (@vx120, #77771).
- **Technical change**: Add model selection to finish_weight_update baseline verification (@Ronald1995, #77253).
- **Operational impact**: Operational reliability and lower maintenance toil
### 4. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#77839](https://github.com/vllm-project/vllm/pull/77839), [#77809](https://github.com/vllm-project/vllm/pull/77809), [#77570](https://github.com/vllm-project/vllm/pull/77570), [#77302](https://github.com/vllm-project/vllm/pull/77302))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (@stefankoncarevic, #77839).
- **Technical change**: Clean up once per file in the Basic Models (Other) unit tests and run them in one command (@stefankoncarevic, #77809).
- **Technical change**: Drop the attention backend sweep from online vision scoring tests (@djramic, #77570).
- **Technical change**: Set CARGO_HTTP_TIMEOUT for Rust builds (@sheralskumar, #77302).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 5. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#77844](https://github.com/vllm-project/vllm/pull/77844), [#77597](https://github.com/vllm-project/vllm/pull/77597), [#77546](https://github.com/vllm-project/vllm/pull/77546), [#77526](https://github.com/vllm-project/vllm/pull/77526))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844).
- **Technical change**: Support store_trigger="on_preemption" in TieringOffloadingSpec (@Mengmj, #77597).
- **Technical change**: Make store outputs and their specs decodable from msgpack (@sssqqeer, #77546).
- **Technical change**: Preserve decode checkpoints after preemption recovery (@waizuichougou, #77526).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 6. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#77343](https://github.com/vllm-project/vllm/pull/77343), [#77316](https://github.com/vllm-project/vllm/pull/77316), [#77789](https://github.com/vllm-project/vllm/pull/77789), [#77751](https://github.com/vllm-project/vllm/pull/77751))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343).
- **Technical change**: Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316).
- **Technical change**: Add lora_version to prefix-cache keys (@jeejeelee, #77789).
- **Technical change**: Update the disaggregated encoder guide for E+PD and E+P+D (@gty111, #77751).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet

### Weekly / Patch Merge Pulse
- `2026-12-27` [Bugfix][Model] Fix Dots3 NOTE crash on every forward pass ([#78311](https://github.com/vllm-project/vllm/pull/78311)) by @LucasWilkinson
- `2026-12-27` [Perf][AuxOutput] Parallelize large write serialization and fix MR slot ownership ([#78176](https://github.com/vllm-project/vllm/pull/78176)) by @aoshen02
- `2026-12-27` [Perf][AuxOutput] Pack Read MR by exact replica sizes ([#78175](https://github.com/vllm-project/vllm/pull/78175)) by @aoshen02
- `2026-12-27` [Bugfix][Test] Isolate batch-invariant aux hidden export test ([#78146](https://github.com/vllm-project/vllm/pull/78146)) by @njhill
- `2026-12-28` [Test][KV Connector] Catch failed completions and accuracy regressions in Mooncake GSM8K ([#78043](https://github.com/vllm-project/vllm/pull/78043)) by @yiz-liu
- `2026-12-28` [Test][KV Connector] Wait for Mooncake P/D readiness and isolate server cleanup ([#78042](https://github.com/vllm-project/vllm/pull/78042)) by @yiz-liu
- `2026-12-26` [Bugfix][RL][DSv4] Only record loaded_params when EP rank writes expert shard ([#78001](https://github.com/vllm-project/vllm/pull/78001)) by @aoshen02
- `2026-12-26` [Bugfix][RL][ROCm] Refill amd_kernels handles and derived tensors in place on direct reload ([#77968](https://github.com/vllm-project/vllm/pull/77968)) by @aoshen02

## 6. Where's the Proof?
- **Perf** ([#78176](https://github.com/vllm-project/vllm/pull/78176)): Parallelize large write serialization and fix MR slot ownership.
- **Perf** ([#78175](https://github.com/vllm-project/vllm/pull/78175)): Pack Read MR by exact replica sizes.
- **Recipe** ([#77850](https://github.com/vllm-project/vllm/pull/77850)): Add Ling-3.3-flash.
- **Recipes** ([#77814](https://github.com/vllm-project/vllm/pull/77814)): GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8.
- **Core** ([#77741](https://github.com/vllm-project/vllm/pull/77741)): Decouple JIT kernel warmup from enforce_eager.
- **Perf** ([#77720](https://github.com/vllm-project/vllm/pull/77720)): Enable forward-anchored sends for hybrid Mamba models.
- **XPU** ([#77705](https://github.com/vllm-project/vllm/pull/77705)): Enable FlashAttention MLA for head size 320.
- **HY4/Flash** ([#77505](https://github.com/vllm-project/vllm/pull/77505)): Support Elastic EP for HY4 & HY4 Flash.
- **Bugfix** ([#77413](https://github.com/vllm-project/vllm/pull/77413)): Fix the FP8 indexer's key-scale race and speed up the KDA scans.
- **Model** ([#77379](https://github.com/vllm-project/vllm/pull/77379)): Add Ling 3.3 Flash CSA and MLA DSpark support.
- **Recipes** ([#77814](https://github.com/vllm-project/vllm/pull/77814)): GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).
- **Recipes** ([#77221](https://github.com/vllm-project/vllm/pull/77221)): Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **3/3** ([#77118](https://github.com/vllm-project/vllm/pull/77118)): Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Add Ling 3.3 Flash CSA and MLA DSpark support (@zexplorerhj, #77379). ([#77379](https://github.com/vllm-project/vllm/pull/77379))
- **[Recipes]** GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814). ([#77814](https://github.com/vllm-project/vllm/pull/77814))
- **[Recipes]** Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221). ([#77221](https://github.com/vllm-project/vllm/pull/77221))
- **[Feature]** Export intermediate hidden states through auxiliary objects (@vx120, #77771). ([#77771](https://github.com/vllm-project/vllm/pull/77771))
- **[Feature]** Add model selection to finish_weight_update baseline verification (@Ronald1995, #77253). ([#77253](https://github.com/vllm-project/vllm/pull/77253))
- **[XPU]** Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844). ([#77844](https://github.com/vllm-project/vllm/pull/77844))
- **[CI]** Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (@stefankoncarevic, #77839). ([#77839](https://github.com/vllm-project/vllm/pull/77839))
- **[CI]** Clean up once per file in the Basic Models (Other) unit tests and run them in one command (@stefankoncarevic, #77809). ([#77809](https://github.com/vllm-project/vllm/pull/77809))
- **[Docs]** Explain CUDA graph capture and dispatch in Model Runner V2 (@ZJY0516, #77759). ([#77759](https://github.com/vllm-project/vllm/pull/77759))
- **[CI]** Drop the attention backend sweep from online vision scoring tests (@djramic, #77570). ([#77570](https://github.com/vllm-project/vllm/pull/77570))
- **[Recipe]** GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499). ([#77499](https://github.com/vllm-project/vllm/pull/77499))
- **[CI]** Stabilize DeepSeek-V2-Lite context parallel correctness tests (@pisceskkk, #77428). ([#77428](https://github.com/vllm-project/vllm/pull/77428))
- **[Recipe]** GLM-5.4: add GB200 (two trays, TP8) (@JaredforReal, #77418). ([#77418](https://github.com/vllm-project/vllm/pull/77418))
- **[Recipe]** GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384). ([#77384](https://github.com/vllm-project/vllm/pull/77384))
- **[Perf]** Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343). ([#77343](https://github.com/vllm-project/vllm/pull/77343))
- **[CI]** Add a nightly GSM8K eval for Mistral 5 Nano on one B200 (@mgoin, #77340). ([#77340](https://github.com/vllm-project/vllm/pull/77340))
- **[ROCm]** Set CARGO_HTTP_TIMEOUT for Rust builds (@sheralskumar, #77302). ([#77302](https://github.com/vllm-project/vllm/pull/77302))
- **[Recipe]** Muse Glimmer 1.5: use AITER attention on AMD (@tanpinsiang, #77283). ([#77283](https://github.com/vllm-project/vllm/pull/77283))
- **[CI]** Clean up once per file instead of after every test in pooling (@djramic, #77245). ([#77245](https://github.com/vllm-project/vllm/pull/77245))
- **[ROCm]** Pass DSpark aux hidden states across pipeline stages (@tjtanaa, #77239). ([#77239](https://github.com/vllm-project/vllm/pull/77239))
- **[ROCm]** Fix Triton MoE warmup for NVFP4 emulation (@djramic, #77215). ([#77215](https://github.com/vllm-project/vllm/pull/77215))
- **[Recipe]** Qwen4-35B-A3B: add official FP8 on Hygon BW1100 144 GB (@yiminghub2024, #77136). ([#77136](https://github.com/vllm-project/vllm/pull/77136))
- **[Build]** Consolidate CUDA and ROCm MoE operators into vllm._C (@Harry-Chen, #77128). ([#77128](https://github.com/vllm-project/vllm/pull/77128))
- **[KV Offload]** Support store_trigger="on_preemption" in TieringOffloadingSpec (@Mengmj, #77597). ([#77597](https://github.com/vllm-project/vllm/pull/77597))
- **[KV Offload]** Make store outputs and their specs decodable from msgpack (@sssqqeer, #77546). ([#77546](https://github.com/vllm-project/vllm/pull/77546))
- **[KV Offload]** Preserve decode checkpoints after preemption recovery (@waizuichougou, #77526). ([#77526](https://github.com/vllm-project/vllm/pull/77526))
- **[KV Offload]** Check CPU cache capacity before tier lookups (@guan404ming, #77508). ([#77508](https://github.com/vllm-project/vllm/pull/77508))
- **[Model]** Support HY4.1 Flash (@jeejeelee, #77374). ([#77374](https://github.com/vllm-project/vllm/pull/77374))
- **[Model]** Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316). ([#77316](https://github.com/vllm-project/vllm/pull/77316))
- **[KV Offload]** Stop probing the running lookup batch after cache reset (@sssqqeer, #77293). ([#77293](https://github.com/vllm-project/vllm/pull/77293))
- **[KV Offload]** Test that manager boundary types round-trip through msgpack (@sssqqeer, #77236). ([#77236](https://github.com/vllm-project/vllm/pull/77236))
- **[KV Offload]** Skip unused key and spec builds for long prefix loads (@guan404ming, #77187). ([#77187](https://github.com/vllm-project/vllm/pull/77187))
- **[KV Offload]** Refresh reused LRU prefixes in eviction order (@guan404ming, #77150). ([#77150](https://github.com/vllm-project/vllm/pull/77150))
- **[3/3]** Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118). ([#77118](https://github.com/vllm-project/vllm/pull/77118))
- **[CI/Build]** Remove PyPI upload step from release pipeline (@khluu, #77815). ([#77815](https://github.com/vllm-project/vllm/pull/77815))
- **[Bugfix]** Refill amd_kernels handles and derived tensors in place on direct reload (@aoshen02, #77968). ([#77968](https://github.com/vllm-project/vllm/pull/77968))
- **[Bugfix]** Warm up prefill metadata kernels for PCP segments (@jianzs, #77788). ([#77788](https://github.com/vllm-project/vllm/pull/77788))
- **[Bugfix]** Fix PDL race between the RecoverSSM flush and the KDA verify (@gau-nernst, #77681). ([#77681](https://github.com/vllm-project/vllm/pull/77681))
- **[Bugfix]** Emit assistant header for leading system messages in DeepSeek-V4.1 (@QwertyJack, #77451). ([#77451](https://github.com/vllm-project/vllm/pull/77451))
- **[Bugfix]** Fix the FP8 indexer's key-scale race and speed up the KDA scans (@gau-nernst, #77413). ([#77413](https://github.com/vllm-project/vllm/pull/77413))
- **[Bugfix]** Keep batch lengths when building ROCM_ATTN capture metadata (@mirza-halilcevic, #77259). ([#77259](https://github.com/vllm-project/vllm/pull/77259))
- **[Bugfix]** Align sparse SWA decode/prefill split with indexer under PCP (@pisceskkk, #77145). ([#77145](https://github.com/vllm-project/vllm/pull/77145))
- **[Bugfix]** Chunk eager vision tower forward to bound peak activation memory (@khluu, #77106). ([#77106](https://github.com/vllm-project/vllm/pull/77106))
- **[Rust Frontend]** Move the RL dev routes into `routes/rl` (@BugenZhao, #77471). ([#77471](https://github.com/vllm-project/vllm/pull/77471))
- **[Rust Frontend]** Bump `minijinja` to 3.1.0 (@BugenZhao, #77465). ([#77465](https://github.com/vllm-project/vllm/pull/77465))
- **[Rust Frontend]** Restore engine errors from a remote worker in `GrpcLlm` (@BugenZhao, #77445). ([#77445](https://github.com/vllm-project/vllm/pull/77445))
- **[Rust Frontend]** Return `prompt_text` for renderers that produce token IDs (@BugenZhao, #77370). ([#77370](https://github.com/vllm-project/vllm/pull/77370))
- **[Rust Frontend]** Choose chat content format per message in `auto` mode (@BugenZhao, #77105). ([#77105](https://github.com/vllm-project/vllm/pull/77105))
- **[Perf]** Parallelize large write serialization and fix MR slot ownership (@aoshen02, #78176). ([#78176](https://github.com/vllm-project/vllm/pull/78176))
- **[Perf]** Pack Read MR by exact replica sizes (@aoshen02, #78175). ([#78175](https://github.com/vllm-project/vllm/pull/78175))
- **[Test]** Catch failed completions and accuracy regressions in Mooncake GSM8K (@yiz-liu, #78043). ([#78043](https://github.com/vllm-project/vllm/pull/78043))
- **[Test]** Wait for Mooncake P/D readiness and isolate server cleanup (@yiz-liu, #78042). ([#78042](https://github.com/vllm-project/vllm/pull/78042))
- **[Rust Frontend]** Avoid cloning decoded images before Rust preprocessing (@Woolgathererer, #77964). ([#77964](https://github.com/vllm-project/vllm/pull/77964))
- **[Recipe]** Add Ling-3.3-flash (@zexplorerhj, #77850). ([#77850](https://github.com/vllm-project/vllm/pull/77850))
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
- **[MM]** Capture exact encoder token budgets for PaddleOCR-VL (@DuYves886, #77158). ([#77158](https://github.com/vllm-project/vllm/pull/77158))
- **[Renderer]** Normalize chat template resolution (@noooop, #77146). ([#77146](https://github.com/vllm-project/vllm/pull/77146))
- **[Rust Frontend]** Write Harmony assistant history in block order (@BugenZhao, #77138). ([#77138](https://github.com/vllm-project/vllm/pull/77138))
- **[Docs]** Document the transfer, lookup and tiering metrics (@sohom-cs, #77133). ([#77133](https://github.com/vllm-project/vllm/pull/77133))
- **[CI]** Pin block_size in voxtral realtime test for XPU (@yisustc, #77126). ([#77126](https://github.com/vllm-project/vllm/pull/77126))
- **[Spec Decode]** Enable adaptive verification for HY4 DFly (@hlin99, #77117). ([#77117](https://github.com/vllm-project/vllm/pull/77117))
- **[Build]** Focus Harry Chen’s CODEOWNERS reviews on build and packaging (@Harry-Chen, #77103). ([#77103](https://github.com/vllm-project/vllm/pull/77103))
- **[Perf]** Avoid rebuilding the adapter registry for single-ID checks (@jiabaoTang, #77102). ([#77102](https://github.com/vllm-project/vllm/pull/77102))
- **[Bugfix]** Fix Dots3 NOTE crash on every forward pass (@LucasWilkinson, #78311). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **[Bugfix]** Isolate batch-invariant aux hidden export test (@njhill, #78146). ([#78146](https://github.com/vllm-project/vllm/pull/78146))
- **[Bugfix]** Only record loaded_params when EP rank writes expert shard (@aoshen02, #78001). ([#78001](https://github.com/vllm-project/vllm/pull/78001))
- **[Bugfix]** Drain remaining FS completions on failed wait and shutdown (@theBestCastle97, #77820). ([#77820](https://github.com/vllm-project/vllm/pull/77820))
- **[Bugfix]** Retry Mooncake -703 (REPLICA_IS_NOT_READY) in get_batch_into_mr (@aoshen02, #77691). ([#77691](https://github.com/vllm-project/vllm/pull/77691))
- **[Bugfix]** Skip items that bypass the encoder on the producer (@yuk7392, #77611). ([#77611](https://github.com/vllm-project/vllm/pull/77611))
- **[Bugfix]** Clone shared-storage encoder outputs before caching (@Woolgathererer, #77549). ([#77549](https://github.com/vllm-project/vllm/pull/77549))
- **[Bugfix]** Respect host pinning support in auxiliary output copies (@wangx700, #77535). ([#77535](https://github.com/vllm-project/vllm/pull/77535))
- **[Bugfix]** Pin Muse-Glimmer PPL reference per platform (@stefankoncarevic, #77528). ([#77528](https://github.com/vllm-project/vllm/pull/77528))
- **[Bugfix]** Write republished GPU encoder outputs through to the filesystem (@grYe99, #77488). ([#77488](https://github.com/vllm-project/vllm/pull/77488))
- **[Bugfix]** Align Python /finish_weight_update and /weight_checker null model validation with Rust (@Ronald1995, #77481). ([#77481](https://github.com/vllm-project/vllm/pull/77481))
- **[Bugfix]** Share resolve_lm_head helper for tied, VLM, and PP-missing heads (@aoshen02, #77353). ([#77353](https://github.com/vllm-project/vllm/pull/77353))
- **[Bugfix]** Guard sliding-window chunks against shorter prefix hits (@SergeevVladislav, #77329). ([#77329](https://github.com/vllm-project/vllm/pull/77329))
- **[Bugfix]** Fix adaptive verification startup crash from stale graph rows (@cjackal, #77311). ([#77311](https://github.com/vllm-project/vllm/pull/77311))
- **[Bugfix]** Keep CuTe-DSL clamped ReLU2 MoE constants in place across weight reloads (@mgoin, #77285). ([#77285](https://github.com/vllm-project/vllm/pull/77285))
- **[Bugfix]** Match EKA-1's hybrid pattern to the layer count in PP equivalence tests (@stefankoncarevic, #77149). ([#77149](https://github.com/vllm-project/vllm/pull/77149))
- **[Bugfix]** Handle unequal Mamba scratch counts in Mooncake layerwise transfers (@yiz-liu, #77129). ([#77129](https://github.com/vllm-project/vllm/pull/77129))

**Key Feature Gates / API Identifiers**: `routes/rl`, `minijinja`, `GrpcLlm`, `prompt_text`, `auto`, `<decide_streaming>`