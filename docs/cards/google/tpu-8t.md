---
id: tpu-8t
title: Google Cloud TPU 8t (训练专用)
sidebar_label: Google TPU 8t
description: Google TPU 8t 训练专用 ASIC：TSMC 2nm、双计算Die、8×HBM3e 12层、9,600 芯片 Pod、121 EFLOPS FP4、2026-04-22 Cloud Next '26 公布。
keywords: [Google TPU 8t, Trillium 2, 训练 TPU, TSMC 2nm, 9600芯片Pod, 121 EFLOPS FP4, Arm Axion, Cloud Next 2026]
---

# Google Cloud TPU 8t (训练专用)

## 产品概述

**Google TPU 8t** 是 2026-04-22 **Google Cloud Next '26** 公布的**最新一代训练专用 TPU**，与同期公布的 TPU 8i 推理专用形成 **8t + 8i 拆分架构**。采用 **TSMC 2nm** 制程、**双计算 Die** 设计、**8×HBM3e 12层** 显存堆栈。单 Pod 集成 **9,600 芯片**，HBM 总量 **2 PB**，总算力 **121 EFLOPS FP4**（Ironwood 的 3×）。继承与 **Broadcom（博通）** 的长期合作。

TPU 8t 专为 **Google Gemini 3 / Gemini 4 等 frontier 模型训练**设计，集成 **Arm Axion CPU**（Google 自研 64 核 Arm Neoverse V2）实现 TPU + CPU 协同。配备 **SparseCore** 加速 MoE 路由和推荐系统。**2026 H2 上线 Google Cloud**，已向 select 客户直售出货（Q2 2026 起），2027 年底全面量产。

## 核心规格

| 项目 | 参数 |
|------|------|
| **发布** | 2026-04-22 |
| **架构** | TPU 8t（训练专用） |
| **制程** | **TSMC 2nm** |
| **Die 设计** | **双计算 Die** |
| **FP4 算力** | **12.6 PFLOPS**（单芯片口径） |
| **显存** | 8× **HBM3e 12层**（单芯片 ~216GB） |
| **HBM 带宽** | ~7 TB/s（推测每芯片） |
| **Pod 芯片数** | **9,600 芯片** |
| **Pod HBM 总量** | **2 PB** |
| **Pod FP4 算力** | **121 EFLOPS**（3× Ironwood） |
| **集成 CPU** | **Arm Axion（Google 自研，64 核 Neoverse V2）** |
| **SparseCore** | 加速 MoE / 推荐系统 |
| **互联** | ICI 3D Torus + **Virgo 网络**（单设施 134,000 卡 / 跨站点 100 万+ 卡） |
| **散热** | 第4代液冷 |
| **TDP** | 1,300 W |
| **代工合作伙伴** | **Broadcom（博通）** |
| **公布时间** | 2026-04-22（Google Cloud Next '26） |
| **出货状态** | **已出货**（Q2 2026 起向 select 客户直售） |
| **云端上线** | **2026 H2**（Google Cloud） |
| **供应链量产** | **2026 Q4 进入硬件供应链量产阶段**（凯基证券 2026-10 报告口径） |
| **全面量产** | **2027 年底** |

> 📌 **8t 命名**：TPU 8 代 + **t = training（训练）**。8t 与 8i 同代，**仅用于训练**。
>
> 📌 **出货预测与代号（2026-10，凯基证券 / 经济日报，非 Google 官方口径）**：TPU v8 系列出货量预计从 2026 年约 402 万颗增至 2027 年约 **910 万颗**（+126%），其中 v8t 约 **360 万颗**、v8i 约 550 万颗；市场分析将 8t 代号记为 **Zebrafish**。关于 v8t/v8i 分别由联发科还是博通参与开发，不同供应链调研口径相互矛盾（本卡正文沿用 Google Cloud Next 官方口径），以 Google 官方信息为准。Anthropic 已签约数 GW 下一代 TPU（v8）产能，2027 年上线支撑 Claude 前沿模型。

