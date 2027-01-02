# Awesome AI Engineering Agents

[English](README.md) | [简体中文](README_CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Updated](https://img.shields.io/badge/updated-2027--01-blue)
![License](https://img.shields.io/github/license/whut09/Awesome-AI-Engineering-Agents)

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

## Why This List

Foundation models have already made rapid progress in text generation, image
and video creation, and software development. General-purpose coding agents
and work assistants such as **Codex**, **OpenHands**, and **WorkBuddy** can now
complete or substantially accelerate many workflows in these areas. Their
impact is highly visible in software and digital-content jobs, but adoption is
less uniform in engineering roles that depend on domain physics, specialized
EDA/CAD tools, proprietary data, formal verification, manufacturing
constraints, and responsibility for physical products.

This repository looks at that gap from the perspective of an intelligent
hardware company. It focuses on four roles where foundation models and agents
are still moving from research prototypes into practical workflows:
**optical engineering**, **electronics and hardware design**, **structural and
CAD engineering**, and **FPGA engineering**. The list covers work such as lens
design, optical simulation, schematic generation, PCB placement and routing,
drawing review, structural and stress analysis, topology and wall-thickness
optimization, RTL generation, verification, HLS, synthesis, timing closure,
and FPGA place-and-route.

Our goal is not only to collect resources, but also to track how AI penetrates
these engineering positions over time: which tasks have reliable agents and
open implementations, which remain research problems, and where human
engineering judgment is still essential. The collection therefore prioritizes
**2020+** papers and actively maintained open-source projects, organized by
concrete engineering workflow rather than by model family.

> [!NOTE]
> Record each project's license in its table row, using the SPDX identifier
> when possible. A repository without a declared license may still be listed
> with `None (unlicensed)`; treat such code as all-rights-reserved and verify
> terms before reuse. Always check bundled models, datasets, and vendor EULAs.

> [!IMPORTANT]
> This is an engineering-agent stack, not an AI-model-only list. Deterministic
> CAD/EDA tools, optical simulators, solvers, linters, formal engines,
> synthesizers, and place-and-route systems are in scope whenever an agent can
> invoke them to create, analyze, simulate, verify, optimize, or deliver an
> engineering artifact. Native AI/agent projects and conventional toolchain
> components are listed separately so their roles remain clear.

Canonical upstream repositories are preferred over forks and mirrors. A fork
is listed separately only when it contains material, maintained changes that
are relevant to engineering agents.

## Contents

- [Optical Engineering](#optical-engineering)
- [Hardware and PCB Design](#hardware-and-pcb-design)
- [Structural and CAD Engineering](#structural-and-cad-engineering)
- [FPGA Engineering](#fpga-engineering)
- [Contributing](#contributing)
- [License](#license)

## Optical Engineering

### Design, Simulation, and Inverse Design Papers

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv | [Deep learning enables large-scale inverse design of free-form metasurfaces](https://arxiv.org/abs/2610.05021) | Surrogate-accelerated free-form metasurface topology optimization | 2026-11-04 |
| 2026 | arXiv | [Inverse design of large-scale freeform meta-optics by breaking the memory wall of full-wave simulation](https://arxiv.org/abs/2609.30039) | Large-scale freeform meta-optics inverse design | 2026-10-09 |
| 2026 | arXiv | [End-to-End Differentiable Design of Geometric Waveguide Displays](https://arxiv.org/abs/2601.04370) | Waveguide-display simulation and optimization | 2026-08-12 |
| 2024 | SIGGRAPH Asia | [End-to-End Hybrid Refractive-Diffractive Lens Design with Differentiable Ray-Wave Model](https://doi.org/10.1145/3680528.3687640) | Hybrid refractive-diffractive lens optimization | 2026-08-12 |
| 2024 | Optics Express | [End-to-End Automatic Lens Design with a Differentiable Diffraction Model](https://doi.org/10.1364/OE.540590) | Diffraction-aware lens optimization | 2026-08-12 |
| 2022 | TCI | [dO: A Differentiable Engine for Deep Lens Design of Computational Imaging Systems](https://doi.org/10.1109/TCI.2022.3212837) | Differentiable geometric-optics engine | 2026-08-12 |
| 2021 | TOG | [End-to-End Complex Lens Design with Differentiable Ray Tracing](https://doi.org/10.1145/3450626.3459674) | Learned compound-lens design | 2026-08-12 |
| 2025 | DATE | [MAPS: Multi-Fidelity AI-Augmented Photonic Simulation and Inverse Design Infrastructure](https://arxiv.org/abs/2503.01046) | Photonic simulation and inverse design | 2026-08-11 |
| 2024 | Advanced Engineering Informatics | [Artificial intelligence in optical lens design](https://doi.org/10.1007/s10462-024-10842-y) | Lens-design survey | 2026-08-11 |
| 2024 | arXiv | [TorchOptics: An open-source Python library for differentiable Fourier optics](https://arxiv.org/abs/2411.18591) | Differentiable wave optics | 2026-08-11 |
| 2024 | Nature Communications | [Curriculum learning for ab initio deep learned refractive optics](https://doi.org/10.1038/s41467-024-50835-7) | Automatic lens design | 2026-08-11 |
| 2023 | ASPLOS | [LightRidge: An End-to-end Agile Design Framework for Diffractive Optical Neural Networks](https://doi.org/10.1145/3623278.3624757) | Diffractive optical neural networks | 2026-08-11 |
| 2020 | TOG | [Neural Holography with Camera-in-the-loop Training](https://doi.org/10.1145/3414685.3417802) | Hologram generation and calibration | 2026-08-11 |
| 2020 | CVPR | [Deep Optics for Single-Shot High-Dynamic-Range Imaging](https://doi.org/10.1109/CVPR42600.2020.00145) | Learned optical coding | 2026-08-11 |

### Agentic Optical Design Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [Capabilities and limits of AI agents in optical research](https://arxiv.org/abs/2612.50918) | Maxwell's Final Exam benchmark of AI agents across eight optical research domains | 2027-01-02 |
| 2026 | arXiv preprint | [Self-evolving AI agents acquire and transfer experimental know-how](https://arxiv.org/abs/2612.48797) | eSPIRIT closed-loop agent with cross-agent skill transfer in quantum-optics and photonic-chip experiments | 2027-01-02 |
| 2026 | arXiv preprint | [Autonomous lens design for real-world tasks through structured optical reasoning](https://arxiv.org/abs/2612.43335) | OpenLenses six-stage structured optical reasoning with Zemax ray-tracing feedback | 2027-01-02 |
| 2026 | arXiv preprint | [Smart-PhSoC: An Open-Source Agentic Framework for Photonic Integrated Circuit Automation](https://arxiv.org/abs/2612.33833) | MCP-based photonic design automation orchestrating FEM, FDTD, circuit, and GDSII layout tools | 2027-01-02 |
| 2026 | arXiv preprint | [OpticsLab: Can LLM Agents Run Laboratory Experiments?](https://arxiv.org/abs/2612.13082) | Interactive optics-lab benchmark with a forward physics engine and six realistic defect types | 2027-01-02 |
| 2026 | arXiv preprint | [QuOptLab: Advancing Quantum Optics Experiments with an AI Agent](https://arxiv.org/abs/2611.32000) | Simulated quantum-optics lab agent for thin-film metrology and edge-coupler design | 2026-12-04 |
| 2026 | arXiv preprint | [An Agent-Driven, Cross-Validated Inverse-Design Pipeline for Dielectric Metasurfaces](https://arxiv.org/abs/2611.08127) | Coding-agent metasurface inverse design with FDTD cross-validation | 2026-11-17 |
| 2026 | arXiv preprint | [A Self-Evolving Agentic Framework for Metasurface Inverse Design](https://arxiv.org/abs/2604.01480) | Skill-evolving coding agent for metasurface inverse design | 2026-11-04 |
| 2026 | arXiv preprint | [LensDesigner: A Self-Improving Agent for Optical Lens Design](https://arxiv.org/abs/2609.30450) | Self-improving lens design agent with retrieval-seeded starts | 2026-10-09 |
| 2026 | arXiv preprint | [Photonics-GCCE: Group Collaborative-Competitive Evolution Multi-Agent Framework for Universal and Autonomous Optical Design](https://arxiv.org/abs/2609.28045) | Competitive multi-agent photonic design | 2026-10-09 |
| 2026 | arXiv preprint | [OptiAgent: End-to-End Optimization Modeling via Multi-Agent Iterative Refinement](https://arxiv.org/abs/2607.05346) | Multi-agent optimization modeling | 2026-08-12 |
| 2026 | arXiv preprint | [OPTIAGENT: A Physics-Driven Agentic Framework for Automated Optical Design](https://arxiv.org/abs/2602.23761) | Physics-validated optical design agent | 2026-08-11 |

### Open-Source Projects

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [optivibe-mcp](https://github.com/chuang44-tiff/optivibe-mcp) | MCP server and agent skills for Ansys Zemax OpticStudio with 96 typed ZOS-API tools for optimization, glass choice, and tolerancing | Apache-2.0 | 2027-01-02 |
| [optics-agent-skills](https://github.com/laweit-lxy/optics-agent-skills) | Optical-design agent skills with independent multi-engine cross-checks across Optiland, RayOptics, and OpticStudio references | MIT | 2027-01-02 |
| [os-optics-kit](https://github.com/JunLin615/os-optics-kit) | Vendor-neutral agent skills, parallel sweep/tolerance workflows, `.zmx`/`.seq`/`.len` prescription import, and 18 reproducible optical design cases for OS Optics | MIT | 2026-11-29 |
| [DeepLens](https://github.com/vccimaging/DeepLens) | Differentiable geometric optics and automatic lens design | Apache-2.0 | 2026-08-12 |
| [DeepTrack 2.0](https://github.com/softmatterlab/DeepTrack2) | Microscopy, particle tracking, and optical characterization | MIT | 2026-08-11 |
| [diffractsim](https://github.com/rafael-fuente/diffractsim) | Differentiable diffraction simulation | MPL-2.0 | 2026-08-11 |
| [Dolphindes](https://github.com/physical-design-bounds/dolphindes) | Bounds and optimization for photonic inverse design | MIT | 2026-08-11 |
| [MAPS](https://github.com/ScopeX-ASU/MAPS) | Multi-fidelity AI photonic simulation and inverse design | MIT | 2026-08-11 |
| [pinn-shaper](https://github.com/rafael-fuente/pinn-shaper) | PINN-based flat-optics beam shaping | MPL-2.0 | 2026-08-11 |
| [TorchOptics](https://github.com/matthewfilipovich/torchoptics) | PyTorch Fourier-optics simulation and optimization | MIT | 2026-08-11 |
| [waveprop](https://github.com/ebezzam/waveprop) | Free-space propagation and holography models | MIT | 2026-08-11 |

### Agent Toolchain Components

These libraries provide deterministic simulation, propagation, ray-tracing,
and analysis capabilities that an optical agent can call and validate against.

| Project | Agent role | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [os-optics](https://github.com/JunLin615/os-optics) | Stateless, high-parallelism optical design and 3D ray-tracing engine for agent workflows, with 3,000+ real-world optical components, 1,200+ optical materials, MTF/PSF/tolerance analysis, and explicit validity bounds | Python / CLI | MIT | 2026-11-29 |
| [os-optics-lens](https://github.com/JunLin615/os-optics-lens) | Searchable library of 2,516 verified native optical prescriptions (2,535 configurations) with provenance for retrieval-seeded agent design starts | Python / CLI | MIT | 2026-11-29 |
| [HCIPy](https://github.com/ehpor/hcipy) | Optical propagation and high-contrast imaging simulation | Python | MIT | 2026-08-12 |
| [POPPY](https://github.com/spacetelescope/poppy) | Physical-optics propagation and point-spread-function analysis | Python | BSD-3-Clause | 2026-08-12 |
| [prysm](https://github.com/brandondube/prysm) | Physical optics, phase retrieval, aberration analysis, and ray tracing | Python | MIT | 2026-08-12 |
| [ray-optics](https://github.com/ricktu288/ray-optics) | Scriptable geometric-optics scene construction and ray simulation | Web / JavaScript | Apache-2.0 | 2026-08-12 |

## Hardware and PCB Design

This track covers IC/SoC physical design, analog layout, PCB schematic and
routing, design-rule checking, thermal analysis, and drawing review. FPGA RTL
generation and implementation are in [FPGA Engineering](#fpga-engineering).

### Schematic, PCB, and CAD Generation Papers

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2026 | ESWA | [Automation of PCB Autorouting via World-Model Reinforcement Learning and Freerouting Integration](https://doi.org/10.1016/j.eswa.2026.131424) | Freerouting-grounded PCB routing loop | 2026-08-12 |
| 2024 | MLCAD | [OpenROAD-Assistant: An Open-Source Large Language Model for Physical Design Tasks](https://doi.org/10.1145/3670474.3685960) | OpenROAD knowledge and script assistance | 2026-08-12 |
| 2024 | MLCAD | [An ML-aided Approach to Automatically Generate Schematic Symbols in PCB EDA Tools](https://doi.org/10.1145/3670474.3685944) | PCB schematic-symbol generation | 2026-08-12 |
| 2024 | ICCCAS | [Reinforcement Learning-Based Placement Method for Printed Circuit Board](https://doi.org/10.1109/ICCCAS62034.2024.10652635) | PCB component placement | 2026-08-12 |
| 2023 | ISPD | [Goal Driven PCB Synthesis Using Machine Learning and CloudScale Compute](https://doi.org/10.1145/3569052.3578907) | Constraint-driven PCB synthesis | 2026-08-12 |
| 2026 | arXiv | [SchGen: PCB Schematic Generation with Semantic-Grounded Code Representations](https://arxiv.org/abs/2605.30345) | Schematic generation | 2026-08-11 |
| 2026 | arXiv | [PCBSchemaGen: Constraint-Guided Schematic Design via LLM](https://arxiv.org/abs/2602.00510) | Constraint-guided schematic design | 2026-08-11 |
| 2026 | ICLR | [PCB-Bench: Benchmarking LLMs for Printed Circuit Board Placement and Routing](https://jdzhu19.github.io/publication/conference_2026iclr_li/conference_2026ICLR_Li.pdf) | PCB placement and routing benchmark | 2026-08-11 |
| 2024 | IEEE | [AI-Optimized Placement and Routing for PCB Design](https://ieeexplore.ieee.org/document/10568665) | PCB placement and routing | 2026-08-11 |
| 2024 | arXiv | [LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation](https://arxiv.org/abs/2401.12224) | EDA survey | 2026-08-11 |
| 2024 | arXiv | [CadVLM: Bridging Language and Vision in the Generation of Parametric CAD](https://arxiv.org/abs/2409.17457) | Drawing and CAD understanding | 2026-08-11 |
| 2023 | TCAD | [TRouter: Thermal-driven PCB Routing via Non-Local Crisscross Attention Networks](https://ieeexplore.ieee.org/abstract/document/10042057) | Thermal-aware routing | 2026-08-11 |
| 2023 | ASP-DAC | [DPRoute: Deep Learning Framework for Package Routing](https://doi.org/10.1145/3566097.3567902) | Package and board routing | 2026-08-11 |
| 2023 | NeurIPS Workshop | [CAD-LLM: Large Language Model for CAD Generation](https://neurips.cc/virtual/2023/75064) | Text-to-CAD | 2026-08-11 |
| 2022 | DAC | [Automated Accelerator Optimization Aided by Graph Neural Networks](https://doi.org/10.1145/3489517.3530409) | Hardware design-space exploration | 2026-08-11 |
| 2022 | ML4CAD | [A Thermal Machine Learning Solver for Chip Simulation](https://doi.org/10.1145/3551901.3556484) | Thermal simulation | 2026-08-11 |
| 2021 | NeurIPS | [On Joint Learning for Solving Placement and Routing in Chip Design](https://proceedings.neurips.cc/paper/2021/file/898aef0932f6aaecda27aba8e9903991-Paper.pdf) | Joint placement and routing | 2026-08-11 |
| 2021 | DAC | [AutoSVA: Democratizing Formal Verification of RTL Module Interactions](https://doi.org/10.1109/DAC18074.2021.9586118) | Design review and formal checks | 2026-08-11 |
| 2020 | ICCAD | [A Customized Graph Neural Network Model for Guiding Analog IC Placement](https://doi.org/10.1145/3400302.3415624) | Analog placement | 2026-08-11 |

### Agentic EDA and Hardware Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel](https://arxiv.org/abs/2612.46393) | Survey and L0–L5 taxonomy of recursive self-improvement in chip-design automation | 2027-01-02 |
| 2026 | arXiv preprint | [Agentic AI in System-on-Chip Design and Verification: A Survey](https://arxiv.org/abs/2612.44367) | Survey of agentic AI across the SoC design and verification lifecycle | 2027-01-02 |
| 2026 | arXiv preprint | [LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488) | LLM agents writing C++ place-and-route tools from scratch using PPA and verification feedback | 2027-01-02 |
| 2026 | arXiv preprint | [MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?](https://arxiv.org/abs/2612.35130) | Benchmark for agents building circuit-specific EDA tools across 15 circuits and 105 tasks | 2027-01-02 |
| 2026 | arXiv preprint | [NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation](https://arxiv.org/abs/2612.35246) | Tool-augmented LLM agent for gate-level netlist question answering, analysis, and transformation | 2027-01-02 |
| 2026 | arXiv preprint | [From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging](https://arxiv.org/abs/2612.34105) | ThermArena agent for autonomous hypothesis-driven thermal modeling in advanced packaging | 2027-01-02 |
| 2026 | arXiv preprint | [SILICONBENCH-V1.0: Benchmarking Agents on Full-Stack Front-to-Back Silicon Engineering](https://arxiv.org/abs/2612.20526) | Repository-level benchmark of full-stack front-to-back silicon engineering agents | 2027-01-02 |
| 2026 | arXiv preprint | [svlang-sdk: A Zero-Dependency Multi-Domain Compiler SDK for Modular VLSI Frontend Verification and EDA](https://arxiv.org/abs/2612.03431) | Zero-dependency compiler SDK with incremental queries and MCP/LSP/DAP services for agentic VLSI verification | 2026-12-04 |
| 2026 | arXiv preprint | [OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis](https://arxiv.org/abs/2611.38637) | Synthesizes 18K executable training environments from merged hardware PRs and post-trains agents with SFT and online GRPO | 2026-12-04 |
| 2026 | arXiv preprint | [TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration](https://arxiv.org/abs/2611.32255) | Copy-on-write live container forks that accelerate stateful agentic EDA exploration and DRC flows | 2026-12-04 |
| 2026 | arXiv preprint | [SiliconGym: A Versatile Reinforcement Learning Environment for Agentic EDA](https://arxiv.org/abs/2611.25658) | Cross-task RL environment for hardware design and verification | 2026-11-21 |
| 2026 | arXiv preprint | [PVTSizing 2.0: A Fast and Reliable Analog Circuit Sizing Operator for Agentic EDA Workflows](https://arxiv.org/abs/2611.22328) | Agentic analog sizing with PVT-corner optimizer | 2026-11-21 |
| 2026 | arXiv preprint | [Run, Read Back, Refine: Observation Fidelity in Execution-Grounded EDA Agents](https://arxiv.org/abs/2611.19056) | Execution-grounded EDA scripting across SKILL and Tcl | 2026-11-17 |
| 2026 | arXiv preprint | [ChipOmni: A General-Purpose AI Agent for Electronic Design Automation](https://arxiv.org/abs/2611.13020) | Closed-loop EDA agent from specification to GDSII | 2026-11-17 |
| 2026 | arXiv preprint | [ICLayout-Bench: Benchmarking LLM Agents for Custom Circuit Layout Design](https://arxiv.org/abs/2611.12982) | Custom analog layout agent benchmark | 2026-11-17 |
| 2026 | arXiv preprint | [Micius-Flash: Lightweight Agentic Intelligence for Engineering](https://arxiv.org/abs/2611.10015) | Engineering model with EDA and KiCad tool harness | 2026-11-17 |
| 2026 | arXiv preprint | [The Era of Vibe Tapeout: Dark Age or Golden Age for Analog Circuit Design?](https://arxiv.org/abs/2610.15240) | Analog schematic-to-layout tapeout agents | 2026-11-04 |
| 2026 | arXiv preprint | [When Algorithmic Exploration Becomes Cheap: A Case Study of Agentic Research in EDA](https://arxiv.org/abs/2610.10129) | Agentic EDA algorithm exploration | 2026-10-09 |
| 2026 | arXiv preprint | [Back to the Future: Rethinking EDA Infrastructure for Agentic Systems in Chip Design Verification](https://arxiv.org/abs/2610.06790) | Post-simulation verification and waveform debugging agents | 2026-10-09 |
| 2026 | arXiv preprint | [DRCY: Agentic Hardware Design Reviews](https://arxiv.org/abs/2603.15672) | Production PCB schematic design review | 2026-10-09 |
| 2026 | arXiv preprint | [ZhuLong: Execution-Grounded LLM Agent for EDA Scripting with Offline API Self-Exploration](https://arxiv.org/abs/2608.07925) | EDA scripting agent | 2026-08-12 |
| 2026 | arXiv preprint | [EDATracer: An Agentic Framework for Large-Scale EDA Artifact Analysis](https://arxiv.org/abs/2608.04032) | EDA artifact review | 2026-08-12 |
| 2026 | arXiv preprint | [Can AI Agents Really Complete RTL-to-GDS? Lessons from Benchmarking Tool-Interactive EDA Workflows](https://arxiv.org/abs/2607.17528) | End-to-end RTL-to-GDS agents | 2026-08-12 |
| 2026 | arXiv preprint | [SABLE: An NDA-Safe Closed-Loop LLM Framework for Analog Circuit Optimization in Industrial EDA Flows](https://arxiv.org/abs/2607.03701) | Analog circuit optimization | 2026-08-12 |
| 2025 | arXiv preprint | [AutoEDA: Enabling EDA Flow Automation through Microservice-Based LLM Agents](https://arxiv.org/abs/2508.01012) | EDA flow orchestration | 2026-08-12 |

### New PCB Agent and Multimodal Benchmark Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [AgentDRC: Multi-Agent Algorithms for Spatially-Aware Automated DRC Correction](https://arxiv.org/abs/2611.31876) | Spatially-aware multi-agent DRC correction with geometric and semantic constraint verification | 2026-12-04 |
| 2026 | arXiv preprint | [From Natural Language to Real Schematics: An Automated Workflow for Power Electronics Schematic Synthesis](https://arxiv.org/abs/2610.38201) | Verified power-electronics KiCad schematic synthesis | 2026-11-04 |
| 2026 | arXiv preprint | [RAC: A Relational Agent Contract for Constraint-Governed Engineering Tasks](https://arxiv.org/abs/2610.20935) | Contract-governed PCB placement, routing, and repair | 2026-11-04 |
| 2026 | arXiv preprint | [pcbGPT: Automatic PCB Schematic Synthesis from Natural Language Requirements](https://arxiv.org/abs/2606.01188) | Natural-language PCB schematic synthesis in KiCad | 2026-10-09 |
| 2026 | arXiv preprint | [OmniRouting: A Semantic-Coupled Multimodal Benchmark for Constraint-Aware Spatial Reasoning in PCB Routing](https://arxiv.org/abs/2608.04434) | PCB routing reasoning | 2026-08-12 |
| 2026 | arXiv preprint | [PCBWorld: A Benchmark Environment for Engine-Grounded PCB Design Automation](https://arxiv.org/abs/2607.05915) | Tool-interactive PCB agents | 2026-08-12 |
| 2026 | arXiv preprint | [OmniLayout: A Schematic-Coupled Multimodal Benchmark for Constraint-Aware Geometric Reasoning in PCB Layout](https://arxiv.org/abs/2607.03261) | PCB layout reasoning | 2026-08-12 |
| 2026 | arXiv preprint | [PCB-QA: Evaluating LLMs over the First Printed Circuit Board Design Question-Answer Dataset](https://arxiv.org/abs/2606.23704) | PCB design knowledge evaluation | 2026-08-12 |
| 2026 | arXiv preprint | [OmniSch: A Multimodal PCB Schematic Benchmark for Structured Diagram Visual Reasoning](https://arxiv.org/abs/2604.00270) | Schematic review and reasoning | 2026-08-12 |
| 2026 | arXiv preprint | [HWE-Bench: Can Language Models Perform Board-level Schematic Designs?](https://arxiv.org/abs/2603.18102) | Board-level schematic benchmark | 2026-08-12 |
| 2026 | arXiv preprint | [CircuitLM: A Multi-Agent LLM-Aided Design Framework for Generating Circuit Schematics from Natural Language Prompts](https://arxiv.org/abs/2601.04505) | Multi-agent schematic generation | 2026-08-12 |
| 2025 | arXiv preprint | [EEschematic: Multimodal-LLM Based AI Agent for Schematic Generation of Analog Circuit](https://arxiv.org/abs/2510.17002) | Analog schematic agent | 2026-08-12 |
| 2024 | arXiv preprint | [Schemato: An LLM for Netlist-to-Schematic Conversion](https://arxiv.org/abs/2411.13899) | Netlist-to-schematic conversion | 2026-08-12 |
| 2024 | arXiv preprint | [AmpAgent: An LLM-based Multi-Agent System for Multi-stage Amplifier Schematic Design](https://arxiv.org/abs/2409.14739) | Amplifier schematic design | 2026-08-12 |
| 2025 | arXiv preprint | [JARVIS: A Multi-Agent Code Assistant for High-Quality EDA Script Generation](https://arxiv.org/abs/2505.14978) | EDA script generation | 2026-08-12 |
| 2024 | arXiv preprint | [Agentic-HLS: An Agentic Reasoning Based High-Level Synthesis System Using Large Language Models](https://arxiv.org/abs/2412.01604) | HLS code and directive generation | 2026-08-12 |
| 2024 | arXiv preprint | [EDA-Aware RTL Generation with Large Language Models](https://arxiv.org/abs/2412.04485) | RTL generation with synthesis feedback | 2026-08-12 |
| 2024 | arXiv preprint | [Automatically Improving LLM-based Verilog Generation using EDA Tool Feedback](https://arxiv.org/abs/2411.11856) | Tool-grounded Verilog repair | 2026-08-12 |
| 2024 | arXiv preprint | [IICPilot: An Intelligent Integrated Circuit Backend Design Framework Using Open EDA](https://arxiv.org/abs/2407.12576) | Backend design automation | 2026-08-12 |
| 2024 | arXiv preprint | [Ask-EDA: A Design Assistant Empowered by LLM, Hybrid RAG and Abbreviation De-hallucination](https://arxiv.org/abs/2406.06575) | EDA design assistant | 2026-08-12 |
| 2023 | arXiv preprint | [ChatEDA: A Large Language Model Powered Autonomous Agent for EDA](https://arxiv.org/abs/2308.10204) | Autonomous EDA assistant | 2026-08-12 |

### Open-Source Projects

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [Cherry Blossom](https://github.com/cherryblossomhq/pcb-editor) | AI-native PCB design editor running Claude Code, Codex, or Gemini CLI in-app; KiCad/Altium/EAGLE import and Gerber/STEP export | AGPL-3.0-or-later | 2027-01-02 |
| [hardware-agent-kit](https://github.com/gabrielfrasantos/hardware-agent-kit) | Vendor-neutral KiCad 10 rules, agents, and skills for schematic-as-code, placement, routing, and design review | MIT | 2027-01-02 |
| [Kelvin](https://github.com/hridaya423/kelvin) | Rust PCB design suite compatible with KiCad 10 projects, with built-in autorouter and MCP server for AI agents | GPL-3.0-or-later | 2027-01-02 |
| [Micius-Flash](https://github.com/Zhiman-BJ/Micius-Flash) | 27B engineering VLM with inference code and SemiBench, Semiconductor Agent, and PCB Agent evaluation suites | Apache-2.0 (code; weights restricted) | 2026-12-04 |
| [pcb-layout-llm](https://github.com/Ssbullock/pcb-layout-llm) | Fine-tuned Qwen2.5-Coder-32B LoRA (SFT + GRPO) for KiCad PCB architectural planning, routing-strategy generation, and a 23-board blind benchmark | None (unlicensed) | 2026-11-24 |
| [Copper](https://github.com/claynicholson/copper-kicad-mcp) | MCP server with 31 tools for KiCad schematic, parts, routing, ERC/DRC, and fab-file export | MIT | 2026-11-21 |
| [Copperhead](https://github.com/copperheadhq/copperhead) | Spec- and verification-gated AI agent for KiCad PCB design, documentation, and ERC/DRC checks | Apache-2.0 | 2026-11-21 |
| [KiCad Happy](https://github.com/aklofas/kicad-happy) | Agent skills and analyzers for KiCad schematic/PCB review, EMC, SPICE, sourcing, and fabrication | MIT | 2026-11-21 |
| [Backplane](https://github.com/BackplaneWorks/Backplane) | Agentic hardware workspace with KiCad/FreeCAD viewers and KiCad IPC APIs for agent edits | MIT | 2026-11-04 |
| [BEHAVE](https://github.com/joel-wu/BEHAVE) | Joint RTL and behavior-model design, verification, and self-improvement agents with an executable simulator | None (unlicensed) | 2026-11-04 |
| [PCBWorld](https://github.com/LGAI-Research/PCBWorld) | KiCad-grounded RL and LLM agent environment for PCB routing with engine DRC feedback | BSD-3-Clause (engine GPLv3) | 2026-10-09 |
| [CircuitLM](https://github.com/Khandakar227/circuitlm) | Multi-agent natural-language-to-schematic generation | MIT | 2026-08-12 |
| [KiCad MCP](https://github.com/lamaalrajih/kicad-mcp) | Agent access to KiCad schematics, boards, footprints, and design checks | MIT | 2026-08-12 |
| [ALIGN](https://github.com/ALIGN-analoglayout/ALIGN-public) | Analog schematic-to-layout automation | BSD-3-Clause | 2026-08-11 |
| [DeepPCB KiCad plugin](https://github.com/instadeepai/deeppcb-kicad-plugin) | AI-assisted PCB layout workflows in KiCad | Apache-2.0 | 2026-08-11 |
| [DREAMPlace](https://github.com/limbo018/DREAMPlace) | GPU-accelerated placement optimization | BSD-3-Clause | 2026-08-11 |
| [KiCad](https://github.com/KiCad/kicad-source-mirror) | Schematic capture, PCB layout, DRC, and 3D inspection foundation | GPL-3.0 | 2026-08-11 |
| [KiCad Copilot](https://github.com/biosshot/kicad-copilot) | LLM assistant for KiCad projects | MIT | 2026-08-11 |
| [MAGICAL](https://github.com/magical-eda/MAGICAL) | Machine-learning-assisted analog layout | BSD-3-Clause | 2026-08-11 |
| [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) | Automated RTL-to-GDS design flow | Apache-2.0 | 2026-08-11 |
| [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) | Placement, routing, timing, and physical-design automation | BSD-3-Clause | 2026-08-11 |
| [PCBFlow](https://github.com/NijoP/pcbflow) | Programmatic PCB generation and layout | MIT | 2026-08-11 |
| [SchGen](https://github.com/microsoft/SchGen) | Semantic-grounded-code PCB schematic generation | MIT | 2026-08-11 |

### Agent Toolchain Components

| Project | Agent role | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [eda-agent](https://github.com/salitronic/eda-agent) | Agent-controlled Altium, KiCad, and EasyEDA Pro schematic/PCB editing, review, audits, placement, and panelization | MCP / EDA APIs | Apache-2.0 | 2026-08-12 |
| [freerouting](https://github.com/freerouting/freerouting) | PCB autorouting backend for DSN/SES-based board workflows | CLI / GUI | GPL-3.0 | 2026-08-12 |
| [KLayout](https://github.com/KLayout/klayout) | Scriptable GDS/OASIS layout viewing, editing, DRC, and extraction | Python / Ruby / GUI | GPL-3.0 | 2026-08-12 |
| [LibrePCB](https://github.com/LibrePCB/LibrePCB) | Schematic capture, PCB layout, library management, and manufacturing export | GUI / CLI | GPL-3.0 | 2026-08-12 |
| [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) | Static timing analysis and timing-report feedback for chip-design agents | Tcl / CLI | GPL-3.0 | 2026-08-12 |
| [SKiDL](https://github.com/devbisme/skidl) | Programmatic circuit and netlist generation with electrical-rule checks | Python | MIT | 2026-08-12 |

### Datasets and Code with Unclear Licensing

- [CircuitNet](https://circuitnet.github.io/) — EDA datasets for
  congestion, timing, power, and IR-drop prediction. The repository does not
  currently expose a standard software license; verify terms before reuse.
- [PCBSchemaGen](https://github.com/Sthyao/PCBSchemaGen) — research code for the
  2026 schematic-generation paper; no explicit repository license was found.
- [Pro-CAD](https://github.com/BoYuanVisionary/Pro-CAD) — official code for
  proactive requirements clarification and text-to-CAD generation; no explicit
  repository license was found.

### Commercial EDA Signals

These proprietary systems are tracked as evidence of industry adoption, not as
open-source recommendations. Vendor claims should be validated independently.

| Product | Engineering workflow | Status | Added |
|:---|:---|:---:| :---: |
| [Knit](https://knitpcb.com/en/) | Engineer-guided PCB component placement and trace routing in Altium Designer and Cadence Allegro | Free Trial on request | 2026-12-17 |
| [Cadence AuraStack AI Super Agent](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis/aurastack-ai-super-agent.html) | PCB and advanced-package planning, constraints, implementation, DFM, and multiphysics orchestration | Announced | 2026-08-12 |
| [Siemens Fuse EDA AI Agent](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/) | Semiconductor, 3D-IC, and PCB design, verification, and sign-off workflows | Production | 2026-08-12 |
| [Synopsys AgentEngineer](https://www.synopsys.com/ai/agentic-ai.html) | RTL, lint, testbench, and verification workflows | Production | 2026-08-12 |

## Structural and CAD Engineering

The structural track includes generative CAD, topology and thickness-aware
design, load/stress prediction, finite-element surrogates, physics-informed
simulation, and drawing/BIM review.

### Agentic CAD and Structural Design Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [AIDA automates multi-part CAD assembly geometric design from open-ended functional intent](https://arxiv.org/abs/2612.33261) | Supervisor-expert multi-agent framework for multi-part CAD assembly design from functional intent | 2027-01-02 |
| 2026 | arXiv preprint | [Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](https://arxiv.org/abs/2612.39734) | 1,104-task benchmark and agentic harness for 3D code generation | 2027-01-02 |
| 2026 | arXiv preprint | [Agentic System for Auditable Geometry Repair, Defeaturing, and Mesh Generation for Finite Element Analysis](https://arxiv.org/abs/2612.40126) | Geo2FEA agent for auditable CAD repair, defeaturing, and FEA mesh generation | 2027-01-02 |
| 2026 | arXiv preprint | [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444) | Engineer-workflow action space and benchmark for text-to-part, three-view reconstruction, and kinematic assembly generation | 2026-12-04 |
| 2026 | arXiv preprint | [Controllable CAD Generation and Interactive Editing of Fluid Rotors](https://arxiv.org/abs/2611.33617) | VaneCraft agent framework for controllable rotor CAD generation, inversion, and interactive parametric editing | 2026-12-04 |
| 2026 | arXiv preprint | [AI agents can redesign engineering parts with more than a thousand CAD parameters and nonlinear simulations](https://arxiv.org/abs/2611.26003) | Simulation-driven redesign of 1650-parameter CAD parts | 2026-11-21 |
| 2026 | arXiv preprint | [Can It Actually Work? Synthesizing Functional CAD Mechanisms](https://arxiv.org/abs/2610.26861) | Simulation-verified functional CAD mechanism synthesis | 2026-11-04 |
| 2026 | arXiv preprint | [Vision2CAD: A Visual Agent Harness for Explicit Geometry Referencing and Localization in Parametric CAD Modeling](https://arxiv.org/abs/2609.22688) | Visual agent harness for parametric CAD modeling | 2026-10-09 |
| 2026 | arXiv preprint | [RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation](https://arxiv.org/abs/2608.05714) | State-aware CAD repair | 2026-08-12 |
| 2026 | arXiv preprint | [TraceCAD: Trace-Guided Repair for Agentic CAD Generation](https://arxiv.org/abs/2608.03062) | Execution-trace CAD repair | 2026-08-12 |
| 2026 | arXiv preprint | [CADIR: A Cross-Backend Editable Intermediate Representation for Agentic CAD Generation](https://arxiv.org/abs/2608.00891) | Cross-CAD-backend generation | 2026-08-12 |
| 2026 | arXiv preprint | [ArtisanCAD: An Industrial-Level CAD Agent with Expert-Grounded Knowledge Distillation](https://arxiv.org/abs/2607.05750) | Industrial CAD agent | 2026-08-12 |
| 2026 | arXiv preprint | [ASSEMCAD: Production-Ready CAD Assembly Generation from Natural Language](https://arxiv.org/abs/2607.05123) | Assembly generation with mating constraints | 2026-08-12 |
| 2026 | arXiv preprint | [AgentsCAD: Automated Design for Manufacturing of FDM Parts via Multi-Agent LLM Reasoning and Geometric Feature Recognition](https://arxiv.org/abs/2607.02448) | Design for additive manufacturing | 2026-08-12 |
| 2026 | arXiv preprint | [Embodied CAD: Solver-Grounded LLM Agents for Parametric B-Rep Assembly Modeling](https://arxiv.org/abs/2606.31252) | Parametric assembly modeling | 2026-08-12 |
| 2026 | arXiv preprint | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368) | CAD generation and editing | 2026-08-12 |
| 2026 | arXiv preprint | [Physics-in-the-Loop: A Hybrid Agentic Architecture for Validated CAD Engineering Design](https://arxiv.org/abs/2605.19717) | Physics-validated CAD design | 2026-08-12 |
| 2026 | arXiv preprint | [Self-Improving CAD Generation Agents with Finite Element Analysis as Feedback](https://arxiv.org/abs/2605.17448) | FEA-in-the-loop CAD optimization | 2026-08-12 |
| 2026 | arXiv preprint | [Zero-to-CAD: Agentic Synthesis of Interpretable CAD Programs at Million-Scale Without Real Data](https://arxiv.org/abs/2604.24479) | Large-scale CAD program synthesis | 2026-08-12 |
| 2026 | arXiv preprint | [ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation](https://arxiv.org/abs/2604.10992) | Articulated assembly design | 2026-08-12 |
| 2026 | arXiv preprint | [TOOLCAD: Exploring Tool-Using Large Language Models in Text-to-CAD Generation with Reinforcement Learning](https://arxiv.org/abs/2604.07960) | Tool-using text-to-CAD agent | 2026-08-12 |
| 2026 | arXiv preprint | [CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation](https://arxiv.org/abs/2603.26512) | Geometry-validated CAD generation | 2026-08-12 |
| 2026 | arXiv preprint | [Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation](https://arxiv.org/abs/2602.03045) | Interactive requirements clarification | 2026-08-12 |
| 2025 | arXiv preprint | [CADDesigner: Conceptual CAD Model Generation with a General-Purpose Agent](https://arxiv.org/abs/2508.01031) | Conceptual CAD generation | 2026-08-12 |
| 2025 | arXiv preprint | [cadrille: Multi-modal CAD Reconstruction with Reinforcement Learning](https://arxiv.org/abs/2505.22914) | CAD reconstruction from images, point clouds, and text | 2026-08-12 |
| 2025 | arXiv preprint | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://arxiv.org/abs/2505.04481) | Parametric CAD command generation | 2026-08-12 |
| 2025 | arXiv preprint | [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417) | Collaborative CAD design | 2026-08-12 |
| 2024 | arXiv preprint | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.13810) | General CAD task assistant | 2026-08-12 |
| 2024 | arXiv preprint | [Text2CAD: Generating Sequential CAD Models from Beginner-to-Expert Level Text Prompts](https://arxiv.org/abs/2409.17106) | Text-to-parametric-CAD generation | 2026-08-12 |

### Additional CAD Assembly Agents and Representations

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [Nova3D: Code-Native Generation of Programmable 3D Assets](https://arxiv.org/abs/2607.22738) | Code-native assets with assembly trees and joints | 2026-09-02 |
| 2026 | arXiv preprint | [Agent-Aided Design for Dynamic CAD Models](https://arxiv.org/abs/2604.15184) | Dynamic assembly generation with solver and visual feedback | 2026-09-02 |
| 2026 | arXiv preprint | [PR-CAD: Progressive Refinement for Unified Controllable and Faithful Text-to-CAD Generation with Large Language Models](https://arxiv.org/abs/2604.19773) | Unified CAD generation and editing agent | 2026-09-02 |
| 2026 | arXiv preprint | [Shape of Thought: Progressive Object Assembly via Visual Chain-of-Thought](https://arxiv.org/abs/2601.21081) | Progressive part-level assembly reasoning | 2026-09-02 |
| 2025 | arXiv preprint | [HistCAD: A Constraint-Aware Parametric History-Based CAD Representation, Dataset, and Benchmark with Industrial Complexity](https://arxiv.org/abs/2602.19171) | Constraint-aware parametric history representation | 2026-09-02 |
| 2023 | arXiv preprint | [What's in a Name? Evaluating Assembly-Part Semantic Knowledge in Language Models through User-Provided Names in CAD Files](https://arxiv.org/abs/2304.14275) | Assembly-part semantic retrieval and reasoning | 2026-09-02 |

### CAD Assembly Generation, Planning, and Joint Reasoning

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | Journal of Intelligent Manufacturing | [A Cognitive Behavior Based Autonomous and Integrated CAD Assembly Path Planning Method for Precision Products](https://doi.org/10.1007/s10845-026-02811-9) | Assembly path planning | 2026-09-02 |
| 2026 | Applied Soft Computing | [Intelligent Generation and Reasoning Method for Aviation Assembly Knowledge Graph Based on Joint Knowledge Embedding Learning](https://doi.org/10.1016/j.asoc.2025.114140) | Assembly knowledge-graph generation and reasoning | 2026-09-02 |
| 2024 | IEEE CASE | [CAD-Informed Uncertainty-Aware Sequence and Motion Planning for Robotic Assembly](https://doi.org/10.1109/CASE59546.2024.10711666) | CAD-aware assembly sequence and motion planning | 2026-09-02 |
| 2024 | Computer-Aided Design and Applications | [Liaison-Based Enriched CAD Model Representation for Assembly Tasks](https://doi.org/10.14733/cadaps.2024.1045-1062) | Assembly graph and liaison representation | 2026-09-02 |
| 2024 | CAD'24 | [Effective GA Operator for Product Assembly Sequence Planning](https://doi.org/10.14733/cadaps.2024.713-728) | Assembly sequence planning | 2026-09-02 |
| 2024 | IHCIT | [Research on Automatic Generation of Assembly Process Based on Graph Embedding](https://doi.org/10.1117/12.3049686) | Assembly-process graph generation | 2026-09-02 |

### CAD Part Retrieval and Interface Detection

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | Computers & Graphics | [SLOT-GNN: A Hierarchical Graph Neural Network for Missing Part Retrieval in CAD Assemblies](https://doi.org/10.1016/j.cag.2026.104686) | Missing-part retrieval in assemblies | 2026-09-02 |
| 2025 | Journal of Computational Design and Engineering | [CADCL: Reconstruct Parametric CAD Models from B-Rep via Contrastive Learning](https://doi.org/10.1093/jcde/qwaf102) | B-Rep retrieval and parametric reconstruction | 2026-09-02 |
| 2025 | Journal of WSCG | [CAD-RAG: A Multi-Modal Retrieval Augmented Framework for User Editable 3D CAD Model Generation](https://doi.org/10.24132/jwscg.2025-11) | Retrieval-augmented CAD generation | 2026-09-02 |
| 2024 | International Conference on Multimedia Retrieval | [Parametric CAD Primitive Retrieval via Multi-Modal Fusion and Deep Hashing](https://doi.org/10.1145/3652583.3658041) | Parametric primitive retrieval | 2026-09-02 |
| 2024 | International Journal of Advanced Manufacturing Technology | [Retrieval of CAD Part Models Complying with Design Specification Using a Relational Design Rule-Embedded BOM](https://doi.org/10.1007/s00170-024-13990-1) | Specification-aware part retrieval | 2026-09-02 |
| 2024 | International Journal of Computer Integrated Manufacturing | [A Review and Assessment of 3D CAD Model Retrieval in Machine-Part Design](https://doi.org/10.1080/0951192X.2024.2382196) | CAD retrieval survey | 2026-09-02 |

### Parametric CAD Generation and Reconstruction Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [CADre: Agentic CAD Reverse Engineering via Programmatic Geometry Inspection](https://arxiv.org/abs/2612.41858) | Multi-agent CAD reverse engineering through programmatic geometry inspection and rendering | 2027-01-02 |
| 2026 | arXiv preprint | [Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts](https://arxiv.org/abs/2612.40423) | JunctionAgent giving coding agents junction-level geometric evidence for thin-walled part reconstruction | 2027-01-02 |
| 2026 | arXiv preprint | [BrepRevise: Agentic Mesh-to-B-rep Reconstruction via 3D Feedback-Guided Surface Instance Refinement](https://arxiv.org/abs/2612.26389) | Agentic mesh-to-B-rep reconstruction with 3D feedback-guided surface instance refinement | 2027-01-02 |
| 2026 | arXiv preprint | [CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation](https://arxiv.org/abs/2611.37262) | Executable-recipe data engine producing B-Rep parts, drawings, annotations, and assemblies with deterministic evaluation | 2026-12-04 |
| 2026 | arXiv preprint | [CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference](https://arxiv.org/abs/2611.22563) | Locally-run VLM agent that reconstructs editable CadQuery or FreeCAD programs from meshes using geometric instruments | 2026-12-04 |
| 2026 | arXiv preprint | [CADFather: Autonomous CAD Reconstruction through Coordinated Tool Use](https://arxiv.org/abs/2610.09127) | Tool-coordinated parametric CAD reconstruction from meshes | 2026-11-21 |
| 2026 | arXiv preprint | [Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning](https://arxiv.org/abs/2610.15681) | Sketch-and-text to parametric CAD code | 2026-11-04 |
| 2026 | arXiv preprint | [VisCAD: A Foundation Model Suite with Multimodal Industrial CAD Intelligence](https://arxiv.org/abs/2609.03811) | Industrial part-level and assembly-level CAD generation | 2026-10-09 |
| 2026 | arXiv preprint | [CADENA: Stepwise CAD Reverse Engineering](https://arxiv.org/abs/2608.00799) | Stepwise mesh-to-parametric-CAD reconstruction | 2026-08-12 |
| 2026 | arXiv preprint | [HierCAD: Hierarchical Text-to-CAD Design via Structure Alignment and Parameter Grounding](https://arxiv.org/abs/2607.11339) | Hierarchical text-to-CAD generation | 2026-08-12 |
| 2026 | arXiv preprint | [SOV-CAD: Stepwise Orthographic Views Guided CAD Modeling Sequence Reconstruction](https://arxiv.org/abs/2607.04119) | Orthographic-view-to-CAD-sequence reconstruction | 2026-08-12 |
| 2026 | arXiv preprint | [UniCAD: A Unified Benchmark and Universal Model for Multi-Modal Multi-Task CAD](https://arxiv.org/abs/2606.05058) | Multimodal CAD generation and understanding | 2026-08-12 |
| 2026 | arXiv preprint | [CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization](https://arxiv.org/abs/2605.01171) | Editable CAD program recovery from meshes | 2026-08-12 |
| 2026 | arXiv preprint | [CADReasoner: Iterative Program Editing for CAD Reverse Engineering](https://arxiv.org/abs/2603.29847) | Iterative CAD program reconstruction and repair | 2026-08-12 |
| 2026 | arXiv preprint | [GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback](https://arxiv.org/abs/2603.27448) | Geometry-grounded image-to-CAD synthesis | 2026-08-12 |
| 2026 | arXiv preprint | [Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding](https://arxiv.org/abs/2603.11831) | Text-to-CAD with B-Rep primitive grounding | 2026-08-12 |
| 2026 | arXiv preprint | [DreamCAD: Scaling Multi-modal CAD Generation using Differentiable Parametric Surfaces](https://arxiv.org/abs/2603.05607) | Editable B-Rep generation from multimodal input | 2026-08-12 |
| 2026 | arXiv preprint | [STEP-LLM: Generating CAD STEP Models from Natural Language with Large Language Models](https://arxiv.org/abs/2601.12641) | Natural-language-to-STEP generation | 2026-08-12 |
| 2025 | arXiv preprint | [From Intent to Execution: Multimodal Chain-of-Thought Reinforcement Learning for Precise CAD Code Generation](https://arxiv.org/abs/2508.10118) | Precise multimodal CAD code generation | 2026-08-12 |
| 2025 | arXiv preprint | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://arxiv.org/abs/2505.14646) | Image-to-CAD code generation | 2026-08-12 |
| 2025 | arXiv preprint | [Text-to-CadQuery: A New Paradigm for CAD Generation with Scalable Large Model Capabilities](https://arxiv.org/abs/2505.06507) | Text-to-CadQuery program generation | 2026-08-12 |
| 2024 | arXiv preprint | [TransCAD: A Hierarchical Transformer for CAD Sequence Inference from Point Clouds](https://arxiv.org/abs/2407.12702) | Point-cloud-to-CAD-sequence reconstruction | 2026-08-12 |
| 2021 | arXiv preprint | [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://arxiv.org/abs/2105.09492) | CAD command-sequence generation baseline | 2026-08-12 |

### Parametric CAD Agents, VLMs, and Tool-Augmented Generation

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | AAAI | [ReCAD: Reinforcement Learning Enhanced Parametric CAD Model Generation with Vision-Language Models](https://doi.org/10.1609/aaai.v40i8.37544) | RL-enhanced parametric CAD generation | 2026-09-02 |
| 2026 | CAD'26 | [Iterative Generation of Feature-Based CAD Models Using an LLM with Domain-Specific Constraints](https://doi.org/10.14733/cadconfp.2026.7-13) | Constraint-aware feature-tree generation | 2026-09-02 |
| 2026 | CAD'26 | [Vision-Language Assisted CAD Querying: ROI Localization and Iterative Program Synthesis for Feature Recognition](https://doi.org/10.14733/cadconfp.2026.100-105) | VLM CAD feature querying | 2026-09-02 |
| 2026 | Journal of Mechanical Design | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/1.4071305) | Open VLM for CAD code generation | 2026-09-02 |
| 2025 | ICCV | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://doi.org/10.1109/ICCV51701.2025.00684) | Tool-using CAD VLM | 2026-09-02 |
| 2025 | CVPR | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://doi.org/10.1109/CVPR52734.2025.01730) | LLM parametric model generation | 2026-09-02 |
| 2025 | Computer-Aided Design | [CADInstruct: A Multimodal Dataset for Natural Language-Guided CAD Program Synthesis](https://doi.org/10.1016/j.cad.2025.103926) | Dataset for CAD program synthesis | 2026-09-02 |
| 2025 | DAC | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/DETC2025-169758) | Vision-language CAD code generation | 2026-09-02 |
| 2025 | MODELSWARD | [Iterative Diagnosis-Driven Augmented Generation (IDDAG) for Programmatic 3D CAD](https://doi.org/10.5220/0013443500003896) | Execution-diagnosis-driven CAD repair | 2026-09-02 |

### CAD Constraint Solving, Program Synthesis, and B-Rep Learning

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | Discover Artificial Intelligence | [Heterogeneous Multi-Expert Collaborative Reinforcement Learning for Automated CAD Program Synthesis from Engineering Drawings](https://doi.org/10.1007/s44163-026-01731-0) | Drawing-to-CAD program synthesis | 2026-09-02 |
| 2026 | Procedia CIRP | [Automatic Reverse Engineering of Parametric CAD Models from Multi-View 2D Projections Using Deep Learning](https://doi.org/10.1016/j.procir.2026.05.223) | Multi-view parametric reconstruction | 2026-09-02 |
| 2026 | CAD'26 | [Design and Implementation of a Transparent Geometric Constraint Solver](https://doi.org/10.14733/cadconfp.2026.39-43) | Geometric constraint solving | 2026-09-02 |
| 2025 | Computer-Aided Design and Applications | [Graph Constructive Geometric Constraint Solving: Challenges and Machine Learning](https://doi.org/10.14733/cadaps.2025.995-1006) | Learning-assisted constraint solving | 2026-09-02 |
| 2024 | CVPR | [CAD-SIGNet: CAD Language Inference from Point Clouds Using Layer-Wise Sketch Instance Guided Attention](https://doi.org/10.1109/CVPR52733.2024.00451) | Point-cloud-to-CAD language inference | 2026-09-02 |
| 2023 | IJCAI | [CADParser: A Learning Approach of Sequence Modeling for B-Rep CAD](https://doi.org/10.24963/ijcai.2023/200) | B-Rep sequence modeling | 2026-09-02 |
| 2023 | CAD'23 | [A Procedure for Identifying Planes and Axes of Symmetry Candidates in B-rep CAD Models](https://doi.org/10.14733/cadconfp.2023.297-301) | B-Rep feature and symmetry detection | 2026-09-02 |
| 2022 | CAD'22 | [Computer-Aided Detection of Exact Reflection and Axisymmetry in B-rep CAD Models](https://doi.org/10.14733/cadconfp.2022.251-256) | B-Rep interface and symmetry analysis | 2026-09-02 |

### Topology Optimization and Structural Design Papers

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv | [Developing Large Language Model for BIM-based Design with Domain Knowledge](https://arxiv.org/abs/2602.20812) | BIM design assistant | 2026-08-11 |
| 2025 | arXiv | [Optimize Any Topology: A Foundation Model for Shape- and Resolution-Agnostic Topology Optimization](https://arxiv.org/abs/2510.23667) | Foundation model for topology optimization | 2026-08-11 |
| 2025 | arXiv | [Generative Topology Optimization: Exploring Diverse Solutions in Engineering Design](https://arxiv.org/abs/2502.13174) | Diverse generative design | 2026-08-11 |
| 2025 | NeurIPS | [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://arxiv.org/abs/2505.21877) | Parametric CAD generation | 2026-08-11 |
| 2024 | arXiv | [Structural Design Through Reinforcement Learning](https://arxiv.org/abs/2407.07288) | Structural member/layout design | 2026-08-11 |
| 2024 | arXiv | [Multi-scale Topology Optimization using Neural Networks](https://arxiv.org/abs/2404.08708) | Multi-scale topology optimization | 2026-08-11 |
| 2024 | arXiv | [A Dual Physics-Informed Neural Network for Topology Optimization](https://arxiv.org/abs/2410.14342) | Physics-constrained optimization | 2026-08-11 |
| 2024 | arXiv | [NITO: Neural Implicit Fields for Resolution-free Topology Optimization](https://arxiv.org/abs/2402.05073) | Resolution-free topology | 2026-08-11 |
| 2023 | FEAD | [A Finite-Element-Informed Neural Network for Parametric Simulation in Structural Mechanics](https://doi.org/10.1016/j.finel.2022.103904) | Load and response surrogate | 2026-08-11 |
| 2023 | NeurIPS Workshop | [TopologyGAN: Topology Optimization Using Generative Adversarial Networks](https://arxiv.org/abs/2003.04685) | Generative topology optimization | 2026-08-11 |
| 2022 | SMO | [Deep Learning Accelerated Topology Optimization with Inherent Control of Image Quality](https://doi.org/10.1007/s00158-022-03433-4) | Fast topology generation | 2026-08-11 |
| 2022 | SMO | [Accelerated Topology Optimization Design of 3D Structures Based on Deep Learning](https://doi.org/10.1007/s00158-022-03194-0) | 3D structural design | 2026-08-11 |
| 2021 | Nature Machine Intelligence | [Learning Nonlinear Operators via DeepONet](https://doi.org/10.1038/s42256-021-00302-5) | Simulation surrogate and operator learning | 2026-08-11 |

### CAE and Simulation Agent Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing](https://arxiv.org/abs/2602.17607) | Multi-agent design, coding, and residual-based verification of classical numerical PDE solvers | 2026-11-19 |
| 2026 | arXiv preprint | [What Do CAE Simulation Agents Really Need Beyond a Generic Harness?](https://arxiv.org/abs/2609.03718) | Single-agent CAE harness ablations on FoamBench | 2026-10-09 |
| 2025 | arXiv preprint | [Foam-Agent 2.0: An End-to-End Composable Multi-Agent Framework for Automating CFD Simulation in OpenFOAM](https://arxiv.org/abs/2509.18178) | Composable OpenFOAM workflow automation | 2026-08-12 |
| 2025 | arXiv preprint | [CFDagent: A Language-Guided, Zero-Shot Multi-Agent System for Complex Flow Simulation](https://arxiv.org/abs/2507.23693) | Autonomous CFD case generation and execution | 2026-08-12 |
| 2025 | arXiv preprint | [ChatCFD: An LLM-Driven Agent for End-to-End CFD Automation with Structured Knowledge and Reasoning](https://arxiv.org/abs/2506.02019) | End-to-end CFD workflow | 2026-08-12 |
| 2025 | arXiv preprint | [OpenFOAMGPT: a RAG-Augmented LLM Agent for OpenFOAM-Based Computational Fluid Dynamics](https://arxiv.org/abs/2501.06327) | OpenFOAM knowledge and case assistance | 2026-08-12 |
| 2024 | arXiv preprint | [MetaOpenFOAM: an LLM-based multi-agent framework for CFD](https://arxiv.org/abs/2407.21320) | Multi-agent OpenFOAM workflow | 2026-08-12 |

### CAE Solver and Feedback-Loop Papers

These papers document recent deterministic solver capabilities that can serve
as execution and validation backends for structural-engineering agents.

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2024 | IJHPCA | [High-Performance Finite Elements with MFEM](https://doi.org/10.1177/10943420241261981) | Scalable finite-element execution backend | 2026-08-12 |
| 2023 | CMC | [Fundamental Study on Fracture Analysis of Concrete Materials Using OpenRadioss](https://doi.org/10.1299/jsmecmd.2023.36.OS-0601) | OpenRadioss concrete-fracture simulation | 2026-08-12 |
| 2022 | IJHPCA | [Matrix-Free Approaches for GPU Acceleration of a High-Order Finite Element Hydrodynamics Application Using MFEM, Umpire, and RAJA](https://doi.org/10.1177/10943420221100262) | GPU-accelerated simulation feedback | 2026-08-12 |
| 2021 | CAMWA | [MFEM: A Modular Finite Element Methods Library](https://doi.org/10.1016/j.camwa.2020.06.009) | Modular structural and multiphysics solving | 2026-08-12 |

### CAD Benchmarks and Reality Checks

| Year | Venue / source | Benchmark | What it tests | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332) | 130 professional CAD workflow tasks across mechanical, architectural, circuit, and PCB domains | 2027-01-02 |
| 2026 | arXiv preprint | [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526) | Native CAD benchmark with machine-checkable requirements and agentic evaluation across text-to-CAD, drawing-to-CAD, and family modification | 2026-12-04 |
| 2026 | arXiv preprint | [CivilCADBench: Benchmarking Multimodal LLMs for Understanding, Reconstructing, and Designing Civil Engineering Drawing Sets](https://arxiv.org/abs/2611.28853) | Real infrastructure drawing sets for multimodal understanding, editable CAD reconstruction, and civil design | 2026-12-04 |
| 2026 | arXiv preprint | [Done Is Not Correct: Measuring Silent Failures and Self-Verification Calibration When LLM Agents Take CAD Actions](https://arxiv.org/abs/2611.10063) | CAD action silent-failure and claim-calibration benchmark | 2026-11-17 |
| 2026 | arXiv preprint | [Assessing the CAD Capabilities of General-Purpose AI Models: A Case Study of GPT-6 Astra](https://arxiv.org/abs/2610.24451) | General-purpose AI across CAD understanding, generation, editing, and evaluation | 2026-11-04 |
| 2026 | arXiv preprint | [LMBuild: Evaluating LLM Agents for Generating Buildable and Functional Structures](https://arxiv.org/abs/2610.04292) | Buildable and functional assembled structures | 2026-11-04 |
| 2026 | arXiv preprint | [CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design](https://arxiv.org/abs/2609.16251) | Long-horizon FreeCAD computer use with executable engineering checks | 2026-10-09 |
| 2026 | arXiv preprint | [Text2CAD-Bench: A Benchmark for LLM-based Text-to-Parametric CAD Generation](https://arxiv.org/abs/2605.18430) | Text-to-CAD generation from simple parts to complex topology | 2026-08-12 |
| 2026 | arXiv preprint | [MUSE: Benchmarking Manufacturable, Functional, and Assemblable Text-to-CAD Generation](https://arxiv.org/abs/2605.28579) | Manufacturability, functionality, and assemblability of generated B-Rep parts | 2026-08-12 |
| 2026 | arXiv preprint | [CADBench: A Multimodal Benchmark for AI-Assisted CAD Program Generation](https://arxiv.org/abs/2605.10873) | CAD program generation across increasing geometric complexity | 2026-08-12 |
| 2026 | arXiv preprint | [BenchCAD: A Comprehensive, Industry-Standard Benchmark for Programmatic CAD](https://arxiv.org/abs/2605.10865) | Executability and parametric structure of industrial-style CAD programs | 2026-08-12 |
| 2026 | arXiv preprint | [Text-to-CAD Evaluation with CADTests](https://arxiv.org/abs/2605.07807) | Functional requirements tested directly on generated geometry | 2026-08-12 |

Visual similarity is insufficient for engineering CAD. Evaluation should also
cover execution success, editable feature history, constraints, assemblies,
manufacturability, and behavior under downstream analysis.

### Agentic CAD Projects

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [CAD/CAE Copilot](https://github.com/armpro24-blip/cad-cae-copilot) | Local MCP server and workbench for build123d/OpenCASCADE CAD, CalculiX FEA, parametric edits, and engineering reports | MIT | 2027-01-02 |
| [CADMAGEDDON](https://github.com/kulibinai/cadmageddon) | Local VLM agent reconstructing editable CadQuery or FreeCAD CAD programs from meshes with geometric fitting instruments | MIT | 2026-12-04 |
| [new-acad](https://github.com/Jjo37/new-acad) | In-app AI assistant for AutoCAD and Civil 3D with 274 MCP tools and 420 plugin methods for surfaces, alignments, corridors, and pipe networks | MIT | 2026-12-04 |
| [SolidWorks GPT Plugin](https://github.com/Erfouni/solidworks-GPT-plugin) | Codex agent skills for SolidWorks that confirm units, tolerances and design rules before modeling and gate delivery on rebuild, mass and bounding-box validation | MIT | 2026-10-04 |
| [AgentSCAD](https://github.com/Kevoyuan/AgentSCAD) | Generates and repairs OpenSCAD models with geometry and manufacturability validation | MIT | 2026-08-12 |
| [CADAM](https://github.com/Adam-CAD/CADAM) | Converts text or images into editable parametric OpenSCAD, STL, and DXF artifacts | GPL-3.0 | 2026-08-12 |
| [CAD Skills](https://github.com/earthtojake/text-to-cad) | Agent skills for generating, inspecting, modifying, and validating CAD/CAE/CAM artifacts | MIT | 2026-08-12 |
| [FreeCAD AI](https://github.com/ghbalf/freecad-ai) | Conversational FreeCAD workbench that generates native geometry through Python | LGPL-2.1 | 2026-08-12 |

### Creo Automation and Assembly Toolchain

| Project | Agent role | Interface | License / status | Added |
|:---|:---|:---:|:---:| :---: |
| [CREOSON](https://github.com/SimplifiedLogic/creoson) | Remote JSON automation for Creo parts, assemblies, parameters, features, drawings, BOMs, and exports | JSON / HTTP | MIT | 2026-09-02 |
| [creopyson](https://github.com/Zepmanbc/creopyson) | Python client for CREOSON-based Creo batch pipelines | Python | MIT | 2026-09-02 |
| [creo-mcp](https://github.com/yangkunyi/creo-mcp) | MCP bridge for opening STEP files, executing Creo-side Python, and querying engineering knowledge | MCP / Python | MIT, alpha | 2026-09-02 |
| [ReMynd](https://remyndai.com) | 为你的 Mac 和 AI Agent 打造的本地照相记忆桌面应用。 | - | Freemium | - |
| Pro/TOOLKIT | Deep Creo C/C++ API for feature creation, assembly constraints, and model automation | C/C++ API | Proprietary PTC SDK | 2026-08-11 |
| J-Link / OTK Java | Java automation for Creo components, constraints, parameters, drawings, and BOMs | Java API | Proprietary PTC SDK | 2026-08-11 |
| PTC Pro/BATCH (`ptcdbatch`) | Headless Creo batch conversion, regeneration, and export scripts | CLI / `.dxc` | Proprietary PTC utility | 2026-08-11 |
| Pro/PROGRAM | Text-based parametric regeneration for fixed Creo workflows | Creo text program | Proprietary Creo feature | 2026-08-11 |
| Windchill WCLI | PLM command-line operations for managed Creo objects and workspaces | CLI | Proprietary PTC utility | 2026-08-11 |

### Open CAD Kernels and Assembly Solvers

| Project | Agent role | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [Open CASCADE Technology](https://github.com/Open-Cascade-SAS/OCCT) | Industrial B-Rep kernel for STEP I/O, Boolean interference, clearance, bounding boxes, and feature analysis | C++ | LGPL-2.1 | 2026-09-02 |
| [pythonocc-core](https://github.com/tpaviot/pythonocc-core) | Python bindings for headless Open CASCADE geometry validation and measurement services | Python | LGPL-3.0 | 2026-09-02 |
| [OndselSolver](https://github.com/FreeCAD/OndselSolver) | Constraint-based assembly and multibody solver for mates, joints, and final pose solving | C++ / Python | LGPL-2.1 | 2026-09-02 |
| [assimp](https://github.com/assimp/assimp) | Multi-format geometry import and conversion for STEP, STL, OBJ, and related assets | C++ | BSD-3-Clause | 2026-09-02 |
| [blender-mcp](https://github.com/ahujasid/blender-mcp) | MCP control of Blender scenes and Python for visual inspection and VLM feedback | MCP / Python | MIT | 2026-09-02 |

### Commercial API-Driven CAD Alternatives

| Product | Agent role | Access model | Status | Added |
|:---|:---|:---:|:---:| :---: |
| [Onshape](https://www.onshape.com/) | Cloud-native part, assembly, constraint, and STEP workflow through REST/JS APIs | REST / JS SDK | Commercial | 2026-09-02 |
| [Fusion 360](https://www.autodesk.com/products/fusion-360) | Scriptable parametric CAD and manufacturing workflow | Python API / add-in | Commercial | 2026-09-02 |
| [SOLIDWORKS API](https://www.solidworks.com/) | Desktop CAD, assembly, drawing, and BOM automation | .NET / COM | Commercial | 2026-09-02 |

### Open-Source CAD Research Projects and Datasets

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [CAD-Coder](https://github.com/anniedoris/CAD-Coder) | Vision-language model and training code for image-to-CAD code generation | Apache-2.0 | 2026-08-12 |
| [CADENA](https://github.com/zhemdi/cadena) | Stepwise reverse engineering from meshes to parametric CAD programs | MIT | 2026-08-12 |
| [DeepCAD](https://github.com/ChrisWu1997/DeepCAD) | CAD command-sequence generation baseline and dataset tooling | MIT | 2026-08-12 |
| [HierCAD](https://github.com/Collab-Gen/HierCAD) | Hierarchical text-to-CAD generation with parameter grounding | MIT | 2026-08-12 |
| [SketchGraphs](https://github.com/PrincetonLIPS/SketchGraphs) | Dataset of 15 million CAD sketches with geometric constraint graphs | MIT | 2026-08-12 |

### CAD Research Code with Restricted or Unclear Licensing

- [CADFit](https://github.com/ghadinehme/CADFit) publishes research code under
  CC BY-NC 4.0, which restricts commercial use and is not treated here as an
  open-source software license.
- [FutureCAD](https://github.com/JohanStackk/FutureCAD),
  [SOV-CAD](https://github.com/LukePhong/SOV-CAD), and
  [Text-to-CadQuery](https://github.com/Text-to-CadQuery/Text-to-CadQuery)
  provide research code but currently expose no explicit repository license.
- [Shape-of-Thought](https://github.com/yuhuo03/Shape-of-Thought) provides the
  official code for progressive object-assembly reasoning, but currently
  exposes no explicit repository license.

### Open-Source Projects

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [DeepXDE](https://github.com/lululxvi/deepxde) | PINNs and operator learning for PDE and mechanics problems | LGPL-2.1 | 2026-08-11 |
| [DiffFE-Physics-Lab](https://github.com/danieleschmidt/DiffFE-Physics-Lab) | Differentiable finite elements with ML integration | MIT | 2026-08-11 |
| [FEINN](https://github.com/ThangLe-duc/FEINN) | Finite-element-informed neural networks for truss, beam, and plate response | Apache-2.0 | 2026-08-11 |
| [IF-TONIR](https://github.com/jbHu67/IF-TONIR) | Implicit neural representations for iteration-free topology optimization | GPL-2.0 | 2026-08-11 |
| [NeuralOperator](https://github.com/neuraloperator/neuraloperator) | Neural operators for fast field and response prediction | MIT | 2026-08-11 |
| [NVIDIA Warp](https://github.com/NVIDIA/warp) | Differentiable GPU simulation and optimization for mechanics | Apache-2.0 | 2026-08-11 |
| [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) | Physics-informed surrogate models for structural mechanics and CFD | Apache-2.0 | 2026-08-11 |
| [Text2BIM](https://github.com/dcy0577/Text2BIM) | Text-to-BIM generation and building-design prototyping | MIT | 2026-08-11 |
| [TopOpt.jl](https://github.com/JuliaTopOpt/TopOpt.jl) | Differentiable topology-optimization components | MIT | 2026-08-11 |

### Additional AI/ML for Structural Simulation

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [DL4TO](https://github.com/dl4to/dl4to) | Deep learning and differentiable physics for 3D topology optimization and linear elasticity | Apache-2.0 | 2026-08-12 |
| [NeuralSolver](https://github.com/thuml/Neural-Solver-Library) | Benchmark library for neural PDE solvers on regular and general geometries | MIT | 2026-08-12 |
| [PINNacle](https://github.com/i207M/PINNacle) | Reproducible benchmark for physics-informed neural PDE solvers | MIT | 2026-08-12 |
| [The Well](https://github.com/PolymathicAI/the_well) | Large-scale physics-simulation datasets for surrogate and foundation models | BSD-3-Clause | 2026-08-12 |

### Open-Source CAE Agents

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [cae-lanes](https://github.com/Amano-Tooko/cae-lanes) | Parametric CAD, Gmsh meshing, CalculiX FEA, and interactive 3D verification for agents via Python and MCP | MIT | 2027-01-02 |
| [AutoCFD](https://github.com/YYgroup/AutoCFD) | Converts natural-language requirements into executable OpenFOAM cases with iterative correction | GPL-3.0 | 2026-08-12 |
| [MetaOpenFOAM](https://github.com/Terry-cyx/MetaOpenFOAM) | Multi-agent OpenFOAM planning, case generation, execution, and result analysis | GPL-3.0 | 2026-08-12 |

### Agent-Ready CAE Infrastructure

These projects are not necessarily AI models themselves. They are included
because their Python, CLI, or MCP interfaces make them practical solver,
geometry, meshing, and post-processing backends for engineering agents.

| Project | Engineering use | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [Arc](https://github.com/Archee-Studio/arc) | Text language for mechanical parts that an agent can write, check against units, fits and stated rules, and build into drawings, STEP, and a parts list | CLI / MCP | Apache-2.0 | 2027-01-02 |
| [itwalks](https://github.com/abdumutalipabay0/itwalks) | MuJoCo gait search and a 100-world simulated test for small servo-driven walking robots drawn by the agent, with servo-load checks and Arduino, ESP32, or Pico controller export; simulation only, none built yet | CLI / agent skill | MIT | 2026-12-26 |
| [AgentFEM](https://github.com/haoming-luo/agentfem) | FEniCSx-based finite-element project creation, execution, stress/displacement inspection, and provenance checks for agent workflows | Python / CLI / MCP | Apache-2.0 | 2026-09-20 |
| [build123d](https://github.com/gumyr/build123d) | Scriptable parametric solid modeling for agent-generated CAD | Python | Apache-2.0 | 2026-08-12 |
| [CadQuery](https://github.com/CadQuery/cadquery) | Parametric CAD generation and STEP/STL export | Python | Apache-2.0 | 2026-08-12 |
| [DOLFINx](https://github.com/FEniCS/dolfinx) | Parallel finite-element analysis and PDE solving | Python / C++ | LGPL-3.0 | 2026-08-12 |
| [freecad-mcp](https://github.com/neka-nat/freecad-mcp) | Agent-controlled FreeCAD modeling, inspection, Python, and FEM workflows | MCP / Python | MIT | 2026-08-12 |
| [Netgen](https://github.com/NGSolve/netgen) | Automatic tetrahedral meshing from STEP, IGES, STL, and CSG | Python / CLI | LGPL-2.1 | 2026-08-12 |
| [ParaView-MCP](https://github.com/llnl/paraview_mcp) | Agent-controlled simulation visualization and post-processing | MCP / Python | BSD-3-Clause | 2026-08-12 |
| [SfePy](https://github.com/sfepy/sfepy) | Scriptable structural, thermal, and multiphysics FEM | Python | BSD-3-Clause | 2026-08-12 |
| [sim-cli](https://github.com/svd-ai-lab/sim-cli) | Replayable agent runtime for COMSOL, Abaqus, and Ansys simulation workflows | CLI / plugins | Apache-2.0 | 2026-08-12 |
| [viznoir](https://github.com/kimimgo/viznoir) | Headless MCP visualization for VTK, CGNS, and OpenFOAM results | MCP / Python | MIT | 2026-08-12 |

### Additional CAD, Meshing, and Solver Components

| Project | Agent role | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [CalculiX](https://github.com/Dhondtguido/CalculiX) | Linear/nonlinear structural, thermal, and dynamic finite-element analysis | CLI / files | GPL-2.0 | 2026-08-12 |
| [FreeCAD](https://github.com/FreeCAD/FreeCAD) | Parametric solid modeling, drawing, assembly, and FEM automation | Python / GUI | LGPL-2.1 | 2026-08-12 |
| [MFEM](https://github.com/MFEM/mfem) | Scalable finite-element backend for structural and multiphysics workflows | C++ / Python | BSD-3-Clause | 2026-08-12 |
| [meshio](https://github.com/nschloe/meshio) | Conversion between common finite-element and mesh formats | Python / CLI | MIT | 2026-08-12 |
| [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev) | CFD and multiphysics case generation, execution, and result production | CLI / files | GPL-3.0 | 2026-08-12 |
| [OpenRadioss](https://github.com/OpenRadioss/OpenRadioss) | Explicit finite-element solver for impact, crash, drop, and dynamic-event analysis | CLI / files | AGPL-3.0 | 2026-08-12 |
| [PyVista](https://github.com/pyvista/pyvista) | Mesh analysis, field inspection, and 3D simulation-result validation | Python | MIT | 2026-08-12 |
| [trimesh](https://github.com/mikedh/trimesh) | Mesh loading, repair, measurements, collision, and geometric validation | Python | MIT | 2026-08-12 |

The agent-callability perspective and several infrastructure candidates in this
section were cross-checked against
[awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae), which maintains a
broader ranked collection of open CAE, CAD, meshing, and visualization tools.

The AI-versus-foundation distinction, maturity-oriented curation, and several
CAD-agent, simulation-agent, benchmark, and industry-signal candidates were
also cross-checked against
[Awesome-Physical-Engineering-AI](https://github.com/010zx00x1/Awesome-Physical-Engineering-AI).

The parametric-CAD generation, reconstruction, dataset, and evaluation entries
were additionally cross-checked against the bilingual
[Awesome AI4CAD Hub](https://jin-s13.github.io/awesome-AI4CAD-hub/), whose
broader automated index is useful for discovery. Entries here were verified
against their original papers and repositories because the hub also contains
duplicates, pre-2020 work, and incomplete metadata.

### Commercial Drawing Review and Engineering Knowledge Signals

These products are proprietary and are listed only to track adoption in tasks
for which reproducible open implementations remain scarce.

| Product | Engineering workflow | Status | Added |
|:---|:---|:---:| :---: |
| [bananaz](https://www.bananaz.ai/) | CAD, drawing, BOM, change, standards, and DFX review | Production | 2026-08-12 |
| [CoLab AutoReview](https://www.colabsoftware.com/) | Automated dimensions, tolerances, standards, BOM, and DFM review | Production | 2026-08-12 |
| [DraftAid](https://draftaid.io/) | Generation of fabrication drawings from 3D CAD | Production | 2026-08-12 |
| [Leo AI](https://www.getleo.ai/) | Retrieval and reasoning over PLM, PDM, CAD, and technical data | Production | 2026-08-12 |

> Wall-thickness checks, load-path validation, tolerance review, and drawing
> approval are emerging industrial workflows. Contributions with a reproducible
> paper, dataset, plugin, or benchmark are especially useful here.

## FPGA Engineering

RTL generation, simulation, assertion checking, HLS, quantization, synthesis,
place-and-route, timing prediction, and bitstream-oriented agent workflows.

### RTL, Verification, and HLS Papers

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2026 | arXiv preprint | [From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking](https://arxiv.org/abs/2612.17179) | CheckmateRTL post-training for SystemVerilog stimulus generation and functional checking | 2027-01-02 |
| 2026 | arXiv preprint | [Do LLMs 'Speak' RTL? A Report on RTL Interpretation and Logic Synthesis Reasoning](https://arxiv.org/abs/2612.17157) | Evaluation of LLM reasoning about synthesis-relevant RTL semantics | 2027-01-02 |
| 2026 | arXiv preprint | [OptiLean: Trusted and Scalable Agentic Hardware Optimization under Formal Specifications](https://arxiv.org/abs/2612.16515) | Lean-verified LLM hardware optimization loop with proof-gated candidates | 2027-01-02 |
| 2026 | arXiv preprint | [VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation](https://arxiv.org/abs/2612.15841) | Synthesis-engine oracle preference alignment for RTL generation | 2027-01-02 |
| 2026 | arXiv preprint | [AssertLLM-Agent: From LLM-based Assertion Generation to Agentic Verification Improvement](https://arxiv.org/abs/2612.12814) | Self-improving assertion generation with formal, coverage, and mutation feedback | 2027-01-02 |
| 2026 | arXiv preprint | [EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](https://arxiv.org/abs/2612.10971) | Evolutionary multi-agent SVA generation with skill learning from verification trajectories | 2027-01-02 |
| 2026 | arXiv preprint | [HierAssert: Bridging Specifications and RTL Implementations through Hierarchical Constraint Construction for RTL Assertion Generation](https://arxiv.org/abs/2612.08845) | Hierarchical constraint construction and counterexample-guided refinement for RTL assertions | 2027-01-02 |
| 2026 | arXiv preprint | [VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356) | 568-task Verilog evaluation suite with simulation and artifact-level review | 2026-12-04 |
| 2026 | arXiv preprint | [QiMeng-TheoremV: Agentic Theorem Proving with Speculated IRs for Large-Scale RTL Formal Verification](https://arxiv.org/abs/2611.36857) | Lean 4 agentic theorem proving with speculated IRs and Yosys-to-Lean compilation for RTL equivalence | 2026-12-04 |
| 2026 | arXiv preprint | [SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair](https://arxiv.org/abs/2611.35437) | 413 verified RTL security-vulnerability instances from real open-source IP for detection, localization, and repair | 2026-12-04 |
| 2026 | arXiv preprint | [From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions](https://arxiv.org/abs/2611.35233) | Agentic helper-assertion construction that advances bounded RTL properties to unbounded proofs | 2026-12-04 |
| 2026 | ICLAD | [Inference-Time Scaling in Agentic Hardware Verification Workflows: A Multi-Strategy Characterization Across Protocol Complexity](https://arxiv.org/abs/2611.23905) | Inference-time scaling for UVM testbench synthesis | 2026-11-21 |
| 2026 | ASP-DAC | [Agentic AI Meets Formal Verification in the Era of Agentic Hardware Development](https://arxiv.org/abs/2611.13705) | Formal verification for agentic hardware | 2026-11-17 |
| 2026 | arXiv | [Will AI mess my RTL? A snapshot-based approach to verifying AI-written RTL](https://arxiv.org/abs/2611.12712) | SVA snapshot regression for AI-written RTL | 2026-11-17 |
| 2026 | arXiv | [Between Spark and Silicon: Toward Evidence-Carrying Agile Hardware](https://arxiv.org/abs/2611.10025) | Evidence-carrying acceptance of agent RTL changes | 2026-11-17 |
| 2026 | ASP-DAC | [LLM-Assisted Circuit Verification: A Comprehensive Survey](https://www.cse.cuhk.edu.hk/~byu/papers/C312-ASPDAC2026-Verif-slides.pdf) | Verification survey | 2026-08-11 |
| 2025 | arXiv | [REvolution: An Evolutionary Framework for RTL Generation](https://arxiv.org/abs/2510.21407) | Iterative RTL generation | 2026-08-11 |
| 2025 | TODAES | [High-level Synthesis Directives Design Optimization via Large Language Model](https://doi.org/10.1145/3747291) | HLS directive optimization | 2026-08-11 |
| 2025 | ASP-DAC | [LLSM: LLM-enhanced Logic Synthesis Model](https://doi.org/10.1145/3658617.3697618) | Logic synthesis | 2026-08-11 |
| 2025 | ASP-DAC | [AssertLLM: Generating Hardware Verification Assertions from Design Specifications](https://doi.org/10.1145/3658617.3697756) | Assertion generation | 2026-08-11 |
| 2025 | arXiv | [OpenLLM-RTL: Open Dataset and Benchmark for LLM-Aided Design RTL Generation](https://arxiv.org/abs/2503.15112) | RTL benchmark | 2026-08-11 |
| 2025 | ACM | [ResBench: A Resource-Aware Benchmark for LLM-Generated FPGA Designs](https://doi.org/10.1145/3728179.3728192) | FPGA resource benchmark | 2026-08-11 |
| 2024 | TCAD | [RTLCoder: Fully Open-Source and Efficient LLM-Assisted RTL Code Generation](https://zhiyaoxie.github.io/files/TCAD25_RTLCoder.pdf) | RTL generation | 2026-08-11 |
| 2024 | ICCAD | [OpenLLM-RTL: Open Dataset and Benchmark for LLM-Aided Design RTL Generation](https://zhiyaoxie.com/files/ICCAD24_OpenLLM.pdf) | RTL evaluation | 2026-08-11 |
| 2024 | ASP-DAC | [RTLLM: An Open-Source Benchmark for Design RTL Generation with Large Language Models](https://www.aspdac.com/aspdac2024/archive/pdf/7C-1.pdf) | RTL benchmark | 2026-08-11 |
| 2024 | TODAES | [Survey of Machine Learning for Software-Assisted Hardware Design Verification](https://doi.org/10.1145/3661308) | Verification survey | 2026-08-11 |
| 2024 | arXiv | [Revisiting VerilogEval: Newer LLMs, In-Context Learning, and Specification-to-RTL Tasks](https://arxiv.org/abs/2408.11053) | Spec-to-RTL evaluation | 2026-08-11 |
| 2023 | ICCAD | [VerilogEval: Evaluating Large Language Models for Verilog Code Generation](https://arxiv.org/abs/2309.07544) | Verilog benchmark | 2026-08-11 |
| 2023 | ICCAD | [Robust GNN-based Representation Learning for HLS](https://ieeexplore.ieee.org/abstract/document/10323853) | HLS prediction | 2026-08-11 |
| 2022 | DAC | [High-Level Synthesis Performance Prediction Using GNNs](https://doi.org/10.1145/3489517.3530408) | QoR prediction | 2026-08-11 |
| 2021 | JMLR | [hls4ml: An Open-Source Codesign Workflow for Low-Power ML Devices](https://arxiv.org/abs/2103.05579) | ML-to-HLS | 2026-08-11 |
| 2020 | FPL | [LogicNets: Co-Designed Neural Networks and Circuits for Extreme-Throughput Applications](https://arxiv.org/abs/2004.03021) | LUT-based inference | 2026-08-11 |

### New FPGA and RTL Agent Papers

| Year | Venue / source | Paper | Workflow | Added |
|:---:|:---|:---|:---| :---: |
| 2026 | arXiv preprint | [GENIE: Letting Coding Agents Out of the Bottle for Hardware Design](https://arxiv.org/abs/2612.15051) | Agentic FPGA design system from natural-language intent to deployed accelerators on Coyote v2 | 2027-01-02 |
| 2026 | arXiv preprint | [SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow](https://arxiv.org/abs/2612.09384) | 27B semiconductor-engineering code model spanning RTL, VHDL, SPICE, and DRC scripts | 2027-01-02 |
| 2026 | arXiv preprint | [Gradus: Reaching Hard-to-Hit Functional Coverage Targets via Contract-Guided Waypoints](https://arxiv.org/abs/2612.03410) | Contract-guided waypoints and local BMC for hard-to-reach RTL cross-coverage targets | 2026-12-04 |
| 2026 | arXiv preprint | [Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents](https://arxiv.org/abs/2612.01783) | Task-level verification that lets LLM agents optimize scheduling and memory-access architecture | 2026-12-04 |
| 2026 | arXiv preprint | [RTLuminate: Illuminating RTL Code Generation with Assertion Feedback](https://arxiv.org/abs/2611.41490) | Assertion mining and feedback from open SLMs to iteratively improve functional correctness of generated RTL | 2026-12-04 |
| 2026 | arXiv preprint | [SDCoder: LLM-Based Timing Constraint Generation via RL and Type-Routed Reference Injection](https://arxiv.org/abs/2611.39330) | Locally deployable 14B SDC generator trained with SFT and GRPO plus reference injection | 2026-12-04 |
| 2026 | arXiv preprint | [VeriSegue: Local RL and Cloud LLM Collaborative Verification Across RISC-V Processors and AI Accelerators](https://arxiv.org/abs/2611.38811) | Local RL and cloud LLM closed-loop verification keeping proprietary RTL and waveforms on-premise | 2026-12-04 |
| 2026 | arXiv preprint | [ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory](https://arxiv.org/abs/2611.37679) | Auditable multi-agent RTL workflow with deterministic verifiers and verifier-gated shared memory | 2026-12-04 |
| 2026 | arXiv preprint | [AIChipBench: Benchmarking LLM Agents for Automated AI Accelerator Design](https://arxiv.org/abs/2611.33093) | LLM coding agents generating synthesizable LLM-decoder RTL with held-out tests and state-debug feedback | 2026-12-04 |
| 2026 | arXiv preprint | [RTLDetective: Agentic RTL Debugging through Dataflow Analysis and Simulation-Guided Fault Localization](https://arxiv.org/abs/2611.31709) | Multi-agent RTL debugging with signal-dependency graphs, waveform failure data, and guided simulation | 2026-12-04 |
| 2026 | arXiv preprint | [Meta-RTL: Evolving Agent Harnesses for RTL Optimization](https://arxiv.org/abs/2611.25891) | Evolved RTL optimization harnesses | 2026-11-21 |
| 2026 | arXiv preprint | [Toward Autonomous RTL and Synthesis Optimization: Benchmarking and Self-Improving Agents](https://arxiv.org/abs/2611.13713) | Tool-grounded RTL optimization and skill reuse | 2026-11-17 |
| 2026 | arXiv preprint | [Causal Signal Credit Assignment for Verilog Code Generation via Counterfactual Hardware Verification](https://arxiv.org/abs/2611.11848) | Signal-level credit assignment for Verilog training | 2026-11-17 |
| 2026 | arXiv preprint | [LLM Agent-Based Design of RISC-V CPUs with FPGA-in-the-Loop Evaluation](https://arxiv.org/abs/2610.39570) | CPU design agents with on-board FPGA evaluation | 2026-11-04 |
| 2026 | arXiv preprint | [LATCH: LLM-Assisted Timing Closure Harness for Post-Route FPGA Optimisation](https://arxiv.org/abs/2610.16625) | LLM-assisted FPGA timing closure | 2026-11-04 |
| 2026 | arXiv preprint | [BEHAVE: Functional Behavior Modeling Enables Self-Improving Agents for Hardware Design and Verification](https://arxiv.org/abs/2609.34785) | Joint RTL design and verification agents | 2026-10-09 |
| 2026 | arXiv preprint | [Can Agents Design Better Chips with a Higher Level Abstraction?](https://arxiv.org/abs/2609.21157) | Agent-based HLS with post-HLS RTL refinement | 2026-10-09 |
| 2026 | arXiv preprint | [RTLScout: Joint Agentic Code and Synthesis Optimization for Efficient Digital Circuits](https://arxiv.org/abs/2606.06530) | Agentic RTL rewriting and synthesis optimization | 2026-10-09 |
| 2026 | arXiv preprint | [ACE-RTL: When Agentic Context Evolution Meets RTL-Specialized LLMs](https://arxiv.org/abs/2602.10218) | RTL-specialized LLM with agentic debugging | 2026-10-09 |
| 2026 | arXiv preprint | [HLSmith: An Expert-Guided Agentic Framework for C/C++-to-HLS Translation](https://arxiv.org/abs/2608.06791) | C/C++ to HLS translation | 2026-08-12 |
| 2026 | arXiv preprint | [VPR-Evolve: Multi-Agent-Driven Algorithm Evolution for FPGA Place and Route](https://arxiv.org/abs/2607.24998) | FPGA place-and-route optimization | 2026-08-12 |
| 2026 | arXiv preprint | [CHIA: An Open-Source Framework for Principled, Agentic AI-Driven Hardware/Software Co-design Research](https://arxiv.org/abs/2606.27350) | Hardware/software co-design agents | 2026-08-12 |
| 2026 | arXiv preprint | [HSCO-Bench: An Agent-Driven End-to-End Hardware-Software Co-design Benchmark for Systems-on-Chip](https://arxiv.org/abs/2605.19399) | SoC co-design benchmark | 2026-08-12 |
| 2026 | arXiv preprint | [Design Conductor 2.0: An Agent Builds a TurboQuant Inference Accelerator in 80 Hours](https://arxiv.org/abs/2605.05170) | Accelerator design agent | 2026-08-12 |
| 2026 | arXiv preprint | [ChipCraftBrain: Validation-First RTL Generation via Multi-Agent Orchestration](https://arxiv.org/abs/2604.19856) | Multi-agent RTL generation | 2026-08-12 |
| 2026 | arXiv preprint | [Dr. RTL: Autonomous Agentic RTL Optimization through Tool-Grounded Self-Improvement](https://arxiv.org/abs/2604.14989) | RTL optimization agent | 2026-08-12 |
| 2026 | arXiv preprint | [VeriAgent: A Tool-Integrated Multi-Agent System with Evolving Memory for PPA-Aware RTL Code Generation](https://arxiv.org/abs/2603.17613) | PPA-aware RTL generation | 2026-08-12 |
| 2026 | arXiv preprint | [LAAFD: LLM-based Agents for Accelerated FPGA Design](https://arxiv.org/abs/2602.06085) | FPGA design automation | 2026-08-12 |
| 2025 | arXiv preprint | [A2H-MAS: An Algorithm-to-HLS Multi-Agent System for Automated and Reliable FPGA Implementation](https://arxiv.org/abs/2508.10904) | Algorithm-to-HLS implementation | 2026-08-12 |
| 2025 | arXiv preprint | [TimelyHLS: LLM-Based Timing-Aware and Architecture-Specific FPGA HLS Optimization](https://arxiv.org/abs/2507.17962) | Timing-aware HLS optimization | 2026-08-12 |

### FPGA Toolchain and Closed-Loop Papers

These system and workflow papers cover the parsers, simulators, architecture
models, and place-and-route engines that provide executable feedback to FPGA
agents.

| Year | Venue | Paper | Workflow | Added |
|:---:|:---:|:---|:---| :---: |
| 2025 | TRETS | [VTR 9: Open-Source CAD for Fabric and Beyond FPGA Architecture Exploration](https://doi.org/10.1145/3734798) | FPGA architecture exploration and routing | 2026-08-12 |
| 2025 | FPL | [Cocotb-Pynq: Co-Simulating Python+RTL Applications Targeting Pynq Platforms with Cocotb](https://doi.org/10.1109/FPL68686.2025.00039) | Python/RTL co-simulation | 2026-08-12 |
| 2024 | ISEDA | [OpenPARF 3.0: Robust Multi-Electrostatics Based FPGA Macro Placement Considering Cascaded Macros Groups and Fence Regions](https://doi.org/10.1109/ISEDA62518.2024.10617535) | Constraint-aware FPGA macro placement | 2026-08-12 |
| 2024 | EIECT | [Cocotb-Based Verification of Multi-Protocol Interconnection Network](https://doi.org/10.1109/EIECT64462.2024.10866829) | Cocotb-driven functional verification | 2026-08-12 |
| 2023 | ASICON | [OpenPARF: An Open-Source Placement and Routing Framework for Large-Scale Heterogeneous FPGAs with Deep Learning Toolkit](https://doi.org/10.1109/ASICON58565.2023.10396248) | ML-ready FPGA placement and routing | 2026-08-12 |
| 2022 | SBCCI | [Integrating Machine-Learning Probes into the VTR FPGA Design Flow](https://doi.org/10.1109/SBCCI55532.2022.9893251) | ML instrumentation in VTR | 2026-08-12 |
| 2020 | WOSET | [Universal Hardware Data Model](https://woset-workshop.github.io/PDFs/2020/a10.pdf) | Surelog/UHDM interoperability for open EDA tools | 2026-08-12 |

### Open-Source Projects

| Project | Engineering use | License | Added |
|:---|:---|:---:| :---: |
| [SiliconCrew](https://github.com/naman-ranka/siliconcrew) | Autonomous LLM agent for RTL design, simulation, formal verification, and OpenROAD synthesis to GDSII | MIT | 2027-01-02 |
| [fpga-toolchain-mcp](https://github.com/alpeshrocks/fpga-toolchain-mcp) | MCP server wrapping Verilator, Icarus Verilog, Yosys, nextpnr, IceStorm, and SymbiYosys with typed results | MIT | 2027-01-02 |
| [RTLScout](https://github.com/huawei-csl/rtlscout) | Agentic RTL rewriting with synthesis-feedback optimization and the Spire HDL | BSD-3-Clause-Clear | 2026-11-04 |
| [AHRR](https://github.com/ZijD/AHRR) | Agent-based HLS design with post-HLS RTL refinement harness and 11-task FPGA benchmark | MIT | 2026-10-09 |
| [Brevitas](https://github.com/Xilinx/brevitas) | Quantization-aware training for FPGA deployment | BSD-3-Clause | 2026-08-11 |
| [CIRCT](https://github.com/llvm/circt) | MLIR-based RTL and hardware compilation infrastructure | Apache-2.0 WITH LLVM exception | 2026-08-11 |
| [FINN](https://github.com/Xilinx/finn) | Dataflow compilation for quantized neural networks | BSD-3-Clause | 2026-08-11 |
| [F4PGA](https://github.com/f4pga/f4pga) | Open FPGA synthesis and place-and-route flows | Apache-2.0 | 2026-08-11 |
| [FPGA-Agent-skills](https://github.com/adeleempurpled290/FPGA-Agent-skills) | Guided HLS, simulation, synthesis, timing, and debug skills | GPL-2.0 | 2026-08-11 |
| [hls4ml](https://github.com/fastmachinelearning/hls4ml) | Converts trained models to HLS implementations | Apache-2.0 | 2026-08-11 |
| [nextpnr](https://github.com/YosysHQ/nextpnr) | FPGA place-and-route backend used by open flows | ISC | 2026-08-11 |
| [SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler) | Portable synthesis, simulation, and FPGA APR orchestration | Apache-2.0 | 2026-08-11 |
| [TAPA](https://github.com/tuna/tapa) | Task-parallel HLS to RTL and software/RTL co-simulation | MIT | 2026-08-11 |
| [Verilator](https://github.com/verilator/verilator) | Fast SystemVerilog simulation and linting for generated RTL | LGPL-3.0 | 2026-08-11 |
| [VerilogEval](https://github.com/NVlabs/verilog-eval) | Reproducible LLM-to-Verilog evaluation harness | MIT | 2026-08-11 |
| [Vitis AI](https://github.com/Xilinx/Vitis-AI) | Quantization, compilation, runtime, and deployment on AMD devices | Apache-2.0 | 2026-08-11 |
| [Yosys](https://github.com/YosysHQ/yosys) | RTL synthesis and formal tooling for open FPGA flows | ISC | 2026-08-11 |

### Agent Toolchain Components

These tools can form the executable feedback loop for an FPGA agent, from RTL
parsing and lint through simulation, formal verification, synthesis, timing,
and architecture-aware placement and routing.

| Project | Agent role | Interface | License | Added |
|:---|:---|:---:|:---:| :---: |
| [cocotb](https://github.com/cocotb/cocotb) | Python testbench generation, simulation control, and regression checking | Python / VPI | BSD-3-Clause | 2026-08-12 |
| [GHDL](https://github.com/ghdl/ghdl) | VHDL analysis, elaboration, simulation, and synthesis integration | CLI | GPL-2.0 | 2026-08-12 |
| [Icarus Verilog](https://github.com/steveicarus/iverilog) | Verilog/SystemVerilog compilation and simulation | CLI | GPL-2.0 | 2026-08-12 |
| [OpenPARF](https://github.com/PKU-IDEA/OpenPARF) | Large-scale heterogeneous FPGA placement and routing with a deep-learning toolkit | Python / C++ | BSD-3-Clause | 2026-08-12 |
| [Surelog](https://github.com/chipsalliance/Surelog) | SystemVerilog preprocessing, parsing, elaboration, UHDM, and AST access | CLI / C++ / Python | Apache-2.0 | 2026-08-12 |
| [SymbiYosys](https://github.com/YosysHQ/sby) | Orchestration of Yosys-based bounded, unbounded, and cover formal checks | CLI | ISC | 2026-08-12 |
| [Verible](https://github.com/chipsalliance/verible) | SystemVerilog parsing, linting, formatting, and language-server checks | CLI / LSP | Apache-2.0 | 2026-08-12 |
| [VTR](https://github.com/verilog-to-routing/vtr-verilog-to-routing) | FPGA architecture exploration and Verilog-to-routing flow with VPR | CLI | Mixed, primarily MIT | 2026-08-12 |

### Research Code without an Explicit License

- [RTLCoder](https://github.com/hkust-zhiyao/RTL-Coder) — official code and
  datasets for the RTLCoder/OpenLLM-RTL papers; no repository license is
  currently declared.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) ([简体中文](CONTRIBUTING_CN.md))
before opening a pull request.

1. Add only 2020+ papers, or projects with meaningful 2020+ maintenance.
2. Put each item in one primary role and one concrete workflow subsection.
3. Prefer official proceedings, DOI, arXiv, and canonical repositories.
4. List each project's license in the open-source table row. If the repository
   ships no license, write `None (unlicensed)` instead of dropping the entry.
5. Sort rows by the Added column, newest first; among rows added on the same
   date, keep papers year-descending and projects alphabetical.
6. Include the engineering artifact being generated, analyzed, checked, or
   optimized (for example RTL, PCB routing, stress field, or lens parameters).

## License

This list is released under the [MIT License](LICENSE). Linked papers, code,
datasets, models, and vendor tools remain under their own licenses.
