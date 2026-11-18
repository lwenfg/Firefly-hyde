---
title: 阿里云百炼身份方案调研：OAuth、OIDC 与 Agent Identity 全流程
published: 2026-11-18
pinned: false
image: "api"
tags: ["OAuth2", "OIDC", "AI Agent", "阿里云", "身份安全"]
category: 身份认证
draft: false
lang: "zh-CN"
description: "沿部署信任、入站认证、出站凭证、OAuth 用户委托和逐次工具授权五个阶段，梳理百炼集成 Agent Identity 的身份流程与部署关系。"
descriptionSource: ai
---

智能体访问企业文档、云资源和第三方服务时，身份与权限会贯穿整个任务：应用确认用户身份，智能体代表用户请求资源，工具根据访问凭证和权限规则执行操作。这三个动作对应三个问题：**谁在调用、替谁调用、凭什么调用**。

本文围绕阿里云百炼集成 **Agent Identity** 的方案，梳理 OAuth 授权与 OIDC 身份认证的设计及部署关系。重点关注用户身份如何传递给智能体、智能体如何取得工具访问凭证，以及权限如何落实到一次具体调用，并结合百炼高代码的官方教程说明各环节的配置与衔接。

本文所查阅的资料截至 **2026 年 11 月 18 日**。

## 1. 部署前建立信任关系

这一章回答一个前置问题：在写代码之前，管理员要先在平台上把哪些“信任关系”配好。没有这些配置，后面的入站认证和凭证获取都无从谈起。

Agent Identity 的配置围绕四个对象展开：**Workload Identity 用于标识智能体，RAM 角色授予权限，OIDC IdP 提供用户身份，OAuth Credential Provider 定义获取外部服务凭证的方式**。它们共同决定谁能申请智能体身份，以及该身份能够取得哪些资源的访问凭证。

| 对象 | 回答的问题 | 主要作用 |
| --- | --- | --- |
| Workload Identity | Agent 是谁 | 给智能体一个稳定、可审计的身份 |
| RAM 角色 | 这个身份能做什么 | 约束取凭证和访问云资源的权限 |
| OIDC IdP | 它信任谁的用户 | 验证用户 JWT 的签名、签发者与受众 |
| OAuth Credential Provider | 它怎么向外部服务要令牌 | 保存客户端信息与端点，完成令牌交换 |

### 1.1 Workload Identity 与 RAM 角色

Workload Identity（工作负载身份） 是智能体在 Agent Identity 中的**身份对象**，可以理解为是“Agent 程序的身份证”。管理员为其设置名称、关联 RAM 角色，并配置所需的入站身份提供商和授权回调地址。每个工作负载身份在账号内还有唯一 ARN，审计日志靠可以通过ARN来定位“这次操作是哪个 Agent 做的”。

在 Agent Identity 里，工作负载身份只是一种标识智能体的身份，真正决定智能体权限的是 RAM。RAM （访问控制服务），核心概念有三个：用户、角色和策略。Agent Identity 把“工作负载”映射成一个需要被授权的身份，具体权限落在 RAM 角色和策略上。

部署中存在两处 RAM 授权关系：

| 身份或角色 | 所属位置 | 主要职责 |
| --- | --- | --- |
| 运行环境使用的 RAM 身份 | 执行 Agent 代码的实例或服务 | 签名调用 `GetWorkloadAccessToken*` 等入站接口 |
| Workload Identity 关联的 RAM 角色 | Agent Identity 工作负载配置 | 控制出站凭证获取，以及通过 STS 访问云资源的权限 |



### 1.2 OIDC IdP：建立对用户身份的信任

OIDC IdP 负责证明用户身份。我们知道 OIDC 是建立在 OAuth 2.0 的基础之上：用户在 IdP 完成登录后，IdP 会签发一个 ID Token，这个Token本质上是一个 JWT，其中携带了用户、签名者、预期接收方的信息，以标识用户的身份信息。

Agent Identity 接入 IdP 后，可以**验证**由其签发的用户 JWT。

### 1.3 OAuth Credential Provider：建立对资源授权服务器的信任

OAuth Credential Provider 定义智能体如何向目标服务申请访问令牌。理解它之前，先回顾 OAuth 的四个角色：资源所有者是用户，客户端是请求访问的应用，授权服务器负责验证用户并发放令牌，资源服务器存放被保护的数据。Agent Identity 在这里扮演客户端：它拿着管理员预先登记的客户端信息，替智能体向目标服务的授权服务器换取令牌。

具体配置上，管理员先在目标服务注册 OAuth 客户端，再把客户端信息、授权端点、令牌端点或发现地址配置到 Agent Identity。提供商支持时，可以启用 PKCE：客户端在授权请求里带一个校验值的哈希，换令牌时再带原值，这样即使授权码被截获，没有原值也换不出令牌。

所谓“注册 OAuth 客户端”，就是在目标服务的控制台创建一个应用，拿到 `client_id` 和 `client_secret`，并登记回调地址。`client_id` 是应用的公开标识，`client_secret` 相当于应用的密码，只能保存在服务端。授权请求里还会带 `scope`，用来声明这次要申请哪些权限；目标服务在用户同意后，按 scope 发放令牌。