## TPU 8t vs TPU v7 Ironwood（训练对比）

| 指标 | TPU v7 Ironwood | **TPU 8t** | 提升 |
|------|-----------------|------------|------|
| 形态 | 推理为主 | **训练专用** | 形态拆分 |
| 制程 | — | **TSMC 2nm** | 新一代 |
| Die 设计 | — | **双计算 Die** | 架构升级 |
| 显存 | 8× HBM3（192GB） | **8× HBM3e 12层** | 升级 |
| Pod 芯片数 | 9,216 | **9,600** | +4% |
| Pod HBM | — | **2 PB** | 远超 |
| Pod FP4 算力 | ~42 EFLOPS（推测） | **121 EFLOPS** | ~3× |
| 集成 CPU | 无 | **Arm Axion 64 核** | 新增 |
| 量产 | 已开放 | **2026 H2 上线云 / 2027 年底全面量产** | — |

## TPU 8t 训练范式优化

| 优化方向 | 内容 |
|----------|------|
| **MoE 训练** | Expert Parallel 原生支持（DeepSeek / Mixtral 风格） |
| **Long-context 训练** | 1M+ token 上下文训练优化 |
| **RLHF / 后训练** | Online RL（DPO / PPO / GRPO）原生优化 |
| **多模态训练** | 视觉-语言联合训练（ViT + LLM 同步） |
| **AXIOM** | Arm Axion CPU 协同（数据预处理 / 权重初始化） |

## Arm Axion CPU 集成

| 项目 | 参数 |
|------|------|
| **架构** | Arm Neoverse V2（64 核） |
| **TDP** | 180 W |
| **作用** | Host CPU + 数据加载 + 预处理 + 推理调度 |
| **意义** | **Google 自研 Arm CPU 首次进入 TPU 节点** |

> **Axion 集成 = TPU 节点向"超节点"演进**：TPU 8t 不再是纯加速器，而是 **TPU + Axion CPU 协同系统**，对标 NVIDIA Vera CPU。

## 部署推荐配置

| 场景 | 推荐配置 |
|------|----------|
| **Gemini 3 训练** | TPU 8t pod 9,216 颗（**单 pod 即可训练 frontier 模型**） |
| **Llama 4 训练** | TPU 8t pod（千亿级模型） |
| **多模态训练** | TPU 8t + Vision Transformer |
| **科学计算** | TPU 8t + JAX 0.5+ |
| **RLHF 后训练** | TPU 8t（**TPU 8t 原生优化**） |

## 软件生态

- **JAX 0.5+**：Google 主力训练框架
- **PyTorch/XLA 2.5+**：PyTorch 兼容
- **TensorFlow 2.17+**：旧框架
- **Paxml / Orbax**：Google 内部 LLM 训练栈
- **MaxText**：Google 参考实现
- **vLLM 0.8+**（实验性）：推理支持

## 适用场景

- ✅ **Frontier 模型训练**（Gemini 3/4、Anthropic、外部客户）
- ✅ **MoE 大模型训练**（原生支持）
- ✅ **Long-context 训练**（1M+ token）
- ✅ **多模态训练**（ViT + LLM）
- ❌ 推理场景（**应用 TPU 8i** 而非 8t）
- ❌ 非 Google Cloud 部署

## 厂商信息

| 项目 | 内容 |
|------|------|
| **厂商** | Google Cloud |
| **首次公布** | **2026-04-22**（Google Cloud Next 2026） |
| **产品页** | https://cloud.google.com/tpu |
| **云端部署** | 仅 Google Cloud |
| **出货状态** | **已向 select 客户直售**（Q2 2026 起） |
| **代号** | Trillium 2 |

## 2026-12-28 补充：2027 年 ASIC 出货份额预测与先进封装瓶颈

瑞穗证券 12 月 28 日报告预测，定制 ASIC 在全球 AI 加速器出货量中的占比将从 2026 年约 41% 升至 2027 年的 54%，首次超过通用 GPU，2028 年进一步到 55%（瑞穗自家模型更乐观，看到 60%）。2026–2028 年 ASIC 出货量预计增至原来的 2.6 倍，Google TPU、AWS Trainium 3/4、Meta MTIA、微软 Maia 与 OpenAI Jalapeño 是主要增量。

