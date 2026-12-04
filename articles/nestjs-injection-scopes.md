---
title: "NestJS 依赖注入和作用域：一个 Service 到底会创建几个实例？"
description: "从文章查询接口出发，解释 NestJS 如何注入 Provider、三种作用域如何复用实例，以及不同模块如何共享或各自创建 Service。"
category: "technology"
date: "2026-11-13"
---

# NestJS 依赖注入和作用域：一个 Service 到底会创建几个实例？

写 NestJS 接口时，Controller 通常在构造函数里接收一个 Service。比如查询文章，Controller 从 URL 拿到文章 ID，然后调用 `ArticlesService`。这里有两个问题：**谁创建这个 Service？不同请求拿到的是不是同一个实例？** 前一个是依赖注入，后一个就涉及作用域。

## 依赖注入是怎么回事？

先看一个最小的文章查询接口：

```ts
@Injectable()
class ArticlesService {
  findOne(id: string) {
    return { id, title: '我的第一篇博客' };
  }
}

@Controller('articles')
class ArticlesController {
  constructor(private readonly articlesService: ArticlesService) {}

  @Get(':id')
  getArticle(@Param('id') id: string) {
    return this.articlesService.findOne(id);
  }
}

@Module({
  controllers: [ArticlesController],
  providers: [ArticlesService],
  exports: [ArticlesService],
})
class ArticlesModule {}
```

`providers: [ArticlesService]` 把这个类注册给 Nest 管理。Nest 创建 `ArticlesController` 时，看到它的构造函数需要 `ArticlesService`，就把对应的实例传进去。这里，**`ArticlesService` 是 Provider，Controller 是使用它的一方。**

如果手动组装，同样可以写成：

```ts
const articlesService = new ArticlesService();
const articlesController = new ArticlesController(articlesService);
```

**把依赖通过构造函数传进去，就是依赖注入。** Nest 帮你自动完成这一步。如果 `ArticlesService` 又需要 `ArticlesRepository`，Nest 就先准备好 Repository，再把它交给 Service。`import` 仍然用来引入类，依赖注入负责把实际要用的对象交给你。[NestJS Providers](https://docs.nestjs.com/providers)

## 作用域决定谁共用同一个实例

假设两个人先后请求 `GET /articles/42`。Nest 可以让这两次请求共用一个 `ArticlesService`，也可以为每次请求分别创建。对于**同一份 Provider 注册**，Nest 提供三种实例复用方式。[NestJS 注入作用域](https://docs.nestjs.com/fundamentals/injection-scopes)

| 作用域 | 谁共用同一个实例 | 常见例子 |
| --- | --- | --- |
| `DEFAULT` | 注入这份 Provider 的地方和后续请求都可以共用 | 普通业务 Service、数据库连接池 |
| `REQUEST` | 同一次 HTTP 请求内可以共用，每个请求各有一份 | 请求内缓存、请求上下文 |
| `TRANSIENT` | 每个注入方拿到自己的实例 | 两个 Service 各有一个 Logger，各自设置日志前缀 |

`TRANSIENT` 的「各有一份」看的是**谁注入它**。如果 `ArticlesService` 是单例，它拿到自己的 Logger 后，后续请求会继续用这一个 Logger。另一个 `UsersService` 会拿到自己的那一份。

## 为什么有时要用 `REQUEST`？

假设有一篇私有文章。请求 `GET /articles/42` 时，Guard 先查文章判断用户有没有阅读权限。Guard 放行后，Controller 又需要这篇文章来生成响应。两个地方都要读同一条数据，可以让它们共用一份**本次请求的查询缓存**：

```ts
@Injectable({ scope: Scope.REQUEST })
class ArticleLookup {
  private readonly results = new Map<string, Promise<Article | null>>();

  constructor(private readonly repository: ArticlesRepository) {}

  findOne(id: string): Promise<Article | null> {
    const cached = this.results.get(id);

    if (cached) {
      return cached;
    }

    const result = this.repository.findById(id);
    this.results.set(id, result);
    return result;
  }
}
```

注册 `ArticleLookup` 后，让 Guard 和 Controller 都注入它。第一次请求里，Guard 调用 `findOne('42')` 查数据库，Controller 再调用时就能复用结果。用户刷新页面发出第二次请求时，Nest 会给这次请求一个新的 `ArticleLookup`，缓存从空开始。即使两次请求同时在跑，它们也各用各的。

同样可以每次请求创建一个 `Map`，再把它传给需要的函数。`Scope.REQUEST` 的便利在于，多个类需要同一份临时状态时，可以由 Nest 把它们接到同一个对象上。直接注入请求级 Provider 的 Service 或 Controller 也会随请求创建，所以普通业务 Service 通常继续用默认作用域。[NestJS 作用域如何沿依赖链传递](https://docs.nestjs.com/fundamentals/injection-scopes#scope-hierarchy)

## 不同模块想各用一个实例，要改作用域吗？

可以直接用模块注册来实现。还是拿默认作用域的 `ArticlesService` 举例：

- **想共用一个实例**：在 `ArticlesModule` 的 `providers` 里注册，再通过 `exports` 导出。`AdminModule` 和 `SearchModule` 都 `imports: [ArticlesModule]`，它们就共用那份注册和实例。
- **想让两个模块各有一个实例**：在 `AdminModule` 和 `SearchModule` 的 `providers` 里分别注册 `ArticlesService`。Nest 会为两份注册各创建一个实例，每个模块里的请求继续复用本模块那一份。[NestJS 模块共享](https://docs.nestjs.com/modules#shared-modules)

实际写接口时，如果 `ArticlesService` 只是通过方法参数接收文章 ID 和用户 ID，再查库返回结果，用默认单例就够了。即使两个请求共用同一个 Service，**每次方法调用都有自己的参数和局部变量**。真正需要考虑作用域的，是你把数据放在了 `this` 上，并且需要控制这份数据会被哪些请求或调用方共用。