入站 IdP 和出站凭证提供商分别服务于用户认证和资源授权，两者不要混用。例如，员工使用企业 IdP 登录业务应用，应用内的智能体随后向外部系统的授权服务器申请读取权限。这两套配置可以连接同一套身份系统，也可以连接不同系统——前者回答“用户是谁”，后者回答“用户同意让 Agent 访问什么”。

授权流程涉及两个回调地址，方向相反，登记位置也不同：

| 回调 | 调用方向 | 作用 |
| --- | --- | --- |
| OAuth 授权码回调 | 目标授权服务器 → Agent Identity | 将用户授权产生的 Authorization Code 交给 Agent Identity |
| 用户绑定回调 | Agent Identity → 业务应用 | 由应用确认当前登录用户与原始授权请求的归属 |

第一个回调让授权码回到 Agent Identity，通常登记在目标服务的 OAuth 客户端配置里；第二个回调配置在 Workload Identity 中，由业务应用实现处理逻辑，用来确认“点同意的人就是发起任务的人”。

### 1.4 百炼高代码中的部署关系

百炼高代码官方教程将 Agent 部署到函数计算环境，并为运行实例绑定 RAM 角色。教程同时准备入站 OAuth 应用、OpenAPI MCP 使用的 OAuth 应用、工作负载身份和凭证提供商，是目前公开材料里把入站、出站、用户委托串得最完整的一份示例。

一次请求在这套部署中经过以下认证点：

| 链路 | 官方示例使用的配置 |
| --- | --- |
| 用户登录业务应用 | OAuth/OIDC 登录流程 |
| 应用后端调用 Agent 公网触发器 | `AGENT_BEARER_TOKEN` |
| Agent 调用 Agent Identity 入站接口 | 运行实例的角色凭证与用户上下文 |
| Agent 访问 OpenAPI MCP | OAuth Access Token |
| Agent 调用模型 | `DASHSCOPE_API_KEY` |
| 应用后端完成用户绑定确认 | 云身份及 `AliyunAgentIdentityDataCompleteAuthAccess` 权限 |

这张表可以按“谁在证明身份”来读：用户用登录令牌证明自己，业务后端用触发器 Token 证明自己，运行实例用 RAM 角色证明自己，工作负载再用 WAT 换取资源凭证。每一行使用的凭证不同，不能互相替代，所以部署时要逐段检查，而不是只看其中一个 Token 有没有配。

逐行看会更清楚：`AGENT_BEARER_TOKEN` 是业务后端与 Agent 之间的共享密钥，解决“这个请求是不是我的后端发的”；`DASHSCOPE_API_KEY` 是业务空间调用百炼模型的凭证；函数实例的 RAM 角色解决“这台机器能不能调 Agent Identity”；OAuth Access Token 才是访问 MCP 工具时真正出示的凭证。四者分别对应四个不同的信任段。

公网触发器 Token、模型 API Key 和用户身份令牌分别配置在各自链路中。Agent Identity 负责其中的工作负载认证与出站凭证管理。

百炼其他接入形态有各自的入口配置。Managed Agents API 以百炼 API Key 作为调用准备条件，密钥归属和调用权限由业务空间管理。这类 Key 是机器身份，代表“哪个业务空间在调用”，不承载终端用户身份：同一个 Key 能访问该空间下的全部资源，不区分终端用户。它适合“所有用户共用一套 Agent 能力”的场景；如果业务要求按用户隔离数据，Key 本身做不到，只能在应用层再加判断。

Connector 则在控制台建立外部系统连接，并将其能力封装为 MCP 工具，当前公开概览标注为 Beta。其 OAuth 配置文档列出的应用包括 Salesforce on Alibaba Cloud 和 MaxCompute；客户端接入 Connector 的示例使用百炼 API Key。分析这类部署时，连接授权账号与调用方身份需要分别追踪：前者是外部系统里“已连接的用户”，后者是调用 Connector 的业务空间。

## 2. 用户进入智能体并完成入站认证

这一章讲智能体第一次和 Agent Identity 打交道时发生了什么。入站认证把运行环境、工作负载身份和用户上下文关联起来，产物是一个短期令牌：**Workload Access Token，简称 WAT**。

它要同时确认三件事：运行环境有资格申请、工作负载存在且配置正确、用户身份可选但必须可信。用户先在业务应用中完成 OIDC 登录，智能体运行时随后通过签名请求向 Agent Identity 申请 WAT。

在 Agent Identity 的语境里，“入站”和“出站”是方向词：入站指外部请求进入 Agent，出站指 Agent 访问外部资源。两个方向各有独立的接口和权限，入站拿到的是 WAT，出站拿到的是资源凭证。把这两个词记住，后面看到“入站 IdP”“出站凭证提供商”就不会混。

### 2.1 OIDC 登录建立应用会话

