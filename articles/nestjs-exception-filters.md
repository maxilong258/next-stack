---
title: "如何统一处理 NestJS 接口异常？用全局 Exception Filter"
description: "以修改文章接口为例，使用 NestJS 全局异常过滤器统一错误响应，保留 HTTP 状态码和字段校验信息，并记录服务端异常。"
category: "technology"
date: "2026-11-13"
---

# 如何统一处理 NestJS 接口异常？用全局 Exception Filter

假设博客后台有一个 `PATCH /articles/42` 接口。标题没填，应该返回 `400`。文章不存在，应该返回 `404`。数据库连接失败，应该返回 `500`。

这些错误来自不同地方，但前端可以用同一种格式接收。**Pipe 和 Service 负责发现问题并抛出异常，全局 Exception Filter 负责把异常变成 HTTP 响应。**

## 1. 业务代码只需要抛出对应的异常

比如修改文章时，Service 查不到对应的文章，就抛出 `NotFoundException`：

```ts
async update(id: number, title: string) {
  const article = await this.articlesRepository.findById(id)

  if (!article) {
    throw new NotFoundException('文章不存在')
  }

  return this.articlesRepository.update(id, { title })
}
```

NestJS 已经有内置异常处理。这段代码即使没有自定义 Filter，也会返回 `404`。当项目需要固定错误响应的结构、保留参数校验详情，或者集中记录服务端错误时，再加一个全局 Filter。[NestJS 异常过滤器](https://docs.nestjs.com/exception-filters)

## 2. 在 Filter 里统一响应格式

这个例子使用 NestJS 默认的 Express 适配器。响应统一为 `{ statusCode, message }`。对于 `400`、`404` 等请求错误，保留异常里提供的提示。对于 `500` 等服务端错误，具体原因记在服务端日志里，前端收到通用提示。

```ts
import { Catch, HttpException, Logger } from '@nestjs/common'
import type { ArgumentsHost, ExceptionFilter } from '@nestjs/common'
import type { Response } from 'express'

@Catch()
export class ApiExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(ApiExceptionFilter.name)

  catch(exception: unknown, host: ArgumentsHost): void {
    const response = host.switchToHttp().getResponse<Response>()
    const statusCode =
      exception instanceof HttpException ? exception.getStatus() : 500

    let message: string | string[] = '服务器内部错误'

    if (statusCode >= 500) {
      this.logger.error(exception)
    } else if (exception instanceof HttpException) {
      message = this.getMessage(exception)
    }

    if (response.headersSent) {
      response.end()
      return
    }

    response.status(statusCode).json({ statusCode, message })
  }

  private getMessage(exception: HttpException): string | string[] {
    const body = exception.getResponse()

    if (typeof body === 'string') {
      return body
    }

    const message = 'message' in body ? body.message : undefined

    if (typeof message === 'string') {
      return message
    }

    if (Array.isArray(message) && message.every(item => typeof item === 'string')) {
      return message
    }

    return exception.message
  }
}
```

`@Catch()` 让这个 Filter 匹配传到 Nest 异常处理层的各种异常。`getStatus()` 取出异常对应的 HTTP 状态码，`getResponse()` 取出响应内容。这里特意保留了 `message` 数组，因为 `ValidationPipe` 可能一次发现多个字段错误，前端可以逐条展示。[NestJS 请求校验](https://docs.nestjs.com/techniques/validation) · [NestJS 内置异常过滤器源码](https://github.com/nestjs/nest/blob/master/packages/core/exceptions/base-exception-filter.ts)

## 3. 用 `APP_FILTER` 全局注册

在 `AppModule` 的 `providers` 中注册一次：

```ts
import { Module } from '@nestjs/common'
import { APP_FILTER } from '@nestjs/core'
import { ApiExceptionFilter } from './api-exception.filter'

@Module({
  providers: [
    {
      provide: APP_FILTER,
      useClass: ApiExceptionFilter,
    },
  ],
})
export class AppModule {}
```

现在，同一个修改文章接口遇到不同错误时，都会返回同样的字段结构：

| 场景 | HTTP 状态码 | 响应中的 `message` |
| --- | --- | --- |
| 请求体校验失败 | `400` | 校验错误列表 |
| 文章不存在 | `404` | `文章不存在` |
| 数据库连接失败并抛出普通 `Error` | `500` | `服务器内部错误` |

比如文章不存在时，HTTP 状态码是 `404`，响应体如下：

```json
{
  "statusCode": 404,
  "message": "文章不存在"
}
```

**Filter 在异常抛出来、一路传到 Nest 时才执行。** 如果 Service 用 `try/catch` 把异常处理掉，再返回 `{ statusCode: 404 }`，Nest 会把这个对象当成正常返回值。JSON 里的 `statusCode` 只是一个字段，真正的 HTTP 状态码由 `response.status(...)` 设置。[NestJS 请求生命周期](https://docs.nestjs.com/faq/request-lifecycle#filters)
