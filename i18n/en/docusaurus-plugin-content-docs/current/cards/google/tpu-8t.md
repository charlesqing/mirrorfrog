---
id: tpu-8t
title: Google Cloud TPU 8t (Trillium 2)
sidebar_label: Google TPU 8t
description: "Google TPU 8t training-dedicated ASIC: 216GB HBM, 6,528 GB/s bandwidth, purpose-built for frontier model training, announced 2026-04-22, integrated Arm Axion CPU."
keywords: [Google TPU 8t, Trillium 2, training TPU, 216GB HBM, 6528 GB/s, Arm Axion, 2026]
---

# Google Cloud TPU 8t (Trillium 2 / Training-Dedicated)

## Overview

**Google TPU 8t** (codenamed **Trillium 2**) is the **latest training-dedicated TPU**, announced on 2026-04-22 (forming a split architecture with the simultaneously announced TPU 8i inference-dedicated TPU). It features **216GB HBM** (12% more than TPU v7 Ironwood), **6,528 GB/s bandwidth**, and an **integrated Arm Axion CPU** (Google's custom 64-core Arm processor).

TPU 8t is the core training chip for **Google Gemini 3 / Gemini 4 frontier models**, with key improvements over TPU v7 Ironwood in **training paradigm optimization** (MoE training, long-context training, RLHF post-training).

## Core Specifications

| Item | Specification |
|------|------|
| **Architecture** | TPU 8t (Trillium 2) |
| **Type** | **Training-dedicated** (distinct from 8i inference-dedicated) |
| **BF16 Compute (dense)** | ~3,500 TFLOPS (estimated, ~50% higher than Ironwood's 2,307 TFLOPS) |
| **FP8 Compute (dense)** | ~7,000 TFLOPS |
| **HBM Capacity** | **216 GB** |
| **HBM Bandwidth** | **6,528 GB/s** |
| **ICI Interconnect** | 1,400 GB/s (bidirectional) |
| **DCN Bandwidth** | 200 Gbps (estimated) |
| **Integrated CPU** | **Arm Axion (Google custom, 64-core)** |
| **Pod Size** | **9,216 chips** (estimated) |
| **Topology** | 3D Torus |
| **Announcement** | **2026-04-22** |

> 📌 **8t naming**: TPU 8th-gen + **t = training**. 8t and 8i are same-generation; **8t is for training only**.

## TPU 8t vs TPU v7 Ironwood (Training Comparison)

| Metric | TPU v7 Ironwood | **TPU 8t** | Improvement |
|------|-----------------|------------|------|
| Type | Training + Inference | **Training-dedicated** | Type split |
| BF16 Compute | 2,307 TFLOPS | **~3,500 TFLOPS** (estimated) | 1.5× |
| FP8 Compute | 4,614 TFLOPS | ~7,000 TFLOPS | 1.5× |
| HBM Capacity | 192 GB | **216 GB** | 1.13× |
| HBM Bandwidth | 7,380 GB/s | **6,528 GB/s** | Slight decrease |
| ICI Interconnect | 1,200 GB/s | **1,400 GB/s** | 1.17× |
| Integrated CPU | None | **Arm Axion 64-core** | New |
| Announcement | 2025-11 | **2026-04-22** | — |

> 💡 **TPU 8t bandwidth slightly decreased (7,380 → 6,528 GB/s) but compute increased 50%**, indicating Google traded some bandwidth for higher compute on 8t (better suited for compute-intensive training phases: dense FFN, attention computation).

## TPU 8t Training Paradigm Optimization

| Optimization | Details |
|----------|------|
| **MoE Training** | Native Expert Parallel support (DeepSeek / Mixtral style) |
| **Long-context Training** | Optimized for 1M+ token context training |
| **RLHF / Post-training** | Native optimization for Online RL (DPO / PPO / GRPO) |
| **Multimodal Training** | Vision-language joint training (ViT + LLM synchronized) |
| **AXIOM** | Arm Axion CPU co-processing (data preprocessing / weight initialization) |

## Arm Axion CPU Integration

| Item | Specification |
|------|------|
| **Architecture** | Arm Neoverse V2 (64-core) |
| **TDP** | ~100 W |
| **Role** | Host CPU + Data loading + Preprocessing + Inference scheduling |
| **Significance** | **Google's custom Arm CPU enters TPU nodes for the first time** |

> **Axion integration = TPU nodes evolving towards "super nodes"**: TPU 8t is no longer a pure accelerator, but a **TPU + Axion CPU co-processing system**, competing with NVIDIA Vera CPU.

## Recommended Deployment Configurations

| Scenario | Recommended Configuration |
|------|----------|
| **Gemini 3 Training** | TPU 8t pod 9,216 chips (**single pod can train frontier models**) |
| **Llama 4 Training** | TPU 8t pod (hundred-billion-scale models) |
| **Multimodal Training** | TPU 8t + Vision Transformer |
| **Scientific Computing** | TPU 8t + JAX 0.5+ |
| **RLHF Post-training** | TPU 8t (**natively optimized**) |

## Software Ecosystem

- **JAX 0.5+**: Google's primary training framework
- **PyTorch/XLA 2.5+**: PyTorch compatibility
- **TensorFlow 2.17+**: Legacy framework
- **Paxml / Orbax**: Google internal LLM training stack
- **MaxText**: Google reference implementation
- **vLLM 0.8+** (experimental): Inference support

## Use Cases

- ✅ **Frontier model training** (Gemini 3/4, Anthropic, external customers)
- ✅ **MoE large-model training** (native support)
- ✅ **Long-context training** (1M+ token)
- ✅ **Multimodal training** (ViT + LLM)
- ❌ Inference scenarios (**use TPU 8i** instead of 8t)
- ❌ Non-Google Cloud deployments

## Vendor Information

| Item | Details |
|------|------|
| **Vendor** | Google Cloud |
| **First Announced** | **2026-04-22** (Google Cloud Next 2026) |
| **Product Page** | https://cloud.google.com/tpu |
| **Cloud Deployment** | Google Cloud only |
| **Codename** | Trillium 2 |

## Related Products

- [Google TPU 8i](/docs/cards/google/tpu-8i) - **Simultaneous inference-dedicated TPU**
- [Google TPU v7 Ironwood](/docs/cards/google/tpu-ironwood) - Previous generation TPU
- [Google TPU v6e Trillium](/docs/cards/google/tpu-v6e) - Previous inference TPU
- [AWS Trainium 3](/docs/cards/aws/trainium-3) - Same-generation training ASIC
- [NVIDIA Rubin R200](/docs/cards/nvidia/rubin-r200) - Same-generation GPU
- [Full Comparison Table](/docs/comparison)

## 2026-11-13 update: 8tx shares the 8t die

Google's November 9 TPU 8tx uses the same silicon as 8t, paired with 5th Gen AMD EPYC hosts and hardware-level memory encryption that keeps model weights and sensitive data isolated during active computation. It adopts the Boardfly low-latency network from 8i; Google claims up to 2x lower latency than 8t with a near-zero performance penalty. The target is regulated enterprises and governments running private fine-tuning, distillation and reinforcement learning on sensitive data, with small-scale training and confidential inference on one system.

The same announcement introduced 8i Max, recorded on the [TPU 8i page](/docs/cards/google/tpu-8i). Google describes both as new systems rather than new chips, and four TPU systems in one year as a first. The spec table here is unchanged: no standalone 8tx chip specification was published.

> Sourcing note: Google official blog (2026-11-09). Vendor statements, no independent measurements or standalone specifications.


## December 1, 2026 update: third-party distribution, Vahdat on external sales

At the Reuters NEXT conference in New York on December 1, Google SVP and Chief Technologist for AI & Infrastructure Amin Vahdat pushed back on the idea that selling TPUs externally starves its own models: the company follows a long-term plan and its top priority remains staying at the AI frontier. Somebody might be ahead for a week or a month, he said, without changing priorities. Google is distributing TPUs through partners including Oracle and Crux AI, with more third parties expected; Vahdat said Google will not be the only distributor of the technology.

Other figures from the same interview: TPU 8t and 8i deliver up to 2.7x training performance and 80% better inference price-performance respectively versus the previous generation (vendor blog claims). Alphabet capex could exceed $200B in 2026, mostly servers and data centers, with decisions already being made for 2028 and 2029. Vahdat identified lead times as the bottleneck, since chips, buildings and power are planned years ahead, and noted commitments of more than $75M covering some data-center obligations if tenants default.

> Sourcing note: all figures are vendor statements from the Reuters NEXT interview and Google blog, with no third-party benchmarks. The spec table is unchanged.

## December 28, 2026 update: 2027 ASIC shipment share forecast and packaging bottleneck

A December 28 Mizuho Securities report forecasts custom ASICs will pass general-purpose GPUs in AI accelerator unit shipments for the first time in 2027, rising from about 41% in 2026 to 54% and then 55% in 2028 (Mizuho's own model is more aggressive at 60%). ASIC shipments are projected to grow 2.6x over 2026–2028, led by Google TPU, AWS Trainium 3/4, Meta MTIA, Microsoft Maia and OpenAI Jalapeño.

Two boundaries matter: ASIC units passing GPU units does not mean ASIC server count passes GPU server count (ASIC racks pack far more chips, 1,000–9,000 per rack versus 144–576 for GPU racks), nor does it mean ASIC revenue surpasses GPU revenue. GPUs retain an advantage in training and prefill, while dedicated chips are more competitive in memory-bandwidth-bound decode.

On supply, Mizuho estimates that even if TSMC doubles CoWoS monthly capacity to 260,000 wafers, advanced packaging tightness could persist through 2028. Panel-level CoPoS could start as early as H2 2028, while Intel EMIB-T still faces yield validation. Mizuho expects Google TPU to remain the leading custom AI chip line, with training-oriented v8t deployment following in H1 2027.

> Sourcing note: 54% / 60% are analyst forecasts of chip unit share, not realized share or revenue share; CoWoS capacity and CoPoS timing are also research estimates.
