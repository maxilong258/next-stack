---
title: "写了 TypeScript 类型，为什么 NestJS 的 DTO 还要校验？"
description: "以修改文章接口为例，解释 TypeScript 类型和运行时请求校验的区别，以及如何在 NestJS 中使用 class-validator 或 Zod。"
category: "technology"
date: "2026-11-13"
---

# 写了 TypeScript 类型，为什么 NestJS 的 DTO 还要校验？

假设有一个修改文章的接口 `PATCH /articles/42`，前端发送 `{ "title": "新标题" }`。你已经在 TypeScript 里写了 `title: string`，但如果有人发来 `{ "title": 123 }`，NestJS 会自动拒绝吗？

**只有类型声明时，这个请求仍然可以进入 Controller。** TypeScript 会检查开发者写的代码，而服务器收到的 JSON 要等程序运行时才知道是什么。[TypeScript 类型擦除](https://www.typescriptlang.org/docs/handbook/2/basic-types.html#erased-types)

## 类型声明管代码，DTO 校验管请求

先看一个只有类型声明的 DTO：

```ts
class UpdateArticleDto {
  title!: string
}
```

如果在项目里写 `const dto: UpdateArticleDto = { title: 123 }`，TypeScript 会报错。但客户端可以直接发送下面的 JSON：

```json
{ "title": 123 }
```

服务器解析 JSON 后，`title` 仍然是数字。如果 Controller 接着调用 `dto.title.trim()`，就会抛出 `TypeError`。**运行时校验的作用，是在 Controller 执行前检查实际收到的值，并把无效输入作为 `400 Bad Request` 返回。** [NestJS 请求校验](https://docs.nestjs.com/techniques/validation)

## 写法一：`class-validator` + `ValidationPipe`

给 DTO 加上校验装饰器：

```ts
import { IsString, MinLength } from 'class-validator'

export class UpdateArticleDto {
  @IsString()
  @MinLength(1)
  title!: string
}
```

在 `main.ts` 创建 `app` 后，注册 NestJS 自带的 `ValidationPipe`：

```ts
app.useGlobalPipes(new ValidationPipe())
```

Controller 通过 `@Body()` 接收 DTO：

```ts
@Patch(':id')
update(@Body() dto: UpdateArticleDto) {
  return { title: dto.title }
}
```

这里 `title!: string` 提供 TypeScript 类型，`@IsString()` 和 `@MinLength(1)` 提供运行时规则。`{ "title": 123 }` 和 `{ "title": "" }` 都会返回 `400`。空字符串本身是合法的 TypeScript `string`，所以「标题至少一个字符」需要单独声明。[NestJS ValidationPipe](https://docs.nestjs.com/techniques/validation#using-the-built-in-validationpipe)

## 写法二：用 Zod 定义校验规则和 DTO 类型

Zod 可以用同一份 schema 定义运行时规则，并通过 `z.infer` 推导 TypeScript 类型：

```ts
import { z } from 'zod'

export const updateArticleSchema = z.object({
  title: z.string().trim().min(1),
})

export type UpdateArticleDto = z.infer<typeof updateArticleSchema>
```

**NestJS 12** 可以在 `main.ts` 注册内置的 `StandardSchemaValidationPipe`：

```ts
app.useGlobalPipes(new StandardSchemaValidationPipe())
```

然后把 schema 绑定到 `@Body()`：

```ts
@Patch(':id')
update(@Body({ schema: updateArticleSchema }) dto: UpdateArticleDto) {
  return { title: dto.title }
}
```

`z.infer` 推导出的类型是 `{ title: string }`。真正收到请求时，Pipe 调用 schema 校验并转换数据。比如 `{ "title": "  新标题  " }` 会得到 `"新标题"`，只有空格的标题去掉首尾空白后长度为零，会返回 `400`。[NestJS 的 schema 校验](https://docs.nestjs.com/migration-guide#route-decorator-schemas)

## 不同版本怎么选？

| 项目情况 | 可以怎么写 |
| --- | --- |
| 项目已经在用装饰器 DTO | 继续用 `class-validator` + `ValidationPipe` |
| NestJS 11 项目想用 Zod | 用 `nestjs-zod`，或者写一个调用 Zod schema 的 Pipe |
| NestJS 12 项目想用 Zod | 用内置的 `StandardSchemaValidationPipe`，通过 `@Body({ schema })` 绑定规则 |

`class-validator` 是 NestJS 项目里沿用多年的常见写法。Zod 的优势在前后端需要共用规则时尤其明显，比如同一份标题 schema 可以用于前端表单提示，也可以用于后端请求校验。**NestJS 12 新增的是接入 schema 的 Pipe，Zod 仍需单独安装。** [NestJS 迁移指南](https://docs.nestjs.com/migration-guide#route-decorator-schemas) · [nestjs-zod](https://github.com/BenLorantfy/nestjs-zod)
