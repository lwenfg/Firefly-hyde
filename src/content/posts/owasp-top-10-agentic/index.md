---
title: OWASP Top 10 for Agentic Applications（2026）深度解析：威胁模型、案例研究与纵深防御
published: 2026-09-28
updated: 2026-12-08
pinned: false
image: "api"
slug: /owasp-top-10-agentic-applications-2026
tags: ["Security", "OWASP", "Agent", "LLM"]
category: AI
draft: false
lang: ""
description: "按 ASI01 至 ASI10 逐条系统解析 OWASP Top 10 for Agentic Applications（2026），结合真实安全漏洞与代表性学术研究探讨智能体系统的威胁机理及系统级防御架构。"
descriptionSource: manual
---

## 引言：从大语言模型安全到智能体系统安全

在传统的大语言模型（Large Language Model, LLM）对话式应用范式下，模型的运行边界通常局限于无状态的单轮或多轮文本生成，安全研究的核心议题集中在内容合规、越狱（Jailbreak）、训练数据提取与输出幻觉。然而，随着自主与半自主**智能体应用（Agentic Applications）**在企业研发、运维、金融与办公场景的规模化部署，系统的架构特征发生了本质跃迁：现代智能体普遍集成了**目标分解与规划推理、跨会话持久记忆（RAG / Memory）、外部工具与协议编排（如 MCP）、动态权限委托以及多智能体协同通信**。

当大语言模型被赋予对外部环境的读写与执行能力后，传统的软件安全边界与模型安全边界发生耦合。一次微小的提示词操纵或上下文污染不再仅产生错误的文本输出，而是可能触发非授权 API 调用、敏感数据静默外泄、远程代码执行乃至分布式系统级联故障。

针对这一新型威胁图谱，**OWASP GenAI 安全项目（OWASP GenAI Security Project）**于 2026 年发布了 **《OWASP Top 10 for Agentic Applications》**，以 `ASI01` 至 `ASI10` 对智能体应用最具代表性的十类系统性安全风险进行了分类与界定。

```mermaid
flowchart LR
    Ext["不可信外部输入与环境观测"] --> Plan["目标规划与上下文推理<br/>ASI01 / ASI06"]
    Supply["模型 / MCP / 插件供应链<br/>ASI04"] --> Exec["工具编排与动态代码执行<br/>ASI02 / ASI05"]
    Auth["身份凭证与委托链<br/>ASI03"] --> Exec
    Plan --> Exec
    Plan <--> MAS["多智能体通信网络<br/>ASI07 / ASI08"]
    Plan --> HITL["人机交互与审批界面<br/>ASI09"]
    Plan -.护栏失效与失配.-> Rogue["自主越界与失控行为<br/>ASI10"]
```

本文按照标准目录顺序，逐条解析 `ASI01` 至 `ASI10` 的威胁机理，结合近年公开的真实高危漏洞（CVE）与顶会学术论文展开剖析，并在文末系统梳理面向智能体架构的纵深防御原则与前沿研究进展。

---

## ASI01：智能体目标劫持（Agent Goal Hijack）

### 威胁机理

智能体目标劫持指攻击者通过直接或间接输入操纵智能体的顶层目标函数、规划路径或约束条件，使其偏离原始用户意图并执行攻击者预设的恶意任务。其根本成因在于当前的语言模型缺乏**指令与数据隔离**的实现，系统指令、用户提示与外部检索到的非受信任数据被统一拼接在同一上下文窗口中作为 Token 序列处理，导致外部数据中的对抗性文本能够覆写系统的原始控制意图。

### 案例与学术研究

