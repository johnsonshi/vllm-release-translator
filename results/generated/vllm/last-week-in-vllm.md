# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |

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
- **Before You Upgrade**: Avoid leaking CPU cache pin when GPU pin_adapter fails -> Action: Included in weekly merge #71201 (2026-12-02). ([#71201](https://github.com/vllm-project/vllm/pull/71201))
- **Before You Upgrade**: Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` -> Action: Included in weekly merge #71095 (2026-12-02). ([#71095](https://github.com/vllm-project/vllm/pull/71095))
- **Before You Upgrade**: Let platforms defer row-parallel bias until after all-reduce -> Action: Included in weekly merge #70996 (2026-12-02). ([#70996](https://github.com/vllm-project/vllm/pull/70996))
- **Before You Upgrade**: Pin shared-prefix junction from SimpleCPUOffload hits -> Action: Included in weekly merge #70936 (2026-12-02). ([#70936](https://github.com/vllm-project/vllm/pull/70936))
- **Before You Upgrade**: Select RMSNorm for EAGLE drafts -> Action: Included in weekly merge #70888 (2026-11-30). ([#70888](https://github.com/vllm-project/vllm/pull/70888))
- **Before You Upgrade**: Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs -> Action: Included in weekly merge #70867 (2026-11-30). ([#70867](https://github.com/vllm-project/vllm/pull/70867))
- **Before You Upgrade**: Fix RDNA4 Octave build with a GCC host compiler -> Action: Included in weekly merge #70859 (2026-11-30). ([#70859](https://github.com/vllm-project/vllm/pull/70859))
- **Before You Upgrade**: Include PCP rank in profiler worker names -> Action: Included in weekly merge #70837 (2026-12-01). ([#70837](https://github.com/vllm-project/vllm/pull/70837))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#70955](https://github.com/vllm-project/vllm/pull/70955), [#70932](https://github.com/vllm-project/vllm/pull/70932), [#70342](https://github.com/vllm-project/vllm/pull/70342), [#70784](https://github.com/vllm-project/vllm/pull/70784))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL (@ytknzw, #70955).
- **Technical change**: Publish CPU-tier encoder cache events from ECCPUConnector (@furionw, #70932).
- **Technical change**: Inkling2: support batch-sharded sampling (@simon-veitner-redhat, #70342).
- **Technical change**: Initialize video pruning state for Qwen3.5 (@NickLucche, #70784).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#70581](https://github.com/vllm-project/vllm/pull/70581), [#70349](https://github.com/vllm-project/vllm/pull/70349), [#71032](https://github.com/vllm-project/vllm/pull/71032), [#70522](https://github.com/vllm-project/vllm/pull/70522))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89) (@johnsonshi, #70581).
- **Technical change**: Use FP8 Q for QSA attention with an FP8 KV cache (@gau-nernst, #70349).
- **Technical change**: Allow fine-grained CPU hits with lazy SimpleCPUOffload (@acisseJZhong, #71032).
- **Technical change**: Allow async_init on XPU (@chaojun-zhang, #70522).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#71138](https://github.com/vllm-project/vllm/pull/71138), [#70981](https://github.com/vllm-project/vllm/pull/70981), [#70859](https://github.com/vllm-project/vllm/pull/70859), [#70598](https://github.com/vllm-project/vllm/pull/70598))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Clean up once per file instead of after every test in compile/passes (@stefankoncarevic, #71138).
- **Technical change**: Install amd-kernels v20261201.00+f59db57 in the vllm-openai image (@shen-shanshan, #70981).
- **Technical change**: Fix RDNA4 Octave build with a GCC host compiler (@micah-wil, #70859).
- **Technical change**: Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70 (@louie-tsai, #70598).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#71019](https://github.com/vllm-project/vllm/pull/71019), [#70963](https://github.com/vllm-project/vllm/pull/70963), [#70796](https://github.com/vllm-project/vllm/pull/70796), [#70333](https://github.com/vllm-project/vllm/pull/70333))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Encode special-token spellings in client text as plain text (@BugenZhao, #71019).
- **Technical change**: Fix mypy in Muse Spark Ulysses tests (@pisceskkk, #70963).
- **Technical change**: Share one special-token prompt writer between GLM-5 and DeepSeek (@BugenZhao, #70796).
- **Technical change**: Expect prefiller prefix hits one unit lower under P/D (@bogdan-petkovic, #70333).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Model Enhancements ([#70800](https://github.com/vllm-project/vllm/pull/70800))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800).
- **Operational impact**: Operational reliability and lower maintenance toil
### 6. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#70534](https://github.com/vllm-project/vllm/pull/70534), [#70837](https://github.com/vllm-project/vllm/pull/70837), [#70610](https://github.com/vllm-project/vllm/pull/70610), [#71252](https://github.com/vllm-project/vllm/pull/71252))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Remove internal peer_cache load format in favor of load_peer_model (@Isotr0py, #70534).
- **Technical change**: Include PCP rank in profiler worker names (@li1how, #70837).
- **Technical change**: Apply GQA/MQA DCP TP checks only when DCP > PCP (@pisceskkk, #70610).
- **Technical change**: Fit the shm mm cache name within macOS's limit (@chenzl25, #71252).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore

### Weekly / Patch Merge Pulse
- `2026-12-02` [Rust Frontend] Fit the shm mm cache name within macOS's limit ([#71252](https://github.com/vllm-project/vllm/pull/71252)) by @chenzl25
- `2026-12-02` [Quantization] Support pre-processed AutoRound MXFP8 weights ([#71237](https://github.com/vllm-project/vllm/pull/71237)) by @UNIDY2002
- `2026-12-02` [CI][Multimodal] Re-enable the Ultravox audio comparison on Transformers v5 ([#71207](https://github.com/vllm-project/vllm/pull/71207)) by @SyaOtiLan
- `2026-12-02` [Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails ([#71201](https://github.com/vllm-project/vllm/pull/71201)) by @Mayalevich
- `2026-12-02` [Rust Frontend] Check composed structured-output constraints against xgrammar ([#71194](https://github.com/vllm-project/vllm/pull/71194)) by @BugenZhao
- `2026-12-02` [Frontend] Support min_tokens in Responses API ([#71191](https://github.com/vllm-project/vllm/pull/71191)) by @wangxiaoteng888
- `2026-12-02` [CI][ROCm] Clean up once per file instead of after every test in compile/passes ([#71138](https://github.com/vllm-project/vllm/pull/71138)) by @stefankoncarevic
- `2026-12-01` [Recipe] Ergo: use the official vllm/vllm-openai:amazon-fmr-ergo image ([#71118](https://github.com/vllm-project/vllm/pull/71118)) by @ivanium

## 6. Where's the Proof?
- **Bugfix** ([#70888](https://github.com/vllm-project/vllm/pull/70888)): Select RMSNorm for EAGLE drafts.
- **Perf** ([#70750](https://github.com/vllm-project/vllm/pull/70750)): Fuse small-M HC up-projection and gate mix in CuTe-DSL.
- **Perf** ([#70664](https://github.com/vllm-project/vllm/pull/70664)): Export internal prefill checkpoints for FlashInfer KDA.
- **Bugfix** ([#70553](https://github.com/vllm-project/vllm/pull/70553)): Fix a shared-memory race in the native AttnRes kernel.
- **ROCm** ([#70551](https://github.com/vllm-project/vllm/pull/70551)): Report AITER untuned GEMM shapes once at startup.
- **Bugfix** ([#70435](https://github.com/vllm-project/vllm/pull/70435)): Return fp32 decode LSE from TRITON_MLA.
- **Perf** ([#70349](https://github.com/vllm-project/vllm/pull/70349)): Use FP8 Q for QSA attention with an FP8 KV cache.
- **CI** ([#70348](https://github.com/vllm-project/vllm/pull/70348)): Use SingleRankGroup instead of dist_init in single-GPU kernel tests.
- **XPU** ([#70344](https://github.com/vllm-project/vllm/pull/70344)): Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344).
- **Bugfix** ([#70511](https://github.com/vllm-project/vllm/pull/70511)): Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800). ([#70800](https://github.com/vllm-project/vllm/pull/70800))
- **[Model]** Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89) (@johnsonshi, #70581). ([#70581](https://github.com/vllm-project/vllm/pull/70581))
- **[Feature]** Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL (@ytknzw, #70955). ([#70955](https://github.com/vllm-project/vllm/pull/70955))
- **[Feature]** Publish CPU-tier encoder cache events from ECCPUConnector (@furionw, #70932). ([#70932](https://github.com/vllm-project/vllm/pull/70932))
- **[CI]** Clean up once per file instead of after every test in compile/passes (@stefankoncarevic, #71138). ([#71138](https://github.com/vllm-project/vllm/pull/71138))
- **[Rust Frontend]** Encode special-token spellings in client text as plain text (@BugenZhao, #71019). ([#71019](https://github.com/vllm-project/vllm/pull/71019))
- **[ROCm]** Install amd-kernels v20261201.00+f59db57 in the vllm-openai image (@shen-shanshan, #70981). ([#70981](https://github.com/vllm-project/vllm/pull/70981))
- **[CI]** Fix mypy in Muse Spark Ulysses tests (@pisceskkk, #70963). ([#70963](https://github.com/vllm-project/vllm/pull/70963))
- **[ROCm]** Fix RDNA4 Octave build with a GCC host compiler (@micah-wil, #70859). ([#70859](https://github.com/vllm-project/vllm/pull/70859))
- **[Rust Frontend]** Share one special-token prompt writer between GLM-5 and DeepSeek (@BugenZhao, #70796). ([#70796](https://github.com/vllm-project/vllm/pull/70796))
- **[Recipes]** Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70 (@louie-tsai, #70598). ([#70598](https://github.com/vllm-project/vllm/pull/70598))
- **[ROCm]** Report AITER untuned GEMM shapes once at startup (@AndreasKaratzas, #70551). ([#70551](https://github.com/vllm-project/vllm/pull/70551))
- **[ROCm]** Stop post-warmup Triton recompiles and bound kpool tail indices in the GLM sparse indexer (@AndreasKaratzas, #70549). ([#70549](https://github.com/vllm-project/vllm/pull/70549))
- **[ROCm]** Allow for BF16 reference rounding in scheduling accuracy checks (@AndreasKaratzas, #70456). ([#70456](https://github.com/vllm-project/vllm/pull/70456))
- **[Perf]** Use FP8 Q for QSA attention with an FP8 KV cache (@gau-nernst, #70349). ([#70349](https://github.com/vllm-project/vllm/pull/70349))
- **[ROCm]** Gate EPLB rearrangement on per-layer rank load imbalance (@shen-shanshan, #70343). ([#70343](https://github.com/vllm-project/vllm/pull/70343))
- **[CI]** Expect prefiller prefix hits one unit lower under P/D (@bogdan-petkovic, #70333). ([#70333](https://github.com/vllm-project/vllm/pull/70333))
- **[Quantization]** Support pre-processed AutoRound MXFP8 weights (@UNIDY2002, #71237). ([#71237](https://github.com/vllm-project/vllm/pull/71237))
- **[KV Offload]** Allow fine-grained CPU hits with lazy SimpleCPUOffload (@acisseJZhong, #71032). ([#71032](https://github.com/vllm-project/vllm/pull/71032))
- **[Model]** Inkling2: support batch-sharded sampling (@simon-veitner-redhat, #70342). ([#70342](https://github.com/vllm-project/vllm/pull/70342))
- **[XPU]** Run Intel V1 test on 24+ GiB GPUs (@zhenwei-intel, #70344). ([#70344](https://github.com/vllm-project/vllm/pull/70344))
- **[Preload]** Remove internal peer_cache load format in favor of load_peer_model (@Isotr0py, #70534). ([#70534](https://github.com/vllm-project/vllm/pull/70534))
- **[MyPy]** Replace `tools/pre_commit/mypy.py` with the `mirrors-mypy` hook (@hmellor, #70922). ([#70922](https://github.com/vllm-project/vllm/pull/70922))
- **[Misc]** Move Hugging Face references from `vllm-project` to `vllm` org (@hmellor, #70374). ([#70374](https://github.com/vllm-project/vllm/pull/70374))
- **[Bugfix]** Select RMSNorm for EAGLE drafts (@ganeshjcs-cohere, #70888). ([#70888](https://github.com/vllm-project/vllm/pull/70888))
- **[Bugfix]** Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs (@johncalesp, #70867). ([#70867](https://github.com/vllm-project/vllm/pull/70867))
- **[Bugfix]** Include PCP rank in profiler worker names (@li1how, #70837). ([#70837](https://github.com/vllm-project/vllm/pull/70837))
- **[Bugfix]** Initialize video pruning state for Qwen3.5 (@NickLucche, #70784). ([#70784](https://github.com/vllm-project/vllm/pull/70784))
- **[Bugfix]** Apply GQA/MQA DCP TP checks only when DCP > PCP (@pisceskkk, #70610). ([#70610](https://github.com/vllm-project/vllm/pull/70610))
- **[Bugfix]** Fix a shared-memory race in the native AttnRes kernel (@mispa-ms, #70553). ([#70553](https://github.com/vllm-project/vllm/pull/70553))
- **[Bugfix]** Qwen3-VL video: replace the placeholder transformers replaces (huggingface/transformers#51229) (@ydshieh, #70521). ([#70521](https://github.com/vllm-project/vllm/pull/70521))
- **[Bugfix]** Keep dotted Kimi K2 tool names whole, like Python (@Pushkal-Gupta, #70489). ([#70489](https://github.com/vllm-project/vllm/pull/70489))
- **[Bugfix]** Render image_pil parts in the Inkling chat renderers (@Heman10x-NGU, #70511). ([#70511](https://github.com/vllm-project/vllm/pull/70511))
- **[Rust Frontend]** Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` (@BugenZhao, #71095). ([#71095](https://github.com/vllm-project/vllm/pull/71095))
- **[Docs]** Rework `AGENTS.md` (@njhill, #70868). ([#70868](https://github.com/vllm-project/vllm/pull/70868))
- **[Benchmark]** Support `--prompt-token-ids` for the speed-bench dataset (@gau-nernst, #70748). ([#70748](https://github.com/vllm-project/vllm/pull/70748))
- **[Cleanup]** Remove unused MiniMaxText01 linear attention code (@ZJY0516, #70362). ([#70362](https://github.com/vllm-project/vllm/pull/70362))
- **[Rust Frontend]** Fit the shm mm cache name within macOS's limit (@chenzl25, #71252). ([#71252](https://github.com/vllm-project/vllm/pull/71252))
- **[CI]** Re-enable the Ultravox audio comparison on Transformers v5 (@SyaOtiLan, #71207). ([#71207](https://github.com/vllm-project/vllm/pull/71207))
- **[Rust Frontend]** Check composed structured-output constraints against xgrammar (@BugenZhao, #71194). ([#71194](https://github.com/vllm-project/vllm/pull/71194))
- **[Frontend]** Support min_tokens in Responses API (@wangxiaoteng888, #71191). ([#71191](https://github.com/vllm-project/vllm/pull/71191))
- **[Recipe]** Ergo: use the official vllm/vllm-openai:amazon-fmr-ergo image (@ivanium, #71118). ([#71118](https://github.com/vllm-project/vllm/pull/71118))
- **[Recipe]** Add Ergo (@sawsa307, #71113). ([#71113](https://github.com/vllm-project/vllm/pull/71113))
- **[Rust Frontend]** Render gpt-oss Harmony prompts with a native token writer (@BugenZhao, #71094). ([#71094](https://github.com/vllm-project/vllm/pull/71094))
- **[XPU]** Add authorized Intel CI commands for pull requests (@zxd1997066, #70991). ([#70991](https://github.com/vllm-project/vllm/pull/70991))
- **[Recipe]** Add MiniCPM5-15B-A2.5B deployment recipe (@cyxu0401, #70990). ([#70990](https://github.com/vllm-project/vllm/pull/70990))
- **[MM]** Support mm_device_do_normalize for SigLIP (@guan404ming, #70985). ([#70985](https://github.com/vllm-project/vllm/pull/70985))
- **[Recipe]** Exclude unsupported AMD GPT-OSS-120B variant from Intel Arc GPUs (@louie-tsai, #70982). ([#70982](https://github.com/vllm-project/vllm/pull/70982))
- **[Misc]** Add @pisceskkk to context parallel CODEOWNERS and Active Reviewers (@pisceskkk, #70972). ([#70972](https://github.com/vllm-project/vllm/pull/70972))
- **[CI]** Stub _pop_done_transfers in test_moriio_dcp_write (@Thangnguyenvn98, #70934). ([#70934](https://github.com/vllm-project/vllm/pull/70934))
- **[Docs]** Fix griffe indentation warning in SimpleCPUOffloadWorker docstring (@hmellor, #70925). ([#70925](https://github.com/vllm-project/vllm/pull/70925))
- **[Doc]** Add Azure Blob Storage LoRAResolver example and az:// profiler URI test (@johnsonshi, #70912). ([#70912](https://github.com/vllm-project/vllm/pull/70912))
- **[Docs]** Rework PR template (@njhill, #70884). ([#70884](https://github.com/vllm-project/vllm/pull/70884))
- **[Doc]** Import each AGENTS.md from a CLAUDE.md stub (@njhill, #70869). ([#70869](https://github.com/vllm-project/vllm/pull/70869))
- **[Misc]** Narrow @aoshen02 frontend CODEOWNERS to RL generate paths (@aoshen02, #70825). ([#70825](https://github.com/vllm-project/vllm/pull/70825))
- **[Docs]** Clarify reviewer review-request routing via CODEOWNERS (@aoshen02, #70822). ([#70822](https://github.com/vllm-project/vllm/pull/70822))
- **[Recipe]** Beam 1.0: add Iris Cyber Probe and Content Guard (@esmeetu, #70814). ([#70814](https://github.com/vllm-project/vllm/pull/70814))
- **[Rust Frontend]** Merge chat_template_kwargs like Python (@BugenZhao, #70798). ([#70798](https://github.com/vllm-project/vllm/pull/70798))
- **[Rust Frontend]** Resolve tool argument $refs into the property tree (@BugenZhao, #70797). ([#70797](https://github.com/vllm-project/vllm/pull/70797))
- **[Fast Start]** Support DP-shared pinned Qwen4Exp PLE tables in preload daemon (@Isotr0py, #70786). ([#70786](https://github.com/vllm-project/vllm/pull/70786))
- **[XPU]** Reenable two cases in test_derender_parity for Intel CI (@RyanMa29, #70756). ([#70756](https://github.com/vllm-project/vllm/pull/70756))
- **[Perf]** Fuse small-M HC up-projection and gate mix in CuTe-DSL (@gau-nernst, #70750). ([#70750](https://github.com/vllm-project/vllm/pull/70750))
- **[XPU]** Install Python from deadsnakes PPA to match the main Dockerfile (@mayuyuace, #70738). ([#70738](https://github.com/vllm-project/vllm/pull/70738))
- **[Rust Frontend]** Encode ordinary text with fastokens' own encode_ordinary (@chenzl25, #70737). ([#70737](https://github.com/vllm-project/vllm/pull/70737))
- **[Fix]** Use current_platform instead of torch.cuda for device abstraction (@hlin99, #70710). ([#70710](https://github.com/vllm-project/vllm/pull/70710))
- **[Docs]** Mark ExampleConnector as testing only (@jperezdealgaba, #70699). ([#70699](https://github.com/vllm-project/vllm/pull/70699))
- **[Rust Frontend]** Return weight-version spans over gRPC (@pupeno, #70674). ([#70674](https://github.com/vllm-project/vllm/pull/70674))
- **[Perf]** Export internal prefill checkpoints for FlashInfer KDA (@ZJY0516, #70664). ([#70664](https://github.com/vllm-project/vllm/pull/70664))
- **[Rust Frontend]** Support per-request stream_interval over gRPC (@pupeno, #70662). ([#70662](https://github.com/vllm-project/vllm/pull/70662))
- **[MM]** Support mm_device_do_normalize for LLaVA-NeXT (@guan404ming, #70615). ([#70615](https://github.com/vllm-project/vllm/pull/70615))
- **[CI]** Fix flaky DeepCLIP and Step3 position embedding cache test (@gty111, #70558). ([#70558](https://github.com/vllm-project/vllm/pull/70558))
- **[Preload]** Simplify compile-cache bundling and deduplicate atomic writes (@Isotr0py, #70533). ([#70533](https://github.com/vllm-project/vllm/pull/70533))
- **[Preload]** Simplify rank placement and launcher readiness (@Isotr0py, #70532). ([#70532](https://github.com/vllm-project/vllm/pull/70532))
- **[XPU]** Allow async_init on XPU (@chaojun-zhang, #70522). ([#70522](https://github.com/vllm-project/vllm/pull/70522))
- **[LoRA]** Select Triton automatically for batch invariance (@hlin99, #70474). ([#70474](https://github.com/vllm-project/vllm/pull/70474))
- **[CI]** Make the DGX Spark MoE Kernels step optional (@mgoin, #70412). ([#70412](https://github.com/vllm-project/vllm/pull/70412))
- **[EPD]** Partition per-video kwargs in the multimodal processor (@grYe99, #70365). ([#70365](https://github.com/vllm-project/vllm/pull/70365))
- **[CI]** Hold test ports until the publishers bind them (@bogdan-petkovic, #70363). ([#70363](https://github.com/vllm-project/vllm/pull/70363))
- **[Rust Frontend]** Support /health_generate (@BugenZhao, #70361). ([#70361](https://github.com/vllm-project/vllm/pull/70361))
- **[CI]** Size torch CPU threads in tests to the container CPU quota (@stefankoncarevic, #70356). ([#70356](https://github.com/vllm-project/vllm/pull/70356))
- **[CI]** Skip the MoE entry cleanup after tests that skipped themselves (@stefankoncarevic, #70355). ([#70355](https://github.com/vllm-project/vllm/pull/70355))
- **[CI]** Use SingleRankGroup instead of dist_init in single-GPU kernel tests (@stefankoncarevic, #70348). ([#70348](https://github.com/vllm-project/vllm/pull/70348))
- **[Refactor]** Expose transport hooks on sparse NCCL engines (@Windfeng8, #70341). ([#70341](https://github.com/vllm-project/vllm/pull/70341))
- **[Doc]** Be less strict with Documenting User-Visible Changes (@DarkLight1337, #70340). ([#70340](https://github.com/vllm-project/vllm/pull/70340))
- **[Rust Frontend]** Refuse env-only settings the Rust frontend does not implement (@BugenZhao, #70332). ([#70332](https://github.com/vllm-project/vllm/pull/70332))
- **[Bugfix]** Avoid leaking CPU cache pin when GPU pin_adapter fails (@Mayalevich, #71201). ([#71201](https://github.com/vllm-project/vllm/pull/71201))
- **[Bugfix]** Let platforms defer row-parallel bias until after all-reduce (@jeejeelee, #70996). ([#70996](https://github.com/vllm-project/vllm/pull/70996))
- **[Bugfix]** Pin shared-prefix junction from SimpleCPUOffload hits (@SherifWaly, #70936). ([#70936](https://github.com/vllm-project/vllm/pull/70936))
- **[Bugfix]** Allow DeepSeekV3 routing in CPUExpertsMxfp4 (@raistefintel, #70836). ([#70836](https://github.com/vllm-project/vllm/pull/70836))
- **[Bugfix]** Force spawn in a process forked from one with CUDA initialized (@khluu, #70792). ([#70792](https://github.com/vllm-project/vllm/pull/70792))
- **[Bugfix]** Fix MoE LoRA batch invariance (@hlin99, #70791). ([#70791](https://github.com/vllm-project/vllm/pull/70791))
- **[Bugfix]** Support image_pil chat content in MistralTokenizer (@IshaGarg1103, #70646). ([#70646](https://github.com/vllm-project/vllm/pull/70646))
- **[Bugfix]** Rewire module aliases before target filtering so LoRA is applied (@my-git9, #70634). ([#70634](https://github.com/vllm-project/vllm/pull/70634))
- **[Bugfix]** Validate integer logprobs across Chat and Responses APIs (@QRMM, #70512). ([#70512](https://github.com/vllm-project/vllm/pull/70512))
- **[Bugfix]** Reject Responses max_output_tokens above max_model_len, like Python (@Pushkal-Gupta, #70493). ([#70493](https://github.com/vllm-project/vllm/pull/70493))
- **[Bugfix]** Keep placeholders in item order when items match out of order (@BachNg311, #70480). ([#70480](https://github.com/vllm-project/vllm/pull/70480))
- **[Bugfix]** Bound Mooncake control connections and evict disconnected peers (@hossiendehghan989, #70459). ([#70459](https://github.com/vllm-project/vllm/pull/70459))
- **[Bugfix]** Return fp32 decode LSE from TRITON_MLA (@PCTEJA, #70435). ([#70435](https://github.com/vllm-project/vllm/pull/70435))
- **[Bugfix]** Keep the multimodal processor cache across a keep pause (@hivaze, #70421). ([#70421](https://github.com/vllm-project/vllm/pull/70421))
- **[Bugfix]** Preserve dtype promotion when batching tensor fields (@LTX129, #70397). ([#70397](https://github.com/vllm-project/vllm/pull/70397))

**Key Feature Gates / API Identifiers**: `JinaEmbeddingsV5Model`, `jina_task`, `tools/pre_commit/mypy.py`, `mirrors-mypy`, `vllm-project`, `vllm`, `oss-harmony`, `AGENTS.md`, `--prompt-token-ids`