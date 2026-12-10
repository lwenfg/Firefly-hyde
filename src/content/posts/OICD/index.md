---
title: OIDC 学习记录：身份认证与 ID Token 详解
published: 2026-11-14
updated: 2026-12-09
pinned: false
image: "api"
slug: /oidc-intro
tags: ["HTTP", "OAuth2", "OIDC", "JWT"]
category: 身份认证
draft: false
lang: ""
description: "承接 OAuth 2.0 授权框架，系统阐述 OIDC 的核心参与方、协议扩展机制，以及 ID Token 的结构规范、密码学校验流程与工程应用边界。"
descriptionSource: manual
---

在前文 [OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 中已经明确了一个核心协议边界：**OAuth 2.0 本质上是面向资源委派的授权（Authorization）框架，而非身份认证（Authentication）协议**。该协议规范了第三方客户端如何在不获取用户凭证的前提下获得受保护资源的访问许可，但并未定义如何以标准化、可验证的方式向客户端证明“当前通过验证的最终用户身份”。

然而，现代分布式系统与企业级身份治理普遍依赖两类典型的身份认证场景：

- **单点登录（SSO，Single Sign-On）**：用户在多个互信应用系统构成的身份域内仅需完成一次身份认证，即可在会话有效期内无缝访问全部关联系统（如统一门户、企业邮箱与内部办公系统），无需重复提交凭证。
- **第三方联合登录（Federated / Social Login）**：用户无需在目标应用内重新维护独立账号密码，而是依托受信任的外部身份平台（如 Google、GitHub 等）完成身份核验并接入目标系统。

**OIDC（OpenID Connect）** 正是建立在 OAuth 2.0 协议族之上的开放身份认证标准。它在完整复用 OAuth 2.0 授权流程的基础上，引入了标准化的身份断言凭证 **`ID Token`**、协议自动发现机制以及统一的用户信息接口，从而实现了“集中式身份认证”与“业务应用逻辑”的架构解耦。

## 1. 协议演进背景：认证与授权的边界划分

在微服务架构、前后端分离与多终端协同成为主流的背景下，传统的有状态 `Cookie-Session` 认证模式在跨系统统一身份管理中存在显著局限：

- **跨域与跨终端受限**：Cookie 机制受制于浏览器同源策略，在移动原生应用、桌面客户端及多域名体系下缺乏通用性。
- **水平扩展成本高**：服务端须集中存储并同步海量会话状态，集群部署下强依赖 Redis 等分布式缓存设施，增加了系统耦合与运维复杂度。
- **身份孤岛与治理困难**：多业务系统各自维护独立的账户体系与登录态，不仅导致用户反复认证，也使统一审计、权限回收与安全策略实施难以落地。

为解决跨系统资源访问问题，业界率先制定了 **OAuth 2.0** 规范；但在将其延伸至用户登录场景时，必须严格区分以下两个基础安全概念：

- **认证（Authentication，简称 AuthN）**：旨在确认主体的真实身份，回答 **“你是谁（Who are you）”** 的问题，通常依据口令、多因素凭证或受信任机构签发的密码学断言完成核验。
- **授权（Authorization，简称 AuthZ）**：在已确认身份或委派关系的前提下，裁决主体对特定资源的操作边界，回答 **“允许执行何种操作（What are you allowed to do）”** 的问题。

OAuth 2.0 仅界定了授权委派机制，并未对身份认证语义作出标准化约束。**OIDC** 通过在 OAuth 2.0 之上叠加标准身份认证层弥补了这一空白，其核心载体即遵循 JWT 规范并经数字签名的 **`ID Token`**：

$$
\text{OIDC} = \text{OAuth 2.0（授权框架）} + \text{ID Token（身份认证层）}
$$

> [!NOTE]
> **前置文献衔接**
>
> 关于底层 OAuth 2.0 标准授权码模式（含 `client_id`、`client_secret`、前后端通道隔离、PKCE 及 `refresh_token` 续期机制）与 JWT 编码及签名原理，请参阅前置文章 [OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 与 [JWT 学习记录：一种无状态认证机制](/posts/jwt-introduction/)。本文不再赘述基础授权码交互细节，而是聚焦 **OIDC 对 OAuth 2.0 的协议扩展点**，重点剖析 **`ID Token` 的结构规范、校验规程与工程应用边界**。

## 2. 核心参与方及其与 OAuth 2.0 的映射关系

OIDC 规范定义了三类核心参与方，其职责与 OAuth 2.0 架构中的角色存在明确的映射关系：

| OIDC 角色                         | 对应 OAuth 2.0 角色                  | 核心职责                                                                     |
| --------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------- |
| **最终用户（End-User）**          | 资源所有者（Resource Owner）         | 发起认证请求、接受身份核验的主体                                             |
| **依赖方（Relying Party）**       | 客户端（Client）                     | 需确认用户身份的业务应用，依赖身份提供商签发的身份断言完成登录认证           |
| **身份提供商（OpenID Provider）** | 授权服务器（Authorization Server）等 | 负责核实最终用户身份，向依赖方签发 `ID Token`，并提供标准化的用户信息查询接口 |

在协议架构层面，身份提供商除履行 OAuth 2.0 授权服务器的认证与令牌签发职责外，通常亦作为资源服务器对外暴露标准的 `/userinfo` 端点，供依赖方在需要时按权限拉取更详尽的用户属性。

## 3. OIDC 对 OAuth 2.0 的协议扩展机制

在生产实践中，OIDC 最推荐采用的工作流仍为 OAuth 2.0 的**授权码模式（Authorization Code Flow）**，严格遵循“前端通道传递一次性授权码 `code`、后端通道交换令牌”的安全隔离原则。在此框架之上，OIDC 引入了四项关键协议扩展：

1. **授权端点请求参数扩展（`/authorize`）**
   - **`scope` 强制包含 `openid`**：该值作为 OIDC 协议的显式触发标识，声明当前请求为身份认证流程而非单纯的资源授权。依赖方可根据最小必要原则附加标准声明作用域，如 `profile`（基础档案）、`email`（电子邮箱）与 `phone`（联系电话）。
   - **`nonce`（防重放随机值）**：由依赖方生成并与当前客户端会话强绑定的高熵随机字符串。身份提供商须将其原样写入最终签发的 `ID Token` 载荷中，用于将身份令牌与特定认证请求绑定，从而防御令牌重放攻击。

   ```http
   GET /authorize?
     response_type=code
     &client_id=s6BhdRkqt3
     &redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
     &scope=openid%20profile%20email
     &state=xyz
     &nonce=n-0S6_WzA2Mj
   HTTP/1.1
   Host: identity-provider.example.com
   ```

2. **令牌端点响应载荷扩展（`/token`）**
   - 依赖方凭授权码 `code` 请求 `/token` 端点时，身份提供商除返回标准的 `access_token`（及可选的 `refresh_token`）外，须在 JSON 响应体中额外返回 **`id_token`** 字段：

   ```json
   {
     "access_token": "ACCESS_TOKEN",
     "token_type": "Bearer",
     "expires_in": 3600,
     "refresh_token": "REFRESH_TOKEN",
     "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFiOTRjLi4uIn0.eyJpc3MiOiJodHRwczovL2lkZW50aXR5LXByb3ZpZGVyLmV4YW1wbGUuY29tIi..."
   }
   ```

3. **协议自动发现与公钥分发机制（Discovery & JWKS）**
   - 依据 *OpenID Connect Discovery 1.0* 规范，身份提供商应在固定路径 `/.well-known/openid-configuration` 发布标准化元数据文档，声明各协议端点 URI、支持的作用域与签名算法，并通过 **`jwks_uri`** 字段公布 JSON Web Key Set（JWKS）非对称公钥集合。该机制使依赖方能够自动化获取配置并支持签名密钥的平滑轮换。

4. **标准化用户信息端点（`/userinfo`）**
   - 在纯 OAuth 2.0 实践中，各服务提供方的用户信息接口路径与数据模型互不兼容。OIDC 统一定义了受 `access_token` 保护的 `/userinfo` 端点，依赖方通过标准 `Bearer` 认证请求即可获取格式一致的 JSON 用户声明集合。

下图略去了 OAuth 2.0 的常规细粒度交互，重点刻画 OIDC 引入的身份认证与验签流程：

```mermaid
sequenceDiagram
    autonumber
    actor User as 最终用户
    participant Client as 依赖方（客户端）
    participant Provider as 身份提供商

    User->>Client: 发起统一身份认证请求
    Client-->>User: 重定向至身份提供商 /authorize<br/>携带 scope=openid profile email 与 nonce
    User->>Provider: 完成身份核验与授权确认（若全局会话有效则静默通过）
    Provider-->>Client: 经浏览器回调返回一次性授权码 code 与 state

    Note over Client,Provider: 以下令牌交换与密码学验签于后端通道执行
    Client->>Provider: 提交 code（及 client_secret / PKCE 参数）请求 /token
    Provider-->>Client: 返回 id_token、access_token（及可选 refresh_token）
    Client->>Provider: 获取 /.well-known/openid-configuration 与 JWKS 公钥集合
    Client->>Client: 执行 id_token 签名验证与核心声明校验（iss、aud、exp、nonce）

    opt 需获取补充或实时用户属性
        Client->>Provider: 携带 access_token 请求 /userinfo 端点
        Provider-->>Client: 返回标准化用户声明 JSON
    end

    Client-->>User: 依据 (iss, sub) 映射本地账户并签发本地会话凭证
```

## 4. 核心身份凭证：ID Token 的结构、校验与工程应用

作为 OIDC 协议的核心安全制品，**`ID Token`** 本质上是遵循 JWT（RFC 7519）规范、经身份提供商数字签名（JWS，必要时可叠加 JWE 加密）的自包含身份断言（Identity Assertion）。其唯一协议语义在于向依赖方提供不可抵赖的密码学证明，用以确认**已通过认证的主体标识、认证签发方以及认证事件发生的时间上下文**。

### 4.1 数据结构与标准声明（Claims）

对 `ID Token` 执行 Base64URL 解码后，其典型的 Header 与 Payload 结构如下所示：

**Header：**

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "2026-key-01"
}
```

**Payload：**

```json
{
  "iss": "https://identity-provider.example.com",
  "sub": "248289761001",
  "aud": "s6BhdRkqt3",
  "exp": 1796719200,
  "iat": 1796715600,
  "auth_time": 1796715590,
  "nonce": "n-0S6_WzA2Mj",
  "name": "Jane Doe",
  "email": "janedoe@example.com",
  "email_verified": true
}
```

依据 *OpenID Connect Core 1.0* 规范，核心声明的定义与安全约束如下表所示：

| 声明字段         | 所属结构 | 规范要求 | 语义定义与安全约束                                                                          |
| ---------------- | -------- | -------- | ------------------------------------------------------------------------------------------- |
| `kid`            | Header   | 推荐     | 密钥标识符（Key ID），用于在身份提供商的 JWKS 公钥集合中唯一定位对应的验签公钥              |
| `iss`            | Payload  | 必选     | 签发者标识（Issuer），采用区分大小写的 HTTPS URL 唯一标识身份提供商                         |
| `sub`            | Payload  | 必选     | 主题标识符（Subject），用户在该身份提供商作用域内**全局唯一且不可变更**的稳定标识           |
| `aud`            | Payload  | 必选     | 受众标识（Audience），指明该断言的目标消费方，必须包含当前依赖方的 `client_id`              |
| `exp`            | Payload  | 必选     | 过期时间（Unix 时间戳，单位为秒），超出该时间阈值后依赖方必须拒绝接受该令牌                 |
| `iat`            | Payload  | 必选     | 签发时间（Unix 时间戳，单位为秒），记录身份断言的生成时刻                                   |
| `auth_time`      | Payload  | 条件必选 | 最终用户实际完成交互式身份核验的时间戳，用于敏感业务场景判断是否强制要求重新认证（`max_age`） |
| `nonce`          | Payload  | 条件必选 | 若认证请求携带了 `nonce`，身份提供商须原样回填该值以支持依赖方执行防重放校验                |
| `name` / `email` | Payload  | 可选     | 依据请求作用域附加的标准用户属性声明；使用 `email` 时应结合 `email_verified` 判断其可信度   |

### 4.2 依赖方的验证规程

依赖方获取 `ID Token` 后，**严禁仅通过 Base64URL 解码即信任其载荷内容**。依据 *OpenID Connect Core 1.0* 第 3.1.3.7 节的强制验证要求，依赖方必须严格执行以下两阶段校验：

1. **密码学签名验证**
   - 依赖方通过发现文档中的 `jwks_uri` 获取并缓存身份提供商的公钥集合（JWKS）。
   - 依据 `ID Token` Header 中的 `kid` 匹配对应公钥，并严格校验 `alg` 字段是否属于预期白名单（防范算法降级或 `alg: none` 攻击），随后采用非对称算法（如 `RS256`、`ES256`）验证 JWS 签名完整性。验签未通过者须立即拒绝。
2. **核心声明合法性校验**
   - **签发者校验（`iss`）**：`iss` 值必须与依赖方预先配置的受信任身份提供商标识严格精确匹配。
   - **受众校验（`aud` 与 `azp`）**：`aud` 必须包含当前依赖方的 `client_id`；若 `aud` 为多值数组，则必须进一步核验授权方声明 `azp` 与当前 `client_id` 一致，防范跨应用令牌混用攻击。
   - **时效性校验（`exp`）**：当前系统时间（可允许极小范围的时钟偏移容差）必须早于 `exp`。
   - **防重放校验（`nonce`）**：若授权请求中提交了 `nonce`，Payload 中的 `nonce` 必须与当前会话状态存储的原始值完全一致。

### 4.3 工程应用：本地会话建立与单点登录机制

通过上述校验后，`ID Token` 在应用系统中的核心工程价值体现在以下两个层面：

#### 1. 联合身份映射与本地会话建立

`ID Token` 的协议职责止步于完成外部身份认证，其本身并不等同于业务系统的持久登录态。依赖方须完成以下三步状态转换：

1. **构建联合唯一标识**：提取 **`(iss, sub)` 二元组**作为用户的外部唯一主键。由于不同身份提供商颁发的 `sub` 命名空间相互独立，单凭 `sub` 无法保证全局唯一性，必须与 `iss` 联合索引。
2. **本地账户关联与供给**：在依赖方本地用户存储中检索 `(iss, sub)` 映射记录。若存在既定绑定关系则直接关联；若为首次访问，则触发账户绑定流程，或依据已验证的用户声明执行按需自动建户（**JIT，Just-in-Time Provisioning**）。
3. **签发独立本地会话**：由依赖方依据自身安全架构为用户建立本地登录会话（例如签发具备 `HttpOnly`、`Secure` 与 `SameSite` 属性的本地 Session Cookie 或内部会话凭证），至此完整的身份认证流程宣告结束。

#### 2. 多系统单点登录（SSO）的实现机理

基于 `ID Token` 与身份提供商的集中式会话管理，多系统单点登录的运作机制可清晰归纳如下：

- 设应用 A 与应用 B 均注册为同一身份提供商下的独立依赖方。
- 最终用户首次访问应用 A 并通过身份核验后，身份提供商除向应用 A 签发受众为 `aud=A` 的 `ID Token` 外，同时在身份提供商自身域名下建立全局认证会话（SSO Session）。
- 当用户随后访问应用 B 时，应用 B 将浏览器重定向至身份提供商的 `/authorize` 端点；身份提供商检测到浏览器持有有效的全局认证会话，无需再次要求用户输入凭证，直接签发授权码并最终向应用 B 下发受众为 `aud=B` 的独立 `ID Token`。
- 应用 B 完成验签并建立自身的本地会话。由此，各业务应用在保持会话与受众严格隔离的前提下，实现了跨系统的统一认证体验。

> [!WARNING]
> **工程实践中的三项典型安全误区**
>
> - **严禁将 `ID Token` 替代 `Access Token` 调用资源服务器 API**：`ID Token` 的受众（`aud`）限定为依赖方自身，仅承载身份认证断言而不具备资源访问授权语义，将其透传给下游 API 将破坏最小权限与受众隔离原则；受保护资源调用必须使用 `access_token`。
> - **严禁将 `ID Token` 的过期时间等同于本地登录态生命周期**：`ID Token` 属于短生命周期的一次性认证回执（通常为数分钟至数十分钟）；本地登录态的维持、滑动续期与主动注销应由依赖方自身的会话管理机制独立控制。
> - **严禁将 `email` 或 `name` 作为用户唯一主键**：电子邮箱与显示名称均属可变属性，且部分身份提供商不保证邮箱的唯一性或已验证状态；账户映射必须严格以 **`(iss, sub)`** 为唯一依据。

### 4.4 `ID Token`、`Access Token` 与 `UserInfo` 端点的语义对比

在 OIDC 系统集成过程中，明确区分 `ID Token`、`Access Token` 与 `/userinfo` 端点的协议职责是避免架构混用的前提：

| 对比维度 | `ID Token`                                   | `Access Token`                               | `UserInfo` 端点（`/userinfo`）                     |
| -------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------------- |
| 协议语义 | **身份认证（AuthN）**                        | **资源授权（AuthZ）**                        | **标准化用户属性查询接口**                         |
| 目标受众 | **依赖方（客户端）**                         | **资源服务器（Resource Server）**            | 由依赖方携带 `access_token` 向身份提供商发起调用   |
| 数据格式 | 规范强制要求为 **JWT**（经 JWS 签名）        | 规范未作强制限定（JWT 或不透明令牌均可）     | 标准化 **JSON** 声明对象                           |
| 核心用途 | 证明已通过核验的用户身份及认证事件上下文     | 证明客户端被授予访问特定受保护资源的权限范围 | 按需获取更详尽或实时更新的用户档案属性             |
| 消费方式 | 依赖方本地执行密码学验签与声明解析以建立会话 | 客户端按不透明凭证透传给资源服务器校验       | 当 `ID Token` 仅保留最小声明集合时用于补充用户资料 |

在架构设计上，应遵循载荷最小化原则，使 `ID Token` 仅承载 `iss`、`sub`、`aud` 等核心身份断言，避免因嵌入过多易变属性导致令牌膨胀或信息陈旧；对于头像、组织架构、联系方式等扩展资料，建议由依赖方凭 `access_token` 按需调用 `/userinfo` 端点获取最新状态。

## 5. 总结

纵观现代 Web 身份安全体系的演进脉络，JWT、OAuth 2.0 与 OIDC 三者在协议栈中各司其职、层层递进：

- **JWT（RFC 7519）** 奠定了自包含、可密码学验证的结构化令牌格式基础；
- **OAuth 2.0（RFC 6749）** 构建了前后端通道隔离的授权委派框架，并借助 PKCE 与 Refresh Token 轮换机制保障令牌交换安全；
- **OIDC（OpenID Connect 1.0）** 在 OAuth 2.0 之上补齐了标准身份认证层，依托 **`ID Token`**、协议自动发现（JWKS）与 **`UserInfo`** 端点，为单点登录与联合身份认证确立了严谨、可互操作的工程标准。

## 参考文献

1. OpenID Foundation. *OpenID Connect Core 1.0 incorporating errata set 2*. [https://openid.net/specs/openid-connect-core-1_0.html](https://openid.net/specs/openid-connect-core-1_0.html)
2. OpenID Foundation. *OpenID Connect Discovery 1.0 incorporating errata set 2*. [https://openid.net/specs/openid-connect-discovery-1_0.html](https://openid.net/specs/openid-connect-discovery-1_0.html)
3. IETF. *RFC 7519: JSON Web Token (JWT)*. [https://www.rfc-editor.org/rfc/rfc7519](https://www.rfc-editor.org/rfc/rfc7519)
4. IETF. *RFC 6749: The OAuth 2.0 Authorization Framework*. [https://www.rfc-editor.org/rfc/rfc6749](https://www.rfc-editor.org/rfc/rfc6749)
