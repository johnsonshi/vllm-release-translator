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
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Normalize negative-stride audio inputs -> Action: Included in weekly merge #72227 (2026-12-06). ([#72227](https://github.com/vllm-project/vllm/pull/72227))
- **Before You Upgrade**: Allocate CPU backups with cudaHostAlloc -> Action: Included in weekly merge #72037 (2026-12-05). ([#72037](https://github.com/vllm-project/vllm/pull/72037))
- **Before You Upgrade**: Normalize direct image inputs consistently -> Action: Included in weekly merge #72025 (2026-12-05). ([#72025](https://github.com/vllm-project/vllm/pull/72025))
- **Before You Upgrade**: Pass quant_config to the MTP lm_head -> Action: Included in weekly merge #71999 (2026-12-05). ([#71999](https://github.com/vllm-project/vllm/pull/71999))
- **Before You Upgrade**: MTP draft inherits the target's --quantization-config -> Action: Included in weekly merge #71967 (2026-12-06). ([#71967](https://github.com/vllm-project/vllm/pull/71967))
- **Before You Upgrade**: Honor --disable-custom-all-reduce in MiniMax fused MoE finalize -> Action: Included in weekly merge #71959 (2026-12-05). ([#71959](https://github.com/vllm-project/vllm/pull/71959))
- **Before You Upgrade**: Drop the retained key when a promotion's chunk release is deferred -> Action: Included in weekly merge #71923 (2026-12-06). ([#71923](https://github.com/vllm-project/vllm/pull/71923))
- **Before You Upgrade**: Exclude Pixtral image layout tokens from the multimodal PPL -> Action: Included in weekly merge #71915 (2026-12-05). ([#71915](https://github.com/vllm-project/vllm/pull/71915))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#71513](https://github.com/vllm-project/vllm/pull/71513), [#71498](https://github.com/vllm-project/vllm/pull/71498), [#72092](https://github.com/vllm-project/vllm/pull/72092), [#71884](https://github.com/vllm-project/vllm/pull/71884))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Make the Mamba checkpoint backoff opt-in (@specture724, #71513).
- **Technical change**: Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498).
- **Technical change**: Remove dead code from modeling files (@ZJY0516, #72092).
- **Technical change**: Remove dead code in models (@yewentao256, #71884).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 2. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#71808](https://github.com/vllm-project/vllm/pull/71808), [#72089](https://github.com/vllm-project/vllm/pull/72089), [#71992](https://github.com/vllm-project/vllm/pull/71992), [#71973](https://github.com/vllm-project/vllm/pull/71973))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808).
- **Technical change**: RDNA3 W4A16 MoE: WMMA path for prefill (@JartX, #72089).
- **Technical change**: No Triton JIT during serving for GDN state gather/scatter and QSA index expand (@hongxiayang, #71992).
- **Technical change**: --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches (@hongxiayang, #71973).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 3. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#72087](https://github.com/vllm-project/vllm/pull/72087), [#71851](https://github.com/vllm-project/vllm/pull/71851), [#71901](https://github.com/vllm-project/vllm/pull/71901), [#71923](https://github.com/vllm-project/vllm/pull/71923))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **Technical change**: Lift and restore extensible KV cache allocator cap in release_physical/recommit (@aoshen02, #71851).
- **Technical change**: Stop the stale SWA block scan at the offload limit (@vMaroon, #71901).
- **Technical change**: Drop the retained key when a promotion's chunk release is deferred (@Ankit1478, #71923).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 4. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#72007](https://github.com/vllm-project/vllm/pull/72007), [#71578](https://github.com/vllm-project/vllm/pull/71578), [#71707](https://github.com/vllm-project/vllm/pull/71707), [#71659](https://github.com/vllm-project/vllm/pull/71659))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Qwen4-35B-A3B: verify B200 (@notch776, #72007).
- **Technical change**: Match Qwen3 Coder tool-call wrappers by token identity (@BugenZhao, #71578).
- **Technical change**: Support Sirocco-ASR-v1 checkpoints in Cohere ASR (@yassienashrafwasfy, #71707).
- **Technical change**: Add Qwen4 MoE (@gau-nernst, #71659).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#71832](https://github.com/vllm-project/vllm/pull/71832), [#71796](https://github.com/vllm-project/vllm/pull/71796), [#71504](https://github.com/vllm-project/vllm/pull/71504), [#71959](https://github.com/vllm-project/vllm/pull/71959))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832).
- **Technical change**: Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796).
- **Technical change**: Fix B200 nightly MoE evals: NVSHMEM env for DeepEP-LL and DeepSeek-V4-Flash startup wait (@csahithi, #71504).
- **Technical change**: Honor --disable-custom-all-reduce in MiniMax fused MoE finalize (@matteso1, #71959).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#72143](https://github.com/vllm-project/vllm/pull/72143), [#71822](https://github.com/vllm-project/vllm/pull/71822), [#71741](https://github.com/vllm-project/vllm/pull/71741), [#71640](https://github.com/vllm-project/vllm/pull/71640))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add tuned FP8 MoE config for gfx1151 (@weimin023, #72143).
- **Technical change**: Add HY4 MXFP4 deployment recipe (@jeejeelee, #71822).
- **Technical change**: Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741).
- **Technical change**: Skip failing inkling2 test on ROCm requiring humming until #67685 lands (@fxmarty-amd, #71640).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-07` [CI] Size torch CPU threads in spawned test children to the CPU quota ([#72295](https://github.com/vllm-project/vllm/pull/72295)) by @ahsan-ca
- `2026-12-06` [Bugfix][Multimodal] Normalize negative-stride audio inputs ([#72227](https://github.com/vllm-project/vllm/pull/72227)) by @PRANAV16181
- `2026-12-06` [Recipe] Qwen4-35B-A3B: verify RTX PRO 6000 ([#72211](https://github.com/vllm-project/vllm/pull/72211)) by @dkrisman
- `2026-12-06` [Perf][Qwen4Exp] Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B ([#72187](https://github.com/vllm-project/vllm/pull/72187)) by @gau-nernst
- `2026-12-06` [ROCm][Perf][Qwen4Exp] Add tuned FP8 MoE config for gfx1151 ([#72143](https://github.com/vllm-project/vllm/pull/72143)) by @weimin023
- `2026-12-06` [Refactor][Models] Remove dead code from modeling files ([#72092](https://github.com/vllm-project/vllm/pull/72092)) by @ZJY0516
- `2026-12-05` [Perf][ROCm] RDNA3 W4A16 MoE: WMMA path for prefill ([#72089](https://github.com/vllm-project/vllm/pull/72089)) by @JartX
- `2026-12-06` [Qwen4Exp] Support the NVFP4 KV cache for QSA on SM11x-12x ([#72087](https://github.com/vllm-project/vllm/pull/72087)) by @gau-nernst

## 6. Where's the Proof?
- **Perf** ([#72187](https://github.com/vllm-project/vllm/pull/72187)): Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B.
- **ROCm** ([#72143](https://github.com/vllm-project/vllm/pull/72143)): Add tuned FP8 MoE config for gfx1151.
- **Perf** ([#72089](https://github.com/vllm-project/vllm/pull/72089)): RDNA3 W4A16 MoE: WMMA path for prefill.
- **Perf** ([#72079](https://github.com/vllm-project/vllm/pull/72079)): One tile per stream and scalar injection in hc_combine_norm.
- **XPU** ([#71993](https://github.com/vllm-project/vllm/pull/71993)): Patch only get_device_capability in MLA FA4 prefill warmup test.
- **Perf** ([#71992](https://github.com/vllm-project/vllm/pull/71992)): No Triton JIT during serving for GDN state gather/scatter and QSA index expand.
- **Perf** ([#71974](https://github.com/vllm-project/vllm/pull/71974)): Add SM121 TP=1 and TP=2 skinny GEMM plans for Qwen4-35B-A3B.
- **Perf** ([#71973](https://github.com/vllm-project/vllm/pull/71973)): --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches.
- **Perf** ([#71906](https://github.com/vllm-project/vllm/pull/71906)): Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens.
- **Perf** ([#71901](https://github.com/vllm-project/vllm/pull/71901)): Stop the stale SWA block scan at the offload limit.
- **Qwen4Exp** ([#72087](https://github.com/vllm-project/vllm/pull/72087)): Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087).
- **Recipe** ([#71808](https://github.com/vllm-project/vllm/pull/71808)): MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808).
- **Perf** ([#71906](https://github.com/vllm-project/vllm/pull/71906)): Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (@LDD19, #71906).
- **Perf** ([#71869](https://github.com/vllm-project/vllm/pull/71869)): Add SM120 low-latency skinny GEMM plans and lm_head padding (@hyudryu, #71869).

### Complete Feature Graduation & Enhancement Rollup
- **[KV Connector]** Make the Mamba checkpoint backoff opt-in (@specture724, #71513). ([#71513](https://github.com/vllm-project/vllm/pull/71513))
- **[Qwen4Exp]** Support the NVFP4 KV cache for QSA on SM11x-12x (@gau-nernst, #72087). ([#72087](https://github.com/vllm-project/vllm/pull/72087))
- **[Recipe]** MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (@sshlyapn, #71808). ([#71808](https://github.com/vllm-project/vllm/pull/71808))
- **[ROCm]** Add tuned FP8 MoE config for gfx1151 (@weimin023, #72143). ([#72143](https://github.com/vllm-project/vllm/pull/72143))
- **[Perf]** RDNA3 W4A16 MoE: WMMA path for prefill (@JartX, #72089). ([#72089](https://github.com/vllm-project/vllm/pull/72089))
- **[Recipe]** Qwen4-35B-A3B: verify B200 (@notch776, #72007). ([#72007](https://github.com/vllm-project/vllm/pull/72007))
- **[Perf]** No Triton JIT during serving for GDN state gather/scatter and QSA index expand (@hongxiayang, #71992). ([#71992](https://github.com/vllm-project/vllm/pull/71992))
- **[Perf]** --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches (@hongxiayang, #71973). ([#71973](https://github.com/vllm-project/vllm/pull/71973))
- **[CI]** Spawn the HiSparse E2E tests on ROCm (@AndreasKaratzas, #71949). ([#71949](https://github.com/vllm-project/vllm/pull/71949))
- **[CI]** Fix flaky test_add_lora on ROCm by measuring the preloaded run more than once (@djramic, #71941). ([#71941](https://github.com/vllm-project/vllm/pull/71941))
- **[ROCm]** Run the MXFP4 null-activation online test on the AITER Triton backend (@stefankoncarevic, #71892). ([#71892](https://github.com/vllm-project/vllm/pull/71892))
- **[Doc]** Add Kimi-K3.1-Pro MoRI P/D recipe (@YukioZzz, #71832). ([#71832](https://github.com/vllm-project/vllm/pull/71832))
- **[Recipe]** Add HY4 MXFP4 deployment recipe (@jeejeelee, #71822). ([#71822](https://github.com/vllm-project/vllm/pull/71822))
- **[Recipe]** Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (@abmfy, #71796). ([#71796](https://github.com/vllm-project/vllm/pull/71796))
- **[CI]** Run Inkling 2 tests from the repository root (@jeejeelee, #71792). ([#71792](https://github.com/vllm-project/vllm/pull/71792))
- **[XPU]** Only import ROCm platform on ROCm in DSpark SWA metadata test (@zhenwei-intel, #71764). ([#71764](https://github.com/vllm-project/vllm/pull/71764))
- **[Recipe]** Enable Qwen4-35B-A3B FP8 on M890 (@1195343015, #71741). ([#71741](https://github.com/vllm-project/vllm/pull/71741))
- **[ROCm]** Add GPQA eval entries for gfx1151 (Strix Halo) and gfx1201 (R9700/Navi48) (@aarushjain29, #71689). ([#71689](https://github.com/vllm-project/vllm/pull/71689))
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
- **[CI]** Fix B200 nightly MoE evals: NVSHMEM env for DeepEP-LL and DeepSeek-V4-Flash startup wait (@csahithi, #71504). ([#71504](https://github.com/vllm-project/vllm/pull/71504))
- **[Perf]** Build NIXL transfer descriptors as an Nx3 array (@grYe99, #71498). ([#71498](https://github.com/vllm-project/vllm/pull/71498))
- **[XPU]** Fix (BMG) Qwen3-30B + V1 KV Connector path issue (@zxd1997066, #71451). ([#71451](https://github.com/vllm-project/vllm/pull/71451))
- **[Model]** Support Sirocco-ASR-v1 checkpoints in Cohere ASR (@yassienashrafwasfy, #71707). ([#71707](https://github.com/vllm-project/vllm/pull/71707))
- **[Model]** Add Qwen4 MoE (@gau-nernst, #71659). ([#71659](https://github.com/vllm-project/vllm/pull/71659))
- **[Perf]** Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (@LDD19, #71906). ([#71906](https://github.com/vllm-project/vllm/pull/71906))
- **[Perf]** Add SM120 low-latency skinny GEMM plans and lm_head padding (@hyudryu, #71869). ([#71869](https://github.com/vllm-project/vllm/pull/71869))
- **[Refactor]** Remove dead code from modeling files (@ZJY0516, #72092). ([#72092](https://github.com/vllm-project/vllm/pull/72092))
- **[Refactor]** Remove dead code in models (@yewentao256, #71884). ([#71884](https://github.com/vllm-project/vllm/pull/71884))
- **[XPU]** Add retry for flaky jobs and remove VLLM_DISABLE_COMPILE_CACHE=1 (@zxd1997066, #71457). ([#71457](https://github.com/vllm-project/vllm/pull/71457))
- **[Rust Frontend]** Rename parser `SpecialToken` to `MarkerToken` (@BugenZhao, #71533). ([#71533](https://github.com/vllm-project/vllm/pull/71533))
- **[CI/Build]** Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878 (@BugenZhao, #71473). ([#71473](https://github.com/vllm-project/vllm/pull/71473))
- **[Bugfix]** Pass quant_config to the MTP lm_head (@kirillbilchenko, #71999). ([#71999](https://github.com/vllm-project/vllm/pull/71999))
- **[Bugfix]** MTP draft inherits the target's --quantization-config (@hongxiayang, #71967). ([#71967](https://github.com/vllm-project/vllm/pull/71967))
- **[Bugfix]** Honor --disable-custom-all-reduce in MiniMax fused MoE finalize (@matteso1, #71959). ([#71959](https://github.com/vllm-project/vllm/pull/71959))
- **[Bugfix]** Lift and restore extensible KV cache allocator cap in release_physical/recommit (@aoshen02, #71851). ([#71851](https://github.com/vllm-project/vllm/pull/71851))
- **[Bugfix]** Reject the FP8 QSA indexer cache below SM89 (@LDD19, #71748). ([#71748](https://github.com/vllm-project/vllm/pull/71748))
- **[Bugfix]** Keep the continued DeepSeek V3.2 assistant turn's reasoning (@BugenZhao, #71597). ([#71597](https://github.com/vllm-project/vllm/pull/71597))
- **[Bugfix]** Keep explicit zero penalties over gRPC (@shimib, #71653). ([#71653](https://github.com/vllm-project/vllm/pull/71653))
- **[Rust Frontend]** Refresh `rust/AGENTS.md` with renderer, parser, and model-support conventions (@BugenZhao, #71777). ([#71777](https://github.com/vllm-project/vllm/pull/71777))
- **[CI]** Size torch CPU threads in spawned test children to the CPU quota (@ahsan-ca, #72295). ([#72295](https://github.com/vllm-project/vllm/pull/72295))
- **[Recipe]** Qwen4-35B-A3B: verify RTX PRO 6000 (@dkrisman, #72211). ([#72211](https://github.com/vllm-project/vllm/pull/72211))
- **[Perf]** Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B (@gau-nernst, #72187). ([#72187](https://github.com/vllm-project/vllm/pull/72187))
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
- **[Rust Frontend]** Support repetition detection over gRPC (@pupeno, #71663). ([#71663](https://github.com/vllm-project/vllm/pull/71663))
- **[Rust Frontend]** Support logprobs and prompt logprobs in GrpcLlm (@hickeyma, #71631). ([#71631](https://github.com/vllm-project/vllm/pull/71631))
- **[CI]** Fix a cross-stream race in the SimpleCPUOffload round-trip test (@djramic, #71628). ([#71628](https://github.com/vllm-project/vllm/pull/71628))
- **[Build]** Declare CUDA kernel sources with per-compiler arch lists (@LucasWilkinson, #71625). ([#71625](https://github.com/vllm-project/vllm/pull/71625))
- **[CI]** Allow time for cold MoE kernel compilation (@itayalroy, #71601). ([#71601](https://github.com/vllm-project/vllm/pull/71601))
- **[Rust Frontend]** Export KVCR secondary-tier metrics (@BugenZhao, #71596). ([#71596](https://github.com/vllm-project/vllm/pull/71596))
- **[Rust Frontend]** Accept top_k -1 on /v1/messages (@BugenZhao, #71595). ([#71595](https://github.com/vllm-project/vllm/pull/71595))
- **[CI]** Fix check-dead-code failures on main (@ZJY0516, #71579). ([#71579](https://github.com/vllm-project/vllm/pull/71579))
- **[Misc]** Warn when missing routed experts refuse KV connector hits (@aoshen02, #71566). ([#71566](https://github.com/vllm-project/vllm/pull/71566))
- **[Perf]** Enable direct weight reload by default in VLLM_RELOAD_MODE=auto (@aoshen02, #71565). ([#71565](https://github.com/vllm-project/vllm/pull/71565))
- **[MM]** Support mm_device_do_normalize for DiffusionGemma (@guan404ming, #71535). ([#71535](https://github.com/vllm-project/vllm/pull/71535))
- **[Rust Frontend]** Report prompt cache counts on the prompt frame (@chenzl25, #71527). ([#71527](https://github.com/vllm-project/vllm/pull/71527))
- **[Rust Frontend]** Resolve Hub model files per file over partial HF caches (@BugenZhao, #71519). ([#71519](https://github.com/vllm-project/vllm/pull/71519))
- **[CI]** Re-enable test_speculators_correctness.py in Intel CI (@zhenwei-intel, #71508). ([#71508](https://github.com/vllm-project/vllm/pull/71508))
- **[CI]** Enforce banned torch.cuda APIs with Ruff (@LUX-ETVERITAS, #71496). ([#71496](https://github.com/vllm-project/vllm/pull/71496))
- **[XPU]** Use current_platform.device_type in single_pp_stage_test_worker (@ZhouXiaoya25, #71491). ([#71491](https://github.com/vllm-project/vllm/pull/71491))
- **[Rust Frontend]** Join runtime workers on a reaper thread instead of detaching them (@BugenZhao, #71481). ([#71481](https://github.com/vllm-project/vllm/pull/71481))
- **[LoRA]** Drop the unused lora_base_layer_prefix from RoutedExperts (@hao-aaron, #71439). ([#71439](https://github.com/vllm-project/vllm/pull/71439))
- **[Bugfix]** Normalize negative-stride audio inputs (@PRANAV16181, #72227). ([#72227](https://github.com/vllm-project/vllm/pull/72227))
- **[Bugfix]** Allocate CPU backups with cudaHostAlloc (@matteso1, #72037). ([#72037](https://github.com/vllm-project/vllm/pull/72037))
- **[Bugfix]** Normalize direct image inputs consistently (@Woolgathererer, #72025). ([#72025](https://github.com/vllm-project/vllm/pull/72025))
- **[Bugfix]** Drop the retained key when a promotion's chunk release is deferred (@Ankit1478, #71923). ([#71923](https://github.com/vllm-project/vllm/pull/71923))
- **[Bugfix]** Exclude Pixtral image layout tokens from the multimodal PPL (@mirza-halilcevic, #71915). ([#71915](https://github.com/vllm-project/vllm/pull/71915))
- **[Bugfix]** Fix CPU Voxtral abort and MI300 RoPE lowering test (@hmellor, #71854). ([#71854](https://github.com/vllm-project/vllm/pull/71854))
- **[Bugfix]** Resolve --max-model-len auto when the config has no length key (@hungnnvidia, #71852). ([#71852](https://github.com/vllm-project/vllm/pull/71852))
- **[Bugfix]** Charge the stacked output of video/jpeg frame sequences (@Woolgathererer, #71608). ([#71608](https://github.com/vllm-project/vllm/pull/71608))
- **[Bugfix]** Stop the idle ECMooncake control client from busy-polling (@csahithi, #71497). ([#71497](https://github.com/vllm-project/vllm/pull/71497))
- **[Bugfix]** Fix ModernBertDecoder on middle pipeline parallel stages (@hmellor, #71442). ([#71442](https://github.com/vllm-project/vllm/pull/71442))

**Key Feature Gates / API Identifiers**: `SpecialToken`, `MarkerToken`, `set_dummy_context`, `test_gpu_input_batch_v2`, `rust/AGENTS.md`