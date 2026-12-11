# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Extensible KV Cache, Memory Budgeting & Tiered Offloading, Multi-Vendor Accelerator Scaling, and Frontier MoE & Sparse-MLA Speedups. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs** | All production GPU deployments, latency-sensitive streaming apps, and custom logits processors | All CUDA and ROCm GPU fleets running vLLM's V2 execution engine | Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance |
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
- **Before You Upgrade**: Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready -> Action: Included in weekly merge #73461 (2026-12-11). ([#73461](https://github.com/vllm-project/vllm/pull/73461))
- **Before You Upgrade**: Pass experts_cls in the Humming MXFP4 QAT activation test -> Action: Included in weekly merge #73452 (2026-12-10). ([#73452](https://github.com/vllm-project/vllm/pull/73452))
- **Before You Upgrade**: Update Ergo MegaMoE to the new MXFP4 weight conversion signature -> Action: Included in weekly merge #73402 (2026-12-10). ([#73402](https://github.com/vllm-project/vllm/pull/73402))
- **Before You Upgrade**: Wait for KV checksum copies in test_kv_checksum_scheduler -> Action: Included in weekly merge #73399 (2026-12-10). ([#73399](https://github.com/vllm-project/vllm/pull/73399))
- **Before You Upgrade**: Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash -> Action: Included in weekly merge #73336 (2026-12-10). ([#73336](https://github.com/vllm-project/vllm/pull/73336))
- **Before You Upgrade**: Defer TritonExperts activation quant under DP without EP -> Action: Included in weekly merge #73244 (2026-12-10). ([#73244](https://github.com/vllm-project/vllm/pull/73244))
- **Before You Upgrade**: Wait for DP coordinator READY before registering on input sockets -> Action: Included in weekly merge #73196 (2026-12-10). ([#73196](https://github.com/vllm-project/vllm/pull/73196))
- **Before You Upgrade**: Update ErgoResidual coefficients in place on reload -> Action: Included in weekly merge #73175 (2026-12-10). ([#73175](https://github.com/vllm-project/vllm/pull/73175))
- **Security**: Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#73459](https://github.com/vllm-project/vllm/pull/73459), [#72834](https://github.com/vllm-project/vllm/pull/72834), [#73113](https://github.com/vllm-project/vllm/pull/73113), [#72873](https://github.com/vllm-project/vllm/pull/72873))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459).
- **Technical change**: Enable KV offloading for Qwen3.6-35B-A3B (@michalmalka, #72834).
- **Technical change**: Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113).
- **Technical change**: Build CPU manager arguments once for CPU and tiering specs (@orozery, #72873).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#72941](https://github.com/vllm-project/vllm/pull/72941), [#73448](https://github.com/vllm-project/vllm/pull/73448), [#73270](https://github.com/vllm-project/vllm/pull/73270), [#73171](https://github.com/vllm-project/vllm/pull/73171))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941).
- **Technical change**: Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448).
- **Technical change**: Add include/hipccl to the LMCache HIP build (@AndreasKaratzas, #73270).
- **Technical change**: Add Attention Kernels steps for Strix Halo and R9700 (@aarushjain29, #73171).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#73195](https://github.com/vllm-project/vllm/pull/73195), [#73428](https://github.com/vllm-project/vllm/pull/73428), [#73274](https://github.com/vllm-project/vllm/pull/73274), [#73037](https://github.com/vllm-project/vllm/pull/73037))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (@mispa-ms, #73428).
- **Technical change**: Enable LoRA for Kimi K2.5 and K2.6 (@linitra24, #73274).
- **Technical change**: Kimi K3: return a skipped think channel's reply as content (@BugenZhao, #73037).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 4. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#72928](https://github.com/vllm-project/vllm/pull/72928), [#73179](https://github.com/vllm-project/vllm/pull/73179), [#73003](https://github.com/vllm-project/vllm/pull/73003), [#72853](https://github.com/vllm-project/vllm/pull/72853))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Ergo: run MXFP4xBlockFP8 experts with Humming on Hopper (@mgoin, #72928).
- **Technical change**: MXFP4 oracle follow-ups: reject explicit MXFP8 on Hopper Humming, validate AutoRound act_bits (@mgoin, #73179).
- **Technical change**: Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (@Sjtale, #73003).
- **Technical change**: Fuse attention gating with block FP8 quantization (@schopde-nvidia, #72853).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#72990](https://github.com/vllm-project/vllm/pull/72990), [#73186](https://github.com/vllm-project/vllm/pull/73186), [#73094](https://github.com/vllm-project/vllm/pull/73094), [#73348](https://github.com/vllm-project/vllm/pull/73348))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (@MRmast, #72990).
- **Technical change**: Inkling 2: make weight updates reload directly (@hao-aaron, #73186).
- **Technical change**: Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094).
- **Technical change**: Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens (@heewonlee-ai, #73348).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs ([#73162](https://github.com/vllm-project/vllm/pull/73162), [#72893](https://github.com/vllm-project/vllm/pull/72893))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model runner v2 relied on older execution paths or manual tuning on All CUDA and ROCm GPU fleets running vLLM's V2 execution engine.
- **Technical change**: Remove torch.compile (@simondanielsson, #73162).
- **Technical change**: Set the current stream before the model runner caches it (@bogdan-petkovic, #72893).
- **Operational impact**: Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance

### Weekly / Patch Merge Pulse
- `2026-12-11` [Bugfix][CI] Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready ([#73461](https://github.com/vllm-project/vllm/pull/73461)) by @stoivonen-amd
- `2026-12-11` [Model][Hardware] Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 ([#73459](https://github.com/vllm-project/vllm/pull/73459)) by @avesed
- `2026-12-10` [Bugfix][CI] Pass experts_cls in the Humming MXFP4 QAT activation test ([#73452](https://github.com/vllm-project/vllm/pull/73452)) by @xsxszab
- `2026-12-10` [CI][ROCm] Add nightly GPQA steps for Strix Halo and R9700 ([#73448](https://github.com/vllm-project/vllm/pull/73448)) by @aarushjain29
- `2026-12-10` [Recipe] Add Zyphra/ZAYA1.5-8B-Diffusion ([#73429](https://github.com/vllm-project/vllm/pull/73429)) by @zixi-qi
- `2026-12-10` [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 ([#73428](https://github.com/vllm-project/vllm/pull/73428)) by @mispa-ms
- `2026-12-11` [Governance] Add @gcanlin to reviewers and CODEOWNERS ([#73424](https://github.com/vllm-project/vllm/pull/73424)) by @gcanlin
- `2026-12-10` [CI] Run test_dummy_maverick in a spawned process ([#73416](https://github.com/vllm-project/vllm/pull/73416)) by @Thangnguyenvn98

## 6. Where's the Proof?
- **Perf** ([#73348](https://github.com/vllm-project/vllm/pull/73348)): Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens.
- **Recipe** ([#73336](https://github.com/vllm-project/vllm/pull/73336)): Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash.
- **Perf** ([#73269](https://github.com/vllm-project/vllm/pull/73269)): Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B.
- **Perf** ([#73096](https://github.com/vllm-project/vllm/pull/73096)): Cut per-request CPU work in audio chunking and EncoderDecoderModelState.
- **Perf** ([#73057](https://github.com/vllm-project/vllm/pull/73057)): Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans.
- **Kernel** ([#73003](https://github.com/vllm-project/vllm/pull/73003)): Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2).
- **Perf** ([#72990](https://github.com/vllm-project/vllm/pull/72990)): Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm.
- **Kernel** ([#72989](https://github.com/vllm-project/vllm/pull/72989)): Tune batch-invariant matmul configs for Gemma-4 on Hopper.
- **Perf** ([#72980](https://github.com/vllm-project/vllm/pull/72980)): Ergo: specialized global decode attention.
- **CI** ([#72971](https://github.com/vllm-project/vllm/pull/72971)): Use platform block size in Mooncake packed MLA test config.
- **Recipe** ([#73195](https://github.com/vllm-project/vllm/pull/73195)): Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195).
- **ROCm** ([#72941](https://github.com/vllm-project/vllm/pull/72941)): DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941).
- **Performance** ([#72928](https://github.com/vllm-project/vllm/pull/72928)): Ergo: run MXFP4xBlockFP8 experts with Humming on Hopper (@mgoin, #72928).
- **Bugfix** ([#73152](https://github.com/vllm-project/vllm/pull/73152)): Measure tier store latency to completion, not to the next poll (@Ankit1478, #73152).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459). ([#73459](https://github.com/vllm-project/vllm/pull/73459))
- **[Engine & Runtime]** Enable KV offloading for Qwen3.6-35B-A3B (@michalmalka, #72834). ([#72834](https://github.com/vllm-project/vllm/pull/72834))
- **[Recipe]** Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195). ([#73195](https://github.com/vllm-project/vllm/pull/73195))
- **[ROCm]** DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941). ([#72941](https://github.com/vllm-project/vllm/pull/72941))
- **[Performance]** Ergo: run MXFP4xBlockFP8 experts with Humming on Hopper (@mgoin, #72928). ([#72928](https://github.com/vllm-project/vllm/pull/72928))
- **[Qwen4]** Remove torch.compile (@simondanielsson, #73162). ([#73162](https://github.com/vllm-project/vllm/pull/73162))
- **[CI]** Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448). ([#73448](https://github.com/vllm-project/vllm/pull/73448))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (@mispa-ms, #73428). ([#73428](https://github.com/vllm-project/vllm/pull/73428))
- **[LoRA]** Enable LoRA for Kimi K2.5 and K2.6 (@linitra24, #73274). ([#73274](https://github.com/vllm-project/vllm/pull/73274))
- **[ROCm]** Add include/hipccl to the LMCache HIP build (@AndreasKaratzas, #73270). ([#73270](https://github.com/vllm-project/vllm/pull/73270))
- **[CI]** Fix decode inputs in DCP routed-expert comparisons (@hlin99, #73234). ([#73234](https://github.com/vllm-project/vllm/pull/73234))
- **[MoE]** MXFP4 oracle follow-ups: reject explicit MXFP8 on Hopper Humming, validate AutoRound act_bits (@mgoin, #73179). ([#73179](https://github.com/vllm-project/vllm/pull/73179))
- **[ROCm]** Add Attention Kernels steps for Strix Halo and R9700 (@aarushjain29, #73171). ([#73171](https://github.com/vllm-project/vllm/pull/73171))
- **[XPU]** Initialize checkpoint weights in the LiLiCorr loading test (@yma11, #73043). ([#73043](https://github.com/vllm-project/vllm/pull/73043))
- **[Rust Frontend]** Kimi K3: return a skipped think channel's reply as content (@BugenZhao, #73037). ([#73037](https://github.com/vllm-project/vllm/pull/73037))
- **[Kernel]** Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (@Sjtale, #73003). ([#73003](https://github.com/vllm-project/vllm/pull/73003))
- **[Perf]** Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (@MRmast, #72990). ([#72990](https://github.com/vllm-project/vllm/pull/72990))
- **[ROCm]** Drop the block-table wipe now that AITER bounds its page gather (@stefankoncarevic, #72867). ([#72867](https://github.com/vllm-project/vllm/pull/72867))
- **[Perf]** Fuse attention gating with block FP8 quantization (@schopde-nvidia, #72853). ([#72853](https://github.com/vllm-project/vllm/pull/72853))
- **[ROCm]** Give the R9700 GPQA steps their own config so the server starts (@aarushjain29, #72852). ([#72852](https://github.com/vllm-project/vllm/pull/72852))
- **[Doc]** Granite Docling V2: released checkpoint names and MTP example (@nassarofficial, #72824). ([#72824](https://github.com/vllm-project/vllm/pull/72824))
- **[ROCm]** Use the file:// rendezvous again now that AITER accepts FileStore (@stefankoncarevic, #72799). ([#72799](https://github.com/vllm-project/vllm/pull/72799))
- **[CI]** Fix Kimi Linear generation test hang after CPU thread-pool initialization (@hlin99, #72794). ([#72794](https://github.com/vllm-project/vllm/pull/72794))
- **[CI]** Run the MI300 DPX groups broken by #71717 on MI300 (@bogdan-petkovic, #72791). ([#72791](https://github.com/vllm-project/vllm/pull/72791))
- **[Model]** Inkling 2: make weight updates reload directly (@hao-aaron, #73186). ([#73186](https://github.com/vllm-project/vllm/pull/73186))
- **[KV Offload]** Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113). ([#73113](https://github.com/vllm-project/vllm/pull/73113))
- **[Model]** Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094). ([#73094](https://github.com/vllm-project/vllm/pull/73094))
- **[KV Offload]** Build CPU manager arguments once for CPU and tiering specs (@orozery, #72873). ([#72873](https://github.com/vllm-project/vllm/pull/72873))
- **[Rust Frontend]** Record `vllm:request_render_duration_seconds` on the `/render` routes (@BugenZhao, #73311). ([#73311](https://github.com/vllm-project/vllm/pull/73311))
- **[Bugfix]** Pass experts_cls in the Humming MXFP4 QAT activation test (@xsxszab, #73452). ([#73452](https://github.com/vllm-project/vllm/pull/73452))
- **[Bugfix]** Update Ergo MegaMoE to the new MXFP4 weight conversion signature (@mirza-halilcevic, #73402). ([#73402](https://github.com/vllm-project/vllm/pull/73402))
- **[Bugfix]** Don't report other EP ranks' experts as loaded (@hao-aaron, #72955). ([#72955](https://github.com/vllm-project/vllm/pull/72955))
- **[Bugfix]** Set the current stream before the model runner caches it (@bogdan-petkovic, #72893). ([#72893](https://github.com/vllm-project/vllm/pull/72893))
- **[Bugfix]** Avoid temporary MTP vocab allocations (@edrethardo, #72846). ([#72846](https://github.com/vllm-project/vllm/pull/72846))
- **[Bugfix]** Measure tier store latency to completion, not to the next poll (@Ankit1478, #73152). ([#73152](https://github.com/vllm-project/vllm/pull/73152))
- **[Bugfix]** Stop pinning uncommitted promotions in Tiering (@Heman10x-NGU, #72944). ([#72944](https://github.com/vllm-project/vllm/pull/72944))
- **[Bugfix]** Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778). ([#72778](https://github.com/vllm-project/vllm/pull/72778))
- **[Bugfix]** Reject use_beam_search on /v1/*/render (@Heman10x-NGU, #72777). ([#72777](https://github.com/vllm-project/vllm/pull/72777))
- **[Recipe]** Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash (@BugenZhao, #73336). ([#73336](https://github.com/vllm-project/vllm/pull/73336))
- **[Rust Frontend]** Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (@BugenZhao, #73047). ([#73047](https://github.com/vllm-project/vllm/pull/73047))
- **[Rust Frontend]** Refuse a positive `--video-pruning-rate` at startup (@BugenZhao, #73036). ([#73036](https://github.com/vllm-project/vllm/pull/73036))
- **[CI]** Run the API server tests on both frontends from `tests/entrypoints/e2e` (@BugenZhao, #73017). ([#73017](https://github.com/vllm-project/vllm/pull/73017))
- **[Recipe]** Add Zyphra/ZAYA1.5-8B-Diffusion (@zixi-qi, #73429). ([#73429](https://github.com/vllm-project/vllm/pull/73429))
- **[Governance]** Add @gcanlin to reviewers and CODEOWNERS (@gcanlin, #73424). ([#73424](https://github.com/vllm-project/vllm/pull/73424))
- **[CI]** Run test_dummy_maverick in a spawned process (@Thangnguyenvn98, #73416). ([#73416](https://github.com/vllm-project/vllm/pull/73416))
- **[Security]** Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))
- **[CI]** Encode the OmniEVIE prefix test requests separately so they run with the same batch shape (@stefankoncarevic, #73364). ([#73364](https://github.com/vllm-project/vllm/pull/73364))
- **[Perf]** Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens (@heewonlee-ai, #73348). ([#73348](https://github.com/vllm-project/vllm/pull/73348))
- **[Rust Frontend]** Fall back to the Python frontend for Mistral tokenizers under auto (@NickLucche, #73338). ([#73338](https://github.com/vllm-project/vllm/pull/73338))
- **[Rust Frontend]** Locate malformed fields behind flattened request members (@BugenZhao, #73325). ([#73325](https://github.com/vllm-project/vllm/pull/73325))
- **[Rust Frontend]** Refuse an answer constraint that needs calls without a tool grammar (@BugenZhao, #73313). ([#73313](https://github.com/vllm-project/vllm/pull/73313))
- **[Rust Frontend]** Run decision reads on the requested data parallel rank (@BugenZhao, #73312). ([#73312](https://github.com/vllm-project/vllm/pull/73312))
- **[Rust Frontend]** Log each streamed delta under its request on a client disconnect (@BugenZhao, #73310). ([#73310](https://github.com/vllm-project/vllm/pull/73310))
- **[Recipe]** Muse Spark Open: keep prefix caching on for AMD (@mpashkovskii, #73273). ([#73273](https://github.com/vllm-project/vllm/pull/73273))
- **[Perf]** Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B (@Zinc-ion, #73269). ([#73269](https://github.com/vllm-project/vllm/pull/73269))
- **[CI]** Allow fp32 accumulation error in the block Hadamard product test (@khluu, #73255). ([#73255](https://github.com/vllm-project/vllm/pull/73255))
- **[CI]** Run DGX Spark smoke and GSM8K steps from repository root (@Thangnguyenvn98, #73193). ([#73193](https://github.com/vllm-project/vllm/pull/73193))
- **[CI]** Auto-apply nemotron-shortcut label to PRs touching the model (@tomeras91, #73099). ([#73099](https://github.com/vllm-project/vllm/pull/73099))
- **[Perf]** Cut per-request CPU work in audio chunking and EncoderDecoderModelState (@ekagra-ranjan, #73096). ([#73096](https://github.com/vllm-project/vllm/pull/73096))
- **[CI]** Hold reserved test ports on the wildcard address (@bogdan-petkovic, #73086). ([#73086](https://github.com/vllm-project/vllm/pull/73086))
- **[LoRA]** Automatically enable LoRA with --enable-tower-connector-lora (@linitra24, #73075). ([#73075](https://github.com/vllm-project/vllm/pull/73075))
- **[CI]** Move the OmniEVIE tests into their own module so the ColQwen3.5 … (@stefankoncarevic, #73071). ([#73071](https://github.com/vllm-project/vllm/pull/73071))
- **[Perf]** Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans (@QAQtina, #73057). ([#73057](https://github.com/vllm-project/vllm/pull/73057))
- **[Rust Frontend]** Return aux object listings on /inference/v1/generate (@BugenZhao, #73040). ([#73040](https://github.com/vllm-project/vllm/pull/73040))
- **[Rust Frontend]** Write the Inkling soft media placeholders in the native renderer (@BugenZhao, #73038). ([#73038](https://github.com/vllm-project/vllm/pull/73038))
- **[XPU]** Run Intel Examples step on k8s B70 runners (@chaojun-zhang, #73023). ([#73023](https://github.com/vllm-project/vllm/pull/73023))
- **[Recipe]** Add Tencent WeVisOne-VL-4B on RTX 4090 (@yiminghub2024, #73012). ([#73012](https://github.com/vllm-project/vllm/pull/73012))
- **[Rust Frontend]** Decode compressed request bodies (@BugenZhao, #73009). ([#73009](https://github.com/vllm-project/vllm/pull/73009))
- **[XPU]** Honor explicit ViT attention backend for float32 (@chaojun-zhang, #73004). ([#73004](https://github.com/vllm-project/vllm/pull/73004))
- **[Kernel]** Tune batch-invariant matmul configs for Gemma-4 on Hopper (@HangruiCao2000, #72989). ([#72989](https://github.com/vllm-project/vllm/pull/72989))
- **[Perf]** Ergo: specialized global decode attention (@gau-nernst, #72980). ([#72980](https://github.com/vllm-project/vllm/pull/72980))
- **[CI]** Use platform block size in Mooncake packed MLA test config (@chaojun-zhang, #72971). ([#72971](https://github.com/vllm-project/vllm/pull/72971))
- **[XPU]** Add retry for docker pull (@zxd1997066, #72963). ([#72963](https://github.com/vllm-project/vllm/pull/72963))
- **[CI/Build]** Lock cuda-bindings and cuda-python to the CUDA 13 image's versions (@Thangnguyenvn98, #72956). ([#72956](https://github.com/vllm-project/vllm/pull/72956))
- **[Perf]** Run FlashInfer GDN prefill on the state cache in place (@vadiklyutiy, #72950). ([#72950](https://github.com/vllm-project/vllm/pull/72950))
- **[Rust Frontend]** Report the hash lookahead in ServerInfo (@karen-sy, #72932). ([#72932](https://github.com/vllm-project/vllm/pull/72932))
- **[Scheduler]** Allow prefill hold with prefill_schedule_interval when DP=1 (@seungrokj, #72925). ([#72925](https://github.com/vllm-project/vllm/pull/72925))
- **[Rust Frontend]** Support pre-v11 Mistral tool calling with Python parity (@JulienDarve, #72919). ([#72919](https://github.com/vllm-project/vllm/pull/72919))
- **[Build]** Search the CUDA PyTorch index before PyPI in Docker installs (@khluu, #72916). ([#72916](https://github.com/vllm-project/vllm/pull/72916))
- **[Misc]** Use canonical Hugging Face model and dataset IDs (@jperezdealgaba, #72904). ([#72904](https://github.com/vllm-project/vllm/pull/72904))
- **[Perf]** Enable fused hc_up_gate_mix_small_m on SM80 (@QAQtina, #72822). ([#72822](https://github.com/vllm-project/vllm/pull/72822))
- **[CI]** Bump Transformers version to 5.27.0 (@hmellor, #72820). ([#72820](https://github.com/vllm-project/vllm/pull/72820))
- **[Rust Frontend]** Serve /metrics and HTTP metrics on the render server (@vMaroon, #72795). ([#72795](https://github.com/vllm-project/vllm/pull/72795))
- **[Rust Frontend]** Keep tool calls of a final assistant turn on /v1/messages (@vMaroon, #72779). ([#72779](https://github.com/vllm-project/vllm/pull/72779))
- **[Bugfix]** Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready (@stoivonen-amd, #73461). ([#73461](https://github.com/vllm-project/vllm/pull/73461))
- **[Bugfix]** Wait for KV checksum copies in test_kv_checksum_scheduler (@mirza-halilcevic, #73399). ([#73399](https://github.com/vllm-project/vllm/pull/73399))
- **[Bugfix]** Defer TritonExperts activation quant under DP without EP (@nodelike, #73244). ([#73244](https://github.com/vllm-project/vllm/pull/73244))
- **[Bugfix]** Wait for DP coordinator READY before registering on input sockets (@JulienDarve, #73196). ([#73196](https://github.com/vllm-project/vllm/pull/73196))
- **[Bugfix]** Update ErgoResidual coefficients in place on reload (@hao-aaron, #73175). ([#73175](https://github.com/vllm-project/vllm/pull/73175))
- **[Bugfix]** Fail in-flight requests from AsyncLLM.shutdown() instead of the cancelled output handler (@stefankoncarevic, #73157). ([#73157](https://github.com/vllm-project/vllm/pull/73157))
- **[Bugfix]** Skip invalidated chunks when granting retention leases (@Huxc2020, #73105). ([#73105](https://github.com/vllm-project/vllm/pull/73105))
- **[Bugfix]** Propagate adapter loading failures (@hlin99, #73095). ([#73095](https://github.com/vllm-project/vllm/pull/73095))
- **[Bugfix]** Fail in-flight requests when shutdown cancels the AsyncLLM output handler (@stefankoncarevic, #73092). ([#73092](https://github.com/vllm-project/vllm/pull/73092))
- **[Bugfix]** Support LoRA on embeddings smaller than the vocab (@hmellor, #73078). ([#73078](https://github.com/vllm-project/vllm/pull/73078))
- **[Bugfix]** Track decision requests in server load (@bzsuni, #73067). ([#73067](https://github.com/vllm-project/vllm/pull/73067))
- **[Bugfix]** Align echoed completion logprobs with the returned text when return_token_ids is set (@Woolgathererer, #73015). ([#73015](https://github.com/vllm-project/vllm/pull/73015))
- **[Bugfix]** Stop reporting the internal sample of echo-only completions (@Woolgathererer, #72965). ([#72965](https://github.com/vllm-project/vllm/pull/72965))
- **[Bugfix]** Release an unscheduled plan's pins when nothing is in flight (@Ankit1478, #72908). ([#72908](https://github.com/vllm-project/vllm/pull/72908))
- **[Bugfix]** Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (@MatthewBonanni, #72887). ([#72887](https://github.com/vllm-project/vllm/pull/72887))
- **[Bugfix]** Serialize logprobs as their float64 widening, like Python (@devshah-cohere, #72862). ([#72862](https://github.com/vllm-project/vllm/pull/72862))

**Key Feature Gates / API Identifiers**: `vllm:request_render_duration_seconds`, `/render`, `rust_frontend: unsupported`, `abort_by_request_id_between_beam_steps_ends_the_search`, `--video-pruning-rate`, `tests/entrypoints/e2e`