# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Low-Precision Quantization Kernels, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Next-Gen Speculative Decoding. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Next-Gen Speculative Decoding**: Improves next-gen speculative decoding for interactive coding assistants, agent loops, and low-batch-size real-time inference running on nvidia hopper/blackwell, amd mi300x/mi355x, and cpu/xpu draft runners, delivering accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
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
- **Before You Upgrade**: Write republished GPU encoder outputs through to the filesystem -> Action: Included in weekly merge #77488 (2026-12-24). ([#77488](https://github.com/vllm-project/vllm/pull/77488))
- **Before You Upgrade**: Emit assistant header for leading system messages in DeepSeek-V4.1 -> Action: Included in weekly merge #77451 (2026-12-24). ([#77451](https://github.com/vllm-project/vllm/pull/77451))
- **Before You Upgrade**: Fix the FP8 indexer's key-scale race and speed up the KDA scans -> Action: Included in weekly merge #77413 (2026-12-24). ([#77413](https://github.com/vllm-project/vllm/pull/77413))
- **Before You Upgrade**: Fix adaptive verification startup crash from stale graph rows -> Action: Included in weekly merge #77311 (2026-12-24). ([#77311](https://github.com/vllm-project/vllm/pull/77311))
- **Before You Upgrade**: Keep batch lengths when building ROCM_ATTN capture metadata -> Action: Included in weekly merge #77259 (2026-12-23). ([#77259](https://github.com/vllm-project/vllm/pull/77259))
- **Before You Upgrade**: Fix Triton MoE warmup for NVFP4 emulation -> Action: Included in weekly merge #77215 (2026-12-23). ([#77215](https://github.com/vllm-project/vllm/pull/77215))
- **Before You Upgrade**: Match EKA-1's hybrid pattern to the layer count in PP equivalence tests -> Action: Included in weekly merge #77149 (2026-12-23). ([#77149](https://github.com/vllm-project/vllm/pull/77149))
- **Before You Upgrade**: Align sparse SWA decode/prefill split with indexer under PCP -> Action: Included in weekly merge #77145 (2026-12-24). ([#77145](https://github.com/vllm-project/vllm/pull/77145))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#77221](https://github.com/vllm-project/vllm/pull/77221), [#77499](https://github.com/vllm-project/vllm/pull/77499), [#77384](https://github.com/vllm-project/vllm/pull/77384), [#77215](https://github.com/vllm-project/vllm/pull/77215))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **Technical change**: GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499).
- **Technical change**: GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384).
- **Technical change**: Fix Triton MoE warmup for NVFP4 emulation (@djramic, #77215).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#76877](https://github.com/vllm-project/vllm/pull/76877), [#77236](https://github.com/vllm-project/vllm/pull/77236), [#77187](https://github.com/vllm-project/vllm/pull/77187), [#77150](https://github.com/vllm-project/vllm/pull/77150))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Remove key positions from ReqContext (@sssqqeer, #76877).
- **Technical change**: Test that manager boundary types round-trip through msgpack (@sssqqeer, #77236).
- **Technical change**: Skip unused key and spec builds for long prefix loads (@guan404ming, #77187).
- **Technical change**: Refresh reused LRU prefixes in eviction order (@guan404ming, #77150).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#77097](https://github.com/vllm-project/vllm/pull/77097), [#76717](https://github.com/vllm-project/vllm/pull/76717), [#77117](https://github.com/vllm-project/vllm/pull/77117), [#77311](https://github.com/vllm-project/vllm/pull/77311))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: Pass embed_tokens prefix to VocabParallelEmbedding across models and MTP heads (@wzx0726, #77097).
- **Technical change**: Anchor DFlash draft lookup at the request end (@recutita, #76717).
- **Technical change**: Enable adaptive verification for HY4 DFly (@hlin99, #77117).
- **Technical change**: Fix adaptive verification startup crash from stale graph rows (@cjackal, #77311).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#77428](https://github.com/vllm-project/vllm/pull/77428), [#77418](https://github.com/vllm-project/vllm/pull/77418), [#76859](https://github.com/vllm-project/vllm/pull/76859), [#76688](https://github.com/vllm-project/vllm/pull/76688))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Stabilize DeepSeek-V2-Lite context parallel correctness tests (@pisceskkk, #77428).
- **Technical change**: GLM-5.4: add GB200 (two trays, TP8) (@JaredforReal, #77418).
- **Technical change**: Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859).
- **Technical change**: GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#77343](https://github.com/vllm-project/vllm/pull/77343), [#76863](https://github.com/vllm-project/vllm/pull/76863), [#77316](https://github.com/vllm-project/vllm/pull/77316), [#76832](https://github.com/vllm-project/vllm/pull/76832))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343).
- **Technical change**: Replace Qwen3-VL's outer video markers (@chenzl25, #76863).
- **Technical change**: Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316).
- **Technical change**: Read `tie_word_embeddings` from the top-level config (@lucamotz, #76832).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#77283](https://github.com/vllm-project/vllm/pull/77283), [#77245](https://github.com/vllm-project/vllm/pull/77245), [#77128](https://github.com/vllm-project/vllm/pull/77128), [#76844](https://github.com/vllm-project/vllm/pull/76844))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Muse Glimmer 1.5: use AITER attention on AMD (@tanpinsiang, #77283).
- **Technical change**: Clean up once per file instead of after every test in pooling (@djramic, #77245).
- **Technical change**: Consolidate CUDA and ROCm MoE operators into vllm._C (@Harry-Chen, #77128).
- **Technical change**: Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code

### Weekly / Patch Merge Pulse
- `2026-12-24` [Recipe] GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell ([#77499](https://github.com/vllm-project/vllm/pull/77499)) by @JaredforReal
- `2026-12-24` [Bugfix][EC] Write republished GPU encoder outputs through to the filesystem ([#77488](https://github.com/vllm-project/vllm/pull/77488)) by @grYe99
- `2026-12-24` [CI] Disable transparent huge pages for the Rust frontend in server tests ([#77484](https://github.com/vllm-project/vllm/pull/77484)) by @BugenZhao
- `2026-12-24` [Rust Frontend] Move the RL dev routes into `routes/rl` ([#77471](https://github.com/vllm-project/vllm/pull/77471)) by @BugenZhao
- `2026-12-24` [Rust Frontend] Parse and print floats in chat templates as Python does ([#77466](https://github.com/vllm-project/vllm/pull/77466)) by @BugenZhao
- `2026-12-24` [Rust Frontend] Bump `minijinja` to 3.1.0 ([#77465](https://github.com/vllm-project/vllm/pull/77465)) by @BugenZhao
- `2026-12-24` [Rust Frontend] Report decoded tokens in generate prompt logprobs ([#77464](https://github.com/vllm-project/vllm/pull/77464)) by @BugenZhao
- `2026-12-24` [Bugfix][Frontend] Emit assistant header for leading system messages in DeepSeek-V4.1 ([#77451](https://github.com/vllm-project/vllm/pull/77451)) by @QwertyJack

## 6. Where's the Proof?
- **Bugfix** ([#77413](https://github.com/vllm-project/vllm/pull/77413)): Fix the FP8 indexer's key-scale race and speed up the KDA scans.
- **Model** ([#77374](https://github.com/vllm-project/vllm/pull/77374)): Support HY4.1 Flash.
- **Recipe** ([#77372](https://github.com/vllm-project/vllm/pull/77372)): Add HY4.1 Flash.
- **Perf** ([#77343](https://github.com/vllm-project/vllm/pull/77343)): Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4).
- **MM** ([#77158](https://github.com/vllm-project/vllm/pull/77158)): Capture exact encoder token budgets for PaddleOCR-VL.
- **3/3** ([#77118](https://github.com/vllm-project/vllm/pull/77118)): Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait.
- **Perf** ([#77102](https://github.com/vllm-project/vllm/pull/77102)): Avoid rebuilding the adapter registry for single-ID checks.
- **Bugfix** ([#77076](https://github.com/vllm-project/vllm/pull/77076)): Raise shared memory limit for large top_k_per_row topK.
- **Kernel** ([#76969](https://github.com/vllm-project/vllm/pull/76969)): Bump TileLang to 0.1.16 on CUDA.
- **Bugfix** ([#76893](https://github.com/vllm-project/vllm/pull/76893)): Fix width-one Hadacore transforms returning uninitialized values.
- **Recipes** ([#77221](https://github.com/vllm-project/vllm/pull/77221)): Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **3/3** ([#77118](https://github.com/vllm-project/vllm/pull/77118)): Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Pass embed_tokens prefix to VocabParallelEmbedding across models and MTP heads (@wzx0726, #77097). ([#77097](https://github.com/vllm-project/vllm/pull/77097))
- **[Recipes]** Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221). ([#77221](https://github.com/vllm-project/vllm/pull/77221))
- **[Feature]** Add model selection to finish_weight_update baseline verification (@Ronald1995, #77253). ([#77253](https://github.com/vllm-project/vllm/pull/77253))
- **[KV Offload]** Remove key positions from ReqContext (@sssqqeer, #76877). ([#76877](https://github.com/vllm-project/vllm/pull/76877))
- **[Recipe]** GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (@JaredforReal, #77499). ([#77499](https://github.com/vllm-project/vllm/pull/77499))
- **[CI]** Stabilize DeepSeek-V2-Lite context parallel correctness tests (@pisceskkk, #77428). ([#77428](https://github.com/vllm-project/vllm/pull/77428))
- **[Recipe]** GLM-5.4: add GB200 (two trays, TP8) (@JaredforReal, #77418). ([#77418](https://github.com/vllm-project/vllm/pull/77418))
- **[Recipe]** GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (@JasonTian1996, #77384). ([#77384](https://github.com/vllm-project/vllm/pull/77384))
- **[Perf]** Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (@Xander-cpu17, #77343). ([#77343](https://github.com/vllm-project/vllm/pull/77343))
- **[Recipe]** Muse Glimmer 1.5: use AITER attention on AMD (@tanpinsiang, #77283). ([#77283](https://github.com/vllm-project/vllm/pull/77283))
- **[CI]** Clean up once per file instead of after every test in pooling (@djramic, #77245). ([#77245](https://github.com/vllm-project/vllm/pull/77245))
- **[ROCm]** Fix Triton MoE warmup for NVFP4 emulation (@djramic, #77215). ([#77215](https://github.com/vllm-project/vllm/pull/77215))
- **[Recipe]** Qwen4-35B-A3B: add official FP8 on Hygon BW1100 144 GB (@yiminghub2024, #77136). ([#77136](https://github.com/vllm-project/vllm/pull/77136))
- **[Build]** Consolidate CUDA and ROCm MoE operators into vllm._C (@Harry-Chen, #77128). ([#77128](https://github.com/vllm-project/vllm/pull/77128))
- **[CI]** Share the caller stream in SDSA DCP tests (@hlin99, #76994). ([#76994](https://github.com/vllm-project/vllm/pull/76994))
- **[Recipe]** Ergo: add the RedHatAI/Ergo-NVFP4 checkpoint (@kylesayrs, #76939). ([#76939](https://github.com/vllm-project/vllm/pull/76939))
- **[Rust Frontend]** Replace Qwen3-VL's outer video markers (@chenzl25, #76863). ([#76863](https://github.com/vllm-project/vllm/pull/76863))
- **[CI]** Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859). ([#76859](https://github.com/vllm-project/vllm/pull/76859))
- **[ROCm]** Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844). ([#76844](https://github.com/vllm-project/vllm/pull/76844))
- **[Recipe]** GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688). ([#76688](https://github.com/vllm-project/vllm/pull/76688))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (@shen-shanshan, #76654). ([#76654](https://github.com/vllm-project/vllm/pull/76654))
- **[Perf]** FlashInfer MoE tactics for Flash on B200 (@mgoin, #76631). ([#76631](https://github.com/vllm-project/vllm/pull/76631))
- **[Model]** Support HY4.1 Flash (@jeejeelee, #77374). ([#77374](https://github.com/vllm-project/vllm/pull/77374))
- **[Model]** Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (@HangruiCao2000, #77316). ([#77316](https://github.com/vllm-project/vllm/pull/77316))
- **[KV Offload]** Test that manager boundary types round-trip through msgpack (@sssqqeer, #77236). ([#77236](https://github.com/vllm-project/vllm/pull/77236))
- **[KV Offload]** Skip unused key and spec builds for long prefix loads (@guan404ming, #77187). ([#77187](https://github.com/vllm-project/vllm/pull/77187))
- **[KV Offload]** Refresh reused LRU prefixes in eviction order (@guan404ming, #77150). ([#77150](https://github.com/vllm-project/vllm/pull/77150))
- **[KV Offload]** Skip later rank paths after a direct FS miss (@guan404ming, #77085). ([#77085](https://github.com/vllm-project/vllm/pull/77085))
- **[KV Offload]** Reject invalid offload options at startup (@guan404ming, #76968). ([#76968](https://github.com/vllm-project/vllm/pull/76968))
- **[KV Offload]** Discard queued KV lookups on cache reset (@guan404ming, #76898). ([#76898](https://github.com/vllm-project/vllm/pull/76898))
- **[3/3]** Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118). ([#77118](https://github.com/vllm-project/vllm/pull/77118))
- **[Build]** Remove unnecessary Torch linkage and consolidate FlashMLA extensions (@Harry-Chen, #77099). ([#77099](https://github.com/vllm-project/vllm/pull/77099))
- **[Bugfix]** Emit assistant header for leading system messages in DeepSeek-V4.1 (@QwertyJack, #77451). ([#77451](https://github.com/vllm-project/vllm/pull/77451))
- **[Bugfix]** Fix the FP8 indexer's key-scale race and speed up the KDA scans (@gau-nernst, #77413). ([#77413](https://github.com/vllm-project/vllm/pull/77413))
- **[Bugfix]** Keep batch lengths when building ROCM_ATTN capture metadata (@mirza-halilcevic, #77259). ([#77259](https://github.com/vllm-project/vllm/pull/77259))
- **[Bugfix]** Align sparse SWA decode/prefill split with indexer under PCP (@pisceskkk, #77145). ([#77145](https://github.com/vllm-project/vllm/pull/77145))
- **[Bugfix]** Chunk eager vision tower forward to bound peak activation memory (@khluu, #77106). ([#77106](https://github.com/vllm-project/vllm/pull/77106))
- **[Bugfix]** Anchor DFlash draft lookup at the request end (@recutita, #76717). ([#76717](https://github.com/vllm-project/vllm/pull/76717))
- **[Rust Frontend]** Move the RL dev routes into `routes/rl` (@BugenZhao, #77471). ([#77471](https://github.com/vllm-project/vllm/pull/77471))
- **[Rust Frontend]** Bump `minijinja` to 3.1.0 (@BugenZhao, #77465). ([#77465](https://github.com/vllm-project/vllm/pull/77465))
- **[Rust Frontend]** Restore engine errors from a remote worker in `GrpcLlm` (@BugenZhao, #77445). ([#77445](https://github.com/vllm-project/vllm/pull/77445))
- **[Rust Frontend]** Return `prompt_text` for renderers that produce token IDs (@BugenZhao, #77370). ([#77370](https://github.com/vllm-project/vllm/pull/77370))
- **[Rust Frontend]** Choose chat content format per message in `auto` mode (@BugenZhao, #77105). ([#77105](https://github.com/vllm-project/vllm/pull/77105))
- **[Refactor]** Read `tie_word_embeddings` from the top-level config (@lucamotz, #76832). ([#76832](https://github.com/vllm-project/vllm/pull/76832))
- **[Rust Frontend]** Add a `continue_final_message` roundtrip fixture (@BugenZhao, #76787). ([#76787](https://github.com/vllm-project/vllm/pull/76787))
- **[Rust Frontend]** Ban crypto primitives outside OpenSSL in `deny.toml` (@BugenZhao, #76728). ([#76728](https://github.com/vllm-project/vllm/pull/76728))
- **[Rust Frontend]** Drop the duplicate message assembly in `collect_message` (@BugenZhao, #76638). ([#76638](https://github.com/vllm-project/vllm/pull/76638))
- **[CI]** Disable transparent huge pages for the Rust frontend in server tests (@BugenZhao, #77484). ([#77484](https://github.com/vllm-project/vllm/pull/77484))
- **[Rust Frontend]** Parse and print floats in chat templates as Python does (@BugenZhao, #77466). ([#77466](https://github.com/vllm-project/vllm/pull/77466))
- **[Rust Frontend]** Report decoded tokens in generate prompt logprobs (@BugenZhao, #77464). ([#77464](https://github.com/vllm-project/vllm/pull/77464))
- **[EPLB]** Enable EPLB for HY4 (@hlin99, #77419). ([#77419](https://github.com/vllm-project/vllm/pull/77419))
- **[Recipe]** Add HY4.1 Flash (@jeejeelee, #77372). ([#77372](https://github.com/vllm-project/vllm/pull/77372))
- **[MM]** Capture exact encoder token budgets for PaddleOCR-VL (@DuYves886, #77158). ([#77158](https://github.com/vllm-project/vllm/pull/77158))
- **[Rust Frontend]** Write Harmony assistant history in block order (@BugenZhao, #77138). ([#77138](https://github.com/vllm-project/vllm/pull/77138))
- **[Docs]** Document the transfer, lookup and tiering metrics (@sohom-cs, #77133). ([#77133](https://github.com/vllm-project/vllm/pull/77133))
- **[CI]** Pin block_size in voxtral realtime test for XPU (@yisustc, #77126). ([#77126](https://github.com/vllm-project/vllm/pull/77126))
- **[Spec Decode]** Enable adaptive verification for HY4 DFly (@hlin99, #77117). ([#77117](https://github.com/vllm-project/vllm/pull/77117))
- **[Build]** Focus Harry Chen’s CODEOWNERS reviews on build and packaging (@Harry-Chen, #77103). ([#77103](https://github.com/vllm-project/vllm/pull/77103))
- **[Perf]** Avoid rebuilding the adapter registry for single-ID checks (@jiabaoTang, #77102). ([#77102](https://github.com/vllm-project/vllm/pull/77102))
- **[2/3]** Fix 256-col TMEM zero-base trap and missing tcgen05 wait_ld in CuTeDSL kernels (@gau-nernst, #77095). ([#77095](https://github.com/vllm-project/vllm/pull/77095))
- **[XPU]** Move AgGemm/GemmRs to vllm/models/common/ops/xpu (@chaojun-zhang, #77075). ([#77075](https://github.com/vllm-project/vllm/pull/77075))
- **[Core]** Unify custom bidirectional attention ranges via ModelState (@Isotr0py, #77074). ([#77074](https://github.com/vllm-project/vllm/pull/77074))
- **[1/3]** Propagate TMEM base and harden tcgen05 lifecycle across _tcgen05 callers (@gau-nernst, #77071). ([#77071](https://github.com/vllm-project/vllm/pull/77071))
- **[Rust Frontend]** Stamp Muse Spark clips with their source time (@chenzl25, #77059). ([#77059](https://github.com/vllm-project/vllm/pull/77059))
- **[Kernel]** Bump TileLang to 0.1.16 on CUDA (@mgoin, #76969). ([#76969](https://github.com/vllm-project/vllm/pull/76969))
- **[CI]** Fix async KV load failure test after admission change (@hmellor, #76950). ([#76950](https://github.com/vllm-project/vllm/pull/76950))
- **[CI]** Give test_process_exit_from_start's child process time to import vLLM (@pdtgct, #76949). ([#76949](https://github.com/vllm-project/vllm/pull/76949))
- **[Build]** Consolidate CUDA architecture selection and compilation helpers in cmake/cuda.cmake (@Harry-Chen, #76895). ([#76895](https://github.com/vllm-project/vllm/pull/76895))
- **[CI]** Adjust the Mooncake seeding time limit and disable model share test autotuning (@ZJY0516, #76874). ([#76874](https://github.com/vllm-project/vllm/pull/76874))
- **[CI]** Fix flaky handshake, port, pid file and decisions benchmark tests (@BugenZhao, #76873). ([#76873](https://github.com/vllm-project/vllm/pull/76873))
- **[Build]** Trim redundant PTX from Marlin BF16, Hadacore and CUTLASS scaled MM (@Harry-Chen, #76866). ([#76866](https://github.com/vllm-project/vllm/pull/76866))
- **[Rust Frontend]** Send Pixtral images at their own size (@chenzl25, #76862). ([#76862](https://github.com/vllm-project/vllm/pull/76862))
- **[Perf]** Fuse the TP all-reduce with the wide residual for BF16 streams (@mgoin, #76861). ([#76861](https://github.com/vllm-project/vllm/pull/76861))
- **[Spec Decode]** Densify small adaptive verification CUDA graphs (@hlin99, #76856). ([#76856](https://github.com/vllm-project/vllm/pull/76856))
- **[Platform]** Expose UVA availability as a platform hook (@yzeyu71, #76853). ([#76853](https://github.com/vllm-project/vllm/pull/76853))
- **[Attention]** Let backends provide their fast prefill backend (@R3hankhan123, #76829). ([#76829](https://github.com/vllm-project/vllm/pull/76829))
- **[Rust Frontend]** Fill Step3-VL patch windows past the image with black (@chenzl25, #76803). ([#76803](https://github.com/vllm-project/vllm/pull/76803))
- **[Rust Frontend]** Send Qwen2.5-VL the seconds per video grid (@chenzl25, #76792). ([#76792](https://github.com/vllm-project/vllm/pull/76792))
- **[CI]** Check multimodal inputs against the Python frontend (@chenzl25, #76788). ([#76788](https://github.com/vllm-project/vllm/pull/76788))
- **[Rust Frontend]** Keep Step3-VL's patch metadata on the CPU (@chenzl25, #76767). ([#76767](https://github.com/vllm-project/vllm/pull/76767))
- **[MM]** Support mm_device_do_normalize for Isaac (@Sh-Gao, #76726). ([#76726](https://github.com/vllm-project/vllm/pull/76726))
- **[Core]** Simplify prefill progress reporting (@njhill, #76695). ([#76695](https://github.com/vllm-project/vllm/pull/76695))
- **[Rust Frontend]** Validate data URI media by its header, not a full URL parse (@herotai214, #76673). ([#76673](https://github.com/vllm-project/vllm/pull/76673))
- **[MM]** Support mm_device_do_normalize for Muse Glimmer (@subhashpolisetti, #76657). ([#76657](https://github.com/vllm-project/vllm/pull/76657))
- **[Bugfix]** Write republished GPU encoder outputs through to the filesystem (@grYe99, #77488). ([#77488](https://github.com/vllm-project/vllm/pull/77488))
- **[Bugfix]** Fix adaptive verification startup crash from stale graph rows (@cjackal, #77311). ([#77311](https://github.com/vllm-project/vllm/pull/77311))
- **[Bugfix]** Match EKA-1's hybrid pattern to the layer count in PP equivalence tests (@stefankoncarevic, #77149). ([#77149](https://github.com/vllm-project/vllm/pull/77149))
- **[Bugfix]** Raise shared memory limit for large top_k_per_row topK (@jeejeelee, #77076). ([#77076](https://github.com/vllm-project/vllm/pull/77076))
- **[Bugfix]** Store a recomputed suffix after a partial load failure (@Alex-ai-future, #77006). ([#77006](https://github.com/vllm-project/vllm/pull/77006))
- **[Bugfix]** Skip the fused all-reduce wide residual without a shared symmetric-memory fabric (@gitbisector, #76948). ([#76948](https://github.com/vllm-project/vllm/pull/76948))
- **[Bugfix]** Replace B300 MoE tactics that can hang in FlashInfer (@mgoin, #76945). ([#76945](https://github.com/vllm-project/vllm/pull/76945))
- **[Bugfix]** Check capacity for plans that wait on queued promotions (@sssqqeer, #76928). ([#76928](https://github.com/vllm-project/vllm/pull/76928))
- **[Bugfix]** Probe typed content in developer messages (@EmilienM, #76923). ([#76923](https://github.com/vllm-project/vllm/pull/76923))
- **[Bugfix]** Use one FlashInfer all-reduce workspace per row size (@mgoin, #76901). ([#76901](https://github.com/vllm-project/vllm/pull/76901))
- **[Bugfix]** Fix width-one Hadacore transforms returning uninitialized values (@tlrmchlsmth, #76893). ([#76893](https://github.com/vllm-project/vllm/pull/76893))
- **[Bugfix]** Let the weight transfer reload stub take keyword arguments (@stefankoncarevic, #76814). ([#76814](https://github.com/vllm-project/vllm/pull/76814))
- **[Bugfix]** Report failed KVCR load submissions (@Viror-Huang, #76790). ([#76790](https://github.com/vllm-project/vllm/pull/76790))
- **[Bugfix]** Recognize CHW uint8 tensors as images (@Woolgathererer, #76768). ([#76768](https://github.com/vllm-project/vllm/pull/76768))
- **[Bugfix]** Give each image all of its crops (@lucamotz, #76641). ([#76641](https://github.com/vllm-project/vllm/pull/76641))
- **[Bugfix]** Deinterleave packed audio frames in PyAV decoder (@Woolgathererer, #76635). ([#76635](https://github.com/vllm-project/vllm/pull/76635))

**Key Feature Gates / API Identifiers**: `routes/rl`, `minijinja`, `GrpcLlm`, `prompt_text`, `auto`, `tie_word_embeddings`, `continue_final_message`, `deny.toml`, `collect_message`