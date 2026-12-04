---
title: "什么是乐观锁和悲观锁？从两个人抢最后一件商品说起"
description: "以并发扣库存为例，解释乐观锁的版本号校验和悲观锁的行锁，并对照单条 SQL 条件更新的适用场景。"
category: "technology"
date: "2026-11-17"
---

# 什么是乐观锁和悲观锁？从两个人抢最后一件商品说起

商品 `42` 只剩 **1 件**。两个人同时点击下单，两个请求都读到库存是 `1`。如果后端只凭这次查询就判断「可以下单」，就可能给两个人都创建订单。

**乐观锁在写入时检查数据有没有被别人改过。悲观锁在读取时先把要修改的数据锁住，再做判断和更新。** 用 PostgreSQL 看看这两种写法有什么区别。

## 乐观锁：保存时检查版本号

给商品加一个 `version` 字段。假设两个请求都先读到 `stock = 1`、`version = 7`，扣库存时把刚才读到的版本号放进 `WHERE`：

```sql
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 42
  AND version = 7
  AND stock > 0;
```

第一个请求更新成功，库存变成 `0`，版本变成 `8`。第二个请求再更新时，`version = 7` 已经匹配不上，所以只会更新 **0 行**。后端可以重新读一次库存，确认商品已经售罄。使用这种方式时，相关的修改都要一起更新版本号，后续请求才能发现变化。[版本号校验示例](https://learn.microsoft.com/en-us/ef/core/saving/concurrency) · [PostgreSQL 并发更新规则](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)

乐观锁也适合**多人编辑文章**。你打开编辑页时拿到文章的版本号，几分钟后点击保存。如果同事已经保存了新版，后端就能提示你查看新版，避免直接覆盖他的修改。编辑期间无需一直占着数据库的行锁。

## 悲观锁：读到库存时先锁住这一行

在 PostgreSQL 里，可以用 `SELECT ... FOR UPDATE`。读取、判断和修改都放在同一个事务里：

```sql
BEGIN;

SELECT stock
FROM products
WHERE id = 42
FOR UPDATE;

-- 应用检查查询结果。库存足够就执行扣减并提交，否则回滚。
UPDATE products
SET stock = stock - 1
WHERE id = 42 AND stock > 0;

COMMIT;
```

第一个请求执行 `FOR UPDATE` 后，第二个请求如果也想锁定或修改这行，就要等。第一笔扣完库存并提交后，在 PostgreSQL 默认的 `READ COMMITTED` 隔离级别下，第二笔拿到锁时就会读到库存是 `0`，应用可以直接结束下单。普通 `SELECT` 仍然可以读取对它可见的数据版本。[PostgreSQL 行锁](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS) · [PostgreSQL 读已提交](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)

悲观锁适合**后端需要在一个短事务里先读取、再判断、再执行多步更新**的场景。事务持锁越久，其他要修改同一行的请求就可能等得越久。

## 实际开发怎么选？

| 场景 | 常见做法 |
| --- | --- |
| 用户打开文章，编辑一段时间后才保存 | 用版本号做乐观锁。发现冲突时提示用户处理。 |
| 后端需要在一个短事务里读出数据，再根据结果执行多步更新 | 可以用 `SELECT ... FOR UPDATE`，让并发修改依次处理。 |
| 只需要判断库存够不够，再扣掉一件 | 一条 `UPDATE ... WHERE stock > 0` 就可以完成，检查受影响行数即可。 |

最后一种就是前面事务文章里的**条件更新**。如果扣库存之后还要创建订单，可以把条件更新和创建订单放到同一个事务里。条件更新负责防止超卖，事务负责让扣库存和创建订单一起提交。
