---
title: "什么是 ORM？怎么避免 N+1 查询？"
description: "以文章列表显示作者为例，解释 ORM 的 N+1 查询问题，并对照 JOIN、批量查询和一对多关联分页的适用场景。"
category: "technology"
date: "2026-11-18"
---

# 什么是 ORM？怎么避免 N+1 查询？

博客首页要展示 20 篇文章，每篇文章旁边都显示作者名。后端先查出文章，再循环查询作者，看起来很自然。但这样的接口可能一次就发出了 **21 条 SQL**。

这就是常见的 **N+1 查询问题**。

## ORM 是什么？

**ORM（对象关系映射）让你通过代码里的对象操作关系数据库。** 比如在 NestJS 里使用 TypeORM，把 `Article` 类映射到 `articles` 表，再通过 Repository 查询：

```ts
const articles = await articleRepository.find({
  order: { id: 'DESC' },
  take: 20,
})
```

ORM 会生成并执行 SQL，再把数据库记录转换成 JavaScript 对象。这样，查询文章、创建用户等操作都可以通过方法调用完成。[TypeORM 查询选项](https://typeorm.io/docs/working-with-entity-manager/find-options/)

## N+1 查询是怎么出现的？

假设文章有一个 `authorId` 字段，下面的代码先查文章，再逐篇查作者：

```ts
const articles = await articleRepository.find({
  order: { id: 'DESC' },
  take: 20,
})

const result = []

for (const article of articles) {
  const author = await userRepository.findOneBy({
    id: article.authorId,
  })

  result.push({
    id: article.id,
    title: article.title,
    authorName: author?.name,
  })
}
```

查询次数就是 **1 次文章查询 + N 次作者查询**。20 篇文章需要 21 次查询，50 篇需要 51 次。即使这 20 篇文章都是同一个人写的，这段循环仍会查询作者 20 次。

手写 SQL 也会遇到同样的问题。只要在循环里逐条查询关联数据，查询次数就会随着结果数量增长。改成 `Promise.all()` 可以并发发起请求，数据库仍然需要执行那 21 条 SQL。

## 方案一：用 JOIN 一起查

对于「文章带作者名」，可以直接关联作者表：

```sql
SELECT
  a.id,
  a.title,
  u.name AS author_name
FROM articles a
LEFT JOIN users u ON u.id = a.author_id
ORDER BY a.id DESC
LIMIT 20;
```

假设 `users.id` 是主键，每篇文章最多匹配一个作者。关联之后，20 篇文章仍然最多返回 20 行。数据库可以在一次查询里返回文章和作者名。

## 方案二：批量查作者，再在内存中组装

也可以先查一页文章，把作者 ID 去重，然后一次查出这些作者：

```ts
import { In } from 'typeorm'

const articles = await articleRepository.find({
  order: { id: 'DESC' },
  take: 20,
})

if (articles.length === 0) {
  return []
}

const authorIds = [...new Set(articles.map(article => article.authorId))]
const authors = await userRepository.findBy({ id: In(authorIds) })
const authorMap = new Map(authors.map(author => [author.id, author]))

return articles.map(article => ({
  id: article.id,
  title: article.title,
  authorName: authorMap.get(article.authorId)?.name,
}))
```

有文章时，总共执行 **2 次查询**。最后仍然有循环，但循环里只是从内存中的 `Map` 取作者。TypeORM 的 `In()` 会生成对应的 SQL `IN` 条件。[TypeORM 批量查询条件](https://typeorm.io/docs/working-with-entity-manager/find-options/)

## JOIN 和批量查询怎么选？

**文章带作者名，可以优先用 JOIN。** 每篇文章只匹配一个作者，返回的数据量容易控制。

如果需求变成「20 篇文章，每篇都带评论列表」，就要考虑一对多关联。假设每篇有 50 条评论，直接 JOIN 会返回 1,000 行，每篇文章的字段都重复 50 次。SQL 的 `LIMIT 20` 如果直接作用在这些关联结果上，取到的是 20 条关联行，也可能凑不齐 20 篇文章。

这种情况可以**先分页查文章，再批量查这一页文章的评论**，最后按文章 ID 组装。批量查询仍会读取所需的评论，但能减少文章字段的重复传输，也更容易控制文章分页。如果页面只显示评论数，就可以按文章统计，无需读取评论明细。[TypeORM 关联查询与分页](https://typeorm.io/docs/query-builder/select-query-builder/#using-pagination)

| 需求 | 可以优先考虑 |
| --- | --- |
| 文章列表带作者名 | JOIN |
| 文章列表带评论集合 | 先查一页文章，再批量查评论 |
| 文章列表只显示评论数 | 按文章聚合统计 |

## 怎么发现 N+1？

查看一个列表接口的 SQL 日志。如果同一条查询反复出现，只有传入的作者 ID 或文章 ID 在变化，就值得检查关联数据的加载方式。

最直接的判断是，**接口每多返回一条记录，会不会多发一条 SQL？** 如果会，就看看能不能通过 JOIN 或批量查询，把查询次数控制下来。
