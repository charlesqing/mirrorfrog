---
id: ascend-950dt
title: Huawei Ascend 950DT
sidebar_label: Ascend 950DT
description: "Huawei Ascend 950DT detailed specs: Da Vinci v5 architecture, 144GB HiZQ 2.0 HBM, 4TB/s bandwidth, 2TB/s interconnect, FP8 1 PFLOPS, launching on Huawei Cloud in August 2026."
keywords: [Ascend 950DT, HiZQ 2.0, Da Vinci v5, FP8, MXFP4, Huawei Cloud, Decode inference]
---

# Huawei Ascend 950DT

## Product Overview

**Huawei Ascend 950DT** is the **high-bandwidth version** of the fourth-generation Ascend AI chip, officially launching on **Huawei Cloud in August 2026**. It shares the exact same Da Vinci v5 computing cores with the 950PR (cost-optimized version), but features the **self-developed HiZQ 2.0 HBM memory system** with **144GB** capacity and up to **4TB/s** bandwidth, specifically designed for **inference Decode (token-by-token generation) stage** and **model training** scenarios.

> **950PR vs 950DT dual-version strategy**: Huawei adopts "scenario segmentation" design for the Ascend 950 series—the same computing cores paired with different memory subsystems, precisely matching the differentiated demands of AI workloads. 950PR targets Prefill (first token generation), while 950DT targets Decode + training.

## Core Specifications

| Item | Parameter |
|------|-----------|
| **Architecture** | Da Vinci v5 (4th-gen Ascend) |
| **Process** | SMIC N+2 (equivalent to improved 7nm) |
| **Programming Model** | **SIMD + SIMT dual model** |
| **HBM Type** | **HiZQ 2.0** (self-developed, bandwidth-first) |
| **HBM Capacity** | **144 GB** |
| **HBM Bandwidth** | **4 TB/s** |
| **Interconnect Bandwidth** | **2 TB/s** (HCCS protocol) |
| **FP8 Compute** | **1 PFLOPS** (HiF8 format) |
| **FP4 Compute** | **2 PFLOPS** (MXFP4 format) |
| **BF16/FP16 Compute** | ~500 TFLOPS |
| **INT8 Compute** | ~2,000 TOPS |
| **TDP** | ~500 W |
| **PCIe** | Gen 5 ×16 |
| **Launch Date** | **August 2026** (Huawei Cloud launch) |
| **Price** | ~¥120K-150K per card (estimated) |

## 950DT vs 950PR Detailed Comparison

| Dimension | 950PR | **950DT** |
|-----------|-------|-----------|
| **Target Scenario** | Inference Prefill (first token), video recommendation, real-time interaction | **Inference Decode (token-by-token), model training, high-concurrency inference** |
| **HBM Type** | HiBL 1.0 (cost-first) | **HiZQ 2.0** (bandwidth-first) |
| **HBM Capacity** | 128 GB | **144 GB** |
| **HBM Bandwidth** | ~3 TB/s | **4 TB/s** |
| **Interconnect Bandwidth** | HCCS 784 GB/s | **HCCS 2 TB/s** |
| **Supported Precision** | FP8, HiF8 | **FP8, MXFP8, MXFP4, HiF8** |
| **Typical Application** | Video recommendation, search | **Dialogue generation, text continuation, SFT fine-tuning** |
| **Pricing** | Lower (~¥70K per card) | Higher (~¥120K-150K per card) |

## Key Technical Breakthroughs

### 1. HiZQ 2.0 Self-Developed HBM
- **Bandwidth up to 4TB/s**, surpassing NVIDIA HBM3e (3.35TB/s), second only to HBM4 (4.8TB/s)
- **144GB capacity**, supports larger batch sizes and longer context windows
- Completely breaks dependency on SK Hynix / Samsung HBM, ensuring supply chain autonomy

