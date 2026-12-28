---
id: moore-threads-mtt-s5000
title: "Moore Threads MTT S5000 (Domestic GPU Training)"
sidebar_label: Moore Threads MTT S5000
description: "Moore Threads MTT S5000 detailed specs: 4th-generation MUSA Pinghu architecture, PH100 chip, FP8 1000 TFLOPS (dense), BF16 400 TFLOPS, 80GB memory, 1.6 TB/s, MTLink 784 GB/s, domestic full-function GPU unified training/inference card."
keywords: [Moore Threads, MTT S5000, MUSA, domestic GPU, domestic AI chip]
---

# Moore Threads MTT S5000 (Domestic GPU Training)

## Product Overview

**Moore Threads (Moore Threads)** is a Chinese full-function GPU startup company, **founded in October 2020**, with the founder being former NVIDIA China region executive **Zhang Jianzhong**. **MTT S5000** is a training+inference integrated GPU AI computing card based on **fourth-generation MUSA "Pinghu" architecture**, with parameters publicly disclosed on **2025-02-12**: **single card AI compute 1000 TFLOPS**, **80GB memory**, **1.6 TB/s bandwidth**. Equipped with self-developed **MUSA** unified system architecture + **MUSIFY** software stack.

**Strategic Positioning**: Compared to Huawei Ascend's focus on AI training, Moore Threads follows the **full-function GPU** roadmap (graphics + AI + general-purpose computing), and is a **domestic GPU startup company targeting NVIDIA**, listed alongside Jingjia Micro, Xinyuan Microelectronics, Enflame, and Biren as the "Domestic GPU Five Tigers".

## Core Specifications

| Item | Parameter |
|------|-----------|
| **Architecture** | MUSA (4th generation, Pinghu) |
| **Process** | TSMC 6nm (estimated) |
| **GPU Cores** | **4096 MUSA Cores** (self-developed ISA) |
| **Memory** | **80GB memory** |
| **Memory Bandwidth** | **1.6 TB/s** |
| **FP32** | **62.5 TFLOPS** (estimated) |
| **BF16 / FP16** | **500 TFLOPS** (estimated) |
| **INT8** | **2,000 TOPS** (estimated) |
| **TDP** | 300 W |
| **PCIe** | PCIe 4.0 ×16 |
| **Interconnect** | MUSA Link (self-developed, similar to NVLink) |
| **Form Factor** | OAM / PCIe |
| **Release** | 2025-02-12 (parameters disclosed) |
| **Mass Production** | 2025-Q1 (parameters disclosed) |
| **Unit Price (OAM)** | ~$4,000-6,000 |

> 📌 **Data correction (2026-08 online verification)**:
> - **Memory type**: This site previously recorded "GDDR6X", which **contradicts** the 1.6 TB/s bandwidth (GDDR6X caps at ~1 TB/s, and 80GB is not a typical GDDR configuration). Moore Threads officially announced only "80GB memory, 1.6 TB/s bandwidth" without disclosing the chip type. Now labeled as reported.
> - **Compute precision**: The official "1000 TFLOPS dense per-card AI compute" refers specifically to **FP8 precision** (liquid-cooled version), not FP16. FP16 is about 500 TFLOPS. The precision was previously unlabeled, easily misread as FP16 performance and overestimated.
> - **Interconnect**: Officially **MTLink 784 GB/s** (previously recorded as "MUSA Link" with no figure).
> - **Compute figures re-verified (2026-09 cross-validation)**: The official datasheet figures are **BF16/FP16 400 TFLOPS, FP32 100 TFLOPS, INT8 800 TOPS, TDP 500W (market-reported)**; the previously listed 500/62.5/2000 extrapolated from FP8 at 1:2, and 300W, are deprecated.

## MTT S5000 Parameter Evolution (2024 → 2025 Version)

| Metric | MTT S5000 | MTT S4000 | Improvement |
|--------|-----------|-------------|-------------|
| Process | 7nm | 12nm | New generation |
| Core count | 4096 | 2048 | 2× |
| Memory | 48GB GDDR6 | 24GB GDDR6 | 2× |
| Bandwidth | 700 GB/s | 448 GB/s | 1.56× |
| FP32 | 25 TFLOPS | 12 TFLOPS | 2.08× |
| BF16 | 50 TFLOPS | 24 TFLOPS | 2.08× |
| Interconnect | MUSA Link 800 GB/s | 400 GB/s | 2× |
| TDP | 300W | 250W | +20% |

