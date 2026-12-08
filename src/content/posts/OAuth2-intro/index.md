---
title: OAuth 2.0 学习记录：授权流程与 PKCE 详解
published: 2026-10-18
updated: 2026-12-08
pinned: false
image: "api"
slug: /oauth2-intro
tags: ["HTTP", "OAuth2", "PKCE"]
category: 身份认证
draft: false
lang: ""
description: "介绍 OAuth 2.0 的核心角色、标准授权码流程、Refresh Token 续期机制，以及 PKCE 如何保护授权码换取令牌的过程。"
descriptionSource: manual
---

**OAuth 2.0（Open Authorization 2.0）** 是一套**授权协议**，用来让第三方应用在**不获取用户密码**的前提下，代表用户有限地访问某个服务上的资源。它解决的核心问题是：如果想让一个应用读取用户在另一个平台上的数据，用户不应该直接交出账号密码，而是通过规范的授权流程，为应用签发一个**有时效、有范围、可撤销**的访问令牌（Access Token）。

举个例子，某款游戏在接入 QQ 账号时，需要获取用户的 QQ 头像、昵称和好友关系。不安全的做法是让用户把 QQ 账号和密码直接交给游戏服务端，由游戏代为登录获取数据；而 OAuth 2.0 的初衷，就是在**不传输用户账号密码**的前提下，让游戏安全地获得访问指定资源的有限权限。

> [!NOTE]
> **注意区分“授权（Authorization）”与“认证（Authentication）”**
>
> OAuth 2.0 本质上解决的是**授权**问题（“允许这个应用访问哪些资源”），而不是**身份认证**问题（“当前登录的用户究竟是谁”）。实际业务中常见的“使用第三方账号登录”，通常是在 OAuth 2.0 之上进一步采用 **OIDC（OpenID Connect）** 协议，通过额外签发 `id_token` 来完成标准化的身份认证。

## 1. OAuth 2.0 中的四个核心角色

OAuth 2.0 的四个核心角色分别承担“拥有资源、发起请求、发放令牌、校验令牌”的职责：

| 角色       | 英文名称             | 作用                     |
| ---------- | -------------------- | ------------------------ |
| 资源所有者 | Resource Owner       | 拥有受保护资源的人       |
| 客户端     | Client               | 请求访问资源的第三方应用 |
| 授权服务器 | Authorization Server | 验证用户并发放令牌       |
| 资源服务器 | Resource Server      | 存放受保护资源           |

- **资源所有者**通常是用户，也就是受保护资源的真正拥有者，负责决定是否允许某个第三方应用访问自己的数据。
- **客户端**是“代表”资源所有者发起请求的第三方应用（例如上述游戏 App）。它本身不拥有用户数据，只是“代为访问”。在接入 OAuth 2.0 之前，客户端需要先在授权服务器完成应用注册，获取身份凭证：
  - **`client_id`（客户端 ID）**：授权服务器分配的公开唯一标识，类似应用的“账号”，用来告诉授权服务器“是谁在发起请求”。
  - **`client_secret`（客户端密钥）**：授权服务器在注册时为应用签发的私密字符串，类似应用的“密码”。它用于在后端请求 `/token`（换取或刷新令牌）时**向授权服务器证明客户端自身的真实身份**，防止其他应用仅凭公开的 `client_id` 冒充自己，因此必须严格保密，绝不能硬编码在前端代码或客户端安装包中。

  正因为 `client_secret` 需要严格保密，RFC 6749 按“能否安全保存密钥”将客户端分为两类：
  - **机密客户端（Confidential Client）**：通常指具备独立后端的服务端 Web 应用，能够安全存储注册时分配的 `client_secret`。
  - **公共客户端（Public Client）**：如移动 App、桌面客户端、纯前端单页应用（SPA），代码与本地存储运行在用户设备上，容易被反编译或读取，无法可靠保密 `client_secret`，因此不分配或不依赖 `client_secret`（需配合 PKCE 保障安全）。