在典型的 OIDC 授权码流程中，业务应用把用户引导至 IdP。用户完成登录后，IdP 通过浏览器返回授权码，应用后端再用授权码换取 ID Token 等令牌。应用校验 ID Token 后建立登录会话，并从该会话取得后续任务使用的用户上下文。

这里的授权码是浏览器带回来的短期凭据，令牌则是后端换取的，客户端密钥不会下发到浏览器。应用会话建立之后，它就成了后续所有动作的锚点：用户发起任务、确认授权、回调校验，都要从这条会话取当前用户。

授权码流程之所以分成两步，是因为浏览器不可信：授权码通过前端跳转回来，即使被截获，没有客户端密钥也换不出令牌；令牌交换发生在后端，密钥不出服务端。拿到 ID Token 后，应用要验签、校验 `iss` 和 `aud`，确认令牌确实来自可信 IdP、且是发给自己的，才建立会话。

OIDC 登录与 Agent Identity 入站认证衔接如下：

```mermaid
sequenceDiagram
    participant U as 用户浏览器
    participant APP as 业务应用
    participant IDP as OIDC IdP
    participant AG as 智能体运行时
    participant AI as Agent Identity
    U->>APP: 发起登录
    APP-->>U: 跳转到 IdP
    U->>IDP: 登录并确认
    IDP-->>U: 返回授权码
    U->>APP: 登录回调
    APP->>IDP: 后端用授权码换取令牌
    IDP-->>APP: ID Token 等令牌
    APP->>APP: 校验令牌并建立会话
    U->>APP: 提交智能体任务
    APP->>AG: 任务与可信用户上下文
    AG->>AI: 签名调用 GetWorkloadAccessTokenForJWT
    AI->>AI: 检查 RAM 权限并验证用户 JWT
    AI-->>AG: Workload Access Token
```

ID Token 向应用证明用户身份；应用会话把这个身份延续到后续请求。智能体运行时从应用取得的用户上下文，又成为申请 WAT 时的输入。两条链路各自验证一次：业务应用验一次 ID Token，Agent Identity 再按自己的信任配置验一次用户 JWT，彼此不依赖对方的判断。

### 2.2 JWT 验证与 OpenAPI 签名验证

JWT 分支包含两组验证。**OpenAPI 签名和 RAM 权限确认调用方的云身份，JWT 校验确认请求携带的用户身份。**二者同时通过后，Agent Identity 才为指定工作负载签发相应的访问令牌。

这两组验证相互独立：签名校验发生在请求层，回答“请求是不是某个有效云身份发出的”；JWT 校验发生在业务层，回答“这个请求代表哪个用户”。任何一组失败，令牌都不会签发。

JWT 由头部、载荷、签名三段组成，载荷里是可以被读取的声明，签名用来防止篡改。验证方用 IdP 公布的公钥验签，再比对 `iss`、`aud` 和有效期，四项都通过才认可这个用户。所以“JWT 能被解码”不等于“JWT 可信”，关键在于签名是否验得过、受众是否匹配。

| 验证对象 | 主要检查内容 | 认证结果 |
| --- | --- | --- |
| OpenAPI 请求 | 请求签名、云凭证以及调用接口所需的 RAM 权限 | 运行环境有权为该工作负载申请令牌 |
| 用户 JWT | 签名、签发者、受众和有效性 | 用户上下文来自可信 IdP，并符合入站配置 |

用户 JWT 的签发者与受众约束来自已配置的 IdP。业务应用在登录时校验令牌，Agent Identity 在入站时按自己的信任配置再次验证用户 JWT，各自为本段请求建立信任。这也是为什么“业务应用已经验过了”不能成为跳过配置的理由：Agent Identity 并不认识业务应用的会话。

### 2.3 三种 WAT 获取方式

Agent Identity 根据有无用户上下文提供三种接口：

| 接口 | 输入的身份上下文 | 用户身份的可信来源 |
| --- | --- | --- |
| `GetWorkloadAccessTokenForJWT` | 工作负载名称与用户 JWT | Agent Identity 验证的用户令牌 |
| `GetWorkloadAccessTokenForUserId` | 工作负载名称与用户 ID | 业务应用自身的认证与会话管理 |
| `GetWorkloadAccessToken` | 工作负载名称 | 仅建立工作负载身份，适用于无用户任务 |

三者的安全等级差别很大。`ForJWT` 由平台验签，适合有 OIDC 登录的正式场景；`ForUserId` 完全信任调用方传入的用户 ID，平台不做额外验证，调用方必须自己保证 ID 的唯一性和不可伪造；无用户接口则拿不到与个人账户绑定的凭证，只适合定时任务、后台同步这类场景。

选择哪一种，取决于业务能否拿到用户 JWT：有 OIDC 登录的应用天然能拿到 ID Token，直接用 `ForJWT`；自建账号体系签不出标准 JWT，只能用 `ForUserId`，并自行承担 ID 被伪造的风险；定时任务没有用户，用无用户接口。

三种接口均要求 OpenAPI 签名。采用 `userId` 分支时，应用负责认证用户，并从服务端登录会话提取用户 ID，不能从前端参数取；定时任务等无用户场景则直接申请工作负载令牌。

