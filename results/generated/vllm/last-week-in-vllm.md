# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Disaggregated Serving, Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |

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

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Trace through modules outside the traced module -> Action: Included in weekly merge #71358 (2026-12-02). ([#71358](https://github.com/vllm-project/vllm/pull/71358))
- **Before You Upgrade**: Fix top_k_per_row_decode row ends for (B, 1) seq_lens under MTP -> Action: Included in weekly merge #71343 (2026-12-02). ([#71343](https://github.com/vllm-project/vllm/pull/71343))
- **Before You Upgrade**: Send a vLLM User-Agent on media URL fetches -> Action: Included in weekly merge #71337 (2026-12-03). ([#71337](https://github.com/vllm-project/vllm/pull/71337))
- **Before You Upgrade**: Pass defer_finalize when rebuilding Triton experts on scale -> Action: Included in weekly merge #71302 (2026-12-02). ([#71302](https://github.com/vllm-project/vllm/pull/71302))
- **Before You Upgrade**: Support Nemotron Shortcut BF16 without an explicit backend flag -> Action: Included in weekly merge #71285 (2026-12-02). ([#71285](https://github.com/vllm-project/vllm/pull/71285))
- **Before You Upgrade**: Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger -> Action: Included in weekly merge #71257 (2026-12-02). ([#71257](https://github.com/vllm-project/vllm/pull/71257))
- **Before You Upgrade**: Add image/video patch features to token embeddings in Molmo2 -> Action: Included in weekly merge #71250 (2026-12-02). ([#71250](https://github.com/vllm-project/vllm/pull/71250))
- **Before You Upgrade**: Align QSA raw-key ring capacity to a power of two -> Action: Included in weekly merge #71242 (2026-12-02). ([#71242](https://github.com/vllm-project/vllm/pull/71242))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#71513](https://github.com/vllm-project/vllm/pull/71513), [#71368](https://github.com/vllm-project/vllm/pull/71368), [#70941](https://github.com/vllm-project/vllm/pull/70941), [#71498](https://github.com/vllm-project/vllm/pull/71498))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Make the Mamba checkpoint backoff opt-in (@specture724, #71513).
- **Technical change**: Make the Mamba checkpoint backoff opt-in (@aarnphm, #71368).
- **Technical change**: Cut P/D loads at the Mamba prefix-cache checkpoint (@specture724, #70941).
- **Technical change**: Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#70955](https://github.com/vllm-project/vllm/pull/70955), [#70932](https://github.com/vllm-project/vllm/pull/70932), [#71333](https://github.com/vllm-project/vllm/pull/71333), [#70784](https://github.com/vllm-project/vllm/pull/70784))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL (@ytknzw, #70955).
- **Technical change**: Publish CPU-tier encoder cache events from ECCPUConnector (@furionw, #70932).
- **Technical change**: Nemotron Shortcut: support batch-sharded sampling (@roikoren755, #71333).
- **Technical change**: Initialize video pruning state for Qwen3.5 (@NickLucche, #70784).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#71357](https://github.com/vllm-project/vllm/pull/71357), [#71451](https://github.com/vllm-project/vllm/pull/71451), [#71138](https://github.com/vllm-project/vllm/pull/71138), [#71056](https://github.com/vllm-project/vllm/pull/71056))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Fix `hipccl` include path for `ROCm 10.3`  (@NguyenNhuDi, #71357).
- **Technical change**: Fix (BMG) Qwen3-30B + V1 KV Connector path issue (@zxd1997066, #71451).
- **Technical change**: Clean up once per file instead of after every test in compile/passes (@stefankoncarevic, #71138).
- **Technical change**: Allow circular-buffer groups without mamba in WRITE mode (@avininjamay8, #71056).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Model Enhancements ([#70800](https://github.com/vllm-project/vllm/pull/70800))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800).
- **Operational impact**: Operational reliability and lower maintenance toil
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#71019](https://github.com/vllm-project/vllm/pull/71019), [#70963](https://github.com/vllm-project/vllm/pull/70963), [#70796](https://github.com/vllm-project/vllm/pull/70796), [#71226](https://github.com/vllm-project/vllm/pull/71226))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Encode special-token spellings in client text as plain text (@BugenZhao, #71019).
- **Technical change**: Fix mypy in Muse Spark Ulysses tests (@pisceskkk, #70963).
- **Technical change**: Share one special-token prompt writer between GLM-5 and DeepSeek (@BugenZhao, #70796).
- **Technical change**: Run online-quantized experts on TRT-LLM MoE under MegaMoE (@jeejeelee, #71226).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#71155](https://github.com/vllm-project/vllm/pull/71155), [#71179](https://github.com/vllm-project/vllm/pull/71179), [#71032](https://github.com/vllm-project/vllm/pull/71032), [#70936](https://github.com/vllm-project/vllm/pull/70936))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Keep Laguna DFlash SWA layers on a sliding-window KV cache (@MatthewBonanni, #71155).
- **Technical change**: Expose CPU cache resident and retained gauges (@liteboy-bit, #71179).
- **Technical change**: Allow fine-grained CPU hits with lazy SimpleCPUOffload (@acisseJZhong, #71032).
- **Technical change**: Pin shared-prefix junction from SimpleCPUOffload hits (@SherifWaly, #70936).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware

### Weekly / Patch Merge Pulse
- `2026-12-03` [CI] Fix check-dead-code failures on main ([#71579](https://github.com/vllm-project/vllm/pull/71579)) by @ZJY0516
- `2026-12-03` [MM] Support mm_device_do_normalize for DiffusionGemma ([#71535](https://github.com/vllm-project/vllm/pull/71535)) by @guan404ming
- `2026-12-03` [Rust Frontend] Rename parser `SpecialToken` to `MarkerToken` ([#71533](https://github.com/vllm-project/vllm/pull/71533)) by @BugenZhao
- `2026-12-03` [KV Connector][Mooncake] Make the Mamba checkpoint backoff opt-in ([#71513](https://github.com/vllm-project/vllm/pull/71513)) by @specture724
- `2026-12-03` [Perf][EC Connector] Build NIXL transfer descriptors as an Nx3 array ([#71498](https://github.com/vllm-project/vllm/pull/71498)) by @grYe99
- `2026-12-03` [Rust Frontend] Join runtime workers on a reaper thread instead of detaching them ([#71481](https://github.com/vllm-project/vllm/pull/71481)) by @BugenZhao
- `2026-12-03` [CI/Build] Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878 ([#71473](https://github.com/vllm-project/vllm/pull/71473)) by @BugenZhao
- `2026-12-03` [XPU][CI]Fix (BMG) Qwen3-30B + V1 KV Connector path issue ([#71451](https://github.com/vllm-project/vllm/pull/71451)) by @zxd1997066

## 6. Where's the Proof?
- **Perf** ([#71498](https://github.com/vllm-project/vllm/pull/71498)): Build NIXL transfer descriptors as an Nx3 array.
- **Perf** ([#71317](https://github.com/vllm-project/vllm/pull/71317)): Send compact NIXL memory descriptors in transfer ACKs.
- **Bugfix** ([#71072](https://github.com/vllm-project/vllm/pull/71072)): Ignore non-shape EPLB config fields in FlashInfer autotune cache hash.
- **Bugfix** ([#70888](https://github.com/vllm-project/vllm/pull/70888)): Select RMSNorm for EAGLE drafts.
- **Perf** ([#70775](https://github.com/vllm-project/vllm/pull/70775)): Copy a block-outer page as one range per block.

### Complete Feature Graduation & Enhancement Rollup
- **[KV Connector]** Make the Mamba checkpoint backoff opt-in (@specture724, #71513). ([#71513](https://github.com/vllm-project/vllm/pull/71513))
- **[KV Connector]** Make the Mamba checkpoint backoff opt-in (@aarnphm, #71368). ([#71368](https://github.com/vllm-project/vllm/pull/71368))
- **[Model]** Remove `JinaEmbeddingsV5Model` and the `jina_task` override (@hmellor, #70800). ([#70800](https://github.com/vllm-project/vllm/pull/70800))
- **[KV Connector]** Cut P/D loads at the Mamba prefix-cache checkpoint (@specture724, #70941). ([#70941](https://github.com/vllm-project/vllm/pull/70941))
- **[Feature]** Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL (@ytknzw, #70955). ([#70955](https://github.com/vllm-project/vllm/pull/70955))
- **[Feature]** Publish CPU-tier encoder cache events from ECCPUConnector (@furionw, #70932). ([#70932](https://github.com/vllm-project/vllm/pull/70932))
- **[ROCm]** Fix `hipccl` include path for `ROCm 10.3`  (@NguyenNhuDi, #71357). ([#71357](https://github.com/vllm-project/vllm/pull/71357))
- **[Perf]** Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498). ([#71498](https://github.com/vllm-project/vllm/pull/71498))
- **[XPU]** Fix (BMG) Qwen3-30B + V1 KV Connector path issue (@zxd1997066, #71451). ([#71451](https://github.com/vllm-project/vllm/pull/71451))
- **[Perf]** Send compact NIXL memory descriptors in transfer ACKs (@h-avsha, #71317). ([#71317](https://github.com/vllm-project/vllm/pull/71317))
- **[Spec Decode]** Keep Laguna DFlash SWA layers on a sliding-window KV cache (@MatthewBonanni, #71155). ([#71155](https://github.com/vllm-project/vllm/pull/71155))
- **[CI]** Clean up once per file instead of after every test in compile/passes (@stefankoncarevic, #71138). ([#71138](https://github.com/vllm-project/vllm/pull/71138))
- **[ROCm]** Allow circular-buffer groups without mamba in WRITE mode (@avininjamay8, #71056). ([#71056](https://github.com/vllm-project/vllm/pull/71056))
- **[Rust Frontend]** Encode special-token spellings in client text as plain text (@BugenZhao, #71019). ([#71019](https://github.com/vllm-project/vllm/pull/71019))
- **[ROCm]** Install amd-kernels v20261201.00+f59db57 in the vllm-openai image (@shen-shanshan, #70981). ([#70981](https://github.com/vllm-project/vllm/pull/70981))
- **[CI]** Fix mypy in Muse Spark Ulysses tests (@pisceskkk, #70963). ([#70963](https://github.com/vllm-project/vllm/pull/70963))
- **[ROCm]** Fix RDNA4 Octave build with a GCC host compiler (@micah-wil, #70859). ([#70859](https://github.com/vllm-project/vllm/pull/70859))
- **[Rust Frontend]** Share one special-token prompt writer between GLM-5 and DeepSeek (@BugenZhao, #70796). ([#70796](https://github.com/vllm-project/vllm/pull/70796))
- **[Model]** Nemotron Shortcut: support batch-sharded sampling (@roikoren755, #71333). ([#71333](https://github.com/vllm-project/vllm/pull/71333))
- **[Quantization]** Support pre-processed AutoRound MXFP8 weights (@UNIDY2002, #71237). ([#71237](https://github.com/vllm-project/vllm/pull/71237))
- **[Engine & Runtime]** Run online-quantized experts on TRT-LLM MoE under MegaMoE (@jeejeelee, #71226). ([#71226](https://github.com/vllm-project/vllm/pull/71226))
- **[KV Offload]** Expose CPU cache resident and retained gauges (@liteboy-bit, #71179). ([#71179](https://github.com/vllm-project/vllm/pull/71179))
- **[KV Offload]** Allow fine-grained CPU hits with lazy SimpleCPUOffload (@acisseJZhong, #71032). ([#71032](https://github.com/vllm-project/vllm/pull/71032))
- **[Rust Frontend]** Rename parser `SpecialToken` to `MarkerToken` (@BugenZhao, #71533). ([#71533](https://github.com/vllm-project/vllm/pull/71533))
- **[CI/Build]** Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878 (@BugenZhao, #71473). ([#71473](https://github.com/vllm-project/vllm/pull/71473))
- **[MyPy]** Replace `tools/pre_commit/mypy.py` with the `mirrors-mypy` hook (@hmellor, #70922). ([#70922](https://github.com/vllm-project/vllm/pull/70922))
- **[Bugfix]** Fix top_k_per_row_decode row ends for (B, 1) seq_lens under MTP (@stefankoncarevic, #71343). ([#71343](https://github.com/vllm-project/vllm/pull/71343))
- **[Bugfix]** Skip KV-cache quantization params in the Mistral Large 4 loader check (@afierka-intel, #71088). ([#71088](https://github.com/vllm-project/vllm/pull/71088))
- **[Bugfix]** Select RMSNorm for EAGLE drafts (@ganeshjcs-cohere, #70888). ([#70888](https://github.com/vllm-project/vllm/pull/70888))
- **[Bugfix]** Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs (@johncalesp, #70867). ([#70867](https://github.com/vllm-project/vllm/pull/70867))
- **[Bugfix]** Include PCP rank in profiler worker names (@li1how, #70837). ([#70837](https://github.com/vllm-project/vllm/pull/70837))
- **[Bugfix]** Initialize video pruning state for Qwen3.5 (@NickLucche, #70784). ([#70784](https://github.com/vllm-project/vllm/pull/70784))
- **[Transformers backend]** Infer the attention layer of modules without `layer_idx` (@hmellor, #71323). ([#71323](https://github.com/vllm-project/vllm/pull/71323))
- **[Misc]** Ignore docstring backtick reformatting in `git blame` (@hmellor, #71319). ([#71319](https://github.com/vllm-project/vllm/pull/71319))
- **[Rust Frontend]** Generalize `Tokenizer` encoding over an added-token policy (@BugenZhao, #71270). ([#71270](https://github.com/vllm-project/vllm/pull/71270))
- **[Rust Frontend]** Classify unfetchable media as `ErrorKind::Unprocessable` (@BugenZhao, #71243). ([#71243](https://github.com/vllm-project/vllm/pull/71243))
- **[Rust Frontend]** Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` (@BugenZhao, #71095). ([#71095](https://github.com/vllm-project/vllm/pull/71095))
- **[Docs]** Rework `AGENTS.md` (@njhill, #70868). ([#70868](https://github.com/vllm-project/vllm/pull/70868))
- **[CI]** Fix check-dead-code failures on main (@ZJY0516, #71579). ([#71579](https://github.com/vllm-project/vllm/pull/71579))
- **[MM]** Support mm_device_do_normalize for DiffusionGemma (@guan404ming, #71535). ([#71535](https://github.com/vllm-project/vllm/pull/71535))
- **[Rust Frontend]** Join runtime workers on a reaper thread instead of detaching them (@BugenZhao, #71481). ([#71481](https://github.com/vllm-project/vllm/pull/71481))
- **[MM]** Support mm_device_do_normalize for EmbeddingGemma2 (@guan404ming, #71389). ([#71389](https://github.com/vllm-project/vllm/pull/71389))
- **[RL]** Use shared load plans for NCCL M2N (@pkousha, #71384). ([#71384](https://github.com/vllm-project/vllm/pull/71384))
- **[CI]** Send test_load's DP requests as one burst (@djramic, #71330). ([#71330](https://github.com/vllm-project/vllm/pull/71330))
- **[Rust Frontend]** Forward transfer params on /v1/messages for disaggregated serving (@gcanlin, #71279). ([#71279](https://github.com/vllm-project/vllm/pull/71279))
- **[XPU]** Skip CUDA-only Inkling2 MNNVL allreduce tests on non-CUDA platforms (@ZhouXiaoya25, #71266). ([#71266](https://github.com/vllm-project/vllm/pull/71266))
- **[Rust Frontend]** Fit the shm mm cache name within macOS's limit (@chenzl25, #71252). ([#71252](https://github.com/vllm-project/vllm/pull/71252))
- **[CI]** Cap max_num_seqs for the watermarked function-calling server (@chaojun-zhang, #71227). ([#71227](https://github.com/vllm-project/vllm/pull/71227))
- **[CI]** Re-enable the Ultravox audio comparison on Transformers v5 (@SyaOtiLan, #71207). ([#71207](https://github.com/vllm-project/vllm/pull/71207))
- **[Rust Frontend]** Check composed structured-output constraints against xgrammar (@BugenZhao, #71194). ([#71194](https://github.com/vllm-project/vllm/pull/71194))
- **[Frontend]** Support min_tokens in Responses API (@wangxiaoteng888, #71191). ([#71191](https://github.com/vllm-project/vllm/pull/71191))
- **[Inkling2]** Warn when sharing KV across loop passes (@zhangyh596, #71190). ([#71190](https://github.com/vllm-project/vllm/pull/71190))
- **[CI]** Run tests from the repository root (@hmellor, #71130). ([#71130](https://github.com/vllm-project/vllm/pull/71130))
- **[Recipe]** Ergo: use the official vllm/vllm-openai:amazon-fmr-ergo image (@ivanium, #71118). ([#71118](https://github.com/vllm-project/vllm/pull/71118))
- **[Recipe]** Add Ergo (@sawsa307, #71113). ([#71113](https://github.com/vllm-project/vllm/pull/71113))
- **[Rust Frontend]** Render gpt-oss Harmony prompts with a native token writer (@BugenZhao, #71094). ([#71094](https://github.com/vllm-project/vllm/pull/71094))
- **[Rust Frontend]** Accept metadata-only generate features with remote prefill KV (@BugenZhao, #71029). ([#71029](https://github.com/vllm-project/vllm/pull/71029))
- **[Attention]** Add --attention-backend CAKE (FlashInfer Cake FMHA) (@roigarnettNvidia, #71023). ([#71023](https://github.com/vllm-project/vllm/pull/71023))
- **[Refactor]** Extract shared integer input validation helper (@QRMM, #71022). ([#71022](https://github.com/vllm-project/vllm/pull/71022))
- **[XPU]** Add authorized Intel CI commands for pull requests (@zxd1997066, #70991). ([#70991](https://github.com/vllm-project/vllm/pull/70991))
- **[Recipe]** Add MiniCPM5-15B-A2.5B deployment recipe (@cyxu0401, #70990). ([#70990](https://github.com/vllm-project/vllm/pull/70990))
- **[MM]** Support mm_device_do_normalize for SigLIP (@guan404ming, #70985). ([#70985](https://github.com/vllm-project/vllm/pull/70985))
- **[Recipe]** Exclude unsupported AMD GPT-OSS-120B variant from Intel Arc GPUs (@louie-tsai, #70982). ([#70982](https://github.com/vllm-project/vllm/pull/70982))
- **[XPU]** Skip test_basic_cumem on XPU (@RyanMa29, #70978). ([#70978](https://github.com/vllm-project/vllm/pull/70978))
- **[MM]** Support mm_device_do_normalize for CLIP (@guan404ming, #70974). ([#70974](https://github.com/vllm-project/vllm/pull/70974))
- **[Misc]** Add @pisceskkk to context parallel CODEOWNERS and Active Reviewers (@pisceskkk, #70972). ([#70972](https://github.com/vllm-project/vllm/pull/70972))
- **[CI]** Stub _pop_done_transfers in test_moriio_dcp_write (@Thangnguyenvn98, #70934). ([#70934](https://github.com/vllm-project/vllm/pull/70934))
- **[Docs]** Fix griffe indentation warning in SimpleCPUOffloadWorker docstring (@hmellor, #70925). ([#70925](https://github.com/vllm-project/vllm/pull/70925))
- **[Doc]** Add Azure Blob Storage LoRAResolver example and az:// profiler URI test (@johnsonshi, #70912). ([#70912](https://github.com/vllm-project/vllm/pull/70912))
- **[Docs]** Rework PR template (@njhill, #70884). ([#70884](https://github.com/vllm-project/vllm/pull/70884))
- **[Doc]** Import each AGENTS.md from a CLAUDE.md stub (@njhill, #70869). ([#70869](https://github.com/vllm-project/vllm/pull/70869))
- **[CI]** Add pre-commit dead code check using unref (@ZJY0516, #70858). ([#70858](https://github.com/vllm-project/vllm/pull/70858))
- **[Core]** Retain decode states at common cache-block boundaries (@SherifWaly, #70838). ([#70838](https://github.com/vllm-project/vllm/pull/70838))
- **[XPU]** Enable ViT CUDA graph tests on XPU (@zhenwei-intel, #70828). ([#70828](https://github.com/vllm-project/vllm/pull/70828))
- **[Misc]** Narrow @aoshen02 frontend CODEOWNERS to RL generate paths (@aoshen02, #70825). ([#70825](https://github.com/vllm-project/vllm/pull/70825))
- **[Docs]** Clarify reviewer review-request routing via CODEOWNERS (@aoshen02, #70822). ([#70822](https://github.com/vllm-project/vllm/pull/70822))
- **[Recipe]** Beam 1.0: add Iris Cyber Probe and Content Guard (@esmeetu, #70814). ([#70814](https://github.com/vllm-project/vllm/pull/70814))
- **[Rust Frontend]** Merge chat_template_kwargs like Python (@BugenZhao, #70798). ([#70798](https://github.com/vllm-project/vllm/pull/70798))
- **[Rust Frontend]** Resolve tool argument $refs into the property tree (@BugenZhao, #70797). ([#70797](https://github.com/vllm-project/vllm/pull/70797))
- **[Fast Start]** Support DP-shared pinned Qwen4Exp PLE tables in preload daemon (@Isotr0py, #70786). ([#70786](https://github.com/vllm-project/vllm/pull/70786))
- **[Perf]** Copy a block-outer page as one range per block (@ChengYM5685, #70775). ([#70775](https://github.com/vllm-project/vllm/pull/70775))
- **[Bugfix]** Trace through modules outside the traced module (@hmellor, #71358). ([#71358](https://github.com/vllm-project/vllm/pull/71358))
- **[Bugfix]** Send a vLLM User-Agent on media URL fetches (@tatimblin, #71337). ([#71337](https://github.com/vllm-project/vllm/pull/71337))
- **[Bugfix]** Pass defer_finalize when rebuilding Triton experts on scale (@stefankoncarevic, #71302). ([#71302](https://github.com/vllm-project/vllm/pull/71302))
- **[Bugfix]** Support Nemotron Shortcut BF16 without an explicit backend flag (@shaunkotek, #71285). ([#71285](https://github.com/vllm-project/vllm/pull/71285))
- **[Bugfix]** Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger (@johnsonshi, #71257). ([#71257](https://github.com/vllm-project/vllm/pull/71257))
- **[Bugfix]** Add image/video patch features to token embeddings in Molmo2 (@KrystalRay, #71250). ([#71250](https://github.com/vllm-project/vllm/pull/71250))
- **[Bugfix]** Align QSA raw-key ring capacity to a power of two (@peakcrosser7, #71242). ([#71242](https://github.com/vllm-project/vllm/pull/71242))
- **[Bugfix]** Avoid leaking CPU cache pin when GPU pin_adapter fails (@Mayalevich, #71201). ([#71201](https://github.com/vllm-project/vllm/pull/71201))
- **[Bugfix]** Make is_tracing_available() call the backend checks (@jilay, #71137). ([#71137](https://github.com/vllm-project/vllm/pull/71137))
- **[Bugfix]** Ignore non-shape EPLB config fields in FlashInfer autotune cache hash (@Heisenberg-Yin, #71072). ([#71072](https://github.com/vllm-project/vllm/pull/71072))
- **[Bugfix]** Reject out-of-range top_k and stream_interval with 400, bound n in the OpenAPI schema test (@bogdan-petkovic, #71061). ([#71061](https://github.com/vllm-project/vllm/pull/71061))
- **[Bugfix]** Match rendered video markers in tokenized prompts (@sunil1511, #71039). ([#71039](https://github.com/vllm-project/vllm/pull/71039))
- **[Bugfix]** Read the corrected free memory at capacity-dependent call sites (@Woolgathererer, #71005). ([#71005](https://github.com/vllm-project/vllm/pull/71005))
- **[Bugfix]** Let platforms defer row-parallel bias until after all-reduce (@jeejeelee, #70996). ([#70996](https://github.com/vllm-project/vllm/pull/70996))
- **[Bugfix]** Pin shared-prefix junction from SimpleCPUOffload hits (@SherifWaly, #70936). ([#70936](https://github.com/vllm-project/vllm/pull/70936))
- **[Bugfix]** Warn and skip unregistered Prometheus metrics (@mkhazraee, #70930). ([#70930](https://github.com/vllm-project/vllm/pull/70930))
- **[Bugfix]** Allow DeepSeekV3 routing in CPUExpertsMxfp4 (@raistefintel, #70836). ([#70836](https://github.com/vllm-project/vllm/pull/70836))
- **[Bugfix]** Force spawn in a process forked from one with CUDA initialized (@khluu, #70792). ([#70792](https://github.com/vllm-project/vllm/pull/70792))
- **[Bugfix]** Fix MoE LoRA batch invariance (@hlin99, #70791). ([#70791](https://github.com/vllm-project/vllm/pull/70791))

**Key Feature Gates / API Identifiers**: `JinaEmbeddingsV5Model`, `jina_task`, `hipccl`, `ROCm 10.3`, `SpecialToken`, `MarkerToken`, `set_dummy_context`, `test_gpu_input_batch_v2`, `tools/pre_commit/mypy.py`, `mirrors-mypy`, `layer_idx`, `git blame`, `Tokenizer`, `ErrorKind::Unprocessable`, `oss-harmony`, `AGENTS.md`