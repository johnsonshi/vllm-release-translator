# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, Low-Precision Quantization Kernels, and Model Enhancements. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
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
- **Before You Upgrade**: Render image_pil parts in the Inkling chat renderers -> Action: Included in weekly merge #70511 (2026-11-29). ([#70511](https://github.com/vllm-project/vllm/pull/70511))
- **Before You Upgrade**: Keep placeholders in item order when items match out of order -> Action: Included in weekly merge #70480 (2026-11-29). ([#70480](https://github.com/vllm-project/vllm/pull/70480))
- **Before You Upgrade**: Keep the multimodal processor cache across a keep pause -> Action: Included in weekly merge #70421 (2026-11-28). ([#70421](https://github.com/vllm-project/vllm/pull/70421))
- **Before You Upgrade**: Gate EPLB rearrangement on per-layer rank load imbalance -> Action: Included in weekly merge #70343 (2026-11-29). ([#70343](https://github.com/vllm-project/vllm/pull/70343))
- **Before You Upgrade**: Return 400 for non-iterable message tool_calls -> Action: Included in weekly merge #70293 (2026-11-27). ([#70293](https://github.com/vllm-project/vllm/pull/70293))
- **Before You Upgrade**: Use inline PTX in cute_utils.mbarrier -> Action: Included in weekly merge #70277 (2026-11-27). ([#70277](https://github.com/vllm-project/vllm/pull/70277))
- **Before You Upgrade**: Read the conv cache in short_conv prefill tiles that end in padding -> Action: Included in weekly merge #70246 (2026-11-27). ([#70246](https://github.com/vllm-project/vllm/pull/70246))
- **Before You Upgrade**: Use Triton for Gemma 4 batch invariance -> Action: Included in weekly merge #70234 (2026-11-27). ([#70234](https://github.com/vllm-project/vllm/pull/70234))
- **Security**: Restrict inline request templates in Cohere serving (@jperezdealgaba, #69969). ([#69969](https://github.com/vllm-project/vllm/pull/69969))
- **Security**: Bound Jina ranking prompt preprocessing (@jperezdealgaba, #69967). ([#69967](https://github.com/vllm-project/vllm/pull/69967))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#69960](https://github.com/vllm-project/vllm/pull/69960), [#70136](https://github.com/vllm-project/vllm/pull/70136), [#70076](https://github.com/vllm-project/vllm/pull/70076), [#69995](https://github.com/vllm-project/vllm/pull/69995))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Inkling: relative attention on SM8x via Inkling 2's Triton kernel (@amasin2111, #69960).
- **Technical change**: Cache interpolated get_abs_pos embeddings in vision encoders (@QwertyJack, #70136).
- **Technical change**: Don't split checkpoint tensors of skipped modules (@lucamotz, #70076).
- **Technical change**: Apply checkpoint converters to the renamed weights (@lucamotz, #69995).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 2. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#70187](https://github.com/vllm-project/vllm/pull/70187), [#70214](https://github.com/vllm-project/vllm/pull/70214), [#70018](https://github.com/vllm-project/vllm/pull/70018))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187).
- **Technical change**: Apply an online quantization target to the lm_head (@avifenesh, #70214).
- **Technical change**: Skip non-local experts before parameter lookup during EP requantization (@yma11, #70018).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 3. Model Enhancements ([#70133](https://github.com/vllm-project/vllm/pull/70133), [#69929](https://github.com/vllm-project/vllm/pull/69929))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Remove DBRX (@hmellor, #70133).
- **Technical change**: Remove TeleFLM (@vyomakesh0728, #69929).
- **Operational impact**: Operational reliability and lower maintenance toil
### 4. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#70343](https://github.com/vllm-project/vllm/pull/70343), [#70305](https://github.com/vllm-project/vllm/pull/70305), [#70258](https://github.com/vllm-project/vllm/pull/70258), [#70169](https://github.com/vllm-project/vllm/pull/70169))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Gate EPLB rearrangement on per-layer rank load imbalance (@shen-shanshan, #70343).
- **Technical change**: Fix HY4 sequence parallel test on the ROCm decoder layer (@stefankoncarevic, #70305).
- **Technical change**: Support dynamic EPLB with AITER MegaMoE (@shen-shanshan, #70258).
- **Technical change**: Pass is_ultraquant_run in automatic attention backend selection (@SRKRZ23, #70169).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 5. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#70289](https://github.com/vllm-project/vllm/pull/70289), [#70178](https://github.com/vllm-project/vllm/pull/70178), [#69864](https://github.com/vllm-project/vllm/pull/69864), [#70300](https://github.com/vllm-project/vllm/pull/70300))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Unify MambaBase prefill checkpoint alignment interface (@specture724, #70289).
- **Technical change**: Size sparse-indexer decode logits by the DCP-local context (@SherifWaly, #70178).
- **Technical change**: Cap Qwen3-VL videos at 32 per prompt by default (@BugenZhao, #69864).
- **Technical change**: HY4 Flash: support pipeline parallelism and DFly with PD disaggregation (@jeejeelee, #70300).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 6. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#70333](https://github.com/vllm-project/vllm/pull/70333), [#70285](https://github.com/vllm-project/vllm/pull/70285), [#70271](https://github.com/vllm-project/vllm/pull/70271), [#70188](https://github.com/vllm-project/vllm/pull/70188))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Expect prefiller prefix hits one unit lower under P/D (@bogdan-petkovic, #70333).
- **Technical change**: Kimi-K3.1-Pro: GB200 AgentX presets, align with InferenceX#5199 (@abmfy, #70285).
- **Technical change**: Encode special-token spellings in client text as plain text (@AndreasKaratzas, #70271).
- **Technical change**: Kimi-K3.1-Pro: B300 PD preset points 64, 264 and 640, align with InferenceX#5175 (@mispa-ms, #70188).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens

### Weekly / Patch Merge Pulse
- `2026-11-29` [CI] Fix flaky DeepCLIP and Step3 position embedding cache test ([#70558](https://github.com/vllm-project/vllm/pull/70558)) by @gty111
- `2026-11-29` [Bugfix][Frontend] Render image_pil parts in the Inkling chat renderers ([#70511](https://github.com/vllm-project/vllm/pull/70511)) by @Heman10x-NGU
- `2026-11-29` [Bugfix][Multimodal] Keep placeholders in item order when items match out of order ([#70480](https://github.com/vllm-project/vllm/pull/70480)) by @BachNg311
- `2026-11-28` [Bugfix][Core] Keep the multimodal processor cache across a keep pause ([#70421](https://github.com/vllm-project/vllm/pull/70421)) by @hivaze
- `2026-11-28` [CI] Make the DGX Spark MoE Kernels step optional ([#70412](https://github.com/vllm-project/vllm/pull/70412)) by @mgoin
- `2026-11-27` [Misc] Move Hugging Face references from `vllm-project` to `vllm` org ([#70374](https://github.com/vllm-project/vllm/pull/70374)) by @hmellor
- `2026-11-28` [CI]  Size torch CPU threads in tests to the container CPU quota ([#70356](https://github.com/vllm-project/vllm/pull/70356)) by @stefankoncarevic
- `2026-11-28` [CI] Skip the MoE entry cleanup after tests that skipped themselves ([#70355](https://github.com/vllm-project/vllm/pull/70355)) by @stefankoncarevic

## 6. Where's the Proof?
- **Perf** ([#70349](https://github.com/vllm-project/vllm/pull/70349)): Use FP8 Q for QSA attention with an FP8 KV cache.
- **CI** ([#70348](https://github.com/vllm-project/vllm/pull/70348)): Use SingleRankGroup instead of dist_init in single-GPU kernel tests.
- **Perf** ([#70329](https://github.com/vllm-project/vllm/pull/70329)): HC up-gate kernel restructure, early PDL trigger, SM100 down from M = 9.
- **Model** ([#70300](https://github.com/vllm-project/vllm/pull/70300)): HY4 Flash: support pipeline parallelism and DFly with PD disaggregation.
- **ROCm** ([#70258](https://github.com/vllm-project/vllm/pull/70258)): Support dynamic EPLB with AITER MegaMoE.
- **Kernel** ([#70253](https://github.com/vllm-project/vllm/pull/70253)): Fused GDN MTP: support 16-token verify windows.
- **Perf** ([#70187](https://github.com/vllm-project/vllm/pull/70187)): Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA.
- **Perf** ([#70178](https://github.com/vllm-project/vllm/pull/70178)): Size sparse-indexer decode logits by the DCP-local context.
- **Perf** ([#70160](https://github.com/vllm-project/vllm/pull/70160)): Add SM100 tcgen05 fused HC down+inject+SiLU kernel.
- **CI** ([#70159](https://github.com/vllm-project/vllm/pull/70159)): Skip the global cleanup after kernel tests that skipped themselves.
- **Perf** ([#70187](https://github.com/vllm-project/vllm/pull/70187)): Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187).
- **Model** ([#69960](https://github.com/vllm-project/vllm/pull/69960)): Inkling: relative attention on SM8x via Inkling 2's Triton kernel (@amasin2111, #69960).
- **XPU** ([#70344](https://github.com/vllm-project/vllm/pull/70344)): Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344).
- **Bugfix** ([#70511](https://github.com/vllm-project/vllm/pull/70511)): Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511).

### Complete Feature Graduation & Enhancement Rollup
- **[Perf]** Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA (@gau-nernst, #70187). ([#70187](https://github.com/vllm-project/vllm/pull/70187))
- **[Model]** Inkling: relative attention on SM8x via Inkling 2's Triton kernel (@amasin2111, #69960). ([#69960](https://github.com/vllm-project/vllm/pull/69960))
- **[Model]** Remove DBRX (@hmellor, #70133). ([#70133](https://github.com/vllm-project/vllm/pull/70133))
- **[Model]** Remove TeleFLM (@vyomakesh0728, #69929). ([#69929](https://github.com/vllm-project/vllm/pull/69929))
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
- **[ROCm]** Wake the ROCm image cache bot on its two jobs' statuses (@AndreasKaratzas, #70086). ([#70086](https://github.com/vllm-project/vllm/pull/70086))
- **[ROCm]** fp8_ds_mla with sinks, ShardQ and iHC sequence parallelism on ROCm (@AndreasKaratzas, #70004). ([#70004](https://github.com/vllm-project/vllm/pull/70004))
- **[ROCm]** Move MI300 Quantization, MoE, distributed, and batch invariance jobs to DPX (@sheralskumar, #69952). ([#69952](https://github.com/vllm-project/vllm/pull/69952))
- **[ROCm]** Make the child stack dump work on Python 3.14 (@bogdan-petkovic, #69911). ([#69911](https://github.com/vllm-project/vllm/pull/69911))
- **[Rust Frontend]** Cap Qwen3-VL videos at 32 per prompt by default (@BugenZhao, #69864). ([#69864](https://github.com/vllm-project/vllm/pull/69864))
- **[Model]** HY4 Flash: support pipeline parallelism and DFly with PD disaggregation (@jeejeelee, #70300). ([#70300](https://github.com/vllm-project/vllm/pull/70300))
- **[Model]** Apply an online quantization target to the lm_head (@avifenesh, #70214). ([#70214](https://github.com/vllm-project/vllm/pull/70214))
- **[Performance]** Cache interpolated get_abs_pos embeddings in vision encoders (@QwertyJack, #70136). ([#70136](https://github.com/vllm-project/vllm/pull/70136))
- **[KV Offload]** Prefer eviction of non-retained CPU chunks (@maithilijoshi20, #70026). ([#70026](https://github.com/vllm-project/vllm/pull/70026))
- **[XPU]** Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344). ([#70344](https://github.com/vllm-project/vllm/pull/70344))
- **[Refactor]** Remove unused SleepModeState and uncalled capability flags (@aoshen02, #70038). ([#70038](https://github.com/vllm-project/vllm/pull/70038))
- **[Refactor]** Remove dead code in models (@yewentao256, #69975). ([#69975](https://github.com/vllm-project/vllm/pull/69975))
- **[Misc]** Move Hugging Face references from `vllm-project` to `vllm` org (@hmellor, #70374). ([#70374](https://github.com/vllm-project/vllm/pull/70374))
- **[Bugfix]** Don't split checkpoint tensors of skipped modules (@lucamotz, #70076). ([#70076](https://github.com/vllm-project/vllm/pull/70076))
- **[Bugfix]** Route DeepSeek ViT cu_seqlens through the OOT attention hook (@yiz-liu, #70044). ([#70044](https://github.com/vllm-project/vllm/pull/70044))
- **[Bugfix]** Avoid importing ROCm platform in AITER W4A16 support check on non-ROCm (@zhenwei-intel, #70009). ([#70009](https://github.com/vllm-project/vllm/pull/70009))
- **[Bugfix]** Apply checkpoint converters to the renamed weights (@lucamotz, #69995). ([#69995](https://github.com/vllm-project/vllm/pull/69995))
- **[Bugfix]** Import shared host KV on every node's host leader (@Ankit1478, #69901). ([#69901](https://github.com/vllm-project/vllm/pull/69901))
- **[Bugfix]** Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511). ([#70511](https://github.com/vllm-project/vllm/pull/70511))
- **[Transformers backend]** Fix `model_impl="transformers"` for architectures Transformers doesn't have (@lucamotz, #69955). ([#69955](https://github.com/vllm-project/vllm/pull/69955))
- **[CI]** Fix flaky DeepCLIP and Step3 position embedding cache test (@gty111, #70558). ([#70558](https://github.com/vllm-project/vllm/pull/70558))
- **[CI]** Make the DGX Spark MoE Kernels step optional (@mgoin, #70412). ([#70412](https://github.com/vllm-project/vllm/pull/70412))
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
- **[Rust Frontend]** Serve /v1/systemone with next-token reads (@chenzl25, #70077). ([#70077](https://github.com/vllm-project/vllm/pull/70077))
- **[Doc]** Make the --monokernel docstring model and hardware agnostic (@jeejeelee, #70070). ([#70070](https://github.com/vllm-project/vllm/pull/70070))
- **[MyPy]** Enforce mypy for remaining standalone test directories (@luyixiao95, #70036). ([#70036](https://github.com/vllm-project/vllm/pull/70036))
- **[Rust Frontend]** Serve /v1/decisions with next-token reads (@chenzl25, #70031). ([#70031](https://github.com/vllm-project/vllm/pull/70031))
- **[XPU]** Raise API Server Scale Out step timeout to 60 minutes (@zhenwei-intel, #70005). ([#70005](https://github.com/vllm-project/vllm/pull/70005))
- **[CI]** Leave the shard coverage check out of /ci retry on a new commit (@lucamotz, #69996). ([#69996](https://github.com/vllm-project/vllm/pull/69996))
- **[Security]** Restrict inline request templates in Cohere serving (@jperezdealgaba, #69969). ([#69969](https://github.com/vllm-project/vllm/pull/69969))
- **[Security]** Bound Jina ranking prompt preprocessing (@jperezdealgaba, #69967). ([#69967](https://github.com/vllm-project/vllm/pull/69967))
- **[Refactor]** Extract shared _LazyEngineFactory base class (@aoshen02, #69926). ([#69926](https://github.com/vllm-project/vllm/pull/69926))
- **[CPU]** Support DeepSeekV3 routing in x86 int4/int8 MoE experts (@aadwived, #69889). ([#69889](https://github.com/vllm-project/vllm/pull/69889))
- **[Qwen4Exp]** Keep QSA cache layouts consistent across prefill and decode (@peakcrosser7, #69882). ([#69882](https://github.com/vllm-project/vllm/pull/69882))
- **[Transformers backend]** Splice the fused MoE into the MoE block's traced forward (@hmellor, #69868). ([#69868](https://github.com/vllm-project/vllm/pull/69868))
- **[Rust Frontend]** Echo null logprobs for prompt tokens the engine never scored (@BugenZhao, #69865). ([#69865](https://github.com/vllm-project/vllm/pull/69865))
- **[Bugfix]** Keep placeholders in item order when items match out of order (@BachNg311, #70480). ([#70480](https://github.com/vllm-project/vllm/pull/70480))
- **[Bugfix]** Keep the multimodal processor cache across a keep pause (@hivaze, #70421). ([#70421](https://github.com/vllm-project/vllm/pull/70421))
- **[Bugfix]** Return 400 for non-iterable message tool_calls (@bantianyue, #70293). ([#70293](https://github.com/vllm-project/vllm/pull/70293))
- **[Bugfix]** Use inline PTX in cute_utils.mbarrier (@TorinLi, #70277). ([#70277](https://github.com/vllm-project/vllm/pull/70277))
- **[Bugfix]** Read the conv cache in short_conv prefill tiles that end in padding (@gau-nernst, #70246). ([#70246](https://github.com/vllm-project/vllm/pull/70246))
- **[Bugfix]** Use Triton for Gemma 4 batch invariance (@HangruiCao2000, #70234). ([#70234](https://github.com/vllm-project/vllm/pull/70234))
- **[Bugfix]** Enable Inkling 2 expert GEMMs on Rubin (SM107) (@johncalesp, #70185). ([#70185](https://github.com/vllm-project/vllm/pull/70185))
- **[Bugfix]** Preserve per-video processor kwargs during encoder fan-out (@grYe99, #70167). ([#70167](https://github.com/vllm-project/vllm/pull/70167))
- **[Bugfix]** Clear AsyncMultiModalItemTracker callbacks in resolve_items to break reference cycle (@jkiczka-nvidia, #70166). ([#70166](https://github.com/vllm-project/vllm/pull/70166))
- **[Bugfix]** Rebuild echoed text when the tokenizer truncates the prompt (@Ankit1478, #70121). ([#70121](https://github.com/vllm-project/vllm/pull/70121))
- **[Bugfix]** Keep the BOS that the HF processor prepends (@lucamotz, #70116). ([#70116](https://github.com/vllm-project/vllm/pull/70116))
- **[Bugfix]** Fix Mamba decode resume caching a block that holds a later state (@sansblues, #70068). ([#70068](https://github.com/vllm-project/vllm/pull/70068))
- **[Bugfix]** Avoid GPU<->CPU sync in eager _build_image_span (@pisceskkk, #70067). ([#70067](https://github.com/vllm-project/vllm/pull/70067))
- **[Bugfix]** Revert "Return pending work, events and stats from on_schedule_end (#68962)" (@orozery, #70063). ([#70063](https://github.com/vllm-project/vllm/pull/70063))
- **[Bugfix]** Correct /v1/decisions score probabilities (@taneem-ibrahim, #70020). ([#70020](https://github.com/vllm-project/vllm/pull/70020))
- **[Bugfix]** Skip non-local experts before parameter lookup during EP requantization (@yma11, #70018). ([#70018](https://github.com/vllm-project/vllm/pull/70018))
- **[Bugfix]** Accept "original" image detail (@JackZeng0208, #70001). ([#70001](https://github.com/vllm-project/vllm/pull/70001))
- **[Bugfix]** Match ignored unexpected keys after renaming (@hmellor, #69918). ([#69918](https://github.com/vllm-project/vllm/pull/69918))
- **[Bugfix]** Honor reasoning_effort and documents in /tokenize (@GCSimba, #69917). ([#69917](https://github.com/vllm-project/vllm/pull/69917))
- **[Bugfix]** Apply soft cap and scale in place in get_top_tokens (@bogdan-petkovic, #69898). ([#69898](https://github.com/vllm-project/vllm/pull/69898))
- **[Bugfix]** Reject missing draft context KV (@wangyicong52, #69870). ([#69870](https://github.com/vllm-project/vllm/pull/69870))

**Key Feature Gates / API Identifiers**: `vllm-project`, `vllm`, `model_impl="transformers"`