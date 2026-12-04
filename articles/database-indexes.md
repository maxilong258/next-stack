---
title: "数据库索引为什么能加快查询？有什么代价？"
description: "以 PostgreSQL 按邮箱查用户和文章列表分页为例，说明索引的作用与代价、如何选择联合索引，以及如何验证查询计划。"
category: "technology"
date: "2026-11-13"
---

# 数据库索引为什么能加快查询？有什么代价？

假设 `users` 表里有 100 万个用户。用户登录时，后端需要按邮箱找到他的账号：

```sql
SELECT id, name
FROM users
WHERE email = 'alice@example.com';
```

如果 `email` 上没有可用的索引，数据库可能要把整张表读一遍，逐行检查邮箱。有了索引，数据库可以先找到这个邮箱对应的记录位置，再读取需要的那一行。**查询变快，主要是因为数据库少读了很多数据。**

## 索引是怎么找到记录的？

以 PostgreSQL 为例，可以这样给 `email` 建一个索引：

```sql
CREATE INDEX idx_users_email ON users (email);
```

PostgreSQL 默认创建的是 **B 树索引**。索引按邮箱的顺序组织。查找 `alice@example.com` 时，数据库从树的上层开始，每到一层就根据键值缩小范围，最后定位到匹配的索引项，再去表里读取 `id` 和 `name`。[PostgreSQL 索引类型](https://www.postgresql.org/docs/current/indexes-types.html)

有序的索引也能处理**范围查询**。比如给订单的 `created_at` 建索引后，查询某一周的订单时，可以先定位到起始日期，再沿着索引读取，直到到达结束日期。

## 建索引有什么代价？

| 代价 | 实际发生了什么 |
| --- | --- |
| **占用额外空间** | 索引是额外存储的数据结构，需要磁盘空间。被频繁访问的索引页也会占用缓存。 |
| **增加写入开销** | 插入用户时，要把邮箱加入索引。更新邮箱时，要维护对应的索引项。 |
| **创建索引需要时间** | 给已有的大表建索引，数据库要读取现有数据并构建索引，会消耗 CPU 和磁盘 I/O。 |

比如 `users` 表有邮箱索引和用户名索引，新增一个用户时，数据库除了写入用户记录，还要维护这两个索引。[PostgreSQL 索引简介](https://www.postgresql.org/docs/current/indexes-intro.html)

## 上线和下线列表，应该建什么索引？

假设文章表有 100 万条记录，其中 99 万条上线、1 万条下线。客户端展示最新的上线文章，后台展示最新的下线文章，两个接口都每页取 20 条。以 PostgreSQL 为例，可以先用一个联合索引覆盖这两条查询：

```sql
CREATE INDEX idx_articles_state_created_at_id
ON articles (state, created_at DESC, id DESC);
```

索引先按 `state` 分组，每组里再按 `created_at` 和 `id` 倒序排列。`id` 用来区分创建时间相同的文章，让排序结果稳定。[PostgreSQL 多列索引](https://www.postgresql.org/docs/current/indexes-multicolumn.html)

客户端和后台照常写 `WHERE`，由 PostgreSQL 选择执行计划：

```sql
-- 客户端首页
SELECT id, title, created_at
FROM articles
WHERE state = 'online'
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- 后台首页
SELECT id, title, created_at
FROM articles
WHERE state = 'offline'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

两条查询都可以用同一个索引。比如客户端查上线文章时，数据库先定位到 `online` 那一组，从最新的开始读，拿到 20 条符合条件的记录就可以停。后台也是一样，只是定位到 `offline` 那一组。即使上线文章占 99%，索引仍能让数据库按所需顺序提前停止。[PostgreSQL 索引与排序](https://www.postgresql.org/docs/current/indexes-ordering.html)

## 哪些情况下可以先不建索引？

- **已有索引覆盖了查询。** 比如客户端已有按创建时间和 ID 排序的索引，而最新的文章里大多数都上线了。数据库可以沿已有索引读取，遇到下线文章就跳过，取够 20 条再停。这个查询可以先用现有索引验证效果。
- **表很小，或者这个查询很少执行。** 顺序扫描的成本可能已经很低。先看实际查询耗时，再决定是否值得为它增加存储和写入开销。
- **单列索引只能过滤掉很少的记录，而且不支持所需排序。** 比如只建 `articles(state)`，客户端要取最新的上线文章时，索引虽然能定位 `online`，却不能直接按创建时间取前 20 条。此时 PostgreSQL 可能选择扫表后排序。[PostgreSQL 执行计划](https://www.postgresql.org/docs/current/using-explain.html) · [索引与排序](https://www.postgresql.org/docs/current/indexes-ordering.html)

如果只有下线列表需要加速，比如上线列表已有合适的索引，PostgreSQL 还可以用**部分索引**，只收录 `state = 'offline'` 的记录，再按时间和 ID 排序。这样后台能按顺序取下线记录，索引也只需要存这一小部分数据。[PostgreSQL 部分索引](https://www.postgresql.org/docs/current/indexes-partial.html)

## 怎么确认查询用上了索引？

把 `EXPLAIN (ANALYZE, BUFFERS)` 加到实际的列表查询前面：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title, created_at
FROM articles
WHERE state = 'online'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

`Index Scan using idx_articles_state_created_at_id` 表示用到了这个联合索引。`Seq Scan` 表示顺序扫描表，`Sort` 表示还需要额外排序。`ANALYZE` 会实际执行查询，可以用有代表性的数据比较执行时间和缓冲区访问量。设计列表索引时，把 `WHERE`、`ORDER BY` 和 `LIMIT` 放在一起看。[PostgreSQL EXPLAIN 指南](https://www.postgresql.org/docs/current/using-explain.html)
