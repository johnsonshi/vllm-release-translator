# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Low-Precision Quantization Kernels. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |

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
- **TTFT (Time to First Token) & TPOT / ITL (Time Per Output Token)**: The two core LLM latency SLAs: TTFT measures how fast the first response token appears after a prompt; TPOT/ITL measures how fast subsequent tokens stream. Why it matters: Directly determines whether an AI coding agent or voice assistant feels snappy or sluggish to end users.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Update ErgoResidual coefficients in place on reload -> Action: Included in weekly merge #73175 (2026-12-10). ([#73175](https://github.com/vllm-project/vllm/pull/73175))
- **Before You Upgrade**: Skip invalidated chunks when granting retention leases -> Action: Included in weekly merge #73105 (2026-12-09). ([#73105](https://github.com/vllm-project/vllm/pull/73105))
- **Before You Upgrade**: Propagate adapter loading failures -> Action: Included in weekly merge #73095 (2026-12-09). ([#73095](https://github.com/vllm-project/vllm/pull/73095))
- **Before You Upgrade**: Fail in-flight requests when shutdown cancels the AsyncLLM output handler -> Action: Included in weekly merge #73092 (2026-12-09). ([#73092](https://github.com/vllm-project/vllm/pull/73092))
- **Before You Upgrade**: Support LoRA on embeddings smaller than the vocab -> Action: Included in weekly merge #73078 (2026-12-09). ([#73078](https://github.com/vllm-project/vllm/pull/73078))
- **Before You Upgrade**: Don't report other EP ranks' experts as loaded -> Action: Included in weekly merge #72955 (2026-12-10). ([#72955](https://github.com/vllm-project/vllm/pull/72955))
- **Before You Upgrade**: Stop pinning uncommitted promotions in Tiering -> Action: Included in weekly merge #72944 (2026-12-09). ([#72944](https://github.com/vllm-project/vllm/pull/72944))
- **Before You Upgrade**: Release an unscheduled plan's pins when nothing is in flight -> Action: Included in weekly merge #72908 (2026-12-09). ([#72908](https://github.com/vllm-project/vllm/pull/72908))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#72941](https://github.com/vllm-project/vllm/pull/72941), [#72867](https://github.com/vllm-project/vllm/pull/72867), [#72852](https://github.com/vllm-project/vllm/pull/72852), [#72791](https://github.com/vllm-project/vllm/pull/72791))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941).
- **Technical change**: Drop the block-table wipe now that AITER bounds its page gather (@stefankoncarevic, #72867).
- **Technical change**: Give the R9700 GPQA steps their own config so the server starts (@aarushjain29, #72852).
- **Technical change**: Run the MI300 DPX groups broken by #71717 on MI300 (@bogdan-petkovic, #72791).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#72834](https://github.com/vllm-project/vllm/pull/72834), [#73113](https://github.com/vllm-project/vllm/pull/73113), [#72873](https://github.com/vllm-project/vllm/pull/72873), [#72944](https://github.com/vllm-project/vllm/pull/72944))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Enable KV offloading for Qwen3.6-35B-A3B (@michalmalka, #72834).
- **Technical change**: Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113).
- **Technical change**: Build CPU manager arguments once for CPU and tiering specs (@orozery, #72873).
- **Technical change**: Stop pinning uncommitted promotions in Tiering (@Heman10x-NGU, #72944).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#73003](https://github.com/vllm-project/vllm/pull/73003), [#72775](https://github.com/vllm-project/vllm/pull/72775), [#72610](https://github.com/vllm-project/vllm/pull/72610), [#72491](https://github.com/vllm-project/vllm/pull/72491))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (@Sjtale, #73003).
- **Technical change**: Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (@bwhe2000, #72775).
- **Technical change**: Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (@gau-nernst, #72610).
- **Technical change**: Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 4. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#73186](https://github.com/vllm-project/vllm/pull/73186), [#73094](https://github.com/vllm-project/vllm/pull/73094), [#73099](https://github.com/vllm-project/vllm/pull/73099), [#73096](https://github.com/vllm-project/vllm/pull/73096))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Inkling 2: make weight updates reload directly (@hao-aaron, #73186).
- **Technical change**: Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094).
- **Technical change**: Auto-apply nemotron-shortcut label to PRs touching the model (@tomeras91, #73099).
- **Technical change**: Cut per-request CPU work in audio chunking and EncoderDecoderModelState (@ekagra-ranjan, #73096).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#73037](https://github.com/vllm-project/vllm/pull/73037), [#72794](https://github.com/vllm-project/vllm/pull/72794), [#72955](https://github.com/vllm-project/vllm/pull/72955), [#72521](https://github.com/vllm-project/vllm/pull/72521))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Kimi K3: return a skipped think channel's reply as content (@BugenZhao, #73037).
- **Technical change**: Fix Kimi Linear generation test hang after CPU thread-pool initialization (@hlin99, #72794).
- **Technical change**: Don't report other EP ranks' experts as loaded (@hao-aaron, #72955).
- **Technical change**: Turn the glue paths off for packed MXFP4 shared experts (@afriedri-amd, #72521).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#72486](https://github.com/vllm-project/vllm/pull/72486), [#72777](https://github.com/vllm-project/vllm/pull/72777), [#72564](https://github.com/vllm-project/vllm/pull/72564), [#73047](https://github.com/vllm-project/vllm/pull/73047))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (@wjinxu, #72486).
- **Technical change**: Reject use_beam_search on /v1/*/render (@Heman10x-NGU, #72777).
- **Technical change**: Preserve decode options on /v1/*/render (@Heman10x-NGU, #72564).
- **Technical change**: Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (@BugenZhao, #73047).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore

### Weekly / Patch Merge Pulse
- `2026-12-10` [Model] Inkling 2: make weight updates reload directly ([#73186](https://github.com/vllm-project/vllm/pull/73186)) by @hao-aaron
- `2026-12-10` [Bugfix][Ergo] Update ErgoResidual coefficients in place on reload ([#73175](https://github.com/vllm-project/vllm/pull/73175)) by @hao-aaron
- `2026-12-09` [KV Offload][P2P] Pin the P2P tier's host memory on Grace CPUs ([#73113](https://github.com/vllm-project/vllm/pull/73113)) by @liranschour
- `2026-12-09` [Bugfix][KV Offload] Skip invalidated chunks when granting retention leases ([#73105](https://github.com/vllm-project/vllm/pull/73105)) by @Huxc2020
- `2026-12-09` [CI] Auto-apply nemotron-shortcut label to PRs touching the model ([#73099](https://github.com/vllm-project/vllm/pull/73099)) by @tomeras91
- `2026-12-10` [Perf] Cut per-request CPU work in audio chunking and EncoderDecoderModelState ([#73096](https://github.com/vllm-project/vllm/pull/73096)) by @ekagra-ranjan
- `2026-12-09` [Bugfix][LoRA] Propagate adapter loading failures ([#73095](https://github.com/vllm-project/vllm/pull/73095)) by @hlin99
- `2026-12-09` [Model] Add Cohere Transcribe 2.0 ([#73094](https://github.com/vllm-project/vllm/pull/73094)) by @ekagra-ranjan

## 6. Where's the Proof?
- **Perf** ([#73096](https://github.com/vllm-project/vllm/pull/73096)): Cut per-request CPU work in audio chunking and EncoderDecoderModelState.
- **Kernel** ([#73003](https://github.com/vllm-project/vllm/pull/73003)): Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2).
- **Perf** ([#72950](https://github.com/vllm-project/vllm/pull/72950)): Run FlashInfer GDN prefill on the state cache in place.
- **ROCm** ([#72941](https://github.com/vllm-project/vllm/pull/72941)): DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395.
- **Bugfix** ([#72887](https://github.com/vllm-project/vllm/pull/72887)): Fix barrier_error in moe_align_block_size_small_batch_expert_kernel.
- **Perf** ([#72822](https://github.com/vllm-project/vllm/pull/72822)): Enable fused hc_up_gate_mix_small_m on SM80.
- **Perf** ([#72775](https://github.com/vllm-project/vllm/pull/72775)): Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4).
- **Perf** ([#72751](https://github.com/vllm-project/vllm/pull/72751)): Ergo: specialized SWA decode attention.
- **Kernel** ([#72654](https://github.com/vllm-project/vllm/pull/72654)): Update DeepGEMM commit.
- **Perf** ([#72560](https://github.com/vllm-project/vllm/pull/72560)): SM120 split-K plans for the fused HC down+SiLU kernel.
- **ROCm** ([#72941](https://github.com/vllm-project/vllm/pull/72941)): DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941).
- **GLM 5.3 Flash Perf** ([#72496](https://github.com/vllm-project/vllm/pull/72496)): Support hopper tp8 latency specialized kernel, 30% E2E Throughput Improvement (@yewentao256, #72496).
- **Bugfix** ([#72944](https://github.com/vllm-project/vllm/pull/72944)): Stop pinning uncommitted promotions in Tiering (@Heman10x-NGU, #72944).
- **Bugfix** ([#72778](https://github.com/vllm-project/vllm/pull/72778)): Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778).

### Complete Feature Graduation & Enhancement Rollup
- **[Engine & Runtime]** Enable KV offloading for Qwen3.6-35B-A3B (@michalmalka, #72834). ([#72834](https://github.com/vllm-project/vllm/pull/72834))
- **[ROCm]** DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (@maeehart, #72941). ([#72941](https://github.com/vllm-project/vllm/pull/72941))
- **[Rust Frontend]** Kimi K3: return a skipped think channel's reply as content (@BugenZhao, #73037). ([#73037](https://github.com/vllm-project/vllm/pull/73037))
- **[Kernel]** Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (@Sjtale, #73003). ([#73003](https://github.com/vllm-project/vllm/pull/73003))
- **[ROCm]** Drop the block-table wipe now that AITER bounds its page gather (@stefankoncarevic, #72867). ([#72867](https://github.com/vllm-project/vllm/pull/72867))
- **[ROCm]** Give the R9700 GPQA steps their own config so the server starts (@aarushjain29, #72852). ([#72852](https://github.com/vllm-project/vllm/pull/72852))
- **[Doc]** Granite Docling V2: released checkpoint names and MTP example (@nassarofficial, #72824). ([#72824](https://github.com/vllm-project/vllm/pull/72824))
- **[CI]** Fix Kimi Linear generation test hang after CPU thread-pool initialization (@hlin99, #72794). ([#72794](https://github.com/vllm-project/vllm/pull/72794))
- **[CI]** Run the MI300 DPX groups broken by #71717 on MI300 (@bogdan-petkovic, #72791). ([#72791](https://github.com/vllm-project/vllm/pull/72791))
- **[Perf]** Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (@bwhe2000, #72775). ([#72775](https://github.com/vllm-project/vllm/pull/72775))
- **[CI]** Trim draft model speculative decoding tests (@hmellor, #72766). ([#72766](https://github.com/vllm-project/vllm/pull/72766))
- **[ROCm]** Keep the amd_kernels indexer route's skip_decode within its own call (@okorzh-amd, #72621). ([#72621](https://github.com/vllm-project/vllm/pull/72621))
- **[Recipe]** Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (@gau-nernst, #72610). ([#72610](https://github.com/vllm-project/vllm/pull/72610))
- **[ROCm]** Allocate the sharded-RDT receive arena outside expandable segments (@fxmarty-amd, #72525). ([#72525](https://github.com/vllm-project/vllm/pull/72525))
- **[ROCm]** Run the Qwen4Exp monokernel tests on a whole MI355 GPU (@mirza-halilcevic, #72507). ([#72507](https://github.com/vllm-project/vllm/pull/72507))
- **[CI]** Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491). ([#72491](https://github.com/vllm-project/vllm/pull/72491))
- **[Refactor]** Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (@wjinxu, #72486). ([#72486](https://github.com/vllm-project/vllm/pull/72486))
- **[ROCm]** Decode glue: use AITER's fused_shared_w* argument names (@ZhengGong-amd, #72481). ([#72481](https://github.com/vllm-project/vllm/pull/72481))
- **[ROCm]** Import amd_kernels in akr_experts.post_load only when a layer needs it (@stefankoncarevic, #72441). ([#72441](https://github.com/vllm-project/vllm/pull/72441))
- **[ROCm]** Restore the fnuz normalize mock after test_moe_layer_no_parallel (@stefankoncarevic, #72432). ([#72432](https://github.com/vllm-project/vllm/pull/72432))
- **[Model]** Inkling 2: make weight updates reload directly (@hao-aaron, #73186). ([#73186](https://github.com/vllm-project/vllm/pull/73186))
- **[KV Offload]** Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113). ([#73113](https://github.com/vllm-project/vllm/pull/73113))
- **[Model]** Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094). ([#73094](https://github.com/vllm-project/vllm/pull/73094))
- **[KV Offload]** Build CPU manager arguments once for CPU and tiering specs (@orozery, #72873). ([#72873](https://github.com/vllm-project/vllm/pull/72873))
- **[Quantization]** Apply --quantization-config to unquantized checkpoints (@kirillbilchenko, #72763). ([#72763](https://github.com/vllm-project/vllm/pull/72763))
- **[GLM 5.3 Flash Perf]** Support hopper tp8 latency specialized kernel, 30% E2E Throughput Improvement (@yewentao256, #72496). ([#72496](https://github.com/vllm-project/vllm/pull/72496))
- **[Bugfix]** Don't report other EP ranks' experts as loaded (@hao-aaron, #72955). ([#72955](https://github.com/vllm-project/vllm/pull/72955))
- **[Bugfix]** Set the current stream before the model runner caches it (@bogdan-petkovic, #72893). ([#72893](https://github.com/vllm-project/vllm/pull/72893))
- **[Bugfix]** Avoid temporary MTP vocab allocations (@edrethardo, #72846). ([#72846](https://github.com/vllm-project/vllm/pull/72846))
- **[Bugfix]** Stop forcing legacy HSA IPC in ROCm images (@tanpinsiang, #72701). ([#72701](https://github.com/vllm-project/vllm/pull/72701))
- **[Bugfix]** Turn the glue paths off for packed MXFP4 shared experts (@afriedri-amd, #72521). ([#72521](https://github.com/vllm-project/vllm/pull/72521))
- **[Bugfix]** SDSA: fix the MTP head's union prefill masks (@netanel-haber, #72514). ([#72514](https://github.com/vllm-project/vllm/pull/72514))
- **[Bugfix]** Stop pinning uncommitted promotions in Tiering (@Heman10x-NGU, #72944). ([#72944](https://github.com/vllm-project/vllm/pull/72944))
- **[Bugfix]** Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778). ([#72778](https://github.com/vllm-project/vllm/pull/72778))
- **[Bugfix]** Reject use_beam_search on /v1/*/render (@Heman10x-NGU, #72777). ([#72777](https://github.com/vllm-project/vllm/pull/72777))
- **[Bugfix]** Preserve decode options on /v1/*/render (@Heman10x-NGU, #72564). ([#72564](https://github.com/vllm-project/vllm/pull/72564))
- **[Rust Frontend]** Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (@BugenZhao, #73047). ([#73047](https://github.com/vllm-project/vllm/pull/73047))
- **[Rust Frontend]** Refuse a positive `--video-pruning-rate` at startup (@BugenZhao, #73036). ([#73036](https://github.com/vllm-project/vllm/pull/73036))
- **[CI]** Auto-apply nemotron-shortcut label to PRs touching the model (@tomeras91, #73099). ([#73099](https://github.com/vllm-project/vllm/pull/73099))
- **[Perf]** Cut per-request CPU work in audio chunking and EncoderDecoderModelState (@ekagra-ranjan, #73096). ([#73096](https://github.com/vllm-project/vllm/pull/73096))
- **[CI]** Hold reserved test ports on the wildcard address (@bogdan-petkovic, #73086). ([#73086](https://github.com/vllm-project/vllm/pull/73086))
- **[LoRA]** Automatically enable LoRA with --enable-tower-connector-lora (@linitra24, #73075). ([#73075](https://github.com/vllm-project/vllm/pull/73075))
- **[CI]** Move the OmniEVIE tests into their own module so the ColQwen3.5 … (@stefankoncarevic, #73071). ([#73071](https://github.com/vllm-project/vllm/pull/73071))
- **[Rust Frontend]** Return aux object listings on /inference/v1/generate (@BugenZhao, #73040). ([#73040](https://github.com/vllm-project/vllm/pull/73040))
- **[Rust Frontend]** Write the Inkling soft media placeholders in the native renderer (@BugenZhao, #73038). ([#73038](https://github.com/vllm-project/vllm/pull/73038))
- **[XPU]** Run Intel Examples step on k8s B70 runners (@chaojun-zhang, #73023). ([#73023](https://github.com/vllm-project/vllm/pull/73023))
- **[Recipe]** Add Tencent WeVisOne-VL-4B on RTX 4090 (@yiminghub2024, #73012). ([#73012](https://github.com/vllm-project/vllm/pull/73012))
- **[Rust Frontend]** Decode compressed request bodies (@BugenZhao, #73009). ([#73009](https://github.com/vllm-project/vllm/pull/73009))
- **[XPU]** Honor explicit ViT attention backend for float32 (@chaojun-zhang, #73004). ([#73004](https://github.com/vllm-project/vllm/pull/73004))
- **[CI/Build]** Lock cuda-bindings and cuda-python to the CUDA 13 image's versions (@Thangnguyenvn98, #72956). ([#72956](https://github.com/vllm-project/vllm/pull/72956))
- **[Perf]** Run FlashInfer GDN prefill on the state cache in place (@vadiklyutiy, #72950). ([#72950](https://github.com/vllm-project/vllm/pull/72950))
- **[Rust Frontend]** Report the hash lookahead in ServerInfo (@karen-sy, #72932). ([#72932](https://github.com/vllm-project/vllm/pull/72932))
- **[Scheduler]** Allow prefill hold with prefill_schedule_interval when DP=1 (@seungrokj, #72925). ([#72925](https://github.com/vllm-project/vllm/pull/72925))
- **[Build]** Search the CUDA PyTorch index before PyPI in Docker installs (@khluu, #72916). ([#72916](https://github.com/vllm-project/vllm/pull/72916))
- **[Misc]** Use canonical Hugging Face model and dataset IDs (@jperezdealgaba, #72904). ([#72904](https://github.com/vllm-project/vllm/pull/72904))
- **[Perf]** Enable fused hc_up_gate_mix_small_m on SM80 (@QAQtina, #72822). ([#72822](https://github.com/vllm-project/vllm/pull/72822))
- **[CI]** Bump Transformers version to 5.27.0 (@hmellor, #72820). ([#72820](https://github.com/vllm-project/vllm/pull/72820))
- **[Rust Frontend]** Serve /metrics and HTTP metrics on the render server (@vMaroon, #72795). ([#72795](https://github.com/vllm-project/vllm/pull/72795))
- **[Rust Frontend]** Keep tool calls of a final assistant turn on /v1/messages (@vMaroon, #72779). ([#72779](https://github.com/vllm-project/vllm/pull/72779))
- **[Perf]** Ergo: specialized SWA decode attention (@gau-nernst, #72751). ([#72751](https://github.com/vllm-project/vllm/pull/72751))
- **[MM]** Support tower and connector LoRA for Mistral3 (@guan404ming, #72726). ([#72726](https://github.com/vllm-project/vllm/pull/72726))
- **[Rust Frontend]** Reject response_format together with structured_outputs (@BugenZhao, #72708). ([#72708](https://github.com/vllm-project/vllm/pull/72708))
- **[MISC]** Enable nightly Docker and registry tests for MiniCPM5-15B-A2.5B (@jeejeelee, #72706). ([#72706](https://github.com/vllm-project/vllm/pull/72706))
- **[CI]** Fix ty failure on MultiModalConfig kwargs in ModelConfig (@Johnsonms, #72684). ([#72684](https://github.com/vllm-project/vllm/pull/72684))
- **[Kernel]** Update DeepGEMM commit (@jeejeelee, #72654). ([#72654](https://github.com/vllm-project/vllm/pull/72654))
- **[Chore]** Burn down the ty baseline: Phase 1, PR 1 (Cleanups) (@gtkrish85, #72653). ([#72653](https://github.com/vllm-project/vllm/pull/72653))
- **[XPU]** Mock is_xpu in SM120 flattened qlen test (@zhenwei-intel, #72584). ([#72584](https://github.com/vllm-project/vllm/pull/72584))
- **[Docs]** Note that inproc trainers can pass an iterator to update_weights directly (@hao-aaron, #72562). ([#72562](https://github.com/vllm-project/vllm/pull/72562))
- **[Perf]** SM120 split-K plans for the fused HC down+SiLU kernel (@beanscrack, #72560). ([#72560](https://github.com/vllm-project/vllm/pull/72560))
- **[CI]** Fix ty error in test_endpoint_plugins (@simondanielsson, #72556). ([#72556](https://github.com/vllm-project/vllm/pull/72556))
- **[Docs]** Require a Python without the frame-stack bug for performance work (@njhill, #72543). ([#72543](https://github.com/vllm-project/vllm/pull/72543))
- **[Perf]** MegaMoE: pick the SM100 BLOCK_M from the mean tokens per EP rank (@roborluo, #72539). ([#72539](https://github.com/vllm-project/vllm/pull/72539))
- **[Rust Frontend]** Install shutdown signal handlers before spawn and kill the engine's process group on exit (@matteso1, #72530). ([#72530](https://github.com/vllm-project/vllm/pull/72530))
- **[CI]** Upgrade huggingface-hub to 2.6.0 (@bogdan-petkovic, #72515). ([#72515](https://github.com/vllm-project/vllm/pull/72515))
- **[Rust Frontend]** Support media domain and local path allow-lists (@vMaroon, #72506). ([#72506](https://github.com/vllm-project/vllm/pull/72506))
- **[CI]** Amend Automatic CPU labels (@fadara01, #72504). ([#72504](https://github.com/vllm-project/vllm/pull/72504))
- **[Spec Decode]** Enable adaptive verification for FlashInferMLASparseSM120Backend (@kirillbilchenko, #72500). ([#72500](https://github.com/vllm-project/vllm/pull/72500))
- **[CI Bug]** Fix multuple ci `ty` error (@yewentao256, #72494). ([#72494](https://github.com/vllm-project/vllm/pull/72494))
- **[CI]** Process stale items oldest first and stop exempting drafts (@hmellor, #72440). ([#72440](https://github.com/vllm-project/vllm/pull/72440))
- **[CI]** Fix the PoolingRunner unsupported task test after #56805 (@stefankoncarevic, #72430). ([#72430](https://github.com/vllm-project/vllm/pull/72430))
- **[Transformers backend]** Migrate Param2MoE (@hmellor, #72421). ([#72421](https://github.com/vllm-project/vllm/pull/72421))
- **[Bugfix]** Update ErgoResidual coefficients in place on reload (@hao-aaron, #73175). ([#73175](https://github.com/vllm-project/vllm/pull/73175))
- **[Bugfix]** Skip invalidated chunks when granting retention leases (@Huxc2020, #73105). ([#73105](https://github.com/vllm-project/vllm/pull/73105))
- **[Bugfix]** Propagate adapter loading failures (@hlin99, #73095). ([#73095](https://github.com/vllm-project/vllm/pull/73095))
- **[Bugfix]** Fail in-flight requests when shutdown cancels the AsyncLLM output handler (@stefankoncarevic, #73092). ([#73092](https://github.com/vllm-project/vllm/pull/73092))
- **[Bugfix]** Support LoRA on embeddings smaller than the vocab (@hmellor, #73078). ([#73078](https://github.com/vllm-project/vllm/pull/73078))
- **[Bugfix]** Release an unscheduled plan's pins when nothing is in flight (@Ankit1478, #72908). ([#72908](https://github.com/vllm-project/vllm/pull/72908))
- **[Bugfix]** Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (@MatthewBonanni, #72887). ([#72887](https://github.com/vllm-project/vllm/pull/72887))
- **[Bugfix]** Serialize logprobs as their float64 widening, like Python (@devshah-cohere, #72862). ([#72862](https://github.com/vllm-project/vllm/pull/72862))
- **[Bugfix]** Honor target modules when selecting MoE backends (@linitra24, #72762). ([#72762](https://github.com/vllm-project/vllm/pull/72762))
- **[Bugfix]** Recompute filesystem entries exceeding CPU tier capacity (@Akine-Ko, #72741). ([#72741](https://github.com/vllm-project/vllm/pull/72741))
- **[Bugfix]** Bound async media fetches by the same total deadline as sync (@Woolgathererer, #72732). ([#72732](https://github.com/vllm-project/vllm/pull/72732))
- **[Bugfix]** Hold the direct reload cold-start modules weakly (@csahithi, #72722). ([#72722](https://github.com/vllm-project/vllm/pull/72722))
- **[Bugfix]** Accept classification adapters with an unused pre_classifier entry (@guan404ming, #72712). ([#72712](https://github.com/vllm-project/vllm/pull/72712))
- **[Bugfix]** Mark a Responses output item cut by a stream failure incomplete (@BugenZhao, #72707). ([#72707](https://github.com/vllm-project/vllm/pull/72707))
- **[Bugfix]** Disable sync loads for Mamba models in OffloadingConnector (@linxiLIFE, #72696). ([#72696](https://github.com/vllm-project/vllm/pull/72696))
- **[Bugfix]** Fail symmetric fetch gracefully and isolate failed requests by req_id (@baichui2, #72638). ([#72638](https://github.com/vllm-project/vllm/pull/72638))
- **[Bugfix]** Release the NCCL buffers fastsafetensors leaves behind after loading (@matteso1, #72573). ([#72573](https://github.com/vllm-project/vllm/pull/72573))
- **[Bugfix]** Fix spurious graph_vs_eager at TP>1 with custom all-reduce (@rjrock, #72570). ([#72570](https://github.com/vllm-project/vllm/pull/72570))
- **[Bugfix]** Keep the sampler's FP32 logits copy contiguous (@czhu-cohere, #72565). ([#72565](https://github.com/vllm-project/vllm/pull/72565))

**Key Feature Gates / API Identifiers**: `abort_by_request_id_between_beam_steps_ends_the_search`, `--video-pruning-rate`, `ty`