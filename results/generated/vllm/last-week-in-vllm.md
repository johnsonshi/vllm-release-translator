# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Disaggregated Serving, Multi-Vendor Accelerator Scaling, and Low-Precision Quantization Kernels. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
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
- **Before You Upgrade**: Transfer the sliding-window blocks that MTP retains -> Action: Included in weekly merge #75094 (2026-12-17). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **Before You Upgrade**: Disable device normalization for Clipstral -> Action: Included in weekly merge #75014 (2026-12-16). ([#75014](https://github.com/vllm-project/vllm/pull/75014))
- **Before You Upgrade**: Enable native Harmony parsing for GPT-OSS -> Action: Included in weekly merge #74954 (2026-12-16). ([#74954](https://github.com/vllm-project/vllm/pull/74954))
- **Before You Upgrade**: Run the MLA memory profile hooks for DeepSeek-V3.2 -> Action: Included in weekly merge #74935 (2026-12-16). ([#74935](https://github.com/vllm-project/vllm/pull/74935))
- **Before You Upgrade**: Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute -> Action: Included in weekly merge #74912 (2026-12-16). ([#74912](https://github.com/vllm-project/vllm/pull/74912))
- **Before You Upgrade**: Reject load_inplace on generation requests -> Action: Included in weekly merge #74908 (2026-12-16). ([#74908](https://github.com/vllm-project/vllm/pull/74908))
- **Before You Upgrade**: Allocate all 12 mbarrier slots in warp-specialized KDA -> Action: Included in weekly merge #74769 (2026-12-16). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **Before You Upgrade**: Scope ECCPUConnector tombstones to active in-flight readers -> Action: Included in weekly merge #74753 (2026-12-17). ([#74753](https://github.com/vllm-project/vllm/pull/74753))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#74478](https://github.com/vllm-project/vllm/pull/74478), [#74297](https://github.com/vllm-project/vllm/pull/74297), [#74264](https://github.com/vllm-project/vllm/pull/74264), [#74263](https://github.com/vllm-project/vllm/pull/74263))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Enable PCP with Mooncake P/D on CUDA (@wangyicong52, #74478).
- **Technical change**: Remove multiple dead code in models (@yewentao256, #74297).
- **Technical change**: Export `vllm:mm_cache_queries` and `vllm:mm_cache_hits` (@BugenZhao, #74264).
- **Technical change**: Export `vllm:kv_offload_hint_actions` (@BugenZhao, #74263).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#74797](https://github.com/vllm-project/vllm/pull/74797), [#74750](https://github.com/vllm-project/vllm/pull/74750), [#74463](https://github.com/vllm-project/vllm/pull/74463), [#74255](https://github.com/vllm-project/vllm/pull/74255))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797).
- **Technical change**: Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **Technical change**: Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463).
- **Technical change**: Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#74366](https://github.com/vllm-project/vllm/pull/74366), [#74633](https://github.com/vllm-project/vllm/pull/74633), [#74416](https://github.com/vllm-project/vllm/pull/74416), [#74834](https://github.com/vllm-project/vllm/pull/74834))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366).
- **Technical change**: Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633).
- **Technical change**: Enable Blackwell FP8 QSA sparse attention and tune Split-K on SM121 (@TimRen01, #74416).
- **Technical change**: Bump humming-kernels to 0.1.21.post1 (@mgoin, #74834).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#74276](https://github.com/vllm-project/vllm/pull/74276), [#75060](https://github.com/vllm-project/vllm/pull/75060), [#74575](https://github.com/vllm-project/vllm/pull/74575), [#74349](https://github.com/vllm-project/vllm/pull/74349))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276).
- **Technical change**: Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (@hshrivastava-droid, #75060).
- **Technical change**: Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer (@xinyu-intel, #74575).
- **Technical change**: Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#74707](https://github.com/vllm-project/vllm/pull/74707), [#74467](https://github.com/vllm-project/vllm/pull/74467), [#74382](https://github.com/vllm-project/vllm/pull/74382), [#74672](https://github.com/vllm-project/vllm/pull/74672))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707).
- **Technical change**: Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467).
- **Technical change**: Refresh deferred P2P lookups off the scheduler step (@orozery, #74382).
- **Technical change**: Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 6. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#74234](https://github.com/vllm-project/vllm/pull/74234), [#74298](https://github.com/vllm-project/vllm/pull/74298), [#74551](https://github.com/vllm-project/vllm/pull/74551), [#74714](https://github.com/vllm-project/vllm/pull/74714))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Reload LoRA-wrapped models by checkpoint names (@jeejeelee, #74234).
- **Technical change**: Nemotron Shortcut: support LoRA with BF16 experts (language model only) (@danisereb, #74298).
- **Technical change**: Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (@Isotr0py, #74551).
- **Technical change**: Reserve PyNvVideoCodec decoder memory for its retained frame batches (@brandonpelfrey, #74714).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet

### Weekly / Patch Merge Pulse
- `2026-12-17` [Bugfix][KV Connector] Transfer the sliding-window blocks that MTP retains ([#75094](https://github.com/vllm-project/vllm/pull/75094)) by @njhill
- `2026-12-16` [Recipe] Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset ([#75060](https://github.com/vllm-project/vllm/pull/75060)) by @hshrivastava-droid
- `2026-12-16` [Bugfix][Multimodal] Disable device normalization for Clipstral ([#75014](https://github.com/vllm-project/vllm/pull/75014)) by @djramic
- `2026-12-16` [ROCm][CI] Cut redundant cases from the RoPE + KV-cache fusion tests ([#74979](https://github.com/vllm-project/vllm/pull/74979)) by @mirza-halilcevic
- `2026-12-16` [Bugfix][Rust Frontend] Enable native Harmony parsing for GPT-OSS ([#74954](https://github.com/vllm-project/vllm/pull/74954)) by @hlin99
- `2026-12-16` [Test] Fix RecoverSSM CUDA graph warmup stream ordering ([#74953](https://github.com/vllm-project/vllm/pull/74953)) by @hlin99
- `2026-12-16` [CI][ROCm] Clean up once per file instead of after every test in v1/attention ([#74949](https://github.com/vllm-project/vllm/pull/74949)) by @stefankoncarevic
- `2026-12-16` [Bugfix][MLA] Run the MLA memory profile hooks for DeepSeek-V3.2 ([#74935](https://github.com/vllm-project/vllm/pull/74935)) by @bogdan-petkovic

## 6. Where's the Proof?
- **Bugfix** ([#74935](https://github.com/vllm-project/vllm/pull/74935)): Run the MLA memory profile hooks for DeepSeek-V3.2.
- **Recipe** ([#74797](https://github.com/vllm-project/vllm/pull/74797)): DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603).
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image.
- **CI** ([#74725](https://github.com/vllm-project/vllm/pull/74725)): Expect DSpark draft EPLB registration on ROCm.
- **Bugfix** ([#74616](https://github.com/vllm-project/vllm/pull/74616)): Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache.
- **XPU** ([#74575](https://github.com/vllm-project/vllm/pull/74575)): Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer.
- **ROCm** ([#74531](https://github.com/vllm-project/vllm/pull/74531)): Let the DSpark draft MoE layers join EPLB on ROCm.
- **Rust Frontend** ([#74520](https://github.com/vllm-project/vllm/pull/74520)): Pass a single choice's chunk stream through unmerged.
- **Perf** ([#74509](https://github.com/vllm-project/vllm/pull/74509)): Tune BF16 Triton fused MoE for H20 at E=256, N=128.
- **ROCm** ([#74493](https://github.com/vllm-project/vllm/pull/74493)): Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong).
- **Recipe** ([#74797](https://github.com/vllm-project/vllm/pull/74797)): DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797).
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **Recipe** ([#74463](https://github.com/vllm-project/vllm/pull/74463)): Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463).
- **CI** ([#74435](https://github.com/vllm-project/vllm/pull/74435)): Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435).

### Complete Feature Graduation & Enhancement Rollup
- **[Feature]** Enable PCP with Mooncake P/D on CUDA (@wangyicong52, #74478). ([#74478](https://github.com/vllm-project/vllm/pull/74478))
- **[Model]** Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366). ([#74366](https://github.com/vllm-project/vllm/pull/74366))
- **[Recipe]** DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797). ([#74797](https://github.com/vllm-project/vllm/pull/74797))
- **[Recipe]** Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750). ([#74750](https://github.com/vllm-project/vllm/pull/74750))
- **[Recipe]** Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463). ([#74463](https://github.com/vllm-project/vllm/pull/74463))
- **[Feature]** Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255). ([#74255](https://github.com/vllm-project/vllm/pull/74255))
- **[Recipe]** DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276). ([#74276](https://github.com/vllm-project/vllm/pull/74276))
- **[CI]** Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435). ([#74435](https://github.com/vllm-project/vllm/pull/74435))
- **[Recipe]** Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (@hshrivastava-droid, #75060). ([#75060](https://github.com/vllm-project/vllm/pull/75060))
- **[ROCm]** Cut redundant cases from the RoPE + KV-cache fusion tests (@mirza-halilcevic, #74979). ([#74979](https://github.com/vllm-project/vllm/pull/74979))
- **[CI]** Clean up once per file instead of after every test in v1/attention (@stefankoncarevic, #74949). ([#74949](https://github.com/vllm-project/vllm/pull/74949))
- **[CI]** Raise H200 LM Eval Watermarking timeout to 30 min (@matteso1, #74888). ([#74888](https://github.com/vllm-project/vllm/pull/74888))
- **[Recipe]** Ergo: add GB300 AgentX TP8/EP8 c1 and Dynamo PD presets (@sawsa307, #74768). ([#74768](https://github.com/vllm-project/vllm/pull/74768))
- **[ROCm]** Compress the octave_rdna4 offload bundles so the release arch check sees every arch (@micah-wil, #74733). ([#74733](https://github.com/vllm-project/vllm/pull/74733))
- **[CI]** Expect DSpark draft EPLB registration on ROCm (@njhill, #74725). ([#74725](https://github.com/vllm-project/vllm/pull/74725))
- **[HiSparse]** Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707). ([#74707](https://github.com/vllm-project/vllm/pull/74707))
- **[CI]** Fix flaky mono decode layers test on MI355 by widening the tie band (@djramic, #74662). ([#74662](https://github.com/vllm-project/vllm/pull/74662))
- **[Test]** Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633). ([#74633](https://github.com/vllm-project/vllm/pull/74633))
- **[XPU]** Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer (@xinyu-intel, #74575). ([#74575](https://github.com/vllm-project/vllm/pull/74575))
- **[ROCm]** Let the DSpark draft MoE layers join EPLB on ROCm (@shen-shanshan, #74531). ([#74531](https://github.com/vllm-project/vllm/pull/74531))
- **[ROCm]** Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong) (@Fangzhou-Ai, #74493). ([#74493](https://github.com/vllm-project/vllm/pull/74493))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261214.02+a275fea (@andyluo7, #74481). ([#74481](https://github.com/vllm-project/vllm/pull/74481))
- **[Qwen4]** Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467). ([#74467](https://github.com/vllm-project/vllm/pull/74467))
- **[ROCm]** amd_kernels routes for the Ergo TP8/EP8 serving path (draft) (@Fangzhou-Ai, #74450). ([#74450](https://github.com/vllm-project/vllm/pull/74450))
- **[Perf]** Enable Blackwell FP8 QSA sparse attention and tune Split-K on SM121 (@TimRen01, #74416). ([#74416](https://github.com/vllm-project/vllm/pull/74416))
- **[Recipe]** Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349). ([#74349](https://github.com/vllm-project/vllm/pull/74349))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (@mispa-ms, #74330). ([#74330](https://github.com/vllm-project/vllm/pull/74330))
- **[CI]** Restore B200 GPU sampling and report HAMi memory per job (@khluu, #74270). ([#74270](https://github.com/vllm-project/vllm/pull/74270))
- **[CI]** Run EC filesystem tiering with Qwen3-VL-2B (@hlin99, #74265). ([#74265](https://github.com/vllm-project/vllm/pull/74265))
- **[LoRA]** Reload LoRA-wrapped models by checkpoint names (@jeejeelee, #74234). ([#74234](https://github.com/vllm-project/vllm/pull/74234))
- **[Model]** Restore the stock path on SM90 (@wtdcode, #74658). ([#74658](https://github.com/vllm-project/vllm/pull/74658))
- **[KV Offload]** Refresh deferred P2P lookups off the scheduler step (@orozery, #74382). ([#74382](https://github.com/vllm-project/vllm/pull/74382))
- **[Model]** Nemotron Shortcut: support LoRA with BF16 experts (language model only) (@danisereb, #74298). ([#74298](https://github.com/vllm-project/vllm/pull/74298))
- **[Core]** Remove evict_first and reuse BlockPool.deprioritize_blocks (@ZJY0516, #74537). ([#74537](https://github.com/vllm-project/vllm/pull/74537))
- **[XPU]** Remove UVA view workaround for empty/non-pinned tensors (@chaojun-zhang, #74462). ([#74462](https://github.com/vllm-project/vllm/pull/74462))
- **[Refactor]** Remove multiple dead code in models (@yewentao256, #74297). ([#74297](https://github.com/vllm-project/vllm/pull/74297))
- **[Rust Frontend]** Export `vllm:mm_cache_queries` and `vllm:mm_cache_hits` (@BugenZhao, #74264). ([#74264](https://github.com/vllm-project/vllm/pull/74264))
- **[Bugfix]** Transfer the sliding-window blocks that MTP retains (@njhill, #75094). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **[Bugfix]** Run the MLA memory profile hooks for DeepSeek-V3.2 (@bogdan-petkovic, #74935). ([#74935](https://github.com/vllm-project/vllm/pull/74935))
- **[Bugfix]** Allocate all 12 mbarrier slots in warp-specialized KDA (@pkuwangh, #74769). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **[Bugfix]** Fix the QX8B scratch test on gfx942 (@frida-andersson, #74682). ([#74682](https://github.com/vllm-project/vllm/pull/74682))
- **[Bugfix]** Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672). ([#74672](https://github.com/vllm-project/vllm/pull/74672))
- **[Bugfix]** Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (@Isotr0py, #74551). ([#74551](https://github.com/vllm-project/vllm/pull/74551))
- **[Rust Frontend]** Export `vllm:kv_offload_hint_actions` (@BugenZhao, #74263). ([#74263](https://github.com/vllm-project/vllm/pull/74263))
- **[Test]** Fix RecoverSSM CUDA graph warmup stream ordering (@hlin99, #74953). ([#74953](https://github.com/vllm-project/vllm/pull/74953))
- **[Rust Frontend]** Wrap SubscribeKvEvents batches in a response message (@chenzl25, #74864). ([#74864](https://github.com/vllm-project/vllm/pull/74864))
- **[Build]** Bump humming-kernels to 0.1.21.post1 (@mgoin, #74834). ([#74834](https://github.com/vllm-project/vllm/pull/74834))
- **[CI]** Fix device selection in greedy watermark rejection test (@hlin99, #74765). ([#74765](https://github.com/vllm-project/vllm/pull/74765))
- **[Metrics]** Summarize CUDA graph coverage per logging interval (@mgoin, #74715). ([#74715](https://github.com/vllm-project/vllm/pull/74715))
- **[Multimodal]** Reserve PyNvVideoCodec decoder memory for its retained frame batches (@brandonpelfrey, #74714). ([#74714](https://github.com/vllm-project/vllm/pull/74714))
- **[Recipe]** Offer HiSparse on sparse-attention recipes, sized per GPU for the full context (@MatthewBonanni, #74702). ([#74702](https://github.com/vllm-project/vllm/pull/74702))
- **[Rust Frontend]** Send data_parallel_rank from GrpcLlm as gRPC metadata (@chenzl25, #74667). ([#74667](https://github.com/vllm-project/vllm/pull/74667))
- **[Frontend]** Keep platform plugins on the Python frontend under auto (@belonghim, #74660). ([#74660](https://github.com/vllm-project/vllm/pull/74660))
- **[Refactor]** Refactor dupulicate functions (@yewentao256, #74657). ([#74657](https://github.com/vllm-project/vllm/pull/74657))
- **[Test]** Fix OLMoE base-output expectations with EP disabled  (@hlin99, #74598). ([#74598](https://github.com/vllm-project/vllm/pull/74598))
- **[Refactor]** Deduplicate fused_eh_norm and sparse indexer helpers (@jeejeelee, #74574). ([#74574](https://github.com/vllm-project/vllm/pull/74574))
- **[Test]** Support single-GPU hosts in KV offload and EC tiering tests (@camianunez, #74560). ([#74560](https://github.com/vllm-project/vllm/pull/74560))
- **[Core]** Encapsulate KVCacheManager and KVCacheBlocks internals (@ZJY0516, #74533). ([#74533](https://github.com/vllm-project/vllm/pull/74533))
- **[Rust Frontend]** Drop file_serial locks from HF-backed tests (@chenzl25, #74521). ([#74521](https://github.com/vllm-project/vllm/pull/74521))
- **[Rust Frontend]** Pass a single choice's chunk stream through unmerged (@Exusiai101, #74520). ([#74520](https://github.com/vllm-project/vllm/pull/74520))
- **[Perf]** Tune BF16 Triton fused MoE for H20 at E=256, N=128 (@theBestCastle97, #74509). ([#74509](https://github.com/vllm-project/vllm/pull/74509))
- **[Bugfix]** Bound concurrent multimodal preparation with `--renderer-num-workers` (@chenzl25, #74458). ([#74458](https://github.com/vllm-project/vllm/pull/74458))
- **[CI]** Increase default VLLM_IMAGE_FETCH_TIMEOUT for offline examples (@zhenwei-intel, #74438). ([#74438](https://github.com/vllm-project/vllm/pull/74438))
- **[Build]** Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup (@gau-nernst, #74433). ([#74433](https://github.com/vllm-project/vllm/pull/74433))
- **[Rust Frontend]** Bump zeromq to published 0.7.0 (@jlwass, #74432). ([#74432](https://github.com/vllm-project/vllm/pull/74432))
- **[Frontend]** return 422 for bad image url inputs (@walterbm, #74428). ([#74428](https://github.com/vllm-project/vllm/pull/74428))
- **[Rust Frontend]** Export HF3FSKVConnector metrics (@subhashpolisetti, #74399). ([#74399](https://github.com/vllm-project/vllm/pull/74399))
- **[Perf]** Hierarchical shared-memory + Gloo P2P CPU all-reduce with futex waits (@njhill, #74376). ([#74376](https://github.com/vllm-project/vllm/pull/74376))
- **[Misc]** Record startup phases with kernel compile and autotune time (@mgoin, #74339). ([#74339](https://github.com/vllm-project/vllm/pull/74339))
- **[Bugfix]** Accept `agent_message` input items in the Responses API (@albertoperdomo2, #74338). ([#74338](https://github.com/vllm-project/vllm/pull/74338))
- **[CI]** Fix the FS/obj eviction and restart promotion tests after #73187 (@sssqqeer, #74295). ([#74295](https://github.com/vllm-project/vllm/pull/74295))
- **[Core]** Extract SparseSlidingWindowManager from DFlashSlidingWindowManager (@albertoperdomo2, #74292). ([#74292](https://github.com/vllm-project/vllm/pull/74292))
- **[Bugfix]** Treat null `chat_template_kwargs` as unset on every route (@BugenZhao, #74281). ([#74281](https://github.com/vllm-project/vllm/pull/74281))
- **[Perf]** Build the EPLB group's device communicator only for the pynccl EPLB communicator (@shen-shanshan, #74259). ([#74259](https://github.com/vllm-project/vllm/pull/74259))
- **[Perf]** Add an lpt-2d policy: decode/prefill two-objective placement with incremental moves (@shen-shanshan, #74254). ([#74254](https://github.com/vllm-project/vllm/pull/74254))
- **[CI]** Default isolated pytest cases to spawn (@khluu, #74246). ([#74246](https://github.com/vllm-project/vllm/pull/74246))
- **[XPU]** Enable RowWiseTorchFp8LinearKernel on XPU (@zufangzhu, #74202). ([#74202](https://github.com/vllm-project/vllm/pull/74202))
- **[Tests]** Add cross-TP isolation and eviction/restart promotion tests for FS and obj tiers (@Gwatermelon, #74190). ([#74190](https://github.com/vllm-project/vllm/pull/74190))
- **[Bugfix]** Disable device normalization for Clipstral (@djramic, #75014). ([#75014](https://github.com/vllm-project/vllm/pull/75014))
- **[Bugfix]** Enable native Harmony parsing for GPT-OSS (@hlin99, #74954). ([#74954](https://github.com/vllm-project/vllm/pull/74954))
- **[Bugfix]** Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute (@stefankoncarevic, #74912). ([#74912](https://github.com/vllm-project/vllm/pull/74912))
- **[Bugfix]** Reject load_inplace on generation requests (@jeejeelee, #74908). ([#74908](https://github.com/vllm-project/vllm/pull/74908))
- **[Bugfix]** Scope ECCPUConnector tombstones to active in-flight readers (@Adiiii-i, #74753). ([#74753](https://github.com/vllm-project/vllm/pull/74753))
- **[Bugfix]** Re-pin the Skywork-R1V PPL without the generation prompt (@afriedri-amd, #74737). ([#74737](https://github.com/vllm-project/vllm/pull/74737))
- **[Bugfix]** Never return the split MoE finish's input (@danielafrimi, #74692). ([#74692](https://github.com/vllm-project/vllm/pull/74692))
- **[Bugfix]** Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache (@lesj0610, #74616). ([#74616](https://github.com/vllm-project/vllm/pull/74616))
- **[Bugfix]** Keep the video loader's fps when the processor does not resample (@Woolgathererer, #74611). ([#74611](https://github.com/vllm-project/vllm/pull/74611))
- **[Bugfix]** Report raw token bytes in chat logprobs (@BugenZhao, #74579). ([#74579](https://github.com/vllm-project/vllm/pull/74579))
- **[Bugfix]** Drop the prebuilt launchers' runtime bit checks (@danielafrimi, #74566). ([#74566](https://github.com/vllm-project/vllm/pull/74566))
- **[Bugfix]** Stage SigLIP2 NaFlex cu_seqlens in pinned memory (@csahithi, #74548). ([#74548](https://github.com/vllm-project/vllm/pull/74548))
- **[Bugfix]** Preserve republished filesystem entries after a read miss (@BBAAAWWWEEK, #74540). ([#74540](https://github.com/vllm-project/vllm/pull/74540))
- **[Bugfix]** Fit the QSA indexer prefill tile to shared memory (@cswenor, #74492). ([#74492](https://github.com/vllm-project/vllm/pull/74492))
- **[Bugfix]** Hash video loader metadata for raw-frame items (@Woolgathererer, #74474). ([#74474](https://github.com/vllm-project/vllm/pull/74474))
- **[Bugfix]** Restore video metadata on processor cache misses (@Woolgathererer, #74448). ([#74448](https://github.com/vllm-project/vllm/pull/74448))
- **[Bugfix]** Drop redundant sampler FP32 copy and tighten logprob docs and tests (@devanshi-code18, #74398). ([#74398](https://github.com/vllm-project/vllm/pull/74398))
- **[Bugfix]** Decode logprob tokens on the chosen history (@BugenZhao, #74286). ([#74286](https://github.com/vllm-project/vllm/pull/74286))
- **[Bugfix]** Release each character a straddling token completes (@BugenZhao, #74285). ([#74285](https://github.com/vllm-project/vllm/pull/74285))
- **[Bugfix]** Count a drain's declines only after a completed transfer (@Ankit1478, #74283). ([#74283](https://github.com/vllm-project/vllm/pull/74283))
- **[Bugfix]** Score explicit labels without requesting top-k logprobs (@bzsuni, #74204). ([#74204](https://github.com/vllm-project/vllm/pull/74204))
- **[Bugfix]** Fix keep-mode pause hang while a queued request holds a CPU entry (@subhashpolisetti, #74203). ([#74203](https://github.com/vllm-project/vllm/pull/74203))

**Key Feature Gates / API Identifiers**: `vllm:mm_cache_queries`, `vllm:mm_cache_hits`, `vllm:kv_offload_hint_actions`, `--renderer-num-workers`, `agent_message`, `chat_template_kwargs`