官方 SDK 可以根据上下文选择对应分支：有用户令牌时使用 JWT，只有用户 ID 时使用 `userId`，两者均无时使用无用户方式。应用应在需要用户身份的请求中完整传递相应上下文。

下面的 Python 示例展示 JWT 上下文下的调用方式。运行环境提供云凭证，`login_jwt` 来自业务应用维护的登录上下文：

```python
from agent_identity_python_sdk import IdentityClient


def issue_agent_token(login_jwt: str):
    client = IdentityClient(region_id="cn-beijing")
    return client.get_workload_access_token(
        workload_name="my-agent-workload",
        user_token=login_jwt,
    )
```

### 2.4 WAT 的签发与用途

WAT 是 Agent Identity 签发的有时效性、不透明令牌。不透明意味着它不像 JWT 那样可以被解析出字段，拿到手里只是一串字符；这样设计是因为它封装的是“工作负载 + 用户”的双重信息，不适合让调用方解读，也不适合传给第三方验证。

在用户分支中，WAT 关联工作负载与用户上下文；在无用户分支中，它只代表工作负载。它只对 Agent Identity 有效，用途是调用出站凭证接口，不能直接拿去访问业务 API。SDK 随后携带 WAT 访问 Agent Identity 的出站凭证接口。

有些设计会想把 WAT 直接传给下游服务做身份透传，这是行不通的：下游既不认识签发者，也没有验证它的公钥。WAT 的消费方只有 Agent Identity 和接入权限模块的 AI 网关。

各类凭证在链路中的接收方如下：

| 凭证 | 主要接收方 | 用途 |
| --- | --- | --- |
| OIDC ID Token／用户 JWT | 业务应用、已配置对应信任关系的 Agent Identity | 证明用户身份 |
| WAT | Agent Identity；集成权限模块时的 AI 网关 | 获取资源凭证，或提供工具授权所需的身份上下文 |
| OAuth Access Token、STS 临时凭证、API Key | 相应的资源服务 | 执行实际 API 或工具调用 |

这几类凭证分别连接身份认证、凭证获取和资源访问。它们的有效期、接收方和验证方式都不同，部署时不要把某一种凭证当成“通用通行证”。

## 3. 智能体获取外部工具访问凭证

这一章讲“出站”。智能体根据目标服务的认证方式，携 WAT 申请 OAuth Access Token、STS 临时凭证或 API Key。出站接口会检查工作负载关联角色的权限，例如 `agentidentitydata:GetResourceOAuth2Token` 和 `agentidentitydata:GetResourceAPIKey`。

先给结论：**目标服务支持 OAuth 就走 OAuth，访问阿里云 OpenAPI 可以直接用 STS，只支持密钥认证的服务用 API Key。** 三条路径的权限来源不同，选择时看的是目标服务的认证方式，而不是哪条路权限更大。

最直接的做法是把资源服务的 API Key 写进 Agent 环境变量，省事，但密钥长期有效、所有用户共用、泄漏后无法定位来源。出站凭证管理把这三件事拆开：密钥由平台保管，Agent 按需领取短期凭证，每次领取都留审计记录。

```mermaid
flowchart TD
    A[智能体携 WAT 请求资源凭证] --> I[Agent Identity 检查工作负载权限]
    I --> O[OAuth 凭证提供商]
    I --> S[工作负载关联 RAM 角色]
    I --> K[API Key 凭证提供商]
    O --> OT[OAuth Access Token]
    S --> ST[STS 临时凭证]
    K --> KT[API Key]
    OT --> API[支持 OAuth 的 API 或 MCP]
    ST --> CLOUD[阿里云 OpenAPI]
    KT --> MODEL[模型或密钥认证服务]
```

三条路径的权限来源各不相同：

| 路径 | 主要接口 | 最终权限来源 |
| --- | --- | --- |
| OAuth | `GetResourceOAuth2Token` | 用户授予的范围、目标账号权限及资源服务规则 |
| STS | `AssumeRoleForWorkloadIdentity` | 工作负载关联的 RAM 角色与目标云资源授权 |
| API Key | `GetResourceAPIKey` | 密钥在目标服务中的权限 |

### 3.1 OAuth Access Token：代表用户访问外部服务

支持 OAuth 的 SaaS API、MCP 服务和阿里云 OpenAPI MCP，可以通过 OAuth 凭证提供商取得目标 Access Token。Agent Identity 优先返回可复用的有效令牌；首次访问或需要重新授权时，流程转入用户委托授权。

也就是说，第一次请求凭证时，平台通常还没有可用令牌，会返回一个授权链接；用户完成授权后，平台把令牌存进 Token Vault，后续请求直接复用。调用方看到的接口没变，变的是平台内部走了哪条分支。

令牌复用是这套设计的关键。没有复用时，用户每次提问都要重新授权，体验无法接受；有了 Token Vault，平台在有效期内直接返回缓存令牌，用户只会在首次使用或授权失效时看到授权页。