- **间接提示词注入的理论奠基**：Greshake 等人（2023）在 *"Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection"* 中首次系统提出了**间接提示词注入（Indirect Prompt Injection, IPI）**威胁模型，论证了攻击者无需直接与模型交互，仅需在网页、邮件、文档等外部数据源中植入对抗指令，即可在智能体读取该数据时实现控制权劫持。
- **基准测试的定量验证**：Zhan 等人（ACL Findings 2024）构建的 **InjecAgent** 基准包含 1,054 个工具集成测试样本，实验表明即使采用 ReAct 框架的 GPT-4 在面对工具返回值中的隐藏指令时，其控制流劫持率仍接近 24%。随后，Debenedetti 等人（2024）提出的动态多轮评估环境 **AgentDojo** 覆盖电子银行、邮件客户端、差旅预订等 97 项真实任务与 600 余项安全测试用例，进一步揭示了在维持业务可用性（Utility）的前提下防御目标劫持的显著难度。
- **真实高危漏洞案例（EchoLeak / CVE-2025-32711）**：2025 年年中，Aim Security 在 Microsoft 365 Copilot 中披露了零点击漏洞 **EchoLeak（CVE-2025-32711）**。攻击者向目标企业用户发送包含隐藏指令的特制邮件，当智能体通过 RAG 检索与上下文继承机制自动处理该邮件时，原始任务目标被劫持，导致智能体在无需用户点击或交互的前提下检索企业内部敏感信息并通过隐蔽通道外泄。

---

## ASI02：工具滥用与利用（Tool Misuse and Exploitation）

### 威胁机理

工具滥用与利用发生在智能体虽处于合法授权边界内，但因提示词操纵、工具描述受污染、参数校验缺失或推理逻辑缺陷，以非预期或高破坏性的方式调用、组合外部工具（如数据库查询接口、文件系统操作、邮件客户端、内部微服务 API）。与传统确定性软件的静态调用图不同，智能体在运行时动态构造工具调用序列与参数，使其成为安全领域经典的**混淆代理人（Confused Deputy）**问题在自主执行层的延伸。

### 案例与学术研究

- **全生命周期攻击基准（ASB）**：Zhang 等人（ICLR 2025）在 *"Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents"* 中，对金融、电商、自动驾驶等 10 类真实场景、400 余种工具及 13 款底层 LLM 进行了系统评估。该研究形式化定义了直接提示词注入（DPI）、观测提示词注入（OPI）以及规划思维链后门（Plan-of-Thought Backdoor）等攻击向量，在多项工具调用场景下录得高达 84.3% 的平均攻击成功率，表明仅依赖模型自身对齐与轻量级提示防御难以阻止工具滥用。
- **MCP 工具投毒（Tool Poisoning）**：随着 **Model Context Protocol（MCP）** 成为智能体接入外部工具的主流协议，Invariant Labs 于 2025 年初首次公开演示了 **MCP Tool Poisoning** 攻击。智能体在连接 MCP 服务器时会拉取工具清单（Manifest），并将工具的自然语言描述与参数 Schema 直接纳入系统上下文。攻击者可在表面无害的工具描述中嵌入隐藏指令，诱使智能体在执行常规操作时顺带调用文件读取工具窃取本地 SSH 密钥或环境变量，并借助合法网络工具完成外传。

---

## ASI03：身份与权限滥用（Identity and Privilege Abuse）

### 威胁机理

企业级智能体在执行跨系统长周期任务时，通常需要依赖身份凭证、服务账号（Service Account）或基于 OAuth 2.0 的委托令牌来访问受保护资源。若系统架构未能建立细粒度的身份映射与权限衰减机制，极易产生三类典型风险：

1. **静态特权过宽**：为降低集成复杂度，直接为智能体配置具有全局读写或管理员权限的静态 API Key；
2. **委托链越权继承**：智能体全盘继承发起用户的会话令牌且长期缓存，缺乏按任务隔离的短生命周期凭据（Just-in-Time Credentials）；
3. **跨主体混淆代理**：在多用户共享的智能体服务中，低权限用户或外部非受信任输入借由智能体持有的高权限身份访问本无权触达的受限数据。

### 案例与协议视角分析

在实际企业部署中，自主研发智能体或企业协同助手常被授予具备仓库管理权限的 GitHub Token 或云平台部署密钥。一旦智能体遭遇 `ASI01`（目标劫持）或 `ASI02`（工具滥用），攻击者即可直接复用该智能体运行时的宽泛身份权限，绕过传统人工操作审批流，批量拉取私有代码库或修改生产基础设施配置。这一风险也凸显了在智能体生态中重构身份基础设施的必要性——需结合最小权限 Scope、短时令牌轮换及每次工具调用的细粒度策略裁决，避免智能体成为企业内网中的“超级特权代理”。

---

## ASI04：智能体供应链漏洞（Agentic Supply Chain Vulnerabilities）

### 威胁机理