报告同时提醒两个口径边界：ASIC 出货量超过 GPU，不等于 ASIC 服务器台数超过 GPU 服务器（ASIC 机架芯片密度更高，单架可达 1000–9000 颗，而 GPU 机架通常 144–576 颗），也不等于 ASIC 营收规模超过 GPU。推理负载中，GPU 仍掌握训练与预填充优势，专用芯片在解码阶段更有竞争力。

供应侧，瑞穗估算即便台积电 CoWoS 月产能翻倍至 26 万片，先进封装吃紧仍可能延续至 2028 年；面板级封装 CoPoS 最快 2028 年下半年投产，英特尔 EMIB-T 仍面临良率验证。瑞穗认为 Google TPU 仍将领先定制 AI 芯片市场，训练用 v8t 预计 2027 年上半年跟进部署。

> 口径说明：54% / 60% 均为分析师对芯片出货量的预测，非已实现份额或营收占比；CoWoS 产能与 CoPoS 时间表同样是研报估算。

## 相关产品

- [Google TPU 8i](/docs/cards/google/tpu-8i) - **同期推理专用 TPU**
- [Google TPU v7 Ironwood](/docs/cards/google/tpu-ironwood) - 上一代 TPU
- [Google TPU v6e Trillium](/docs/cards/google/tpu-v6e) - 上代推理 TPU
- [AWS Trainium 3](/docs/cards/aws/trainium-3) - 同代训练 ASIC
- [NVIDIA Rubin R200](/docs/cards/nvidia/rubin-r200) - 同代 GPU
- [完整对比表](/docs/comparison)

## 2026-11-13 补充：同源硅片的 8tx

Google 11 月 9 日发布的 TPU 8tx 用的是与 8t 相同的硅片，配第 5 代 AMD EPYC 主机，在硬件层做内存加密，让模型权重和敏感数据在实际计算过程中也保持隔离。它沿用 8i 的 Boardfly 低时延网络，官方称相对 8t 延迟最高降一半、性能损失接近零。定位是受监管企业与政府拿私有数据做微调、蒸馏、强化学习训练，以及小规模训练与机密推理放在同一套系统里。

同批的 8i Max 把两颗 8i 封进同一封装，细节记在 [TPU 8i 卡片](/docs/cards/google/tpu-8i)。Google 明确说这两款是新系统不是新芯片，一年内四款 TPU 系统为首次。本页规格表不变：8tx 没有公布独立芯片规格。

> 口径说明：Google 官方博客（2026-11-09），厂商表述，无第三方实测与独立规格披露。


## 2026-12-01 补充：第三方分销落地，Vahdat 回应外销质疑

12 月 1 日 Reuters NEXT 纽约会议上，Google AI 与基础设施首席技术专家 Amin Vahdat 回应了 TPU 外销是否挤占自研算力的质疑：公司按长期计划推进，首要任务仍是留在 AI 前沿，「有人领先一周或一个月」不改变优先级。Google 正通过 Oracle 与 Crux AI 等伙伴分销 TPU，并预计更多第三方加入——「Google 不会是这项技术的唯一分销商」。

同场口径：TPU 8t / 8i 相对上代分别为训练性能最高 2.7 倍、推理性价比提升 80%（厂商博客口径）；Google 2026 年资本开支可能超 2000 亿美元，大部分投向服务器与数据中心，目前已在为 2028–2029 年做决策。Vahdat 把瓶颈归结为交付周期——芯片、机房和电力都要提前数年规划，「如果只需预测 12–18 个月而不是 24、36、48 个月，情况会好得多」；公司已承诺超过 7500 万美元用于部分数据中心的租户违约义务。

> 口径说明：以上为 Reuters NEXT 采访中的厂商表述，无第三方实测；倍数与性价比数据来自 Google 官方博客。规格表不变。