智能体拿到目标服务的 Access Token 后，用它调用目标 API。实际可访问的数据和操作范围，由该令牌的授权范围、用户账号权限及目标服务的访问规则共同决定——令牌只代表“用户同意过”，不代表“用户能做任何事”。

### 3.2 STS Token：以关联角色访问阿里云资源

访问 ECS、OSS、VPC 等阿里云 OpenAPI 时，智能体调用 `AssumeRoleForWorkloadIdentity`，取得包含 `AccessKeyId`、`AccessKeySecret` 和 `SecurityToken` 的临时凭证，再由云 SDK 签名调用目标服务。这里的“扮演角色”是 STS 的标准动作：调用方用已有身份换取目标角色的临时凭证，过期自动失效。

临时凭证的三部分各有用途：`AccessKeyId` 标识身份，`AccessKeySecret` 用于计算签名，`SecurityToken` 证明这是一份临时凭证。云 SDK 会把三者一起带上，服务端验签后再检查角色策略，判断这次调用是否被允许。

这条路径使用 Workload Identity 关联的 RAM 角色，云操作权限由该角色与资源授权决定。用户上下文用于追溯调用来源；角色策略负责约束具体可执行的操作。

需要留意一个边界：**STS 路径下，Agent 实际拿到的是角色权限，可能大于当前用户的权限。** 如果业务要求“Agent 不能超过用户权限”，就不能只依赖 STS，还需要在应用层或策略层加约束。

官方 STS 文档展示了审计事件中的 `externalIdentityContext`，其中可以包含工作负载身份 ARN 与入站用户声明。它将一次云操作关联到执行该操作的智能体及其调用者，普通 STS 没有这层信息，只能追到角色。

### 3.3 API Key：取得托管密钥

只支持密钥认证的模型或第三方 API，可以通过 API Key 凭证提供商接入。密钥配置在 Agent Identity 中，智能体通过相应接口或 SDK 获取后调用目标服务，代码里不需要硬编码密钥。

API Key 路径沿用密钥在目标服务中的权限。多名用户共用同一密钥时，业务应用负责用户与数据之间的访问控制，目标服务则按密钥规则处理请求——平台不会替你区分用户。百炼高代码教程中的模型调用仍配置 `DASHSCOPE_API_KEY`，它属于业务空间，不区分终端用户。

共用密钥是这条路最大的风险点：A 用户触发的调用和 B 用户触发的调用在目标服务看来完全一样。因此 API Key 更适合公共资源或按空间计费的模型调用，不适合存放用户私有数据。

## 4. 用户委托 OAuth 授权

这一章讲“用户同意”这件事如何变成一张 Agent 可以使用的令牌，以及业务应用在中间要承担哪些校验。

用户委托 OAuth 授权，将“某个用户允许智能体访问某项资源”的关系落实为可使用的 Access Token。Agent Identity 管理授权码交换和令牌保存，业务应用负责授权事务与登录会话的绑定。

为什么不能直接用机器身份？假设 Agent 配了一个高权限 Key，那么这个 Key 能看到的数据，所有通过 Agent 提问的用户都能看到。用户 A 只要问一句“把所有客户的合同列出来”，Agent 就会用那个 Key 把 B、C、D 的数据一起拉出来。用户委托把权限收回到用户本身：用户有什么权限，Agent 才有什么权限。

这一段是整条链路里交互最多的部分：浏览器要跳转、用户要同意、回调要校验、任务要恢复。设计得好不好，直接决定“授权会不会串号”。

### 4.1 从 Authorization Code 到 Access Token

以一次需要读取用户数据并写回结果的工具调用为例，智能体首次向对应凭证提供商请求 Token，Agent Identity 返回授权 URL 与对应的 `session_uri`。业务应用将链接展示给当前用户，用户在目标服务完成登录并同意所请求的权限。

百炼高代码教程里，用户在首次对话时点开的阿里云 MCP 授权链接，走的就是这一段流程；教程中的业务后端只负责把链接展示给用户，并在回调时完成绑定确认。

授权 URL 里包含客户端 ID、回调地址、scope 和 state 等参数，用户打开后会在目标服务完成登录与同意。`session_uri` 是 Agent Identity 为这次授权生成的会话标识，用来在回调时把结果和最初的请求对上。

随后，目标服务把 Authorization Code 返回给 Agent Identity。Agent Identity 通过业务应用回调确认用户绑定，再使用授权码换取令牌。授权码是这次交换中的短期中间凭据，真正被工具 API 接收的是 Access Token。

