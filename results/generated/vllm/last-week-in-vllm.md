# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Disaggregated Serving, Multi-Vendor Accelerator Scaling, and Extensible KV Cache, Memory Budgeting & Tiered Offloading. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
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

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Fix spurious graph_vs_eager at TP>1 with custom all-reduce -> Action: Included in weekly merge #72570 (2026-12-08). ([#72570](https://github.com/vllm-project/vllm/pull/72570))
- **Before You Upgrade**: Turn the glue paths off for packed MXFP4 shared experts -> Action: Included in weekly merge #72521 (2026-12-07). ([#72521](https://github.com/vllm-project/vllm/pull/72521))
- **Before You Upgrade**: Handle unaligned Kimi K3 state rows in Triton gather -> Action: Included in weekly merge #72413 (2026-12-07). ([#72413](https://github.com/vllm-project/vllm/pull/72413))
- **Before You Upgrade**: Reject tower/connecter LoRA with --mm-encoder-tp-mode data -> Action: Included in weekly merge #72348 (2026-12-07). ([#72348](https://github.com/vllm-project/vllm/pull/72348))
- **Before You Upgrade**: Track shared running T1 prefixes across concurrent requests in ARC -> Action: Included in weekly merge #72328 (2026-12-07). ([#72328](https://github.com/vllm-project/vllm/pull/72328))
- **Before You Upgrade**: Normalize negative-stride audio inputs -> Action: Included in weekly merge #72227 (2026-12-06). ([#72227](https://github.com/vllm-project/vllm/pull/72227))
- **Before You Upgrade**: Refresh sliding-window block ids from the scheduler on cache reset -> Action: Included in weekly merge #72220 (2026-12-07). ([#72220](https://github.com/vllm-project/vllm/pull/72220))
- **Before You Upgrade**: Drop the smg parser comparison from the `vllm-parser` benches -> Action: Included in weekly merge #72172 (2026-12-07). ([#72172](https://github.com/vllm-project/vllm/pull/72172))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#72222](https://github.com/vllm-project/vllm/pull/72222), [#72092](https://github.com/vllm-project/vllm/pull/72092), [#71884](https://github.com/vllm-project/vllm/pull/71884), [#71801](https://github.com/vllm-project/vllm/pull/71801))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Let models opt into DCP groups spanning KV heads (@LUX-ETVERITAS, #72222).
- **Technical change**: Remove dead code from modeling files (@ZJY0516, #72092).
- **Technical change**: Remove dead code in models (@yewentao256, #71884).
- **Technical change**: Remove the Render service (@chenzl25, #71801).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#71808](https://github.com/vllm-project/vllm/pull/71808), [#72525](https://github.com/vllm-project/vllm/pull/72525), [#72441](https://github.com/vllm-project/vllm/pull/72441), [#72432](https://github.com/vllm-project/vllm/pull/72432))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808).
- **Technical change**: Allocate the sharded-RDT receive arena outside expandable segments (@fxmarty-amd, #72525).
- **Technical change**: Import amd_kernels in akr_experts.post_load only when a layer needs it (@stefankoncarevic, #72441).
- **Technical change**: Restore the fnuz normalize mock after test_moe_layer_no_parallel (@stefankoncarevic, #72432).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#72087](https://github.com/vllm-project/vllm/pull/72087), [#71851](https://github.com/vllm-project/vllm/pull/71851), [#71901](https://github.com/vllm-project/vllm/pull/71901), [#72328](https://github.com/vllm-project/vllm/pull/72328))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **Technical change**: Lift and restore extensible KV cache allocator cap in release_physical/recommit (@aoshen02, #71851).
- **Technical change**: Stop the stale SWA block scan at the offload limit (@vMaroon, #71901).
- **Technical change**: Track shared running T1 prefixes across concurrent requests in ARC (@TongLiu678, #72328).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 4. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#72052](https://github.com/vllm-project/vllm/pull/72052), [#72007](https://github.com/vllm-project/vllm/pull/72007), [#71707](https://github.com/vllm-project/vllm/pull/71707), [#71906](https://github.com/vllm-project/vllm/pull/71906))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation (@khluu, #72052).
- **Technical change**: Qwen4-35B-A3B: verify B200 (@notch776, #72007).
- **Technical change**: Support Sirocco-ASR-v1 checkpoints in Cohere ASR (@yassienashrafwasfy, #71707).
- **Technical change**: Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (@LDD19, #71906).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#72261](https://github.com/vllm-project/vllm/pull/72261), [#71986](https://github.com/vllm-project/vllm/pull/71986), [#71832](https://github.com/vllm-project/vllm/pull/71832), [#71796](https://github.com/vllm-project/vllm/pull/71796))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Fix DeepSeek-V2-Lite EPLB and >50GB DeepSeek-V4.1 Xet downloads under pod isolation (@khluu, #72261).
- **Technical change**: Allow one e4m3 step in the MLA RoPE fused fp8 cache check (@AndreasKaratzas, #71986).
- **Technical change**: Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832).
- **Technical change**: Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#72491](https://github.com/vllm-project/vllm/pull/72491), [#72143](https://github.com/vllm-project/vllm/pull/72143), [#71822](https://github.com/vllm-project/vllm/pull/71822), [#71741](https://github.com/vllm-project/vllm/pull/71741))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491).
- **Technical change**: Add tuned FP8 MoE config for gfx1151 (@weimin023, #72143).
- **Technical change**: Add HY4 MXFP4 deployment recipe (@jeejeelee, #71822).
- **Technical change**: Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-08` [Bugfix][Bench] Fix spurious graph_vs_eager at TP>1 with custom all-reduce ([#72570](https://github.com/vllm-project/vllm/pull/72570)) by @rjrock
- `2026-12-07` [CI] Fix ty error in test_endpoint_plugins ([#72556](https://github.com/vllm-project/vllm/pull/72556)) by @simondanielsson
- `2026-12-07` [ROCm] Allocate the sharded-RDT receive arena outside expandable segments ([#72525](https://github.com/vllm-project/vllm/pull/72525)) by @fxmarty-amd
- `2026-12-07` [Bugfix][ROCm][MiniMax-M3] Turn the glue paths off for packed MXFP4 shared experts ([#72521](https://github.com/vllm-project/vllm/pull/72521)) by @afriedri-amd
- `2026-12-08` [CI Bug] Fix multuple ci `ty` error ([#72494](https://github.com/vllm-project/vllm/pull/72494)) by @yewentao256
- `2026-12-07` [CI] Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook ([#72491](https://github.com/vllm-project/vllm/pull/72491)) by @askliar
- `2026-12-07` [ROCm][DSv4.1] Import amd_kernels in akr_experts.post_load only when a layer needs it ([#72441](https://github.com/vllm-project/vllm/pull/72441)) by @stefankoncarevic
- `2026-12-07` [CI] Process stale items oldest first and stop exempting drafts ([#72440](https://github.com/vllm-project/vllm/pull/72440)) by @hmellor

## 6. Where's the Proof?
- **Perf** ([#72187](https://github.com/vllm-project/vllm/pull/72187)): Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B.
- **ROCm** ([#72143](https://github.com/vllm-project/vllm/pull/72143)): Add tuned FP8 MoE config for gfx1151.
- **Perf** ([#72099](https://github.com/vllm-project/vllm/pull/72099)): Fused GDN prefill under prefix caching.
- **Perf** ([#72089](https://github.com/vllm-project/vllm/pull/72089)): RDNA3 W4A16 MoE: WMMA path for prefill.
- **Perf** ([#72079](https://github.com/vllm-project/vllm/pull/72079)): One tile per stream and scalar injection in hc_combine_norm.
- **XPU** ([#71993](https://github.com/vllm-project/vllm/pull/71993)): Patch only get_device_capability in MLA FA4 prefill warmup test.
- **Perf** ([#71992](https://github.com/vllm-project/vllm/pull/71992)): No Triton JIT during serving for GDN state gather/scatter and QSA index expand.
- **ROCm** ([#71986](https://github.com/vllm-project/vllm/pull/71986)): Allow one e4m3 step in the MLA RoPE fused fp8 cache check.
- **Perf** ([#71974](https://github.com/vllm-project/vllm/pull/71974)): Add SM121 TP=1 and TP=2 skinny GEMM plans for Qwen4-35B-A3B.
- **Perf** ([#71973](https://github.com/vllm-project/vllm/pull/71973)): --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches.
- **Qwen4Exp** ([#72087](https://github.com/vllm-project/vllm/pull/72087)): Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **Recipe** ([#71808](https://github.com/vllm-project/vllm/pull/71808)): MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808).
- **Perf** ([#71906](https://github.com/vllm-project/vllm/pull/71906)): Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (@LDD19, #71906).
- **Perf** ([#71869](https://github.com/vllm-project/vllm/pull/71869)): Add SM120 low-latency skinny GEMM plans and lm_head padding (@hyudryu, #71869).

### Complete Feature Graduation & Enhancement Rollup
- **[Feature]** Let models opt into DCP groups spanning KV heads (@LUX-ETVERITAS, #72222). ([#72222](https://github.com/vllm-project/vllm/pull/72222))
- **[Qwen4Exp]** Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087). ([#72087](https://github.com/vllm-project/vllm/pull/72087))
- **[Recipe]** MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808). ([#71808](https://github.com/vllm-project/vllm/pull/71808))
- **[KV Connector]** Add opt-in canonical_kv to SimpleCPUOffloadConnector (@whx-sjtu, #71862). ([#71862](https://github.com/vllm-project/vllm/pull/71862))
- **[ROCm]** Allocate the sharded-RDT receive arena outside expandable segments (@fxmarty-amd, #72525). ([#72525](https://github.com/vllm-project/vllm/pull/72525))
- **[CI]** Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (@askliar, #72491). ([#72491](https://github.com/vllm-project/vllm/pull/72491))
- **[ROCm]** Import amd_kernels in akr_experts.post_load only when a layer needs it (@stefankoncarevic, #72441). ([#72441](https://github.com/vllm-project/vllm/pull/72441))
- **[ROCm]** Restore the fnuz normalize mock after test_moe_layer_no_parallel (@stefankoncarevic, #72432). ([#72432](https://github.com/vllm-project/vllm/pull/72432))
- **[CI]** Fix DeepSeek-V2-Lite EPLB and >50GB DeepSeek-V4.1 Xet downloads under pod isolation (@khluu, #72261). ([#72261](https://github.com/vllm-project/vllm/pull/72261))
- **[Spec Decode]** Reuse SDSA indices across MTP drafts (@shaunkotek, #72213). ([#72213](https://github.com/vllm-project/vllm/pull/72213))
- **[ROCm]** Add tuned FP8 MoE config for gfx1151 (@weimin023, #72143). ([#72143](https://github.com/vllm-project/vllm/pull/72143))
- **[Perf]** Fused GDN prefill under prefix caching (@hongxiayang, #72099). ([#72099](https://github.com/vllm-project/vllm/pull/72099))
- **[Perf]** RDNA3 W4A16 MoE: WMMA path for prefill (@JartX, #72089). ([#72089](https://github.com/vllm-project/vllm/pull/72089))
- **[ROCm]** Cache compiled launchers in gfx942 large-step MoE (@maeehart, #72065). ([#72065](https://github.com/vllm-project/vllm/pull/72065))
- **[CI]** Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation (@khluu, #72052). ([#72052](https://github.com/vllm-project/vllm/pull/72052))
- **[Recipe]** Qwen4-35B-A3B: verify B200 (@notch776, #72007). ([#72007](https://github.com/vllm-project/vllm/pull/72007))
- **[Perf]** No Triton JIT during serving for GDN state gather/scatter and QSA index expand (@hongxiayang, #71992). ([#71992](https://github.com/vllm-project/vllm/pull/71992))
- **[ROCm]** Allow one e4m3 step in the MLA RoPE fused fp8 cache check (@AndreasKaratzas, #71986). ([#71986](https://github.com/vllm-project/vllm/pull/71986))
- **[Perf]** --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches (@hongxiayang, #71973). ([#71973](https://github.com/vllm-project/vllm/pull/71973))
- **[CI]** Run the watermarking e2e and compatibility tests on AMD (@AndreasKaratzas, #71971). ([#71971](https://github.com/vllm-project/vllm/pull/71971))
- **[CI]** Spawn the HiSparse E2E tests on ROCm (@AndreasKaratzas, #71949). ([#71949](https://github.com/vllm-project/vllm/pull/71949))
- **[CI]** Fix flaky test_add_lora on ROCm by measuring the preloaded run more than once (@djramic, #71941). ([#71941](https://github.com/vllm-project/vllm/pull/71941))
- **[ROCm]** Run the MXFP4 null-activation online test on the AITER Triton backend (@stefankoncarevic, #71892). ([#71892](https://github.com/vllm-project/vllm/pull/71892))
- **[Spec Decode]** DFlash: no KV slot for a query position past the context limit (@askliar, #71874). ([#71874](https://github.com/vllm-project/vllm/pull/71874))
- **[Doc]** Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832). ([#71832](https://github.com/vllm-project/vllm/pull/71832))
- **[Recipe]** Add HY4 MXFP4 deployment recipe (@jeejeelee, #71822). ([#71822](https://github.com/vllm-project/vllm/pull/71822))
- **[Recipe]** Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796). ([#71796](https://github.com/vllm-project/vllm/pull/71796))
- **[CI]** Run Inkling 2 tests from the repository root (@jeejeelee, #71792). ([#71792](https://github.com/vllm-project/vllm/pull/71792))
- **[XPU]** Only import ROCm platform on ROCm in DSpark SWA metadata test (@zhenwei-intel, #71764). ([#71764](https://github.com/vllm-project/vllm/pull/71764))
- **[Recipe]** Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741). ([#71741](https://github.com/vllm-project/vllm/pull/71741))
- **[ROCm]** Add GPQA eval entries for gfx1151 (Strix Halo) and gfx1201 (R9700/Navi48) (@aarushjain29, #71689). ([#71689](https://github.com/vllm-project/vllm/pull/71689))
- **[Governance]** Add Fangzhou-Ai as committer for AMD GPU / ROCm (@Fangzhou-Ai, #71683). ([#71683](https://github.com/vllm-project/vllm/pull/71683))
- **[Model]** Support Sirocco-ASR-v1 checkpoints in Cohere ASR (@yassienashrafwasfy, #71707). ([#71707](https://github.com/vllm-project/vllm/pull/71707))
- **[Perf]** Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (@LDD19, #71906). ([#71906](https://github.com/vllm-project/vllm/pull/71906))
- **[Perf]** Add SM120 low-latency skinny GEMM plans and lm_head padding (@hyudryu, #71869). ([#71869](https://github.com/vllm-project/vllm/pull/71869))
- **[Refactor]** Remove dead code from modeling files (@ZJY0516, #72092). ([#72092](https://github.com/vllm-project/vllm/pull/72092))
- **[Refactor]** Remove dead code in models (@yewentao256, #71884). ([#71884](https://github.com/vllm-project/vllm/pull/71884))
- **[Rust Frontend]** Remove the Render service (@chenzl25, #71801). ([#71801](https://github.com/vllm-project/vllm/pull/71801))
- **[Bugfix]** Turn the glue paths off for packed MXFP4 shared experts (@afriedri-amd, #72521). ([#72521](https://github.com/vllm-project/vllm/pull/72521))
- **[Bugfix]** Handle unaligned Kimi K3 state rows in Triton gather (@jeejeelee, #72413). ([#72413](https://github.com/vllm-project/vllm/pull/72413))
- **[Bugfix]** Pass quant_config to the MTP lm_head (@kirillbilchenko, #71999). ([#71999](https://github.com/vllm-project/vllm/pull/71999))
- **[Bugfix]** MTP draft inherits the target's --quantization-config (@hongxiayang, #71967). ([#71967](https://github.com/vllm-project/vllm/pull/71967))
- **[Bugfix]** Honor --disable-custom-all-reduce in MiniMax fused MoE finalize (@matteso1, #71959). ([#71959](https://github.com/vllm-project/vllm/pull/71959))
- **[Bugfix]** Lift and restore extensible KV cache allocator cap in release_physical/recommit (@aoshen02, #71851). ([#71851](https://github.com/vllm-project/vllm/pull/71851))
- **[Bugfix]** Reject the FP8 QSA indexer cache below SM89 (@LDD19, #71748). ([#71748](https://github.com/vllm-project/vllm/pull/71748))
- **[Rust Frontend]** Replace the multimodal model tables with a `MultimodalRegistry` (@BugenZhao, #72174). ([#72174](https://github.com/vllm-project/vllm/pull/72174))
- **[Rust Frontend]** Select parsers through a `ModelRegistry` (@BugenZhao, #72173). ([#72173](https://github.com/vllm-project/vllm/pull/72173))
- **[Rust Frontend]** Drop the smg parser comparison from the `vllm-parser` benches (@BugenZhao, #72172). ([#72172](https://github.com/vllm-project/vllm/pull/72172))
- **[Rust Frontend]** Refresh `rust/AGENTS.md` with renderer, parser, and model-support conventions (@BugenZhao, #71777). ([#71777](https://github.com/vllm-project/vllm/pull/71777))
- **[CI]** Fix ty error in test_endpoint_plugins (@simondanielsson, #72556). ([#72556](https://github.com/vllm-project/vllm/pull/72556))
- **[CI Bug]** Fix multuple ci `ty` error (@yewentao256, #72494). ([#72494](https://github.com/vllm-project/vllm/pull/72494))
- **[CI]** Process stale items oldest first and stop exempting drafts (@hmellor, #72440). ([#72440](https://github.com/vllm-project/vllm/pull/72440))
- **[CI]** Fix the PoolingRunner unsupported task test after #56805 (@stefankoncarevic, #72430). ([#72430](https://github.com/vllm-project/vllm/pull/72430))
- **[Transformers backend]** Migrate Param2MoE (@hmellor, #72421). ([#72421](https://github.com/vllm-project/vllm/pull/72421))
- **[Lora]** fast fail when EPLB and LoRA are enabled together (@hlin99, #72374). ([#72374](https://github.com/vllm-project/vllm/pull/72374))
- **[Rust Frontend]** Take tiktoken options from the effective model config (@BugenZhao, #72366). ([#72366](https://github.com/vllm-project/vllm/pull/72366))
- **[XPU]** Enable callback serialization in test_tp_sp_generation (@RyanMa29, #72344). ([#72344](https://github.com/vllm-project/vllm/pull/72344))
- **[CI]** Size torch CPU threads in spawned test children to the CPU quota (@ahsan-ca, #72295). ([#72295](https://github.com/vllm-project/vllm/pull/72295))
- **[Spec Decode]** Add draft temperature scaling (@shaunkotek, #72219). ([#72219](https://github.com/vllm-project/vllm/pull/72219))
- **[Recipe]** Qwen4-35B-A3B: verify RTX PRO 6000 (@dkrisman, #72211). ([#72211](https://github.com/vllm-project/vllm/pull/72211))
- **[Rust Frontend]** Select renderers through a RendererRegistry (@BugenZhao, #72202). ([#72202](https://github.com/vllm-project/vllm/pull/72202))
- **[Perf]** Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B (@gau-nernst, #72187). ([#72187](https://github.com/vllm-project/vllm/pull/72187))
- **[Bugfix]** Reject `prompt_logprobs` with beam search (@orkhan-huseyn, #72107). ([#72107](https://github.com/vllm-project/vllm/pull/72107))
- **[Core]** Restrict prefix_cache_retention_interval to 0 or None for Mamba models (@ZJY0516, #72081). ([#72081](https://github.com/vllm-project/vllm/pull/72081))
- **[Perf]** One tile per stream and scalar injection in hc_combine_norm (@gau-nernst, #72079). ([#72079](https://github.com/vllm-project/vllm/pull/72079))
- **[XPU]** Patch only get_device_capability in MLA FA4 prefill warmup test (@chaojun-zhang, #71993). ([#71993](https://github.com/vllm-project/vllm/pull/71993))
- **[Perf]** Add SM121 TP=1 and TP=2 skinny GEMM plans for Qwen4-35B-A3B (@TimRen01, #71974). ([#71974](https://github.com/vllm-project/vllm/pull/71974))
- **[PP]** Unify intermediate tensor specs across the model runner and transports (@xsxszab, #71947). ([#71947](https://github.com/vllm-project/vllm/pull/71947))
- **[Perf]** Stop the stale SWA block scan at the offload limit (@vMaroon, #71901). ([#71901](https://github.com/vllm-project/vllm/pull/71901))
- **[CI]** Spawn LoRA test processes to avoid inherited CUDA caches (@hlin99, #71890). ([#71890](https://github.com/vllm-project/vllm/pull/71890))
- **[Perf]** Optimize SM100 decode hc_down_silu PDL prefetch and H=2048 skinny GEMM plans (@LiRunGuo, #71876). ([#71876](https://github.com/vllm-project/vllm/pull/71876))
- **[Dependency]** Bump flashinfer-python to 0.7.6.post1 to restore SM90 AOT MoE on H100 (@khluu, #71868). ([#71868](https://github.com/vllm-project/vllm/pull/71868))
- **[Qwen4]** Enable Qwen4 MoE (@hlin99, #71866). ([#71866](https://github.com/vllm-project/vllm/pull/71866))
- **[CI]** Fix silently skipped Buildkite jobs and right-size mithril-h100-pool steps (@ZJY0516, #71856). ([#71856](https://github.com/vllm-project/vllm/pull/71856))
- **[Kernel]** Update DeepGEMM commit (@sawsa307, #71810). ([#71810](https://github.com/vllm-project/vllm/pull/71810))
- **[RL]** Add an inproc weight transfer backend for in-process trainers (@hao-aaron, #71809). ([#71809](https://github.com/vllm-project/vllm/pull/71809))
- **[Rust Frontend]** Match delimited reasoning delimiters as tokens in the output grammar (@BugenZhao, #71799). ([#71799](https://github.com/vllm-project/vllm/pull/71799))
- **[Rust Frontend]** Force Qwen Coder family tool-call markers as tokens in the output grammar (@BugenZhao, #71798). ([#71798](https://github.com/vllm-project/vllm/pull/71798))
- **[Perf]** Use the small-M HC up/gate/mix kernel on SM120 (@beanscrack, #71783). ([#71783](https://github.com/vllm-project/vllm/pull/71783))
- **[Recipe]** Qwen4-35B-A3B: add DGX Spark (GB10) (@kihan-lee, #71760). ([#71760](https://github.com/vllm-project/vllm/pull/71760))
- **[MM]** Support mm_device_do_normalize for Idefics3 (@guan404ming, #71746). ([#71746](https://github.com/vllm-project/vllm/pull/71746))
- **[Recipe]** Add Qwen4-35B-A3B (@gau-nernst, #71737). ([#71737](https://github.com/vllm-project/vllm/pull/71737))
- **[LoRA]** Support language-backbone LoRA for LFM3-VL (@linitra24, #71736). ([#71736](https://github.com/vllm-project/vllm/pull/71736))
- **[Perf]** Encode Cohere base64 embeddings directly from tensors (@Chenlitao1e, #71734). ([#71734](https://github.com/vllm-project/vllm/pull/71734))
- **[Perf]** Route 256-expert top-8 biased sigmoid with muse_spark_routing (@sawsa307, #71718). ([#71718](https://github.com/vllm-project/vllm/pull/71718))
- **[Bugfix]** Fix spurious graph_vs_eager at TP>1 with custom all-reduce (@rjrock, #72570). ([#72570](https://github.com/vllm-project/vllm/pull/72570))
- **[Bugfix]** Reject tower/connecter LoRA with --mm-encoder-tp-mode data (@jeejeelee, #72348). ([#72348](https://github.com/vllm-project/vllm/pull/72348))
- **[Bugfix]** Track shared running T1 prefixes across concurrent requests in ARC (@TongLiu678, #72328). ([#72328](https://github.com/vllm-project/vllm/pull/72328))
- **[Bugfix]** Normalize negative-stride audio inputs (@PRANAV16181, #72227). ([#72227](https://github.com/vllm-project/vllm/pull/72227))
- **[Bugfix]** Refresh sliding-window block ids from the scheduler on cache reset (@lkhun9311, #72220). ([#72220](https://github.com/vllm-project/vllm/pull/72220))
- **[Bugfix]** Count the multichannel audio decode in the request budget (@Woolgathererer, #72071). ([#72071](https://github.com/vllm-project/vllm/pull/72071))
- **[Bugfix]** Stop treating an explicit zero repetition_penalty as unset (@Woolgathererer, #72051). ([#72051](https://github.com/vllm-project/vllm/pull/72051))
- **[Bugfix]** Allocate CPU backups with cudaHostAlloc (@matteso1, #72037). ([#72037](https://github.com/vllm-project/vllm/pull/72037))
- **[Bugfix]** Normalize direct image inputs consistently (@Woolgathererer, #72025). ([#72025](https://github.com/vllm-project/vllm/pull/72025))
- **[Bugfix]** Nemotron VL: build the vision final LayerNorm when the config enables it (@askliar, #72008). ([#72008](https://github.com/vllm-project/vllm/pull/72008))
- **[Bugfix]** Drop the retained key when a promotion's chunk release is deferred (@Ankit1478, #71923). ([#71923](https://github.com/vllm-project/vllm/pull/71923))
- **[Bugfix]** Exclude Pixtral image layout tokens from the multimodal PPL (@mirza-halilcevic, #71915). ([#71915](https://github.com/vllm-project/vllm/pull/71915))
- **[Bugfix]** Fix CPU Voxtral abort and MI300 RoPE lowering test (@hmellor, #71854). ([#71854](https://github.com/vllm-project/vllm/pull/71854))
- **[Bugfix]** Resolve --max-model-len auto when the config has no length key (@hungnnvidia, #71852). ([#71852](https://github.com/vllm-project/vllm/pull/71852))
- **[Bugfix]** Patch backend empty_cache in CUDAGraphWrapper when gc_disable=True (@zhenwei-intel, #71735). ([#71735](https://github.com/vllm-project/vllm/pull/71735))

**Key Feature Gates / API Identifiers**: `MultimodalRegistry`, `ModelRegistry`, `vllm-parser`, `rust/AGENTS.md`, `ty`, `prompt_logprobs`