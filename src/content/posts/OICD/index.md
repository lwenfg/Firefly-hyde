---
title: OIDC 学习记录：授权认证流程详解
published: 2026-10-18
pinned: false
image: "api"
slug: /oidc-intro
tags: ["HTTP", "OAuth2", "OIDC"]
category: 身份认证
draft: false
lang: ""
description: "从 OAuth 2.0 的授权边界出发，梳理 OIDC 的核心角色、授权码流程和 ID Token 的身份认证作用。"
descriptionSource: manual
---


在当今的互联网世界中，单点登录（SSO）和第三方登录已经无处不在。支撑这些便捷体验的核心技术幕后功臣之一，就是 **OIDC（OpenID Connect）**。OIDC 是一套构建在 OAuth 2.0 协议之上的现代身份认证（Authentication）标准协议。它的核心作用是让应用客户端能够安全、标准化地验证最终用户的身份，并获取用户的基本档案信息，从而彻底解耦“用户认证”与“业务应用”，让开发者无需自建复杂的账号密码体系即可轻松接入统一的登录能力。

* **单点登录（SSO，Single Sign-On）：** 指在多个相互信任的应用系统中，用户只需要登录一次，就可以访问所有互信的应用，无需在每个系统中重复输入账号密码，例如登录了公司统一门户后，可以直接无缝打开企业邮箱、OA系统等。

* **第三方登录（Social Login）：** 指用户无需在当前网站重新注册账号，而是直接借用已有的第三方平台账号（如Google、GitHub 等）进行身份验证并登录当前应用。

本文将详细拆解 OIDC 的前世今生、核心角色、工作流程以及关键安全凭证。

## 1. 为什么需要 OIDC

在微服务架构、移动应用和分布式系统盛行的今天，传统的身份验证方式具有很大的局限性。如基于 `Cookie-Session` 的身份认证方式，用户在浏览器输入账号密码，服务端校验通过后，在其数据库中创建一条 **Session**（会话）记录来保存用户状态，并生成一个唯一的 `Session ID`.服务端通过`Set-Cookie`将这个 `Session ID` 写入用户浏览器的 `Cookie` 中。后续用户的每次请求，浏览器都会自动在请求头中携带该 `Cookie`。服务端根据里面的 `Session ID` 查找对应的 `Session` 记录，从而认出“这是刚才登录过的那位用户”。但是这样会带来一些问题：

* **跨域与跨端困难：** Cookie 依赖浏览器的同源策略，且移动端天然不支持浏览器标准的 Cookie 机制，前后端分离和跨端项目很难直接复用。

* **扩展成本高：** 服务端需要存储和维护海量用户的 Session 状态。在微服务或集群部署下，必须引入 Redis 等集中式存储来共享 Session，增加了架构复杂度。

* **系统割裂：** 如果企业内部有十几个系统，用户需要重复登录十几次，体验极差。

为了解决授权问题，行业推出了 **OAuth 2.0**。然而，**OAuth 2.0 是一个授权（Authorization）协议，而不是认证（Authentication）协议**。我们需要先理清这两个极易混淆的核心概念：

* **认证（Authentication，简称 AuthN）：** 解决的是 **“你是谁（Who are you）”** 的问题。它的作用是通过密码、短信验证码、指纹或第三方凭证等方式，核实并确认用户的真实身份（好比进入公司大楼前刷员工工牌，证明你是公司的合法员工）。
* **授权（Authorization，简称 AuthZ）：** 解决的是 **“你能干什么（What are you allowed to do）”** 的问题。它的作用是在确认身份的前提下，决定该用户或第三方应用拥有哪些资源的访问与操作权限（好比你的工牌刷开了大门，但只能进入普通办公区，而无权进入核心机房）。

弄清楚了这两者的区别，我们就能明白 OAuth 2.0 的边界所在，它负责的只是授权，但没有实现认证。为了弥补 OAuth 2.0 在身份认证上的空白，**OIDC（OpenID Connect）** 应运而生。它在 OAuth 2.0 的基础之上，增加了用户的身份认证流程，添加了一个ID Token作为认证，这个ID Token其实就是JWT。

$$
\text{OIDC} = \text{OAuth 2.0 (授权框架)} + \text{ID Token (身份认证层)}
$$

有关于OAuth 2.0和JWT的介绍，可以看看我之前的两篇文章。

## 2. OIDC 中三个核心角色

在 OIDC 协议中，主要涉及以下三个核心角色：

1. **End-User（最终用户）：**

   * 正在请求认证并希望访问目标应用资源的用户

2. **Relying Party (RP，依赖方 / 客户端)：**

   * 需要对用户进行身份验证的应用或网站。它依赖 OIDC 身份提供商来确认用户的身份。

3. **OpenID Provider (OP，身份提供商)：**

   * 负责对最终用户进行认证，并向 RP 发放身份凭证。OP 持有用户的账号密码和核心身份数据。

## 3. OIDC 工作流程

OIDC 提供了多种工作流（Flow），其中最常用、最安全的是**授权码模式（Authorization Code Flow）**，特别适合拥有后端服务器的 Web 应用。它的核心设计思想是“前后端通道分离”：敏感的令牌交换完全在后端服务器之间私密完成，避免暴露在浏览器地址栏或前端代码中。