```mermaid
sequenceDiagram
    participant U as 用户浏览器
    participant APP as 业务应用
    participant AG as 智能体
    participant AI as Agent Identity
    participant AS as 工具授权服务器
    participant TOOL as 工具 API 或 MCP
    APP->>AG: 任务与用户上下文
    AG->>AI: 携 Workload Access Token 请求目标凭证
    AI-->>AG: 首次授权 URL 与 session_uri
    AG-->>APP: 需要用户授权
    APP-->>U: 展示授权链接
    U->>AS: 登录并同意工具权限
    AS-->>U: 重定向到 Agent Identity 回调
    U->>AI: 提交授权码
    AI-->>U: 重定向到业务应用回调
    U->>APP: 带回 state 与 session_uri
    APP->>APP: 校验 state 和当前登录会话
    APP->>AI: CompleteResourceTokenAuth 与当前用户身份
    AI->>AI: 核对初始用户与当前用户
    AI->>AS: 使用授权码换取令牌
    AS-->>AI: Access Token 与可选的 Refresh Token
    AI-->>APP: 会话确认成功
    APP->>AG: 恢复或重试原任务
    AG->>AI: 再次请求目标凭证
    AI-->>AG: OAuth Access Token
    AG->>TOOL: 使用目标 Access Token 调用
    TOOL-->>AG: 业务结果
```

授权结束后，业务应用恢复等待中的任务，智能体再次申请目标凭证，并用取得的 Access Token 执行工具调用。图里出现了两次“请求凭证”，第一次返回授权链接，第二次才返回令牌，这不是重复，而是授权码流程的必然结构。

### 4.2 `state`、`session_uri` 与用户绑定

这套流程通过应用会话和 Agent Identity 授权会话两端校验，将授权结果归入原始调用者：

| 标识 | 来源 | 绑定关系 |
| --- | --- | --- |
| `state` | 业务应用生成并随授权请求传递 | 本次 OAuth 事务与应用登录会话 |
| `session_uri` | Agent Identity 为授权流程生成 | 本次授权会话与初始调用用户 |
| 当前用户身份 | 业务应用从服务端登录会话取得 | 回调确认者与应用账号 |

业务应用收到回调后，先校验 `state` 与当前登录会话，再携带 `session_uri` 和当前用户身份调用 `CompleteResourceTokenAuth`。Agent Identity 比较当前用户与授权会话绑定的初始用户，匹配后继续交换令牌。官方规定每次授权 URL 对应唯一的 `session_uri`，授权链接只能使用一次。

回调处理可以记成三道检查：`state` 对不对、`session_uri` 是否匹配、当前用户是否就是发起人。三道都过，才调用 `CompleteResourceTokenAuth`。

这层绑定防的是一个具体攻击：用户 A 发起授权，把链接转给 B，B 用自己的账号点了同意，授权码回到 A 的任务里，A 就拿到了 B 的资源权限。`state` 防的是 CSRF，`session_uri` 防的是链接转交，两者缺一不可。

应用账号与外部资源账号的租户映射，则由业务系统按自己的账号关联规则处理。平台只保证“授权归到正确的用户”，不负责两套账号体系之间的对应关系。

### 4.3 业务应用保存授权事务

应用可以用一条服务端事务记录关联登录会话、凭证提供商和等待恢复的任务。下面是应用侧记录的设计示例：

```json
{
  "state": "每次事务生成的随机值",
  "initiator_session": "发起任务的登录会话",
  "initiator_subject": "服务端确认的用户主体",
  "provider": "目标凭证提供商",
  "session_uri": "Agent Identity 返回的会话标识",
  "task_id": "等待恢复的任务",
  "status": "pending",
  "expires_at": "短期到期时间"
}
```

回调处理按以下顺序执行：

1. 从有效登录会话中取得当前用户。
2. 用 `state` 查找授权事务，校验所属会话、到期时间和处理状态。
3. 比对回调的 `session_uri` 与事务记录。
4. 调用 `CompleteResourceTokenAuth` 完成服务端用户确认。
5. 更新事务状态，恢复对应任务，并处理重复回调与并发重试。

事务记录的生命周期通常很短：创建时写入，回调时更新，超时后清理。它不保存令牌本身，只保存“这次授权是谁发起的、对应哪个任务”，令牌由 Token Vault 保管。

这里的事务记录和处理顺序属于应用设计；一次性且绑定浏览器会话的 `state` 符合 OAuth 安全最佳实践。第 5 步的幂等容易被忽略：用户可能刷新回调页，授权服务也可能重试，没有幂等处理就会出现一个任务被恢复两次。事务状态由后端程序维护，模型负责的业务对话只展示授权入口和任务进度。

### 4.4 Token Vault 与令牌复用

Agent Identity 把取得的 Access Token 和提供商实际返回的 Refresh Token 加密保存在 Token Vault 中。产品概述说明，Token Vault 使用 KMS 保护敏感凭证，并将凭证访问与工作负载、用户身份关联。

“与身份关联”是关键：同一个凭证提供商下，不同用户、不同工作负载的令牌分开存放，复用时会按当前身份上下文匹配，不会把 A 的令牌发给 B。这也是它和“把 Refresh Token 存进业务数据库”最本质的区别——后者需要业务自己保证隔离。

KMS 是阿里云的密钥管理服务，负责加密密钥的托管与轮转。Token Vault 用 KMS 加密凭证，意味着即使存储介质被访问，拿到的也是密文；凭证的访问本身也会记入审计。

后续任务请求同一资源凭证时，平台按相应身份上下文复用有效令牌，减少重复授权。密钥和 Token 的获取被集中到凭证管理层，业务应用通过会话与任务记录管理用户请求。

