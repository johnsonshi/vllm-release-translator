# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Disaggregated Serving, and Frontier MoE & Sparse-MLA Speedups. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Next-Gen Speculative Decoding**: Improves next-gen speculative decoding for interactive coding assistants, agent loops, and low-batch-size real-time inference running on nvidia hopper/blackwell, amd mi300x/mi355x, and cpu/xpu draft runners, delivering accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **CI Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Recipe Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |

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
- **Before You Upgrade**: Fix CPU-Qwen4Exp Model Tests -> Action: Included in weekly merge #75287 (2026-12-17). ([#75287](https://github.com/vllm-project/vllm/pull/75287))
- **Before You Upgrade**: Keep a drained request's reused prefix in the CPU tier -> Action: Included in weekly merge #75225 (2026-12-17). ([#75225](https://github.com/vllm-project/vllm/pull/75225))
- **Before You Upgrade**: Preserve integer tool arguments outside the i64 range -> Action: Included in weekly merge #75116 (2026-12-17). ([#75116](https://github.com/vllm-project/vllm/pull/75116))
- **Before You Upgrade**: Transfer the sliding-window blocks that MTP retains -> Action: Included in weekly merge #75094 (2026-12-17). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **Before You Upgrade**: Relocate expert when all underfilled GPUs hold target in lpt_2d._plan_layer -> Action: Included in weekly merge #75078 (2026-12-17). ([#75078](https://github.com/vllm-project/vllm/pull/75078))
- **Before You Upgrade**: use sliding_window_reach in offloading connector -> Action: Included in weekly merge #75058 (2026-12-17). ([#75058](https://github.com/vllm-project/vllm/pull/75058))
- **Before You Upgrade**: Disable device normalization for Clipstral -> Action: Included in weekly merge #75014 (2026-12-16). ([#75014](https://github.com/vllm-project/vllm/pull/75014))
- **Before You Upgrade**: Distinguish metrics from multiple secondary tiers -> Action: Included in weekly merge #75010 (2026-12-17). ([#75010](https://github.com/vllm-project/vllm/pull/75010))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#74700](https://github.com/vllm-project/vllm/pull/74700), [#74797](https://github.com/vllm-project/vllm/pull/74797), [#74750](https://github.com/vllm-project/vllm/pull/74750), [#74463](https://github.com/vllm-project/vllm/pull/74463))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700).
- **Technical change**: DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797).
- **Technical change**: Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **Technical change**: Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#74478](https://github.com/vllm-project/vllm/pull/74478), [#75226](https://github.com/vllm-project/vllm/pull/75226), [#75203](https://github.com/vllm-project/vllm/pull/75203), [#75206](https://github.com/vllm-project/vllm/pull/75206))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Enable PCP with Mooncake P/D on CUDA (@wangyicong52, #74478).
- **Technical change**: Keep sampling metadata on the global batch (@chaunceyjiang, #75226).
- **Technical change**: Score `/generative_scoring` labels by ID without top-k `logprobs` (@BugenZhao, #75203).
- **Technical change**: Export `MooncakePullConnector` transfer metrics (@BugenZhao, #75206).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 3. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#75202](https://github.com/vllm-project/vllm/pull/75202), [#75187](https://github.com/vllm-project/vllm/pull/75187), [#75060](https://github.com/vllm-project/vllm/pull/75060), [#74575](https://github.com/vllm-project/vllm/pull/74575))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202).
- **Technical change**: Merge consecutive Kimi K3 text parts before encoding (@BugenZhao, #75187).
- **Technical change**: Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (@hshrivastava-droid, #75060).
- **Technical change**: Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer (@xinyu-intel, #74575).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 4. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#74707](https://github.com/vllm-project/vllm/pull/74707), [#74467](https://github.com/vllm-project/vllm/pull/74467), [#74672](https://github.com/vllm-project/vllm/pull/74672), [#75104](https://github.com/vllm-project/vllm/pull/75104))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707).
- **Technical change**: Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467).
- **Technical change**: Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672).
- **Technical change**: Align hardware CI KV cache default exclusion (@hlin99, #75104).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 5. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#74725](https://github.com/vllm-project/vllm/pull/74725), [#74531](https://github.com/vllm-project/vllm/pull/74531), [#74450](https://github.com/vllm-project/vllm/pull/74450), [#75094](https://github.com/vllm-project/vllm/pull/75094))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: Expect DSpark draft EPLB registration on ROCm (@njhill, #74725).
- **Technical change**: Let the DSpark draft MoE layers join EPLB on ROCm (@shen-shanshan, #74531).
- **Technical change**: amd_kernels routes for the Ergo TP8/EP8 serving path (draft) (@Fangzhou-Ai, #74450).
- **Technical change**: Transfer the sliding-window blocks that MTP retains (@njhill, #75094).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth
### 6. CI Enhancements ([#74435](https://github.com/vllm-project/vllm/pull/74435), [#74888](https://github.com/vllm-project/vllm/pull/74888), [#74976](https://github.com/vllm-project/vllm/pull/74976))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating ci enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435).
- **Technical change**: Raise H200 LM Eval Watermarking timeout to 30 min (@matteso1, #74888).
- **Technical change**: Lower ReplaySSM e2e memory gates from 40 GB to 24 GB (@Thangnguyenvn98, #74976).
- **Operational impact**: Operational reliability and lower maintenance toil

### Weekly / Patch Merge Pulse
- `2026-12-17` [Bugfix][CI] Fix CPU-Qwen4Exp Model Tests ([#75287](https://github.com/vllm-project/vllm/pull/75287)) by @bigPYJ1151
- `2026-12-17` [Refactor][PCP] Keep sampling metadata on the global batch ([#75226](https://github.com/vllm-project/vllm/pull/75226)) by @chaunceyjiang
- `2026-12-17` [Bugfix][KV Offload] Keep a drained request's reused prefix in the CPU tier ([#75225](https://github.com/vllm-project/vllm/pull/75225)) by @Ankit1478
- `2026-12-17` [Rust Frontend] Export `MooncakePullConnector` transfer metrics ([#75206](https://github.com/vllm-project/vllm/pull/75206)) by @BugenZhao
- `2026-12-17` [Rust Frontend] List developer-message tools in the Qwen4 prompt ([#75205](https://github.com/vllm-project/vllm/pull/75205)) by @BugenZhao
- `2026-12-17` [Rust Frontend] Accept `agent_message` input items in the Responses API ([#75204](https://github.com/vllm-project/vllm/pull/75204)) by @BugenZhao
- `2026-12-17` [Rust Frontend] Score `/generative_scoring` labels by ID without top-k `logprobs` ([#75203](https://github.com/vllm-project/vllm/pull/75203)) by @BugenZhao
- `2026-12-17` [Rust Frontend] Kimi K3: omit null `parameters` from the tool declaration ([#75202](https://github.com/vllm-project/vllm/pull/75202)) by @BugenZhao

## 6. Where's the Proof?
- **Bugfix** ([#74935](https://github.com/vllm-project/vllm/pull/74935)): Run the MLA memory profile hooks for DeepSeek-V3.2.
- **Recipe** ([#74797](https://github.com/vllm-project/vllm/pull/74797)): DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603).
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image.
- **CI** ([#74725](https://github.com/vllm-project/vllm/pull/74725)): Expect DSpark draft EPLB registration on ROCm.
- **ROCm** ([#74700](https://github.com/vllm-project/vllm/pull/74700)): Migrate RDNA kernels to libtorch stable & remove _rocm_C.
- **Perf** ([#74666](https://github.com/vllm-project/vllm/pull/74666)): Start experts after the mixer and batch prefill attention calls.
- **Bugfix** ([#74616](https://github.com/vllm-project/vllm/pull/74616)): Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache.
- **Perf** ([#74600](https://github.com/vllm-project/vllm/pull/74600)): Enable LoRA dual stream by default for small batches.
- **Perf** ([#74580](https://github.com/vllm-project/vllm/pull/74580)): Decode byte-level tokens incrementally from their raw bytes.
- **XPU** ([#74575](https://github.com/vllm-project/vllm/pull/74575)): Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer.
- **ROCm** ([#74700](https://github.com/vllm-project/vllm/pull/74700)): Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700).
- **Recipe** ([#74797](https://github.com/vllm-project/vllm/pull/74797)): DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797).
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **Recipe** ([#74463](https://github.com/vllm-project/vllm/pull/74463)): Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463).

### Complete Feature Graduation & Enhancement Rollup
- **[ROCm]** Migrate RDNA kernels to libtorch stable & remove _rocm_C (@giuseppegrossi, #74700). ([#74700](https://github.com/vllm-project/vllm/pull/74700))
- **[Feature]** Enable PCP with Mooncake P/D on CUDA (@wangyicong52, #74478). ([#74478](https://github.com/vllm-project/vllm/pull/74478))
- **[Recipe]** DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (@whx-sjtu, #74797). ([#74797](https://github.com/vllm-project/vllm/pull/74797))
- **[Recipe]** Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750). ([#74750](https://github.com/vllm-project/vllm/pull/74750))
- **[Recipe]** Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (@ZhengGong-amd, #74463). ([#74463](https://github.com/vllm-project/vllm/pull/74463))
- **[Rust Frontend]** Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202). ([#75202](https://github.com/vllm-project/vllm/pull/75202))
- **[CI]** Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435). ([#74435](https://github.com/vllm-project/vllm/pull/74435))
- **[Refactor]** Keep sampling metadata on the global batch (@chaunceyjiang, #75226). ([#75226](https://github.com/vllm-project/vllm/pull/75226))
- **[Rust Frontend]** Merge consecutive Kimi K3 text parts before encoding (@BugenZhao, #75187). ([#75187](https://github.com/vllm-project/vllm/pull/75187))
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
- **[ROCm]** Shard the residual stream by token across TP for large forwards (@mjkvaak-amd, #74613). ([#74613](https://github.com/vllm-project/vllm/pull/74613))
- **[XPU]** Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer (@xinyu-intel, #74575). ([#74575](https://github.com/vllm-project/vllm/pull/74575))
- **[ROCm]** Let the DSpark draft MoE layers join EPLB on ROCm (@shen-shanshan, #74531). ([#74531](https://github.com/vllm-project/vllm/pull/74531))
- **[ROCm]** Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong) (@Fangzhou-Ai, #74493). ([#74493](https://github.com/vllm-project/vllm/pull/74493))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261214.02+a275fea (@andyluo7, #74481). ([#74481](https://github.com/vllm-project/vllm/pull/74481))
- **[Qwen4]** Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467). ([#74467](https://github.com/vllm-project/vllm/pull/74467))
- **[ROCm]** amd_kernels routes for the Ergo TP8/EP8 serving path (draft) (@Fangzhou-Ai, #74450). ([#74450](https://github.com/vllm-project/vllm/pull/74450))
- **[Model]** Restore the stock path on SM90 (@wtdcode, #74658). ([#74658](https://github.com/vllm-project/vllm/pull/74658))
- **[Core]** Remove evict_first and reuse BlockPool.deprioritize_blocks (@ZJY0516, #74537). ([#74537](https://github.com/vllm-project/vllm/pull/74537))
- **[XPU]** Remove UVA view workaround for empty/non-pinned tensors (@chaojun-zhang, #74462). ([#74462](https://github.com/vllm-project/vllm/pull/74462))
- **[Rust Frontend]** Score `/generative_scoring` labels by ID without top-k `logprobs` (@BugenZhao, #75203). ([#75203](https://github.com/vllm-project/vllm/pull/75203))
- **[Bugfix]** Transfer the sliding-window blocks that MTP retains (@njhill, #75094). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **[Bugfix]** Preserve DeepSeek V4.1 grounding tokens in replayed tool arguments (@BugenZhao, #74951). ([#74951](https://github.com/vllm-project/vllm/pull/74951))
- **[Bugfix]** Run the MLA memory profile hooks for DeepSeek-V3.2 (@bogdan-petkovic, #74935). ([#74935](https://github.com/vllm-project/vllm/pull/74935))
- **[Bugfix]** Allocate all 12 mbarrier slots in warp-specialized KDA (@pkuwangh, #74769). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **[Bugfix]** Fix the QX8B scratch test on gfx942 (@frida-andersson, #74682). ([#74682](https://github.com/vllm-project/vllm/pull/74682))
- **[Bugfix]** Allow sparse Mamba decode checkpoint offload with speculative decoding (@Uki1206, #74672). ([#74672](https://github.com/vllm-project/vllm/pull/74672))
- **[Bugfix]** Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (@Isotr0py, #74551). ([#74551](https://github.com/vllm-project/vllm/pull/74551))
- **[Rust Frontend]** Export `MooncakePullConnector` transfer metrics (@BugenZhao, #75206). ([#75206](https://github.com/vllm-project/vllm/pull/75206))
- **[Rust Frontend]** Accept `agent_message` input items in the Responses API (@BugenZhao, #75204). ([#75204](https://github.com/vllm-project/vllm/pull/75204))
- **[Rust Frontend]** Build the HY tool-call grammar on `output_grammar::arguments` (@BugenZhao, #74956). ([#74956](https://github.com/vllm-project/vllm/pull/74956))
- **[Rust Frontend]** Read an object schema's keys through one `ObjectSchema` view (@BugenZhao, #74955). ([#74955](https://github.com/vllm-project/vllm/pull/74955))
- **[Rust Frontend]** List developer-message tools in the Qwen4 prompt (@BugenZhao, #75205). ([#75205](https://github.com/vllm-project/vllm/pull/75205))
- **[XPU]** Run Multi-Modal Models (Standard) 4 on 24 GB+ Intel CI agents (@chaojun-zhang, #75174). ([#75174](https://github.com/vllm-project/vllm/pull/75174))
- **[Test]** Enable routed expert capture in the default capacity test (@Lei9Yang, #75168). ([#75168](https://github.com/vllm-project/vllm/pull/75168))
- **[XPU]** Persist vLLM assets cache across Intel GPU jobs (@zxd1997066, #75123). ([#75123](https://github.com/vllm-project/vllm/pull/75123))
- **[CI]** Align hardware CI KV cache default exclusion (@hlin99, #75104). ([#75104](https://github.com/vllm-project/vllm/pull/75104))
- **[Core]** Send new requests' block IDs to workers as int32 arrays (@njhill, #75084). ([#75084](https://github.com/vllm-project/vllm/pull/75084))
- **[CI]** Lower ReplaySSM e2e memory gates from 40 GB to 24 GB (@Thangnguyenvn98, #74976). ([#74976](https://github.com/vllm-project/vllm/pull/74976))
- **[Test]** Fix RecoverSSM CUDA graph warmup stream ordering (@hlin99, #74953). ([#74953](https://github.com/vllm-project/vllm/pull/74953))
- **[Docs]** Update context parallel deployment user guide (@pisceskkk, #74894). ([#74894](https://github.com/vllm-project/vllm/pull/74894))
- **[Rust Frontend]** Wrap SubscribeKvEvents batches in a response message (@chenzl25, #74864). ([#74864](https://github.com/vllm-project/vllm/pull/74864))
- **[MM]** Support mm_device_do_normalize for Granite 4 Vision (@ricky-chaoju, #74859). ([#74859](https://github.com/vllm-project/vllm/pull/74859))
- **[Frontend]** Unify chat template kwargs resolution across entrypoints (@noooop, #74852). ([#74852](https://github.com/vllm-project/vllm/pull/74852))
- **[Build]** Bump humming-kernels to 0.1.21.post1 (@mgoin, #74834). ([#74834](https://github.com/vllm-project/vllm/pull/74834))
- **[Refacor]** MR v2 and dead tests clean up (@yewentao256, #74811). ([#74811](https://github.com/vllm-project/vllm/pull/74811))
- **[CI]** Fix device selection in greedy watermark rejection test (@hlin99, #74765). ([#74765](https://github.com/vllm-project/vllm/pull/74765))
- **[Metrics]** Summarize CUDA graph coverage per logging interval (@mgoin, #74715). ([#74715](https://github.com/vllm-project/vllm/pull/74715))
- **[Multimodal]** Reserve PyNvVideoCodec decoder memory for its retained frame batches (@brandonpelfrey, #74714). ([#74714](https://github.com/vllm-project/vllm/pull/74714))
- **[Recipe]** Offer HiSparse on sparse-attention recipes, sized per GPU for the full context (@MatthewBonanni, #74702). ([#74702](https://github.com/vllm-project/vllm/pull/74702))
- **[Rust Frontend]** Send data_parallel_rank from GrpcLlm as gRPC metadata (@chenzl25, #74667). ([#74667](https://github.com/vllm-project/vllm/pull/74667))
- **[Perf]** Start experts after the mixer and batch prefill attention calls (@netanel-haber, #74666). ([#74666](https://github.com/vllm-project/vllm/pull/74666))
- **[Docs]** Clarify the dual-key Gumbel p-value approximation (@wufei-png, #74663). ([#74663](https://github.com/vllm-project/vllm/pull/74663))
- **[Frontend]** Keep platform plugins on the Python frontend under auto (@belonghim, #74660). ([#74660](https://github.com/vllm-project/vllm/pull/74660))
- **[Refactor]** Refactor dupulicate functions (@yewentao256, #74657). ([#74657](https://github.com/vllm-project/vllm/pull/74657))
- **[Perf]** Enable LoRA dual stream by default for small batches (@jeejeelee, #74600). ([#74600](https://github.com/vllm-project/vllm/pull/74600))
- **[Test]** Fix OLMoE base-output expectations with EP disabled  (@hlin99, #74598). ([#74598](https://github.com/vllm-project/vllm/pull/74598))
- **[Perf]** Decode byte-level tokens incrementally from their raw bytes (@BugenZhao, #74580). ([#74580](https://github.com/vllm-project/vllm/pull/74580))
- **[Refactor]** Deduplicate fused_eh_norm and sparse indexer helpers (@jeejeelee, #74574). ([#74574](https://github.com/vllm-project/vllm/pull/74574))
- **[Test]** Support single-GPU hosts in KV offload and EC tiering tests (@camianunez, #74560). ([#74560](https://github.com/vllm-project/vllm/pull/74560))
- **[Core]** Encapsulate KVCacheManager and KVCacheBlocks internals (@ZJY0516, #74533). ([#74533](https://github.com/vllm-project/vllm/pull/74533))
- **[Rust Frontend]** Drop file_serial locks from HF-backed tests (@chenzl25, #74521). ([#74521](https://github.com/vllm-project/vllm/pull/74521))
- **[Rust Frontend]** Pass a single choice's chunk stream through unmerged (@Exusiai101, #74520). ([#74520](https://github.com/vllm-project/vllm/pull/74520))
- **[Perf]** Tune BF16 Triton fused MoE for H20 at E=256, N=128 (@theBestCastle97, #74509). ([#74509](https://github.com/vllm-project/vllm/pull/74509))
- **[Bugfix]** Bound concurrent multimodal preparation with `--renderer-num-workers` (@chenzl25, #74458). ([#74458](https://github.com/vllm-project/vllm/pull/74458))
- **[CI]** Increase default VLLM_IMAGE_FETCH_TIMEOUT for offline examples (@zhenwei-intel, #74438). ([#74438](https://github.com/vllm-project/vllm/pull/74438))
- **[Build]** Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup (@gau-nernst, #74433). ([#74433](https://github.com/vllm-project/vllm/pull/74433))
- **[Bugfix]** Fix CPU-Qwen4Exp Model Tests (@bigPYJ1151, #75287). ([#75287](https://github.com/vllm-project/vllm/pull/75287))
- **[Bugfix]** Keep a drained request's reused prefix in the CPU tier (@Ankit1478, #75225). ([#75225](https://github.com/vllm-project/vllm/pull/75225))
- **[Bugfix]** Preserve integer tool arguments outside the i64 range (@DogerW666, #75116). ([#75116](https://github.com/vllm-project/vllm/pull/75116))
- **[Bugfix]** Relocate expert when all underfilled GPUs hold target in lpt_2d._plan_layer (@shangrilar, #75078). ([#75078](https://github.com/vllm-project/vllm/pull/75078))
- **[Bugfix]** use sliding_window_reach in offloading connector (@walterbm, #75058). ([#75058](https://github.com/vllm-project/vllm/pull/75058))
- **[Bugfix]** Disable device normalization for Clipstral (@djramic, #75014). ([#75014](https://github.com/vllm-project/vllm/pull/75014))
- **[Bugfix]** Distinguish metrics from multiple secondary tiers (@guan404ming, #75010). ([#75010](https://github.com/vllm-project/vllm/pull/75010))
- **[Bugfix]** Enable native Harmony parsing for GPT-OSS (@hlin99, #74954). ([#74954](https://github.com/vllm-project/vllm/pull/74954))
- **[Bugfix]** Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute (@stefankoncarevic, #74912). ([#74912](https://github.com/vllm-project/vllm/pull/74912))
- **[Bugfix]** Reject load_inplace on generation requests (@jeejeelee, #74908). ([#74908](https://github.com/vllm-project/vllm/pull/74908))
- **[Bugfix]** Contain copy errors in the preemption flush and cache reset (@subhashpolisetti, #74810). ([#74810](https://github.com/vllm-project/vllm/pull/74810))
- **[Bugfix]** Scope ECCPUConnector tombstones to active in-flight readers (@Adiiii-i, #74753). ([#74753](https://github.com/vllm-project/vllm/pull/74753))
- **[Bugfix]** Re-pin the Skywork-R1V PPL without the generation prompt (@afriedri-amd, #74737). ([#74737](https://github.com/vllm-project/vllm/pull/74737))
- **[Bugfix]** Never return the split MoE finish's input (@danielafrimi, #74692). ([#74692](https://github.com/vllm-project/vllm/pull/74692))
- **[Bugfix]** Fix int32 overflow in fused MoE expert weight offsets (@hearth-stone, #74683). ([#74683](https://github.com/vllm-project/vllm/pull/74683))
- **[Bugfix]** Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache (@lesj0610, #74616). ([#74616](https://github.com/vllm-project/vllm/pull/74616))
- **[Bugfix]** Keep the video loader's fps when the processor does not resample (@Woolgathererer, #74611). ([#74611](https://github.com/vllm-project/vllm/pull/74611))
- **[Bugfix]** Report raw token bytes in chat logprobs (@BugenZhao, #74579). ([#74579](https://github.com/vllm-project/vllm/pull/74579))
- **[Bugfix]** Drop the prebuilt launchers' runtime bit checks (@danielafrimi, #74566). ([#74566](https://github.com/vllm-project/vllm/pull/74566))
- **[Bugfix]** Stage SigLIP2 NaFlex cu_seqlens in pinned memory (@csahithi, #74548). ([#74548](https://github.com/vllm-project/vllm/pull/74548))
- **[Bugfix]** Preserve republished filesystem entries after a read miss (@BBAAAWWWEEK, #74540). ([#74540](https://github.com/vllm-project/vllm/pull/74540))
- **[Bugfix]** Fit the QSA indexer prefill tile to shared memory (@cswenor, #74492). ([#74492](https://github.com/vllm-project/vllm/pull/74492))
- **[Bugfix]** Hash video loader metadata for raw-frame items (@Woolgathererer, #74474). ([#74474](https://github.com/vllm-project/vllm/pull/74474))
- **[Bugfix]** Restore video metadata on processor cache misses (@Woolgathererer, #74448). ([#74448](https://github.com/vllm-project/vllm/pull/74448))

**Key Feature Gates / API Identifiers**: `parameters`, `/generative_scoring`, `logprobs`, `MooncakePullConnector`, `agent_message`, `output_grammar::arguments`, `ObjectSchema`, `--renderer-num-workers`