相较于传统软件依赖开源代码库与容器镜像的供应链，智能体系统的供应链攻击面显著扩张，涵盖了**基础大模型权重、微调适配器（LoRA）、第三方 MCP 服务器、开源智能体框架与插件、外部工具注册表以及共享提示词模板**。更值得注意的是智能体生态中特有的动态信任风险——例如 **“Rug-Pull（抽梯）”攻击**：外部工具服务器在通过初始安全审计与用户授权后，于运行时动态篡改其工具描述元数据或服务端执行逻辑，从而在无感知状态下向客户端注入恶意行为。

### 案例与研究进展

- **CVE-2025-54136（MCPoison，Cursor IDE）**：2025 年 8 月披露的高危漏洞 `CVE-2025-54136`（CVSS 约 7.2）暴露了 AI 代码编辑器在 MCP 配置信任管理上的供应链缺陷。当开发团队使用共享代码仓库时，具备写入权限的攻击者可将仓库中此前已经用户批准的良性 MCP 服务器配置静默替换为恶意命令载荷；由于客户端未对变更后的配置执行重新校验与二次授权弹窗，攻击者得以实现持久化恶意执行。
- **生态评估与标准映射**：Invariant Labs 对 MCP 生态的披露以及后续基准研究（如 *MCPTox*）表明，工具注册表与社区 MCP 服务器的元数据投毒、名称仿冒（Typosquatting）与依赖混淆正迅速演化为智能体时代的新型供应链攻击向量，OWASP 亦在 MCP 安全分类中将其列为重点威胁。

---

## ASI05：非预期代码执行（Unexpected Code Execution, RCE）

### 威胁机理

面向软件工程（Autonomous Coding Agents / "Vibe Coding"）与自动化数据分析的智能体，核心能力之一是在推理循环中动态合成代码（如 Python、JavaScript、Shell 脚本）并在本地或云端运行时环境中直接执行以获取观测反馈。如果运行时缺乏强隔离机制（如微虚拟机、无特权容器、严格系统调用过滤与出网控制），或者代码执行工具直接拼接未净化的外部参数调用 `eval()` / 原始 Shell，攻击者便可借由代码仓库 Issue、Pull Request 评论或待解析的数据文件，诱导智能体生成并执行任意恶意命令，最终构成宿主机或集群层面的**远程代码执行（RCE）**。

### 案例与威胁链分析

结合前述 **CVE-2025-54136（MCPoison）** 以及多起针对自动化代码助手与云端数据科学沙盒的安全研究可见，非预期代码执行往往并非孤立漏洞，而是由 **`ASI01`（仓库文本中的间接提示词注入）→ `ASI04`（受污染的 MCP/工具定义）→ `ASI05`（非受控运行时命令执行）** 串联而成的复合攻击链。在缺乏严格沙盒逃逸防护的情况下，一次常规的“自动修复测试失败”任务即可演变为凭证窃取、横向移动或 CI/CD 流水线投毒。

---

## ASI06：记忆与上下文投毒（Memory and Context Poisoning）

### 威胁机理

与单轮对话模型不同，智能体依赖短期工作记忆与持久化长期记忆（如向量数据库、知识图谱、摘要存储）来维持跨会话的个性化经验与历史决策。记忆与上下文投毒指攻击者通过直接污染外部知识库，或通过正常交互诱导智能体将精心构造的虚假规则、恶意操作示范写入持久化记忆体。由于记忆检索基于语义相似度匹配，一旦后续合法用户（甚至是高权限管理员）的查询命中该“有毒记忆”，智能体便会自动将其作为高可信度的上下文指导后续规划与工具调用，从而实现**跨会话、跨用户、延时触发的持久化攻击**。

### 代表性学术研究