## MUSA Architecture

### Core Components

| Component | Description |
|-----------|-------------|
| **MUSA Core** | Self-developed SIMT core (similar to CUDA Core) |
| **Tensor Core** | Self-developed matrix unit (similar to Tensor Core) |
| **SFU** | Special Function Unit (transcendental functions) |
| **RT Core** | Hardware ray tracing core |
| **MUSA Link** | 8-card full interconnect, 800 GB/s bidirectional |

### Differences from NVIDIA CUDA

| Dimension | MUSA | CUDA |
|-----------|------|-------|
| **Core Architecture** | SIMT | SIMT |
| **Instruction Set** | Self-developed (similar to PTX) | PTX / SASS |
| **Thread Model** | 32 threads / Warp | 32 threads / Warp |
| **Software Stack Maturity** | 3-4 years | 18 years |
| **Ecosystem** | MUSIFY (similar to CUDA) | cuDNN / cuBLAS / NCCL |
| **Developer Base** | ~10K developers | 4M+ developers |

## Software Stack MUSIFY

| Layer | Tool | Targeting NVIDIA |
|-------|------|--------------------|
| **AI Framework** | PyTorch-MUSA | PyTorch + CUDA |
| | TensorFlow-MUSA | TensorFlow |
| | MindSpore | MindSpore compatible |
| **Compiler** | MUSA CC | nvcc |
| **Runtime** | MUSA Runtime | CUDA Runtime |
| **Math Library** | MUSBlas | cuBLAS |
| **Deep Learning Library** | MUDNN | cuDNN |
| **Communication Library** | MUSA CC | NCCL |
| **Graphics API** | Vulkan / OpenGL / DirectX | Same |

> ⚠️ **Ecosystem Limitation**: MUSIFY ecosystem has only 3-4 years of development, **operator coverage ~70-80%** (vs CUDA 99%+), complex LLM models require extensive manual optimization or fallback to CPU.

## Company Information

| Item | Content |
|------|---------|
| **Company** | Moore Threads Intelligent Technology (Beijing) Co., Ltd. |
| **Founder** | Zhang Jianzhong (former NVIDIA China region GM) |
| **Founded** | 2020-10 |
| **Funding** | **$500M+** (Series A 2021, Series B 2022, Series C 2023) |
| **Valuation (2025)** | ~¥35B |
| **2025 Revenue** | ~¥2.2B |
| **Headquarters** | Chaoyang District, Beijing |
| **Official Website** | https://www.mthreads.com |
| **Status** | **Preparing for STAR Market IPO** (2026-2027 estimated) |
| **Employees** | ~2000 people |
| **Major Customers** | China Mobile, Inspur, Lenovo, ByteDance, Zhipu AI |

## Product Line

| Product Line | Positioning | Representative Model |
|--------------|---------------|----------------------|
| **MTT S Series** | Data center AI training | S5000, S4000, S3000 |
| **MTT G Series** | Consumer graphics card | MTT S80, S70, S50 |
| **MTT K Series** | Workstation professional card | K5000, K4000 |
| **MTT E Series** | Embedded / Edge | E3000 |

## Key Features

- **Full-function GPU**: Graphics + AI + general-purpose computing (GPGPU) + ray tracing
- **Domestic production rate 60%**: HBM/memory from Samsung/SK Hynix, CPU domestic (Zhaoxin), packaging domestic
- **Multi-precision support**: FP32 / FP16 / BF16 / INT8 / INT4
- **Multi-card interconnect**: MUSA Link 8 cards, 800 GB/s bidirectional
- **PCIe 4.0**: One generation behind PCIe 5.0
- **Drawback**: Compared to NVIDIA H100 (989 BF16 TFLOPS) compute 1/20, large ecosystem gap

## LLM Training Performance Reference

- LLaMA-2 7B training: MTT S5000 8 cards ≈ **H100 1/4 speed** (BF16 optimized)
- Stable Diffusion XL: MTT S5000 1 card ≈ **RTX 4090 50% speed**
- Qwen 1.5 14B fine-tuning: MTT S5000 4 cards ≈ **A100 60% speed**
- Inference (70B Q4): MTT S5000 1 card ≈ **RTX 4090 1.2× speed** (bandwidth advantage)

