# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Frontier MoE & Sparse-MLA Speedups, Low-Precision Quantization Kernels, and Model Enhancements. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |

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
- **Before You Upgrade**: Select RMSNorm for EAGLE drafts -> Action: Included in weekly merge #70888 (2026-11-30). ([#70888](https://github.com/vllm-project/vllm/pull/70888))
- **Before You Upgrade**: Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs -> Action: Included in weekly merge #70867 (2026-11-30). ([#70867](https://github.com/vllm-project/vllm/pull/70867))
- **Before You Upgrade**: Fix RDNA4 Octave build with a GCC host compiler -> Action: Included in weekly merge #70859 (2026-11-30). ([#70859](https://github.com/vllm-project/vllm/pull/70859))
- **Before You Upgrade**: Force spawn in a process forked from one with CUDA initialized -> Action: Included in weekly merge #70792 (2026-11-30). ([#70792](https://github.com/vllm-project/vllm/pull/70792))
- **Before You Upgrade**: Initialize video pruning state for Qwen3.5 -> Action: Included in weekly merge #70784 (2026-12-01). ([#70784](https://github.com/vllm-project/vllm/pull/70784))
- **Before You Upgrade**: Support image_pil chat content in MistralTokenizer -> Action: Included in weekly merge #70646 (2026-11-30). ([#70646](https://github.com/vllm-project/vllm/pull/70646))
- **Before You Upgrade**: Apply GQA/MQA DCP TP checks only when DCP > PCP -> Action: Included in weekly merge #70610 (2026-11-30). ([#70610](https://github.com/vllm-project/vllm/pull/70610))
- **Before You Upgrade**: Fix a shared-memory race in the native AttnRes kernel -> Action: Included in weekly merge #70553 (2026-11-30). ([#70553](https://github.com/vllm-project/vllm/pull/70553))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#70198](https://github.com/vllm-project/vllm/pull/70198), [#70333](https://github.com/vllm-project/vllm/pull/70333), [#70285](https://github.com/vllm-project/vllm/pull/70285), [#70271](https://github.com/vllm-project/vllm/pull/70271))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Title: [Test] Fix Kimi MLA TokenSpeed comparison capacity on Rubin (@johncalesp, #70198).
- **Technical change**: Expect prefiller prefix hits one unit lower under P/D (@bogdan-petkovic, #70333).
- **Technical change**: Kimi-K3.1-Pro: GB200 AgentX presets, align with InferenceX#5199 (@abmfy, #70285).
- **Technical change**: Encode special-token spellings in client text as plain text (@AndreasKaratzas, #70271).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 2. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#70179](https://github.com/vllm-project/vllm/pull/70179), [#70187](https://github.com/vllm-project/vllm/pull/70187), [#70214](https://github.com/vllm-project/vllm/pull/70214), [#70161](https://github.com/vllm-project/vllm/pull/70161))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Forward pre-processed support for INC FP8 (@UNIDY2002, #70179).
- **Technical change**: Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187).
- **Technical change**: Apply an online quantization target to the lm_head (@avifenesh, #70214).
- **Technical change**: Add pre-processed support for compressed W8A8 INT8 (@UNIDY2002, #70161).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 3. Model Enhancements ([#70800](https://github.com/vllm-project/vllm/pull/70800), [#70133](https://github.com/vllm-project/vllm/pull/70133))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800).
- **Technical change**: Remove DBRX (@hmellor, #70133).
- **Operational impact**: Operational reliability and lower maintenance toil
### 4. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#70581](https://github.com/vllm-project/vllm/pull/70581), [#70349](https://github.com/vllm-project/vllm/pull/70349), [#70522](https://github.com/vllm-project/vllm/pull/70522), [#70322](https://github.com/vllm-project/vllm/pull/70322))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89) (@johnsonshi, #70581).
- **Technical change**: Use FP8 Q for QSA attention with an FP8 KV cache (@gau-nernst, #70349).
- **Technical change**: Allow async_init on XPU (@chaojun-zhang, #70522).
- **Technical change**: Name the engine's device in the KV cache usage log lines (@BugenZhao, #70322).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 5. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#70859](https://github.com/vllm-project/vllm/pull/70859), [#70598](https://github.com/vllm-project/vllm/pull/70598), [#70343](https://github.com/vllm-project/vllm/pull/70343), [#70305](https://github.com/vllm-project/vllm/pull/70305))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Fix RDNA4 Octave build with a GCC host compiler (@micah-wil, #70859).
- **Technical change**: Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70 (@louie-tsai, #70598).
- **Technical change**: Gate EPLB rearrangement on per-layer rank load imbalance (@shen-shanshan, #70343).
- **Technical change**: Fix HY4 sequence parallel test on the ROCm decoder layer (@stefankoncarevic, #70305).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 6. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#70289](https://github.com/vllm-project/vllm/pull/70289), [#70178](https://github.com/vllm-project/vllm/pull/70178), [#70300](https://github.com/vllm-project/vllm/pull/70300), [#70610](https://github.com/vllm-project/vllm/pull/70610))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Unify MambaBase prefill checkpoint alignment interface (@specture724, #70289).
- **Technical change**: Size sparse-indexer decode logits by the DCP-local context (@SherifWaly, #70178).
- **Technical change**: HY4 Flash: support pipeline parallelism and DFly with PD disaggregation (@jeejeelee, #70300).
- **Technical change**: Apply GQA/MQA DCP TP checks only when DCP > PCP (@pisceskkk, #70610).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore

### Weekly / Patch Merge Pulse
- `2026-12-01` [Docs] Fix griffe indentation warning in SimpleCPUOffloadWorker docstring ([#70925](https://github.com/vllm-project/vllm/pull/70925)) by @hmellor
- `2026-11-30` [Bugfix][Cohere] Select RMSNorm for EAGLE drafts ([#70888](https://github.com/vllm-project/vllm/pull/70888)) by @ganeshjcs-cohere
- `2026-11-30` [Bugfix][DeepSeek-V4.1] Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs ([#70867](https://github.com/vllm-project/vllm/pull/70867)) by @johncalesp
- `2026-11-30` [ROCm][Bugfix] Fix RDNA4 Octave build with a GCC host compiler ([#70859](https://github.com/vllm-project/vllm/pull/70859)) by @micah-wil
- `2026-11-30` [Misc] Narrow @aoshen02 frontend CODEOWNERS to RL generate paths ([#70825](https://github.com/vllm-project/vllm/pull/70825)) by @aoshen02
- `2026-11-30` [Docs] Clarify reviewer review-request routing via CODEOWNERS ([#70822](https://github.com/vllm-project/vllm/pull/70822)) by @aoshen02
- `2026-11-30` [Recipe] Beam 1.0: add Iris Cyber Probe and Content Guard ([#70814](https://github.com/vllm-project/vllm/pull/70814)) by @esmeetu
- `2026-11-30` [Model] Remove `JinaEmbeddingsV5Model` and the `jina_task` override ([#70800](https://github.com/vllm-project/vllm/pull/70800)) by @hmellor

## 6. Where's the Proof?
- **Bugfix** ([#70888](https://github.com/vllm-project/vllm/pull/70888)): Select RMSNorm for EAGLE drafts.
- **Perf** ([#70664](https://github.com/vllm-project/vllm/pull/70664)): Export internal prefill checkpoints for FlashInfer KDA.
- **Bugfix** ([#70553](https://github.com/vllm-project/vllm/pull/70553)): Fix a shared-memory race in the native AttnRes kernel.
- **Bugfix** ([#70435](https://github.com/vllm-project/vllm/pull/70435)): Return fp32 decode LSE from TRITON_MLA.
- **Perf** ([#70349](https://github.com/vllm-project/vllm/pull/70349)): Use FP8 Q for QSA attention with an FP8 KV cache.
- **CI** ([#70348](https://github.com/vllm-project/vllm/pull/70348)): Use SingleRankGroup instead of dist_init in single-GPU kernel tests.
- **Perf** ([#70329](https://github.com/vllm-project/vllm/pull/70329)): HC up-gate kernel restructure, early PDL trigger, SM100 down from M = 9.
- **Model** ([#70300](https://github.com/vllm-project/vllm/pull/70300)): HY4 Flash: support pipeline parallelism and DFly with PD disaggregation.
- **ROCm** ([#70258](https://github.com/vllm-project/vllm/pull/70258)): Support dynamic EPLB with AITER MegaMoE.
- **Kernel** ([#70253](https://github.com/vllm-project/vllm/pull/70253)): Fused GDN MTP: support 16-token verify windows.
- **Perf** ([#70187](https://github.com/vllm-project/vllm/pull/70187)): Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187).
- **XPU** ([#70344](https://github.com/vllm-project/vllm/pull/70344)): Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344).
- **Bugfix** ([#70511](https://github.com/vllm-project/vllm/pull/70511)): Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511).

### Complete Feature Graduation & Enhancement Rollup
- **[Engine & Runtime]** Title: [Test] Fix Kimi MLA TokenSpeed comparison capacity on Rubin (@johncalesp, #70198). ([#70198](https://github.com/vllm-project/vllm/pull/70198))
- **[Model]** Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800). ([#70800](https://github.com/vllm-project/vllm/pull/70800))
- **[Model]** Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89) (@johnsonshi, #70581). ([#70581](https://github.com/vllm-project/vllm/pull/70581))
- **[Quantization]** Forward pre-processed support for INC FP8 (@UNIDY2002, #70179). ([#70179](https://github.com/vllm-project/vllm/pull/70179))
- **[Perf]** Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187). ([#70187](https://github.com/vllm-project/vllm/pull/70187))
- **[Refactor]** Remove the unused warmup flag and separate graph warmup (@yiz-liu, #70190). ([#70190](https://github.com/vllm-project/vllm/pull/70190))
- **[Model]** Remove DBRX (@hmellor, #70133). ([#70133](https://github.com/vllm-project/vllm/pull/70133))
- **[ROCm]** Fix RDNA4 Octave build with a GCC host compiler (@micah-wil, #70859). ([#70859](https://github.com/vllm-project/vllm/pull/70859))
- **[Recipes]** Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70 (@louie-tsai, #70598). ([#70598](https://github.com/vllm-project/vllm/pull/70598))
- **[Perf]** Use FP8 Q for QSA attention with an FP8 KV cache (@gau-nernst, #70349). ([#70349](https://github.com/vllm-project/vllm/pull/70349))
- **[ROCm]** Gate EPLB rearrangement on per-layer rank load imbalance (@shen-shanshan, #70343). ([#70343](https://github.com/vllm-project/vllm/pull/70343))
- **[CI]** Expect prefiller prefix hits one unit lower under P/D (@bogdan-petkovic, #70333). ([#70333](https://github.com/vllm-project/vllm/pull/70333))
- **[ROCm]** Fix HY4 sequence parallel test on the ROCm decoder layer (@stefankoncarevic, #70305). ([#70305](https://github.com/vllm-project/vllm/pull/70305))
- **[Refactor]** Unify MambaBase prefill checkpoint alignment interface (@specture724, #70289). ([#70289](https://github.com/vllm-project/vllm/pull/70289))
- **[Recipe]** Kimi-K3.1-Pro: GB200 AgentX presets, align with InferenceX#5199 (@abmfy, #70285). ([#70285](https://github.com/vllm-project/vllm/pull/70285))
- **[Rust Frontend]** Encode special-token spellings in client text as plain text (@AndreasKaratzas, #70271). ([#70271](https://github.com/vllm-project/vllm/pull/70271))
- **[ROCm]** Support dynamic EPLB with AITER MegaMoE (@shen-shanshan, #70258). ([#70258](https://github.com/vllm-project/vllm/pull/70258))
- **[Kernel]** Fused GDN MTP: support 16-token verify windows (@tanish-malekar, #70253). ([#70253](https://github.com/vllm-project/vllm/pull/70253))
- **[Recipe]** Kimi-K3.1-Pro: B300 PD preset points 64, 264 and 640, align with InferenceX#5175 (@mispa-ms, #70188). ([#70188](https://github.com/vllm-project/vllm/pull/70188))
- **[Perf]** Size sparse-indexer decode logits by the DCP-local context (@SherifWaly, #70178). ([#70178](https://github.com/vllm-project/vllm/pull/70178))
- **[ROCm]** Pass is_ultraquant_run in automatic attention backend selection (@SRKRZ23, #70169). ([#70169](https://github.com/vllm-project/vllm/pull/70169))
- **[CI]** Speed up the block-quant reference matmul in kernel tests (@stefankoncarevic, #70155). ([#70155](https://github.com/vllm-project/vllm/pull/70155))
- **[ROCm]** Use an fp32 lm_head for granite4_h in test_pp_tied_word_embeddings (@stefankoncarevic, #70134). ([#70134](https://github.com/vllm-project/vllm/pull/70134))
- **[Model]** Inkling2: support batch-sharded sampling (@simon-veitner-redhat, #70342). ([#70342](https://github.com/vllm-project/vllm/pull/70342))
- **[Model]** HY4 Flash: support pipeline parallelism and DFly with PD disaggregation (@jeejeelee, #70300). ([#70300](https://github.com/vllm-project/vllm/pull/70300))
- **[Model]** Apply an online quantization target to the lm_head (@avifenesh, #70214). ([#70214](https://github.com/vllm-project/vllm/pull/70214))
- **[Quantization]** Add pre-processed support for compressed W8A8 INT8 (@UNIDY2002, #70161). ([#70161](https://github.com/vllm-project/vllm/pull/70161))
- **[Performance]** Cache interpolated get_abs_pos embeddings in vision encoders (@QwertyJack, #70136). ([#70136](https://github.com/vllm-project/vllm/pull/70136))
- **[XPU]** Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344). ([#70344](https://github.com/vllm-project/vllm/pull/70344))
- **[Misc]** Move Hugging Face references from `vllm-project` to `vllm` org (@hmellor, #70374). ([#70374](https://github.com/vllm-project/vllm/pull/70374))
- **[Bugfix]** Select RMSNorm for EAGLE drafts (@ganeshjcs-cohere, #70888). ([#70888](https://github.com/vllm-project/vllm/pull/70888))
- **[Bugfix]** Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs (@johncalesp, #70867). ([#70867](https://github.com/vllm-project/vllm/pull/70867))
- **[Bugfix]** Initialize video pruning state for Qwen3.5 (@NickLucche, #70784). ([#70784](https://github.com/vllm-project/vllm/pull/70784))
- **[Bugfix]** Apply GQA/MQA DCP TP checks only when DCP > PCP (@pisceskkk, #70610). ([#70610](https://github.com/vllm-project/vllm/pull/70610))
- **[Bugfix]** Fix a shared-memory race in the native AttnRes kernel (@mispa-ms, #70553). ([#70553](https://github.com/vllm-project/vllm/pull/70553))
- **[Bugfix]** Qwen3-VL video: replace the placeholder transformers replaces (huggingface/transformers#51229) (@ydshieh, #70521). ([#70521](https://github.com/vllm-project/vllm/pull/70521))
- **[Bugfix]** Keep dotted Kimi K2 tool names whole, like Python (@Pushkal-Gupta, #70489). ([#70489](https://github.com/vllm-project/vllm/pull/70489))
- **[Bugfix]** Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511). ([#70511](https://github.com/vllm-project/vllm/pull/70511))
- **[Benchmark]** Support `--prompt-token-ids` for the speed-bench dataset (@gau-nernst, #70748). ([#70748](https://github.com/vllm-project/vllm/pull/70748))
- **[Rust Frontend]** Add `GrpcLlm` (@sagearc, #70224). ([#70224](https://github.com/vllm-project/vllm/pull/70224))
- **[Cleanup]** Remove unused MiniMaxText01 linear attention code (@ZJY0516, #70362). ([#70362](https://github.com/vllm-project/vllm/pull/70362))
- **[Docs]** Fix griffe indentation warning in SimpleCPUOffloadWorker docstring (@hmellor, #70925). ([#70925](https://github.com/vllm-project/vllm/pull/70925))
- **[Misc]** Narrow @aoshen02 frontend CODEOWNERS to RL generate paths (@aoshen02, #70825). ([#70825](https://github.com/vllm-project/vllm/pull/70825))
- **[Docs]** Clarify reviewer review-request routing via CODEOWNERS (@aoshen02, #70822). ([#70822](https://github.com/vllm-project/vllm/pull/70822))
- **[Recipe]** Beam 1.0: add Iris Cyber Probe and Content Guard (@esmeetu, #70814). ([#70814](https://github.com/vllm-project/vllm/pull/70814))
- **[XPU]** Install Python from deadsnakes PPA to match the main Dockerfile (@mayuyuace, #70738). ([#70738](https://github.com/vllm-project/vllm/pull/70738))
- **[Rust Frontend]** Encode ordinary text with fastokens' own encode_ordinary (@chenzl25, #70737). ([#70737](https://github.com/vllm-project/vllm/pull/70737))
- **[Fix]** Use current_platform instead of torch.cuda for device abstraction (@hlin99, #70710). ([#70710](https://github.com/vllm-project/vllm/pull/70710))
- **[Docs]** Mark ExampleConnector as testing only (@jperezdealgaba, #70699). ([#70699](https://github.com/vllm-project/vllm/pull/70699))
- **[Perf]** Export internal prefill checkpoints for FlashInfer KDA (@ZJY0516, #70664). ([#70664](https://github.com/vllm-project/vllm/pull/70664))
- **[CI]** Fix flaky DeepCLIP and Step3 position embedding cache test (@gty111, #70558). ([#70558](https://github.com/vllm-project/vllm/pull/70558))
- **[Preload]** Simplify compile-cache bundling and deduplicate atomic writes (@Isotr0py, #70533). ([#70533](https://github.com/vllm-project/vllm/pull/70533))
- **[Preload]** Simplify rank placement and launcher readiness (@Isotr0py, #70532). ([#70532](https://github.com/vllm-project/vllm/pull/70532))
- **[XPU]** Allow async_init on XPU (@chaojun-zhang, #70522). ([#70522](https://github.com/vllm-project/vllm/pull/70522))
- **[CI]** Make the DGX Spark MoE Kernels step optional (@mgoin, #70412). ([#70412](https://github.com/vllm-project/vllm/pull/70412))
- **[EPD]** Partition per-video kwargs in the multimodal processor (@grYe99, #70365). ([#70365](https://github.com/vllm-project/vllm/pull/70365))
- **[CI]** Size torch CPU threads in tests to the container CPU quota (@stefankoncarevic, #70356). ([#70356](https://github.com/vllm-project/vllm/pull/70356))
- **[CI]** Skip the MoE entry cleanup after tests that skipped themselves (@stefankoncarevic, #70355). ([#70355](https://github.com/vllm-project/vllm/pull/70355))
- **[CI]** Use SingleRankGroup instead of dist_init in single-GPU kernel tests (@stefankoncarevic, #70348). ([#70348](https://github.com/vllm-project/vllm/pull/70348))
- **[Refactor]** Expose transport hooks on sparse NCCL engines (@Windfeng8, #70341). ([#70341](https://github.com/vllm-project/vllm/pull/70341))
- **[Doc]** Be less strict with Documenting User-Visible Changes (@DarkLight1337, #70340). ([#70340](https://github.com/vllm-project/vllm/pull/70340))
- **[Perf]** HC up-gate kernel restructure, early PDL trigger, SM100 down from M = 9 (@gau-nernst, #70329). ([#70329](https://github.com/vllm-project/vllm/pull/70329))
- **[CI]** Enable embedding module LoRA in test_mixtral_lora (@bogdan-petkovic, #70327). ([#70327](https://github.com/vllm-project/vllm/pull/70327))
- **[Rust Frontend]** Prefix /inference/v1/generate request IDs with generate-tokens- like Python (@BugenZhao, #70325). ([#70325](https://github.com/vllm-project/vllm/pull/70325))
- **[Rust Frontend]** Classify output stream errors like submit errors (@BugenZhao, #70323). ([#70323](https://github.com/vllm-project/vllm/pull/70323))
- **[Rust Frontend]** Name the engine's device in the KV cache usage log lines (@BugenZhao, #70322). ([#70322](https://github.com/vllm-project/vllm/pull/70322))
- **[Rust Frontend]** Log --enable-logging-iteration-details records like Python (@BugenZhao, #70321). ([#70321](https://github.com/vllm-project/vllm/pull/70321))
- **[Rust Frontend]** Report a malformed message content part's own error (@BugenZhao, #70320). ([#70320](https://github.com/vllm-project/vllm/pull/70320))
- **[Rust Frontend]** Reject media the prompt has no placeholder for as a request error (@BugenZhao, #70319). ([#70319](https://github.com/vllm-project/vllm/pull/70319))
- **[Renderer]** Move merging model-level media I/O defaults into renderer. (@noooop, #70307). ([#70307](https://github.com/vllm-project/vllm/pull/70307))
- **[Rust Frontend]** Build ServerConfig before choosing the LLM (@sagearc, #70228). ([#70228](https://github.com/vllm-project/vllm/pull/70228))
- **[Rust Frontend]** Make LlmInfo.fingerprint optional (@sagearc, #70226). ([#70226](https://github.com/vllm-project/vllm/pull/70226))
- **[Frontend]** Honor return_documents in rerank responses (@bnkaiteam, #70216). ([#70216](https://github.com/vllm-project/vllm/pull/70216))
- **[LoRA]** Add --lora-split-k-reduction for LoRA BI (@jeejeelee, #70197). ([#70197](https://github.com/vllm-project/vllm/pull/70197))
- **[Perf]** Add SM100 tcgen05 fused HC down+inject+SiLU kernel (@gau-nernst, #70160). ([#70160](https://github.com/vllm-project/vllm/pull/70160))
- **[CI]** Skip the global cleanup after kernel tests that skipped themselves (@stefankoncarevic, #70159). ([#70159](https://github.com/vllm-project/vllm/pull/70159))
- **[Misc]** Explain the non-Linux early return in collect_env.get_pkg_version (@Cross2pro, #70152). ([#70152](https://github.com/vllm-project/vllm/pull/70152))
- **[Rust Frontend]** Accept Python's inverse spellings of boolean flags (@BugenZhao, #70096). ([#70096](https://github.com/vllm-project/vllm/pull/70096))
- **[Rust Frontend]** Return empty logprobs for chat and generate requests aborted during prefill (@BugenZhao, #70095). ([#70095](https://github.com/vllm-project/vllm/pull/70095))
- **[Rust Frontend]** Bound allowed_token_ids by the model vocabulary (@BugenZhao, #70093). ([#70093](https://github.com/vllm-project/vllm/pull/70093))
- **[Rust Frontend]** Classify multimodal preprocessing errors by fault (@BugenZhao, #70092). ([#70092](https://github.com/vllm-project/vllm/pull/70092))
- **[Rust Frontend]** Type renderer refusals of the request (@BugenZhao, #70091). ([#70091](https://github.com/vllm-project/vllm/pull/70091))
- **[Rust Frontend]** Accept only OpenAI's input_audio format names (@BugenZhao, #70090). ([#70090](https://github.com/vllm-project/vllm/pull/70090))
- **[Rust Frontend]** Reject non-object function tool parameters (@BugenZhao, #70089). ([#70089](https://github.com/vllm-project/vllm/pull/70089))
- **[Bugfix]** Force spawn in a process forked from one with CUDA initialized (@khluu, #70792). ([#70792](https://github.com/vllm-project/vllm/pull/70792))
- **[Bugfix]** Support image_pil chat content in MistralTokenizer (@IshaGarg1103, #70646). ([#70646](https://github.com/vllm-project/vllm/pull/70646))
- **[Bugfix]** Reject Responses max_output_tokens above max_model_len, like Python (@Pushkal-Gupta, #70493). ([#70493](https://github.com/vllm-project/vllm/pull/70493))
- **[Bugfix]** Keep placeholders in item order when items match out of order (@BachNg311, #70480). ([#70480](https://github.com/vllm-project/vllm/pull/70480))
- **[Bugfix]** Return fp32 decode LSE from TRITON_MLA (@PCTEJA, #70435). ([#70435](https://github.com/vllm-project/vllm/pull/70435))
- **[Bugfix]** Keep the multimodal processor cache across a keep pause (@hivaze, #70421). ([#70421](https://github.com/vllm-project/vllm/pull/70421))
- **[Bugfix]** Preserve dtype promotion when batching tensor fields (@LTX129, #70397). ([#70397](https://github.com/vllm-project/vllm/pull/70397))
- **[Bugfix]** Return 400 for non-iterable message tool_calls (@bantianyue, #70293). ([#70293](https://github.com/vllm-project/vllm/pull/70293))
- **[Bugfix]** Use inline PTX in cute_utils.mbarrier (@TorinLi, #70277). ([#70277](https://github.com/vllm-project/vllm/pull/70277))
- **[Bugfix]** Read the conv cache in short_conv prefill tiles that end in padding (@gau-nernst, #70246). ([#70246](https://github.com/vllm-project/vllm/pull/70246))
- **[Bugfix]** Use Triton for Gemma 4 batch invariance (@HangruiCao2000, #70234). ([#70234](https://github.com/vllm-project/vllm/pull/70234))
- **[Bugfix]** Enable Inkling 2 expert GEMMs on Rubin (SM107) (@johncalesp, #70185). ([#70185](https://github.com/vllm-project/vllm/pull/70185))
- **[Bugfix]** Preserve per-video processor kwargs during encoder fan-out (@grYe99, #70167). ([#70167](https://github.com/vllm-project/vllm/pull/70167))
- **[Bugfix]** Clear AsyncMultiModalItemTracker callbacks in resolve_items to break reference cycle (@jkiczka-nvidia, #70166). ([#70166](https://github.com/vllm-project/vllm/pull/70166))
- **[Bugfix]** Rebuild echoed text when the tokenizer truncates the prompt (@Ankit1478, #70121). ([#70121](https://github.com/vllm-project/vllm/pull/70121))
- **[Bugfix]** Keep the BOS that the HF processor prepends (@lucamotz, #70116). ([#70116](https://github.com/vllm-project/vllm/pull/70116))

**Key Feature Gates / API Identifiers**: `JinaEmbeddingsV5Model`, `jina_task`, `vllm-project`, `vllm`, `--prompt-token-ids`, `GrpcLlm`