---
id: trainium-3
title: AWS Trainium 3 (Trn3)
sidebar_label: AWS Trainium 3
description: AWS Trainium 3 详尽规格：3nm 工艺、2.52 PFLOPS FP8 dense、4.4× Trainium 2 算力、4× 能效、Trn3 UltraServer 144 芯片，2025-12-02 re:Invent GA。
keywords: [AWS Trainium 3, Trainium3, NeuronCore-v4, Trn3 UltraServer, 3nm, 2.52 PFLOPS, 144 chips, re:Invent 2025]
---

# AWS Trainium 3 (Trn3)

## 产品概述

**AWS Trainium 3** 于 **2025-12-02** 在 re:Invent 2025 大会上**正式 GA**，是第四代 AWS 自研 AI 芯片。**3nm 工艺**（AWS 首颗 3nm AI 芯片），**单芯片 FP8 算力 2.52 PFLOPS**（dense，约为 Trainium2 的 2 倍），**144GB HBM3e** 显存、**4.9 TB/s** 内存带宽（容量提升 1.5×、带宽提升 1.7×），**能效较 Trainium 2 提升 4 倍**。**Trn3 UltraServer** 通过 NeuronSwitch-v1 互联扩展至 **144 颗芯片**（Trn2 UltraServer 为 64 颗）。

Trainium 3 是 AWS **"AI 工厂"战略**的核心 —— Amazon 内部 Bedrock、Anthropic Claude、AWS 客户的核心训练工作负载都开始向 Trn3 迁移。

## 核心规格

| 项目 | 参数 |
|------|------|
| **架构** | Trainium3（NeuronCore-v4） |
| **制程** | **TSMC 3nm** |
| **NeuronCore** | 8 颗/芯片（NeuronCore-v4） |
| **显存** | 144 GB HBM3e |
| **显存带宽** | 4.9 TB/s |
| **FP8** | **2.52 PFLOPS**（dense） |
| **TDP** | 未公布 |
| **互联** | NeuronSwitch-v1（机柜级 144 芯片全互联） |
| **发布** | **2025-12-02 GA**（re:Invent 2025） |

> **数据约定**：AWS Trainium 采用 **dense（密集）** 算力为标准（与 AMD、Google 一致）；与 NVIDIA sparse 算力不可直接比较。**2.52 PFLOPS FP8 = dense**（= 2,520 TFLOPS）。AWS 未公布 Trainium3 单芯片 TDP。

## Trainium 2 vs Trainium 3 升级对比

| 指标 | Trainium 2 | **Trainium 3** | 提升 |
|------|------------|----------------|------|
| 工艺 | TSMC 4nm | **TSMC 3nm** | +一代 |
| NeuronCore | 8 颗 v3 | 8 颗 **v4** | 架构升级 |
| HBM 容量 | 96 GB | **144 GB** | 1.5× |
| HBM 带宽 | 2.9 TB/s | **4.9 TB/s** | **1.7×** |
| FP8 算力（密集） | 1,299 TFLOPS | **2,520 TFLOPS（2.52 PFLOPS）** | **~1.94×** |
| **每芯片 FP8 算力提升** | — | **~1.94×** | 按官方单芯片 2.52 PFLOPS 计算 |
| **能效（每瓦性能）** | — | **4×** | 官方数据（机柜级） |
| **内存带宽提升** | — | **4×** | 官方数据（机柜级） |
| 发布时间 | 2024-12 | **2025-12** | — |

> ⚠️ **口径澄清（依据 aws.amazon.com 官方页面）**：官方 **4.4× 是机柜级**对比——Trn3 UltraServer（144 芯片，**362 MXFP8 PFLOPS**）vs Trn2 UltraServer（64 芯片，83.2 PFLOPS），362 ÷ 83.2 ≈ **4.35×**。**单芯片**口径则为 Trainium 3 **2.52 PFLOPS** vs Trainium 2 1,299 TFLOPS，约 **1.94×**。旧版本误把机柜级 4.4× 套用到单芯片（得出 5.7 PFLOPS），现已按官方页面更正。

## Trn3 UltraServer（机柜级）

| 项目 | 配置 |
|------|------|
| **芯片数** | **144 颗 Trainium 3**（Trn2 UltraServer 的 64 颗的 2.25 倍） |
| **HBM 总量** | **20.7 TB HBM3e**（AWS 官方） |
| **聚合内存带宽** | **706 TB/s**（AWS 官方） |
| **互联** | NeuronSwitch-v1 全对全 fabric，机柜内芯片间带宽较 Trn2 UltraServer翻倍 |
| **FP8 算力（机柜）** | **362 MXFP8 PFLOPS**（AWS 官方） |
| **适用模型** | **400B+ 参数 LLM 训练** |

> **Trn3 UltraServer = 单机柜可训练 400B 模型**。一个 EC2 UltraCluster（>10 机柜）可支持**1.4T+ 参数的巨型模型训练**。