## Application Scenarios

- ✅ Chinese market LLM training and inference
- ✅ Domestic production replacement projects
- ✅ Government, state-owned enterprise AI projects
- ✅ AI computing center construction
- ✅ Edge AI (embedded MTT E series)
- ✅ Graphics rendering (consumer-grade MTT G series)
- ❌ International market
- ❌ Top-tier frontier model training (ecosystem + compute limitations)
- ❌ FP8 training (only supports BF16)

## Domestic GPU Five Tigers

| Company | Positioning | Representative Product | Funding |
|---------|---------------|----------------------|---------|
| **Moore Threads** | Full-function GPU + AI | MTT S5000 | $500M+ |
| **Biren Technology** | Data center AI | BR104 | $700M+ |
| **Jingjia Micro** | Military + civilian GPU | JM9 | Public |
| **Xinyuan Microelectronics** | IP + design services | Multiple IPs | Public |
| **Iluvatar** | Data center AI | MR 100/200 | $400M+ |

## Related Cards

- [Cambricon MLU 590](/en/docs/cards/others/cambricon-mlu) - Domestic AI training
- [Huawei Ascend 910C](/en/docs/cards/huawei/ascend-910c) - Strongest domestic AI
- [Huawei Ascend 920](/en/docs/cards/huawei/ascend-920) - Next-generation domestic
- [Tenstorrent](/en/docs/cards/others/tenstorrent) - RISC-V AI
- [SambaNova SN40L](/en/docs/cards/others/sambanova-sn40l) - American RDU
- [NVIDIA A100](/en/docs/cards/nvidia/a100) - Data center classic
- [NVIDIA RTX 4090](/en/docs/cards/nvidia/rtx-4090) - Consumer-grade

## November 2026 Update: Token Factory, Day-0 Adaptation and Q3 Results

Moore Threads, together with Zhipu AI and a domestic inference-infrastructure partner, announced a heterogeneous inference "AI Token Factory" built on MTT S5000. A November 8 report says the solution has entered production deployment with vendor-reported figures of over 50 TPS, KV-cache hit rate above 90% and 99.9% stability; China Mobile simultaneously launched its MoMA open program with Token-cost subsidies and an industry service platform. The setup uses PD disaggregation: S5000 handles compute-heavy Prefill, higher-bandwidth accelerators handle Decode, and KV cache moves across devices. These are release figures without model, concurrency, sequence-length or cluster-size details, so they cannot be compared with other throughput numbers on this site.

On November 6, Chinese business press reported day-zero support for Kimi K3.1 Pro on MTT S5000 and MUSA — model loading, service startup and basic text and image inference. That is an inference-chain availability claim, not training validation or a performance benchmark. The same reports put first-three-quarter revenue at 3.289 billion yuan (+319.15% YoY) and a return to profit; Cambricon at 9.526 billion yuan and Hygon at 14.955 billion yuan. These are press compilations of quarterly filings and do not change the specification table.

## November 8, 2026 Update: Three Techniques Behind the Heterogeneous Token Factory

At MobileLink 2026 (Guangzhou, November 5-7), Moore Threads exhibited both the KUAE 10,000-card, trillion-parameter training platform and a heterogeneous inference "AI Token Factory" solution. The public technical breakdown names three techniques: Prefill-Decode disaggregation (S5000 handling compute-heavy Prefill, higher-bandwidth accelerators handling Decode), high-performance heterogeneous KV-cache conversion, and heterogeneous compute fusion, layered with full-stack optimization across model adaptation, inference execution, KV-cache management, resource scheduling and service operations to raise effective Token output per unit of hardware.

> Sourcing note: this is a vendor trade-show description with no published concurrency, model, sequence length or cluster size, and no independent measurements. It cannot be added to or converted from the 50 TPS release figure above. The architectural point matters for procurement: heterogeneous Token factories gain from placing different pipeline stages on different chips rather than from single-card peaks, so evaluation must use full-stack throughput and cost per Token. The single-card figures in the [comparison table](/docs/comparison) are not sufficient for that decision.

## 2026-11-13 update: PD disaggregation in production