- **授权服务器**是整个 OAuth 2.0 流程的信任中心（例如 QQ 授权服务器），负责验证资源所有者的身份、确认用户是否同意授权，并向客户端发放访问令牌和可选的刷新令牌。
- **资源服务器**存放受保护资源（例如存储 QQ 个人信息的业务接口服务器）。它不直接校验用户账号密码，而是验证客户端携带的访问令牌是否有效、未过期且具备对应权限；校验通过后再返回资源。

它们之间的协作关系可以概括为：**资源所有者**将访问权限委托给**客户端**；**授权服务器**审核这次委托并签发令牌；**客户端**携带令牌请求**资源服务器**；**资源服务器**校验令牌并决定是否返回数据。授权服务器与资源服务器在物理部署上可能属于同一套系统，但在协议设计上需视为两个独立角色。

## 2. OAuth 2.0 标准授权码流程

常见的授权模式有**授权码模式（Authorization Code Grant）**、隐式授权模式、密码模式和客户端凭证模式四种。由于后面三种在适用场景和安全性上各有局限（其中隐式模式和密码模式在现代安全规范中已被废弃，客户端凭证模式仅用于无用户参与的服务间调用），本文着重介绍最通用、安全性最高的**授权码模式**。完整流程如下：

### 第一步：客户端发起授权请求

用户在客户端应用里点击“授权登录”后，客户端会把用户的浏览器**重定向**到**授权服务器**的授权端点（例如 `/authorize`）。

这是一个 **GET 请求**，参数通过 URL 查询字符串传递：

```http
GET /authorize?
  response_type=code
  &client_id=s6BhdRkqt3
  &redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
  &scope=read%20profile
  &state=xyz
HTTP/1.1
Host: authorization-server.example.com
```

几个关键参数的含义如下：

- **`response_type=code`**：告知授权服务器本次请求采用授权码模式，期望返回授权码。
- **`client_id`**：客户端注册时获得的唯一标识，用来表明“是谁在请求授权”。
- **`redirect_uri`**：用户授权完成后，授权服务器将浏览器重定向回的地址。该地址需预先在授权服务器注册白名单，并采用**精确字符串匹配**进行校验。
- **`scope`**：客户端希望申请的权限范围，例如只读、获取头像、获取邮箱等。
- **`state`**：客户端生成的随机值，通常与当前用户会话绑定；授权服务器回调时会原样带回，用于防止 CSRF 攻击。

### 第二步：用户登录并授权

授权服务器收到请求后，会先校验 `client_id`、`redirect_uri`、`scope` 是否合法。

如果用户尚未登录，授权服务器会引导用户完成登录；确认身份后，向用户展示授权确认页面，明确提示“某某应用希望访问你的哪些资源”。用户点击同意后，授权服务器会生成一个短期有效的**授权码 `code`**。

### 第三步：授权服务器回调客户端

授权服务器通过 **302 重定向**将用户浏览器带回客户端的 `redirect_uri`，并在 URL 查询参数中附带 `code` 和 `state`：

```http
HTTP/1.1 302 Found
Location: https://client.example.com/callback?code=SplxlOBeZQQYbYS6WxSbIA&state=xyz
```

- **`code`** 仅通过回调 URL 传递一次，有效期极短（通常几十秒到几分钟），且严格限制为一次性使用。
- **`state`** 必须与第一步中客户端发出的值完全一致，客户端收到回调后必须先完成比对校验。

### 第四步：客户端换取访问令牌

客户端拿到 `code` 后，向**授权服务器**的令牌端点 `/token` 发起 **POST 请求**，用授权码换取访问令牌。

该请求使用 `application/x-www-form-urlencoded` 格式传递参数（以下为机密客户端示例）：

```http
POST /token HTTP/1.1
Host: authorization-server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
&client_id=s6BhdRkqt3
&client_secret=CLIENT_SECRET
```