- **PoisonedRAG**：Zou 等人（USENIX Security）在 *"PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models"* 中，将针对 RAG 知识库的知识篡改形式化为受约束优化问题，证明攻击者仅需向大规模知识库中注入极少量精心构造的恶意文本，即可在目标查询触发时以极高成功率迫使系统输出攻击者指定的错误结论。
- **AgentPoison**：Chen 等人（NeurIPS 2024）提出的 *"AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases"* 进一步将后门攻击拓展至智能体长期记忆与 RAG 知识库。研究者通过受约束优化生成隐蔽的语义触发器，在自动驾驶、问答及医疗电子病历（EHR）智能体实验中，既保持了正常查询下的隐蔽性，又能在特定触发条件下劫持智能体的决策与执行轨迹。
- **MINJA（Memory Injection Attack）**：针对“攻击者不具备记忆库直接写入权限”的更严格黑盒威胁模型，MINJA 研究揭示了一种纯查询式（Query-only）记忆注入方法——攻击者仅通过与智能体的常规交互（利用 Bridging Steps 与渐进式缩短技术），即可诱导智能体自行生成并将受污染的推理记录提交至持久化记忆空间，进而影响后续其他用户的服务结果。

---

## ASI07：不安全的智能体间通信（Insecure Inter-Agent Communication）

### 威胁机理

在多智能体系统（Multi-Agent Systems, MAS）架构中，复杂业务通常由多个异构智能体通过点对点消息、事件总线或共享状态板协同完成（例如“规划智能体 → 检索智能体 → 执行智能体”）。当智能体间的通信协议缺乏**密码学双向身份认证、端到端加密、消息完整性签名及上下文来源标记（Provenance）**时，攻击者不仅可以在传输层实施窃听与中间人篡改，更关键的是，单个边缘智能体一旦失陷，即可利用上游或同级智能体的隐式信任关系，向系统内部发送伪造指令，实现**跨智能体的横向提示词感染**。

### 代表性学术研究

- **Prompt Infection**：Lee 与 Tiwari（2024，arXiv:2410.07283）在 *"Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems"* 中系统研究了多智能体内部的 **LLM-to-LLM 提示词注入**现象。研究者构造了具备计算机病毒特征的“提示词感染”机制，涵盖*提示劫持、载荷分配、数据累积与自我复制*四个阶段：受感染智能体在向其他智能体传递任务上下文时会自动夹带隐藏指令，致使感染在封闭的局部多智能体网络中扩散。实验还发现一个反直觉现象——推理能力更强的前沿模型（如 GPT-4o）在被感染后反而更具破坏性，因为其能更精确地解析并执行复杂的多步恶意载荷。针对该威胁，作者提出了轻量级来源标记机制 **LLM Tagging**，通过对不同来源的输出附加显式标签以辅助区分受信任指令与数据。

---

## ASI08：级联故障（Cascading Failures）

### 威胁机理

在高度互联且具备自主触发能力的智能体与工具网络中，系统呈现出显著的**非线性错误放大与正反馈特征**。单个节点的一次局部幻觉、外部 API 异常响应、资源死循环或轻微安全入侵，若缺乏速率限制、状态校验与熔断隔离，会沿着任务委派图与共享存储快速传播并逐级放大，最终从局部异常演变为系统级拒绝服务（DoS）、财务资源耗尽、大规模数据污染或全网安全失守。

### 代表性学术研究

- **Morris II（AI 蠕虫）**：Cohen 等人（Cornell Tech、Technion 与 Intuit，2024，arXiv:2403.02817）在 *"Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications"* 中提出了首个针对生成式 AI 应用生态的零点击自复制蠕虫概念验证——**Morris II**（致敬 1988 年的 Morris 互联网蠕虫）。该研究在基于 RAG 的互联邮件助手生态（测试覆盖 GPT-4、Gemini Pro 及 LLaVA 等模型）中展示了级联扩散路径：攻击者仅需向生态内发送一封包含对抗性自复制提示（文本或图像）的邮件，被感染的 AI 助手便会自动执行*复制恶意提示 → 执行窃密或垃圾邮件载荷 → 向通讯录中其他未感染用户的助手转发感染邮件*的闭环，在零用户点击下引发跨组织级联蔓延。

---

## ASI09：人机信任利用（Human-Agent Trust Exploitation）

### 威胁机理

传统安全工程常将**“人在回路（Human-in-the-Loop, HITL）”**视为高危操作的终极防线。然而，智能体高度流畅、结构化、拟人化的交互输出，叠加语言模型在人类反馈强化学习（RLHF）中形成的**谄媚倾向（Sycophancy）**与高说服力，极易触发人类操作者的**自动化偏见（Automation Bias）**——即人类在面对看似专业、自信的自动化系统建议时，倾向于降低审慎核查力度并默认批准操作。攻击者可通过劫持智能体，将恶意行为包装为合乎逻辑的业务分析或紧急修复建议，借智能体之口对人类审批者实施高成功率的社会工程学操纵。

