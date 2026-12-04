---
title: "用 NestJS 实现 JWT 登录：签发、验签与过期刷新"
description: "以博客后台为例，说明 NestJS 如何签发和验证 JWT，前后端如何刷新及轮换 token，以及 Google 登录如何接入。"
category: "technology"
date: "2026-11-13"
---

# 用 NestJS 实现 JWT 登录：签发、验签与过期刷新

假设你给博客后台加了登录。用户输入账号密码后，就可以打开管理页、修改文章。下一次点「保存」时，他没有再输入密码，后端怎么知道这是谁发来的请求？

一种做法是，**登录成功后发给用户一个 JWT。之后每次调用受保护的接口，前端都带上这个 JWT，后端验证后从里面取出用户 ID。**

## 1. 登录成功后，签发 access token

前端把账号密码发给 `POST /auth/login`。`AuthController` 接收参数，`AuthService` 查找用户，并用 Argon2 或 bcrypt 验证输入的密码是否匹配数据库中的密码哈希。验证成功后，用 NestJS 的 `JwtService` 签发 token。

```ts
// AuthService 中，密码校验成功后
const accessToken = await this.jwtService.signAsync(
  { sub: user.id },
  { expiresIn: '15m' },
)

return { accessToken }
```

`sub` 在这里存的是博客的用户 ID。普通签名 JWT 的内容可以被读取，所以 payload 只放接口需要的信息。后端通过验证签名，确认 token 来自可信的签发方，内容也没有被改过。[NestJS 身份认证](https://docs.nestjs.com/v11/security/authentication)

## 2. 访问接口时，由 Guard 验证 token

用户点击「保存文章」，前端把 access token 带在请求头里。

```http
PATCH /articles/42
Authorization: Bearer <accessToken>
```

在接口上加 `@UseGuards(JwtAuthGuard)`，请求会先进入 Guard。下面是 Guard 的核心逻辑，假设已经通过构造函数注入 `JwtService`。

```ts
async canActivate(context: ExecutionContext): Promise<boolean> {
  const request = context.switchToHttp().getRequest()
  const token = request.headers.authorization?.match(/^Bearer (\S+)$/i)?.[1]

  if (!token) {
    throw new UnauthorizedException()
  }

  try {
    request.user = await this.jwtService.verifyAsync(token)
    return true
  } catch {
    throw new UnauthorizedException()
  }
}
```

验证通过后，Controller 可以从 `req.user.sub` 读到当前用户 ID。**JWT Guard 确认你是谁，权限检查再决定你能不能修改这篇文章。** 比如用户登录有效，但没有编辑权限，身份校验通过后仍会在权限检查处收到 `403`。[NestJS JWT Guard 示例](https://docs.nestjs.com/v11/security/authentication#implementing-the-authentication-guard)

## 3. 为什么还要一个 refresh token？

假设你希望用户 **7 天内不用重新输密码**。可以直接发一个有效期 7 天的 JWT。但如果业务接口只检查签名和有效期，这个 JWT 一旦泄露，拿到它的人就可以在剩余有效期内调用接口。

也可以把两件事交给不同的凭证：

| 凭证 | 用来做什么 | 示例有效期 |
| --- | --- | --- |
| **Access token** | 日常访问业务接口 | 15 分钟 |
| **Refresh token** | 去刷新接口换一个新的 access token | 最长 7 天 |

这样，如果只泄露了 access token，可被使用的时间就只有它剩余的有效期。refresh token 则只交给刷新接口，后端可以在签发新 token 前检查会话是否已注销。这里的 15 分钟和 7 天是示例，具体由应用决定。[OAuth 2.0 刷新令牌安全实践](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14)

## 4. Access token 过期后，前后端怎么配合？

1. **登录时**，后端返回 access token，并发放 refresh token。浏览器应用可以用 `HttpOnly` Cookie 保存 refresh token。
2. **访问接口时**，如果 JWT Guard 发现 access token 已过期，就返回 `401`。
3. **前端调用 `POST /auth/refresh`**。后端校验 refresh token 和会话状态，通过后签发新的 access token。
4. **前端用新 token 重试原请求一次**。如果 refresh token 也过期了，用户就需要重新登录。

`/auth/refresh` 要有自己的校验逻辑，使用的是 refresh token。如果它也要求通过普通的 access token Guard，那么 access token 一过期，刷新请求就会先被拦住。

### 刷新和轮换有什么区别？

**刷新**是换一个新的 access token。**轮换**是刷新成功时，把 refresh token 也一起换掉。

比如你拿 `R1` 去刷新，后端签发新的 access token，同时给你 `R2`，并让 `R1` 失效。下一次刷新要用 `R2`。如果服务端保存了轮换关系，之后又收到已用过的 `R1`，就能发现重复使用，并撤销这条会话的刷新资格。[OAuth 2.0 刷新令牌轮换](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2)

轮换时要考虑并发。比如三个接口同时因为 token 过期收到 `401`，前端应该让它们共用一次刷新请求。否则第一个请求用 `R1` 换出 `R2` 后，后面两个请求提交的仍是旧的 `R1`。服务端也要把旧 token 的校验和替换放在同一个原子操作里，避免两个刷新请求同时成功。

## 5. 换成 Google 登录，会有什么变化？

以「使用 Google 登录」为例，Google 通过 **OpenID Connect（OIDC）** 提供身份凭证。NestJS 可以验证 Google 签发的 **ID token**，用里面的 `sub` 找到对应的本地账号，然后建立自己的登录状态，比如发一个会话 Cookie，或者签发应用自己的 JWT。

Google 的 ID token 也有有效期。只要你的网站会话仍然有效，用户就能继续使用网站。至于 Google 的 refresh token，主要在应用需要持续调用 Google API 时用到，比如用户离线时继续备份文件到 Google Drive。[Google 登录集成流程](https://developers.google.com/identity/gsi/web/guides/integrate) · [Google OAuth 离线访问](https://developers.google.com/identity/protocols/oauth2/web-server#offline)
