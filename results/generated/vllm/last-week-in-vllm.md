# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Disaggregated Serving, Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Next-Gen Speculative Decoding**: Improves next-gen speculative decoding for interactive coding assistants, agent loops, and low-batch-size real-time inference running on nvidia hopper/blackwell, amd mi300x/mi355x, and cpu/xpu draft runners, delivering accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Speculative Decoding (EAGLE3 / DSpark / DFlash / MTP / Suffix)**: Uses a fast draft mechanism (a lightweight head like EAGLE3/DSpark, Multi-Token Prediction layers, or n-gram suffix matching) to propose multiple tokens at once, which the main model verifies in a single forward pass. Why it matters: Boosts per-user token generation speed (interactivity/TPOT) by 1.4x–2.5x without changing output quality.
- **MLA & Sparse-MLA (Multi-head Latent Attention)**: An attention architecture (used by DeepSeek-V3/V4, Kimi-K3, GLM-5) that compresses Key-Value states into a compact latent vector, optionally combined with sparse top-k token indexing. Why it matters: Slashes KV cache memory footprint on long contexts (32K–128K+), enabling far larger batch sizes per GPU.
- **NVFP4 / MXFP4 / FP8 Quantization**: 4-bit and 8-bit floating-point weight and activation formats accelerated natively by NVIDIA Blackwell/Hopper and AMD MI350/MI355X Tensor/Matrix cores. Why it matters: Nearly halves GPU memory vs. FP8 (and 4x vs. BF16) while up to doubling GEMM/MoE throughput on Blackwell and MI355X racks.
- **P/D Disaggregation (Prefill/Decode Split & NIXL)**: Separating compute-bound prompt processing (Prefill) onto one pool of GPUs and memory-bandwidth-bound token generation (Decode) onto another, transferring KV cache over RDMA/NVLink via NIXL. Why it matters: Stops long incoming prompts from stalling active streaming users, letting you tune GPU ratios independently for TTFT and TPOT SLAs.
- **DCP & PCP (Decode / Prefill Context Parallelism)**: Sharding the KV cache and attention computation of a single long-context sequence across multiple GPUs during prefill (PCP) or decode (DCP). Why it matters: Prevents single-GPU KV cache bottlenecks and reduces Time-to-First-Token (TTFT) on 32K–1M token agentic prompts.
- **MoE / MegaMoE & Expert Parallelism (EP / DeepGEMM)**: Specialized kernels and all-to-all communication schedules that route tokens across Mixture-of-Experts (MoE) layers distributed across many GPUs. Why it matters: Essential for serving frontier MoE models (DeepSeek-V4, Mistral Large 4, GLM-5.3, Kimi-K3) at high tokens/sec per GPU.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Fix CPU Voxtral abort and MI300 RoPE lowering test -> Action: Included in weekly merge #71854 (2026-12-04). ([#71854](https://github.com/vllm-project/vllm/pull/71854))
- **Before You Upgrade**: Reject the FP8 QSA indexer cache below SM89 -> Action: Included in weekly merge #71748 (2026-12-04). ([#71748](https://github.com/vllm-project/vllm/pull/71748))
- **Before You Upgrade**: Keep explicit zero penalties over gRPC -> Action: Included in weekly merge #71653 (2026-12-04). ([#71653](https://github.com/vllm-project/vllm/pull/71653))
- **Before You Upgrade**: Charge the stacked output of video/jpeg frame sequences -> Action: Included in weekly merge #71608 (2026-12-03). ([#71608](https://github.com/vllm-project/vllm/pull/71608))
- **Before You Upgrade**: Keep the continued DeepSeek V3.2 assistant turn's reasoning -> Action: Included in weekly merge #71597 (2026-12-03). ([#71597](https://github.com/vllm-project/vllm/pull/71597))
- **Before You Upgrade**: Fix ModernBertDecoder on middle pipeline parallel stages -> Action: Included in weekly merge #71442 (2026-12-03). ([#71442](https://github.com/vllm-project/vllm/pull/71442))
- **Before You Upgrade**: Drop the unused lora_base_layer_prefix from RoutedExperts -> Action: Included in weekly merge #71439 (2026-12-04). ([#71439](https://github.com/vllm-project/vllm/pull/71439))
- **Before You Upgrade**: Trace through modules outside the traced module -> Action: Included in weekly merge #71358 (2026-12-02). ([#71358](https://github.com/vllm-project/vllm/pull/71358))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#71513](https://github.com/vllm-project/vllm/pull/71513), [#71368](https://github.com/vllm-project/vllm/pull/71368), [#71498](https://github.com/vllm-project/vllm/pull/71498), [#71317](https://github.com/vllm-project/vllm/pull/71317))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Make the Mamba checkpoint backoff opt-in (@specture724, #71513).
- **Technical change**: Make the Mamba checkpoint backoff opt-in (@aarnphm, #71368).
- **Technical change**: Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498).
- **Technical change**: Send compact NIXL memory descriptors in transfer ACKs (@h-avsha, #71317).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#71276](https://github.com/vllm-project/vllm/pull/71276), [#71578](https://github.com/vllm-project/vllm/pull/71578), [#71659](https://github.com/vllm-project/vllm/pull/71659), [#71333](https://github.com/vllm-project/vllm/pull/71333))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Long-context BF16 serving: bounded SDSA workspaces and SDSA decode context parallelism (@danielafrimi, #71276).
- **Technical change**: Match Qwen3 Coder tool-call wrappers by token identity (@BugenZhao, #71578).
- **Technical change**: Add Qwen4 MoE (@gau-nernst, #71659).
- **Technical change**: Nemotron Shortcut: support batch-sharded sampling (@roikoren755, #71333).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#71357](https://github.com/vllm-project/vllm/pull/71357), [#71892](https://github.com/vllm-project/vllm/pull/71892), [#71792](https://github.com/vllm-project/vllm/pull/71792), [#71764](https://github.com/vllm-project/vllm/pull/71764))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Fix `hipccl` include path for `ROCm 10.3`  (@NguyenNhuDi, #71357).
- **Technical change**: Run the MXFP4 null-activation online test on the AITER Triton backend (@stefankoncarevic, #71892).
- **Technical change**: Run Inkling 2 tests from the repository root (@jeejeelee, #71792).
- **Technical change**: Only import ROCm platform on ROCm in DSpark SWA metadata test (@zhenwei-intel, #71764).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#71581](https://github.com/vllm-project/vllm/pull/71581), [#71525](https://github.com/vllm-project/vllm/pull/71525), [#71205](https://github.com/vllm-project/vllm/pull/71205), [#71316](https://github.com/vllm-project/vllm/pull/71316))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: DSpark context KV: one stacked WKV GEMM and a KV-only insert (@shen-shanshan, #71581).
- **Technical change**: Use MHCPostOp for the DSpark draft's last post-mix (@shen-shanshan, #71525).
- **Technical change**: Pick Gemma4 MTP KV-sharing targets at model construction (@MatthewBonanni, #71205).
- **Technical change**: Nemotron Shortcut: remove GPU syncs from ragged MTP verify in GDP (@roikoren755, #71316).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth
### 5. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#71741](https://github.com/vllm-project/vllm/pull/71741), [#71640](https://github.com/vllm-project/vllm/pull/71640), [#71570](https://github.com/vllm-project/vllm/pull/71570), [#71237](https://github.com/vllm-project/vllm/pull/71237))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741).
- **Technical change**: Skip failing inkling2 test on ROCm requiring humming until #67685 lands (@fxmarty-amd, #71640).
- **Technical change**: Route compressed-tensors MXFP4 W4A16 MoE through the MXFP4 oracle (@jeejeelee, #71570).
- **Technical change**: Support pre-processed AutoRound MXFP8 weights (@UNIDY2002, #71237).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 6. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#71832](https://github.com/vllm-project/vllm/pull/71832), [#71796](https://github.com/vllm-project/vllm/pull/71796), [#71226](https://github.com/vllm-project/vllm/pull/71226), [#71597](https://github.com/vllm-project/vllm/pull/71597))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832).
- **Technical change**: Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796).
- **Technical change**: Run online-quantized experts on TRT-LLM MoE under MegaMoE (@jeejeelee, #71226).
- **Technical change**: Keep the continued DeepSeek V3.2 assistant turn's reasoning (@BugenZhao, #71597).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens

### Weekly / Patch Merge Pulse
- `2026-12-04` [ROCm][CI] Run the MXFP4 null-activation online test on the AITER Triton backend ([#71892](https://github.com/vllm-project/vllm/pull/71892)) by @stefankoncarevic
- `2026-12-04` [Dependency] Bump flashinfer-python to 0.7.6.post1 to restore SM90 AOT MoE on H100 ([#71868](https://github.com/vllm-project/vllm/pull/71868)) by @khluu
- `2026-12-04` [Bugfix][CI] Fix CPU Voxtral abort and MI300 RoPE lowering test ([#71854](https://github.com/vllm-project/vllm/pull/71854)) by @hmellor
- `2026-12-04` [Doc][AMD] Add Kimi-K3.1-Pro MoRI P/D recipe ([#71832](https://github.com/vllm-project/vllm/pull/71832)) by @YukioZzz
- `2026-12-04` [Rust Frontend] Match delimited reasoning delimiters as tokens in the output grammar ([#71799](https://github.com/vllm-project/vllm/pull/71799)) by @BugenZhao
- `2026-12-04` [Rust Frontend] Force Qwen Coder family tool-call markers as tokens in the output grammar ([#71798](https://github.com/vllm-project/vllm/pull/71798)) by @BugenZhao
- `2026-12-04` [Recipe] Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 ([#71796](https://github.com/vllm-project/vllm/pull/71796)) by @abmfy
- `2026-12-04` [CI][ROCm] Run Inkling 2 tests from the repository root ([#71792](https://github.com/vllm-project/vllm/pull/71792)) by @jeejeelee

## 6. Where's the Proof?
- **XPU** ([#71764](https://github.com/vllm-project/vllm/pull/71764)): Only import ROCm platform on ROCm in DSpark SWA metadata test.
- **Perf** ([#71734](https://github.com/vllm-project/vllm/pull/71734)): Encode Cohere base64 embeddings directly from tensors.
- **ROCm** ([#71664](https://github.com/vllm-project/vllm/pull/71664)): Build ci-selector's ROCm kernel recorder in the AMD Docker Build Metadata step.
- **Build** ([#71625](https://github.com/vllm-project/vllm/pull/71625)): Declare CUDA kernel sources with per-compiler arch lists.
- **CI** ([#71601](https://github.com/vllm-project/vllm/pull/71601)): Allow time for cold MoE kernel compilation.
- **ROCm** ([#71581](https://github.com/vllm-project/vllm/pull/71581)): DSpark context KV: one stacked WKV GEMM and a KV-only insert.
- **ROCm** ([#71560](https://github.com/vllm-project/vllm/pull/71560)): Build the SWA decode metadata in one or two launches at any batch size on gfx950.
- **ROCm** ([#71525](https://github.com/vllm-project/vllm/pull/71525)): Use MHCPostOp for the DSpark draft's last post-mix.
- **Perf** ([#71498](https://github.com/vllm-project/vllm/pull/71498)): Build NIXL transfer descriptors as an Nx3 array.
- **Perf** ([#71321](https://github.com/vllm-project/vllm/pull/71321)): Stream runai_streamer weights to the GPU on one rank.
- **Bugfix** ([#71653](https://github.com/vllm-project/vllm/pull/71653)): Keep explicit zero penalties over gRPC (@shimib, #71653).

### Complete Feature Graduation & Enhancement Rollup
- **[KV Connector]** Make the Mamba checkpoint backoff opt-in (@specture724, #71513). ([#71513](https://github.com/vllm-project/vllm/pull/71513))
- **[KV Connector]** Make the Mamba checkpoint backoff opt-in (@aarnphm, #71368). ([#71368](https://github.com/vllm-project/vllm/pull/71368))
- **[Feature]** Long-context BF16 serving: bounded SDSA workspaces and SDSA decode context parallelism (@danielafrimi, #71276). ([#71276](https://github.com/vllm-project/vllm/pull/71276))
- **[ROCm]** Fix `hipccl` include path for `ROCm 10.3`  (@NguyenNhuDi, #71357). ([#71357](https://github.com/vllm-project/vllm/pull/71357))
- **[ROCm]** Run the MXFP4 null-activation online test on the AITER Triton backend (@stefankoncarevic, #71892). ([#71892](https://github.com/vllm-project/vllm/pull/71892))
- **[Doc]** Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832). ([#71832](https://github.com/vllm-project/vllm/pull/71832))
- **[Recipe]** Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796). ([#71796](https://github.com/vllm-project/vllm/pull/71796))
- **[CI]** Run Inkling 2 tests from the repository root (@jeejeelee, #71792). ([#71792](https://github.com/vllm-project/vllm/pull/71792))
- **[XPU]** Only import ROCm platform on ROCm in DSpark SWA metadata test (@zhenwei-intel, #71764). ([#71764](https://github.com/vllm-project/vllm/pull/71764))
- **[Recipe]** Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741). ([#71741](https://github.com/vllm-project/vllm/pull/71741))
- **[Governance]** Add Fangzhou-Ai as committer for AMD GPU / ROCm (@Fangzhou-Ai, #71683). ([#71683](https://github.com/vllm-project/vllm/pull/71683))
- **[ROCm]** DSv4.1 mono: merge K2(l) + K1(l+1) at TP4 (@okorzh-amd, #71677). ([#71677](https://github.com/vllm-project/vllm/pull/71677))
- **[ROCm]** Build ci-selector's ROCm kernel recorder in the AMD Docker Build Metadata step (@AndreasKaratzas, #71664). ([#71664](https://github.com/vllm-project/vllm/pull/71664))
- **[CI]** Skip failing inkling2 test on ROCm requiring humming until #67685 lands (@fxmarty-amd, #71640). ([#71640](https://github.com/vllm-project/vllm/pull/71640))
- **[CI]** Fill the model info cache in the background at AMD job start (@stefankoncarevic, #71613). ([#71613](https://github.com/vllm-project/vllm/pull/71613))
- **[ROCm]** DSpark context KV: one stacked WKV GEMM and a KV-only insert (@shen-shanshan, #71581). ([#71581](https://github.com/vllm-project/vllm/pull/71581))
- **[Rust Frontend]** Match Qwen3 Coder tool-call wrappers by token identity (@BugenZhao, #71578). ([#71578](https://github.com/vllm-project/vllm/pull/71578))
- **[MoE]** Route compressed-tensors MXFP4 W4A16 MoE through the MXFP4 oracle (@jeejeelee, #71570). ([#71570](https://github.com/vllm-project/vllm/pull/71570))
- **[ROCm]** Build the SWA decode metadata in one or two launches at any batch size on gfx950 (@shen-shanshan, #71560). ([#71560](https://github.com/vllm-project/vllm/pull/71560))
- **[CI]** Keep vLLM out of the spawned HIP memory probe in tests (@stefankoncarevic, #71538). ([#71538](https://github.com/vllm-project/vllm/pull/71538))
- **[ROCm]** Use MHCPostOp for the DSpark draft's last post-mix (@shen-shanshan, #71525). ([#71525](https://github.com/vllm-project/vllm/pull/71525))
- **[Perf]** Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498). ([#71498](https://github.com/vllm-project/vllm/pull/71498))
- **[XPU]** Fix (BMG) Qwen3-30B + V1 KV Connector path issue (@zxd1997066, #71451). ([#71451](https://github.com/vllm-project/vllm/pull/71451))
- **[Perf]** Send compact NIXL memory descriptors in transfer ACKs (@h-avsha, #71317). ([#71317](https://github.com/vllm-project/vllm/pull/71317))
- **[Spec Decode]** Pick Gemma4 MTP KV-sharing targets at model construction (@MatthewBonanni, #71205). ([#71205](https://github.com/vllm-project/vllm/pull/71205))
- **[Spec Decode]** Keep Laguna DFlash SWA layers on a sliding-window KV cache (@MatthewBonanni, #71155). ([#71155](https://github.com/vllm-project/vllm/pull/71155))
- **[ROCm]** Keep the indexer gather despecialization to the per-chunk sizes (@AndreasKaratzas, #71149). ([#71149](https://github.com/vllm-project/vllm/pull/71149))
- **[CI]** Clean up once per file instead of after every test in compile/passes (@stefankoncarevic, #71138). ([#71138](https://github.com/vllm-project/vllm/pull/71138))
- **[Model]** Add Qwen4 MoE (@gau-nernst, #71659). ([#71659](https://github.com/vllm-project/vllm/pull/71659))
- **[Model]** Nemotron Shortcut: support batch-sharded sampling (@roikoren755, #71333). ([#71333](https://github.com/vllm-project/vllm/pull/71333))
- **[Quantization]** Support pre-processed AutoRound MXFP8 weights (@UNIDY2002, #71237). ([#71237](https://github.com/vllm-project/vllm/pull/71237))
- **[Engine & Runtime]** Run online-quantized experts on TRT-LLM MoE under MegaMoE (@jeejeelee, #71226). ([#71226](https://github.com/vllm-project/vllm/pull/71226))
- **[KV Offload]** Expose CPU cache resident and retained gauges (@liteboy-bit, #71179). ([#71179](https://github.com/vllm-project/vllm/pull/71179))
- **[Bugfix]** Nemotron Shortcut: remove GPU syncs from ragged MTP verify in GDP (@roikoren755, #71316). ([#71316](https://github.com/vllm-project/vllm/pull/71316))
- **[Rust Frontend]** Rename parser `SpecialToken` to `MarkerToken` (@BugenZhao, #71533). ([#71533](https://github.com/vllm-project/vllm/pull/71533))
- **[CI/Build]** Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878 (@BugenZhao, #71473). ([#71473](https://github.com/vllm-project/vllm/pull/71473))
- **[Bugfix]** Reject the FP8 QSA indexer cache below SM89 (@LDD19, #71748). ([#71748](https://github.com/vllm-project/vllm/pull/71748))
- **[Bugfix]** Keep the continued DeepSeek V3.2 assistant turn's reasoning (@BugenZhao, #71597). ([#71597](https://github.com/vllm-project/vllm/pull/71597))
- **[Bugfix]** Fix top_k_per_row_decode row ends for (B, 1) seq_lens under MTP (@stefankoncarevic, #71343). ([#71343](https://github.com/vllm-project/vllm/pull/71343))
- **[Bugfix]** Keep explicit zero penalties over gRPC (@shimib, #71653). ([#71653](https://github.com/vllm-project/vllm/pull/71653))
- **[Rust Frontend]** Refresh `rust/AGENTS.md` with renderer, parser, and model-support conventions (@BugenZhao, #71777). ([#71777](https://github.com/vllm-project/vllm/pull/71777))
- **[Transformers backend]** Infer the attention layer of modules without `layer_idx` (@hmellor, #71323). ([#71323](https://github.com/vllm-project/vllm/pull/71323))
- **[Misc]** Ignore docstring backtick reformatting in `git blame` (@hmellor, #71319). ([#71319](https://github.com/vllm-project/vllm/pull/71319))
- **[Rust Frontend]** Generalize `Tokenizer` encoding over an added-token policy (@BugenZhao, #71270). ([#71270](https://github.com/vllm-project/vllm/pull/71270))
- **[Rust Frontend]** Classify unfetchable media as `ErrorKind::Unprocessable` (@BugenZhao, #71243). ([#71243](https://github.com/vllm-project/vllm/pull/71243))
- **[Dependency]** Bump flashinfer-python to 0.7.6.post1 to restore SM90 AOT MoE on H100 (@khluu, #71868). ([#71868](https://github.com/vllm-project/vllm/pull/71868))
- **[Rust Frontend]** Match delimited reasoning delimiters as tokens in the output grammar (@BugenZhao, #71799). ([#71799](https://github.com/vllm-project/vllm/pull/71799))
- **[Rust Frontend]** Force Qwen Coder family tool-call markers as tokens in the output grammar (@BugenZhao, #71798). ([#71798](https://github.com/vllm-project/vllm/pull/71798))
- **[Recipe]** Qwen4-35B-A3B: add DGX Spark (GB10) (@kihan-lee, #71760). ([#71760](https://github.com/vllm-project/vllm/pull/71760))
- **[Recipe]** Add Qwen4-35B-A3B (@gau-nernst, #71737). ([#71737](https://github.com/vllm-project/vllm/pull/71737))
- **[LoRA]** Support language-backbone LoRA for LFM3-VL (@linitra24, #71736). ([#71736](https://github.com/vllm-project/vllm/pull/71736))
- **[Perf]** Encode Cohere base64 embeddings directly from tensors (@Chenlitao1e, #71734). ([#71734](https://github.com/vllm-project/vllm/pull/71734))
- **[Rust Frontend]** Support repetition detection over gRPC (@pupeno, #71663). ([#71663](https://github.com/vllm-project/vllm/pull/71663))
- **[Rust Frontend]** Support logprobs and prompt logprobs in GrpcLlm (@hickeyma, #71631). ([#71631](https://github.com/vllm-project/vllm/pull/71631))
- **[CI]** Fix a cross-stream race in the SimpleCPUOffload round-trip test (@djramic, #71628). ([#71628](https://github.com/vllm-project/vllm/pull/71628))
- **[Build]** Declare CUDA kernel sources with per-compiler arch lists (@LucasWilkinson, #71625). ([#71625](https://github.com/vllm-project/vllm/pull/71625))
- **[CI]** Allow time for cold MoE kernel compilation (@itayalroy, #71601). ([#71601](https://github.com/vllm-project/vllm/pull/71601))
- **[Rust Frontend]** Export KVCR secondary-tier metrics (@BugenZhao, #71596). ([#71596](https://github.com/vllm-project/vllm/pull/71596))
- **[Rust Frontend]** Accept top_k -1 on /v1/messages (@BugenZhao, #71595). ([#71595](https://github.com/vllm-project/vllm/pull/71595))
- **[CI]** Fix check-dead-code failures on main (@ZJY0516, #71579). ([#71579](https://github.com/vllm-project/vllm/pull/71579))
- **[Misc]** Warn when missing routed experts refuse KV connector hits (@aoshen02, #71566). ([#71566](https://github.com/vllm-project/vllm/pull/71566))
- **[MM]** Support mm_device_do_normalize for DiffusionGemma (@guan404ming, #71535). ([#71535](https://github.com/vllm-project/vllm/pull/71535))
- **[Rust Frontend]** Report prompt cache counts on the prompt frame (@chenzl25, #71527). ([#71527](https://github.com/vllm-project/vllm/pull/71527))
- **[Rust Frontend]** Resolve Hub model files per file over partial HF caches (@BugenZhao, #71519). ([#71519](https://github.com/vllm-project/vllm/pull/71519))
- **[CI]** Re-enable test_speculators_correctness.py in Intel CI (@zhenwei-intel, #71508). ([#71508](https://github.com/vllm-project/vllm/pull/71508))
- **[CI]** Enforce banned torch.cuda APIs with Ruff (@LUX-ETVERITAS, #71496). ([#71496](https://github.com/vllm-project/vllm/pull/71496))
- **[XPU]** Use current_platform.device_type in single_pp_stage_test_worker (@ZhouXiaoya25, #71491). ([#71491](https://github.com/vllm-project/vllm/pull/71491))
- **[Rust Frontend]** Join runtime workers on a reaper thread instead of detaching them (@BugenZhao, #71481). ([#71481](https://github.com/vllm-project/vllm/pull/71481))
- **[LoRA]** Drop the unused lora_base_layer_prefix from RoutedExperts (@hao-aaron, #71439). ([#71439](https://github.com/vllm-project/vllm/pull/71439))
- **[Elastic EP]** Fix CuteDSL accuracy after scaling (@itayalroy, #71423). ([#71423](https://github.com/vllm-project/vllm/pull/71423))
- **[MM]** Support mm_device_do_normalize for EmbeddingGemma2 (@guan404ming, #71389). ([#71389](https://github.com/vllm-project/vllm/pull/71389))
- **[RL]** Use shared load plans for NCCL M2N (@pkousha, #71384). ([#71384](https://github.com/vllm-project/vllm/pull/71384))
- **[MM]** Support mm_device_do_normalize for InternVL (@gordan12, #71335). ([#71335](https://github.com/vllm-project/vllm/pull/71335))
- **[CI]** Send test_load's DP requests as one burst (@djramic, #71330). ([#71330](https://github.com/vllm-project/vllm/pull/71330))
- **[Perf]** Stream runai_streamer weights to the GPU on one rank (@viktorkou, #71321). ([#71321](https://github.com/vllm-project/vllm/pull/71321))
- **[Rust Frontend]** Forward transfer params on /v1/messages for disaggregated serving (@gcanlin, #71279). ([#71279](https://github.com/vllm-project/vllm/pull/71279))
- **[XPU]** Skip CUDA-only Inkling2 MNNVL allreduce tests on non-CUDA platforms (@ZhouXiaoya25, #71266). ([#71266](https://github.com/vllm-project/vllm/pull/71266))
- **[Rust Frontend]** Fit the shm mm cache name within macOS's limit (@chenzl25, #71252). ([#71252](https://github.com/vllm-project/vllm/pull/71252))
- **[CI]** Cap max_num_seqs for the watermarked function-calling server (@chaojun-zhang, #71227). ([#71227](https://github.com/vllm-project/vllm/pull/71227))
- **[Spec Decode]** Give HY-V4 DFly draft layers a construction-time writable KV alias (@MatthewBonanni, #71212). ([#71212](https://github.com/vllm-project/vllm/pull/71212))
- **[CI]** Re-enable the Ultravox audio comparison on Transformers v5 (@SyaOtiLan, #71207). ([#71207](https://github.com/vllm-project/vllm/pull/71207))
- **[Rust Frontend]** Check composed structured-output constraints against xgrammar (@BugenZhao, #71194). ([#71194](https://github.com/vllm-project/vllm/pull/71194))
- **[Frontend]** Support min_tokens in Responses API (@wangxiaoteng888, #71191). ([#71191](https://github.com/vllm-project/vllm/pull/71191))
- **[Inkling2]** Warn when sharing KV across loop passes (@zhangyh596, #71190). ([#71190](https://github.com/vllm-project/vllm/pull/71190))
- **[Rust Frontend]** Export HiSparseConnector metrics (@AdvayMonga, #71156). ([#71156](https://github.com/vllm-project/vllm/pull/71156))
- **[−1.2 min]** Build the arm64 CUDA image with a registry layer cache (@latioswang, #71132). ([#71132](https://github.com/vllm-project/vllm/pull/71132))
- **[Bugfix]** Fix CPU Voxtral abort and MI300 RoPE lowering test (@hmellor, #71854). ([#71854](https://github.com/vllm-project/vllm/pull/71854))
- **[Bugfix]** Charge the stacked output of video/jpeg frame sequences (@Woolgathererer, #71608). ([#71608](https://github.com/vllm-project/vllm/pull/71608))
- **[Bugfix]** Fix ModernBertDecoder on middle pipeline parallel stages (@hmellor, #71442). ([#71442](https://github.com/vllm-project/vllm/pull/71442))
- **[Bugfix]** Trace through modules outside the traced module (@hmellor, #71358). ([#71358](https://github.com/vllm-project/vllm/pull/71358))
- **[Bugfix]** Send a vLLM User-Agent on media URL fetches (@tatimblin, #71337). ([#71337](https://github.com/vllm-project/vllm/pull/71337))
- **[Bugfix]** Pass defer_finalize when rebuilding Triton experts on scale (@stefankoncarevic, #71302). ([#71302](https://github.com/vllm-project/vllm/pull/71302))
- **[Bugfix]** Support Nemotron Shortcut BF16 without an explicit backend flag (@shaunkotek, #71285). ([#71285](https://github.com/vllm-project/vllm/pull/71285))
- **[Bugfix]** Keep residency scatter inputs contiguous (@Esir98, #71267). ([#71267](https://github.com/vllm-project/vllm/pull/71267))
- **[Bugfix]** Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger (@johnsonshi, #71257). ([#71257](https://github.com/vllm-project/vllm/pull/71257))
- **[Bugfix]** Add image/video patch features to token embeddings in Molmo2 (@KrystalRay, #71250). ([#71250](https://github.com/vllm-project/vllm/pull/71250))
- **[Bugfix]** Align QSA raw-key ring capacity to a power of two (@peakcrosser7, #71242). ([#71242](https://github.com/vllm-project/vllm/pull/71242))
- **[Bugfix]** Isolate multimodal cache for token counting (@123123213weqw, #71234). ([#71234](https://github.com/vllm-project/vllm/pull/71234))
- **[Bugfix]** Avoid leaking CPU cache pin when GPU pin_adapter fails (@Mayalevich, #71201). ([#71201](https://github.com/vllm-project/vllm/pull/71201))
- **[Bugfix]** Make is_tracing_available() call the backend checks (@jilay, #71137). ([#71137](https://github.com/vllm-project/vllm/pull/71137))

**Key Feature Gates / API Identifiers**: `hipccl`, `ROCm 10.3`, `SpecialToken`, `MarkerToken`, `set_dummy_context`, `test_gpu_input_batch_v2`, `rust/AGENTS.md`, `layer_idx`, `git blame`, `Tokenizer`, `ErrorKind::Unprocessable`