### 4.5 Refresh Token 与重新授权

Access Token 过期后，Agent Identity 尝试用 Refresh Token 获取新令牌；刷新凭证失效时，再要求用户授权。官方 SDK 还提供 `force_authentication=True`，用于忽略缓存并重新发起授权，适合“用户主动要求重新授权”这类场景，不适合每次调用都开。

Refresh Token 由目标授权服务器决定是否签发，相关 scope、离线访问参数和有效期按提供商规则配置。授权码流程允许返回 Refresh Token，但其存在与使用条件取决于目标服务：有的提供商默认签发，有的需要显式申请离线访问权限。

官方还说明，Refresh Token 在 365 天内未被使用会被清理，用户需要重新授权。这个期限是闲置期限，不是令牌有效期，长期不用的连接会自然失效。

OAuth 同意建立一段可持续使用的资源访问授权，令牌复用与刷新延续这段关系。对后续某次工具调用的判断，则进入操作层面的权限控制。

## 5. 逐次工具调用授权

这一章讲最后一层控制。前面的 OAuth 解决“能不能拿到令牌”，令牌一旦拿到，在有效期内可以反复使用；但如果某一次调用本身就不该发生——参数越权、金额超限、来源异常——光靠令牌拦不住。

OAuth 的 scope 是粗粒度的，通常在授权时就固定了，比如“读写工单”。它没法表达“只能创建 P0 工单”“金额超过 1000 需审批”“只能在工作时间调用”这类条件，而这些恰恰是企业权限管理的日常需求。

AI 网关与 Cedar 把授权细化到一次工具请求：网关从调用中提取身份和操作信息，构造策略评估请求，再根据结果决定是否把请求转发给后端 MCP 服务。

### 5.1 AI 网关作为策略执行点

Agent Identity 当前的权限策略功能适用于**通过阿里云 AI 网关发布的自建 MCP 服务**。部署时，将自建服务接入网关并绑定权限策略集；智能体调用时携带 WAT，为策略评估提供工作负载和用户身份上下文。

网关在这里扮演策略执行点：它挡在工具前面，解析请求、构造授权请求、拿策略结果、决定放行还是拒绝。绑定关系有两条硬规则：一个策略集可以绑多个网关，但一个网关同时只能绑一个策略集；策略集至少要有一条允许策略，否则默认全部拒绝。

网关从请求里取出 WAT，解析出用户与工作负载身份，再结合工具名和参数构造授权请求。这也是为什么调用方必须携带 WAT：没有它，网关不知道“这次调用是谁发起的”。

```mermaid
flowchart LR
    A[智能体工具请求] --> G[AI 网关]
    G --> P[Cedar 策略评估]
    P --> D{允许或拒绝}
    D -->|允许| T[后端 MCP 服务]
    D -->|拒绝且处于拦截模式| E[返回 403]
    D -->|拒绝但处于观察模式| T
```

权限控制的覆盖范围取决于哪些请求实际经过网关，因此后端 MCP 的访问入口也应与网关部署关系一并设计；如果后端还有别的入口，策略就管不到那条路。

### 5.2 Cedar 如何描述一次工具调用

Cedar 是一种声明式的授权策略语言，用主体、动作、资源和上下文四要素描述“谁能在什么条件下对什么资源做什么”。Agent Identity 的权限模块将用户、工作负载身份、工具操作及调用参数等信息纳入策略评估。

| 评估要素 | 对应信息 | 百炼场景中的设计示例 |
| --- | --- | --- |
| 主体（Principal） | 发起调用的身份及相关属性 | 当前用户、执行任务的工作负载及其关联信息 |
| 动作（Action） | 请求执行的操作 | 查询资源、创建工单、修改配置 |
| 资源（Resource） | 策略保护的目标 | 被调用的 MCP 服务及其受保护资源 |
| 上下文（Context） | 参与判断的调用与环境信息 | 工具参数、目标资源范围、来源 IP、环境条件 |

评估顺序是主体、动作、资源、条件，任何一步不满足就拒绝。策略的写法也围绕这四要素展开：先用 `principal`、`action`、`resource` 圈定适用范围，再用 `when` 子句写条件。

一条 Cedar 策略由三部分组成：效果（允许或拒绝）、适用范围（主体、动作、资源）、条件（`when` 子句）。评估时默认拒绝，只有命中允许策略才放行，所以策略集里至少要有一条允许规则，否则所有请求都会被拦。

具体字段由服务接入和策略模型定义。比如可以把“某用户可读取某项目数据”和“某用户可向该项目写入结果”设计为不同规则，并让工具参数参与范围判断。

这样，OAuth scope 决定目标服务授予的访问范围，Cedar 策略进一步约束当前身份在当前上下文中可以执行的调用。两层授权分别作用于资源凭证和具体操作，scope 粗、策略细，互相补充而不是替代。

### 5.3 观察模式与拦截模式

权限模块的执行模式决定拒绝结果是否阻断请求：

