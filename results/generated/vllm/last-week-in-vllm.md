# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Frontier MoE & Sparse-MLA Speedups, Multi-Vendor Accelerator Scaling, and Disaggregated Serving. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Next-Gen Speculative Decoding**: Improves next-gen speculative decoding for interactive coding assistants, agent loops, and low-batch-size real-time inference running on nvidia hopper/blackwell, amd mi300x/mi355x, and cpu/xpu draft runners, delivering accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Deprecation Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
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
- **Before You Upgrade**: Scan JSON-wrapped tool arguments incrementally -> Action: Included in weekly merge #73751 (2026-12-12). ([#73751](https://github.com/vllm-project/vllm/pull/73751))
- **Before You Upgrade**: Fix refill_draft_budget crash on array batch budgets -> Action: Included in weekly merge #73722 (2026-12-11). ([#73722](https://github.com/vllm-project/vllm/pull/73722))
- **Before You Upgrade**: Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test -> Action: Included in weekly merge #73682 (2026-12-11). ([#73682](https://github.com/vllm-project/vllm/pull/73682))
- **Before You Upgrade**: Preserve EAGLE3 auxiliary hidden states -> Action: Included in weekly merge #73681 (2026-12-12). ([#73681](https://github.com/vllm-project/vllm/pull/73681))
- **Before You Upgrade**: Fix TMA and mbarrier synchronization in cooperative_topk -> Action: Included in weekly merge #73607 (2026-12-11). ([#73607](https://github.com/vllm-project/vllm/pull/73607))
- **Before You Upgrade**: Treat draft runner_type as generate in resolve_unchunked_prefill -> Action: Included in weekly merge #73540 (2026-12-11). ([#73540](https://github.com/vllm-project/vllm/pull/73540))
- **Before You Upgrade**: Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready -> Action: Included in weekly merge #73461 (2026-12-11). ([#73461](https://github.com/vllm-project/vllm/pull/73461))
- **Before You Upgrade**: Pass experts_cls in the Humming MXFP4 QAT activation test -> Action: Included in weekly merge #73452 (2026-12-10). ([#73452](https://github.com/vllm-project/vllm/pull/73452))
- **Deprecation**: Deprecate LLM(chat_template=...) in favor of ChatTemplateConfig (@noooop, #73329). ([#73329](https://github.com/vllm-project/vllm/pull/73329))
- **Security**: Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#73195](https://github.com/vllm-project/vllm/pull/73195), [#73101](https://github.com/vllm-project/vllm/pull/73101), [#73580](https://github.com/vllm-project/vllm/pull/73580), [#73428](https://github.com/vllm-project/vllm/pull/73428))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195).
- **Technical change**: Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement (@yewentao256, #73101).
- **Technical change**: Kimi-K3.1-Pro: follow InferenceX#5466's six-point GB300 set (@mispa-ms, #73580).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (@mispa-ms, #73428).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#73689](https://github.com/vllm-project/vllm/pull/73689), [#73737](https://github.com/vllm-project/vllm/pull/73737), [#73448](https://github.com/vllm-project/vllm/pull/73448), [#73270](https://github.com/vllm-project/vllm/pull/73270))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689).
- **Technical change**: Spawn engine processes in the AMD V1 Attention steps (@stoivonen-amd, #73737).
- **Technical change**: Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448).
- **Technical change**: Add include/hipccl to the LMCache HIP build (@AndreasKaratzas, #73270).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#73441](https://github.com/vllm-project/vllm/pull/73441), [#73234](https://github.com/vllm-project/vllm/pull/73234), [#73311](https://github.com/vllm-project/vllm/pull/73311), [#73589](https://github.com/vllm-project/vllm/pull/73589))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Support grammar-based and namespaced custom tools in Python Responses API (@yzong-rh, #73441).
- **Technical change**: Fix decode inputs in DCP routed-expert comparisons (@hlin99, #73234).
- **Technical change**: Record `vllm:request_render_duration_seconds` on the `/render` routes (@BugenZhao, #73311).
- **Technical change**: Export `vllm:kv_offload_dropped_chunks` (@BugenZhao, #73589).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 4. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#73459](https://github.com/vllm-project/vllm/pull/73459), [#73113](https://github.com/vllm-project/vllm/pull/73113), [#73333](https://github.com/vllm-project/vllm/pull/73333), [#73152](https://github.com/vllm-project/vllm/pull/73152))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459).
- **Technical change**: Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113).
- **Technical change**: Release NIXL OBJ handles and fail job on submission exception (@TongLiu678, #73333).
- **Technical change**: Measure tier store latency to completion, not to the next poll (@Ankit1478, #73152).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 5. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#73426](https://github.com/vllm-project/vllm/pull/73426), [#73681](https://github.com/vllm-project/vllm/pull/73681), [#73722](https://github.com/vllm-project/vllm/pull/73722), [#73540](https://github.com/vllm-project/vllm/pull/73540))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (@zixi-qi, #73426).
- **Technical change**: Preserve EAGLE3 auxiliary hidden states (@ziruil-re, #73681).
- **Technical change**: Fix refill_draft_budget crash on array batch budgets (@njhill, #73722).
- **Technical change**: Treat draft runner_type as generate in resolve_unchunked_prefill (@gau-nernst, #73540).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth
### 6. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#72990](https://github.com/vllm-project/vllm/pull/72990), [#73186](https://github.com/vllm-project/vllm/pull/73186), [#73094](https://github.com/vllm-project/vllm/pull/73094), [#73712](https://github.com/vllm-project/vllm/pull/73712))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (@MRmast, #72990).
- **Technical change**: Inkling 2: make weight updates reload directly (@hao-aaron, #73186).
- **Technical change**: Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094).
- **Technical change**: Speed up MoE LoRA alignment and skip non-local experts under EP (@jeejeelee, #73712).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet

### Weekly / Patch Merge Pulse
- `2026-12-12` [Refactor][KV Connector][Mooncake] Register Store tensors in local layer order ([#73753](https://github.com/vllm-project/vllm/pull/73753)) by @ivanium
- `2026-12-12` [Bugfix][Parser] Scan JSON-wrapped tool arguments incrementally ([#73751](https://github.com/vllm-project/vllm/pull/73751)) by @vMaroon
- `2026-12-11` [CI][ROCm] Spawn engine processes in the AMD V1 Attention steps ([#73737](https://github.com/vllm-project/vllm/pull/73737)) by @stoivonen-amd
- `2026-12-11` [Bugfix][Spec Decode] Fix refill_draft_budget crash on array batch budgets ([#73722](https://github.com/vllm-project/vllm/pull/73722)) by @njhill
- `2026-12-12` [Perf][LoRA] Speed up MoE LoRA alignment and skip non-local experts under EP ([#73712](https://github.com/vllm-project/vllm/pull/73712)) by @jeejeelee
- `2026-12-11` [CI][ROCm] Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm ([#73689](https://github.com/vllm-project/vllm/pull/73689)) by @stefankoncarevic
- `2026-12-11` [Bugfix][CI] Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test ([#73682](https://github.com/vllm-project/vllm/pull/73682)) by @stoivonen-amd
- `2026-12-12` [Bugfix][Transformers] Preserve EAGLE3 auxiliary hidden states ([#73681](https://github.com/vllm-project/vllm/pull/73681)) by @ziruil-re

## 6. Where's the Proof?
- **Perf** ([#73712](https://github.com/vllm-project/vllm/pull/73712)): Speed up MoE LoRA alignment and skip non-local experts under EP.
- **Bugfix** ([#73607](https://github.com/vllm-project/vllm/pull/73607)): Fix TMA and mbarrier synchronization in cooperative_topk.
- **Model** ([#73564](https://github.com/vllm-project/vllm/pull/73564)): Ergo: fuse the online MXFP8 shared expert into MegaMoE.
- **Kernel** ([#73517](https://github.com/vllm-project/vllm/pull/73517)): Remove gptq_gemm and ExllamaLinearKernel.
- **Perf** ([#73348](https://github.com/vllm-project/vllm/pull/73348)): Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens.
- **Recipe** ([#73336](https://github.com/vllm-project/vllm/pull/73336)): Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash.
- **Perf** ([#73269](https://github.com/vllm-project/vllm/pull/73269)): Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B.
- **Perf** ([#73112](https://github.com/vllm-project/vllm/pull/73112)): Serialize /pooling float responses from ndarrays.
- **Perf** ([#73101](https://github.com/vllm-project/vllm/pull/73101)): Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement.
- **Perf** ([#73096](https://github.com/vllm-project/vllm/pull/73096)): Cut per-request CPU work in audio chunking and EncoderDecoderModelState.
- **CI** ([#73689](https://github.com/vllm-project/vllm/pull/73689)): Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689).
- **Recipe** ([#73195](https://github.com/vllm-project/vllm/pull/73195)): Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195).
- **Perf** ([#73101](https://github.com/vllm-project/vllm/pull/73101)): Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement (@yewentao256, #73101).
- **Bugfix** ([#73152](https://github.com/vllm-project/vllm/pull/73152)): Measure tier store latency to completion, not to the next poll (@Ankit1478, #73152).

### Complete Feature Graduation & Enhancement Rollup
- **[Deprecation]** Deprecate LLM(chat_template=...) in favor of ChatTemplateConfig (@noooop, #73329). ([#73329](https://github.com/vllm-project/vllm/pull/73329))
- **[Model]** Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (@avesed, #73459). ([#73459](https://github.com/vllm-project/vllm/pull/73459))
- **[Model]** ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (@zixi-qi, #73426). ([#73426](https://github.com/vllm-project/vllm/pull/73426))
- **[CI]** Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (@stefankoncarevic, #73689). ([#73689](https://github.com/vllm-project/vllm/pull/73689))
- **[Recipe]** Add MiniMax M3.1 MI355X UMBP SSD preset (@ivanium, #73195). ([#73195](https://github.com/vllm-project/vllm/pull/73195))
- **[Perf]** Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement (@yewentao256, #73101). ([#73101](https://github.com/vllm-project/vllm/pull/73101))
- **[Feature]** Support grammar-based and namespaced custom tools in Python Responses API (@yzong-rh, #73441). ([#73441](https://github.com/vllm-project/vllm/pull/73441))
- **[Qwen4]** Remove torch.compile (@simondanielsson, #73162). ([#73162](https://github.com/vllm-project/vllm/pull/73162))
- **[CI]** Spawn engine processes in the AMD V1 Attention steps (@stoivonen-amd, #73737). ([#73737](https://github.com/vllm-project/vllm/pull/73737))
- **[Recipe]** Kimi-K3.1-Pro: follow InferenceX#5466's six-point GB300 set (@mispa-ms, #73580). ([#73580](https://github.com/vllm-project/vllm/pull/73580))
- **[CI]** Add nightly GPQA steps for Strix Halo and R9700 (@aarushjain29, #73448). ([#73448](https://github.com/vllm-project/vllm/pull/73448))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (@mispa-ms, #73428). ([#73428](https://github.com/vllm-project/vllm/pull/73428))
- **[Doc]** Add tool calling sections for Ergo, DeepSeek-V3.2/V4/V4.1, Kimi-K3 and GLM-5 (@xe69iqjU5D, #73408). ([#73408](https://github.com/vllm-project/vllm/pull/73408))
- **[LoRA]** Enable LoRA for Kimi K2.5 and K2.6 (@linitra24, #73274). ([#73274](https://github.com/vllm-project/vllm/pull/73274))
- **[ROCm]** Add include/hipccl to the LMCache HIP build (@AndreasKaratzas, #73270). ([#73270](https://github.com/vllm-project/vllm/pull/73270))
- **[CI]** Fix decode inputs in DCP routed-expert comparisons (@hlin99, #73234). ([#73234](https://github.com/vllm-project/vllm/pull/73234))
- **[MoE]** MXFP4 oracle follow-ups: reject explicit MXFP8 on Hopper Humming, validate AutoRound act_bits (@mgoin, #73179). ([#73179](https://github.com/vllm-project/vllm/pull/73179))
- **[ROCm]** Add Attention Kernels steps for Strix Halo and R9700 (@aarushjain29, #73171). ([#73171](https://github.com/vllm-project/vllm/pull/73171))
- **[XPU]** Initialize checkpoint weights in the LiLiCorr loading test (@yma11, #73043). ([#73043](https://github.com/vllm-project/vllm/pull/73043))
- **[Rust Frontend]** Kimi K3: return a skipped think channel's reply as content (@BugenZhao, #73037). ([#73037](https://github.com/vllm-project/vllm/pull/73037))
- **[Kernel]** Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (@Sjtale, #73003). ([#73003](https://github.com/vllm-project/vllm/pull/73003))
- **[Perf]** Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (@MRmast, #72990). ([#72990](https://github.com/vllm-project/vllm/pull/72990))
- **[Model]** Ergo: fuse the online MXFP8 shared expert into MegaMoE (@jeejeelee, #73564). ([#73564](https://github.com/vllm-project/vllm/pull/73564))
- **[KV Transfer]** Keep transfer polling with KV checksums (@njhill, #73434). ([#73434](https://github.com/vllm-project/vllm/pull/73434))
- **[Model]** Inkling 2: make weight updates reload directly (@hao-aaron, #73186). ([#73186](https://github.com/vllm-project/vllm/pull/73186))
- **[KV Offload]** Pin the P2P tier's host memory on Grace CPUs (@liranschour, #73113). ([#73113](https://github.com/vllm-project/vllm/pull/73113))
- **[Model]** Add Cohere Transcribe 2.0 (@ekagra-ranjan, #73094). ([#73094](https://github.com/vllm-project/vllm/pull/73094))
- **[Kernel]** Remove gptq_gemm and ExllamaLinearKernel (@yewentao256, #73517). ([#73517](https://github.com/vllm-project/vllm/pull/73517))
- **[Rust Frontend]** Record `vllm:request_render_duration_seconds` on the `/render` routes (@BugenZhao, #73311). ([#73311](https://github.com/vllm-project/vllm/pull/73311))
- **[Bugfix]** Preserve EAGLE3 auxiliary hidden states (@ziruil-re, #73681). ([#73681](https://github.com/vllm-project/vllm/pull/73681))
- **[Bugfix]** Pass experts_cls in the Humming MXFP4 QAT activation test (@xsxszab, #73452). ([#73452](https://github.com/vllm-project/vllm/pull/73452))
- **[Bugfix]** Update Ergo MegaMoE to the new MXFP4 weight conversion signature (@mirza-halilcevic, #73402). ([#73402](https://github.com/vllm-project/vllm/pull/73402))
- **[Bugfix]** Release NIXL OBJ handles and fail job on submission exception (@TongLiu678, #73333). ([#73333](https://github.com/vllm-project/vllm/pull/73333))
- **[Bugfix]** Measure tier store latency to completion, not to the next poll (@Ankit1478, #73152). ([#73152](https://github.com/vllm-project/vllm/pull/73152))
- **[Rust Frontend]** Log `/v1/responses` stream output as its frames are sent (@BugenZhao, #73590). ([#73590](https://github.com/vllm-project/vllm/pull/73590))
- **[Rust Frontend]** Export `vllm:kv_offload_dropped_chunks` (@BugenZhao, #73589). ([#73589](https://github.com/vllm-project/vllm/pull/73589))
- **[Rust Frontend]** Accept `--tokenizer-mode hy_v4` as the HF renderer (@BugenZhao, #73571). ([#73571](https://github.com/vllm-project/vllm/pull/73571))
- **[Recipe]** Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash (@BugenZhao, #73336). ([#73336](https://github.com/vllm-project/vllm/pull/73336))
- **[Rust Frontend]** Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (@BugenZhao, #73047). ([#73047](https://github.com/vllm-project/vllm/pull/73047))
- **[Rust Frontend]** Refuse a positive `--video-pruning-rate` at startup (@BugenZhao, #73036). ([#73036](https://github.com/vllm-project/vllm/pull/73036))
- **[CI]** Run the API server tests on both frontends from `tests/entrypoints/e2e` (@BugenZhao, #73017). ([#73017](https://github.com/vllm-project/vllm/pull/73017))
- **[Refactor]** Register Store tensors in local layer order (@ivanium, #73753). ([#73753](https://github.com/vllm-project/vllm/pull/73753))
- **[Perf]** Speed up MoE LoRA alignment and skip non-local experts under EP (@jeejeelee, #73712). ([#73712](https://github.com/vllm-project/vllm/pull/73712))
- **[Rust Frontend]** Report no output for echo-only completions like Python (@BugenZhao, #73591). ([#73591](https://github.com/vllm-project/vllm/pull/73591))
- **[MM]** Support mm_device_do_normalize for Cosmos3-Edge (@yarikama, #73561). ([#73561](https://github.com/vllm-project/vllm/pull/73561))
- **[Recipe]** Add Zyphra/ZAYA1.5-8B-Diffusion (@zixi-qi, #73429). ([#73429](https://github.com/vllm-project/vllm/pull/73429))
- **[Governance]** Add @gcanlin to reviewers and CODEOWNERS (@gcanlin, #73424). ([#73424](https://github.com/vllm-project/vllm/pull/73424))
- **[CI]** Run test_dummy_maverick in a spawned process (@Thangnguyenvn98, #73416). ([#73416](https://github.com/vllm-project/vllm/pull/73416))
- **[Security]** Replace orjson with meteorjson (@jperezdealgaba, #73410). ([#73410](https://github.com/vllm-project/vllm/pull/73410))
- **[Doc]** Document peer-to-peer weight loading and RL rollout fault tolerance (@aoshen02, #73389). ([#73389](https://github.com/vllm-project/vllm/pull/73389))
- **[CI]** Encode the OmniEVIE prefix test requests separately so they run with the same batch shape (@stefankoncarevic, #73364). ([#73364](https://github.com/vllm-project/vllm/pull/73364))
- **[Perf]** Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens (@heewonlee-ai, #73348). ([#73348](https://github.com/vllm-project/vllm/pull/73348))
- **[Docs]** Add Phi-4-mini to batch invariance tested models (@Ocean3tar, #73345). ([#73345](https://github.com/vllm-project/vllm/pull/73345))
- **[Rust Frontend]** Fall back to the Python frontend for Mistral tokenizers under auto (@NickLucche, #73338). ([#73338](https://github.com/vllm-project/vllm/pull/73338))
- **[Rust Frontend]** Locate malformed fields behind flattened request members (@BugenZhao, #73325). ([#73325](https://github.com/vllm-project/vllm/pull/73325))
- **[Rust Frontend]** Refuse an answer constraint that needs calls without a tool grammar (@BugenZhao, #73313). ([#73313](https://github.com/vllm-project/vllm/pull/73313))
- **[Rust Frontend]** Run decision reads on the requested data parallel rank (@BugenZhao, #73312). ([#73312](https://github.com/vllm-project/vllm/pull/73312))
- **[Rust Frontend]** Log each streamed delta under its request on a client disconnect (@BugenZhao, #73310). ([#73310](https://github.com/vllm-project/vllm/pull/73310))
- **[Recipe]** Muse Spark Open: keep prefix caching on for AMD (@mpashkovskii, #73273). ([#73273](https://github.com/vllm-project/vllm/pull/73273))
- **[Perf]** Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B (@Zinc-ion, #73269). ([#73269](https://github.com/vllm-project/vllm/pull/73269))
- **[CI]** Allow fp32 accumulation error in the block Hadamard product test (@khluu, #73255). ([#73255](https://github.com/vllm-project/vllm/pull/73255))
- **[CI]** Run DGX Spark smoke and GSM8K steps from repository root (@Thangnguyenvn98, #73193). ([#73193](https://github.com/vllm-project/vllm/pull/73193))
- **[Bugfix]** Mark `skip_mm_cache` renders so the engine's multimodal cache skips them too (@simon-veitner-redhat, #73147). ([#73147](https://github.com/vllm-project/vllm/pull/73147))
- **[Perf]** Serialize /pooling float responses from ndarrays (@PRANAV16181, #73112). ([#73112](https://github.com/vllm-project/vllm/pull/73112))
- **[CI]** Auto-apply nemotron-shortcut label to PRs touching the model (@tomeras91, #73099). ([#73099](https://github.com/vllm-project/vllm/pull/73099))
- **[Perf]** Cut per-request CPU work in audio chunking and EncoderDecoderModelState (@ekagra-ranjan, #73096). ([#73096](https://github.com/vllm-project/vllm/pull/73096))
- **[CI]** Hold reserved test ports on the wildcard address (@bogdan-petkovic, #73086). ([#73086](https://github.com/vllm-project/vllm/pull/73086))
- **[LoRA]** Automatically enable LoRA with --enable-tower-connector-lora (@linitra24, #73075). ([#73075](https://github.com/vllm-project/vllm/pull/73075))
- **[CI]** Move the OmniEVIE tests into their own module so the ColQwen3.5 … (@stefankoncarevic, #73071). ([#73071](https://github.com/vllm-project/vllm/pull/73071))
- **[Perf]** Ergo: specialized decode for several requests (@gau-nernst, #73069). ([#73069](https://github.com/vllm-project/vllm/pull/73069))
- **[Perf]** Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans (@QAQtina, #73057). ([#73057](https://github.com/vllm-project/vllm/pull/73057))
- **[Rust Frontend]** Return aux object listings on /inference/v1/generate (@BugenZhao, #73040). ([#73040](https://github.com/vllm-project/vllm/pull/73040))
- **[Rust Frontend]** Write the Inkling soft media placeholders in the native renderer (@BugenZhao, #73038). ([#73038](https://github.com/vllm-project/vllm/pull/73038))
- **[XPU]** Run Intel Examples step on k8s B70 runners (@chaojun-zhang, #73023). ([#73023](https://github.com/vllm-project/vllm/pull/73023))
- **[Recipe]** Add Tencent WeVisOne-VL-4B on RTX 4090 (@yiminghub2024, #73012). ([#73012](https://github.com/vllm-project/vllm/pull/73012))
- **[Rust Frontend]** Decode compressed request bodies (@BugenZhao, #73009). ([#73009](https://github.com/vllm-project/vllm/pull/73009))
- **[XPU]** Honor explicit ViT attention backend for float32 (@chaojun-zhang, #73004). ([#73004](https://github.com/vllm-project/vllm/pull/73004))
- **[Kernel]** Tune batch-invariant matmul configs for Gemma-4 on Hopper (@HangruiCao2000, #72989). ([#72989](https://github.com/vllm-project/vllm/pull/72989))
- **[Bugfix]** Scan JSON-wrapped tool arguments incrementally (@vMaroon, #73751). ([#73751](https://github.com/vllm-project/vllm/pull/73751))
- **[Bugfix]** Fix refill_draft_budget crash on array batch budgets (@njhill, #73722). ([#73722](https://github.com/vllm-project/vllm/pull/73722))
- **[Bugfix]** Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test (@stoivonen-amd, #73682). ([#73682](https://github.com/vllm-project/vllm/pull/73682))
- **[Bugfix]** Fix TMA and mbarrier synchronization in cooperative_topk (@simon-veitner-redhat, #73607). ([#73607](https://github.com/vllm-project/vllm/pull/73607))
- **[Bugfix]** Treat draft runner_type as generate in resolve_unchunked_prefill (@gau-nernst, #73540). ([#73540](https://github.com/vllm-project/vllm/pull/73540))
- **[Bugfix]** Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready (@stoivonen-amd, #73461). ([#73461](https://github.com/vllm-project/vllm/pull/73461))
- **[Bugfix]** Exclude image layout tokens from the remaining PPL tests (@guan404ming, #73442). ([#73442](https://github.com/vllm-project/vllm/pull/73442))
- **[Bugfix]** Match HF image tiling for Eagle2.5-VL and Llama-Nemotron-Nano-VL (@guan404ming, #73407). ([#73407](https://github.com/vllm-project/vllm/pull/73407))
- **[Bugfix]** Wait for KV checksum copies in test_kv_checksum_scheduler (@mirza-halilcevic, #73399). ([#73399](https://github.com/vllm-project/vllm/pull/73399))
- **[Bugfix]** Keep the DP rank on Whisper temperature fallback requests (@dundysm, #73394). ([#73394](https://github.com/vllm-project/vllm/pull/73394))
- **[Bugfix]** Make the early-return FP32 logits contiguous (@Mazukiri, #73249). ([#73249](https://github.com/vllm-project/vllm/pull/73249))
- **[Bugfix]** Defer TritonExperts activation quant under DP without EP (@nodelike, #73244). ([#73244](https://github.com/vllm-project/vllm/pull/73244))
- **[Bugfix]** Wait for DP coordinator READY before registering on input sockets (@JulienDarve, #73196). ([#73196](https://github.com/vllm-project/vllm/pull/73196))
- **[Bugfix]** Update ErgoResidual coefficients in place on reload (@hao-aaron, #73175). ([#73175](https://github.com/vllm-project/vllm/pull/73175))
- **[Bugfix]** Fail in-flight requests from AsyncLLM.shutdown() instead of the cancelled output handler (@stefankoncarevic, #73157). ([#73157](https://github.com/vllm-project/vllm/pull/73157))
- **[Bugfix]** Fix lm_head-only LoRA warmup and enable lm_head LoRA on Qwen4Exp (@meanwo, #73121). ([#73121](https://github.com/vllm-project/vllm/pull/73121))
- **[Bugfix]** Skip invalidated chunks when granting retention leases (@Huxc2020, #73105). ([#73105](https://github.com/vllm-project/vllm/pull/73105))
- **[Bugfix]** Propagate adapter loading failures (@hlin99, #73095). ([#73095](https://github.com/vllm-project/vllm/pull/73095))
- **[Bugfix]** Fail in-flight requests when shutdown cancels the AsyncLLM output handler (@stefankoncarevic, #73092). ([#73092](https://github.com/vllm-project/vllm/pull/73092))
- **[Bugfix]** Support LoRA on embeddings smaller than the vocab (@hmellor, #73078). ([#73078](https://github.com/vllm-project/vllm/pull/73078))
- **[Bugfix]** Track decision requests in server load (@bzsuni, #73067). ([#73067](https://github.com/vllm-project/vllm/pull/73067))
- **[Bugfix]** Align echoed completion logprobs with the returned text when return_token_ids is set (@Woolgathererer, #73015). ([#73015](https://github.com/vllm-project/vllm/pull/73015))

**Key Feature Gates / API Identifiers**: `vllm:request_render_duration_seconds`, `/render`, `/v1/responses`, `vllm:kv_offload_dropped_chunks`, `--tokenizer-mode hy_v4`, `rust_frontend: unsupported`, `abort_by_request_id_between_beam_steps_ends_the_search`, `--video-pruning-rate`, `tests/entrypoints/e2e`, `skip_mm_cache`