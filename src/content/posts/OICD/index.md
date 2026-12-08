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
description: "承接 OAuth 2.0 授权流程，梳理 OIDC 的核心角色、协议扩展，以及 ID Token 的结构、校验方法与实际用法。"
descriptionSource: manual
---

在上一篇 [OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 中，我们专门强调过一个边界：**OAuth 2.0 是一套授权（Authorization）协议，而不是身份认证（Authentication）协议**。它解决的是“第三方应用能不能代用户访问某些资源”，但协议本身并没有规定怎么向应用证明“当前登录的人到底是谁”。

而平时我们最常遇到的**单点登录（SSO）**和**第三方登录（Social Login）**，恰恰都需要一套标准的身份认证方案：

- **单点登录（SSO，Single Sign-On）**：在多个互信的应用系统里，用户只需要登录一次，就能直接访问其他系统（比如登录公司统一门户后，打开企业邮箱、OA 系统都不用再输密码）。
- **第三方登录（Social Login）**：不用在当前网站重新注册账号，直接拿 Google、GitHub 等已有平台的账号登录。

**OIDC（OpenID Connect）** 就是搭在 OAuth 2.0 之上的现代身份认证协议。它直接复用了 OAuth 2.0 的基础流程，并在上面补上了标准的身份凭证 **`ID Token`** 和用户信息接口，把“登录认证”这件事从各个业务系统里抽离出来，开发者也就不用每个应用都自己重造一遍账号密码体系了。

## 1. 为什么需要 OIDC

现在前后端分离、微服务和多端应用越来越普遍，传统的 `Cookie-Session` 认证在统一登录这件事上往往有些力不从心：

- **跨域与跨端麻烦**：Cookie 强依赖浏览器的同源策略，移动 App、桌面端或者多域名架构很难直接复用。
- **扩展成本高**：服务端要维护海量会话状态，集群或微服务部署下还得额外引入 Redis 等集中式存储来共享 Session。
- **多系统割裂**：企业内部要是有十几个独立系统，各自维护一套账号和登录态，用户就得反复登录，权限管起来也很头疼。

为了解决跨系统访问问题，行业先有了 **OAuth 2.0**。但在拿它做“登录”之前，还是要先分清这两个经常被混为一谈的概念：

- **认证（Authentication，简称 AuthN）**：解决 **“你是谁（Who are you）”** 的问题，通过密码、验证码、指纹或受信任的身份凭证核实用户身份（好比进公司大楼前刷工牌，证明你是合法员工）。
- **授权（Authorization，简称 AuthZ）**：解决 **“你能干什么（What are you allowed to do）”** 的问题，决定用户或第三方应用可以访问哪些资源（好比你的工牌能刷开普通办公区，但进不了核心机房）。

OAuth 2.0 管的是授权，不管认证。**OIDC** 正是在 OAuth 2.0 的基础上把“身份认证”这一层补齐了，它的核心就是一张采用 JWT 格式签名的 **`ID Token`**：

$$
\text{OIDC} = \text{OAuth 2.0（授权框架）} + \text{ID Token（身份认证层）}
$$

> [!NOTE]
> **前置文章**
>
> 关于底层的 OAuth 2.0 授权码流程（含 `client_id` / `client_secret`、前后端通道隔离、PKCE 和 `refresh_token`）以及 JWT 的编码和签名原理，可以看前面这两篇：[OAuth 2.0 学习记录：授权流程与 PKCE 详解](/posts/oauth2-intro/) 和 [JWT 学习记录：一种无状态认证机制](/posts/jwt-introduction/)。这篇文章就不重复讲授权码的基础步骤了，直接看 **OIDC 在 OAuth 2.0 上多加了哪些东西**，以及 **`ID Token` 到底怎么校验、怎么用**。

## 2. OIDC 的核心角色（与 OAuth 2.0 对照）

OIDC 里有三个核心角色，其实和 OAuth 2.0 里的角色是一一对应的，只是换了个更贴近“登录认证”的叫法：

| OIDC 角色                         | 对应 OAuth 2.0 角色                  | 职责说明                                                             |
| --------------------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| **最终用户（End-User）**          | 资源所有者（Resource Owner）         | 发起登录、需要被确认身份的用户                                       |
| **依赖方（Relying Party）**       | 客户端（Client）                     | 需要验证用户身份的业务应用，依赖身份提供商来确认当前用户是谁         |
| **身份提供商（OpenID Provider）** | 授权服务器（Authorization Server）等 | 负责核实用户身份，给依赖方签发 `ID Token`，并提供标准的用户信息接口  |

身份提供商除了干原本授权服务器的活（验证用户、发令牌），通常还会顺带提供一个标准的 `/userinfo` 接口（相当于资源服务器），方便依赖方按需拉取更详细的用户资料。

## 3. OIDC 在 OAuth 2.0 上多加了什么？

OIDC 最常用、最安全的依然是 OAuth 2.0 的**授权码模式（Authorization Code Flow）**——同样遵循“前端通道换 `code`、后端通道换令牌”的隔离原则。

整套骨架和 OAuth 2.0 一模一样，OIDC 只是在上面加了 **4 样关键的东西**：

1. **授权请求多带两个参数（`/authorize`）**
   - **`scope` 里必须带上 `openid`**：这是 OIDC 的“接头暗号”，用来告诉身份提供商：这次不是普通授权，我要做 OIDC 登录认证。平时还会顺便带上 `profile`（昵称、头像等资料）、`email`（邮箱）、`phone`（手机号）这些标准 scope。
   - **`nonce`（防重放随机串）**：由依赖方生成，并和当前用户会话绑在一起。身份提供商签发 `ID Token` 时会把它原封不动写进 Payload 里，用来防**重放攻击**。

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

2. **换令牌时多返回一个 `id_token`（`/token`）**
   - 依赖方拿 `code` 去 `/token` 接口换令牌时，身份提供商除了像 OAuth 2.0 那样返回 `access_token`（和可选的 `refresh_token`），还会**顺带多给一个 `id_token`**：

   ```json
   {
     "access_token": "ACCESS_TOKEN",
     "token_type": "Bearer",
     "expires_in": 3600,
     "refresh_token": "REFRESH_TOKEN",
     "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFiOTRjLi4uIn0.eyJpc3MiOiJodHRwczovL2lkZW50aXR5LXByb3ZpZGVyLmV4YW1wbGUuY29tIi..."
   }
   ```

3. **统一的发现文档与公钥地址（Discovery & JWKS）**
   - 身份提供商会在固定的 `/.well-known/openid-configuration` 路径下放一份配置清单，把 `/authorize`、`/token`、`/userinfo` 地址以及支持的签名算法都写明；里面还包含一个 **`jwks_uri`**，用来公开签发 `ID Token` 所对应的非对称公钥集合（JWKS）。这样依赖方接入时不用到处手填配置，验签公钥也能自动拉取和轮换。

4. **标准化的用户信息接口（`/userinfo`）**
   - 纯 OAuth 2.0 时代，每家平台获取用户昵称、头像的接口路径和字段名都不一样，接一家就得写一套适配代码；OIDC 直接规定了统一的 `/userinfo` 接口，依赖方拿着 `access_token` 去调，就能拿到格式统一的用户信息 JSON。

把 OAuth 2.0 那些基础步骤略过，下面这张简图只标出 OIDC 新增的几个关键环节：

```mermaid
sequenceDiagram
    autonumber
    actor User as 最终用户
    participant Client as 依赖方（客户端）
    participant Provider as 身份提供商

    User->>Client: 点击统一登录
    Client-->>User: 重定向至身份提供商 /authorize<br/>携带 scope=openid profile email 与 nonce
    User->>Provider: 完成登录认证并同意授权（已有全局会话则免密跳过）
    Provider-->>Client: 通过浏览器回调返回一次性授权码 code 与 state

    Note over Client,Provider: 以下换取令牌与验签在后端通道完成
    Client->>Provider: 携带 code（及 client_secret / PKCE）请求 /token
    Provider-->>Client: 返回 id_token + access_token（及可选 refresh_token）
    Client->>Provider: 按需拉取 /.well-known/openid-configuration 与 JWKS 公钥
    Client->>Client: 本地验签 id_token 并核对 iss、aud、exp、nonce

    opt 需要更详细或实时的用户资料
        Client->>Provider: 携带 access_token 请求 /userinfo 接口
        Provider-->>Client: 返回标准用户信息 JSON
    end

    Client-->>User: 根据 (iss, sub) 关联本地账号并建立本地登录会话
```

## 4. OIDC 的核心凭证：ID Token 详解

OIDC 新增的这些东西里，最核心的就是 **`ID Token`**。它本质上是一个带数字签名的 JWT。你可以把它理解成身份提供商盖了公章的一张**“身份回执”**，专门拿给依赖方看，用来证明：**刚登录的这个人是谁、是谁帮他做的验证，以及是什么时候验证的**。

### 4.1 `ID Token` 里都装了些什么？

把 `ID Token` 解码之后，能看到标准的 Header 和 Payload：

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

几个核心声明（Claims）的含义和作用如下：

| 字段             | 位置    | 是否必选 | 含义与作用                                                                               |
| ---------------- | ------- | -------- | ---------------------------------------------------------------------------------------- |
| `kid`            | Header  | 推荐     | 密钥标识（Key ID），用来指明该拿身份提供商 JWKS 公钥列表里的哪一把公钥去验签             |
| `iss`            | Payload | 必选     | 签发者（Issuer），身份提供商的唯一 HTTPS URL 标识                                        |
| `sub`            | Payload | 必选     | 主题（Subject），用户在该身份提供商下的**全局唯一且不会改变**的 ID                       |
| `aud`            | Payload | 必选     | 受众（Audience），写明这张 `ID Token` 是发给哪个应用的，必须包含当前依赖方的 `client_id` |
| `exp`            | Payload | 必选     | 过期时间（Unix 时间戳，单位秒），过了这个时间依赖方就必须拒收                            |
| `iat`            | Payload | 必选     | 签发时间（Unix 时间戳，单位秒）                                                          |
| `auth_time`      | Payload | 可选     | 用户真正输入密码等完成验证的时间，遇到支付、改密这类敏感操作时可以用来判断是否要重新登录 |
| `nonce`          | Payload | 条件必选 | 发起授权请求时如果传了 `nonce`，身份提供商必须原样填回来，防止重放攻击                   |
| `name` / `email` | Payload | 可选     | 根据请求的 `profile` / `email` 等 scope 顺带附上的用户基础资料                           |

### 4.2 依赖方拿到 `ID Token` 后怎么校验？

拿到 `ID Token` 之后，**千万不要 Base64 解码完就直接拿里面的数据当真**。为了确认这张“身份回执”确实是受信任的身份提供商签发的、中途没被人篡改也没被拿错地方，依赖方必须老老实实走完两步检查：

1. **拉公钥验签**
   - 先从身份提供商的 `/.well-known/openid-configuration` 里拿到 `jwks_uri`，把公钥列表（JWKS）下载并缓存下来。
   - 根据 `ID Token` Header 里的 `kid` 找到对应的公钥，用约定的非对称算法（常见如 `RS256`、`ES256`）验证签名。验签通不过，直接当伪造处理。
2. **核对关键字段（Claims）**
   - **核对 `iss`**：必须和预先配置好的、受信任的身份提供商地址一字不差。
   - **核对 `aud`**：必须包含当前依赖方自己的 `client_id`（如果 `aud` 是多个应用的数组，还要再核对 `azp` 字段），防止有人拿着别的应用的 `ID Token` 跑来浑水摸鱼。
   - **核对 `exp`**：当前时间必须早于 `exp`，过期的令牌一律拒绝。
   - **核对 `nonce`**：如果发起请求时带了 `nonce`，这里的 `nonce` 必须和会话里存的那个值完全一致。


### 4.3 `ID Token` 在业务里具体怎么用？

校验通过之后，`ID Token` 在实际项目里主要有两大用处：

#### 1. 关联本地账号，建立自己的登录态

很多人刚开始接 OIDC 时会误以为“拿到 `ID Token` 就等于登录完了”，其实它只是证明了“外部平台认出了这个人”。依赖方拿到结果后，还得把它接回自己的账号体系：

1. **拿出唯一身份标识**：用 **`(iss, sub)` 二元组**作为这个用户在外部平台的唯一 ID（不同身份提供商之间的 `sub` 有可能重复，所以要和 `iss` 拼在一起用）。
2. **查库或自动建号**：拿 `(iss, sub)` 去查自己系统的用户表。如果之前已经绑定过，直接找到对应本地账号；如果是第一次登录，就引导用户绑定已有账号，或者直接用 `name`、`email` 等信息自动建一条本地用户记录（也就是常说的 JIT，按需自动创建账号）。
3. **建立本地登录会话**：由依赖方自己给用户发本地登录态（比如种一个本地 Session Cookie，或者签发业务自己的登录凭证），到这里，一次完整的登录才算真正收尾。

#### 2. 实现多系统单点登录（SSO）

再回头看开头提到的单点登录，有了 `ID Token` 之后，它的实现思路其实很简单：

- 假设公司里的应用 A 和应用 B 接入了同一个身份提供商，都是它的依赖方。
- 用户第一次打开应用 A 并输完密码登录时，身份提供商一方面会给应用 A 签发一张 `aud=A` 的 `ID Token`，另一方面会在自己域名下记住用户的登录状态（比如写一个全局登录会话）。
- 过一会儿用户再点开应用 B，应用 B 把浏览器重定向到身份提供商的 `/authorize`；身份提供商一看“你刚才已经登过了”，就**直接跳过输密码界面**，当场给应用 B 签发一张新的、受众为 `aud=B` 的 `ID Token`。
- 应用 B 验完这张 `ID Token`，建好自己的本地会话，用户全程无感进入，也就实现了“一次登录，到处通行”。

> [!WARNING]
> **使用 `ID Token` 时的三个常见坑**
>
> - **别把 `ID Token` 当 `Access Token` 去调业务 API**：`ID Token` 是签给依赖方自己看的（`aud` 是客户端），只说明“刚登录的人是谁”，不应该拿去传给下游资源服务器；调受保护的接口，老老实实用 `access_token`。
> - **别拿 `ID Token` 的过期时间当本地登录态时长**：`ID Token` 只是登录那一刻的“身份回执”，有效期往往比较短（几分钟到几十分钟）；登录完成后，用户多久退出、怎么续期，应该由依赖方自己的本地会话机制来管。
> - **别拿 `email` 或 `name` 当用户主键**：邮箱可能改绑，甚至都没验证过（用之前要看 `email_verified`），关联本地账号认准 **`(iss, sub)`** 就对了。

### 4.4 `ID Token`、`Access Token` 和 `UserInfo` 怎么区分？

真正动手接入 OIDC 时，这三个东西最容易让人迷糊，放一张表对比一下就很清楚了：

| 维度     | `ID Token`                               | `Access Token`                         | `UserInfo` 接口（`/userinfo`）             |
| -------- | ---------------------------------------- | -------------------------------------- | ------------------------------------------ |
| 解决什么 | **身份认证（AuthN）**                    | **资源授权（AuthZ）**                  | **补充查询用户资料**                       |
| 给谁看的 | **依赖方（客户端）**                     | **资源服务器（Resource Server）**      | 依赖方拿着 `access_token` 去问身份提供商   |
| 格式要求 | 规范强制是 **JWT**（带签名）             | 格式不限（JWT 或普通随机字符串都行）   | 标准 **JSON** 响应                         |
| 主要用途 | 证明“刚登录的这个用户是谁”               | 证明“应用被允许访问哪些受保护 API”     | 按需拉取更全或最新的用户档案               |
| 怎么使用 | 依赖方本地验签、解析字段后建立本地会话   | 客户端原样传给资源服务器校验，别去硬解 | `ID Token` 字段不够用时，用它补全资料      |

平时尽量让 `ID Token` 保持轻量（只放 `iss`、`sub`、`aud` 这类核心字段，省得令牌太长或者资料过时）；如果业务上要展示头像、部门、手机号这类较重或者经常变的信息，再由依赖方拿着 `access_token` 去调 `/userinfo` 接口拉最新的就行。

## 5. 小结

把前面这三篇文章串起来看，现代 Web 身份认证与授权的分工其实非常清楚：

- **JWT** 定义了自包含、可验签的令牌格式；
- **OAuth 2.0** 搭起了前后端通道分离的授权框架（配合 PKCE 和 Refresh Token 保障整个授权过程的安全）；
- **OIDC** 在 OAuth 2.0 上补齐了身份认证这一层，靠标准的 **`ID Token`**、发现文档（JWKS）和 **`UserInfo`** 接口，让单点登录（SSO）和第三方登录都有了统一、好用的标准方案。

## 参考文献

1. OpenID Foundation, [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
2. OpenID Foundation, [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
3. IETF, [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
4. IETF, [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