### 2. Decode Stage Specific Optimization
- **High-bandwidth memory subsystem**: Decode stage bottleneck is memory bandwidth (not compute), 4TB/s bandwidth improves long-context inference throughput by **2×**
- **MXFP4/MXFP8 support**: Low-precision formats reduce memory transfer volume, further improving Decode efficiency
- **Cooperation with 950PR**: Prefill stage handled by 950PR, Decode stage handled by 950DT, forming "heterogeneous inference pipeline"

### 3. SIMD + SIMT Dual Programming Model
- **SIMD**: Efficient vector compute (continuing Da Vinci core advantage from 910C)
- **SIMT**: New model, supporting flexible scheduling with better suited memory access granularity, well suited to Decode stage's irregular memory access patterns
- Memory access granularity from 512 bytes → **128 bytes**, discrete memory access efficiency improved by **4×**

### 4. CloudMatrix 384 System Integration
- 384 950DT chips can form a super node (requires mixed deployment with 950PR)
- Total compute: **384 × 1 PFLOPS FP8 ≈ 384 PFLOPS**
- Total memory: **384 × 144GB = 55,296 GB** (approx. 54TB)
- AI cluster performance comparable to NVIDIA GB300 NVL72

## Comparison with Competitors

| Metric | Ascend 950DT | NVIDIA H200 | NVIDIA B200 | AMD MI355X |
|--------|----------------|---------------|---------------|--------------|
| FP8 Compute | 1 PFLOPS | 1.97 PFLOPS | 4.5 PFLOPS | 2.3 PFLOPS |
| HBM Capacity | 144 GB | 141 GB | 192 GB | 288 GB |
| HBM Bandwidth | **4 TB/s** | 4.8 TB/s | 8 TB/s | 6 TB/s |
| TDP | ~500W | 700W | 1,000W | 1,400W |
| Process | SMIC N+2 | TSMC 4NP | TSMC 4NP | TSMC 3NM |
| Ecosystem | CANN (Huawei) | CUDA | CUDA | ROCm |

## Ecosystem Progress

