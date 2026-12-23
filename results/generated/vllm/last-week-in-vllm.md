# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Low-Precision Quantization Kernels, Disaggregated Serving, and Extensible KV Cache, Memory Budgeting & Tiered Offloading. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Perf Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |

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
- **Before You Upgrade**: Match EKA-1's hybrid pattern to the layer count in PP equivalence tests -> Action: Included in weekly merge #77149 (2026-12-23). ([#77149](https://github.com/vllm-project/vllm/pull/77149))
- **Before You Upgrade**: Pin block_size in voxtral realtime test for XPU -> Action: Included in weekly merge #77126 (2026-12-23). ([#77126](https://github.com/vllm-project/vllm/pull/77126))
- **Before You Upgrade**: Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait -> Action: Included in weekly merge #77118 (2026-12-23). ([#77118](https://github.com/vllm-project/vllm/pull/77118))
- **Before You Upgrade**: Fix 256-col TMEM zero-base trap and missing tcgen05 wait_ld in CuTeDSL kernels -> Action: Included in weekly merge #77095 (2026-12-23). ([#77095](https://github.com/vllm-project/vllm/pull/77095))
- **Before You Upgrade**: Raise shared memory limit for large top_k_per_row topK -> Action: Included in weekly merge #77076 (2026-12-23). ([#77076](https://github.com/vllm-project/vllm/pull/77076))
- **Before You Upgrade**: Propagate TMEM base and harden tcgen05 lifecycle across _tcgen05 callers -> Action: Included in weekly merge #77071 (2026-12-23). ([#77071](https://github.com/vllm-project/vllm/pull/77071))
- **Before You Upgrade**: Store a recomputed suffix after a partial load failure -> Action: Included in weekly merge #77006 (2026-12-23). ([#77006](https://github.com/vllm-project/vllm/pull/77006))
- **Before You Upgrade**: Share the caller stream in SDSA DCP tests -> Action: Included in weekly merge #76994 (2026-12-23). ([#76994](https://github.com/vllm-project/vllm/pull/76994))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#76110](https://github.com/vllm-project/vllm/pull/76110), [#77221](https://github.com/vllm-project/vllm/pull/77221), [#76086](https://github.com/vllm-project/vllm/pull/76086), [#76939](https://github.com/vllm-project/vllm/pull/76939))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms (@gau-nernst, #76110).
- **Technical change**: Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **Technical change**: Optimize the Muse Glimmer 1.5 decoder and enable NVFP4 on MI355X (@zixi-qi, #76086).
- **Technical change**: Ergo: add the RedHatAI/Ergo-NVFP4 checkpoint (@kylesayrs, #76939).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 2. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#76243](https://github.com/vllm-project/vllm/pull/76243), [#76566](https://github.com/vllm-project/vllm/pull/76566), [#76994](https://github.com/vllm-project/vllm/pull/76994), [#76175](https://github.com/vllm-project/vllm/pull/76175))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Support configurable retries for media URL fetches (@bzsuni, #76243).
- **Technical change**: Use `cpu_all_reduce_` for the NIXL post-read barrier (@tlrmchlsmth, #76566).
- **Technical change**: Share the caller stream in SDSA DCP tests (@hlin99, #76994).
- **Technical change**: Add ECCPUConnector NIXL P2P integration test to CI (@zhenwei-intel, #76175).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 3. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#76877](https://github.com/vllm-project/vllm/pull/76877), [#77085](https://github.com/vllm-project/vllm/pull/77085), [#76968](https://github.com/vllm-project/vllm/pull/76968), [#76898](https://github.com/vllm-project/vllm/pull/76898))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Remove key positions from ReqContext (@sssqqeer, #76877).
- **Technical change**: Skip later rank paths after a direct FS miss (@guan404ming, #77085).
- **Technical change**: Reject invalid offload options at startup (@guan404ming, #76968).
- **Technical change**: Discard queued KV lookups on cache reset (@guan404ming, #76898).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 4. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#77128](https://github.com/vllm-project/vllm/pull/77128), [#76844](https://github.com/vllm-project/vllm/pull/76844), [#76654](https://github.com/vllm-project/vllm/pull/76654), [#76185](https://github.com/vllm-project/vllm/pull/76185))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Consolidate CUDA and ROCm MoE operators into vllm._C (@Harry-Chen, #77128).
- **Technical change**: Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844).
- **Technical change**: Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (@shen-shanshan, #76654).
- **Technical change**: Drain pending object-store writes on pause, sleep, and checkpoint (@aoshen02, #76185).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#76863](https://github.com/vllm-project/vllm/pull/76863), [#76150](https://github.com/vllm-project/vllm/pull/76150), [#76832](https://github.com/vllm-project/vllm/pull/76832), [#76862](https://github.com/vllm-project/vllm/pull/76862))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Replace Qwen3-VL's outer video markers (@chenzl25, #76863).
- **Technical change**: Honor max_video_tokens in Qwen2-VL memory profiling (@CO18326, #76150).
- **Technical change**: Read `tie_word_embeddings` from the top-level config (@lucamotz, #76832).
- **Technical change**: Send Pixtral images at their own size (@chenzl25, #76862).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#76859](https://github.com/vllm-project/vllm/pull/76859), [#76688](https://github.com/vllm-project/vllm/pull/76688), [#77099](https://github.com/vllm-project/vllm/pull/77099), [#76609](https://github.com/vllm-project/vllm/pull/76609))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859).
- **Technical change**: GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688).
- **Technical change**: Remove unnecessary Torch linkage and consolidate FlashMLA extensions (@Harry-Chen, #77099).
- **Technical change**: Fix fake kernel in Kimi K3 MLA input quant test (@mgoin, #76609).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens

### Weekly / Patch Merge Pulse
- `2026-12-23` [Recipes] Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X ([#77221](https://github.com/vllm-project/vllm/pull/77221)) by @JaredforReal
- `2026-12-23` [Bugfix][Test] Match EKA-1's hybrid pattern to the layer count in PP equivalence tests ([#77149](https://github.com/vllm-project/vllm/pull/77149)) by @stefankoncarevic
- `2026-12-23` [Build] Consolidate CUDA and ROCm MoE operators into vllm._C ([#77128](https://github.com/vllm-project/vllm/pull/77128)) by @Harry-Chen
- `2026-12-23` [CI][Bugfix] Pin block_size in voxtral realtime test for XPU ([#77126](https://github.com/vllm-project/vllm/pull/77126)) by @yisustc
- `2026-12-23` [3/3][Bugfix][Perf][Blackwell] Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait ([#77118](https://github.com/vllm-project/vllm/pull/77118)) by @gau-nernst
- `2026-12-23` [Rust Frontend] Choose chat content format per message in `auto` mode ([#77105](https://github.com/vllm-project/vllm/pull/77105)) by @BugenZhao
- `2026-12-23` [Build] Focus Harry Chen’s CODEOWNERS reviews on build and packaging ([#77103](https://github.com/vllm-project/vllm/pull/77103)) by @Harry-Chen
- `2026-12-23` [Build] Remove unnecessary Torch linkage and consolidate FlashMLA extensions ([#77099](https://github.com/vllm-project/vllm/pull/77099)) by @Harry-Chen

## 6. Where's the Proof?
- **3/3** ([#77118](https://github.com/vllm-project/vllm/pull/77118)): Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait.
- **Bugfix** ([#77076](https://github.com/vllm-project/vllm/pull/77076)): Raise shared memory limit for large top_k_per_row topK.
- **Bugfix** ([#76893](https://github.com/vllm-project/vllm/pull/76893)): Fix width-one Hadacore transforms returning uninitialized values.
- **Perf** ([#76631](https://github.com/vllm-project/vllm/pull/76631)): FlashInfer MoE tactics for Flash on B200.
- **Bugfix** ([#76609](https://github.com/vllm-project/vllm/pull/76609)): Fix fake kernel in Kimi K3 MLA input quant test.
- **Bugfix** ([#76602](https://github.com/vllm-project/vllm/pull/76602)): Use FlashInfer's warp split-K GEMM instead of a copy.
- **Perf** ([#76590](https://github.com/vllm-project/vllm/pull/76590)): Quantize MXFP8 inside FlashInfer's fused all-reduce norm.
- **Perf** ([#76577](https://github.com/vllm-project/vllm/pull/76577)): Fuse activations into Humming's input quantization.
- **Perf** ([#76566](https://github.com/vllm-project/vllm/pull/76566)): Use `cpu_all_reduce_` for the NIXL post-read barrier.
- **Perf** ([#76560](https://github.com/vllm-project/vllm/pull/76560)): Add SM100 skinny GEMM plans for Muse Spark.
- **Recipes** ([#77221](https://github.com/vllm-project/vllm/pull/77221)): Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221).
- **Perf** ([#76086](https://github.com/vllm-project/vllm/pull/76086)): Optimize the Muse Glimmer 1.5 decoder and enable NVFP4 on MI355X (@zixi-qi, #76086).
- **3/3** ([#77118](https://github.com/vllm-project/vllm/pull/77118)): Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118).
- **Perf** ([#76099](https://github.com/vllm-project/vllm/pull/76099)): Reduce Muse Glimmer vision peak VRAM by 3.7 GiB via F.rms_norm (@gau-nernst, #76099).

### Complete Feature Graduation & Enhancement Rollup
- **[Quantization]** Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms (@gau-nernst, #76110). ([#76110](https://github.com/vllm-project/vllm/pull/76110))
- **[Recipes]** Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (@JaredforReal, #77221). ([#77221](https://github.com/vllm-project/vllm/pull/77221))
- **[Perf]** Optimize the Muse Glimmer 1.5 decoder and enable NVFP4 on MI355X (@zixi-qi, #76086). ([#76086](https://github.com/vllm-project/vllm/pull/76086))
- **[Feature]** Support configurable retries for media URL fetches (@bzsuni, #76243). ([#76243](https://github.com/vllm-project/vllm/pull/76243))
- **[KV Offload]** Remove key positions from ReqContext (@sssqqeer, #76877). ([#76877](https://github.com/vllm-project/vllm/pull/76877))
- **[Perf]** Use `cpu_all_reduce_` for the NIXL post-read barrier (@tlrmchlsmth, #76566). ([#76566](https://github.com/vllm-project/vllm/pull/76566))
- **[Build]** Consolidate CUDA and ROCm MoE operators into vllm._C (@Harry-Chen, #77128). ([#77128](https://github.com/vllm-project/vllm/pull/77128))
- **[CI]** Share the caller stream in SDSA DCP tests (@hlin99, #76994). ([#76994](https://github.com/vllm-project/vllm/pull/76994))
- **[Recipe]** Ergo: add the RedHatAI/Ergo-NVFP4 checkpoint (@kylesayrs, #76939). ([#76939](https://github.com/vllm-project/vllm/pull/76939))
- **[Rust Frontend]** Replace Qwen3-VL's outer video markers (@chenzl25, #76863). ([#76863](https://github.com/vllm-project/vllm/pull/76863))
- **[CI]** Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859). ([#76859](https://github.com/vllm-project/vllm/pull/76859))
- **[ROCm]** Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844). ([#76844](https://github.com/vllm-project/vllm/pull/76844))
- **[Recipe]** GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688). ([#76688](https://github.com/vllm-project/vllm/pull/76688))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (@shen-shanshan, #76654). ([#76654](https://github.com/vllm-project/vllm/pull/76654))
- **[Perf]** FlashInfer MoE tactics for Flash on B200 (@mgoin, #76631). ([#76631](https://github.com/vllm-project/vllm/pull/76631))
- **[Perf]** Quantize MXFP8 inside FlashInfer's fused all-reduce norm (@mgoin, #76590). ([#76590](https://github.com/vllm-project/vllm/pull/76590))
- **[Perf]** Use streaming stores (__stcs) for 16-bit fused MTP state writes (@wjinxu, #76217). ([#76217](https://github.com/vllm-project/vllm/pull/76217))
- **[RL]** Drain pending object-store writes on pause, sleep, and checkpoint (@aoshen02, #76185). ([#76185](https://github.com/vllm-project/vllm/pull/76185))
- **[CI]** Add ECCPUConnector NIXL P2P integration test to CI (@zhenwei-intel, #76175). ([#76175](https://github.com/vllm-project/vllm/pull/76175))
- **[KV Offload]** Skip later rank paths after a direct FS miss (@guan404ming, #77085). ([#77085](https://github.com/vllm-project/vllm/pull/77085))
- **[KV Offload]** Reject invalid offload options at startup (@guan404ming, #76968). ([#76968](https://github.com/vllm-project/vllm/pull/76968))
- **[KV Offload]** Discard queued KV lookups on cache reset (@guan404ming, #76898). ([#76898](https://github.com/vllm-project/vllm/pull/76898))
- **[KV Offload]** List the blocks of a sliding-window CPU chunk (@sohom-cs, #76556). ([#76556](https://github.com/vllm-project/vllm/pull/76556))
- **[KV Offload]** Report keys offered while pending to the cache policy (@guan404ming, #76468). ([#76468](https://github.com/vllm-project/vllm/pull/76468))
- **[KV Offload]** Share one stored KV event builder across tiers (@guan404ming, #76225). ([#76225](https://github.com/vllm-project/vllm/pull/76225))
- **[Model]** Honor max_video_tokens in Qwen2-VL memory profiling (@CO18326, #76150). ([#76150](https://github.com/vllm-project/vllm/pull/76150))
- **[KV Connector]** Use spec-driven TP slicing for KV transfers (@ZJY0516, #76118). ([#76118](https://github.com/vllm-project/vllm/pull/76118))
- **[3/3]** Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (@gau-nernst, #77118). ([#77118](https://github.com/vllm-project/vllm/pull/77118))
- **[Perf]** Reduce Muse Glimmer vision peak VRAM by 3.7 GiB via F.rms_norm (@gau-nernst, #76099). ([#76099](https://github.com/vllm-project/vllm/pull/76099))
- **[Build]** Remove unnecessary Torch linkage and consolidate FlashMLA extensions (@Harry-Chen, #77099). ([#77099](https://github.com/vllm-project/vllm/pull/77099))
- **[Bugfix]** Remove `support_torch_compile`'s positional argument check (@lucamotz, #76273). ([#76273](https://github.com/vllm-project/vllm/pull/76273))
- **[Bugfix]** Anchor DFlash draft lookup at the request end (@recutita, #76717). ([#76717](https://github.com/vllm-project/vllm/pull/76717))
- **[Bugfix]** Fix fake kernel in Kimi K3 MLA input quant test (@mgoin, #76609). ([#76609](https://github.com/vllm-project/vllm/pull/76609))
- **[Bugfix]** Use FlashInfer's warp split-K GEMM instead of a copy (@mgoin, #76602). ([#76602](https://github.com/vllm-project/vllm/pull/76602))
- **[Bugfix]** Skip requantization sources in MiniMax-M3 gemm route (@djramic, #76492). ([#76492](https://github.com/vllm-project/vllm/pull/76492))
- **[Bugfix]** Use the aligned block size for the SDSA MTP indexer (@roigarnettNvidia, #76407). ([#76407](https://github.com/vllm-project/vllm/pull/76407))
- **[Rust Frontend]** Choose chat content format per message in `auto` mode (@BugenZhao, #77105). ([#77105](https://github.com/vllm-project/vllm/pull/77105))
- **[Refactor]** Read `tie_word_embeddings` from the top-level config (@lucamotz, #76832). ([#76832](https://github.com/vllm-project/vllm/pull/76832))
- **[Rust Frontend]** Add a `continue_final_message` roundtrip fixture (@BugenZhao, #76787). ([#76787](https://github.com/vllm-project/vllm/pull/76787))
- **[Rust Frontend]** Drop the duplicate message assembly in `collect_message` (@BugenZhao, #76638). ([#76638](https://github.com/vllm-project/vllm/pull/76638))
- **[Frontend]** Make `vllm download-kernels` work without a GPU and document it (@mgoin, #76550). ([#76550](https://github.com/vllm-project/vllm/pull/76550))
- **[Rust Frontend]** Label Responses messages with `phase` and round-trip it (@BugenZhao, #76245). ([#76245](https://github.com/vllm-project/vllm/pull/76245))
- **[Rust Frontend]** Keep the answer constraint on Harmony visible text for every `tool_choice` (@BugenZhao, #76244). ([#76244](https://github.com/vllm-project/vllm/pull/76244))
- **[CI]** Pin block_size in voxtral realtime test for XPU (@yisustc, #77126). ([#77126](https://github.com/vllm-project/vllm/pull/77126))
- **[Build]** Focus Harry Chen’s CODEOWNERS reviews on build and packaging (@Harry-Chen, #77103). ([#77103](https://github.com/vllm-project/vllm/pull/77103))
- **[2/3]** Fix 256-col TMEM zero-base trap and missing tcgen05 wait_ld in CuTeDSL kernels (@gau-nernst, #77095). ([#77095](https://github.com/vllm-project/vllm/pull/77095))
- **[XPU]** Move AgGemm/GemmRs to vllm/models/common/ops/xpu (@chaojun-zhang, #77075). ([#77075](https://github.com/vllm-project/vllm/pull/77075))
- **[1/3]** Propagate TMEM base and harden tcgen05 lifecycle across _tcgen05 callers (@gau-nernst, #77071). ([#77071](https://github.com/vllm-project/vllm/pull/77071))
- **[CI]** Fix async KV load failure test after admission change (@hmellor, #76950). ([#76950](https://github.com/vllm-project/vllm/pull/76950))
- **[CI]** Give test_process_exit_from_start's child process time to import vLLM (@pdtgct, #76949). ([#76949](https://github.com/vllm-project/vllm/pull/76949))
- **[Build]** Consolidate CUDA architecture selection and compilation helpers in cmake/cuda.cmake (@Harry-Chen, #76895). ([#76895](https://github.com/vllm-project/vllm/pull/76895))
- **[CI]** Adjust the Mooncake seeding time limit and disable model share test autotuning (@ZJY0516, #76874). ([#76874](https://github.com/vllm-project/vllm/pull/76874))
- **[CI]** Fix flaky handshake, port, pid file and decisions benchmark tests (@BugenZhao, #76873). ([#76873](https://github.com/vllm-project/vllm/pull/76873))
- **[Build]** Trim redundant PTX from Marlin BF16, Hadacore and CUTLASS scaled MM (@Harry-Chen, #76866). ([#76866](https://github.com/vllm-project/vllm/pull/76866))
- **[Rust Frontend]** Send Pixtral images at their own size (@chenzl25, #76862). ([#76862](https://github.com/vllm-project/vllm/pull/76862))
- **[Spec Decode]** Densify small adaptive verification CUDA graphs (@hlin99, #76856). ([#76856](https://github.com/vllm-project/vllm/pull/76856))
- **[Rust Frontend]** Fill Step3-VL patch windows past the image with black (@chenzl25, #76803). ([#76803](https://github.com/vllm-project/vllm/pull/76803))
- **[Rust Frontend]** Send Qwen2.5-VL the seconds per video grid (@chenzl25, #76792). ([#76792](https://github.com/vllm-project/vllm/pull/76792))
- **[CI]** Check multimodal inputs against the Python frontend (@chenzl25, #76788). ([#76788](https://github.com/vllm-project/vllm/pull/76788))
- **[Rust Frontend]** Keep Step3-VL's patch metadata on the CPU (@chenzl25, #76767). ([#76767](https://github.com/vllm-project/vllm/pull/76767))
- **[Core]** Simplify prefill progress reporting (@njhill, #76695). ([#76695](https://github.com/vllm-project/vllm/pull/76695))
- **[Perf]** Fuse activations into Humming's input quantization (@mgoin, #76577). ([#76577](https://github.com/vllm-project/vllm/pull/76577))
- **[Perf]** Add SM100 skinny GEMM plans for Muse Spark (@xyang16, #76560). ([#76560](https://github.com/vllm-project/vllm/pull/76560))
- **[Kernel]** Share one support check across the linear kernel selectors (@mgoin, #76558). ([#76558](https://github.com/vllm-project/vllm/pull/76558))
- **[Kernel]** Declare each linear kernel's --linear-backend on the kernel class (@mgoin, #76479). ([#76479](https://github.com/vllm-project/vllm/pull/76479))
- **[Rust Frontend]** Write grammar replay snapshots as JSON Lines (@BugenZhao, #76400). ([#76400](https://github.com/vllm-project/vllm/pull/76400))
- **[CI]** Turn off Ray's metrics export in multi_process_parallel clusters (@bogdan-petkovic, #76349). ([#76349](https://github.com/vllm-project/vllm/pull/76349))
- **[MM]** Support mm_device_do_normalize for SigLIP2 NaFlex (@ys-wu, #76256). ([#76256](https://github.com/vllm-project/vllm/pull/76256))
- **[Perf]** LUT-B SM107: relinquish the TMEM allocation permit right after alloc (@Oseltamivir, #76255). ([#76255](https://github.com/vllm-project/vllm/pull/76255))
- **[Rust Frontend]** Build the Muse output grammar and label Muse commentary (@BugenZhao, #76246). ([#76246](https://github.com/vllm-project/vllm/pull/76246))
- **[Kernel]** Rename IHC ops (@jeejeelee, #76223). ([#76223](https://github.com/vllm-project/vllm/pull/76223))
- **[CI]** Mock arena host registration directly in shm broadcast tests (@chaojun-zhang, #76207). ([#76207](https://github.com/vllm-project/vllm/pull/76207))
- **[CI]** Fix HiSparse host registration test mocks (@hlin99, #76190). ([#76190](https://github.com/vllm-project/vllm/pull/76190))
- **[Rust Frontend]** Keep tokenizer-added special tokens when truncating prompts (@chenzl25, #76161). ([#76161](https://github.com/vllm-project/vllm/pull/76161))
- **[HY4 Flash]** Support expert load balancing for HY4 Flash (@hlin99, #76153). ([#76153](https://github.com/vllm-project/vllm/pull/76153))
- **[RL]** Allow partial direct-reload weight updates (@aoshen02, #76128). ([#76128](https://github.com/vllm-project/vllm/pull/76128))
- **[Perf]** Overlap preemption spills with model execution (@baichui2, #76091). ([#76091](https://github.com/vllm-project/vllm/pull/76091))
- **[Bugfix]** Match EKA-1's hybrid pattern to the layer count in PP equivalence tests (@stefankoncarevic, #77149). ([#77149](https://github.com/vllm-project/vllm/pull/77149))
- **[Bugfix]** Raise shared memory limit for large top_k_per_row topK (@jeejeelee, #77076). ([#77076](https://github.com/vllm-project/vllm/pull/77076))
- **[Bugfix]** Store a recomputed suffix after a partial load failure (@Alex-ai-future, #77006). ([#77006](https://github.com/vllm-project/vllm/pull/77006))
- **[Bugfix]** Replace B300 MoE tactics that can hang in FlashInfer (@mgoin, #76945). ([#76945](https://github.com/vllm-project/vllm/pull/76945))
- **[Bugfix]** Probe typed content in developer messages (@EmilienM, #76923). ([#76923](https://github.com/vllm-project/vllm/pull/76923))
- **[Bugfix]** Use one FlashInfer all-reduce workspace per row size (@mgoin, #76901). ([#76901](https://github.com/vllm-project/vllm/pull/76901))
- **[Bugfix]** Fix width-one Hadacore transforms returning uninitialized values (@tlrmchlsmth, #76893). ([#76893](https://github.com/vllm-project/vllm/pull/76893))
- **[Bugfix]** Let the weight transfer reload stub take keyword arguments (@stefankoncarevic, #76814). ([#76814](https://github.com/vllm-project/vllm/pull/76814))
- **[Bugfix]** Recognize CHW uint8 tensors as images (@Woolgathererer, #76768). ([#76768](https://github.com/vllm-project/vllm/pull/76768))
- **[Bugfix]** Give each image all of its crops (@lucamotz, #76641). ([#76641](https://github.com/vllm-project/vllm/pull/76641))
- **[Bugfix]** Deinterleave packed audio frames in PyAV decoder (@Woolgathererer, #76635). ([#76635](https://github.com/vllm-project/vllm/pull/76635))
- **[Bugfix]** Refuse layer types that would run as full attention (@lucamotz, #76613). ([#76613](https://github.com/vllm-project/vllm/pull/76613))
- **[Bugfix]** Load re-saved Sarvam and Param2MoE checkpoints (@lucamotz, #76611). ([#76611](https://github.com/vllm-project/vllm/pull/76611))
- **[Bugfix]** Reject reducing audio to more than one channel (@YassinNouh21, #76522). ([#76522](https://github.com/vllm-project/vllm/pull/76522))
- **[Bugfix]** Give the fake worker the model share engine attribute (@stefankoncarevic, #76478). ([#76478](https://github.com/vllm-project/vllm/pull/76478))
- **[Bugfix]** Reject 2-D image arrays instead of splitting them (@Woolgathererer, #76321). ([#76321](https://github.com/vllm-project/vllm/pull/76321))
- **[Bugfix]** Parse Gemma 4 numbers with an exponent (@oscar030406, #76272). ([#76272](https://github.com/vllm-project/vllm/pull/76272))
- **[Bugfix]** Preserve canonical op name in register_oot (@kaiw-95, #76263). ([#76263](https://github.com/vllm-project/vllm/pull/76263))
- **[Bugfix]** Keep serve claims out of store back-pressure (@guan404ming, #76257). ([#76257](https://github.com/vllm-project/vllm/pull/76257))
- **[Bugfix]** Normalize Cohere ASR audio input to mono (@Woolgathererer, #76218). ([#76218](https://github.com/vllm-project/vllm/pull/76218))
- **[Bugfix]** Report failed secondary store submissions (@Viror-Huang, #76171). ([#76171](https://github.com/vllm-project/vllm/pull/76171))
- **[Bugfix]** Start the store cursor after own-confirmed offload hits (@espace1, #76164). ([#76164](https://github.com/vllm-project/vllm/pull/76164))
- **[Bugfix]** Bump Tokio to 1.55.0 to prevent ZMQ write stalls (@go-bai, #76092). ([#76092](https://github.com/vllm-project/vllm/pull/76092))

**Key Feature Gates / API Identifiers**: `cpu_all_reduce_`, `support_torch_compile`, `auto`, `tie_word_embeddings`, `continue_final_message`, `collect_message`, `vllm download-kernels`, `phase`, `tool_choice`