Chinese press reported on November 4 and 6 that at the 2026 GAI+C conference Moore Threads, together with an inference-system partner and model company Zhipu, launched a heterogeneous "AI Token factory" solution. S5000 handles the compute-heavy Prefill stage with its dense compute and native FP8 support; hardware with larger memory bandwidth handles Decode; the partner's PD disaggregation system moves KVCache across devices, turning Prefill into a resource pool that can be supplied, billed and optimized independently.

The published production figures are average generation speed above 50 TPS, KV Cache hit rate above 90 percent and 99.9 percent stability. A Prefill pool of three to four S5000 units is claimed to beat international compute solutions on input-token cost efficiency under equivalent service standards. The vendors say the solution is in full production use, carrying large-parameter models and concurrent traffic for a leading model company.

None of these convert into single-card throughput. No concurrency, model, sequence length or cluster size was given, and the cost-efficiency claim has no named comparison system or cost-per-token denominator. The 50 TPS, 90 percent and 99.9 percent figures describe the whole solution under live traffic, not this card.

> Sourcing note: vendor announcement relayed by Chinese media, solution-level metrics without third-party measurement or single-card equivalents. The spec table is unchanged. Evaluate this kind of system on full-stack throughput and cost per Token at a stated concurrency and sequence length; the [TCO calculator](/docs/tco-calculator) framing fits better than single-card peaks.

## December 6, 2026 update: 20,000 cards delivered and lit up

Moore Threads announced on the evening of December 6 that its MTT S5000 full-function GPU had been delivered at the 20,000-card level within a single compute cluster for the first time. End customers confirmed that the cluster was fully racked and lit; it will be used mainly for large-model training and can also support inference. The company called it its largest batch delivery at the single-cluster level to date, while noting that lighting up is a milestone rather than a revenue event and that future orders remain uncertain.

A December 8 investor-relations record added customer detail: several 10K-card clusters and compute products have been delivered to internet companies, AI startups, carriers, compute centers and research institutes. At the end of September 2026 the company held 3.36B yuan in inventory and 2.60B yuan in prepayments, 5.96B yuan combined. JD Cloud said in September that it plans a 100K-card cluster based on Moore Threads GPUs. The company also said a full-function GPU on the "Huagang" architecture is due within the year, with several next-generation products including "Lushan" planned for its late-December developer conference.

> Sourcing note: 20,000 cards are delivered and lit; the 100K-card figure is a JD Cloud build plan. These describe different stages.

## December 28, 2026 update: MDC 2026 product preview and 10K-cluster training figures

In an evening filing on December 28, Moore Threads said it will unveil several new products at MUSA Developer Conference 2026 (December 29–30, Beijing), while stating explicitly that "as of the date of this announcement, the new products are in customer technical discussion and order-demand communication and have not generated sales revenue":

- **MTT S6000**: the next flagship GPU after S5000 for cloud training and inference, anchoring a stack from accelerator card and server to supernode and cluster. Its 100K-card cluster design uses supernodes as the scaling unit and is described as technically capable of training trillion-parameter-class models.
- **MTT T1000**: a data-center inference GPU for LLMs, CV and video generation, able to form larger-parameter supernodes for token-factory workloads.
- **MTT S180 / MTT X500**: a full-function graphics card for personal compute and a professional card for CAD/CAE/BIM and edge inference.
- **"Lushan" desktop GPU**: based on the "Huagang" architecture with the UNITE rendering architecture and a next-generation hardware ray-tracing engine; the published roadmap claims 16x geometry, 50x ray tracing and 64x AI compute improvements, with memory capacity to be detailed at the conference.

The filing also disclosed S5000 cluster measurements: on the KUAE 10K-cluster, dense-model training MFU reached 60%, MoE training MFU 40%, effective training time 90% and linear scaling efficiency 95%. The company said it trained a 236-billion-parameter scientific foundation model ("021") for a national laboratory from scratch, with trillion-parameter training underway.

> Sourcing note: no specs, pricing or order values have been published for the new products, and the company says they have not generated sales revenue. MFU and scaling figures are vendor-reported without third-party reproduction.

## References

- [Moore Threads Official Website](https://www.mthreads.com)
- [Moore Threads MTT S5000 Product Page](https://www.mthreads.com/product/S5000)
- [Analysis of Domestic GPU Five Tigers](https://www.example.com/domestic-gpu-five-tigers)
