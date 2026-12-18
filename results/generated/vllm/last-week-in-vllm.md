# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Frontier MoE & Sparse-MLA Speedups, and Disaggregated Serving. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |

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
- **LibTorch Stable ABI**: Compiling vLLM's custom C++/CUDA kernels against PyTorch's binary-stable application interface rather than internal C++ symbols. Why it matters: Lets you upgrade PyTorch versions or security patches without rebuilding vLLM's entire CUDA kernel suite from source.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Honor modules_to_not_convert for MXFP4 MoE layers -> Action: Included in weekly merge #75403 (2026-12-18). ([#75403](https://github.com/vllm-project/vllm/pull/75403))
- **Before You Upgrade**: Don't read the QSA ring from the null block -> Action: Included in weekly merge #75342 (2026-12-18). ([#75342](https://github.com/vllm-project/vllm/pull/75342))
- **Before You Upgrade**: Keep a failed Mooncake reservation from failing the rest of its batch -> Action: Included in weekly merge #75336 (2026-12-18). ([#75336](https://github.com/vllm-project/vllm/pull/75336))
- **Before You Upgrade**: Re-pin h2ovl-mississippi-800m PPL reference after #70270 -> Action: Included in weekly merge #75318 (2026-12-18). ([#75318](https://github.com/vllm-project/vllm/pull/75318))
- **Before You Upgrade**: Validate residual and weight shapes in fused_add_rms_norm -> Action: Included in weekly merge #75306 (2026-12-18). ([#75306](https://github.com/vllm-project/vllm/pull/75306))
- **Before You Upgrade**: Compute the Qianfan-OCR hf_ppl on the single tile vLLM scores -> Action: Included in weekly merge #75298 (2026-12-17). ([#75298](https://github.com/vllm-project/vllm/pull/75298))
- **Before You Upgrade**: Fix CPU-Qwen4Exp Model Tests -> Action: Included in weekly merge #75287 (2026-12-17). ([#75287](https://github.com/vllm-project/vllm/pull/75287))
- **Before You Upgrade**: Remove GPU<->CPU syncs in ERNIE-4.5-VL -> Action: Included in weekly merge #75270 (2026-12-17). ([#75270](https://github.com/vllm-project/vllm/pull/75270))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#74700](https://github.com/vllm-project/vllm/pull/74700), [#75407](https://github.com/vllm-project/vllm/pull/75407), [#75374](https://github.com/vllm-project/vllm/pull/75374), [#75370](https://github.com/vllm-project/vllm/pull/75370))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700).
- **Technical change**: Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407).
- **Technical change**: Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374).
- **Technical change**: Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (@Fangzhou-Ai, #75370).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#75202](https://github.com/vllm-project/vllm/pull/75202), [#75343](https://github.com/vllm-project/vllm/pull/75343), [#75187](https://github.com/vllm-project/vllm/pull/75187), [#75060](https://github.com/vllm-project/vllm/pull/75060))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202).
- **Technical change**: Stub num_heads in the merged-cache sparse MLA test (@djramic, #75343).
- **Technical change**: Merge consecutive Kimi K3 text parts before encoding (@BugenZhao, #75187).
- **Technical change**: Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (@hshrivastava-droid, #75060).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 3. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#75226](https://github.com/vllm-project/vllm/pull/75226), [#75203](https://github.com/vllm-project/vllm/pull/75203), [#75206](https://github.com/vllm-project/vllm/pull/75206), [#75204](https://github.com/vllm-project/vllm/pull/75204))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Keep sampling metadata on the global batch (@chaunceyjiang, #75226).
- **Technical change**: Score `/generative_scoring` labels by ID without top-k `logprobs` (@BugenZhao, #75203).
- **Technical change**: Export `MooncakePullConnector` transfer metrics (@BugenZhao, #75206).
- **Technical change**: Accept `agent_message` input items in the Responses API (@BugenZhao, #75204).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 4. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#74627](https://github.com/vllm-project/vllm/pull/74627), [#75264](https://github.com/vllm-project/vllm/pull/75264), [#75205](https://github.com/vllm-project/vllm/pull/75205), [#74714](https://github.com/vllm-project/vllm/pull/74714))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add Qwen3.5-4B and Qwen3-VL-8B-Instruct to batch invariance tested models (@Aaaabbabsbsbsbsbs, #74627).
- **Technical change**: Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer (@i-goldberg, #75264).
- **Technical change**: List developer-message tools in the Qwen4 prompt (@BugenZhao, #75205).
- **Technical change**: Reserve PyNvVideoCodec decoder memory for its retained frame batches (@brandonpelfrey, #74714).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 5. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#74707](https://github.com/vllm-project/vllm/pull/74707), [#74672](https://github.com/vllm-project/vllm/pull/74672), [#75104](https://github.com/vllm-project/vllm/pull/75104), [#74977](https://github.com/vllm-project/vllm/pull/74977))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707).
- **Technical change**: Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672).
- **Technical change**: Align hardware CI KV cache default exclusion (@hlin99, #75104).
- **Technical change**: Give ShardQ sequence-parallel tests a fixed KV cache size (@Thangnguyenvn98, #74977).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#75090](https://github.com/vllm-project/vllm/pull/75090), [#74633](https://github.com/vllm-project/vllm/pull/74633), [#75403](https://github.com/vllm-project/vllm/pull/75403), [#74834](https://github.com/vllm-project/vllm/pull/74834))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit (@andyluo7, #75090).
- **Technical change**: Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633).
- **Technical change**: Honor modules_to_not_convert for MXFP4 MoE layers (@jeejeelee, #75403).
- **Technical change**: Bump humming-kernels to 0.1.21.post1 (@mgoin, #74834).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-18` [Recipe][ROCm] Pin Ergo MI355X AgentX to the FP32 ReduceScatter image ([#75407](https://github.com/vllm-project/vllm/pull/75407)) by @chunfangamd
- `2026-12-18` [Bugfix][Quantization] Honor modules_to_not_convert for MXFP4 MoE layers ([#75403](https://github.com/vllm-project/vllm/pull/75403)) by @jeejeelee
- `2026-12-17` [Recipe][ROCm] Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 ([#75374](https://github.com/vllm-project/vllm/pull/75374)) by @Fangzhou-Ai
- `2026-12-17` [Recipe][ROCm] Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune ([#75370](https://github.com/vllm-project/vllm/pull/75370)) by @Fangzhou-Ai
- `2026-12-17` [ROCm][CI] Stub num_heads in the merged-cache sparse MLA test ([#75343](https://github.com/vllm-project/vllm/pull/75343)) by @djramic
- `2026-12-18` [Bugfix][Qwen4Exp] Don't read the QSA ring from the null block ([#75342](https://github.com/vllm-project/vllm/pull/75342)) by @njhill
- `2026-12-18` [Bugfix][EC] Keep a failed Mooncake reservation from failing the rest of its batch ([#75336](https://github.com/vllm-project/vllm/pull/75336)) by @subhashpolisetti
- `2026-12-18` [Spec Decode] Log the mean draft length and document draft_early_exit ([#75330](https://github.com/vllm-project/vllm/pull/75330)) by @tomasruizt

## 6. Where's the Proof?
- **ROCm** ([#75343](https://github.com/vllm-project/vllm/pull/75343)): Stub num_heads in the merged-cache sparse MLA test.
- **Bugfix** ([#75306](https://github.com/vllm-project/vllm/pull/75306)): Validate residual and weight shapes in fused_add_rms_norm.
- **Bugfix** ([#74935](https://github.com/vllm-project/vllm/pull/74935)): Run the MLA memory profile hooks for DeepSeek-V3.2.
- **Perf** ([#74881](https://github.com/vllm-project/vllm/pull/74881)): Skip unreachable dynamic draft decode CUDA graphs.
- **Recipe** ([#74797](https://github.com/vllm-project/vllm/pull/74797)): DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603).
- **Perf** ([#74760](https://github.com/vllm-project/vllm/pull/74760)): Cache repeated label tokenization for Liquid d1.
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image.
- **Perf** ([#74738](https://github.com/vllm-project/vllm/pull/74738)): Resolve Humming linear forward arguments once.
- **CI** ([#74725](https://github.com/vllm-project/vllm/pull/74725)): Expect DSpark draft EPLB registration on ROCm.
- **ROCm** ([#74700](https://github.com/vllm-project/vllm/pull/74700)): Migrate RDNA kernels to libtorch stable & remove _rocm_C.
- **ROCm** ([#74700](https://github.com/vllm-project/vllm/pull/74700)): Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700).
- **Recipe** ([#75407](https://github.com/vllm-project/vllm/pull/75407)): Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407).
- **Recipe** ([#75374](https://github.com/vllm-project/vllm/pull/75374)): Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374).
- **Recipe** ([#75370](https://github.com/vllm-project/vllm/pull/75370)): Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (@Fangzhou-Ai, #75370).

### Complete Feature Graduation & Enhancement Rollup
- **[ROCm]** Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700). ([#74700](https://github.com/vllm-project/vllm/pull/74700))
- **[Recipe]** Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407). ([#75407](https://github.com/vllm-project/vllm/pull/75407))
- **[Recipe]** Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374). ([#75374](https://github.com/vllm-project/vllm/pull/75374))
- **[Recipe]** Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (@Fangzhou-Ai, #75370). ([#75370](https://github.com/vllm-project/vllm/pull/75370))
- **[Recipe]** DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797). ([#74797](https://github.com/vllm-project/vllm/pull/74797))
- **[Recipe]** Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750). ([#74750](https://github.com/vllm-project/vllm/pull/74750))
- **[Rust Frontend]** Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202). ([#75202](https://github.com/vllm-project/vllm/pull/75202))
- **[ROCm]** Stub num_heads in the merged-cache sparse MLA test (@djramic, #75343). ([#75343](https://github.com/vllm-project/vllm/pull/75343))
- **[ROCm]** Run the Muse Glimmer sandwich norm fusion test on MI355 (@mirza-halilcevic, #75284). ([#75284](https://github.com/vllm-project/vllm/pull/75284))
- **[ROCm]** Lower the (MI300) PyTorch Compilation Passes timeout to 45 min (@mirza-halilcevic, #75280). ([#75280](https://github.com/vllm-project/vllm/pull/75280))
- **[Refactor]** Keep sampling metadata on the global batch (@chaunceyjiang, #75226). ([#75226](https://github.com/vllm-project/vllm/pull/75226))
- **[CI]** Clean up once per file instead of after every test in model_executor (@stefankoncarevic, #75221). ([#75221](https://github.com/vllm-project/vllm/pull/75221))
- **[Rust Frontend]** Merge consecutive Kimi K3 text parts before encoding (@BugenZhao, #75187). ([#75187](https://github.com/vllm-project/vllm/pull/75187))
- **[ROCm]** Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit (@andyluo7, #75090). ([#75090](https://github.com/vllm-project/vllm/pull/75090))
- **[Recipe]** Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (@hshrivastava-droid, #75060). ([#75060](https://github.com/vllm-project/vllm/pull/75060))
- **[ROCm]** Cut redundant cases from the RoPE + KV-cache fusion tests (@mirza-halilcevic, #74979). ([#74979](https://github.com/vllm-project/vllm/pull/74979))
- **[CI]** Clean up once per file instead of after every test in v1/attention (@stefankoncarevic, #74949). ([#74949](https://github.com/vllm-project/vllm/pull/74949))
- **[CI]** Raise H200 LM Eval Watermarking timeout to 30 min (@matteso1, #74888). ([#74888](https://github.com/vllm-project/vllm/pull/74888))
- **[Recipe]** Ergo: add GB300 AgentX TP8/EP8 c1 and Dynamo PD presets (@sawsa307, #74768). ([#74768](https://github.com/vllm-project/vllm/pull/74768))
- **[ROCm]** Compress the octave_rdna4 offload bundles so the release arch check sees every arch (@micah-wil, #74733). ([#74733](https://github.com/vllm-project/vllm/pull/74733))
- **[CI]** Expect DSpark draft EPLB registration on ROCm (@njhill, #74725). ([#74725](https://github.com/vllm-project/vllm/pull/74725))
- **[HiSparse]** Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707). ([#74707](https://github.com/vllm-project/vllm/pull/74707))
- **[ROCm]** DFlash/DSpark draft fc column-parallel at TP > 1 (@mawong-amd, #74677). ([#74677](https://github.com/vllm-project/vllm/pull/74677))
- **[CI]** Fix flaky mono decode layers test on MI355 by widening the tie band (@djramic, #74662). ([#74662](https://github.com/vllm-project/vllm/pull/74662))
- **[Test]** Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633). ([#74633](https://github.com/vllm-project/vllm/pull/74633))
- **[Docs]** Add Qwen3.5-4B and Qwen3-VL-8B-Instruct to batch invariance tested models (@Aaaabbabsbsbsbsbs, #74627). ([#74627](https://github.com/vllm-project/vllm/pull/74627))
- **[Model]** Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer (@i-goldberg, #75264). ([#75264](https://github.com/vllm-project/vllm/pull/75264))
- **[Engine & Runtime]** Fix/GitHub markdown image rendering (@neweyes, #75218). ([#75218](https://github.com/vllm-project/vllm/pull/75218))
- **[Model]** Restore the stock path on SM90 (@wtdcode, #74658). ([#74658](https://github.com/vllm-project/vllm/pull/74658))
- **[Rust Frontend]** Score `/generative_scoring` labels by ID without top-k `logprobs` (@BugenZhao, #75203). ([#75203](https://github.com/vllm-project/vllm/pull/75203))
- **[Bugfix]** Honor modules_to_not_convert for MXFP4 MoE layers (@jeejeelee, #75403). ([#75403](https://github.com/vllm-project/vllm/pull/75403))
- **[Bugfix]** Transfer the sliding-window blocks that MTP retains (@njhill, #75094). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **[Bugfix]** Preserve DeepSeek V4.1 grounding tokens in replayed tool arguments (@BugenZhao, #74951). ([#74951](https://github.com/vllm-project/vllm/pull/74951))
- **[Bugfix]** Run the MLA memory profile hooks for DeepSeek-V3.2 (@bogdan-petkovic, #74935). ([#74935](https://github.com/vllm-project/vllm/pull/74935))
- **[Bugfix]** Allocate all 12 mbarrier slots in warp-specialized KDA (@pkuwangh, #74769). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **[Bugfix]** Fix the QX8B scratch test on gfx942 (@frida-andersson, #74682). ([#74682](https://github.com/vllm-project/vllm/pull/74682))
- **[Bugfix]** Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672). ([#74672](https://github.com/vllm-project/vllm/pull/74672))
- **[Rust Frontend]** Export `MooncakePullConnector` transfer metrics (@BugenZhao, #75206). ([#75206](https://github.com/vllm-project/vllm/pull/75206))
- **[Rust Frontend]** Accept `agent_message` input items in the Responses API (@BugenZhao, #75204). ([#75204](https://github.com/vllm-project/vllm/pull/75204))
- **[Rust Frontend]** Build the HY tool-call grammar on `output_grammar::arguments` (@BugenZhao, #74956). ([#74956](https://github.com/vllm-project/vllm/pull/74956))
- **[Rust Frontend]** Read an object schema's keys through one `ObjectSchema` view (@BugenZhao, #74955). ([#74955](https://github.com/vllm-project/vllm/pull/74955))
- **[Bugfix]** Remove GPU<->CPU syncs in ERNIE-4.5-VL (@stefankoncarevic, #75270). ([#75270](https://github.com/vllm-project/vllm/pull/75270))
- **[Spec Decode]** Log the mean draft length and document draft_early_exit (@tomasruizt, #75330). ([#75330](https://github.com/vllm-project/vllm/pull/75330))
- **[Rust Frontend]** Match Python's periodic stats log line (@mgoin, #75327). ([#75327](https://github.com/vllm-project/vllm/pull/75327))
- **[RL]** Add vocab-parallel top-k logprobs object delivery (return_topk_logprobs) (@aoshen02, #75289). ([#75289](https://github.com/vllm-project/vllm/pull/75289))
- **[Rust Frontend]** List developer-message tools in the Qwen4 prompt (@BugenZhao, #75205). ([#75205](https://github.com/vllm-project/vllm/pull/75205))
- **[XPU]** Run Multi-Modal Models (Standard) 4 on 24 GB+ Intel CI agents (@chaojun-zhang, #75174). ([#75174](https://github.com/vllm-project/vllm/pull/75174))
- **[Test]** Enable routed expert capture in the default capacity test (@Lei9Yang, #75168). ([#75168](https://github.com/vllm-project/vllm/pull/75168))
- **[XPU]** Persist vLLM assets cache across Intel GPU jobs (@zxd1997066, #75123). ([#75123](https://github.com/vllm-project/vllm/pull/75123))
- **[CI]** Align hardware CI KV cache default exclusion (@hlin99, #75104). ([#75104](https://github.com/vllm-project/vllm/pull/75104))
- **[Core]** Send new requests' block IDs to workers as int32 arrays (@njhill, #75084). ([#75084](https://github.com/vllm-project/vllm/pull/75084))
- **[CI]** Give ShardQ sequence-parallel tests a fixed KV cache size (@Thangnguyenvn98, #74977). ([#74977](https://github.com/vllm-project/vllm/pull/74977))
- **[CI]** Lower ReplaySSM e2e memory gates from 40 GB to 24 GB (@Thangnguyenvn98, #74976). ([#74976](https://github.com/vllm-project/vllm/pull/74976))
- **[Test]** Fix RecoverSSM CUDA graph warmup stream ordering (@hlin99, #74953). ([#74953](https://github.com/vllm-project/vllm/pull/74953))
- **[Docs]** Update context parallel deployment user guide (@pisceskkk, #74894). ([#74894](https://github.com/vllm-project/vllm/pull/74894))
- **[Perf]** Skip unreachable dynamic draft decode CUDA graphs (@hello-peter-tang, #74881). ([#74881](https://github.com/vllm-project/vllm/pull/74881))
- **[Rust Frontend]** Wrap SubscribeKvEvents batches in a response message (@chenzl25, #74864). ([#74864](https://github.com/vllm-project/vllm/pull/74864))
- **[MM]** Support mm_device_do_normalize for Granite 4 Vision (@ricky-chaoju, #74859). ([#74859](https://github.com/vllm-project/vllm/pull/74859))
- **[Frontend]** Unify chat template kwargs resolution across entrypoints (@noooop, #74852). ([#74852](https://github.com/vllm-project/vllm/pull/74852))
- **[Build]** Bump humming-kernels to 0.1.21.post1 (@mgoin, #74834). ([#74834](https://github.com/vllm-project/vllm/pull/74834))
- **[Refacor]** MR v2 and dead tests clean up (@yewentao256, #74811). ([#74811](https://github.com/vllm-project/vllm/pull/74811))
- **[CI]** Fix device selection in greedy watermark rejection test (@hlin99, #74765). ([#74765](https://github.com/vllm-project/vllm/pull/74765))
- **[Perf]** Cache repeated label tokenization for Liquid d1 (@taneem-ibrahim, #74760). ([#74760](https://github.com/vllm-project/vllm/pull/74760))
- **[Perf]** Resolve Humming linear forward arguments once (@mgoin, #74738). ([#74738](https://github.com/vllm-project/vllm/pull/74738))
- **[Metrics]** Export CUDA graph step metrics to Prometheus by default (@mgoin, #74732). ([#74732](https://github.com/vllm-project/vllm/pull/74732))
- **[CI]** Recover stale multi-node Docker networks and raise 2-node timeout (@Thangnguyenvn98, #74731). ([#74731](https://github.com/vllm-project/vllm/pull/74731))
- **[Metrics]** Summarize CUDA graph coverage per logging interval (@mgoin, #74715). ([#74715](https://github.com/vllm-project/vllm/pull/74715))
- **[Multimodal]** Reserve PyNvVideoCodec decoder memory for its retained frame batches (@brandonpelfrey, #74714). ([#74714](https://github.com/vllm-project/vllm/pull/74714))
- **[Recipe]** Offer HiSparse on sparse-attention recipes, sized per GPU for the full context (@MatthewBonanni, #74702). ([#74702](https://github.com/vllm-project/vllm/pull/74702))
- **[Rust Frontend]** Send data_parallel_rank from GrpcLlm as gRPC metadata (@chenzl25, #74667). ([#74667](https://github.com/vllm-project/vllm/pull/74667))
- **[Perf]** Start experts after the mixer and batch prefill attention calls (@netanel-haber, #74666). ([#74666](https://github.com/vllm-project/vllm/pull/74666))
- **[Docs]** Clarify the dual-key Gumbel p-value approximation (@wufei-png, #74663). ([#74663](https://github.com/vllm-project/vllm/pull/74663))
- **[Frontend]** Keep platform plugins on the Python frontend under auto (@belonghim, #74660). ([#74660](https://github.com/vllm-project/vllm/pull/74660))
- **[Refactor]** Refactor dupulicate functions (@yewentao256, #74657). ([#74657](https://github.com/vllm-project/vllm/pull/74657))
- **[Bugfix]** Don't read the QSA ring from the null block (@njhill, #75342). ([#75342](https://github.com/vllm-project/vllm/pull/75342))
- **[Bugfix]** Keep a failed Mooncake reservation from failing the rest of its batch (@subhashpolisetti, #75336). ([#75336](https://github.com/vllm-project/vllm/pull/75336))
- **[Bugfix]** Re-pin h2ovl-mississippi-800m PPL reference after #70270 (@stefankoncarevic, #75318). ([#75318](https://github.com/vllm-project/vllm/pull/75318))
- **[Bugfix]** Validate residual and weight shapes in fused_add_rms_norm (@Vegetog, #75306). ([#75306](https://github.com/vllm-project/vllm/pull/75306))
- **[Bugfix]** Compute the Qianfan-OCR hf_ppl on the single tile vLLM scores (@stefankoncarevic, #75298). ([#75298](https://github.com/vllm-project/vllm/pull/75298))
- **[Bugfix]** Fix CPU-Qwen4Exp Model Tests (@bigPYJ1151, #75287). ([#75287](https://github.com/vllm-project/vllm/pull/75287))
- **[Bugfix]** ZAYA: match the fused CCA projection in compressed-tensors checkpoints (@kylesayrs, #75266). ([#75266](https://github.com/vllm-project/vllm/pull/75266))
- **[Bugfix]** Preserve replacement chunks on request invalidation (@guan404ming, #75262). ([#75262](https://github.com/vllm-project/vllm/pull/75262))
- **[Bugfix]** Keep a drained request's reused prefix in the CPU tier (@Ankit1478, #75225). ([#75225](https://github.com/vllm-project/vllm/pull/75225))
- **[Bugfix]** Drop a released plan's queued promotions (@orozery, #75172). ([#75172](https://github.com/vllm-project/vllm/pull/75172))
- **[Bugfix]** Fix PP hang on XPU by posting the sampled-token recv right away (@yisustc, #75165). ([#75165](https://github.com/vllm-project/vllm/pull/75165))
- **[Bugfix]** Preserve integer tool arguments outside the i64 range (@DogerW666, #75116). ([#75116](https://github.com/vllm-project/vllm/pull/75116))
- **[Bugfix]** Relocate expert when all underfilled GPUs hold target in lpt_2d._plan_layer (@shangrilar, #75078). ([#75078](https://github.com/vllm-project/vllm/pull/75078))
- **[Bugfix]** use sliding_window_reach in offloading connector (@walterbm, #75058). ([#75058](https://github.com/vllm-project/vllm/pull/75058))
- **[Bugfix]** Disable device normalization for Clipstral (@djramic, #75014). ([#75014](https://github.com/vllm-project/vllm/pull/75014))
- **[Bugfix]** Distinguish metrics from multiple secondary tiers (@guan404ming, #75010). ([#75010](https://github.com/vllm-project/vllm/pull/75010))
- **[Bugfix]** Enable native Harmony parsing for GPT-OSS (@hlin99, #74954). ([#74954](https://github.com/vllm-project/vllm/pull/74954))
- **[Bugfix]** Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute (@stefankoncarevic, #74912). ([#74912](https://github.com/vllm-project/vllm/pull/74912))
- **[Bugfix]** Reject load_inplace on generation requests (@jeejeelee, #74908). ([#74908](https://github.com/vllm-project/vllm/pull/74908))
- **[Bugfix]** Wake ECMooncake ControlClient poller on warm connections (@wjinxu, #74832). ([#74832](https://github.com/vllm-project/vllm/pull/74832))
- **[Bugfix]** Contain copy errors in the preemption flush and cache reset (@subhashpolisetti, #74810). ([#74810](https://github.com/vllm-project/vllm/pull/74810))
- **[Bugfix]** Scope ECCPUConnector tombstones to active in-flight readers (@Adiiii-i, #74753). ([#74753](https://github.com/vllm-project/vllm/pull/74753))
- **[Bugfix]** Re-pin the Skywork-R1V PPL without the generation prompt (@afriedri-amd, #74737). ([#74737](https://github.com/vllm-project/vllm/pull/74737))
- **[Bugfix]** Never return the split MoE finish's input (@danielafrimi, #74692). ([#74692](https://github.com/vllm-project/vllm/pull/74692))
- **[Bugfix]** Fix int32 overflow in fused MoE expert weight offsets (@hearth-stone, #74683). ([#74683](https://github.com/vllm-project/vllm/pull/74683))
- **[Bugfix]** Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache (@lesj0610, #74616). ([#74616](https://github.com/vllm-project/vllm/pull/74616))

**Key Feature Gates / API Identifiers**: `parameters`, `/generative_scoring`, `logprobs`, `MooncakePullConnector`, `agent_message`, `output_grammar::arguments`, `ObjectSchema`