## Trn3 vs Trn2 UltraServer

| 指标 | Trn2 UltraServer | **Trn3 UltraServer** | 提升 |
|------|------------------|----------------------|------|
| 芯片数 | 64 | **144** | **2.25×** |
| 互联 | NeuronLink-v3 | NeuronLink-v4 | 新一代 |
| HBM 总量 | 6.1 TB | ~20.7 TB | 3.4× |
| FP8 算力 | ~83 PFLOPS（64×1.3） | **~363 PFLOPS**（144×2.52） | **~4.4×** |
| 训练能力 | 70B+ LLM | **400B+ LLM** | — |
| 发布时间 | 2024-12 | 2025-12 | — |

## AWS Neuron SDK 3

- **Neuron SDK 3.x**：PyTorch 2.4+ / JAX 0.4+ / TensorFlow 2.16+ 全优化
- **Neuron Compiler 2.x**：自动编译 + 图优化
- **NeuronX Distributed**：大规模分布式训练库（与 PyTorch FSDP 集成）
- **NeuronX Nemo**：LLM 微调框架（Megatron-LM 等价）
- **vLLM 0.7+** 优化版：低延迟推理

> **AWS Neuron = 类似 ROCm 的开源生态**，全部 SDK 在 GitHub 开源（aws-neuron）。

## EC2 实例类型

| 实例 | 芯片 | 配置 | 用途 |
|------|-----|------|------|
| **trn3.48xlarge** | 1 颗 Trn3 | 144GB HBM | 单芯片开发 |
| **trn3.96xlarge** | 2 颗 Trn3 | 288GB HBM | 小规模训练 |
| **trn3 UltraServer** | 144 颗 Trn3 | 20.7 TB HBM | **超大规模训练** |

## 价格

> AWS 未公开 trn3 实例的按需价格单。以下价格为市场估算，仅供参考。

| 实例 | 每小时价格（on-demand，估算） |
|------|--------------------------|
| **trn3.48xlarge** | ~$32 |
| **trn3.96xlarge** | ~$64 |

> 相对上一代 Trainium 2 实例价格约翻倍，但单芯片 FP8 算力提升约 1.94×，**每美元 FP8 算力仍优于代际更迭前**。

## 适用场景

- ✅ **超大规模 LLM 训练**（400B-1.4T 模型，UltraServer）
- ✅ **AWS Bedrock 模型预训练**（Anthropic Claude、Meta Llama、Mistral）
- ✅ **成本敏感型训练**（价格低于 NVIDIA 30-50%）
- ✅ **能源效率敏感**（每瓦性能 4× 提升）
- ❌ 非 AWS 部署（Trainium 仅在 EC2 出售）
- ❌ 旧 NVIDIA 生态绑定（CUDA-only 代码迁移成本高）

## 厂商信息

| 项目 | 内容 |
|------|------|
| **厂商** | Amazon Web Services (AWS) |
| **首次发布** | 2025-12-02（re:Invent 2025 GA） |
| **产品页** | https://aws.amazon.com/machine-learning/trainium/ |
| **云端实例** | EC2 trn3.48xlarge / 96xlarge / UltraServer |
| **SDK** | https://github.com/aws-neuron |
| **合作方** | Anthropic / Meta / Mistral / HuggingFace |

## 数据来源

