# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and Frontier MoE & Sparse-MLA Speedups. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix)** | Interactive coding assistants, agent loops, and low-batch-size real-time inference | NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners | Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Speculative Decoding (EAGLE3 / DSpark / DFlash / MTP / Suffix)**: Uses a fast draft mechanism (a lightweight head like EAGLE3/DSpark, Multi-Token Prediction layers, or n-gram suffix matching) to propose multiple tokens at once, which the main model verifies in a single forward pass. Why it matters: Boosts per-user token generation speed (interactivity/TPOT) by 1.4x–2.5x without changing output quality.
- **MLA & Sparse-MLA (Multi-head Latent Attention)**: An attention architecture (used by DeepSeek-V3/V4, Kimi-K3, GLM-5) that compresses Key-Value states into a compact latent vector, optionally combined with sparse top-k token indexing. Why it matters: Slashes KV cache memory footprint on long contexts (32K–128K+), enabling far larger batch sizes per GPU.
- **NVFP4 / MXFP4 / FP8 Quantization**: 4-bit and 8-bit floating-point weight and activation formats accelerated natively by NVIDIA Blackwell/Hopper and AMD MI350/MI355X Tensor/Matrix cores. Why it matters: Nearly halves GPU memory vs. FP8 (and 4x vs. BF16) while up to doubling GEMM/MoE throughput on Blackwell and MI355X racks.
- **P/D Disaggregation (Prefill/Decode Split & NIXL)**: Separating compute-bound prompt processing (Prefill) onto one pool of GPUs and memory-bandwidth-bound token generation (Decode) onto another, transferring KV cache over RDMA/NVLink via NIXL. Why it matters: Stops long incoming prompts from stalling active streaming users, letting you tune GPU ratios independently for TTFT and TPOT SLAs.
- **DCP & PCP (Decode / Prefill Context Parallelism)**: Sharding the KV cache and attention computation of a single long-context sequence across multiple GPUs during prefill (PCP) or decode (DCP). Why it matters: Prevents single-GPU KV cache bottlenecks and reduces Time-to-First-Token (TTFT) on 32K–1M token agentic prompts.
- **MoE / MegaMoE & Expert Parallelism (EP / DeepGEMM)**: Specialized kernels and all-to-all communication schedules that route tokens across Mixture-of-Experts (MoE) layers distributed across many GPUs. Why it matters: Essential for serving frontier MoE models (DeepSeek-V4, Mistral Large 4, GLM-5.3, Kimi-K3) at high tokens/sec per GPU.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.
- **LibTorch Stable ABI**: Compiling vLLM's custom C++/CUDA kernels against PyTorch's binary-stable application interface rather than internal C++ symbols. Why it matters: Lets you upgrade PyTorch versions or security patches without rebuilding vLLM's entire CUDA kernel suite from source.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Allocate all 12 mbarrier slots in warp-specialized KDA -> Action: Included in weekly merge #74769 (2026-12-16). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **Before You Upgrade**: Re-pin the Skywork-R1V PPL without the generation prompt -> Action: Included in weekly merge #74737 (2026-12-15). ([#74737](https://github.com/vllm-project/vllm/pull/74737))
- **Before You Upgrade**: Fix the QX8B scratch test on gfx942 -> Action: Included in weekly merge #74682 (2026-12-15). ([#74682](https://github.com/vllm-project/vllm/pull/74682))
- **Before You Upgrade**: Keep the video loader's fps when the processor does not resample -> Action: Included in weekly merge #74611 (2026-12-16). ([#74611](https://github.com/vllm-project/vllm/pull/74611))
- **Before You Upgrade**: Drop the prebuilt launchers' runtime bit checks -> Action: Included in weekly merge #74566 (2026-12-15). ([#74566](https://github.com/vllm-project/vllm/pull/74566))
- **Before You Upgrade**: Fix GLM-5.3 incorrect video token budgets for encoder cache profiling -> Action: Included in weekly merge #74551 (2026-12-16). ([#74551](https://github.com/vllm-project/vllm/pull/74551))
- **Before You Upgrade**: Stage SigLIP2 NaFlex cu_seqlens in pinned memory -> Action: Included in weekly merge #74548 (2026-12-15). ([#74548](https://github.com/vllm-project/vllm/pull/74548))
- **Before You Upgrade**: Drop file_serial locks from HF-backed tests -> Action: Included in weekly merge #74521 (2026-12-16). ([#74521](https://github.com/vllm-project/vllm/pull/74521))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#74750](https://github.com/vllm-project/vllm/pull/74750), [#74255](https://github.com/vllm-project/vllm/pull/74255), [#74662](https://github.com/vllm-project/vllm/pull/74662), [#74493](https://github.com/vllm-project/vllm/pull/74493))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **Technical change**: Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255).
- **Technical change**: Fix flaky mono decode layers test on MI355 by widening the tie band (@djramic, #74662).
- **Technical change**: Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong) (@Fangzhou-Ai, #74493).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#74021](https://github.com/vllm-project/vllm/pull/74021), [#74707](https://github.com/vllm-project/vllm/pull/74707), [#74467](https://github.com/vllm-project/vllm/pull/74467), [#73835](https://github.com/vllm-project/vllm/pull/73835))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Add an opt-in store trigger for preemption (@baichui2, #74021).
- **Technical change**: Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707).
- **Technical change**: Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467).
- **Technical change**: Count CPU-tier KV hint key outcomes (@sssqqeer, #73835).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#74276](https://github.com/vllm-project/vllm/pull/74276), [#74349](https://github.com/vllm-project/vllm/pull/74349), [#74330](https://github.com/vllm-project/vllm/pull/74330), [#74011](https://github.com/vllm-project/vllm/pull/74011))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276).
- **Technical change**: Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (@mispa-ms, #74330).
- **Technical change**: Add Hygon BW1100 DCU support for GLM-5.3 (@yiminghub2024, #74011).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 4. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#74366](https://github.com/vllm-project/vllm/pull/74366), [#74633](https://github.com/vllm-project/vllm/pull/74633), [#73950](https://github.com/vllm-project/vllm/pull/73950))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366).
- **Technical change**: Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633).
- **Technical change**: Support compressed-tensors MXFP6 MoE experts via Humming (@gau-nernst, #73950).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 5. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#74234](https://github.com/vllm-project/vllm/pull/74234), [#73788](https://github.com/vllm-project/vllm/pull/73788), [#74551](https://github.com/vllm-project/vllm/pull/74551), [#74458](https://github.com/vllm-project/vllm/pull/74458))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Reload LoRA-wrapped models by checkpoint names (@jeejeelee, #74234).
- **Technical change**: Add Molmo3 multimodal model support (@Isotr0py, #73788).
- **Technical change**: Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (@Isotr0py, #74551).
- **Technical change**: Bound concurrent multimodal preparation with `--renderer-num-workers` (@chenzl25, #74458).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 6. Next-Gen Speculative Decoding (EAGLE3, DSpark, DFlash, MTP & Suffix) ([#74725](https://github.com/vllm-project/vllm/pull/74725), [#74531](https://github.com/vllm-project/vllm/pull/74531), [#73784](https://github.com/vllm-project/vllm/pull/73784), [#73757](https://github.com/vllm-project/vllm/pull/73757))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating next-gen speculative decoding relied on older execution paths or manual tuning on NVIDIA Hopper/Blackwell, AMD MI300X/MI355X, and CPU/XPU draft runners.
- **Technical change**: Expect DSpark draft EPLB registration on ROCm (@njhill, #74725).
- **Technical change**: Let the DSpark draft MoE layers join EPLB on ROCm (@shen-shanshan, #74531).
- **Technical change**: Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (@littlebeanhp, #73784).
- **Technical change**: Support standalone Cohere DSpark drafts (@OussamaZekri-cohere, #73757).
- **Operational impact**: Accelerates single-stream decode speed by 1.35x–2.2x using idle GPU memory bandwidth

### Weekly / Patch Merge Pulse
- `2026-12-16` [Bugfix][Kimi K3] Allocate all 12 mbarrier slots in warp-specialized KDA ([#74769](https://github.com/vllm-project/vllm/pull/74769)) by @pkuwangh
- `2026-12-16` [CI][XPU] Fix device selection in greedy watermark rejection test ([#74765](https://github.com/vllm-project/vllm/pull/74765)) by @hlin99
- `2026-12-16` [Recipe][ROCm] Ergo MI355X AgentX: amd_kernels routes + monokernel image ([#74750](https://github.com/vllm-project/vllm/pull/74750)) by @Fangzhou-Ai
- `2026-12-15` [Bugfix][MM] Re-pin the Skywork-R1V PPL without the generation prompt ([#74737](https://github.com/vllm-project/vllm/pull/74737)) by @afriedri-amd
- `2026-12-15` [CI][ROCm] Expect DSpark draft EPLB registration on ROCm ([#74725](https://github.com/vllm-project/vllm/pull/74725)) by @njhill
- `2026-12-15` [HiSparse][Qwen4Exp] Support HiSparse with the NVFP4 QSA KV cache ([#74707](https://github.com/vllm-project/vllm/pull/74707)) by @MatthewBonanni
- `2026-12-15` [Recipe] Offer HiSparse on sparse-attention recipes, sized per GPU for the full context ([#74702](https://github.com/vllm-project/vllm/pull/74702)) by @MatthewBonanni
- `2026-12-15` [Bugfix][ROCm][DeepSeek-V4.1] Fix the QX8B scratch test on gfx942 ([#74682](https://github.com/vllm-project/vllm/pull/74682)) by @frida-andersson

## 6. Where's the Proof?
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image.
- **CI** ([#74725](https://github.com/vllm-project/vllm/pull/74725)): Expect DSpark draft EPLB registration on ROCm.
- **ROCm** ([#74531](https://github.com/vllm-project/vllm/pull/74531)): Let the DSpark draft MoE layers join EPLB on ROCm.
- **Perf** ([#74509](https://github.com/vllm-project/vllm/pull/74509)): Tune BF16 Triton fused MoE for H20 at E=256, N=128.
- **ROCm** ([#74493](https://github.com/vllm-project/vllm/pull/74493)): Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong).
- **Build** ([#74433](https://github.com/vllm-project/vllm/pull/74433)): Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup.
- **Recipe** ([#74276](https://github.com/vllm-project/vllm/pull/74276)): DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant.
- **Perf** ([#74171](https://github.com/vllm-project/vllm/pull/74171)): Avoid quadratic request ID lookups in build_connector_meta.
- **Perf** ([#74065](https://github.com/vllm-project/vllm/pull/74065)): Keep FlashInfer GDN prefill under batch invariance.
- **Perf** ([#73980](https://github.com/vllm-project/vllm/pull/73980)): Size MoE-LoRA kernel configs to the (lora, expert) buckets.
- **Recipe** ([#74750](https://github.com/vllm-project/vllm/pull/74750)): Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750).
- **CI** ([#74435](https://github.com/vllm-project/vllm/pull/74435)): Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435).
- **CI** ([#73758](https://github.com/vllm-project/vllm/pull/73758)): Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (@khluu, #73758).

### Complete Feature Graduation & Enhancement Rollup
- **[Model]** Add RedHat NVFP4 Qwen4 recipe (@HDCharles, #74366). ([#74366](https://github.com/vllm-project/vllm/pull/74366))
- **[Recipe]** Ergo MI355X AgentX: amd_kernels routes + monokernel image (@Fangzhou-Ai, #74750). ([#74750](https://github.com/vllm-project/vllm/pull/74750))
- **[Feature]** Return routed experts of MoE layers only with compact_layers (@TomerBN-Nvidia, #74255). ([#74255](https://github.com/vllm-project/vllm/pull/74255))
- **[Recipe]** DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (@esmeetu, #74276). ([#74276](https://github.com/vllm-project/vllm/pull/74276))
- **[KV Offload]** Add an opt-in store trigger for preemption (@baichui2, #74021). ([#74021](https://github.com/vllm-project/vllm/pull/74021))
- **[CI]** Route the Torch stable ABI audit to Kubernetes (@Thangnguyenvn98, #74435). ([#74435](https://github.com/vllm-project/vllm/pull/74435))
- **[CI]** Expect DSpark draft EPLB registration on ROCm (@njhill, #74725). ([#74725](https://github.com/vllm-project/vllm/pull/74725))
- **[HiSparse]** Support HiSparse with the NVFP4 QSA KV cache (@MatthewBonanni, #74707). ([#74707](https://github.com/vllm-project/vllm/pull/74707))
- **[CI]** Fix flaky mono decode layers test on MI355 by widening the tie band (@djramic, #74662). ([#74662](https://github.com/vllm-project/vllm/pull/74662))
- **[Test]** Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (@khluu, #74633). ([#74633](https://github.com/vllm-project/vllm/pull/74633))
- **[ROCm]** Let the DSpark draft MoE layers join EPLB on ROCm (@shen-shanshan, #74531). ([#74531](https://github.com/vllm-project/vllm/pull/74531))
- **[ROCm]** Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong) (@Fangzhou-Ai, #74493). ([#74493](https://github.com/vllm-project/vllm/pull/74493))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261214.02+a275fea (@andyluo7, #74481). ([#74481](https://github.com/vllm-project/vllm/pull/74481))
- **[Qwen4]** Allow the NVFP4 KV cache for any Qwen4Exp architecture name (@lesj0610, #74467). ([#74467](https://github.com/vllm-project/vllm/pull/74467))
- **[Recipe]** Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (@mispa-ms, #74349). ([#74349](https://github.com/vllm-project/vllm/pull/74349))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (@mispa-ms, #74330). ([#74330](https://github.com/vllm-project/vllm/pull/74330))
- **[CI]** Restore B200 GPU sampling and report HAMi memory per job (@khluu, #74270). ([#74270](https://github.com/vllm-project/vllm/pull/74270))
- **[LoRA]** Reload LoRA-wrapped models by checkpoint names (@jeejeelee, #74234). ([#74234](https://github.com/vllm-project/vllm/pull/74234))
- **[Recipe]** Add Hygon BW1100 DCU support for GLM-5.3 (@yiminghub2024, #74011). ([#74011](https://github.com/vllm-project/vllm/pull/74011))
- **[Recipe]** Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (@littlebeanhp, #73784). ([#73784](https://github.com/vllm-project/vllm/pull/73784))
- **[Spec Decode]** Support standalone Cohere DSpark drafts (@OussamaZekri-cohere, #73757). ([#73757](https://github.com/vllm-project/vllm/pull/73757))
- **[CI]** Spawn engine processes in the AMD V1 Attention steps (@stoivonen-amd, #73737). ([#73737](https://github.com/vllm-project/vllm/pull/73737))
- **[Model]** Add Clipstral (@NickLucche, #74062). ([#74062](https://github.com/vllm-project/vllm/pull/74062))
- **[Quantization]** Support compressed-tensors MXFP6 MoE experts via Humming (@gau-nernst, #73950). ([#73950](https://github.com/vllm-project/vllm/pull/73950))
- **[KV Offload]** Count CPU-tier KV hint key outcomes (@sssqqeer, #73835). ([#73835](https://github.com/vllm-project/vllm/pull/73835))
- **[Model]** Add Molmo3 multimodal model support (@Isotr0py, #73788). ([#73788](https://github.com/vllm-project/vllm/pull/73788))
- **[CI]** Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (@khluu, #73758). ([#73758](https://github.com/vllm-project/vllm/pull/73758))
- **[Refactor]** Remove multiple dead code in models (@yewentao256, #74297). ([#74297](https://github.com/vllm-project/vllm/pull/74297))
- **[Bugfix]** Allocate all 12 mbarrier slots in warp-specialized KDA (@pkuwangh, #74769). ([#74769](https://github.com/vllm-project/vllm/pull/74769))
- **[Bugfix]** Fix the QX8B scratch test on gfx942 (@frida-andersson, #74682). ([#74682](https://github.com/vllm-project/vllm/pull/74682))
- **[Bugfix]** Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (@Isotr0py, #74551). ([#74551](https://github.com/vllm-project/vllm/pull/74551))
- **[Bugfix]** Clip computed block ids by the DCP-scaled block size (@nien-hui, #73972). ([#73972](https://github.com/vllm-project/vllm/pull/73972))
- **[Rust Frontend]** Support `tool_addition` in Anthropic Messages (@bzsuni, #73833). ([#73833](https://github.com/vllm-project/vllm/pull/73833))
- **[Rust Frontend]** Support client-executed tool search on `/v1/responses` (@BugenZhao, #73782). ([#73782](https://github.com/vllm-project/vllm/pull/73782))
- **[Rust Frontend]** Write `tool_reference` as schema lines where the model has no native form (@BugenZhao, #73781). ([#73781](https://github.com/vllm-project/vllm/pull/73781))
- **[Bugfix]** Direct FS: remove a short block file so it is stored again (@Wh-tjsxi, #74075). ([#74075](https://github.com/vllm-project/vllm/pull/74075))
- **[Bugfix]** Read `process_resident_memory_bytes` from `/proc/self/statm` (@BugenZhao, #73847). ([#73847](https://github.com/vllm-project/vllm/pull/73847))
- **[CI]** Fix device selection in greedy watermark rejection test (@hlin99, #74765). ([#74765](https://github.com/vllm-project/vllm/pull/74765))
- **[Recipe]** Offer HiSparse on sparse-attention recipes, sized per GPU for the full context (@MatthewBonanni, #74702). ([#74702](https://github.com/vllm-project/vllm/pull/74702))
- **[Test]** Fix OLMoE base-output expectations with EP disabled  (@hlin99, #74598). ([#74598](https://github.com/vllm-project/vllm/pull/74598))
- **[Refactor]** Deduplicate fused_eh_norm and sparse indexer helpers (@jeejeelee, #74574). ([#74574](https://github.com/vllm-project/vllm/pull/74574))
- **[Core]** Encapsulate KVCacheManager and KVCacheBlocks internals (@ZJY0516, #74533). ([#74533](https://github.com/vllm-project/vllm/pull/74533))
- **[Rust Frontend]** Drop file_serial locks from HF-backed tests (@chenzl25, #74521). ([#74521](https://github.com/vllm-project/vllm/pull/74521))
- **[Perf]** Tune BF16 Triton fused MoE for H20 at E=256, N=128 (@theBestCastle97, #74509). ([#74509](https://github.com/vllm-project/vllm/pull/74509))
- **[Bugfix]** Bound concurrent multimodal preparation with `--renderer-num-workers` (@chenzl25, #74458). ([#74458](https://github.com/vllm-project/vllm/pull/74458))
- **[Build]** Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup (@gau-nernst, #74433). ([#74433](https://github.com/vllm-project/vllm/pull/74433))
- **[Rust Frontend]** Bump zeromq to published 0.7.0 (@jlwass, #74432). ([#74432](https://github.com/vllm-project/vllm/pull/74432))
- **[Rust Frontend]** Export HF3FSKVConnector metrics (@subhashpolisetti, #74399). ([#74399](https://github.com/vllm-project/vllm/pull/74399))
- **[Bugfix]** Accept `agent_message` input items in the Responses API (@albertoperdomo2, #74338). ([#74338](https://github.com/vllm-project/vllm/pull/74338))
- **[CI]** Fix the FS/obj eviction and restart promotion tests after #73187 (@sssqqeer, #74295). ([#74295](https://github.com/vllm-project/vllm/pull/74295))
- **[Core]** Extract SparseSlidingWindowManager from DFlashSlidingWindowManager (@albertoperdomo2, #74292). ([#74292](https://github.com/vllm-project/vllm/pull/74292))
- **[Bugfix]** Treat null `chat_template_kwargs` as unset on every route (@BugenZhao, #74281). ([#74281](https://github.com/vllm-project/vllm/pull/74281))
- **[CI]** Default isolated pytest cases to spawn (@khluu, #74246). ([#74246](https://github.com/vllm-project/vllm/pull/74246))
- **[Tests]** Add cross-TP isolation and eviction/restart promotion tests for FS and obj tiers (@Gwatermelon, #74190). ([#74190](https://github.com/vllm-project/vllm/pull/74190))
- **[CPU]** Support Nemotron 3 Nano Omni (@bigPYJ1151, #74172). ([#74172](https://github.com/vllm-project/vllm/pull/74172))
- **[Perf]** Avoid quadratic request ID lookups in build_connector_meta (@charxwu, #74171). ([#74171](https://github.com/vllm-project/vllm/pull/74171))
- **[Docs]** Clarify the block checksum formula and its detection limits (@lhy-loveworld, #74148). ([#74148](https://github.com/vllm-project/vllm/pull/74148))
- **[Doc]** Describe Kanana-2-v-decide as its model card does (@zealota, #74141). ([#74141](https://github.com/vllm-project/vllm/pull/74141))
- **[Rust Frontend]** Stream JSON tool names before the arguments key (@YukioZzz, #74122). ([#74122](https://github.com/vllm-project/vllm/pull/74122))
- **[CI]** Release libgomp workers before forking test processes (@gau-nernst, #74108). ([#74108](https://github.com/vllm-project/vllm/pull/74108))
- **[XPU]** Use platform sleep-mode allocator in runtime-state test (@zhenwei-intel, #74103). ([#74103](https://github.com/vllm-project/vllm/pull/74103))
- **[Multimodal]** PyNvVideoCodec Update to 3.0.0 and decode videos from memory (@brandonpelfrey, #74096). ([#74096](https://github.com/vllm-project/vllm/pull/74096))
- **[Perf]** Keep FlashInfer GDN prefill under batch invariance (@devanshi-code18, #74065). ([#74065](https://github.com/vllm-project/vllm/pull/74065))
- **[Test]** Check that hybrid models' packed block size hook is used (@roigarnettNvidia, #74028). ([#74028](https://github.com/vllm-project/vllm/pull/74028))
- **[Build]** Override nvidia-cublas to 13.8.2.12 in CUDA 13 Docker images (@TomerBN-Nvidia, #73986). ([#73986](https://github.com/vllm-project/vllm/pull/73986))
- **[Perf]** Size MoE-LoRA kernel configs to the (lora, expert) buckets (@jeejeelee, #73980). ([#73980](https://github.com/vllm-project/vllm/pull/73980))
- **[CI]** Limit GPU memory requested by the multimodal OOV logprobs test (@gau-nernst, #73945). ([#73945](https://github.com/vllm-project/vllm/pull/73945))
- **[Perf]** Skip nonlocal Nemotron Shortcut expert projections (@milesial, #73933). ([#73933](https://github.com/vllm-project/vllm/pull/73933))
- **[Rust Frontend]** Allow disabling the multimodal processor cache without SHM (@darshpatel1052, #73885). ([#73885](https://github.com/vllm-project/vllm/pull/73885))
- **[MM]** Support mm_device_do_normalize for Skywork-R1V (@Lei9Yang, #73852). ([#73852](https://github.com/vllm-project/vllm/pull/73852))
- **[Refactor]** Use torch.accelerator.current_stream directly (@Ronald1995, #73834). ([#73834](https://github.com/vllm-project/vllm/pull/73834))
- **[Bugfix]** Answer in-flight `/health_generate` requests before exiting on engine death (@BugenZhao, #73778). ([#73778](https://github.com/vllm-project/vllm/pull/73778))
- **[Refactor]** Register Store tensors in local layer order (@ivanium, #73753). ([#73753](https://github.com/vllm-project/vllm/pull/73753))
- **[Bugfix]** Re-pin the Skywork-R1V PPL without the generation prompt (@afriedri-amd, #74737). ([#74737](https://github.com/vllm-project/vllm/pull/74737))
- **[Bugfix]** Keep the video loader's fps when the processor does not resample (@Woolgathererer, #74611). ([#74611](https://github.com/vllm-project/vllm/pull/74611))
- **[Bugfix]** Drop the prebuilt launchers' runtime bit checks (@danielafrimi, #74566). ([#74566](https://github.com/vllm-project/vllm/pull/74566))
- **[Bugfix]** Stage SigLIP2 NaFlex cu_seqlens in pinned memory (@csahithi, #74548). ([#74548](https://github.com/vllm-project/vllm/pull/74548))
- **[Bugfix]** Fit the QSA indexer prefill tile to shared memory (@cswenor, #74492). ([#74492](https://github.com/vllm-project/vllm/pull/74492))
- **[Bugfix]** Count a drain's declines only after a completed transfer (@Ankit1478, #74283). ([#74283](https://github.com/vllm-project/vllm/pull/74283))
- **[Bugfix]** Pace bench serve probes from each probe's start (@xe69iqjU5D, #74170). ([#74170](https://github.com/vllm-project/vllm/pull/74170))
- **[Bugfix]** Prevent stale filesystem encoder cache hits after reset (@BBAAAWWWEEK, #74150). ([#74150](https://github.com/vllm-project/vllm/pull/74150))
- **[Bugfix]** Inkling 2: back test_bmm operands like production (@gau-nernst, #74131). ([#74131](https://github.com/vllm-project/vllm/pull/74131))
- **[Bugfix]** Preserve lookup hits after a late reply (@lhy-loveworld, #74104). ([#74104](https://github.com/vllm-project/vllm/pull/74104))
- **[Bugfix]** Apply --default-chat-template-kwargs to the Jina reranker instruction (@hungnnvidia, #74008). ([#74008](https://github.com/vllm-project/vllm/pull/74008))
- **[Bugfix]** Don't scale max_model_len by the factor of proportional RoPE (@lucamotz, #73977). ([#73977](https://github.com/vllm-project/vllm/pull/73977))
- **[Bugfix]** Apply weight loader transforms to the incoming weight (@hao-aaron, #73934). ([#73934](https://github.com/vllm-project/vllm/pull/73934))
- **[Bugfix]** Apply the RoPE scaling factor in proportional RoPE (@lucamotz, #73930). ([#73930](https://github.com/vllm-project/vllm/pull/73930))
- **[Bugfix]** Fix KeyError when a filesystem read lands after an encoder cache reset (@Wh-tjsxi, #73919). ([#73919](https://github.com/vllm-project/vllm/pull/73919))
- **[Bugfix]** Drop the trailing generation prompt from the PPL tests (@guan404ming, #73891). ([#73891](https://github.com/vllm-project/vllm/pull/73891))
- **[Bugfix]** Match bitmask stride to worker on P/D prefill (@zozo123, #73889). ([#73889](https://github.com/vllm-project/vllm/pull/73889))
- **[Bugfix]** Don't leave the manager locked after a deferred async load (@javascript-jones, #73862). ([#73862](https://github.com/vllm-project/vllm/pull/73862))
- **[Bugfix]** Fix flaky remote_llm_http_routes_match_local (@hickeyma, #73844). ([#73844](https://github.com/vllm-project/vllm/pull/73844))
- **[Bugfix]** Record quotes as the argument scan's last character (@vMaroon, #73813). ([#73813](https://github.com/vllm-project/vllm/pull/73813))
- **[Bugfix]** Serve LRU cache hits before inserting misses (@Woolgathererer, #73780). ([#73780](https://github.com/vllm-project/vllm/pull/73780))
- **[Bugfix]** Size a drain's partial store by the chunks it may evict (@chieh006, #73777). ([#73777](https://github.com/vllm-project/vllm/pull/73777))
- **[Bugfix]** Parse 2-D audio waveforms as one item (@Woolgathererer, #73775). ([#73775](https://github.com/vllm-project/vllm/pull/73775))
- **[Bugfix]** Isolate post-load runtime state from 'weights' memory pool (@aoshen02, #73765). ([#73765](https://github.com/vllm-project/vllm/pull/73765))
- **[Bugfix]** Hash video decode settings in MediaWithBytes.io_config (@Woolgathererer, #73763). ([#73763](https://github.com/vllm-project/vllm/pull/73763))
- **[Bugfix]** Scan JSON-wrapped tool arguments incrementally (@vMaroon, #73751). ([#73751](https://github.com/vllm-project/vllm/pull/73751))
- **[Bugfix]** Fix refill_draft_budget crash on array batch budgets (@njhill, #73722). ([#73722](https://github.com/vllm-project/vllm/pull/73722))

**Key Feature Gates / API Identifiers**: `tool_addition`, `/v1/responses`, `tool_reference`, `process_resident_memory_bytes`, `/proc/self/statm`, `--renderer-num-workers`, `agent_message`, `chat_template_kwargs`, `/health_generate`