### DeepSeek Priority Deployment
- **DeepSeek V4** already equipped with Ascend 950 computing platform (including 950DT)
- **V4.1 Flash** is serving production traffic on Ascend 950DT (per DeepSeek's December 1, 2026 open-source announcement); the earlier plan mentioning a June 2026 V4.1 and August 2026 V4.2 release is outdated
- Goal: Surpass top US closed-source AI models in dimensions like AI programming

### CANN Next CUDA Compatibility Layer
- ~80% PyTorch code requires only configuration changes to migrate
- Supports mainstream models like DeepSeek, Qwen, LLaMA
- Huawei Cloud ModelArts platform provides one-click migration tools

## Launch Date and Availability

- **First Announcement**: September 18, 2025 (Huawei Full Connection Conference)
- **Original Plan**: Q4 2026
- **Actual Advance to**: **August 2026** official launch on Huawei Cloud platform
- **Availability**: Huawei Cloud compute rental (hourly/monthly billing), not available for individual purchase
- **Physical Card Release**: Expected Q4 2026 through partners (e.g., Inspur, Sugon)

## September 2026 Update: HBM-Driven Price Increases

Reuters and Bloomberg reported on September 10, 2026 that rising HBM costs were pushing up domestic accelerator quotes: Ascend 950DT above 250,000 yuan per card (+20-50% in two months), 950PR from about 60,000 to above 80,000 yuan (+30%), and 910C from 90,000 to above 110,000 yuan (+22%), with Cambricon 690, MetaX and Iluvatar CoreX also raising 20-30%. These are indicative channel quotes, not transaction prices; actual deals vary with order size and whether racks, networking and support are bundled.

The reported bottleneck is HBM capacity rather than logic dies: domestic HBM output is described as sufficient for only about 250,000-300,000 finished accelerators against a much larger logic-die capacity. The 950 series uses Huawei in-house memory — HiBL 1.0 on 950PR and HiZQ 2.0 on 950DT — with no disclosed manufacturer. Huawei public timeline still points to a Q4 2026 launch. Pricing above 250,000 yuan puts the domestic flagship near NVIDIA B200 territory, shifting the pricing logic from a discount alternative to a scarcity premium.

## November 2026 Update: First Commercial Deployment in Shantou

On November 13, China's first Ascend 950DT "token export" compute cluster went live in Shantou: China Telecom's Shantou branch provides the submarine-cable landing station and facility base, Huawei supplies the equipment, and Tianyima (301178) invests, builds and operates. Compute is generated in Shantou and sold overseas as token services via the cable landing point, targeting Southeast Asian markets — the product is tokens, not servers.

Actual delivery timeline:

| Date | Milestone |
|------|------|
| Sep 24 | Huawei and Tianyima sign the agreement |
| Oct 19 | First Atlas 650E servers (8× 950DT each) racked and powered, ~25 days after signing |
| Oct 29 | Briefing: first batch of 16 chips still in debugging, networking and model deployment; market launch planned for end of November |
| Nov 13 | Lighting ceremony — China's first 950DT token-export cluster |
| Nov 17 | Tianyima's official WeChat: the 950 room enters "large-scale commercial use" |

The actual current scale is a **first batch of 16 chips** in small-volume real-load validation. Tianyima's No.1 token factory has a first-phase plan of 2000P (targeted within the year) and a No.2 factory is signed — plan figures and installed capacity should not be conflated. Official accounts put Shantou's daily token calls at 100 million in April rising to 100 billion, with registered overseas demand of about 3 trillion tokens per day — registered demand is not paid usage.

This is the first time 950DT serves real cross-border inference workloads: the specs (FP8 1P / FP4 2P, 144GB, 4 TB/s, Prefill/Decode separation) must now prove themselves under paying-customer SLAs — the test is the software stack, operator library and cross-border compliance, not benchmarks.

## December 1, 2026 update: DeepInfer open-sources production Ascend code, with live numbers

On December 1, DeepSeek open-sourced DeepInfer's full production-grade inference code for Ascend under Apache 2.0 (`github.com/deepseek-ai/DeepInfer`), supporting both NVIDIA SM100 GPUs and Ascend 950 NPUs on aarch64 hosts. Optimizations cover fused attention, Mega Gate, FP8 einsum outputs and native DeepSelect, plus UDMA-accelerated expert-parallel load balancing (EPLB), huge-page KV Cache allocation, DSpark speculative decoding, asynchronous scheduling and structured outputs.

Live data on the 950DT-PC16 UBL128 configuration (December 1, 16:00–18:00, V4.1 Flash): 98.44K average input tokens, 97.20% cache hit rate, 277/459 ms P50/P90 time-to-first-token, 137.9 output tokens/s per stream, 1.24:1 P:D card ratio. At off-peak pricing and an 80% prefill load, revenue works out to 117.9 yuan (~$17.6) per accelerator-hour, against $47.5 for NVIDIA SM100. Institutions calculating from the public figures put 950DT per-card revenue at about 37% of the comparison card, with single-stream output speed at about 94% under low concurrency.

The open-source scope covers offline inference only: distributed KV cache, Prefill/Decode disaggregation orchestration and cross-replica load balancing are not included (KV cache management and load balancing remain partly closed due to internal infrastructure coupling). A complete online service still requires teams to build out storage, networking, scheduling and operations themselves.

> Sourcing note: live figures come from DeepSeek's own announcement and GitHub documentation, vendor-reported with no third-party retest. Revenue per card is a configuration- and time-specific figure, not a margin or cross-generation price-performance conclusion. The 97.2% cache hit rate is a key precondition.

## December 2026 update: million-unit shipments and joint model training

**Shipment scale**: Huawei rotating chairman Xu Zhijun said at the December 11 Global Core Supply Partner Conference that Ascend shipments surpassed one million units in 2026, above the company's early-year expectation, with tenfold growth possible over the next five years. Huawei did not break out the figure by product or state its counting method; industry usage generally treats it as chip units. The product line keeps to a roughly one-generation-per-year cadence with doubled compute. The 950 supernode is commercially available globally at up to 1,024 cards; more than 1,000 910C supernodes have been deployed.

**Chip-model co-development**: DeepSeek said in its December 14 V4.1-Flash-1214 update that the main model was jointly trained on NVIDIA GPUs and Ascend 950DT, after open-sourcing production-grade inference code for Ascend on December 1 and disclosing that 950DT carries large-scale production traffic. A December 3 MiniMax technical report said M4 (2.74 trillion parameters) compresses per-token history cache to roughly a quarter of the previous generation and moves most of it to SSD, reaching 1,589 tokens/s decode per 950DT chip — reported as close to DeepSeek V4-Pro on GB300. These throughput figures are vendor-reported with no third-party reproduction.

**Price reference**: Caixin reported a market quote of 60–80 million yuan for a 96-card Ascend 950DT supernode. Per-card paper specs still trail B200/B300, but measured inference performance has passed the H200 series.

> Sourcing note: the million-unit figure is not broken out by model; 1,589 tokens/s comes from a vendor report; the 60–80M yuan range is a channel quote, not a list price.

## December 28, 2026 update: year-end chip-model co-development and share figures

Domestic chip-model coupling tightened further at year end. Kimi K3.2 Flash completed adaptation to Ascend 950DT and Alibaba Pingtouge Zhenwu M890, priced at 8 yuan per million output tokens and 0.04 yuan for cache hits — about 88% below the 68 yuan of its own K3.1 Pro. MiniMax's 2.74-trillion-parameter M4 also completed inference deployment on Ascend 950DT and Zhenwu M890 supernodes. Meituan's trillion-parameter LongCat-2.0 ran pre-training, post-training and inference end to end on a 50,000-card domestic cluster, while China Telecom's 285-billion-parameter Xing4.1-Preview was pre-trained on 8,192 Ascend 910C chips with MindSpore, gaining 15%–30% end-to-end throughput after network-structure and parallelism tuning.

Zhipu said it has put domestic chips into its main inference pool at the 100K-card scale and landed a 1 GW all-domestic data center, alongside acquiring heterogeneous-compute software team Zhongke Jiahe. Software paths are diverging: Hygon prioritizes ecosystem compatibility (an executive cited migrating 1,000+ operators from a major internet customer within a month with existing code retained), while Ascend builds a native stack on open-source CANN.

On share, IDC reported 2.008 million AI accelerators shipped into Chinese data centers in H1 2026, with domestic vendors at roughly one million units or 63.9% (versus 41% for all of 2025). Morgan Stanley projected China's AI chip self-sufficiency at 35% in 2025, 45% in 2026 and 68% in 2027. The constraint remains supply: TrendForce estimates a million-unit-class HBM gap for domestic AI chips, with domestic HBM output starting in 2027 and scaling only after 2028.

> Sourcing note: 63.9% is an IDC H1 2026 shipment share and 68% is a Morgan Stanley forecast — different metrics. Kimi pricing is a vendor quote; the HBM gap is a TrendForce estimate.

## Pricing and TCO

Reported 950DT quotes have exceeded 250,000 yuan with 20-50% increases tied to HBM supply. Use the [TCO calculator](/docs/tco-calculator) with actual power draw, utilization and electricity rates, and compare against B300 Ultra and MI355X in the [full comparison table](/docs/comparison).

## External Links

- [Tencent News: Ascend 950DT chip launches in August](https://news.qq.com/rain/a/20260611A01Y8F00)
- [ZOL AI: Ascend 950 dual-version launch](https://ai.zol.com.cn/1195/11955311.html)
- [Baidu Baike: Ascend 950DT chip](https://baike.baidu.com/item/%E6%98%87%E8%85%BE950DT%E8%8A%AF%E7%89%87/66772879)
- [Zhihu: Ascend 950DT chip launches on Huawei Cloud in August](https://zhuanlan.zhihu.com/p/2047213842783065249)
