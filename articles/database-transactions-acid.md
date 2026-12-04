---
title: "什么是数据库事务？用一笔转账理解 ACID"
description: "用转账解释数据库事务与 ACID，对照 PostgreSQL 和 Firestore 的事务写法，并介绍 Redis 缓存的跨库同步。"
category: "technology"
date: "2026-11-17"
---

# 什么是数据库事务？用一笔转账理解 ACID

假设 A 给 B 转账 100 元。后端要修改两条记录，先从 A 的余额扣掉 100 元，再给 B 加上 100 元。

如果扣款成功后，数据库连接断了，第二条更新没执行，钱就少了 100 元。**事务把这两步放进同一个提交里。提交成功，两笔修改一起生效。事务回滚，两笔修改都不生效。** [PostgreSQL 事务入门](https://www.postgresql.org/docs/current/tutorial-transactions.html)

## ACID 分别是什么？

| 特性 | 用转账举例 |
| --- | --- |
| **Atomicity 原子性** | A 扣款和 B 收款一起生效。如果 B 的账户不存在，回滚时 A 的扣款也会撤销。 |
| **Consistency 一致性** | 转账完成后，数据仍然符合规则。比如余额不能为负，无手续费转账前后两个账户的余额总和不变。 |
| **Isolation 隔离性** | 多笔事务同时运行时，数据库按隔离级别控制它们能看到哪些数据，以及并发修改冲突怎么处理。比如两笔转账同时扣 A 的余额，需要处理它们对同一账户的竞争。 |
| **Durability 持久性** | 数据库确认事务已经提交后，即使数据库崩溃重启，也能恢复已提交的转账。 |

**原子性和一致性的区别，可以看一段写错的代码。** 如果程序给 A 扣 100 元，却给 B 加了 90 元，数据库仍然可以把这两步一起提交。原子性保证了两步一起生效，但无手续费转账的规则被破坏了。像 `CHECK (balance >= 0)` 这样的规则可以交给数据库约束，扣款和入账是否使用相同金额，则要由业务代码正确实现。

## PostgreSQL 怎么写事务？

下面用 Node.js 的 `pg` 举例。`pool` 是连接池，账户 ID 是主键，余额以整数存储。事务里的 SQL 都通过同一个 `client` 执行。

```ts
const client = await pool.connect()

try {
  await client.query('BEGIN')

  const debit = await client.query(`
    UPDATE accounts
    SET balance = balance - 100
    WHERE id = 'A' AND balance >= 100
  `)

  if (debit.rowCount !== 1) {
    throw new Error('付款账户不存在或余额不足')
  }

  const credit = await client.query(`
    UPDATE accounts
    SET balance = balance + 100
    WHERE id = 'B'
  `)

  if (credit.rowCount !== 1) {
    throw new Error('收款账户不存在')
  }

  await client.query('COMMIT')
} catch (error) {
  await client.query('ROLLBACK')
  throw error
} finally {
  client.release()
}
```

**为什么把余额检查写在 `UPDATE` 里？** 假设 A 只有 150 元，两笔 100 元的转账同时发起。第一笔更新时会锁住 A 这一行，第二笔需要等它结束。在默认的 `READ COMMITTED` 隔离级别下，如果第一笔提交了，第二笔的 `UPDATE` 会对更新后的 50 元重新检查 `balance >= 100`，于是第二笔扣款失败。[PostgreSQL 事务隔离](https://www.postgresql.org/docs/current/transaction-iso.html) · [node-postgres 事务](https://node-postgres.com/features/transactions)

为了在崩溃后恢复数据，PostgreSQL 使用 **WAL（预写日志）**。在默认的同步提交设置下，数据库会先确保提交所需的日志持久化，再向客户端确认成功。数据页可以稍后写盘，崩溃后也能靠日志恢复。[PostgreSQL WAL](https://www.postgresql.org/docs/current/wal-intro.html)

## Firestore 怎么写事务？

Firestore 里每个账户是一份文档。用 Node.js 服务端 SDK 时，把读取、余额检查和更新放到 `runTransaction()` 的回调里。

```ts
const fromRef = db.doc('accounts/A')
const toRef = db.doc('accounts/B')

await db.runTransaction(async tx => {
  const from = (await tx.get(fromRef)).data()
  const to = (await tx.get(toRef)).data()

  if (!from || !to) {
    throw new Error('账户不存在')
  }

  if (from.balance < 100) {
    throw new Error('余额不足')
  }

  tx.update(fromRef, { balance: from.balance - 100 })
  tx.update(toRef, { balance: to.balance + 100 })
})
```

Firestore 要求**先完成所有读取，再登记写入**。两次 `tx.update()` 会在事务提交时一起生效。遇到并发冲突时，SDK 可能重新运行整个回调，再读一次最新余额。因此，发送转账通知这类操作应放到 `await db.runTransaction(...)` 成功之后，避免因为事务重试而重复发送。[Firestore 事务和批量写入](https://firebase.google.com/docs/firestore/manage-data/transactions) · [Firestore 事务隔离](https://firebase.google.com/docs/firestore/transaction-data-contention)

## 如果还要更新 Redis 呢？

假设余额存在 PostgreSQL，Redis 保存余额缓存。数据库提交后，应用可能还没来得及清缓存就崩溃。PostgreSQL 的事务只能保证账本更新成功，Redis 缓存这一步需要单独处理。

一种做法是用 **事务发件箱（Outbox）**，在同一个 PostgreSQL 事务里更新余额，并写入一条清缓存任务。事务提交后，Worker 处理这条任务，失败就重试。账本更新与任务记录可以原子提交，Redis 则允许短暂落后，再通过重试达到最终一致。如果某次查询必须看到刚提交的余额，可以直接读 PostgreSQL 主库。[事务发件箱模式](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