- [AWS 官方：Trainium 产品页](https://aws.amazon.com/machine-learning/trainium/) — Trainium3 首颗 3nm 芯片、单芯片 2.52 PFLOPs FP8、144 GB HBM3e、4.9 TB/s、Trn3 UltraServer 20.7 TB / 706 TB/s / 362 MXFP8 PFLOPs
- [AWS 官方公告：Amazon EC2 Trn3 UltraServers GA](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-ec2-trn3-ultraservers/) — 2025-12-02 GA、144 芯片扩展、4.4× 性能 / 3.9× 内存带宽 / 4× 能效
- [AWS 官方：EC2 Trn3 UltraServer 文档](https://docs.aws.amazon.com/ec2/latest/ug/trn3-ultra.html) — 实例类型与 NeuronSwitch-v1 互联架构

## 系统级规格（UltraServer / UltraCluster）

单芯片规格之外，AWS 披露了整机级参数——这是判断 Trainium3 集群实际交付能力的依据：

| 项目 | 规格 |
|------|------|
| **UltraServer 芯片数** | 最多 **144 颗** Trainium3 |
| **UltraServer MXFP8 算力** | **362 PFLOPS** |
| **UltraServer HBM 总容量** | **20.7 TB** HBM3e |
| **UltraServer 聚合带宽** | **706 TB/s** |
| **Scale-out 带宽** | 最高 **28.8 Tbps**（Elastic Fabric Adapter，单 UltraServer） |
| **互联** | NeuronSwitch 全对全 fabric（芯片间带宽较 Trainium2 UltraServer 翻倍） |
| **集群** | UltraClusters 3.0，可扩展至数十万颗芯片 |

> ⚠️ **口径提示**：362 PFLOPS / 20.7 TB / 706 TB/s 均为 **UltraServer 整机（144 颗芯片）** 数据，**不是单芯片规格**。单芯片 FP8 密集算力为 **2.52 PFLOPS**。

## 商业化进展（2026-09 更新）

| 维度 | 进展 |
|------|------|
| **收入规模** | Trainium 与 Graviton 合计年化收入运行率突破 **250 亿美元**；安迪·贾西称若芯片业务独立运营，年化运行率有望接近 **500 亿美元** |
| **产能状态** | Trainium2 基本售罄；Trainium3 刚出货便接近满配；距上市尚有约 18 个月的 **Trainium4 已有大量产能被提前预订** |
| **客户承诺** | Anthropic 承诺最高 **5 GW** Trainium 容量；OpenAI 承诺约 **2 GW**（2027 年起放量）；Uber 已用 Trainium3 训练网约车业务模型 |
| **向外销售** | AWS 正与外部企业洽谈**直接出售 Trainium 芯片**（不再局限于云实例租赁） |
| **9/8 高通交易** | 亚马逊宣布与高通达成多代自研 AI 芯片合作，初期聚焦推理，**潜在采购承诺十年最高 600 亿美元**（为上限而非保证收入） |
| **Trainium4** | 将采用 NVIDIA **NVLink Fusion** 互联技术——承认 NVIDIA 网络生态仍是客户预期接入的标准 |

> **关键洞察**：Trainium3 是云自研 ASIC 从"内部降本工具"变为"对外产品线"的标志性产品。它的验证点有两个——Anthropic 的 5 GW 与 OpenAI 的 2 GW 承诺能否按期兑现，以及性能能否扛住 NVIDIA Rubin 的正面冲击。软件侧，从 CUDA 迁移到 Neuron 栈仍需可观工程投入，这是低价之外的摩擦成本。

> **第三方基准（2026-10，SemiAnalysis）**：Trainium3 TorchTitan 训练 Qwen3-32B 实测 **MFU 30.47%**（编译模式）；FlexAttention 96 项测试 89 项通过（**93%**）；TorchNeuron 已支持 PyTorch 原生 eager 模式、torch.compile 与标准分布式 API；AWS 投入 8 万物理 CI 核做自动化质量保障，为硬件厂商 CI 投入新高。SemiAnalysis 同时指出：中尺寸 MatMul 形状上 Trainium3 表现优于 GB300；其 Neuron Explorer 分析器被评为优于 AMD 的分析工具。

## 2026-12-02 补充：Trainium 考虑走出 AWS，云厂商与芯片厂商边界松动

亚马逊 CEO 安迪·贾西在 Q3 财报电话会上表示，Trainium 需求持续增长，有客户希望在 AWS 之外使用这款芯片，公司计划在 **2027 年末**推进这一安排。Q3 自研芯片业务保持同比三位数增长，Trainium 与 Graviton 的收入承诺分别同比增长超 20 倍；亚马逊称仅第三季度使用自研芯片的客户节省超过 20 亿美元。

这条消息的产品意义有限（Trainium 3 本身规格不变），但商业模式意义不小：自研芯片从「云厂商内部优化基础设施的手段」变成可能独立对外销售的产品。作为参照，Google 同期也在通过 Oracle、Crux AI 等第三方分销 TPU（见 [TPU 8t](/docs/cards/google/tpu-8t)）。

对采购方而言，若 2027 年末落地，Trainium 会成为少数能以非云实例形式获得的云厂商自研 ASIC。但时间表、销售形态和软件栈开放范围均未披露，目前只能当规划口径看。

中国侧的需求变化也在这条线上：路透 12 月 2 日报道，腾讯、阿里、字节正把部分原计划用于英伟达的 2027 年预算转向国产芯片，阿里明确增加平头哥投入。云厂商自研芯片的外部化和中国大厂的采购转向，指向同一个方向——算力供给正在按「谁能交付」重新分配。

> 口径说明：Trainium 外部销售为财报电话会表述，产品形态、时间表与定价未披露；收入承诺同比倍数与客户节省金额为公司口径，非第三方审计。规格表不变。

## 相关产品

- [AWS Trainium 2](/docs/cards/aws/trainium-2) - 前代芯片
- [AWS Trainium 1](/docs/cards/aws/trainium) - 第一代
- [AWS Inferentia 2](/docs/cards/aws/inferentia-2) - 推理对偶产品
- [NVIDIA H100](/docs/cards/nvidia/h100) - 主要竞品
- [NVIDIA B200](/docs/cards/nvidia/b200) - 同期旗舰 GPU
- [Google TPU v7 Ironwood](/docs/cards/google/tpu-ironwood) - 同代 ASIC
- [完整对比表](/docs/comparison)
