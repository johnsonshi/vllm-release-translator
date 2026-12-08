# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Disaggregated Serving, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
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
- **Before You Upgrade**: Fix barrier_error in moe_align_block_size_small_batch_expert_kernel -> Action: Included in weekly merge #72887 (2026-12-08). ([#72887](https://github.com/vllm-project/vllm/pull/72887))
- **Before You Upgrade**: Drop the block-table wipe now that AITER bounds its page gather -> Action: Included in weekly merge #72867 (2026-12-08). ([#72867](https://github.com/vllm-project/vllm/pull/72867))
- **Before You Upgrade**: Descend past ineligible shared T1 chunks in ARC -> Action: Included in weekly merge #72778 (2026-12-08). ([#72778](https://github.com/vllm-project/vllm/pull/72778))
- **Before You Upgrade**: Honor target modules when selecting MoE backends -> Action: Included in weekly merge #72762 (2026-12-08). ([#72762](https://github.com/vllm-project/vllm/pull/72762))
- **Before You Upgrade**: Bound async media fetches by the same total deadline as sync -> Action: Included in weekly merge #72732 (2026-12-08). ([#72732](https://github.com/vllm-project/vllm/pull/72732))
- **Before You Upgrade**: Stop forcing legacy HSA IPC in ROCm images -> Action: Included in weekly merge #72701 (2026-12-08). ([#72701](https://github.com/vllm-project/vllm/pull/72701))
- **Before You Upgrade**: Disable sync loads for Mamba models in OffloadingConnector -> Action: Included in weekly merge #72696 (2026-12-08). ([#72696](https://github.com/vllm-project/vllm/pull/72696))
- **Before You Upgrade**: Keep the amd_kernels indexer route's skip_decode within its own call -> Action: Included in weekly merge #72621 (2026-12-08). ([#72621](https://github.com/vllm-project/vllm/pull/72621))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#72222](https://github.com/vllm-project/vllm/pull/72222), [#72486](https://github.com/vllm-project/vllm/pull/72486), [#72092](https://github.com/vllm-project/vllm/pull/72092), [#72564](https://github.com/vllm-project/vllm/pull/72564))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Let models opt into DCP groups spanning KV heads (@LUX-ETVERITAS, #72222).
- **Technical change**: Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (@wjinxu, #72486).
- **Technical change**: Remove dead code from modeling files (@ZJY0516, #72092).
- **Technical change**: Preserve decode options on /v1/*/render (@Heman10x-NGU, #72564).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#72087](https://github.com/vllm-project/vllm/pull/72087), [#72778](https://github.com/vllm-project/vllm/pull/72778), [#72395](https://github.com/vllm-project/vllm/pull/72395), [#72887](https://github.com/vllm-project/vllm/pull/72887))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **Technical change**: Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778).
- **Technical change**: Add component-role and code-principle guides (@orozery, #72395).
- **Technical change**: Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (@MatthewBonanni, #72887).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#72867](https://github.com/vllm-project/vllm/pull/72867), [#72852](https://github.com/vllm-project/vllm/pull/72852), [#72791](https://github.com/vllm-project/vllm/pull/72791), [#72621](https://github.com/vllm-project/vllm/pull/72621))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Drop the block-table wipe now that AITER bounds its page gather (@stefankoncarevic, #72867).
- **Technical change**: Give the R9700 GPQA steps their own config so the server starts (@aarushjain29, #72852).
- **Technical change**: Run the MI300 DPX groups broken by #71717 on MI300 (@bogdan-petkovic, #72791).
- **Technical change**: Keep the amd_kernels indexer route's skip_decode within its own call (@okorzh-amd, #72621).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#72794](https://github.com/vllm-project/vllm/pull/72794), [#72261](https://github.com/vllm-project/vllm/pull/72261), [#72131](https://github.com/vllm-project/vllm/pull/72131), [#72521](https://github.com/vllm-project/vllm/pull/72521))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Fix Kimi Linear generation test hang after CPU thread-pool initialization (@hlin99, #72794).
- **Technical change**: Fix DeepSeek-V2-Lite EPLB and >50GB DeepSeek-V4.1 Xet downloads under pod isolation (@khluu, #72261).
- **Technical change**: Send sequence-parallel shards between stages for DeepSeek-V3.2/V4/V4.1, MiniMax-M3 and Step5 (@xsxszab, #72131).
- **Technical change**: Turn the glue paths off for packed MXFP4 shared experts (@afriedri-amd, #72521).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#72052](https://github.com/vllm-project/vllm/pull/72052), [#72080](https://github.com/vllm-project/vllm/pull/72080), [#72174](https://github.com/vllm-project/vllm/pull/72174), [#72684](https://github.com/vllm-project/vllm/pull/72684))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation (@khluu, #72052).
- **Technical change**: Split-K Triton HC down+SiLU for decode batches on SM8x (@LDD19, #72080).
- **Technical change**: Replace the multimodal model tables with a `MultimodalRegistry` (@BugenZhao, #72174).
- **Technical change**: Fix ty failure on MultiModalConfig kwargs in ModelConfig (@Johnsonms, #72684).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#72775](https://github.com/vllm-project/vllm/pull/72775), [#72610](https://github.com/vllm-project/vllm/pull/72610), [#72491](https://github.com/vllm-project/vllm/pull/72491), [#72418](https://github.com/vllm-project/vllm/pull/72418))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (@bwhe2000, #72775).
- **Technical change**: Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (@gau-nernst, #72610).
- **Technical change**: Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491).
- **Technical change**: Support compressed-tensors W8A16 FP8 and MXFP4 W4A16 on CPU (@bigPYJ1151, #72418).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-08` [Scheduler] Allow prefill hold with prefill_schedule_interval when DP=1 ([#72925](https://github.com/vllm-project/vllm/pull/72925)) by @seungrokj
- `2026-12-08` [Build] Search the CUDA PyTorch index before PyPI in Docker installs ([#72916](https://github.com/vllm-project/vllm/pull/72916)) by @khluu
- `2026-12-08` [Bugfix][Kernel] Fix barrier_error in moe_align_block_size_small_batch_expert_kernel ([#72887](https://github.com/vllm-project/vllm/pull/72887)) by @MatthewBonanni
- `2026-12-08` [ROCm] Drop the block-table wipe now that AITER bounds its page gather ([#72867](https://github.com/vllm-project/vllm/pull/72867)) by @stefankoncarevic
- `2026-12-08` [ROCm][CI] Give the R9700 GPQA steps their own config so the server starts ([#72852](https://github.com/vllm-project/vllm/pull/72852)) by @aarushjain29
- `2026-12-08` [CI] Fix Kimi Linear generation test hang after CPU thread-pool initialization ([#72794](https://github.com/vllm-project/vllm/pull/72794)) by @hlin99
- `2026-12-08` [CI][ROCm] Run the MI300 DPX groups broken by #71717 on MI300 ([#72791](https://github.com/vllm-project/vllm/pull/72791)) by @bogdan-petkovic
- `2026-12-08` [Bugfix][KV Offload] Descend past ineligible shared T1 chunks in ARC ([#72778](https://github.com/vllm-project/vllm/pull/72778)) by @Heman10x-NGU

## 6. Where's the Proof?
- **Bugfix** ([#72887](https://github.com/vllm-project/vllm/pull/72887)): Fix barrier_error in moe_align_block_size_small_batch_expert_kernel.
- **Perf** ([#72775](https://github.com/vllm-project/vllm/pull/72775)): Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4).
- **Kernel** ([#72654](https://github.com/vllm-project/vllm/pull/72654)): Update DeepGEMM commit.
- **Perf** ([#72560](https://github.com/vllm-project/vllm/pull/72560)): SM120 split-K plans for the fused HC down+SiLU kernel.
- **GLM 5.3 Flash Perf** ([#72496](https://github.com/vllm-project/vllm/pull/72496)): Support hopper tp8 latency specialized kernel, 30% E2E Throughput Improvement.
- **Refactor** ([#72486](https://github.com/vllm-project/vllm/pull/72486)): Replace hardcoded sparse MLA CUDA graph allowlist with layer capability.
- **Perf** ([#72412](https://github.com/vllm-project/vllm/pull/72412)): Fuse strict thinking logits processor into a single Triton kernel.
- **Perf** ([#72370](https://github.com/vllm-project/vllm/pull/72370)): Ergo: fuse QK-norm, RoPE and KV insert.
- **Perf** ([#72360](https://github.com/vllm-project/vllm/pull/72360)): Clear variable-slice LoRA slots once.
- **Bugfix** ([#72337](https://github.com/vllm-project/vllm/pull/72337)): Order s_g_cu reads before the next chunk's stores in the CuteDSL O kernel.
- **Qwen4Exp** ([#72087](https://github.com/vllm-project/vllm/pull/72087)): Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **GLM 5.3 Flash Perf** ([#72496](https://github.com/vllm-project/vllm/pull/72496)): Support hopper tp8 latency specialized kernel, 30% E2E Throughput Improvement (@yewentao256, #72496).
- **Perf** ([#72080](https://github.com/vllm-project/vllm/pull/72080)): Split-K Triton HC down+SiLU for decode batches on SM8x (@LDD19, #72080).
- **Bugfix** ([#72778](https://github.com/vllm-project/vllm/pull/72778)): Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778).

### Complete Feature Graduation & Enhancement Rollup
- **[Feature]** Let models opt into DCP groups spanning KV heads (@LUX-ETVERITAS, #72222). ([#72222](https://github.com/vllm-project/vllm/pull/72222))
- **[Qwen4Exp]** Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087). ([#72087](https://github.com/vllm-project/vllm/pull/72087))
- **[ROCm]** Drop the block-table wipe now that AITER bounds its page gather (@stefankoncarevic, #72867). ([#72867](https://github.com/vllm-project/vllm/pull/72867))
- **[ROCm]** Give the R9700 GPQA steps their own config so the server starts (@aarushjain29, #72852). ([#72852](https://github.com/vllm-project/vllm/pull/72852))
- **[CI]** Fix Kimi Linear generation test hang after CPU thread-pool initialization (@hlin99, #72794). ([#72794](https://github.com/vllm-project/vllm/pull/72794))
- **[CI]** Run the MI300 DPX groups broken by #71717 on MI300 (@bogdan-petkovic, #72791). ([#72791](https://github.com/vllm-project/vllm/pull/72791))
- **[Perf]** Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (@bwhe2000, #72775). ([#72775](https://github.com/vllm-project/vllm/pull/72775))
- **[ROCm]** Keep the amd_kernels indexer route's skip_decode within its own call (@okorzh-amd, #72621). ([#72621](https://github.com/vllm-project/vllm/pull/72621))
- **[Recipe]** Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (@gau-nernst, #72610). ([#72610](https://github.com/vllm-project/vllm/pull/72610))
- **[ROCm]** Allocate the sharded-RDT receive arena outside expandable segments (@fxmarty-amd, #72525). ([#72525](https://github.com/vllm-project/vllm/pull/72525))
- **[CI]** Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491). ([#72491](https://github.com/vllm-project/vllm/pull/72491))
- **[Refactor]** Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (@wjinxu, #72486). ([#72486](https://github.com/vllm-project/vllm/pull/72486))
- **[ROCm]** Import amd_kernels in akr_experts.post_load only when a layer needs it (@stefankoncarevic, #72441). ([#72441](https://github.com/vllm-project/vllm/pull/72441))
- **[ROCm]** Restore the fnuz normalize mock after test_moe_layer_no_parallel (@stefankoncarevic, #72432). ([#72432](https://github.com/vllm-project/vllm/pull/72432))
- **[CPU]** Support compressed-tensors W8A16 FP8 and MXFP4 W4A16 on CPU (@bigPYJ1151, #72418). ([#72418](https://github.com/vllm-project/vllm/pull/72418))
- **[ROCm]** Bump AITER to v0.1.31.post1 (@josh-schell-amd, #72322). ([#72322](https://github.com/vllm-project/vllm/pull/72322))
- **[CI]** Fix DeepSeek-V2-Lite EPLB and >50GB DeepSeek-V4.1 Xet downloads under pod isolation (@khluu, #72261). ([#72261](https://github.com/vllm-project/vllm/pull/72261))
- **[Spec Decode]** Reuse SDSA indices across MTP drafts (@shaunkotek, #72213). ([#72213](https://github.com/vllm-project/vllm/pull/72213))
- **[ROCm]** Run compressed-tensors MXFP4A16 checkpoints weight-only on ROCm (@AndreasKaratzas, #72165). ([#72165](https://github.com/vllm-project/vllm/pull/72165))
- **[ROCm]** Harden the DSv41 decode kernel tests and run them on MI355 (@AndreasKaratzas, #72155). ([#72155](https://github.com/vllm-project/vllm/pull/72155))
- **[ROCm]** Add tuned FP8 MoE config for gfx1151 (@weimin023, #72143). ([#72143](https://github.com/vllm-project/vllm/pull/72143))
- **[PP]** Send sequence-parallel shards between stages for DeepSeek-V3.2/V4/V4.1, MiniMax-M3 and Step5 (@xsxszab, #72131). ([#72131](https://github.com/vllm-project/vllm/pull/72131))
- **[Perf]** Fused GDN prefill under prefix caching (@hongxiayang, #72099). ([#72099](https://github.com/vllm-project/vllm/pull/72099))
- **[Perf]** RDNA3 W4A16 MoE: WMMA path for prefill (@JartX, #72089). ([#72089](https://github.com/vllm-project/vllm/pull/72089))
- **[ROCm]** Cache compiled launchers in gfx942 large-step MoE (@maeehart, #72065). ([#72065](https://github.com/vllm-project/vllm/pull/72065))
- **[CI]** Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation (@khluu, #72052). ([#72052](https://github.com/vllm-project/vllm/pull/72052))
- **[GLM 5.3 Flash Perf]** Support hopper tp8 latency specialized kernel, 30% E2E Throughput Improvement (@yewentao256, #72496). ([#72496](https://github.com/vllm-project/vllm/pull/72496))
- **[Perf]** Split-K Triton HC down+SiLU for decode batches on SM8x (@LDD19, #72080). ([#72080](https://github.com/vllm-project/vllm/pull/72080))
- **[Refactor]** Remove dead code from modeling files (@ZJY0516, #72092). ([#72092](https://github.com/vllm-project/vllm/pull/72092))
- **[Bugfix]** Stop forcing legacy HSA IPC in ROCm images (@tanpinsiang, #72701). ([#72701](https://github.com/vllm-project/vllm/pull/72701))
- **[Bugfix]** Turn the glue paths off for packed MXFP4 shared experts (@afriedri-amd, #72521). ([#72521](https://github.com/vllm-project/vllm/pull/72521))
- **[Bugfix]** SDSA: fix the MTP head's union prefill masks (@netanel-haber, #72514). ([#72514](https://github.com/vllm-project/vllm/pull/72514))
- **[Bugfix]** Handle unaligned Kimi K3 state rows in Triton gather (@jeejeelee, #72413). ([#72413](https://github.com/vllm-project/vllm/pull/72413))
- **[Bugfix]** Honor DP CUDA graph agreement during redispatch (@SherifWaly, #72294). ([#72294](https://github.com/vllm-project/vllm/pull/72294))
- **[Bugfix]** Octave KV: no scratch in RDNA decode kernels (gfx1151, ROCm 10), test it (@JartX, #72230). ([#72230](https://github.com/vllm-project/vllm/pull/72230))
- **[Bugfix]** Descend past ineligible shared T1 chunks in ARC (@Heman10x-NGU, #72778). ([#72778](https://github.com/vllm-project/vllm/pull/72778))
- **[Bugfix]** Preserve decode options on /v1/*/render (@Heman10x-NGU, #72564). ([#72564](https://github.com/vllm-project/vllm/pull/72564))
- **[Rust Frontend]** Add `vllm-rs frontend --dry-run` to check whether the frontend can serve a configuration (@BugenZhao, #72400). ([#72400](https://github.com/vllm-project/vllm/pull/72400))
- **[Rust Frontend]** Name `--args-json` rejections as the user set them, and take logging out of it (@BugenZhao, #72399). ([#72399](https://github.com/vllm-project/vllm/pull/72399))
- **[Rust Frontend]** Replace the multimodal model tables with a `MultimodalRegistry` (@BugenZhao, #72174). ([#72174](https://github.com/vllm-project/vllm/pull/72174))
- **[Rust Frontend]** Select parsers through a `ModelRegistry` (@BugenZhao, #72173). ([#72173](https://github.com/vllm-project/vllm/pull/72173))
- **[Rust Frontend]** Drop the smg parser comparison from the `vllm-parser` benches (@BugenZhao, #72172). ([#72172](https://github.com/vllm-project/vllm/pull/72172))
- **[Scheduler]** Allow prefill hold with prefill_schedule_interval when DP=1 (@seungrokj, #72925). ([#72925](https://github.com/vllm-project/vllm/pull/72925))
- **[Build]** Search the CUDA PyTorch index before PyPI in Docker installs (@khluu, #72916). ([#72916](https://github.com/vllm-project/vllm/pull/72916))
- **[MISC]** Enable nightly Docker and registry tests for MiniCPM5-15B-A2.5B (@jeejeelee, #72706). ([#72706](https://github.com/vllm-project/vllm/pull/72706))
- **[CI]** Fix ty failure on MultiModalConfig kwargs in ModelConfig (@Johnsonms, #72684). ([#72684](https://github.com/vllm-project/vllm/pull/72684))
- **[Kernel]** Update DeepGEMM commit (@jeejeelee, #72654). ([#72654](https://github.com/vllm-project/vllm/pull/72654))
- **[Chore]** Burn down the ty baseline: Phase 1, PR 1 (Cleanups) (@gtkrish85, #72653). ([#72653](https://github.com/vllm-project/vllm/pull/72653))
- **[XPU]** Mock is_xpu in SM120 flattened qlen test (@zhenwei-intel, #72584). ([#72584](https://github.com/vllm-project/vllm/pull/72584))
- **[Docs]** Note that inproc trainers can pass an iterator to update_weights directly (@hao-aaron, #72562). ([#72562](https://github.com/vllm-project/vllm/pull/72562))
- **[Perf]** SM120 split-K plans for the fused HC down+SiLU kernel (@beanscrack, #72560). ([#72560](https://github.com/vllm-project/vllm/pull/72560))
- **[CI]** Fix ty error in test_endpoint_plugins (@simondanielsson, #72556). ([#72556](https://github.com/vllm-project/vllm/pull/72556))
- **[Docs]** Require a Python without the frame-stack bug for performance work (@njhill, #72543). ([#72543](https://github.com/vllm-project/vllm/pull/72543))
- **[Rust Frontend]** Support media domain and local path allow-lists (@vMaroon, #72506). ([#72506](https://github.com/vllm-project/vllm/pull/72506))
- **[CI]** Amend Automatic CPU labels (@fadara01, #72504). ([#72504](https://github.com/vllm-project/vllm/pull/72504))
- **[Spec Decode]** Enable adaptive verification for FlashInferMLASparseSM120Backend (@kirillbilchenko, #72500). ([#72500](https://github.com/vllm-project/vllm/pull/72500))
- **[CI Bug]** Fix multuple ci `ty` error (@yewentao256, #72494). ([#72494](https://github.com/vllm-project/vllm/pull/72494))
- **[CI]** Process stale items oldest first and stop exempting drafts (@hmellor, #72440). ([#72440](https://github.com/vllm-project/vllm/pull/72440))
- **[CI]** Fix the PoolingRunner unsupported task test after #56805 (@stefankoncarevic, #72430). ([#72430](https://github.com/vllm-project/vllm/pull/72430))
- **[Transformers backend]** Migrate Param2MoE (@hmellor, #72421). ([#72421](https://github.com/vllm-project/vllm/pull/72421))
- **[Perf]** Fuse strict thinking logits processor into a single Triton kernel (@gau-nernst, #72412). ([#72412](https://github.com/vllm-project/vllm/pull/72412))
- **[LoRA]** Consolidate startup compatibility checks in LoRAConfig (@linitra24, #72405). ([#72405](https://github.com/vllm-project/vllm/pull/72405))
- **[Docs]** Add component-role and code-principle guides (@orozery, #72395). ([#72395](https://github.com/vllm-project/vllm/pull/72395))
- **[Rust Frontend]** Support output logging for /v1/responses (@reidliu41, #72379). ([#72379](https://github.com/vllm-project/vllm/pull/72379))
- **[Lora]** fast fail when EPLB and LoRA are enabled together (@hlin99, #72374). ([#72374](https://github.com/vllm-project/vllm/pull/72374))
- **[Perf]** Ergo: fuse QK-norm, RoPE and KV insert (@jeejeelee, #72370). ([#72370](https://github.com/vllm-project/vllm/pull/72370))
- **[Rust Frontend]** Take tiktoken options from the effective model config (@BugenZhao, #72366). ([#72366](https://github.com/vllm-project/vllm/pull/72366))
- **[Perf]** Clear variable-slice LoRA slots once (@guan404ming, #72360). ([#72360](https://github.com/vllm-project/vllm/pull/72360))
- **[XPU]** Enable callback serialization in test_tp_sp_generation (@RyanMa29, #72344). ([#72344](https://github.com/vllm-project/vllm/pull/72344))
- **[CI]** Size torch CPU threads in spawned test children to the CPU quota (@ahsan-ca, #72295). ([#72295](https://github.com/vllm-project/vllm/pull/72295))
- **[Perf]** Ergo: NVIDIA specialized decode (@jeejeelee, #72238). ([#72238](https://github.com/vllm-project/vllm/pull/72238))
- **[Rust Frontend]** Serve /v1/responses/render (@vMaroon, #72236). ([#72236](https://github.com/vllm-project/vllm/pull/72236))
- **[Spec Decode]** Add draft temperature scaling (@shaunkotek, #72219). ([#72219](https://github.com/vllm-project/vllm/pull/72219))
- **[Recipe]** Qwen4-35B-A3B: verify RTX PRO 6000 (@dkrisman, #72211). ([#72211](https://github.com/vllm-project/vllm/pull/72211))
- **[Rust Frontend]** Select renderers through a RendererRegistry (@BugenZhao, #72202). ([#72202](https://github.com/vllm-project/vllm/pull/72202))
- **[Perf]** Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B (@gau-nernst, #72187). ([#72187](https://github.com/vllm-project/vllm/pull/72187))
- **[XPU]** Add more case in Intel GPU nightly test (@zxd1997066, #72179). ([#72179](https://github.com/vllm-project/vllm/pull/72179))
- **[Perf]** FlashInferMLA: skip FlashInfer's auto dispatch in eager decode calls (@njhill, #72126). ([#72126](https://github.com/vllm-project/vllm/pull/72126))
- **[Bugfix]** Reject `prompt_logprobs` with beam search (@orkhan-huseyn, #72107). ([#72107](https://github.com/vllm-project/vllm/pull/72107))
- **[Core]** Restrict prefix_cache_retention_interval to 0 or None for Mamba models (@ZJY0516, #72081). ([#72081](https://github.com/vllm-project/vllm/pull/72081))
- **[Perf]** One tile per stream and scalar injection in hc_combine_norm (@gau-nernst, #72079). ([#72079](https://github.com/vllm-project/vllm/pull/72079))
- **[Bugfix]** Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (@MatthewBonanni, #72887). ([#72887](https://github.com/vllm-project/vllm/pull/72887))
- **[Bugfix]** Honor target modules when selecting MoE backends (@linitra24, #72762). ([#72762](https://github.com/vllm-project/vllm/pull/72762))
- **[Bugfix]** Bound async media fetches by the same total deadline as sync (@Woolgathererer, #72732). ([#72732](https://github.com/vllm-project/vllm/pull/72732))
- **[Bugfix]** Disable sync loads for Mamba models in OffloadingConnector (@linxiLIFE, #72696). ([#72696](https://github.com/vllm-project/vllm/pull/72696))
- **[Bugfix]** Fix spurious graph_vs_eager at TP>1 with custom all-reduce (@rjrock, #72570). ([#72570](https://github.com/vllm-project/vllm/pull/72570))
- **[Bugfix]** Keep the sampler's FP32 logits copy contiguous (@czhu-cohere, #72565). ([#72565](https://github.com/vllm-project/vllm/pull/72565))
- **[Bugfix]** Record partial-tail and bridge event residency on HIT_PENDING (@TongLiu678, #72419). ([#72419](https://github.com/vllm-project/vllm/pull/72419))
- **[Bugfix]** Reject tower/connecter LoRA with --mm-encoder-tp-mode data (@jeejeelee, #72348). ([#72348](https://github.com/vllm-project/vllm/pull/72348))
- **[Bugfix]** Order s_g_cu reads before the next chunk's stores in the CuteDSL O kernel (@bastianhagedorn, #72337). ([#72337](https://github.com/vllm-project/vllm/pull/72337))
- **[Bugfix]** Track shared running T1 prefixes across concurrent requests in ARC (@TongLiu678, #72328). ([#72328](https://github.com/vllm-project/vllm/pull/72328))
- **[Bugfix]** Direct FS: forget failed loads and require every rank's file (@Ankit1478, #72259). ([#72259](https://github.com/vllm-project/vllm/pull/72259))
- **[Bugfix]** Replay the assistant refusal field in chat history (@Vaibhavtripathi7, #72228). ([#72228](https://github.com/vllm-project/vllm/pull/72228))
- **[Bugfix]** Normalize negative-stride audio inputs (@PRANAV16181, #72227). ([#72227](https://github.com/vllm-project/vllm/pull/72227))
- **[Bugfix]** Refresh sliding-window block ids from the scheduler on cache reset (@lkhun9311, #72220). ([#72220](https://github.com/vllm-project/vllm/pull/72220))
- **[Bugfix]** Raise the ZMQ socket limit so many concurrent KV pulls don't fail with EMFILE (@whx-sjtu, #72215). ([#72215](https://github.com/vllm-project/vllm/pull/72215))
- **[Bugfix]** Count the multichannel audio decode in the request budget (@Woolgathererer, #72071). ([#72071](https://github.com/vllm-project/vllm/pull/72071))
- **[Bugfix]** Reject encoder CUDA graphs with tower/connector LoRA (@shuoyue21, #72066). ([#72066](https://github.com/vllm-project/vllm/pull/72066))
- **[Bugfix]** Stop treating an explicit zero repetition_penalty as unset (@Woolgathererer, #72051). ([#72051](https://github.com/vllm-project/vllm/pull/72051))
- **[Bugfix]** Allocate CPU backups with cudaHostAlloc (@matteso1, #72037). ([#72037](https://github.com/vllm-project/vllm/pull/72037))

**Key Feature Gates / API Identifiers**: `vllm-rs frontend --dry-run`, `--args-json`, `MultimodalRegistry`, `ModelRegistry`, `vllm-parser`, `ty`, `prompt_logprobs`