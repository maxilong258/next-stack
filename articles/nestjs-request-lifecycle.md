---
title: "NestJS 请求生命周期：Middleware、Guard、Interceptor、Pipe、Filter 有什么区别？"
description: "以修改文章接口为例，解释 NestJS 的中间件、守卫、拦截器、管道和异常过滤器各自做什么，以及它们的执行顺序。"
category: "technology"
date: "2026-11-12"
---

# NestJS 请求生命周期：Middleware、Guard、Interceptor、Pipe、Filter 有什么区别？

前端发送 `PATCH /articles/42`，想把文章标题改成「新标题」。后端要给请求加一个编号，检查用户是否有编辑权限，把 URL 里的文章 ID 转成数字，最后返回更新结果。如果文章不存在，还要返回 `404`。

这几个需求分别对应 NestJS 的五种组件。正常请求的执行顺序如下。[NestJS 请求生命周期](https://docs.nestjs.com/faq/request-lifecycle)

```text
HTTP 请求
  → Middleware
  → Guard
  → Interceptor 前置逻辑
  → Pipe
  → Controller 调用 Service
  → Interceptor 处理返回值
  → HTTP 响应
```

请求处理中的未捕获异常会进入异常处理流程，由匹配的 **Exception Filter** 生成错误响应。

## 1. Middleware 先处理 HTTP 请求

比如给每次请求生成一个 ID，把它放到响应头里，方便前端报错时提供这次请求的编号。

```ts
app.use((_req: Request, res: Response, next: NextFunction) => {
  res.setHeader('X-Request-Id', randomUUID());
  next();
});
```

`app.use()` 可以全局注册。也可以在模块的 `configure()` 里通过 `forRoutes()`，按 **HTTP 方法和路径**绑定，比如只匹配 `PATCH /articles/:id`。

Middleware 收到 `req`、`res` 和 `next`，可以修改请求、设置响应头，也可以直接结束请求。即使 URL 拼错、最后返回 `404`，全局 Middleware 也能为这次请求生成 ID。[NestJS Middleware](https://docs.nestjs.com/middleware)

## 2. Guard 决定当前接口能不能执行

修改文章需要 `article:update` 权限。可以把这个要求直接写在 Controller 方法上。下面的 `JwtAuthGuard` 负责验证登录并把用户放到 `req.user`，`PermissionGuard` 再检查权限。

```ts
@Controller('articles')
export class ArticlesController {
  constructor(private readonly articlesService: ArticlesService) {}

  @Patch(':id')
  @UseGuards(JwtAuthGuard, PermissionGuard)
  @SetMetadata('permission', 'article:update')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body('title') title: string,
  ) {
    return this.articlesService.update(id, title);
  }
}
```

Guard 通过 `context.getHandler()` 拿到即将执行的 `update` 方法，再用 `Reflector` 读取上面声明的权限：

```ts
canActivate(context: ExecutionContext): boolean {
  const permission = this.reflector.get<string>(
    'permission',
    context.getHandler(),
  );

  const { user } = context.switchToHttp().getRequest();

  return (
    permission !== undefined &&
    user?.permissions?.includes(permission) === true
  );
}
```

**Middleware 也能做鉴权。** 你可以把一个检查 `article:update` 的 Middleware 绑定到这条路由。Guard 的便利之处在于，权限规则可以跟 Controller 方法写在一起。再加一个删除文章的接口时，只要声明 `article:delete`，就能复用同一个 Guard。

`@UseGuards()` 可以挂在单个方法上，也可以挂在 Controller 类上。全局 Guard 可以用 `APP_GUARD` 注册。[NestJS Guard](https://docs.nestjs.com/guards)

## 3. Interceptor 围绕接口执行前后做事

比如记录接口耗时，再把成功返回值统一包装成 `{ data: ... }`。下面是拦截器的核心方法，可以用 `@UseInterceptors()` 挂到接口上。

```ts
intercept(context: ExecutionContext, next: CallHandler) {
  const start = Date.now();
  const handler = context.getHandler().name;

  return next.handle().pipe(
    map(result => {
      console.log(handler, Date.now() - start, 'ms');
      return { data: result };
    }),
  );
}
```

**Nest 只调用一次 `intercept()`。** 记下 `start` 是当场执行的，`map()` 里的回调则等到后续流程产出结果才执行。这个回调通过闭包还能读到 `start`，所以能算出耗时。

这里的「执行后」指 **Controller 返回结果之后、HTTP 响应发出去之前**。因此拦截器还能修改最终发给前端的数据。[NestJS Interceptor](https://docs.nestjs.com/interceptors)

## 4. Pipe 校验和转换 Controller 的入参

上面接口里的这行代码就是一个 Pipe 的用法：

```ts
@Param('id', ParseIntPipe) id: number
```

请求 `/articles/42` 时，`ParseIntPipe` 会把 URL 里的字符串 `"42"` 转成数字 `42`，再交给 `update()`。请求 `/articles/abc` 时，Pipe 会抛出 `400`，`update()` 就不会执行。

同样可以用 `ValidationPipe` 校验 `@Body()` 或 `@Query()`，比如要求请求体里的标题不能为空。[NestJS Pipe](https://docs.nestjs.com/pipes)

## 5. Filter 把未捕获的异常变成 HTTP 错误响应

假设 Service 查不到文章，它可以抛出：

```ts
throw new NotFoundException('文章不存在');
```

匹配的 Filter 会收到异常对象。它可以记录日志、上报错误，也可以决定响应状态码、响应体和响应头。例如，统一返回：

```json
{
  "statusCode": 404,
  "message": "文章不存在"
}
```

如果 Controller 只是 `return { statusCode: 404 }`，Nest 会把它当作普通返回值。这个 JSON 字段本身不会把 HTTP 状态码改成 `404`。没有自定义 Filter 时，Nest 也有内置的异常处理。[NestJS Exception Filter](https://docs.nestjs.com/exception-filters)

## 用同一个请求看执行顺序

| 请求情况 | 实际走到哪里 |
|---|---|
| 有权限，文章 `42` 存在 | Pipe 转换 ID，Service 更新文章，Interceptor 包装成功结果 |
| 已登录但没有编辑权限，请求 `/articles/abc` | Guard 先拒绝，返回 `403` |
| 有编辑权限，请求 `/articles/abc` | Guard 放行，Pipe 校验失败，返回 `400` |
| 有编辑权限，ID 合法，但文章不存在 | Service 抛出异常，由异常处理流程返回 `404` |

同样是 `/articles/abc`，一个用户收到 `403`，另一个收到 `400`。区别就出在 **Guard 先决定你能不能调用这个接口，Pipe 再检查传给接口的参数**。