| 模式 | 策略返回拒绝时的行为 | 使用目的 |
| --- | --- | --- |
| 观察模式 | 记录评估结果，继续放行 | 验证策略覆盖范围和实际调用情况 |
| 拦截模式 | 阻断请求，返回 403 | 在运行中执行访问限制 |

策略上线可以先在观察模式下核对真实请求，再切换为拦截模式。观察模式下所有请求都放行，如果误以为它已经生效，就会得出“策略没用”的错误结论。

观察模式下可以重点看日志里的 `allow`、`enforcementMode` 和 `reasons` 字段：`allow` 是评估结果，`enforcementMode` 是当前模式，`reasons` 为空通常意味着没有任何允许策略命中，属于默认拒绝。

实际权限边界由策略内容、执行模式和流量入口共同构成。三者任一处不匹配，最终效果都会和设计预期不同。

### 5.4 将敏感操作确认接入调用链路

对于删除数据、覆盖结果等操作，业务应用可以在执行前展示目标、参数和影响范围，取得用户确认，再恢复待执行任务。确认状态由后端维护，工具调用前由程序或已接入相应上下文的策略检查。这是一种应用层设计，适合把用户意图落实到具体操作。

审计记录可以用任务标识串联登录用户、工作负载、凭证提供商、工具参数、策略结果和资源操作。云资源调用可结合 `externalIdentityContext` 与 ActionTrail，第三方工具则结合应用和目标服务日志；记录中保留追溯标识，访问令牌交由凭证管理层处理。

审计链路可以这样串：登录日志里有用户，Agent 调用日志里有工作负载 ARN，STS 事件里有 `externalIdentityContext`，工具日志里有任务 ID。把这几个标识保留下来，一次越权调用才能定位到具体的人和具体的 Agent。

## 参考文档

查阅日期：2026 年 11 月 18 日。

1. [阿里云百炼：Managed Agents API 概览][managed-api]
2. [Agent Identity：什么是智能体身份][agent-overview]
3. [阿里云百炼：Connector 概览][connector-overview]
4. [Agent Identity：入站认证与授权][inbound]
5. [Agent Identity：工作负载身份管理][workload-management]
6. [Agent Identity：出站凭证与授权][outbound]
7. [OpenID Connect Core 1.0，含勘误集 2][oidc-core]
8. [RFC 6749：OAuth 2.0 授权框架][oauth-rfc]
9. [Agent Identity：获取 Workload Access Token][workload-token]
10. [Agent Identity：OIDC 身份提供商管理][idp-management]
11. [Agent Identity：用户池概览][user-pool]
12. [Agent Identity：OAuth 凭证提供商管理][oauth-provider]
13. [Agent Identity：获取 OAuth Access Token 与会话绑定][oauth-token]
14. [RFC 9700：OAuth 2.0 安全最佳实践][oauth-security]
15. [Agent Identity：获取 STS Token][sts-token]
16. [Agent Identity：获取 API Key][api-key]
17. [Agent Identity：Agent 权限概览][agent-permissions]
18. [在百炼高代码中使用 Agent Identity][high-code]
19. [阿里云百炼：权限管理][bailian-permissions]
20. [阿里云百炼 Connector：OAuth 2.0 配置][connector-oauth]
21. [阿里云百炼 Connector：快速开始][connector-quickstart]

[managed-api]: https://help.aliyun.com/zh/model-studio/managed-agents-api-overview
[agent-overview]: https://help.aliyun.com/zh/agentidentity/what-is-agent-identity
[connector-overview]: https://help.aliyun.com/zh/model-studio/connector/overview
[inbound]: https://help.aliyun.com/zh/agentidentity/inbound/
[workload-management]: https://help.aliyun.com/zh/agentidentity/workload-identity-management
[outbound]: https://help.aliyun.com/zh/agentidentity/outbound/
[oidc-core]: https://openid.net/specs/openid-connect-core-1_0.html
[oauth-rfc]: https://www.rfc-editor.org/rfc/rfc6749
[workload-token]: https://help.aliyun.com/zh/agentidentity/obtain-workload-access-token
[idp-management]: https://help.aliyun.com/zh/agentidentity/identity-provider-management
[user-pool]: https://help.aliyun.com/zh/agentidentity/user-pool
[oauth-provider]: https://help.aliyun.com/zh/agentidentity/oauth-credential-provider-management
[oauth-token]: https://help.aliyun.com/zh/agentidentity/obtain-oauth-access-token
[oauth-security]: https://www.rfc-editor.org/rfc/rfc9700
[sts-token]: https://help.aliyun.com/zh/agentidentity/obtain-sts-token
[api-key]: https://help.aliyun.com/zh/agentidentity/obtain-api-key
[agent-permissions]: https://help.aliyun.com/zh/agentidentity/agent-permissions-overview
[high-code]: https://help.aliyun.com/zh/agentidentity/using-agent-identity-in-bailian-high-code
[bailian-permissions]: https://help.aliyun.com/zh/model-studio/permission-management-overview/
[connector-oauth]: https://help.aliyun.com/zh/model-studio/connector/oauth
[connector-quickstart]: https://help.aliyun.com/zh/model-studio/connector/quickstart