其标准交互流程如下：

### 阶段一：发起认证请求

1. 用户在客户端（RP）点击统一身份认证登录。
2. 客户端RP 构造一个指向身份提供商 OP 授权端点（`/authorize`）的重定向 URL，引导用户浏览器跳转过去。请求中包含几个比较关键的参数：
   * `response_type=code`：明确告诉 OP，本次走的是**授权码模式**。
   * `client_id`：RP 在 OP 提前注册的应用唯一标识，让 OP 知道“是谁在请求认证”。
   * `redirect_uri`：登录成功后 OP 应该把用户跳回哪个回调地址。
   * `scope=openid`：**OIDC 的标志性参数** ，必须包含 `openid`，告诉 OP 这是一次 OIDC 身份认证请求。
   * `state`：RP 生成的一串随机防伪字符串，用于防范 **CSRF（跨站请求伪造）** 攻击。

### 阶段二：用户认证与授权确认

3. 浏览器跳转到 OP 的统一登录页。此时，如果用户之前已经在同一个浏览器登录过 OP，OP 会直接识别出其全局登录态，**跳过输入密码步骤实现静默单点登录（SSO）**；如果还没有登录过，OP 会要求用户输入账号密码进行登录。
4. 身份核实后，如果是首次授权该应用，OP 会弹出授权确认页，询问用户是否同意将 `profile` 和 `email` 共享给该 RP。

### 阶段三：颁发一次性授权码

5. 用户确认后，OP 生成一个**有效期极短且只能使用一次**的随机字符串——**授权码（Authorization Code）**。
6. OP 通过浏览器 302 重定向，将用户跳回 RP 指定的 `redirect_uri`，并在 URL 查询参数中附上授权码`code` 和原封不动的 `state`
7. RP 收到回调请求后，首先比对 URL 中的 `state` 是否与之前发出的一致，不一致则直接拒绝请求以防御 CSRF 攻击。

### 阶段四：后端通道换取令牌

8. 拿到 `code` 后，RP 的**后端服务器**在后台直接向 OP 的令牌端点（`/token`）发起一个 `POST` 请求。请求中除了包含刚才拿到的 `code` 和 `redirect_uri` 外，还会带上 RP 自己的应用密钥 **`client_secret`**。
9. OP 校验 `client_id`、`client_secret` 以及 `code` 的合法性。全部验证通过后，OP 正式签发并返回响应，响应包含以下核心凭证：
   * **`ID Token`**：证明用户身份的 JWT 凭证。
   * **`Access Token`**：用于后续调用接口获取资源的访问令牌。
   * **`Refresh Token`**：用于在令牌过期后静默续期的刷新令牌。

```mermaid
sequenceDiagram
    autonumber
    actor User as 最终用户 (End-User)
    participant RP as 业务应用 (Relying Party)
    participant OP as 身份提供商 (OpenID Provider)

    User->>RP: 1. 访问受保护页面 / 点击“统一登录”
    RP-->>User: 2. 302 重定向至 OP 授权端点<br/>(携带 client_id, redirect_uri, scope=openid, state)
    User->>OP: 3. 浏览器跳转至 OP 登录页面
    OP->>User: 4. 展示登录框及信息授权确认页
    User->>OP: 5. 输入账号密码并确认授权
    OP-->>User: 6. 302 重定向回 RP 回调地址<br/>(携带一次性授权码 code 与 state)
    User->>RP: 7. 浏览器携带 code 访问 RP 回调接口
    
    Note over RP,OP: 以下步骤在后端通道 (Back-Channel) 秘密进行
    RP->>OP: 8. 后端携带 code + client_secret 请求 Token 端点
    OP-->>RP: 9. 校验通过，返回 ID Token + Access Token
    
    RP->>RP: 10. 本地校验 ID Token 签名与声明 (iss, aud, exp)
    opt 需要获取更详细的用户资料
        RP->>OP: 11. 携带 Access Token 请求 UserInfo 端点
        OP-->>RP: 12. 返回用户详细档案 JSON (昵称、头像、邮箱等)
    end
    RP-->>User: 13. 建立本地登录会话 (Session/Cookie)，完成登录！
```

## 4. OIDC 的核心安全凭证：ID Token

在 OIDC 中，最核心的产物就是 ID Token，其用于身份认证。它本质上是一个遵循 JWT（JSON Web Token） 规范的自包含安全令牌，由身份提供商（OP）在核实用户身份后签发，专门用于向依赖方（RP）证明“当前登录的用户究竟是谁”，以及该认证事件发生的时间与上下文。

## 5. 小结

OIDC 作为构建在 OAuth 2.0 之上的身份认证协议，完美解决了现代分布式、跨平台应用中的身份认证难题。

* 它让应用开发者无需再自己实现繁琐的账号密码存储和加密逻辑。

* 它通过标准的 `ID Token` 和统一的流程，实现了“一次认证，多处登录”的便捷单点登录（SSO）体验。

在实际企业级架构中，掌握 OIDC 是实现统一权限与身份治理的关键一步。希望通过这篇博客，能帮你清晰地建立起对 OIDC 的宏观认知与核心流程理解！
## 参考文献

1. OpenID Foundation, [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
2. IETF, [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
3. IETF, [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