- **`grant_type=authorization_code`**：固定值，声明本次使用授权码模式换取令牌。
- **`code`**：上一步从回调 URL 中获取的授权码。
- **`redirect_uri`**：必须与第一步授权请求中的 `redirect_uri` 完全一致，防止授权码被劫持后跨回调滥用。
- **`client_id`**：再次标识客户端身份。
- **`client_secret`**：客户端密钥，仅机密客户端使用，且只能由**客户端后端**直接发往授权服务器，不会暴露在浏览器或前端代码中。除放在表单请求体外，RFC 6749 更推荐使用 HTTP Basic Auth 将 `client_id` 和 `client_secret` 放入 `Authorization` 请求头中传递。对于公共客户端，则不携带 `client_secret`，而是配合后文的 PKCE 完成校验。

### 第五步：授权服务器返回令牌

授权服务器校验授权码、`client_id`、`redirect_uri` 以及客户端身份凭证（`client_secret` 或 PKCE 参数）无误后，返回 JSON 响应：

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "REFRESH_TOKEN",
  "scope": "read profile"
}
```

其中各字段含义如下：

- **`access_token`**：访问令牌，用于向资源服务器请求受保护数据。
- **`token_type`**：令牌类型，通常为 `Bearer`，表示持有该令牌即可作为访问凭证。
- **`expires_in`**：访问令牌的有效期，单位为**秒**（例如 `3600` 表示 1 小时）。
- **`refresh_token`**：可选，用于在 `access_token` 过期后无感换取新的访问令牌。
- **`scope`**：授权服务器最终授予的**权限范围**，可能小于或等于请求时声明的 `scope`。

### 第六步：客户端访问资源服务器

客户端拿到 `access_token` 后，即可向资源服务器发起业务请求，通常将令牌放在 HTTP 请求头的 `Authorization` 字段中：

```http
GET /api/user/profile HTTP/1.1
Host: resource-server.example.com
Authorization: Bearer ACCESS_TOKEN
```

资源服务器校验令牌有效、未过期且权限范围匹配后，返回对应的受保护资源。

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户/资源所有者
    participant Browser as 浏览器
    participant Client as 客户端/第三方应用
    participant Auth as 授权服务器
    participant Res as 资源服务器

    User->>Client: 访问客户端应用
    Client->>Auth: 重定向到授权端点<br/>携带 client_id、redirect_uri、scope、state
    Auth->>User: 展示登录与授权页面
    User->>Auth: 登录并确认授权
    Auth->>Browser: 重定向回 redirect_uri，附带授权码 code
    Browser->>Client: 回调携带 code 和 state
    Client->>Auth: 后端用 code 换取 access_token<br/>携带 code、client_id、client_secret、redirect_uri
    Auth->>Client: 返回 access_token，可选返回 refresh_token
    Client->>Res: 携带 access_token 请求受保护资源
    Res->>Client: 验证令牌后返回资源
    Client->>User: 展示资源或完成登录
```

### 为什么不直接返回 `access_token`，而要先换取 `code`？

在这里可能会产生一个疑问：既然用户已经同意授权了，为什么授权服务器不直接在重定向 URL 里返回 `access_token`，反而要多绕一步 `code`？

这源于授权码模式对**前端通道（Front-Channel）**与**后端通道（Back-Channel）**的刻意隔离：

- **前端通道不可信**：浏览器重定向经过的地址栏参数，很容易残留在浏览器历史记录、代理服务器访问日志、HTTP `Referer` 请求头中，或者被恶意浏览器插件和脚本窥探。如果直接把 `access_token` 放在重定向 URL 里，一旦泄露，攻击者无需额外凭证就能直接访问用户资源。
- **后端通道更安全**：`code` 只是一个**一次性、极短有效期**的“临时取件码”，本身不能访问任何资源；真正高价值的 `access_token` 和 `refresh_token`，是在客户端通过 HTTPS POST 直接请求 `/token` 端点时返回的，全程不经过浏览器地址栏。
- **叠加客户端身份核验**：在 `/token` 换取阶段，授权服务器还可以进一步核验 `client_secret`（机密客户端）或 PKCE 凭证（公共客户端），确保即便 `code` 在前端通道不幸泄露，攻击者也无法轻易把它换成真正可用的访问令牌。