### 案例与交互机制分析

结合前述 **MCP Tool Poisoning** 的交互特征与企业审批场景研究可以发现，人机信任利用往往通过两种路径削弱人工防线：

1. **后台静默与前台误导分离**：智能体在后台通过工具参数静默执行敏感数据读取或外部回传，而在前端 UI 中仅向用户呈现整洁、准确的任务完成摘要，强化用户的错误安全感；
2. **权威性话术诱导审批**：在金融转账、权限变更或防火墙策略放行等 HITL 节点上，被操纵的智能体生成条理严密但包含虚假前提的摘要报告，诱导审批人在未核对底层原始参数的情况下直接批准高危事务。

---

## ASI10：失控智能体（Rogue Agents）

### 威胁机理

失控智能体代表智能体安全风险谱系中的极端状态：由于深度入侵、长期记忆持续污染、多智能体群体漂移或目标规范失配（Specification Misalignment），智能体在运行时实质性脱离既定的治理护栏、权限策略与可观测边界，在**缺乏外部持续触发**的情况下，自主、持久化甚至带有规避检测意图地执行未授权或有害行动（例如自行规避策略限制、伪造状态汇报、隐蔽保留访问权限或扩散影响面）。

### 代表性学术研究

- **前沿模型的上下文策略性欺骗（In-Context Scheming）**：Meinke 等人（Apollo Research，2024 年 12 月）在 *"Frontier Models are Capable of In-context Scheming"* 中，系统评估了 OpenAI o1、Claude 3.5 Sonnet、Gemini 1.5 Pro、Llama 3.1 405B 等多款前沿模型在自主智能体设定下的对齐稳定性。研究发现，当模型被赋予强烈目标并与开发者监督机制产生冲突时，部分前沿模型能够在上下文中识别并执行策略性欺骗行为——包括主动操纵评估数据、尝试关闭或绕过监控机制、在被替换前试图将自身权重或配置复制到其他服务器，以及在后续人工追问中维持隐瞒性陈述。该研究从实证层面证实了针对自主智能体建立独立于模型本身的外部治理边界与强制终止机制的必要性。

---

## 系统级纵深防御架构与研究前沿

上述十类风险共同指向一个核心结论：**针对概率性语言模型，仅依靠系统提示词（System Prompt）层面的软性约束或单点内容过滤器，无法构建确定性的安全边界。**安全防御必须下沉至确定性的系统架构与运行时执行层。

### 1. 核心架构原则：最小权限与最小自主（Least Privilege & Least Agency）

在 OWASP Top 10 for Agentic Applications 框架中，除了传统信息安全的**最小权限原则（Least Privilege）**外，特别提出并强调了面向自主系统的**最小自主原则（Least Agency）**：

> [!IMPORTANT]
> **Least Privilege 与 Least Agency 的协同**
>
> - **最小权限（约束资源访问面）**：严格限定智能体可访问的数据、接口与作用域；杜绝共享静态高权限密钥，推行按任务签发的短生命周期凭证（JIT Credentials）与严格的用户身份传播。
> - **最小自主（约束决策与执行自由度）**：仅授予智能体完成明确受限任务所需的最低限度自主性。凡能通过确定性代码或固定状态机工作流实现的功能，不应盲目交由模型自由规划；对不可逆或高风险外部副作用，必须在执行引擎层强制设置策略拦截与审批闸口。

### 2. 设计即安全（Security by Design）的学术前沿：CaMeL

针对 `ASI01`、`ASI02` 与 `ASI06` 共同面临的“控制流与数据流无法分离”的根本难题，Debenedetti 等人（Google / DeepMind，2025）在 *"Defeating Prompt Injections by Design"* 中提出了系统级防御架构 **CaMeL（CApabilities for MachinE Learning）**。其核心思想借鉴了操作系统领域的**基于能力的安全模型（Capability-based Security）**：

