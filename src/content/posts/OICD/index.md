---
title: OIDC 学习记录：身份认证与 ID Token 详解
published: 2026-11-14
updated: 2026-12-08
pinned: false
image: "api"
slug: /oidc-intro
tags: ["HTTP", "OAuth2", "OIDC", "JWT"]
category: 身份认证
draft: false
lang: ""
description: "承接 OAuth 2.0 授权流程，梳理 OIDC 的核心角色、协议扩展点，以及 ID Token 的结构、校验方法与业务落地实践。"
descriptionSource: manual
---

在上一篇 [OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 中，我们明确了一个重要边界：**OAuth 2.0 本质上是一套授权（Authorization）协议，而不是身份认证（Authentication）协议**。它解决的是“第三方应用能否代表用户访问某项资源”，但协议本身并没有标准地回答“当前登录的用户究竟是谁”。

而在实际业务中，**单点登录（SSO）**和**第三方登录（Social Login）**恰恰需要一套标准化的身份认证方案：

- **单点登录（SSO，Single Sign-On）**：在多个相互信任的应用系统中，用户只需登录一次，就能无缝访问全部互信应用（例如登录公司统一门户后，直接打开企业邮箱、OA 系统等，无需重复输入密码）。
- **第三方登录（Social Login）**：用户无需在当前网站重新注册账号，直接借用 Google、GitHub 等已有平台的账号完成身份验证并登录。

**OIDC（OpenID Connect）** 正是构建在 OAuth 2.0 之上的现代身份认证标准协议。它直接复用了 OAuth 2.0 的基础授权框架，并在此之上引入了标准身份凭证 **`ID Token`** 与用户信息接口，让应用客户端能够安全、标准化地确认最终用户身份，彻底解耦“用户认证”与“业务应用”。

## 1. 为什么需要 OIDC

在微服务、前后端分离与多端应用普及的今天，传统的 `Cookie-Session` 认证模式在统一身份体系下存在明显局限：

- **跨域与跨端受限**：Cookie 强依赖浏览器的同源策略，移动 App、桌面端与多域名架构难以直接复用。
- **扩展成本高**：服务端需要维护海量会话状态，集群或微服务部署下必须依赖 Redis 等集中式存储来共享 Session。
- **多系统割裂**：企业内部若有十几个独立系统，各自维护账号与登录态会导致用户反复登录，权限治理也极其困难。

为了统一解决跨系统访问问题，行业先推出了 **OAuth 2.0**。但在将它用于“登录”之前，必须分清两个核心概念：

- **认证（Authentication，简称 AuthN）**：解决 **“你是谁（Who are you）”** 的问题，通过密码、验证码、生物特征或受信任的身份凭证核实用户身份（好比进公司大楼前刷工牌，证明你是合法员工）。
- **授权（Authorization，简称 AuthZ）**：解决 **“你能干什么（What are you allowed to do）”** 的问题，决定用户或第三方应用拥有哪些资源的访问权限（好比工牌能刷开普通办公区，但无权进入核心机房）。

OAuth 2.0 负责的是授权，并未标准化身份认证流程。为了补齐这块拼图，**OIDC** 在 OAuth 2.0 的基础上增加了标准身份认证层，核心产物就是采用 JWT 格式签名的 **`ID Token`**：

$$
\text{OIDC} = \text{OAuth 2.0（授权框架）} + \text{ID Token（身份认证层）}
$$

> [!NOTE]
> **前置知识衔接**
>
> 关于底层的 OAuth 2.0 标准授权码流程（含 `client_id` / `client_secret`、前后端通道隔离、PKCE 与 `refresh_token` 机制）以及 JWT 的基础编码与签名原理，可参考前置文章 [OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 和 [JWT 学习记录：一种无状态认证机制](/posts/jwt-introduction/)。本文不再重复基础授权码步骤，而是聚焦 **OIDC 在 OAuth 2.0 之上的增量扩展**，重点拆解 **`ID Token` 的结构、校验与业务运用**。

## 2. OIDC 的核心角色（与 OAuth 2.0 对照）

OIDC 定义了三个核心角色，它们与 OAuth 2.0 中的角色一一对应：

| OIDC 角色                           | 对应 OAuth 2.0 角色                   | 核心职责                                                             |
| ----------------------------------- | ------------------------------------- | -------------------------------------------------------------------- |
| **最终用户（End-User）**            | 资源所有者（Resource Owner）          | 发起登录、需要被核实身份的最终用户                                   |
| **依赖方（RP，Relying Party）**     | 客户端（Client）                      | 需要验证用户身份的业务应用，依赖 OP 确认当前用户身份                 |
| **身份提供商（OP，OpenID Provider）** | 授权服务器（Authorization Server）等 | 负责核实最终用户身份，向 RP 签发 `ID Token` 并提供标准用户信息接口   |

其中，OP 除了承担授权服务器的令牌签发职责外，通常还会暴露标准的 `/userinfo` 端点（扮演资源服务器角色），用于在需要时向 RP 返回更详细的用户档案。

## 3. OIDC 在 OAuth 2.0 之上的核心增量

OIDC 最常用、最安全的依然是 OAuth 2.0 的**授权码模式（Authorization Code Flow）**——同样遵循“前端通道换 `code`、后端通道换令牌”的隔离原则。

在复用 OAuth 2.0 授权码流程的基础上，OIDC 主要增加了 **4 处核心扩展**：

1. **授权请求增量（`/authorize`）**
   - **`scope` 必须包含 `openid`**：这是 OIDC 的标志性参数，用来告知 OP 这是一次身份认证请求而非纯 OAuth 授权。通常还会按需附带标准 scope，如 `profile`（昵称、头像等基础资料）、`email`（邮箱）、`phone`（手机号）等。
   - **`nonce`（防重放随机值）**：RP 生成并与当前用户会话绑定的随机字符串。OP 会在签发 `ID Token` 时将其原样写入 Payload 中，用于防止**重放攻击**（与防御 CSRF 的 `state` 各司其职）。

   ```http
   GET /authorize?
     response_type=code
     &client_id=s6BhdRkqt3
     &redirect_uri=https%3A%2F%2Frp.example.com%2Fcallback
     &scope=openid%20profile%20email
     &state=xyz
     &nonce=n-0S6_WzA2Mj
   HTTP/1.1
   Host: op.example.com
   ```

2. **令牌响应增量（`/token`）**
   - 当 RP 用 `code` 向 `/token` 端点换取令牌时，OP 除了返回 `access_token`（以及可选的 `refresh_token`），还会**额外返回一个 `id_token`**：

   ```json
   {
     "access_token": "ACCESS_TOKEN",
     "token_type": "Bearer",
     "expires_in": 3600,
     "refresh_token": "REFRESH_TOKEN",
     "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFiOTRjLi4uIn0.eyJpc3MiOiJodHRwczovL29wLmV4YW1wbGUuY29tIi..."
   }
   ```

3. **标准发现文档与公钥端点（Discovery & JWKS）**
   - OP 通过固定路径 `/.well-known/openid-configuration` 暴露元信息（包括 `/authorize`、`/token`、`/userinfo` 地址及支持的签名算法），同时通过 **`jwks_uri`** 公开用于签发 `ID Token` 的非对称公钥集合（JWKS），便于 RP 自动接入并在本地完成验签。

4. **标准 `UserInfo` 端点（`/userinfo`）**
   - 在纯 OAuth 2.0 时代，各平台获取用户资料的 API 路径和字段格式各不相同；OIDC 将其统一为标准的 `/userinfo` 端点，RP 携带 `access_token` 即可拉取标准化的用户档案 JSON。

下面这张简图省略了 OAuth 2.0 基础交互细节，重点标出 OIDC 新增的认证闭环：

```mermaid
sequenceDiagram
    autonumber
    actor User as 最终用户 (End-User)
    participant RP as 依赖方 / 客户端 (RP)
    participant OP as 身份提供商 (OP)

    User->>RP: 点击统一登录
    RP-->>User: 重定向至 OP /authorize<br/>携带 scope=openid profile email 与 nonce
    User->>OP: 完成登录认证并同意授权（若已有 OP 全局会话则免密跳过）
    OP-->>RP: 通过浏览器回调返回一次性授权码 code 与 state

    Note over RP,OP: 以下令牌交换与验签在后端通道完成
    RP->>OP: 携带 code（及 client_secret / PKCE）请求 /token
    OP-->>RP: 返回 id_token + access_token（及可选 refresh_token）
    RP->>OP: 按需拉取 /.well-known/openid-configuration 与 JWKS 公钥
    RP->>RP: 本地验签 id_token 并校验 iss、aud、exp、nonce

    opt 需要更详细或实时的用户档案
        RP->>OP: 携带 access_token 请求 /userinfo 端点
        OP-->>RP: 返回标准用户信息 JSON
    end

    RP-->>User: 基于 (iss, sub) 关联本地账号并建立本地登录会话
```

## 4. OIDC 的核心凭证：ID Token 详解

在 OIDC 引入的所有扩展中，**`ID Token`** 是最核心的产物。它是一个遵循 JWT 格式、经 OP 数字签名（JWS，必要时可叠加 JWE 加密）的自包含身份断言令牌，专门用来向 RP 证明：**“刚刚完成认证的用户究竟是谁、由谁完成认证，以及这次认证发生在什么时候”**。

### 4.1 `ID Token` 的结构与核心 Claims

将 `ID Token` 解码后，可以看到标准的 Header 与 Payload 结构：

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
  "iss": "https://op.example.com",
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

其中，OIDC 规范定义的核心声明（Claims）及其作用如下：

| 字段             | 位置    | 是否必选 | 含义与作用                                                                            |
| ---------------- | ------- | -------- | ------------------------------------------------------------------------------------- |
| `kid`            | Header  | 推荐     | 密钥标识（Key ID），告诉 RP 应使用 OP 的 JWKS 公钥列表中的哪一把公钥进行验签          |
| `iss`            | Payload | 必选     | 签发者（Issuer），OP 的唯一 HTTPS URL 标识                                            |
| `sub`            | Payload | 必选     | 主题（Subject），用户在该 OP 下的**全局唯一且不可变**的标识符                         |
| `aud`            | Payload | 必选     | 受众（Audience），表明该 `ID Token` 是签发给哪个客户端的，必须包含当前 RP 的 `client_id` |
| `exp`            | Payload | 必选     | 过期时间（Unix 时间戳，秒），超过该时间后 RP 必须拒绝接受                             |
| `iat`            | Payload | 必选     | 签发时间（Unix 时间戳，秒）                                                           |
| `auth_time`      | Payload | 可选     | 用户实际完成交互式身份验证的时间戳，适合敏感操作判断是否需要强制重新登录              |
| `nonce`          | Payload | 条件必选 | 若发起授权请求时携带了 `nonce`，OP 必须原样回填，用于防范重放攻击                     |
| `name` / `email` | Payload | 可选     | 根据请求的 `profile` / `email` 等 scope 附带的标准用户档案字段                        |

### 4.2 RP 如何校验 `ID Token`？

RP 拿到 `ID Token` 后，**绝不能只做 Base64 解码就直接信任里面的用户信息**。为了确保身份断言确实出自受信任的 OP 且没有被篡改或冒用，RP 必须完成两步校验：

1. **拉取公钥完成密码学验签**
   - RP 通过 OP 的 `/.well-known/openid-configuration` 发现文档获取 `jwks_uri`，下载并缓存 OP 的公钥集合（JWKS）。
   - 根据 `ID Token` Header 中的 `kid` 匹配对应公钥，使用指定的非对称算法（如 `RS256`、`ES256`）校验签名。如果验签失败，说明令牌可能被伪造或篡改，直接拒绝。
2. **逐项校验核心 Claims**
   - **`iss` 校验**：必须与 RP 预先配置的受信任 OP 地址严格一致。
   - **`aud` 校验**：必须包含当前 RP 自身的 `client_id`（若 `aud` 为多个值的数组，还需校验 `azp` 授权方字段），防止其他应用的 `ID Token` 被拿来跨站冒用。
   - **`exp` 校验**：当前时间必须早于 `exp`，拒绝已过期的令牌。
   - **`nonce` 校验**：若发起认证请求时携带了 `nonce`，必须与当前用户会话中保存的值完全一致。

> [!TIP]
> 在标准授权码模式下，`ID Token` 是由 RP 后端直接通过 HTTPS 后端通道从 OP 的 `/token` 端点获取的，TLS 已在传输层保证了来源真实性；但按照工程最佳实践，仍应统一通过标准 OIDC SDK 执行完整的公钥验签与 Claims 校验，尤其是在前端或混合模式下更是不可或缺。

### 4.3 `ID Token` 在业务系统中怎么运用？

验签通过之后，`ID Token` 在实际业务中主要围绕以下两个场景发挥作用：

#### 1. 完成本地登录与账号关联

拿到合法的 `ID Token` 并不意味着业务系统里自动有了登录态，RP 还需要完成“外部身份 → 本地会话”的落地闭环：

1. **提取唯一身份标识**：取出 **`(iss, sub)` 二元组**作为该用户的外部唯一主键（同一用户在不同 OP 下的 `sub` 可能撞车，因此必须与 `iss` 组合使用）。
2. **关联或创建本地账号**：在 RP 自己的用户数据库中按 `(iss, sub)` 查询。若已绑定过本地账号则直接命中；若为首次登录，则引导用户绑定已有账号，或利用 `name`、`email` 等信息自动创建本地用户（即 **JIT，Just-in-Time Provisioning**）。
3. **建立本地登录会话**：由 RP 为该用户签发并维护自己的本地登录状态（例如设置本地 Session Cookie 或下发业务自身会话凭证），至此整个登录流程正式完成。

#### 2. 支撑多系统单点登录（SSO）

回到开头提到的单点登录场景，OIDC 实现 SSO 的核心逻辑其实非常直观：

- 假设企业内部的应用 A 和应用 B 都是同一个 OP 下的依赖方（RP）。
- 用户首次访问应用 A 并完成密码登录时，OP 不仅会为应用 A 签发一份受众为 `aud=A` 的 `ID Token`，还会在 OP 自己的域名下种下全局登录会话（SSO Session）。
- 当用户随后打开应用 B 时，应用 B 将浏览器重定向到 OP 的 `/authorize` 端点；OP 检测到该浏览器已持有有效的全局会话，便**跳过密码输入步骤**，直接为应用 B 签发一份受众为 `aud=B` 的新 `ID Token`。
- 应用 B 验签通过后建立自己的本地会话，从而实现“一次认证，多应用通行”。

> [!WARNING]
> **`ID Token` 落地时的三个常见误区**
>
> - **不要把 `ID Token` 当作 `Access Token` 去调用后端资源 API**：`ID Token` 的受众（`aud`）是客户端 RP 自身，只用于证明“刚刚谁登录了”，不应透传给下游资源服务器；访问受保护的资源 API 必须使用 `access_token`。
> - **不要把 `ID Token` 的有效期等同于本地登录态时长**：`ID Token` 本质是一次性认证回执，有效期通常较短（几分钟到几十分钟）；登录完成后，用户本地会话的保持、续期与退出应由 RP 自行管理。
> - **不要把 `email` 或 `name` 当作用户唯一主键**：邮箱可能换绑甚至未经验证（使用时应检查 `email_verified`），关联本地账号必须以 **`(iss, sub)`** 为准。

### 4.4 `ID Token`、`Access Token` 与 `UserInfo` 对比

在实际接入 OIDC 时，很容易混淆 `ID Token`、`Access Token` 与 `/userinfo` 端点的职责。下表总结了三者的核心差异：

| 维度     | `ID Token`                           | `Access Token`                       | `UserInfo` 端点（`/userinfo`）             |
| -------- | ------------------------------------ | ------------------------------------ | ------------------------------------------ |
| 核心定位 | **身份认证（AuthN）**                | **资源授权（AuthZ）**                | **补充用户档案查询**                       |
| 面向受众 | **依赖方（RP / 客户端）**            | **资源服务器（Resource Server）**    | 由 RP 携带 `access_token` 向 OP 发起请求   |
| 格式要求 | 规范强制为 **JWT**（经签名）         | 规范不限（JWT 或不透明随机字符串均可） | 标准 **JSON** 响应                         |
| 主要用途 | 证明“当前登录的用户是谁”             | 证明“客户端被允许访问哪些受保护 API” | 按需拉取更丰富或实时的用户资料             |
| 使用方式 | RP 本地验签并解析 Claims，建立本地会话 | 客户端透传给资源服务器校验，不应依赖解析 | 当 `ID Token` 仅含最小字段时，用于补全资料 |

通常建议保持 `ID Token` 精简（只携带 `iss`、`sub`、`aud` 等核心身份字段，避免令牌体积过大或资料过期），当业务需要展示头像、部门、手机号等较重或容易变动的字段时，再由 RP 携带 `access_token` 调用 `/userinfo` 端点按需拉取。

## 5. 小结

把前面三篇文章串联起来看，现代 Web 身份体系的分工其实非常清晰：

- **JWT** 提供了自包含、可密码学验签的标准令牌格式；
- **OAuth 2.0** 搭建了前后端通道分离的安全授权框架（并通过 PKCE 与 Refresh Token 轮换补齐安全闭环）；
- **OIDC** 在 OAuth 2.0 之上，通过标准化的 **`ID Token`**、发现文档（JWKS）和 **`UserInfo`** 端点补齐了身份认证层，让单点登录（SSO）和第三方登录有了统一、可落地的工程规范。

## 参考文献

1. OpenID Foundation, [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
2. OpenID Foundation, [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
3. IETF, [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
4. IETF, [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