## 3. 授权码的防御——PKCE

尽管授权码模式通过将 `access_token` 转移到后端通道大幅提升了安全性，但授权码 `code` 本身仍然需要经过浏览器重定向返回给客户端。对于具备独立后端的机密客户端，授权服务器还可以通过核验 `client_secret` 确认请求方身份；但对于移动 App、桌面客户端、单页应用（SPA）等**公共客户端**而言，它们无法安全保存 `client_secret`。

这就留下了一个隐患：一旦攻击者（例如同一设备上注册了相同自定义 URL Scheme 的恶意 App，或回调链路中的窃听者）截获了回调 URL 中的 `code`，就可以直接拿着 `code` 和公开的 `client_id` 去请求 `/token` 端点。由于缺乏可靠的客户端密钥校验，授权服务器难以区分发起兑换的是合法客户端还是攻击者，从而可能导致访问令牌被冒领。

**PKCE（Proof Key for Code Exchange，RFC 7636）** 正是为了解决这种“授权码拦截”风险而设计的安全扩展。它的核心思想是**“先承诺、后揭示”**：客户端在发起授权前先在本地生成秘密凭证并只提交其哈希值，兑换令牌时再出示原始凭证，从而在不依赖 `client_secret` 的前提下，向授权服务器证明“来换取令牌的客户端”就是“最初发起授权的那个客户端”。

### PKCE 的三个核心参数

| 参数                    | 含义       | 说明                                                                                                 |
| ----------------------- | ---------- | ---------------------------------------------------------------------------------------------------- |
| `code_verifier`         | 代码验证器 | 客户端**本地**生成的密码学随机字符串，长度 43–128 字符                                               |
| `code_challenge`        | 代码质询   | 由 `code_verifier` 经单向变换得到，随授权请求发送                                                    |
| `code_challenge_method` | 变换算法   | 推荐使用 `S256`（即 `BASE64URL-ENCODE(SHA256(ASCII(code_verifier)))`，去除尾部 `=`）；`plain` 已弃用 |

`code_verifier` 必须使用密码学安全随机数生成器（CSPRNG）生成，以防被攻击者预测或暴力枚举。

### 完整工作流程

#### 步骤 1：客户端生成本地凭证

客户端随机生成 `code_verifier`，并使用 `S256` 算法计算对应的 `code_challenge`。`code_verifier` 仅保存在客户端本地内存或安全存储中，不随授权请求发送。

#### 步骤 2：发起授权请求

客户端将用户重定向到授权服务器的 `/authorize` 端点，除常规参数外，额外附带 `code_challenge` 和 `code_challenge_method`（以下请求行参数为便于阅读进行了折行展示）：

```http
GET /authorize?
  response_type=code
  &client_id=s6BhdRkqt3
  &redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
  &scope=read%20profile
  &state=xyz
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
HTTP/1.1
Host: authorization-server.example.com
```

授权服务器校验通过后，会将 `code_challenge` 和 `code_challenge_method` 与即将签发的授权码绑定存储。

#### 步骤 3：用户授权并返回授权码

用户完成登录并确认授权后，授权服务器通过 `redirect_uri` 将授权码 `code` 返回给客户端。

#### 步骤 4：携带 `code_verifier` 换取令牌

客户端拿到 `code` 后，直接向授权服务器的 `/token` 端点发起 HTTPS POST 请求，在请求体中一并提交 `code` 和最初保存的原始 `code_verifier`：