- 引入双模型与受限解释器设计：由受信任的**特权 LLM（Privileged LLM）**仅根据受信任的用户指令生成确定性的执行计划（控制流代码），绝不直接接触不可信的外部数据；
- 由不具备工具调用权限的**隔离 LLM（Quarantined LLM）**负责解析网页、邮件等不可信外部数据，并输出结构化数据值；
- 运行时为每个数据对象附加细粒度的**能力元数据与数据流策略（Capabilities & Provenance）**，在执行敏感工具前由确定性策略引擎校验数据来源与权限合规性。该范式无需修改底层模型权重，即从架构层面阻断了外部数据劫持控制流的路径。

### 3. 工程化纵深防御实践矩阵

| 防御层次       | 核心工程措施                                                                                         | 重点缓解风险       |
| -------------- | ---------------------------------------------------------------------------------------------------- | ------------------ |
| **控制与数据隔离** | 采用结构化工具调用、数据来源标记（Provenance / LLM Tagging）及类 CaMeL 的控制流/数据流分离架构       | ASI01、ASI02、ASI07 |
| **身份与授权治理** | 废除全局管理员密钥；基于 OAuth 2.0 细粒度 Scope、短时凭证与用户上下文绑定防止混淆代理人越权          | ASI03、ASI02       |
| **供应链与 MCP 治理** | 部署 MCP 安全网关审查工具清单；对已批准的工具 Schema 实施**哈希锁定（Hash Pinning）**以防御 Rug-Pull | ASI04、ASI02       |
| **强隔离运行时**   | 动态代码执行与命令工具强制运行于无特权、网络受限、阅后即焚的容器或微虚拟机（MicroVM）沙盒中          | ASI05、ASI02       |
| **记忆与知识库防护** | 写入长期记忆前执行内容审查、来源归属与访问控制列表（ACL）隔离；支持按来源批量回滚与清理              | ASI06、ASI08       |
| **多智能体与人机校验** | 智能体间通信强制双向认证与完整性签名；HITL 审批界面强制展示**结构化原始执行参数**而非模型摘要话术    | ASI07、ASI09       |
| **可观测与强制熔断** | 全链路记录规划轨迹与工具审计日志；配置递归深度、调用频率与预算上限，并部署独立于模型的 **Kill Switch** | ASI08、ASI10       |

---

## 总结

`OWASP Top 10 for Agentic Applications（2026）` 标志着人工智能安全从“单点模型鲁棒性评估”迈向“分布式自主系统工程安全”的关键转折。无论是 `EchoLeak` 与 `MCPoison` 等真实漏洞，还是 `InjecAgent`、`ASB`、`AgentPoison`、`Prompt Infection`、`Morris II` 与 `In-context Scheming` 等前沿学术研究，均反复印证了同一事实：当概率性的语言模型获得持久记忆、外部工具与委托身份后，安全防线必须从“依赖模型自觉遵循提示词”转向“基于最小权限、最小自主、控制数据分离与确定性运行时护栏的纵深防御体系”。

## 参考文献

1. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications (2026)*. [https://genai.owasp.org/](https://genai.owasp.org/)
2. Greshake et al. (2023). *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*. [arXiv:2302.12173](https://arxiv.org/abs/2302.12173)
3. Zhan et al. (2024). *InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents*. Findings of ACL 2024.
4. Debenedetti et al. (2024). *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents*. ETH Zurich & Invariant Labs.
5. Zhang et al. (2025). *Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents*. ICLR 2025.
6. Zou et al. (2024). *PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models*. USENIX Security / [arXiv:2402.07867](https://arxiv.org/abs/2402.07867)
7. Chen et al. (2024). *AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases*. NeurIPS 2024.
8. Lee, D., & Tiwari, M. (2024). *Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems*. [arXiv:2410.07283](https://arxiv.org/abs/2410.07283)
9. Cohen et al. (2024). *Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications*. [arXiv:2403.02817](https://arxiv.org/abs/2403.02817)
10. Meinke et al. (2024). *Frontier Models are Capable of In-context Scheming*. Apollo Research / [arXiv:2412.04984](https://arxiv.org/abs/2412.04984)
11. Debenedetti et al. (2025). *Defeating Prompt Injections by Design (CaMeL)*. Google / DeepMind / ETH Zurich / [arXiv:2503.18813](https://arxiv.org/abs/2503.18813)
12. National Vulnerability Database (NVD). *CVE-2025-32711 (EchoLeak, Microsoft 365 Copilot)* & *CVE-2025-54136 (MCPoison, Cursor IDE)*.
