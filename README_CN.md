# Awesome AI Engineering Agents

[English](README.md) | [简体中文](README_CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![更新时间](https://img.shields.io/badge/updated-2027--01-blue)
![许可证](https://img.shields.io/github/license/whut09/Awesome-AI-Engineering-Agents)

**English**

An open, continuously updated map of AI agents, foundation models, papers, and
open-source engineering tools for physical-product development. It follows AI
adoption across four engineering tracks: optical design and simulation,
electronics and PCB design, structural/CAD/CAE workflows, and FPGA design.
Entries are organized around real tasks such as lens optimization, schematic
and PCB review, routing, CAD generation, stress and topology analysis, drawing
inspection, RTL generation, verification, synthesis, timing closure, and
place-and-route. The collection emphasizes 2020+ research and usable open
source components, including deterministic tools that agents can call for
execution, simulation, verification, optimization, and artifact delivery.

**中文**

面向实体产品研发的 AI 智能体、基础模型、论文与开源工程工具持续更新清单，
重点跟踪四类工程岗位中的 AI 渗透：光学设计与仿真、电子与 PCB 设计、结构/CAD/CAE
工作流，以及 FPGA 设计。条目按照真实任务组织，覆盖镜头优化、原理图与 PCB 审查、
自动布线、CAD 生成、受力与拓扑分析、图纸检查、RTL 生成、验证、综合、时序收敛和
布局布线等。清单优先收录 2020 年以来的研究和可使用的开源组件，也收录能够被智能体
调用、用于执行、仿真、验证、优化和交付工程成果的确定性工具。

## 项目背景

当前，大模型已经在文本生成、图像与视频生成、代码编写等领域取得快速进展。
以 **Codex**、**OpenHands**、**WorkBuddy** 为代表的通用编程智能体和工作助手，
已经能够完成或显著加速这些领域中的大量任务。AI 对软件开发和数字内容岗位的
影响已经十分明显，但在依赖专业物理知识、EDA/CAD 工具、企业私有数据、形式验证、
制造约束及实体产品责任的工程岗位中，其渗透速度并不一致。

本项目从智能硬件类公司的岗位构成切入，重点关注大模型和智能体仍处于从研究原型
走向实际工程流程阶段的四类岗位：**光学工程**、**硬件与 PCB 设计**、
**结构与 CAD 工程**和 **FPGA 工程**。收录范围包括镜头设计、光学仿真、原理图生成、
PCB 布局布线、图纸检查与审核、结构与受力分析、结构仿真、拓扑和壁厚优化、
RTL 生成、功能验证、HLS、综合、时序收敛以及 FPGA 布局布线等具体工作。

本项目不仅整理相关论文和开源项目，也希望持续跟踪 AI 对这些工程岗位的渗透趋势：
哪些任务已经出现可靠的智能体与开放实现，哪些仍处于研究阶段，以及哪些环节仍然
离不开工程师的专业判断和责任确认。因此，清单优先收录 **2020 年及以后**的论文和
仍在积极维护的开源项目，并按照实际工程工作流组织，而不是简单按照模型类别罗列。

> [!NOTE]
> 在开源项目表中注明每个项目的许可证，尽量填写 SPDX 标识。仓库未附带许可证时
> 仍可收录，许可证列填写 `None (unlicensed)`（无许可证）；此类代码按保留所有
> 权利处理，复用前请核实条款。用于商业场景前，请同时核查模型、数据集、第三方
> 资产及厂商 EULA 的具体条款。

> [!IMPORTANT]
> 本项目整理的是工程智能体技术栈，而不是只收录 AI 模型。只要智能体能够调用
> CAD/EDA 工具、光学仿真器、求解器、检查器、形式验证引擎、综合器或布局布线器，
> 完成工程对象的生成、分析、仿真、验证、优化或交付，它们就属于收录范围。
> 原生 AI/智能体项目与传统工具链组件会分表展示，避免混淆各自角色。

链接优先指向上游主仓库，而不是 fork 或镜像。只有 fork 包含与工程智能体相关、
持续维护的实质改动时，才会单独收录。

## 目录

- [光学工程](#光学工程)
- [硬件与 PCB 设计](#硬件与-pcb-设计)
- [结构与 CAD 工程](#结构与-cad-工程)
- [FPGA 工程](#fpga-工程)
- [贡献](#贡献)
- [许可证](#许可证)

## 光学工程

### 设计、仿真与逆向设计论文

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv | [Deep learning enables large-scale inverse design of free-form metasurfaces](https://arxiv.org/abs/2610.05021) | 代理模型加速的自由曲面超表面拓扑优化 | 2026-11-04 |
| 2026 | arXiv | [Inverse design of large-scale freeform meta-optics by breaking the memory wall of full-wave simulation](https://arxiv.org/abs/2609.30039) | 大规模自由曲面超构光学逆向设计 | 2026-10-09 |
| 2026 | arXiv | [End-to-End Differentiable Design of Geometric Waveguide Displays](https://arxiv.org/abs/2601.04370) | 波导显示仿真与优化 | 2026-08-12 |
| 2024 | SIGGRAPH Asia | [End-to-End Hybrid Refractive-Diffractive Lens Design with Differentiable Ray-Wave Model](https://doi.org/10.1145/3680528.3687640) | 混合折射-衍射镜头优化 | 2026-08-12 |
| 2024 | Optics Express | [End-to-End Automatic Lens Design with a Differentiable Diffraction Model](https://doi.org/10.1364/OE.540590) | 衍射感知镜头优化 | 2026-08-12 |
| 2022 | TCI | [dO: A Differentiable Engine for Deep Lens Design of Computational Imaging Systems](https://doi.org/10.1109/TCI.2022.3212837) | 可微分几何光学引擎 | 2026-08-12 |
| 2021 | TOG | [End-to-End Complex Lens Design with Differentiable Ray Tracing](https://doi.org/10.1145/3450626.3459674) | 学习式复合镜头设计 | 2026-08-12 |
| 2025 | DATE | [MAPS: Multi-Fidelity AI-Augmented Photonic Simulation and Inverse Design Infrastructure](https://arxiv.org/abs/2503.01046) | 光子仿真与逆向设计 | 2026-08-11 |
| 2024 | Advanced Engineering Informatics | [Artificial intelligence in optical lens design](https://doi.org/10.1007/s10462-024-10842-y) | AI 镜头设计综述 | 2026-08-11 |
| 2024 | arXiv | [TorchOptics: An open-source Python library for differentiable Fourier optics](https://arxiv.org/abs/2411.18591) | 可微分波动光学 | 2026-08-11 |
| 2024 | Nature Communications | [Curriculum learning for ab initio deep learned refractive optics](https://doi.org/10.1038/s41467-024-50835-7) | 自动镜头设计 | 2026-08-11 |
| 2023 | ASPLOS | [LightRidge: An End-to-end Agile Design Framework for Diffractive Optical Neural Networks](https://doi.org/10.1145/3623278.3624757) | 衍射光学神经网络 | 2026-08-11 |
| 2020 | TOG | [Neural Holography with Camera-in-the-loop Training](https://doi.org/10.1145/3414685.3417802) | 全息图生成与闭环标定 | 2026-08-11 |
| 2020 | CVPR | [Deep Optics for Single-Shot High-Dynamic-Range Imaging](https://doi.org/10.1109/CVPR42600.2020.00145) | 学习式光学编码 | 2026-08-11 |

### 智能体光学设计论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [Capabilities and limits of AI agents in optical research](https://arxiv.org/abs/2612.50918) | 提出 Maxwell's Final Exam 基准，在八大光学领域系统评估 AI 智能体 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Self-evolving AI agents acquire and transfer experimental know-how](https://arxiv.org/abs/2612.48797) | eSPIRIT 闭环智能体在量子光学与光子芯片实验中获取并迁移实验技能 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Autonomous lens design for real-world tasks through structured optical reasoning](https://arxiv.org/abs/2612.43335) | OpenLenses 六阶段结构化光学推理，结合 Zemax 光线追迹反馈 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Smart-PhSoC: An Open-Source Agentic Framework for Photonic Integrated Circuit Automation](https://arxiv.org/abs/2612.33833) | 基于 MCP 的光子集成回路设计自动化框架，统一调度 FEM/FDTD/版图工具 | 2027-01-02 |
| 2026 | arXiv 预印本 | [OpticsLab: Can LLM Agents Run Laboratory Experiments?](https://arxiv.org/abs/2612.13082) | 交互式光学实验基准，内置前向物理引擎与六类真实缺陷 | 2027-01-02 |
| 2026 | arXiv 预印本 | [QuOptLab: Advancing Quantum Optics Experiments with an AI Agent](https://arxiv.org/abs/2611.32000) | 模拟量子光学实验室智能体，用于薄膜测厚与边缘耦合器设计 | 2026-12-04 |
| 2026 | arXiv 预印本 | [An Agent-Driven, Cross-Validated Inverse-Design Pipeline for Dielectric Metasurfaces](https://arxiv.org/abs/2611.08127) | 编码智能体驱动的超表面逆向设计，FDTD 交叉验证 | 2026-11-17 |
| 2026 | arXiv 预印本 | [A Self-Evolving Agentic Framework for Metasurface Inverse Design](https://arxiv.org/abs/2604.01480) | 技能进化的超表面逆向设计编码智能体 | 2026-11-04 |
| 2026 | arXiv 预印本 | [LensDesigner: A Self-Improving Agent for Optical Lens Design](https://arxiv.org/abs/2609.30450) | 检索种子启动的自进化镜头设计智能体 | 2026-10-09 |
| 2026 | arXiv 预印本 | [Photonics-GCCE: Group Collaborative-Competitive Evolution Multi-Agent Framework for Universal and Autonomous Optical Design](https://arxiv.org/abs/2609.28045) | 竞争式多智能体光子设计 | 2026-10-09 |
| 2026 | arXiv 预印本 | [OptiAgent: End-to-End Optimization Modeling via Multi-Agent Iterative Refinement](https://arxiv.org/abs/2607.05346) | 多智能体优化建模 | 2026-08-12 |
| 2026 | arXiv 预印本 | [OPTIAGENT: A Physics-Driven Agentic Framework for Automated Optical Design](https://arxiv.org/abs/2602.23761) | 物理验证的光学设计智能体 | 2026-08-11 |

### 开源项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [optivibe-mcp](https://github.com/chuang44-tiff/optivibe-mcp) | 面向 Ansys Zemax OpticStudio 的 MCP 服务器与智能体技能，96 个 ZOS-API 工具覆盖优化、玻璃选型与公差分析 | Apache-2.0 | 2027-01-02 |
| [optics-agent-skills](https://github.com/laweit-lxy/optics-agent-skills) | 光学设计智能体技能，基于 Optiland、RayOptics 等多引擎交叉复核 | MIT | 2027-01-02 |
| [os-optics-kit](https://github.com/JunLin615/os-optics-kit) | 面向 OS Optics 的跨平台智能体技能、并行扫参与公差工具、`.zmx`/`.seq`/`.len` 处方导入及 18 个可复现光学设计案例 | MIT | 2026-11-29 |
| [DeepLens](https://github.com/vccimaging/DeepLens) | 可微分几何光学与自动镜头设计 | Apache-2.0 | 2026-08-12 |
| [DeepTrack 2.0](https://github.com/softmatterlab/DeepTrack2) | 显微成像、粒子跟踪与光学表征 | MIT | 2026-08-11 |
| [diffractsim](https://github.com/rafael-fuente/diffractsim) | 可微分衍射仿真 | MPL-2.0 | 2026-08-11 |
| [Dolphindes](https://github.com/physical-design-bounds/dolphindes) | 光子逆向设计的性能边界与优化 | MIT | 2026-08-11 |
| [MAPS](https://github.com/ScopeX-ASU/MAPS) | 多保真 AI 光子仿真与逆向设计 | MIT | 2026-08-11 |
| [pinn-shaper](https://github.com/rafael-fuente/pinn-shaper) | 基于 PINN 的平面光学光束整形 | MPL-2.0 | 2026-08-11 |
| [TorchOptics](https://github.com/matthewfilipovich/torchoptics) | 基于 PyTorch 的傅里叶光学仿真与优化 | MIT | 2026-08-11 |
| [waveprop](https://github.com/ebezzam/waveprop) | 自由空间传播与全息模型 | MIT | 2026-08-11 |

### 智能体工具链组件

这些库提供可被光学智能体调用并用于结果校验的确定性仿真、传播、光线追迹和分析能力。

| 项目 | 智能体中的作用 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [os-optics](https://github.com/JunLin615/os-optics) | 面向智能体与高并行工作流的无状态光学设计与三维光线追迹引擎，内置 3,000+ 真实光学元件与 1,200+ 光学材料，支持 MTF/PSF、公差分析与显式物理有效域校验 | Python / CLI | MIT | 2026-11-29 |
| [os-optics-lens](https://github.com/JunLin615/os-optics-lens) | 包含 2,516 条经核验且可溯源的原生光学处方（2,535 个构型）的可检索库，用于智能体检索式设计起始点 | Python / CLI | MIT | 2026-11-29 |
| [HCIPy](https://github.com/ehpor/hcipy) | 光学传播与高对比度成像仿真 | Python | MIT | 2026-08-12 |
| [POPPY](https://github.com/spacetelescope/poppy) | 物理光学传播与点扩散函数分析 | Python | BSD-3-Clause | 2026-08-12 |
| [prysm](https://github.com/brandondube/prysm) | 物理光学、相位恢复、像差分析与光线追迹 | Python | MIT | 2026-08-12 |
| [ray-optics](https://github.com/ricktu288/ray-optics) | 可脚本化的几何光学场景构建与光线仿真 | Web / JavaScript | Apache-2.0 | 2026-08-12 |

## 硬件与 PCB 设计

本节覆盖 IC/SoC 物理设计、模拟版图、PCB 原理图与布线、设计规则检查、热分析和
图纸审查。FPGA RTL 生成与实现请参见 [FPGA 工程](#fpga-工程)。

### 原理图、PCB 与 CAD 生成论文

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2026 | ESWA | [Automation of PCB Autorouting via World-Model Reinforcement Learning and Freerouting Integration](https://doi.org/10.1016/j.eswa.2026.131424) | 基于 freerouting 反馈的 PCB 布线闭环 | 2026-08-12 |
| 2024 | MLCAD | [OpenROAD-Assistant: An Open-Source Large Language Model for Physical Design Tasks](https://doi.org/10.1145/3670474.3685960) | OpenROAD 知识与脚本辅助 | 2026-08-12 |
| 2024 | MLCAD | [An ML-aided Approach to Automatically Generate Schematic Symbols in PCB EDA Tools](https://doi.org/10.1145/3670474.3685944) | PCB 原理图符号生成 | 2026-08-12 |
| 2024 | ICCCAS | [Reinforcement Learning-Based Placement Method for Printed Circuit Board](https://doi.org/10.1109/ICCCAS62034.2024.10652635) | PCB 元件布局 | 2026-08-12 |
| 2023 | ISPD | [Goal Driven PCB Synthesis Using Machine Learning and CloudScale Compute](https://doi.org/10.1145/3569052.3578907) | 约束驱动的 PCB 综合 | 2026-08-12 |
| 2026 | arXiv | [SchGen: PCB Schematic Generation with Semantic-Grounded Code Representations](https://arxiv.org/abs/2605.30345) | PCB 原理图生成 | 2026-08-11 |
| 2026 | arXiv | [PCBSchemaGen: Constraint-Guided Schematic Design via LLM](https://arxiv.org/abs/2602.00510) | 约束驱动的原理图设计 | 2026-08-11 |
| 2026 | ICLR | [PCB-Bench: Benchmarking LLMs for Printed Circuit Board Placement and Routing](https://jdzhu19.github.io/publication/conference_2026iclr_li/conference_2026ICLR_Li.pdf) | PCB 布局布线基准 | 2026-08-11 |
| 2024 | IEEE | [AI-Optimized Placement and Routing for PCB Design](https://ieeexplore.ieee.org/document/10568665) | PCB 布局布线 | 2026-08-11 |
| 2024 | arXiv | [LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation](https://arxiv.org/abs/2401.12224) | 大模型 EDA 综述 | 2026-08-11 |
| 2024 | arXiv | [CadVLM: Bridging Language and Vision in the Generation of Parametric CAD](https://arxiv.org/abs/2409.17457) | 工程图与 CAD 理解 | 2026-08-11 |
| 2023 | TCAD | [TRouter: Thermal-driven PCB Routing via Non-Local Crisscross Attention Networks](https://ieeexplore.ieee.org/abstract/document/10042057) | 热感知 PCB 布线 | 2026-08-11 |
| 2023 | ASP-DAC | [DPRoute: Deep Learning Framework for Package Routing](https://doi.org/10.1145/3566097.3567902) | 封装与电路板布线 | 2026-08-11 |
| 2023 | NeurIPS Workshop | [CAD-LLM: Large Language Model for CAD Generation](https://neurips.cc/virtual/2023/75064) | 文本生成 CAD | 2026-08-11 |
| 2022 | DAC | [Automated Accelerator Optimization Aided by Graph Neural Networks](https://doi.org/10.1145/3489517.3530409) | 硬件设计空间探索 | 2026-08-11 |
| 2022 | ML4CAD | [A Thermal Machine Learning Solver for Chip Simulation](https://doi.org/10.1145/3551901.3556484) | 芯片热仿真 | 2026-08-11 |
| 2021 | NeurIPS | [On Joint Learning for Solving Placement and Routing in Chip Design](https://proceedings.neurips.cc/paper/2021/file/898aef0932f6aaecda27aba8e9903991-Paper.pdf) | 联合布局布线 | 2026-08-11 |
| 2021 | DAC | [AutoSVA: Democratizing Formal Verification of RTL Module Interactions](https://doi.org/10.1109/DAC18074.2021.9586118) | 设计审核与形式检查 | 2026-08-11 |
| 2020 | ICCAD | [A Customized Graph Neural Network Model for Guiding Analog IC Placement](https://doi.org/10.1145/3400302.3415624) | 模拟 IC 布局 | 2026-08-11 |

### 智能体 EDA 与硬件设计论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel](https://arxiv.org/abs/2612.46393) | 芯片设计递归自改进综述与 L0–L5 分级 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Agentic AI in System-on-Chip Design and Verification: A Survey](https://arxiv.org/abs/2612.44367) | SoC 设计与验证全生命周期智能体 AI 综述 | 2027-01-02 |
| 2026 | arXiv 预印本 | [LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488) | LLM 智能体依据 PPA 与验证反馈从零编写 C++ 布局布线工具 | 2027-01-02 |
| 2026 | arXiv 预印本 | [MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?](https://arxiv.org/abs/2612.35130) | 15 个电路、105 个任务，评测智能体自建专用 EDA 工具的能力 | 2027-01-02 |
| 2026 | arXiv 预印本 | [NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation](https://arxiv.org/abs/2612.35246) | 工具增强 LLM 智能体进行门级网表问答、分析与变换 | 2027-01-02 |
| 2026 | arXiv 预印本 | [From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging](https://arxiv.org/abs/2612.34105) | ThermArena 智能体在先进封装热建模研究中自主提出假设与实验 | 2027-01-02 |
| 2026 | arXiv 预印本 | [SILICONBENCH-V1.0: Benchmarking Agents on Full-Stack Front-to-Back Silicon Engineering](https://arxiv.org/abs/2612.20526) | 全栈前后端硅工程智能体的仓库级基准 | 2027-01-02 |
| 2026 | arXiv 预印本 | [svlang-sdk: A Zero-Dependency Multi-Domain Compiler SDK for Modular VLSI Frontend Verification and EDA](https://arxiv.org/abs/2612.03431) | 零依赖编译器 SDK，提供增量查询与 MCP/LSP/DAP 服务，支撑智能体 VLSI 前端验证 | 2026-12-04 |
| 2026 | arXiv 预印本 | [OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis](https://arxiv.org/abs/2611.38637) | 从已合并硬件 PR 合成 1.8 万个可执行训练环境，用 SFT 与在线 GRPO 后训练硬件工程智能体 | 2026-12-04 |
| 2026 | arXiv 预印本 | [TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration](https://arxiv.org/abs/2611.32255) | 写时复制的实时容器分叉，加速有状态智能体 EDA 探索与 DRC 流程 | 2026-12-04 |
| 2026 | arXiv 预印本 | [SiliconGym: A Versatile Reinforcement Learning Environment for Agentic EDA](https://arxiv.org/abs/2611.25658) | 跨任务硬件设计与验证 RL 环境 | 2026-11-21 |
| 2026 | arXiv 预印本 | [PVTSizing 2.0: A Fast and Reliable Analog Circuit Sizing Operator for Agentic EDA Workflows](https://arxiv.org/abs/2611.22328) | 带 PVT 工艺角优化器的模拟电路智能体尺寸设计 | 2026-11-21 |
| 2026 | arXiv 预印本 | [Run, Read Back, Refine: Observation Fidelity in Execution-Grounded EDA Agents](https://arxiv.org/abs/2611.19056) | 执行接地 EDA 脚本智能体（SKILL/Tcl） | 2026-11-17 |
| 2026 | arXiv 预印本 | [ChipOmni: A General-Purpose AI Agent for Electronic Design Automation](https://arxiv.org/abs/2611.13020) | 从规格到 GDSII 的闭环 EDA 智能体 | 2026-11-17 |
| 2026 | arXiv 预印本 | [ICLayout-Bench: Benchmarking LLM Agents for Custom Circuit Layout Design](https://arxiv.org/abs/2611.12982) | 定制模拟版图智能体基准 | 2026-11-17 |
| 2026 | arXiv 预印本 | [Micius-Flash: Lightweight Agentic Intelligence for Engineering](https://arxiv.org/abs/2611.10015) | 带 EDA 与 KiCad 工具框架的工程模型 | 2026-11-17 |
| 2026 | arXiv 预印本 | [The Era of Vibe Tapeout: Dark Age or Golden Age for Analog Circuit Design?](https://arxiv.org/abs/2610.15240) | 模拟电路原理图到版图的流片智能体 | 2026-11-04 |
| 2026 | arXiv 预印本 | [When Algorithmic Exploration Becomes Cheap: A Case Study of Agentic Research in EDA](https://arxiv.org/abs/2610.10129) | EDA 算法的智能体化探索 | 2026-10-09 |
| 2026 | arXiv 预印本 | [Back to the Future: Rethinking EDA Infrastructure for Agentic Systems in Chip Design Verification](https://arxiv.org/abs/2610.06790) | 仿真后验证与波形调试智能体 | 2026-10-09 |
| 2026 | arXiv 预印本 | [DRCY: Agentic Hardware Design Reviews](https://arxiv.org/abs/2603.15672) | 生产级 PCB 原理图设计审查 | 2026-10-09 |
| 2026 | arXiv 预印本 | [ZhuLong: Execution-Grounded LLM Agent for EDA Scripting with Offline API Self-Exploration](https://arxiv.org/abs/2608.07925) | EDA 脚本智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [EDATracer: An Agentic Framework for Large-Scale EDA Artifact Analysis](https://arxiv.org/abs/2608.04032) | EDA 产物分析与审查 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Can AI Agents Really Complete RTL-to-GDS? Lessons from Benchmarking Tool-Interactive EDA Workflows](https://arxiv.org/abs/2607.17528) | 端到端 RTL-to-GDS 智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [SABLE: An NDA-Safe Closed-Loop LLM Framework for Analog Circuit Optimization in Industrial EDA Flows](https://arxiv.org/abs/2607.03701) | 模拟电路闭环优化 | 2026-08-12 |
| 2025 | arXiv 预印本 | [AutoEDA: Enabling EDA Flow Automation through Microservice-Based LLM Agents](https://arxiv.org/abs/2508.01012) | EDA 流程编排 | 2026-08-12 |

### PCB 智能体与多模态基准论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [AgentDRC: Multi-Agent Algorithms for Spatially-Aware Automated DRC Correction](https://arxiv.org/abs/2611.31876) | 空间感知的多智能体 DRC 违规修正，结合几何与语义约束验证 | 2026-12-04 |
| 2026 | arXiv 预印本 | [From Natural Language to Real Schematics: An Automated Workflow for Power Electronics Schematic Synthesis](https://arxiv.org/abs/2610.38201) | 带验证闭环的功率电子 KiCad 原理图综合 | 2026-11-04 |
| 2026 | arXiv 预印本 | [RAC: A Relational Agent Contract for Constraint-Governed Engineering Tasks](https://arxiv.org/abs/2610.20935) | 契约约束下的 PCB 布局、布线与修复 | 2026-11-04 |
| 2026 | arXiv 预印本 | [pcbGPT: Automatic PCB Schematic Synthesis from Natural Language Requirements](https://arxiv.org/abs/2606.01188) | 自然语言到 KiCad 原理图综合 | 2026-10-09 |
| 2026 | arXiv 预印本 | [OmniRouting: A Semantic-Coupled Multimodal Benchmark for Constraint-Aware Spatial Reasoning in PCB Routing](https://arxiv.org/abs/2608.04434) | PCB 布线推理 | 2026-08-12 |
| 2026 | arXiv 预印本 | [PCBWorld: A Benchmark Environment for Engine-Grounded PCB Design Automation](https://arxiv.org/abs/2607.05915) | 工具交互式 PCB 智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [OmniLayout: A Schematic-Coupled Multimodal Benchmark for Constraint-Aware Geometric Reasoning in PCB Layout](https://arxiv.org/abs/2607.03261) | PCB 布局推理 | 2026-08-12 |
| 2026 | arXiv 预印本 | [PCB-QA: Evaluating LLMs over the First Printed Circuit Board Design Question-Answer Dataset](https://arxiv.org/abs/2606.23704) | PCB 设计知识评测 | 2026-08-12 |
| 2026 | arXiv 预印本 | [OmniSch: A Multimodal PCB Schematic Benchmark for Structured Diagram Visual Reasoning](https://arxiv.org/abs/2604.00270) | 原理图审查与推理 | 2026-08-12 |
| 2026 | arXiv 预印本 | [HWE-Bench: Can Language Models Perform Board-level Schematic Designs?](https://arxiv.org/abs/2603.18102) | 板级原理图设计基准 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CircuitLM: A Multi-Agent LLM-Aided Design Framework for Generating Circuit Schematics from Natural Language Prompts](https://arxiv.org/abs/2601.04505) | 多智能体原理图生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [EEschematic: Multimodal-LLM Based AI Agent for Schematic Generation of Analog Circuit](https://arxiv.org/abs/2510.17002) | 模拟电路原理图智能体 | 2026-08-12 |
| 2024 | arXiv 预印本 | [Schemato: An LLM for Netlist-to-Schematic Conversion](https://arxiv.org/abs/2411.13899) | 网表到原理图转换 | 2026-08-12 |
| 2024 | arXiv 预印本 | [AmpAgent: An LLM-based Multi-Agent System for Multi-stage Amplifier Schematic Design](https://arxiv.org/abs/2409.14739) | 多级放大器原理图设计 | 2026-08-12 |
| 2025 | arXiv 预印本 | [JARVIS: A Multi-Agent Code Assistant for High-Quality EDA Script Generation](https://arxiv.org/abs/2505.14978) | EDA 脚本生成 | 2026-08-12 |
| 2024 | arXiv 预印本 | [Agentic-HLS: An Agentic Reasoning Based High-Level Synthesis System Using Large Language Models](https://arxiv.org/abs/2412.01604) | HLS 代码与指令生成 | 2026-08-12 |
| 2024 | arXiv 预印本 | [EDA-Aware RTL Generation with Large Language Models](https://arxiv.org/abs/2412.04485) | 结合综合反馈的 RTL 生成 | 2026-08-12 |
| 2024 | arXiv 预印本 | [Automatically Improving LLM-based Verilog Generation using EDA Tool Feedback](https://arxiv.org/abs/2411.11856) | 工具反馈驱动的 Verilog 修复 | 2026-08-12 |
| 2024 | arXiv 预印本 | [IICPilot: An Intelligent Integrated Circuit Backend Design Framework Using Open EDA](https://arxiv.org/abs/2407.12576) | 芯片后端设计自动化 | 2026-08-12 |
| 2024 | arXiv 预印本 | [Ask-EDA: A Design Assistant Empowered by LLM, Hybrid RAG and Abbreviation De-hallucination](https://arxiv.org/abs/2406.06575) | EDA 设计助手 | 2026-08-12 |
| 2023 | arXiv 预印本 | [ChatEDA: A Large Language Model Powered Autonomous Agent for EDA](https://arxiv.org/abs/2308.10204) | 自主 EDA 助手 | 2026-08-12 |

### 开源项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [Cherry Blossom](https://github.com/cherryblossomhq/pcb-editor) | AI 原生 PCB 设计编辑器，内置 Claude Code / Codex / Gemini CLI，支持 KiCad/Altium/EAGLE 导入与 Gerber/STEP 导出 | AGPL-3.0-or-later | 2027-01-02 |
| [hardware-agent-kit](https://github.com/gabrielfrasantos/hardware-agent-kit) | KiCad 10 的中立硬件规则、智能体与技能集，覆盖原理图即代码、布局布线、设计评审 | MIT | 2027-01-02 |
| [Kelvin](https://github.com/hridaya423/kelvin) | Rust 编写的 KiCad 10 兼容 PCB 设计套件，内置自动布线器与面向智能体的 MCP 服务器 | GPL-3.0-or-later | 2027-01-02 |
| [Micius-Flash](https://github.com/Zhiman-BJ/Micius-Flash) | 27B 工程多模态大模型，开放推理代码与 SemiBench、半导体智能体、PCB 智能体三套评测集 | Apache-2.0（代码；权重受限） | 2026-12-04 |
| [pcb-layout-llm](https://github.com/Ssbullock/pcb-layout-llm) | 微调 Qwen2.5-Coder-32B LoRA（SFT + GRPO），用于 KiCad PCB 架构规划、布线策略生成与 23 板盲测基准 | 无许可证 | 2026-11-24 |
| [Copper](https://github.com/claynicholson/copper-kicad-mcp) | 31 个 KiCad MCP 工具：原理图、元件、布线、ERC/DRC 与制造文件导出 | MIT | 2026-11-21 |
| [Copperhead](https://github.com/copperheadhq/copperhead) | 规格与验证双门禁的 KiCad PCB 设计、文档与 ERC/DRC 智能体 | Apache-2.0 | 2026-11-21 |
| [KiCad Happy](https://github.com/aklofas/kicad-happy) | KiCad 原理图/PCB 审查、EMC、SPICE、选型与制造准备的技能与分析器 | MIT | 2026-11-21 |
| [Backplane](https://github.com/BackplaneWorks/Backplane) | 智能体硬件开发工作台，带 KiCad/FreeCAD 查看器与供智能体编辑的 KiCad IPC API | MIT | 2026-11-04 |
| [BEHAVE](https://github.com/joel-wu/BEHAVE) | RTL 与行为模型联合设计、验证与自改进智能体，带可执行仿真器 | 无许可证 | 2026-11-04 |
| [PCBWorld](https://github.com/LGAI-Research/PCBWorld) | 基于 KiCad 引擎、带 DRC 反馈的 RL 与 LLM 智能体 PCB 布线环境 | BSD-3-Clause（引擎为 GPLv3） | 2026-10-09 |
| [CircuitLM](https://github.com/Khandakar227/circuitlm) | 多智能体自然语言到电路原理图生成 | MIT | 2026-08-12 |
| [KiCad MCP](https://github.com/lamaalrajih/kicad-mcp) | 让智能体访问 KiCad 原理图、PCB、封装及设计检查 | MIT | 2026-08-12 |
| [ALIGN](https://github.com/ALIGN-analoglayout/ALIGN-public) | 模拟电路原理图到版图自动化 | BSD-3-Clause | 2026-08-11 |
| [DeepPCB KiCad plugin](https://github.com/instadeepai/deeppcb-kicad-plugin) | KiCad 中的 AI 辅助 PCB 布局工作流 | Apache-2.0 | 2026-08-11 |
| [DREAMPlace](https://github.com/limbo018/DREAMPlace) | GPU 加速的布局优化 | BSD-3-Clause | 2026-08-11 |
| [KiCad](https://github.com/KiCad/kicad-source-mirror) | 原理图、PCB 布局、DRC 与 3D 检查基础平台 | GPL-3.0 | 2026-08-11 |
| [KiCad Copilot](https://github.com/biosshot/kicad-copilot) | KiCad 项目的大模型助手 | MIT | 2026-08-11 |
| [MAGICAL](https://github.com/magical-eda/MAGICAL) | 机器学习辅助模拟版图设计 | BSD-3-Clause | 2026-08-11 |
| [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) | 自动化 RTL 到 GDS 流程 | Apache-2.0 | 2026-08-11 |
| [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) | 布局、布线、时序与物理设计自动化 | BSD-3-Clause | 2026-08-11 |
| [PCBFlow](https://github.com/NijoP/pcbflow) | 程序化 PCB 生成与布局 | MIT | 2026-08-11 |
| [SchGen](https://github.com/microsoft/SchGen) | 基于语义代码表示的 PCB 原理图生成 | MIT | 2026-08-11 |

### 智能体工具链组件

| 项目 | 智能体中的作用 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [eda-agent](https://github.com/salitronic/eda-agent) | 智能体控制 Altium、KiCad 和 EasyEDA Pro，完成原理图/PCB 编辑、审查、审核、布局与拼板 | MCP / EDA API | Apache-2.0 | 2026-08-12 |
| [freerouting](https://github.com/freerouting/freerouting) | 面向 DSN/SES 电路板流程的 PCB 自动布线后端 | CLI / GUI | GPL-3.0 | 2026-08-12 |
| [KLayout](https://github.com/KLayout/klayout) | 可脚本化的 GDS/OASIS 版图查看、编辑、DRC 与提取 | Python / Ruby / GUI | GPL-3.0 | 2026-08-12 |
| [LibrePCB](https://github.com/LibrePCB/LibrePCB) | 原理图、PCB 布局、库管理与制造文件导出 | GUI / CLI | GPL-3.0 | 2026-08-12 |
| [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) | 为芯片设计智能体提供静态时序分析和报告反馈 | Tcl / CLI | GPL-3.0 | 2026-08-12 |
| [SKiDL](https://github.com/devbisme/skidl) | 程序化生成电路和网表，并执行电气规则检查 | Python | MIT | 2026-08-12 |

### 许可证不明确的数据集与代码

- [CircuitNet](https://circuitnet.github.io/)：用于拥塞、时序、功耗和 IR 压降
  预测的 EDA 数据集。仓库当前未提供标准软件许可证，复用前请核实条款。
- [PCBSchemaGen](https://github.com/Sthyao/PCBSchemaGen)：2026 年原理图生成
  论文的研究代码，当前未发现明确的仓库许可证。
- [Pro-CAD](https://github.com/BoYuanVisionary/Pro-CAD)：主动澄清需求并生成
  CAD 的官方代码，当前未发现明确的仓库许可证。

### 商业 EDA 进展信号

以下专有系统仅用于观察产业落地，不属于开源推荐；厂商能力声明仍需独立验证。

| 产品 | 工程流程 | 状态 | 收录日期 |
|:---|:---|:---:| :---: |
| [Knit](https://knitpcb.com/) | 在 Altium Designer 与 Cadence Allegro 中由工程师主导的 PCB 元器件布局与布线 | 可申请免费试用 | 2026-12-17 |
| [Cadence AuraStack AI Super Agent](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis/aurastack-ai-super-agent.html) | PCB 与先进封装的规划、约束、实现、DFM 及多物理场编排 | 已发布预告 | 2026-08-12 |
| [Siemens Fuse EDA AI Agent](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/) | 半导体、3D-IC 和 PCB 的设计、验证与签核流程 | 生产可用 | 2026-08-12 |
| [Synopsys AgentEngineer](https://www.synopsys.com/ai/agentic-ai.html) | RTL、lint、测试平台与验证流程 | 生产可用 | 2026-08-12 |

## 结构与 CAD 工程

本节覆盖生成式 CAD、拓扑与壁厚感知设计、载荷与应力预测、有限元代理模型、
物理信息仿真，以及工程图和 BIM 审查。

### 智能体 CAD 与结构设计论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [AIDA automates multi-part CAD assembly geometric design from open-ended functional intent](https://arxiv.org/abs/2612.33261) | 监督者-专家多智能体框架，从开放式功能意图生成多零件 CAD 装配 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](https://arxiv.org/abs/2612.39734) | 1,104 任务 3D 代码生成基准与智能体工作流 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Agentic System for Auditable Geometry Repair, Defeaturing, and Mesh Generation for Finite Element Analysis](https://arxiv.org/abs/2612.40126) | Geo2FEA 智能体完成可审计的 CAD 几何修复、去特征与有限元网格生成 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444) | 以工程师工作流为动作空间，配套文本到零件、三视图重建与运动学装配生成基准 | 2026-12-04 |
| 2026 | arXiv 预印本 | [Controllable CAD Generation and Interactive Editing of Fluid Rotors](https://arxiv.org/abs/2611.33617) | VaneCraft 智能体框架，实现流体转子 CAD 的可控生成、反演恢复与交互式参数编辑 | 2026-12-04 |
| 2026 | arXiv 预印本 | [AI agents can redesign engineering parts with more than a thousand CAD parameters and nonlinear simulations](https://arxiv.org/abs/2611.26003) | 1650 个 CAD 参数的仿真驱动零件重设计 | 2026-11-21 |
| 2026 | arXiv 预印本 | [Can It Actually Work? Synthesizing Functional CAD Mechanisms](https://arxiv.org/abs/2610.26861) | 仿真验证的功能性 CAD 机构综合 | 2026-11-04 |
| 2026 | arXiv 预印本 | [Vision2CAD: A Visual Agent Harness for Explicit Geometry Referencing and Localization in Parametric CAD Modeling](https://arxiv.org/abs/2609.22688) | 参数化 CAD 建模的视觉智能体框架 | 2026-10-09 |
| 2026 | arXiv 预印本 | [RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation](https://arxiv.org/abs/2608.05714) | 状态感知的 CAD 修复 | 2026-08-12 |
| 2026 | arXiv 预印本 | [TraceCAD: Trace-Guided Repair for Agentic CAD Generation](https://arxiv.org/abs/2608.03062) | 执行轨迹驱动的 CAD 修复 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CADIR: A Cross-Backend Editable Intermediate Representation for Agentic CAD Generation](https://arxiv.org/abs/2608.00891) | 跨 CAD 后端生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [ArtisanCAD: An Industrial-Level CAD Agent with Expert-Grounded Knowledge Distillation](https://arxiv.org/abs/2607.05750) | 工业级 CAD 智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [ASSEMCAD: Production-Ready CAD Assembly Generation from Natural Language](https://arxiv.org/abs/2607.05123) | 带配合约束的装配体生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [AgentsCAD: Automated Design for Manufacturing of FDM Parts via Multi-Agent LLM Reasoning and Geometric Feature Recognition](https://arxiv.org/abs/2607.02448) | 面向增材制造的设计 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Embodied CAD: Solver-Grounded LLM Agents for Parametric B-Rep Assembly Modeling](https://arxiv.org/abs/2606.31252) | 参数化装配建模 | 2026-08-12 |
| 2026 | arXiv 预印本 | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368) | CAD 生成与编辑 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Physics-in-the-Loop: A Hybrid Agentic Architecture for Validated CAD Engineering Design](https://arxiv.org/abs/2605.19717) | 物理验证的 CAD 设计 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Self-Improving CAD Generation Agents with Finite Element Analysis as Feedback](https://arxiv.org/abs/2605.17448) | 有限元反馈闭环 CAD 优化 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Zero-to-CAD: Agentic Synthesis of Interpretable CAD Programs at Million-Scale Without Real Data](https://arxiv.org/abs/2604.24479) | 大规模 CAD 程序合成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation](https://arxiv.org/abs/2604.10992) | 可动装配体设计 | 2026-08-12 |
| 2026 | arXiv 预印本 | [TOOLCAD: Exploring Tool-Using Large Language Models in Text-to-CAD Generation with Reinforcement Learning](https://arxiv.org/abs/2604.07960) | 工具增强的文本到 CAD 智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation](https://arxiv.org/abs/2603.26512) | 几何验证的 CAD 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation](https://arxiv.org/abs/2602.03045) | 交互式需求澄清 | 2026-08-12 |
| 2025 | arXiv 预印本 | [CADDesigner: Conceptual CAD Model Generation with a General-Purpose Agent](https://arxiv.org/abs/2508.01031) | 概念 CAD 生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [cadrille: Multi-modal CAD Reconstruction with Reinforcement Learning](https://arxiv.org/abs/2505.22914) | 从图像、点云和文本重建 CAD | 2026-08-12 |
| 2025 | arXiv 预印本 | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://arxiv.org/abs/2505.04481) | 参数化 CAD 命令生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417) | 协同 CAD 设计 | 2026-08-12 |
| 2024 | arXiv 预印本 | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.13810) | 通用 CAD 任务助手 | 2026-08-12 |
| 2024 | arXiv 预印本 | [Text2CAD: Generating Sequential CAD Models from Beginner-to-Expert Level Text Prompts](https://arxiv.org/abs/2409.17106) | 文本到参数化 CAD 生成 | 2026-08-12 |

### 其他 CAD 装配智能体与表示

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [Nova3D: Code-Native Generation of Programmable 3D Assets](https://arxiv.org/abs/2607.22738) | 带装配树和关节的代码原生资产 | 2026-09-02 |
| 2026 | arXiv 预印本 | [Agent-Aided Design for Dynamic CAD Models](https://arxiv.org/abs/2604.15184) | 求解器与视觉反馈驱动的动态装配生成 | 2026-09-02 |
| 2026 | arXiv 预印本 | [PR-CAD: Progressive Refinement for Unified Controllable and Faithful Text-to-CAD Generation with Large Language Models](https://arxiv.org/abs/2604.19773) | 统一的 CAD 生成与编辑智能体 | 2026-09-02 |
| 2026 | arXiv 预印本 | [Shape of Thought: Progressive Object Assembly via Visual Chain-of-Thought](https://arxiv.org/abs/2601.21081) | 渐进式零件级装配推理 | 2026-09-02 |
| 2025 | arXiv 预印本 | [HistCAD: A Constraint-Aware Parametric History-Based CAD Representation, Dataset, and Benchmark with Industrial Complexity](https://arxiv.org/abs/2602.19171) | 约束感知的参数化历史表示 | 2026-09-02 |
| 2023 | arXiv 预印本 | [What's in a Name? Evaluating Assembly-Part Semantic Knowledge in Language Models through User-Provided Names in CAD Files](https://arxiv.org/abs/2304.14275) | 装配-零件语义检索与推理 | 2026-09-02 |

### CAD 装配生成、规划与关节推理

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | Journal of Intelligent Manufacturing | [A Cognitive Behavior Based Autonomous and Integrated CAD Assembly Path Planning Method for Precision Products](https://doi.org/10.1007/s10845-026-02811-9) | 装配路径规划 | 2026-09-02 |
| 2026 | Applied Soft Computing | [Intelligent Generation and Reasoning Method for Aviation Assembly Knowledge Graph Based on Joint Knowledge Embedding Learning](https://doi.org/10.1016/j.asoc.2025.114140) | 装配知识图谱生成与推理 | 2026-09-02 |
| 2024 | IEEE CASE | [CAD-Informed Uncertainty-Aware Sequence and Motion Planning for Robotic Assembly](https://doi.org/10.1109/CASE59546.2024.10711666) | CAD 感知的装配序列与运动规划 | 2026-09-02 |
| 2024 | Computer-Aided Design and Applications | [Liaison-Based Enriched CAD Model Representation for Assembly Tasks](https://doi.org/10.14733/cadaps.2024.1045-1062) | 装配图与连接关系表示 | 2026-09-02 |
| 2024 | CAD'24 | [Effective GA Operator for Product Assembly Sequence Planning](https://doi.org/10.14733/cadaps.2024.713-728) | 装配序列规划 | 2026-09-02 |
| 2024 | IHCIT | [Research on Automatic Generation of Assembly Process Based on Graph Embedding](https://doi.org/10.1117/12.3049686) | 装配过程图生成 | 2026-09-02 |

### CAD 零件检索与接口检测

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | Computers & Graphics | [SLOT-GNN: A Hierarchical Graph Neural Network for Missing Part Retrieval in CAD Assemblies](https://doi.org/10.1016/j.cag.2026.104686) | 装配体缺失零件检索 | 2026-09-02 |
| 2025 | Journal of Computational Design and Engineering | [CADCL: Reconstruct Parametric CAD Models from B-Rep via Contrastive Learning](https://doi.org/10.1093/jcde/qwaf102) | B-Rep 检索与参数化重建 | 2026-09-02 |
| 2025 | Journal of WSCG | [CAD-RAG: A Multi-Modal Retrieval Augmented Framework for User Editable 3D CAD Model Generation](https://doi.org/10.24132/jwscg.2025-11) | 检索增强 CAD 生成 | 2026-09-02 |
| 2024 | International Conference on Multimedia Retrieval | [Parametric CAD Primitive Retrieval via Multi-Modal Fusion and Deep Hashing](https://doi.org/10.1145/3652583.3658041) | 参数化基元检索 | 2026-09-02 |
| 2024 | International Journal of Advanced Manufacturing Technology | [Retrieval of CAD Part Models Complying with Design Specification Using a Relational Design Rule-Embedded BOM](https://doi.org/10.1007/s00170-024-13990-1) | 规格约束的零件检索 | 2026-09-02 |
| 2024 | International Journal of Computer Integrated Manufacturing | [A Review and Assessment of 3D CAD Model Retrieval in Machine-Part Design](https://doi.org/10.1080/0951192X.2024.2382196) | CAD 检索综述 | 2026-09-02 |

### 参数化 CAD 生成与重建论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [CADre: Agentic CAD Reverse Engineering via Programmatic Geometry Inspection](https://arxiv.org/abs/2612.41858) | 多智能体框架通过程序化几何查询与渲染实现 CAD 逆向工程 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts](https://arxiv.org/abs/2612.40423) | JunctionAgent 为部分扫描薄壁零件的编码智能体提供接合部几何证据 | 2027-01-02 |
| 2026 | arXiv 预印本 | [BrepRevise: Agentic Mesh-to-B-rep Reconstruction via 3D Feedback-Guided Surface Instance Refinement](https://arxiv.org/abs/2612.26389) | 三维反馈引导的智能体网格到 B-rep 重建与曲面实例精化 | 2027-01-02 |
| 2026 | arXiv 预印本 | [CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation](https://arxiv.org/abs/2611.37262) | 可执行配方数据引擎，生成 B-Rep 零件、图纸、标注与装配并进行确定性评估 | 2026-12-04 |
| 2026 | arXiv 预印本 | [CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference](https://arxiv.org/abs/2611.22563) | 本地运行的视觉语言智能体，借助几何测量工具从网格重建可编辑的 CadQuery 或 FreeCAD 程序 | 2026-12-04 |
| 2026 | arXiv 预印本 | [CADFather: Autonomous CAD Reconstruction through Coordinated Tool Use](https://arxiv.org/abs/2610.09127) | 多工具协同的网格到参数化 CAD 重建 | 2026-11-21 |
| 2026 | arXiv 预印本 | [Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning](https://arxiv.org/abs/2610.15681) | 草图与文本到参数化 CAD 代码 | 2026-11-04 |
| 2026 | arXiv 预印本 | [VisCAD: A Foundation Model Suite with Multimodal Industrial CAD Intelligence](https://arxiv.org/abs/2609.03811) | 工业级零件与装配体 CAD 生成 | 2026-10-09 |
| 2026 | arXiv 预印本 | [CADENA: Stepwise CAD Reverse Engineering](https://arxiv.org/abs/2608.00799) | 从网格逐步重建参数化 CAD | 2026-08-12 |
| 2026 | arXiv 预印本 | [HierCAD: Hierarchical Text-to-CAD Design via Structure Alignment and Parameter Grounding](https://arxiv.org/abs/2607.11339) | 层次化文本到 CAD 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [SOV-CAD: Stepwise Orthographic Views Guided CAD Modeling Sequence Reconstruction](https://arxiv.org/abs/2607.04119) | 从正交视图重建 CAD 建模序列 | 2026-08-12 |
| 2026 | arXiv 预印本 | [UniCAD: A Unified Benchmark and Universal Model for Multi-Modal Multi-Task CAD](https://arxiv.org/abs/2606.05058) | 多模态 CAD 生成与理解 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization](https://arxiv.org/abs/2605.01171) | 从网格恢复可编辑 CAD 程序 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CADReasoner: Iterative Program Editing for CAD Reverse Engineering](https://arxiv.org/abs/2603.29847) | 迭代式 CAD 程序重建与修复 | 2026-08-12 |
| 2026 | arXiv 预印本 | [GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback](https://arxiv.org/abs/2603.27448) | 几何反馈驱动的图像到 CAD 合成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding](https://arxiv.org/abs/2603.11831) | 基于 B-Rep 基元接地的文本到 CAD 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [DreamCAD: Scaling Multi-modal CAD Generation using Differentiable Parametric Surfaces](https://arxiv.org/abs/2603.05607) | 从多模态输入生成可编辑 B-Rep | 2026-08-12 |
| 2026 | arXiv 预印本 | [STEP-LLM: Generating CAD STEP Models from Natural Language with Large Language Models](https://arxiv.org/abs/2601.12641) | 自然语言到 STEP 模型生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [From Intent to Execution: Multimodal Chain-of-Thought Reinforcement Learning for Precise CAD Code Generation](https://arxiv.org/abs/2508.10118) | 精确的多模态 CAD 代码生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://arxiv.org/abs/2505.14646) | 图像到 CAD 代码生成 | 2026-08-12 |
| 2025 | arXiv 预印本 | [Text-to-CadQuery: A New Paradigm for CAD Generation with Scalable Large Model Capabilities](https://arxiv.org/abs/2505.06507) | 文本到 CadQuery 程序生成 | 2026-08-12 |
| 2024 | arXiv 预印本 | [TransCAD: A Hierarchical Transformer for CAD Sequence Inference from Point Clouds](https://arxiv.org/abs/2407.12702) | 点云到 CAD 序列重建 | 2026-08-12 |
| 2021 | arXiv 预印本 | [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://arxiv.org/abs/2105.09492) | CAD 命令序列生成基线 | 2026-08-12 |

### 参数化 CAD 智能体、VLM 与工具增强生成

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | AAAI | [ReCAD: Reinforcement Learning Enhanced Parametric CAD Model Generation with Vision-Language Models](https://doi.org/10.1609/aaai.v40i8.37544) | 强化学习增强的参数化 CAD 生成 | 2026-09-02 |
| 2026 | CAD'26 | [Iterative Generation of Feature-Based CAD Models Using an LLM with Domain-Specific Constraints](https://doi.org/10.14733/cadconfp.2026.7-13) | 约束感知的特征树生成 | 2026-09-02 |
| 2026 | CAD'26 | [Vision-Language Assisted CAD Querying: ROI Localization and Iterative Program Synthesis for Feature Recognition](https://doi.org/10.14733/cadconfp.2026.100-105) | VLM CAD 特征查询 | 2026-09-02 |
| 2026 | Journal of Mechanical Design | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/1.4071305) | 开源 VLM CAD 代码生成 | 2026-09-02 |
| 2025 | ICCV | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://doi.org/10.1109/ICCV51701.2025.00684) | 工具调用型 CAD VLM | 2026-09-02 |
| 2025 | CVPR | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://doi.org/10.1109/CVPR52734.2025.01730) | 大模型参数化模型生成 | 2026-09-02 |
| 2025 | Computer-Aided Design | [CADInstruct: A Multimodal Dataset for Natural Language-Guided CAD Program Synthesis](https://doi.org/10.1016/j.cad.2025.103926) | CAD 程序综合数据集 | 2026-09-02 |
| 2025 | DAC | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/DETC2025-169758) | 视觉语言 CAD 代码生成 | 2026-09-02 |
| 2025 | MODELSWARD | [Iterative Diagnosis-Driven Augmented Generation (IDDAG) for Programmatic 3D CAD](https://doi.org/10.5220/0013443500003896) | 执行诊断驱动的 CAD 修复 | 2026-09-02 |

### CAD 约束求解、程序综合与 B-Rep 学习

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | Discover Artificial Intelligence | [Heterogeneous Multi-Expert Collaborative Reinforcement Learning for Automated CAD Program Synthesis from Engineering Drawings](https://doi.org/10.1007/s44163-026-01731-0) | 工程图到 CAD 程序综合 | 2026-09-02 |
| 2026 | Procedia CIRP | [Automatic Reverse Engineering of Parametric CAD Models from Multi-View 2D Projections Using Deep Learning](https://doi.org/10.1016/j.procir.2026.05.223) | 多视图参数化重建 | 2026-09-02 |
| 2026 | CAD'26 | [Design and Implementation of a Transparent Geometric Constraint Solver](https://doi.org/10.14733/cadconfp.2026.39-43) | 几何约束求解 | 2026-09-02 |
| 2025 | Computer-Aided Design and Applications | [Graph Constructive Geometric Constraint Solving: Challenges and Machine Learning](https://doi.org/10.14733/cadaps.2025.995-1006) | 机器学习辅助约束求解 | 2026-09-02 |
| 2024 | CVPR | [CAD-SIGNet: CAD Language Inference from Point Clouds Using Layer-Wise Sketch Instance Guided Attention](https://doi.org/10.1109/CVPR52733.2024.00451) | 点云到 CAD 语言推理 | 2026-09-02 |
| 2023 | IJCAI | [CADParser: A Learning Approach of Sequence Modeling for B-Rep CAD](https://doi.org/10.24963/ijcai.2023/200) | B-Rep 序列建模 | 2026-09-02 |
| 2023 | CAD'23 | [A Procedure for Identifying Planes and Axes of Symmetry Candidates in B-rep CAD Models](https://doi.org/10.14733/cadconfp.2023.297-301) | B-Rep 特征与对称性检测 | 2026-09-02 |
| 2022 | CAD'22 | [Computer-Aided Detection of Exact Reflection and Axisymmetry in B-rep CAD Models](https://doi.org/10.14733/cadconfp.2022.251-256) | B-Rep 接口与对称性分析 | 2026-09-02 |

### 拓扑优化与结构设计论文

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv | [Developing Large Language Model for BIM-based Design with Domain Knowledge](https://arxiv.org/abs/2602.20812) | BIM 设计助手 | 2026-08-11 |
| 2025 | arXiv | [Optimize Any Topology: A Foundation Model for Shape- and Resolution-Agnostic Topology Optimization](https://arxiv.org/abs/2510.23667) | 拓扑优化基础模型 | 2026-08-11 |
| 2025 | arXiv | [Generative Topology Optimization: Exploring Diverse Solutions in Engineering Design](https://arxiv.org/abs/2502.13174) | 多样化生成式设计 | 2026-08-11 |
| 2025 | NeurIPS | [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://arxiv.org/abs/2505.21877) | 参数化 CAD 生成 | 2026-08-11 |
| 2024 | arXiv | [Structural Design Through Reinforcement Learning](https://arxiv.org/abs/2407.07288) | 结构构件与布局设计 | 2026-08-11 |
| 2024 | arXiv | [Multi-scale Topology Optimization using Neural Networks](https://arxiv.org/abs/2404.08708) | 多尺度拓扑优化 | 2026-08-11 |
| 2024 | arXiv | [A Dual Physics-Informed Neural Network for Topology Optimization](https://arxiv.org/abs/2410.14342) | 物理约束拓扑优化 | 2026-08-11 |
| 2024 | arXiv | [NITO: Neural Implicit Fields for Resolution-free Topology Optimization](https://arxiv.org/abs/2402.05073) | 分辨率无关拓扑优化 | 2026-08-11 |
| 2023 | FEAD | [A Finite-Element-Informed Neural Network for Parametric Simulation in Structural Mechanics](https://doi.org/10.1016/j.finel.2022.103904) | 载荷与响应代理模型 | 2026-08-11 |
| 2023 | NeurIPS Workshop | [TopologyGAN: Topology Optimization Using Generative Adversarial Networks](https://arxiv.org/abs/2003.04685) | 生成式拓扑优化 | 2026-08-11 |
| 2022 | SMO | [Deep Learning Accelerated Topology Optimization with Inherent Control of Image Quality](https://doi.org/10.1007/s00158-022-03433-4) | 快速拓扑生成 | 2026-08-11 |
| 2022 | SMO | [Accelerated Topology Optimization Design of 3D Structures Based on Deep Learning](https://doi.org/10.1007/s00158-022-03194-0) | 三维结构设计 | 2026-08-11 |
| 2021 | Nature Machine Intelligence | [Learning Nonlinear Operators via DeepONet](https://doi.org/10.1038/s42256-021-00302-5) | 仿真代理与算子学习 | 2026-08-11 |

### CAE 与仿真智能体论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing](https://arxiv.org/abs/2602.17607) | 从自然语言描述出发，自动设计、实现并验证经典数值 PDE 求解器 | 2026-11-19 |
| 2026 | arXiv 预印本 | [What Do CAE Simulation Agents Really Need Beyond a Generic Harness?](https://arxiv.org/abs/2609.03718) | FoamBench 上单智能体 CAE 框架消融 | 2026-10-09 |
| 2025 | arXiv 预印本 | [Foam-Agent 2.0: An End-to-End Composable Multi-Agent Framework for Automating CFD Simulation in OpenFOAM](https://arxiv.org/abs/2509.18178) | 可组合的 OpenFOAM 工作流自动化 | 2026-08-12 |
| 2025 | arXiv 预印本 | [CFDagent: A Language-Guided, Zero-Shot Multi-Agent System for Complex Flow Simulation](https://arxiv.org/abs/2507.23693) | 自主生成并执行 CFD 算例 | 2026-08-12 |
| 2025 | arXiv 预印本 | [ChatCFD: An LLM-Driven Agent for End-to-End CFD Automation with Structured Knowledge and Reasoning](https://arxiv.org/abs/2506.02019) | 端到端 CFD 工作流 | 2026-08-12 |
| 2025 | arXiv 预印本 | [OpenFOAMGPT: a RAG-Augmented LLM Agent for OpenFOAM-Based Computational Fluid Dynamics](https://arxiv.org/abs/2501.06327) | OpenFOAM 知识与算例辅助 | 2026-08-12 |
| 2024 | arXiv 预印本 | [MetaOpenFOAM: an LLM-based multi-agent framework for CFD](https://arxiv.org/abs/2407.21320) | 多智能体 OpenFOAM 工作流 | 2026-08-12 |

### CAE 求解器与反馈闭环论文

以下论文介绍可作为结构工程智能体执行和校验后端的近期确定性求解能力。

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2024 | IJHPCA | [High-Performance Finite Elements with MFEM](https://doi.org/10.1177/10943420241261981) | 可扩展有限元执行后端 | 2026-08-12 |
| 2023 | CMC | [Fundamental Study on Fracture Analysis of Concrete Materials Using OpenRadioss](https://doi.org/10.1299/jsmecmd.2023.36.OS-0601) | OpenRadioss 混凝土断裂仿真 | 2026-08-12 |
| 2022 | IJHPCA | [Matrix-Free Approaches for GPU Acceleration of a High-Order Finite Element Hydrodynamics Application Using MFEM, Umpire, and RAJA](https://doi.org/10.1177/10943420221100262) | GPU 加速的仿真反馈 | 2026-08-12 |
| 2021 | CAMWA | [MFEM: A Modular Finite Element Methods Library](https://doi.org/10.1016/j.camwa.2020.06.009) | 模块化结构与多物理场求解 | 2026-08-12 |

### CAD 基准与能力边界

| 年份 | 期刊/来源 | 基准 | 测试内容 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332) | 130 个专业 CAD 工作流任务，覆盖机械、建筑、电路与 PCB 等五领域 | 2027-01-02 |
| 2026 | arXiv 预印本 | [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526) | 原生 CAD 基准，以可机检设计需求与智能体评估覆盖文本到 CAD、图纸到 CAD 与同族修改 | 2026-12-04 |
| 2026 | arXiv 预印本 | [CivilCADBench: Benchmarking Multimodal LLMs for Understanding, Reconstructing, and Designing Civil Engineering Drawing Sets](https://arxiv.org/abs/2611.28853) | 基于真实基础设施图纸集，评测多模态理解、可编辑 CAD 重建与土木工程设计 | 2026-12-04 |
| 2026 | arXiv 预印本 | [Done Is Not Correct: Measuring Silent Failures and Self-Verification Calibration When LLM Agents Take CAD Actions](https://arxiv.org/abs/2611.10063) | CAD 操作静默失败与声明校准基准 | 2026-11-17 |
| 2026 | arXiv 预印本 | [Assessing the CAD Capabilities of General-Purpose AI Models: A Case Study of GPT-6 Astra](https://arxiv.org/abs/2610.24451) | 通用 AI 在 CAD 理解、生成、编辑与评估上的实测 | 2026-11-04 |
| 2026 | arXiv 预印本 | [LMBuild: Evaluating LLM Agents for Generating Buildable and Functional Structures](https://arxiv.org/abs/2610.04292) | 可建造且可功能的装配结构生成评测 | 2026-11-04 |
| 2026 | arXiv 预印本 | [CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design](https://arxiv.org/abs/2609.16251) | 长时程 FreeCAD 计算机操作与可执行工程检查 | 2026-10-09 |
| 2026 | arXiv 预印本 | [Text2CAD-Bench: A Benchmark for LLM-based Text-to-Parametric CAD Generation](https://arxiv.org/abs/2605.18430) | 从简单零件到复杂拓扑的文本到 CAD 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [MUSE: Benchmarking Manufacturable, Functional, and Assemblable Text-to-CAD Generation](https://arxiv.org/abs/2605.28579) | 生成 B-Rep 零件的可制造性、功能性与可装配性 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CADBench: A Multimodal Benchmark for AI-Assisted CAD Program Generation](https://arxiv.org/abs/2605.10873) | 随几何复杂度提升的 CAD 程序生成能力 | 2026-08-12 |
| 2026 | arXiv 预印本 | [BenchCAD: A Comprehensive, Industry-Standard Benchmark for Programmatic CAD](https://arxiv.org/abs/2605.10865) | 工业风格 CAD 程序的可执行性与参数结构 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Text-to-CAD Evaluation with CADTests](https://arxiv.org/abs/2605.07807) | 直接在生成几何体上测试功能需求 | 2026-08-12 |

工程 CAD 不能只看视觉相似度，还应评估执行成功率、可编辑特征历史、约束、装配、
可制造性，以及进入下游分析后的行为。

### 智能体 CAD 项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [CAD/CAE Copilot](https://github.com/armpro24-blip/cad-cae-copilot) | 本地 MCP 服务器与工作台，支持 build123d/OpenCASCADE 建模、CalculiX 有限元与工程报告 | MIT | 2027-01-02 |
| [CADMAGEDDON](https://github.com/kulibinai/cadmageddon) | 本地视觉语言智能体，借助几何拟合工具从网格重建可编辑 CadQuery 或 FreeCAD 程序 | MIT | 2026-12-04 |
| [new-acad](https://github.com/Jjo37/new-acad) | AutoCAD / Civil 3D 内置 AI 助手，提供 274 个 MCP 工具与 420 个插件方法，覆盖曲面、路线、廊道与管网 | MIT | 2026-12-04 |
| [SolidWorks GPT Plugin](https://github.com/Erfouni/solidworks-GPT-plugin) | 用于 SolidWorks 设计的 Codex 智能体技能：建模前确认单位、公差和设计规则，交付前进行重建、质量和包围盒验证 | MIT | 2026-10-04 |
| [AgentSCAD](https://github.com/Kevoyuan/AgentSCAD) | 生成和修复 OpenSCAD 模型，并执行几何与可制造性验证 | MIT | 2026-08-12 |
| [CADAM](https://github.com/Adam-CAD/CADAM) | 将文本或图像转换为可编辑的参数化 OpenSCAD、STL 和 DXF 工件 | GPL-3.0 | 2026-08-12 |
| [CAD Skills](https://github.com/earthtojake/text-to-cad) | 用于生成、检查、修改和验证 CAD/CAE/CAM 工件的智能体技能 | MIT | 2026-08-12 |
| [FreeCAD AI](https://github.com/ghbalf/freecad-ai) | 通过 Python 生成原生几何的对话式 FreeCAD 工作台 | LGPL-2.1 | 2026-08-12 |

### Creo 自动化与装配工具链

| 项目 | 智能体作用 | 接口 | 许可证/状态 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [CREOSON](https://github.com/SimplifiedLogic/creoson) | 通过远程 JSON 自动操作 Creo 零件、装配、参数、特征、工程图、BOM 和导出 | JSON / HTTP | MIT | 2026-09-02 |
| [creopyson](https://github.com/Zepmanbc/creopyson) | CREOSON 的 Python 客户端，适合编写 Creo 批处理流水线 | Python | MIT | 2026-09-02 |
| [creo-mcp](https://github.com/yangkunyi/creo-mcp) | 通过 MCP 打开 STEP、执行 Creo 侧 Python 并查询工程知识 | MCP / Python | MIT，alpha | 2026-09-02 |
| Pro/TOOLKIT | 用于特征创建、装配约束和模型自动化的 Creo C/C++ 深度 API | C/C++ API | PTC 专有 SDK | 2026-08-11 |
| J-Link / OTK Java | 自动操作 Creo 组件、约束、参数、工程图和 BOM | Java API | PTC 专有 SDK | 2026-08-11 |
| PTC Pro/BATCH (`ptcdbatch`) | 无头执行 Creo 批量转换、再生和导出脚本 | CLI / `.dxc` | PTC 专有工具 | 2026-08-11 |
| Pro/PROGRAM | 面向固定 Creo 流程的文本参数化再生 | Creo 文本程序 | Creo 专有功能 | 2026-08-11 |
| Windchill WCLI | 操作 Windchill 管理的 Creo 对象与工作区 | CLI | PTC 专有工具 | 2026-08-11 |

### 开源几何内核与装配求解器

| 项目 | 智能体作用 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [Open CASCADE Technology](https://github.com/Open-Cascade-SAS/OCCT) | 工业级 B-Rep 内核，支持 STEP、布尔干涉、间隙、包围盒和特征分析 | C++ | LGPL-2.1 | 2026-09-02 |
| [pythonocc-core](https://github.com/tpaviot/pythonocc-core) | Open CASCADE 的 Python 封装，可构建无头几何校验和测量服务 | Python | LGPL-3.0 | 2026-09-02 |
| [OndselSolver](https://github.com/FreeCAD/OndselSolver) | 支持配合、关节和最终位姿求解的约束装配与多体动力学求解器 | C++ / Python | LGPL-2.1 | 2026-09-02 |
| [assimp](https://github.com/assimp/assimp) | STEP、STL、OBJ 等多格式几何导入与转换 | C++ | BSD-3-Clause | 2026-09-02 |
| [blender-mcp](https://github.com/ahujasid/blender-mcp) | 通过 MCP 和 Python 控制 Blender，用于可视检查和 VLM 反馈 | MCP / Python | MIT | 2026-09-02 |

### 商业 API 驱动 CAD 替代方案

| 产品 | 智能体作用 | 接入方式 | 状态 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [Onshape](https://www.onshape.com/) | 通过 REST/JS API 完成云端零件、装配、约束和 STEP 工作流 | REST / JS SDK | 商业软件 | 2026-09-02 |
| [Fusion 360](https://www.autodesk.com/products/fusion-360) | 可脚本化的参数化 CAD 与制造工作流 | Python API / 插件 | 商业软件 | 2026-09-02 |
| [SOLIDWORKS API](https://www.solidworks.com/) | 桌面 CAD、装配、工程图和 BOM 自动化 | .NET / COM | 商业软件 | 2026-09-02 |

### 开源 CAD 研究项目与数据集

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [CAD-Coder](https://github.com/anniedoris/CAD-Coder) | 面向图像到 CAD 代码生成的视觉语言模型及训练代码 | Apache-2.0 | 2026-08-12 |
| [CADENA](https://github.com/zhemdi/cadena) | 从网格到参数化 CAD 程序的逐步逆向工程 | MIT | 2026-08-12 |
| [DeepCAD](https://github.com/ChrisWu1997/DeepCAD) | CAD 命令序列生成基线及数据集工具 | MIT | 2026-08-12 |
| [HierCAD](https://github.com/Collab-Gen/HierCAD) | 带参数接地的层次化文本到 CAD 生成 | MIT | 2026-08-12 |
| [SketchGraphs](https://github.com/PrincetonLIPS/SketchGraphs) | 包含几何约束图的 1500 万 CAD 草图数据集 | MIT | 2026-08-12 |

### 许可证受限或不明确的 CAD 研究代码

- [CADFit](https://github.com/ghadinehme/CADFit) 以 CC BY-NC 4.0 发布研究代码，
  该许可证限制商业使用，因此本清单不将其视为开源软件许可证。
- [FutureCAD](https://github.com/JohanStackk/FutureCAD)、
  [SOV-CAD](https://github.com/LukePhong/SOV-CAD) 和
  [Text-to-CadQuery](https://github.com/Text-to-CadQuery/Text-to-CadQuery)
  提供了研究代码，但仓库当前没有明确许可证。
- [Shape-of-Thought](https://github.com/yuhuo03/Shape-of-Thought) 提供渐进式
  物体装配推理的官方代码，但仓库当前没有明确许可证。

### 开源项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [DeepXDE](https://github.com/lululxvi/deepxde) | PDE 与力学问题的 PINN 和算子学习 | LGPL-2.1 | 2026-08-11 |
| [DiffFE-Physics-Lab](https://github.com/danieleschmidt/DiffFE-Physics-Lab) | 集成机器学习的可微分有限元 | MIT | 2026-08-11 |
| [FEINN](https://github.com/ThangLe-duc/FEINN) | 桁架、梁和板响应的有限元信息神经网络 | Apache-2.0 | 2026-08-11 |
| [IF-TONIR](https://github.com/jbHu67/IF-TONIR) | 基于隐式神经表示的免迭代拓扑优化 | GPL-2.0 | 2026-08-11 |
| [NeuralOperator](https://github.com/neuraloperator/neuraloperator) | 快速场分布和结构响应预测 | MIT | 2026-08-11 |
| [NVIDIA Warp](https://github.com/NVIDIA/warp) | 面向力学的可微分 GPU 仿真与优化 | Apache-2.0 | 2026-08-11 |
| [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) | 结构力学与 CFD 的物理信息代理模型 | Apache-2.0 | 2026-08-11 |
| [Text2BIM](https://github.com/dcy0577/Text2BIM) | 文本生成 BIM 与建筑设计原型 | MIT | 2026-08-11 |
| [TopOpt.jl](https://github.com/JuliaTopOpt/TopOpt.jl) | 可微分拓扑优化组件 | MIT | 2026-08-11 |

### 结构仿真的其他 AI/ML 项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [DL4TO](https://github.com/dl4to/dl4to) | 用于三维拓扑优化和线弹性的深度学习与可微分物理 | Apache-2.0 | 2026-08-12 |
| [NeuralSolver](https://github.com/thuml/Neural-Solver-Library) | 面向规则及一般几何的神经 PDE 求解器基准库 | MIT | 2026-08-12 |
| [PINNacle](https://github.com/i207M/PINNacle) | 可复现的物理信息神经 PDE 求解基准 | MIT | 2026-08-12 |
| [The Well](https://github.com/PolymathicAI/the_well) | 用于代理模型和基础模型的大规模物理仿真数据集 | BSD-3-Clause | 2026-08-12 |

### 开源 CAE 智能体

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [cae-lanes](https://github.com/Amano-Tooko/cae-lanes) | 面向智能体的参数化建模、Gmsh 网格、CalculiX 有限元与交互式三维验证，支持 Python 与 MCP | MIT | 2027-01-02 |
| [AutoCFD](https://github.com/YYgroup/AutoCFD) | 将自然语言需求转换为可执行 OpenFOAM 算例并迭代纠错 | GPL-3.0 | 2026-08-12 |
| [MetaOpenFOAM](https://github.com/Terry-cyx/MetaOpenFOAM) | 多智能体 OpenFOAM 规划、算例生成、执行与结果分析 | GPL-3.0 | 2026-08-12 |

### 智能体可调用的 CAE 基础设施

这些项目本身不一定属于 AI 模型。收录它们是因为其 Python、CLI 或 MCP 接口能够
作为工程智能体的求解、几何建模、网格划分和后处理后端。

| 项目 | 工程用途 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [Arc](https://github.com/Archee-Studio/arc) | 描述机械零件的文本语言：智能体编写后可检查单位、配合和既定规则，并生成图纸、STEP 和零件清单 | CLI / MCP | Apache-2.0 | 2027-01-02 |
| [itwalks](https://github.com/abdumutalipabay0/itwalks) | 面向智能体绘制的小型舵机步行机器人：在 MuJoCo 中搜索步态，在 100 个条件各异的仿真环境中测试并检查舵机负载，导出 Arduino、ESP32 或 Pico 控制程序；仅限仿真，尚无实物 | CLI / 智能体技能 | MIT | 2026-12-26 |
| [AgentFEM](https://github.com/haoming-luo/agentfem) | 基于 FEniCSx 的有限元项目创建、执行、应力/位移结果检查与来源核验，支持智能体工作流 | Python / CLI / MCP | Apache-2.0 | 2026-09-20 |
| [build123d](https://github.com/gumyr/build123d) | 面向智能体生成 CAD 的脚本化参数实体建模 | Python | Apache-2.0 | 2026-08-12 |
| [CadQuery](https://github.com/CadQuery/cadquery) | 参数化 CAD 生成及 STEP/STL 导出 | Python | Apache-2.0 | 2026-08-12 |
| [DOLFINx](https://github.com/FEniCS/dolfinx) | 并行有限元分析与 PDE 求解 | Python / C++ | LGPL-3.0 | 2026-08-12 |
| [freecad-mcp](https://github.com/neka-nat/freecad-mcp) | 智能体控制的 FreeCAD 建模、检查、Python 与 FEM 工作流 | MCP / Python | MIT | 2026-08-12 |
| [Netgen](https://github.com/NGSolve/netgen) | 从 STEP、IGES、STL 和 CSG 自动生成四面体网格 | Python / CLI | LGPL-2.1 | 2026-08-12 |
| [ParaView-MCP](https://github.com/llnl/paraview_mcp) | 智能体控制的仿真可视化与后处理 | MCP / Python | BSD-3-Clause | 2026-08-12 |
| [SfePy](https://github.com/sfepy/sfepy) | 可脚本化的结构、热与多物理场有限元 | Python | BSD-3-Clause | 2026-08-12 |
| [sim-cli](https://github.com/svd-ai-lab/sim-cli) | 面向 COMSOL、Abaqus 与 Ansys 仿真的可重放智能体运行时 | CLI / 插件 | Apache-2.0 | 2026-08-12 |
| [viznoir](https://github.com/kimimgo/viznoir) | 面向 VTK、CGNS 和 OpenFOAM 结果的无界面 MCP 可视化 | MCP / Python | MIT | 2026-08-12 |

### 其他 CAD、网格与求解器组件

| 项目 | 智能体中的作用 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [CalculiX](https://github.com/Dhondtguido/CalculiX) | 线性/非线性结构、热与动力学有限元分析 | CLI / 文件 | GPL-2.0 | 2026-08-12 |
| [FreeCAD](https://github.com/FreeCAD/FreeCAD) | 参数化实体、工程图、装配与 FEM 自动化 | Python / GUI | LGPL-2.1 | 2026-08-12 |
| [MFEM](https://github.com/MFEM/mfem) | 面向结构和多物理场流程的可扩展有限元后端 | C++ / Python | BSD-3-Clause | 2026-08-12 |
| [meshio](https://github.com/nschloe/meshio) | 常用有限元与网格格式之间的转换 | Python / CLI | MIT | 2026-08-12 |
| [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev) | CFD 与多物理场算例生成、执行及结果输出 | CLI / 文件 | GPL-3.0 | 2026-08-12 |
| [OpenRadioss](https://github.com/OpenRadioss/OpenRadioss) | 碰撞、冲击、跌落和动态事件分析的显式有限元求解器 | CLI / 文件 | AGPL-3.0 | 2026-08-12 |
| [PyVista](https://github.com/pyvista/pyvista) | 网格分析、场结果检查与三维仿真结果验证 | Python | MIT | 2026-08-12 |
| [trimesh](https://github.com/mikedh/trimesh) | 网格读取、修复、测量、碰撞与几何验证 | Python | MIT | 2026-08-12 |

本节的“智能体可调用性”视角及部分基础设施候选参考并交叉核验了
[awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae)。该项目维护了一份覆盖面
更广、带可调用性排名的开源 CAE、CAD、网格与可视化工具清单。

AI 与传统基础工具的区分、基于成熟度的筛选方式，以及部分 CAD 智能体、仿真智能体、
基准和产业信号候选还参考并交叉核验了
[Awesome-Physical-Engineering-AI](https://github.com/010zx00x1/Awesome-Physical-Engineering-AI)。

参数化 CAD 生成、重建、数据集和评测条目还参考并交叉核验了双语的
[Awesome AI4CAD Hub](https://jin-s13.github.io/awesome-AI4CAD-hub/)。该自动聚合索引
适合发现候选，但其中也包含重复项、2020 年以前的工作及不完整元数据，因此本清单
仍逐项核对原始论文和代码仓库后再收录。

### 商业图纸审查与工程知识进展信号

以下产品均为专有产品，只用于跟踪目前仍缺少可复现开源实现的任务落地情况。

| 产品 | 工程流程 | 状态 | 收录日期 |
|:---|:---|:---:| :---: |
| [bananaz](https://www.bananaz.ai/) | CAD、图纸、BOM、变更、标准与 DFX 审查 | 生产可用 | 2026-08-12 |
| [CoLab AutoReview](https://www.colabsoftware.com/) | 自动检查尺寸、公差、标准、BOM 与 DFM | 生产可用 | 2026-08-12 |
| [DraftAid](https://draftaid.io/) | 从三维 CAD 生成加工图纸 | 生产可用 | 2026-08-12 |
| [Leo AI](https://www.getleo.ai/) | 检索并推理 PLM、PDM、CAD 与技术数据 | 生产可用 | 2026-08-12 |

> 壁厚检查、载荷路径验证、公差审查和图纸审批仍是快速发展的工业应用方向。
> 欢迎贡献带有可复现论文、数据集、插件或基准的相关工作。

## FPGA 工程

本节覆盖 RTL 生成、仿真、断言检查、HLS、量化、综合、布局布线、时序预测，
以及面向比特流交付的智能体工作流。

### RTL、验证与 HLS 论文

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv 预印本 | [From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking](https://arxiv.org/abs/2612.17179) | CheckmateRTL 后训练，用于 SystemVerilog 激励生成与功能检查 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Do LLMs 'Speak' RTL? A Report on RTL Interpretation and Logic Synthesis Reasoning](https://arxiv.org/abs/2612.17157) | 评测 LLM 对综合相关 RTL 语义的推理能力 | 2027-01-02 |
| 2026 | arXiv 预印本 | [OptiLean: Trusted and Scalable Agentic Hardware Optimization under Formal Specifications](https://arxiv.org/abs/2612.16515) | 基于 Lean 形式化验证的 LLM 硬件优化闭环 | 2027-01-02 |
| 2026 | arXiv 预印本 | [VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation](https://arxiv.org/abs/2612.15841) | 以综合引擎为确定性 oracle 的 RTL 代理偏好对齐 | 2027-01-02 |
| 2026 | arXiv 预印本 | [AssertLLM-Agent: From LLM-based Assertion Generation to Agentic Verification Improvement](https://arxiv.org/abs/2612.12814) | 自改进断言生成智能体，结合形式验证、覆盖率与变异测试反馈 | 2027-01-02 |
| 2026 | arXiv 预印本 | [EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](https://arxiv.org/abs/2612.10971) | 进化式多智能体 SVA 生成与验证轨迹技能学习 | 2027-01-02 |
| 2026 | arXiv 预印本 | [HierAssert: Bridging Specifications and RTL Implementations through Hierarchical Constraint Construction for RTL Assertion Generation](https://arxiv.org/abs/2612.08845) | 层次化约束构造与反例引导精化，用于 RTL 断言生成 | 2027-01-02 |
| 2026 | arXiv 预印本 | [VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356) | 568 题 Verilog 评测集，用仿真执行与产物级审查衡量输出质量 | 2026-12-04 |
| 2026 | arXiv 预印本 | [QiMeng-TheoremV: Agentic Theorem Proving with Speculated IRs for Large-Scale RTL Formal Verification](https://arxiv.org/abs/2611.36857) | Lean 4 智能体定理证明，结合推测 IR 与 Yosys-to-Lean 编译完成大规模 RTL 等价验证 | 2026-12-04 |
| 2026 | arXiv 预印本 | [SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair](https://arxiv.org/abs/2611.35437) | 从真实开源 IP 构造 413 个经核实的 RTL 安全漏洞实例，评测检测、定位与修复 | 2026-12-04 |
| 2026 | arXiv 预印本 | [From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions](https://arxiv.org/abs/2611.35233) | 智能体构造辅助断言，将大量有界 RTL 性质推进到无界证明 | 2026-12-04 |
| 2026 | ICLAD | [Inference-Time Scaling in Agentic Hardware Verification Workflows: A Multi-Strategy Characterization Across Protocol Complexity](https://arxiv.org/abs/2611.23905) | UVM 测试平台合成的推理时扩展 | 2026-11-21 |
| 2026 | ASP-DAC | [Agentic AI Meets Formal Verification in the Era of Agentic Hardware Development](https://arxiv.org/abs/2611.13705) | 面向智能体硬件的形式验证 | 2026-11-17 |
| 2026 | arXiv | [Will AI mess my RTL? A snapshot-based approach to verifying AI-written RTL](https://arxiv.org/abs/2611.12712) | AI 生成 RTL 的 SVA 快照回归验证 | 2026-11-17 |
| 2026 | arXiv | [Between Spark and Silicon: Toward Evidence-Carrying Agile Hardware](https://arxiv.org/abs/2611.10025) | 智能体 RTL 变更的证据化验收 | 2026-11-17 |
| 2026 | ASP-DAC | [LLM-Assisted Circuit Verification: A Comprehensive Survey](https://www.cse.cuhk.edu.hk/~byu/papers/C312-ASPDAC2026-Verif-slides.pdf) | 电路验证综述 | 2026-08-11 |
| 2025 | arXiv | [REvolution: An Evolutionary Framework for RTL Generation](https://arxiv.org/abs/2510.21407) | 迭代式 RTL 生成 | 2026-08-11 |
| 2025 | TODAES | [High-level Synthesis Directives Design Optimization via Large Language Model](https://doi.org/10.1145/3747291) | HLS 指令优化 | 2026-08-11 |
| 2025 | ASP-DAC | [LLSM: LLM-enhanced Logic Synthesis Model](https://doi.org/10.1145/3658617.3697618) | 逻辑综合 | 2026-08-11 |
| 2025 | ASP-DAC | [AssertLLM: Generating Hardware Verification Assertions from Design Specifications](https://doi.org/10.1145/3658617.3697756) | 验证断言生成 | 2026-08-11 |
| 2025 | arXiv | [OpenLLM-RTL: Open Dataset and Benchmark for LLM-Aided Design RTL Generation](https://arxiv.org/abs/2503.15112) | RTL 生成基准 | 2026-08-11 |
| 2025 | ACM | [ResBench: A Resource-Aware Benchmark for LLM-Generated FPGA Designs](https://doi.org/10.1145/3728179.3728192) | FPGA 资源感知基准 | 2026-08-11 |
| 2024 | TCAD | [RTLCoder: Fully Open-Source and Efficient LLM-Assisted RTL Code Generation](https://zhiyaoxie.github.io/files/TCAD25_RTLCoder.pdf) | RTL 生成 | 2026-08-11 |
| 2024 | ICCAD | [OpenLLM-RTL: Open Dataset and Benchmark for LLM-Aided Design RTL Generation](https://zhiyaoxie.com/files/ICCAD24_OpenLLM.pdf) | RTL 生成评测 | 2026-08-11 |
| 2024 | ASP-DAC | [RTLLM: An Open-Source Benchmark for Design RTL Generation with Large Language Models](https://www.aspdac.com/aspdac2024/archive/pdf/7C-1.pdf) | RTL 生成基准 | 2026-08-11 |
| 2024 | TODAES | [Survey of Machine Learning for Software-Assisted Hardware Design Verification](https://doi.org/10.1145/3661308) | 硬件设计验证综述 | 2026-08-11 |
| 2024 | arXiv | [Revisiting VerilogEval: Newer LLMs, In-Context Learning, and Specification-to-RTL Tasks](https://arxiv.org/abs/2408.11053) | 规格到 RTL 评测 | 2026-08-11 |
| 2023 | ICCAD | [VerilogEval: Evaluating Large Language Models for Verilog Code Generation](https://arxiv.org/abs/2309.07544) | Verilog 生成基准 | 2026-08-11 |
| 2023 | ICCAD | [Robust GNN-based Representation Learning for HLS](https://ieeexplore.ieee.org/abstract/document/10323853) | HLS 性能预测 | 2026-08-11 |
| 2022 | DAC | [High-Level Synthesis Performance Prediction Using GNNs](https://doi.org/10.1145/3489517.3530408) | 综合质量预测 | 2026-08-11 |
| 2021 | JMLR | [hls4ml: An Open-Source Codesign Workflow for Low-Power ML Devices](https://arxiv.org/abs/2103.05579) | 机器学习模型到 HLS | 2026-08-11 |
| 2020 | FPL | [LogicNets: Co-Designed Neural Networks and Circuits for Extreme-Throughput Applications](https://arxiv.org/abs/2004.03021) | 基于 LUT 的神经网络推理 | 2026-08-11 |

### FPGA 与 RTL 智能体论文

| 年份 | 期刊/来源 | 论文 | 工程流程 | 收录日期 |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv 预印本 | [GENIE: Letting Coding Agents Out of the Bottle for Hardware Design](https://arxiv.org/abs/2612.15051) | 基于 Coyote v2 的智能体 FPGA 设计系统，从自然语言意图到可部署加速器 | 2027-01-02 |
| 2026 | arXiv 预印本 | [SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow](https://arxiv.org/abs/2612.09384) | 27B 半导体工程代码模型，覆盖 RTL、VHDL、SPICE 与 DRC 脚本 | 2027-01-02 |
| 2026 | arXiv 预印本 | [Gradus: Reaching Hard-to-Hit Functional Coverage Targets via Contract-Guided Waypoints](https://arxiv.org/abs/2612.03410) | 契约引导的路点与局部 BMC，攻克难命中的 RTL 交叉覆盖率目标 | 2026-12-04 |
| 2026 | arXiv 预印本 | [Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents](https://arxiv.org/abs/2612.01783) | 任务级验证放宽严格等价，让大模型智能体优化调度与存储访问架构 | 2026-12-04 |
| 2026 | arXiv 预印本 | [RTLuminate: Illuminating RTL Code Generation with Assertion Feedback](https://arxiv.org/abs/2611.41490) | 通过断言挖掘与开源小模型反馈迭代提升生成 RTL 的功能正确率 | 2026-12-04 |
| 2026 | arXiv 预印本 | [SDCoder: LLM-Based Timing Constraint Generation via RL and Type-Routed Reference Injection](https://arxiv.org/abs/2611.39330) | 可本地部署的 14B 时序约束生成模型，结合 SFT、GRPO 与参考脚本注入 | 2026-12-04 |
| 2026 | arXiv 预印本 | [VeriSegue: Local RL and Cloud LLM Collaborative Verification Across RISC-V Processors and AI Accelerators](https://arxiv.org/abs/2611.38811) | 本地强化学习与云端大模型闭环验证，专有 RTL 与波形不出内网 | 2026-12-04 |
| 2026 | arXiv 预印本 | [ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory](https://arxiv.org/abs/2611.37679) | 可审计多智能体 RTL 流程，确定性验证器与共享记忆仅接受经验证的改进 | 2026-12-04 |
| 2026 | arXiv 预印本 | [AIChipBench: Benchmarking LLM Agents for Automated AI Accelerator Design](https://arxiv.org/abs/2611.33093) | 用 LLM 编码智能体生成可综合的解码器 RTL，强调状态调试反馈与留出集测试 | 2026-12-04 |
| 2026 | arXiv 预印本 | [RTLDetective: Agentic RTL Debugging through Dataflow Analysis and Simulation-Guided Fault Localization](https://arxiv.org/abs/2611.31709) | 多智能体 RTL 调试，结合信号依赖图、波形失败信息与定向仿真定位功能错误 | 2026-12-04 |
| 2026 | arXiv 预印本 | [Meta-RTL: Evolving Agent Harnesses for RTL Optimization](https://arxiv.org/abs/2611.25891) | 可进化的 RTL 优化智能体框架 | 2026-11-21 |
| 2026 | arXiv 预印本 | [Toward Autonomous RTL and Synthesis Optimization: Benchmarking and Self-Improving Agents](https://arxiv.org/abs/2611.13713) | 工具接地的 RTL 优化与技能复用 | 2026-11-17 |
| 2026 | arXiv 预印本 | [Causal Signal Credit Assignment for Verilog Code Generation via Counterfactual Hardware Verification](https://arxiv.org/abs/2611.11848) | 反事实硬件验证的 Verilog 信号级信用分配 | 2026-11-17 |
| 2026 | arXiv 预印本 | [LLM Agent-Based Design of RISC-V CPUs with FPGA-in-the-Loop Evaluation](https://arxiv.org/abs/2610.39570) | 带板上 FPGA 评测的 CPU 设计智能体 | 2026-11-04 |
| 2026 | arXiv 预印本 | [LATCH: LLM-Assisted Timing Closure Harness for Post-Route FPGA Optimisation](https://arxiv.org/abs/2610.16625) | LLM 辅助 FPGA 布线后时序收敛 | 2026-11-04 |
| 2026 | arXiv 预印本 | [BEHAVE: Functional Behavior Modeling Enables Self-Improving Agents for Hardware Design and Verification](https://arxiv.org/abs/2609.34785) | RTL 设计与验证联合智能体 | 2026-10-09 |
| 2026 | arXiv 预印本 | [Can Agents Design Better Chips with a Higher Level Abstraction?](https://arxiv.org/abs/2609.21157) | Agent 驱动 HLS 加 RTL 精修 | 2026-10-09 |
| 2026 | arXiv 预印本 | [RTLScout: Joint Agentic Code and Synthesis Optimization for Efficient Digital Circuits](https://arxiv.org/abs/2606.06530) | 智能体 RTL 重写与综合优化 | 2026-10-09 |
| 2026 | arXiv 预印本 | [ACE-RTL: When Agentic Context Evolution Meets RTL-Specialized LLMs](https://arxiv.org/abs/2602.10218) | RTL 专用模型结合智能体上下文演化 | 2026-10-09 |
| 2026 | arXiv 预印本 | [HLSmith: An Expert-Guided Agentic Framework for C/C++-to-HLS Translation](https://arxiv.org/abs/2608.06791) | C/C++ 到 HLS 翻译 | 2026-08-12 |
| 2026 | arXiv 预印本 | [VPR-Evolve: Multi-Agent-Driven Algorithm Evolution for FPGA Place and Route](https://arxiv.org/abs/2607.24998) | FPGA 布局布线优化 | 2026-08-12 |
| 2026 | arXiv 预印本 | [CHIA: An Open-Source Framework for Principled, Agentic AI-Driven Hardware/Software Co-design Research](https://arxiv.org/abs/2606.27350) | 软硬件协同设计智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [HSCO-Bench: An Agent-Driven End-to-End Hardware-Software Co-design Benchmark for Systems-on-Chip](https://arxiv.org/abs/2605.19399) | SoC 协同设计基准 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Design Conductor 2.0: An Agent Builds a TurboQuant Inference Accelerator in 80 Hours](https://arxiv.org/abs/2605.05170) | 加速器设计智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [ChipCraftBrain: Validation-First RTL Generation via Multi-Agent Orchestration](https://arxiv.org/abs/2604.19856) | 多智能体 RTL 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [Dr. RTL: Autonomous Agentic RTL Optimization through Tool-Grounded Self-Improvement](https://arxiv.org/abs/2604.14989) | RTL 优化智能体 | 2026-08-12 |
| 2026 | arXiv 预印本 | [VeriAgent: A Tool-Integrated Multi-Agent System with Evolving Memory for PPA-Aware RTL Code Generation](https://arxiv.org/abs/2603.17613) | PPA 感知 RTL 生成 | 2026-08-12 |
| 2026 | arXiv 预印本 | [LAAFD: LLM-based Agents for Accelerated FPGA Design](https://arxiv.org/abs/2602.06085) | FPGA 设计自动化 | 2026-08-12 |
| 2025 | arXiv 预印本 | [A2H-MAS: An Algorithm-to-HLS Multi-Agent System for Automated and Reliable FPGA Implementation](https://arxiv.org/abs/2508.10904) | 算法到 HLS 实现 | 2026-08-12 |
| 2025 | arXiv 预印本 | [TimelyHLS: LLM-Based Timing-Aware and Architecture-Specific FPGA HLS Optimization](https://arxiv.org/abs/2507.17962) | 时序感知 HLS 优化 | 2026-08-12 |

### FPGA 工具链与闭环论文

以下系统与流程论文覆盖为 FPGA 智能体提供可执行反馈的解析器、仿真器、架构模型和
布局布线引擎。

| 年份 | 会议/期刊 | 论文 | 工程流程 | 收录日期 |
|:---:|:---:|:---|:---| :---: |
| 2025 | TRETS | [VTR 9: Open-Source CAD for Fabric and Beyond FPGA Architecture Exploration](https://doi.org/10.1145/3734798) | FPGA 架构探索与布线 | 2026-08-12 |
| 2025 | FPL | [Cocotb-Pynq: Co-Simulating Python+RTL Applications Targeting Pynq Platforms with Cocotb](https://doi.org/10.1109/FPL68686.2025.00039) | Python/RTL 协同仿真 | 2026-08-12 |
| 2024 | ISEDA | [OpenPARF 3.0: Robust Multi-Electrostatics Based FPGA Macro Placement Considering Cascaded Macros Groups and Fence Regions](https://doi.org/10.1109/ISEDA62518.2024.10617535) | 约束感知 FPGA 宏单元布局 | 2026-08-12 |
| 2024 | EIECT | [Cocotb-Based Verification of Multi-Protocol Interconnection Network](https://doi.org/10.1109/EIECT64462.2024.10866829) | cocotb 驱动的功能验证 | 2026-08-12 |
| 2023 | ASICON | [OpenPARF: An Open-Source Placement and Routing Framework for Large-Scale Heterogeneous FPGAs with Deep Learning Toolkit](https://doi.org/10.1109/ASICON58565.2023.10396248) | 面向机器学习的 FPGA 布局布线 | 2026-08-12 |
| 2022 | SBCCI | [Integrating Machine-Learning Probes into the VTR FPGA Design Flow](https://doi.org/10.1109/SBCCI55532.2022.9893251) | VTR 中的机器学习探针 | 2026-08-12 |
| 2020 | WOSET | [Universal Hardware Data Model](https://woset-workshop.github.io/PDFs/2020/a10.pdf) | 面向开源 EDA 工具的 Surelog/UHDM 互操作 | 2026-08-12 |

### 开源项目

| 项目 | 工程用途 | 许可证 | 收录日期 |
|:---|:---|:---:| :---: |
| [SiliconCrew](https://github.com/naman-ranka/siliconcrew) | 面向 RTL 设计、仿真、形式验证与 OpenROAD 综合到 GDSII 的自主 LLM 智能体 | MIT | 2027-01-02 |
| [fpga-toolchain-mcp](https://github.com/alpeshrocks/fpga-toolchain-mcp) | 封装 Verilator、Icarus、Yosys、nextpnr、IceStorm 与 SymbiYosys 的 MCP 服务器，返回结构化结果 | MIT | 2027-01-02 |
| [RTLScout](https://github.com/huawei-csl/rtlscout) | 带综合反馈的智能体 RTL 重写优化与 Spire HDL | BSD-3-Clause-Clear | 2026-11-04 |
| [AHRR](https://github.com/ZijD/AHRR) | Agent 驱动 HLS 设计与 RTL 精修的评测框架及 11 任务 FPGA 基准 | MIT | 2026-10-09 |
| [Brevitas](https://github.com/Xilinx/brevitas) | 面向 FPGA 部署的量化感知训练 | BSD-3-Clause | 2026-08-11 |
| [CIRCT](https://github.com/llvm/circt) | 基于 MLIR 的 RTL 与硬件编译基础设施 | Apache-2.0 WITH LLVM exception | 2026-08-11 |
| [FINN](https://github.com/Xilinx/finn) | 量化神经网络的数据流编译 | BSD-3-Clause | 2026-08-11 |
| [F4PGA](https://github.com/f4pga/f4pga) | 开源 FPGA 综合与布局布线流程 | Apache-2.0 | 2026-08-11 |
| [FPGA-Agent-skills](https://github.com/adeleempurpled290/FPGA-Agent-skills) | HLS、仿真、综合、时序与调试工作流 | GPL-2.0 | 2026-08-11 |
| [hls4ml](https://github.com/fastmachinelearning/hls4ml) | 将训练好的模型转换为 HLS 实现 | Apache-2.0 | 2026-08-11 |
| [nextpnr](https://github.com/YosysHQ/nextpnr) | 开源流程中的 FPGA 布局布线后端 | ISC | 2026-08-11 |
| [SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler) | 可移植的综合、仿真与 FPGA APR 编排 | Apache-2.0 | 2026-08-11 |
| [TAPA](https://github.com/tuna/tapa) | 任务并行 HLS 到 RTL，以及软件/RTL 协同仿真 | MIT | 2026-08-11 |
| [Verilator](https://github.com/verilator/verilator) | 生成 RTL 的高速 SystemVerilog 仿真与检查 | LGPL-3.0 | 2026-08-11 |
| [VerilogEval](https://github.com/NVlabs/verilog-eval) | 可复现的大模型 Verilog 生成评测框架 | MIT | 2026-08-11 |
| [Vitis AI](https://github.com/Xilinx/Vitis-AI) | AMD 器件上的量化、编译、运行时与部署 | Apache-2.0 | 2026-08-11 |
| [Yosys](https://github.com/YosysHQ/yosys) | 开源 FPGA 流程的 RTL 综合与形式验证工具 | ISC | 2026-08-11 |

### 智能体工具链组件

这些工具可以组成 FPGA 智能体的可执行反馈闭环，覆盖 RTL 解析与检查、仿真、
形式验证、综合、时序，以及面向器件架构的布局布线。

| 项目 | 智能体中的作用 | 接口 | 许可证 | 收录日期 |
|:---|:---|:---:|:---:| :---: |
| [cocotb](https://github.com/cocotb/cocotb) | Python 测试平台生成、仿真控制与回归检查 | Python / VPI | BSD-3-Clause | 2026-08-12 |
| [GHDL](https://github.com/ghdl/ghdl) | VHDL 分析、展开、仿真与综合集成 | CLI | GPL-2.0 | 2026-08-12 |
| [Icarus Verilog](https://github.com/steveicarus/iverilog) | Verilog/SystemVerilog 编译与仿真 | CLI | GPL-2.0 | 2026-08-12 |
| [OpenPARF](https://github.com/PKU-IDEA/OpenPARF) | 带深度学习工具包的大规模异构 FPGA 布局布线 | Python / C++ | BSD-3-Clause | 2026-08-12 |
| [Surelog](https://github.com/chipsalliance/Surelog) | SystemVerilog 预处理、解析、展开以及 UHDM/AST 访问 | CLI / C++ / Python | Apache-2.0 | 2026-08-12 |
| [SymbiYosys](https://github.com/YosysHQ/sby) | 编排基于 Yosys 的有界、无界和覆盖形式验证 | CLI | ISC | 2026-08-12 |
| [Verible](https://github.com/chipsalliance/verible) | SystemVerilog 解析、lint、格式化与语言服务器检查 | CLI / LSP | Apache-2.0 | 2026-08-12 |
| [VTR](https://github.com/verilog-to-routing/vtr-verilog-to-routing) | FPGA 架构探索及带 VPR 的 Verilog 到布线流程 | CLI | 混合许可证，主体为 MIT | 2026-08-12 |

### 未明确声明许可证的研究代码

- [RTLCoder](https://github.com/hkust-zhiyao/RTL-Coder)：RTLCoder 和
  OpenLLM-RTL 论文的官方代码与数据集，仓库当前未声明许可证。

## 贡献

提交 PR 前请阅读[中文贡献指南](CONTRIBUTING_CN.md)，也可查看
[英文版本](CONTRIBUTING.md)。

1. 论文仅收录 2020 年及以后发表的工作；项目应在 2020 年以后仍有实质维护。
2. 每个条目只归入一个主要岗位和一个明确的工作流。
3. 优先使用官方论文集、DOI、arXiv 和项目主仓库链接。
4. 在开源项目表条目中注明许可证；仓库未附带许可证时填写 `None (unlicensed)`（无许可证），不要因此拒收条目。
5. 各表按收录日期降序排列；同日收录的条目论文按年份降序、项目按名称排序。
6. 描述应明确指出生成、分析、检查或优化的工程对象，例如 RTL、PCB 布线、
   应力场或镜头参数。

## 许可证

本清单采用 [MIT License](LICENSE)。链接指向的论文、代码、数据集、模型和厂商
工具仍采用各自的许可证。