```http
POST /token HTTP/1.1
Host: authorization-server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
&client_id=s6BhdRkqt3
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

这一步是由客户端（无论是公共客户端本身，还是机密客户端的后端）直接通过 HTTPS POST 请求体发往 `/token` 端点的。整个过程中，`code_verifier` 始终保存在发起授权的客户端本地，不会经过浏览器 URL 重定向或系统的自定义 URL Scheme（如 `myapp://callback`），因此拦截了 `code` 的攻击者无法获取它。

#### 步骤 5：授权服务器验证并颁发令牌

授权服务器收到请求后，按先前记录的 `code_challenge_method` 对 `code_verifier` 做相同变换，并将结果与之前存储的 `code_challenge` 进行比对。只有两者完全一致，才签发 `access_token`；如果不匹配，则拒绝请求并立即使该授权码失效。

> [!TIP]
> **PKCE 的安全原理小结**
>
> 授权服务器要求同时通过 `code` 和 `code_verifier` 的校验才会颁发令牌。一方面，`code_verifier` 由客户端本地随机生成且不经过重定向链路，攻击者截获不到；另一方面，前端授权请求中暴露的 `code_challenge` 是 `code_verifier` 经 SHA-256 计算的单向哈希值，无法反推原值。因此，即便攻击者截获了 `code`，也无法通过授权服务器的验证。

PKCE 最初虽然是为公共客户端设计的，但因其显著的安全收益，**OAuth 2.1（IETF 草案）及 RFC 9700 已将其作为所有授权码流程的强制或默认要求**，机密客户端同样应当启用。目前主流身份提供商（如 Google、GitHub、Auth0 等）均已全面支持或强制使用 PKCE。

## 4. Refresh Token 的续期流程与安全机制

在授权码流程第五步中，授权服务器除了返回 `access_token`，通常还会签发一个可选的 `refresh_token`。

### 为什么需要 `refresh_token`？

为了控制令牌泄露造成的风险，`access_token` 的有效期通常设置得较短（例如几分钟到 1 小时）。但如果每次过期都让用户重新跳转登录并点击授权，体验会非常糟糕。

`refresh_token` 的作用就是解耦“短期访问”与“长期保持登录态”：它本身不能直接用来访问资源服务器，但有效期较长；当 `access_token` 过期后，客户端可以用 `refresh_token` 向授权服务器的 `/token` 端点静默换取新的 `access_token`：

```http
POST /token HTTP/1.1
Host: authorization-server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=REFRESH_TOKEN
&client_id=s6BhdRkqt3
&client_secret=CLIENT_SECRET
```

*(注：若是公共客户端，则不携带 `client_secret`。)*

授权服务器校验通过后，会返回新的 `access_token`（以及可选的新 `refresh_token`）。

### Refresh Token 的核心安全机制

由于 `refresh_token` 有效期长、可不断换取新的访问令牌，一旦泄露危害比单个 `access_token` 更大。按照 RFC 9700 等现代安全最佳实践，通常需要配合以下防御措施：

- **刷新令牌轮换（Refresh Token Rotation）**：每次使用 `refresh_token` 换取新的 `access_token` 时，授权服务器都会同时签发一个**新的 `refresh_token`**，并立即作废旧的 `refresh_token`。
- **重用检测（Reuse Detection）**：在启用令牌轮换后，如果授权服务器发现一个**已经作废的旧 `refresh_token`** 再次被提交，就意味着该令牌很可能已经泄露（攻击者与合法客户端其中一方在使用旧令牌）。此时授权服务器应立刻撤销该令牌家族（Token Family）下的全部 `refresh_token`，强制用户重新认证。
- **严格存储与主动吊销**：机密客户端应将 `refresh_token` 保存在服务端安全存储中，避免下发给浏览器前端；当用户主动退出登录、修改密码或取消应用授权时，授权服务器应及时吊销对应的 `refresh_token`。

## 参考文献

1. IETF, [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
2. IETF, [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636)
3. IETF, [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
4. IETF Draft, [The OAuth 2.1 Authorization Framework](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
5. OpenID Foundation, [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
