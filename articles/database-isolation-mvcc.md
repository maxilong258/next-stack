---
title: "数据库事务隔离级别有哪些？用余额查询理解 MVCC"
description: "以 PostgreSQL 的并发余额查询和扣款为例，解释四种事务隔离级别，以及 MVCC 如何通过快照选择可见的行版本。"
category: "technology"
date: "2026-11-17"
---

# 数据库事务隔离级别有哪些？用余额查询理解 MVCC

假设账户里有 **150 元**。事务 A 查了一次余额，读到 150 元。这时事务 B 扣掉 100 元并提交。事务 A 还没结束，它再查一次同一个账户，会看到 **150 元还是 50 元**？

答案取决于事务 A 的**隔离级别**。在 PostgreSQL 里，能让两个事务看到不同余额的机制叫 **MVCC（多版本并发控制）**。

## 四种事务隔离级别

SQL 标准定义了四种隔离级别。它们规定了多个事务同时运行时，哪些结果可以出现。

| 隔离级别 | 可以怎么理解 |
| --- | --- |
| **Read Uncommitted（读未提交）** | 可能读到其他事务还没提交的数据。比如先看到余额变成 50 元，随后扣款事务回滚。这叫**脏读**。 |
| **Read Committed（读已提交）** | 只读其他事务已经提交的数据。同一个事务查两次余额，中间如果有人提交了修改，两次可能得到不同结果。这叫**不可重复读**。 |
| **Repeatable Read（可重复读）** | 同一个事务反复读取已读过的记录，其他事务的提交不会让这些记录变值。按 SQL 标准，按条件重查时仍可能出现新增的匹配记录，这叫**幻读**。 |
| **Serializable（可串行化）** | 多笔事务可以并发运行，但它们成功提交后的结果必须等价于按某个顺序逐笔执行。如果数据库发现无法满足这一点，可能让其中一笔失败，应用需要重试整个事务。 |

以幻读为例，第一次查「今天的转账记录」有 5 条。另一个事务插入一条今天的转账并提交后，原事务用同样的条件再查，结果变成 6 条。

**PostgreSQL 默认使用 Read Committed。** 它把 Read Uncommitted 按 Read Committed 处理，而且它的 Repeatable Read 也能防止幻读。SQL 标准给出的是每一级的最低保证，具体数据库可以提供更强的保证。[PostgreSQL 事务隔离级别](https://www.postgresql.org/docs/current/transaction-iso.html)

## 同一个事务查两次，为什么结果会不同？

回到余额查询。假设 A 在查询期间自己没有修改余额。

| 时间 | 操作 | A 用 Read Committed | A 用 Repeatable Read |
| --- | --- | --- | --- |
| 第一步 | A 第一次查余额 | 150 元 | 150 元 |
| 第二步 | B 扣款并提交，余额变成 50 元 | | |
| 第三步 | A 在同一个事务里再查余额 | **50 元** | **150 元** |

在 PostgreSQL 里，**Read Committed 的每条普通 `SELECT` 都会使用新的快照**。因此第二次查询能看到 B 已提交的扣款。**Repeatable Read 会沿用第一条实际查询或数据操作建立的快照**，所以 A 再查时仍然看到 150 元。A 在同一事务里自己做的修改，也可以被自己的后续查询看到。[PostgreSQL 快照规则](https://www.postgresql.org/docs/current/transaction-iso.html)

## MVCC 怎么让旧余额还能被读到？

PostgreSQL 更新一行时会产生新的行版本。B 提交扣款后，数据库里可以同时保留 `150 元` 的旧版本和 `50 元` 的新版本。A 查询时，数据库根据 A 的快照判断应该读哪一个版本。

**快照记录的是数据版本的可见性规则。** 数据库只需在读取记录时找到可见的版本，无需给每个事务复制一份表。旧版本等到没有事务再需要它时，就可以被清理。这也是为什么一个事务正在更新余额时，另一个普通查询通常仍然能读到对它可见的余额。[PostgreSQL MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html) · [PostgreSQL VACUUM](https://www.postgresql.org/docs/current/routine-vacuuming.html)

## 知道了余额，为什么扣款时还要再检查？

假设 A 余额是 150 元，两笔 100 元的转账同时发起。两笔事务可能都先查到 150 元，并各自判断余额足够。因此可以把余额条件直接写进扣款语句：

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 'A' AND balance >= 100;
```

在 PostgreSQL 默认的 Read Committed 下，第一笔更新会锁住这一行。第二笔等它提交后，会用更新后的 **50 元**重新检查 `balance >= 100`。条件不成立，第二笔就会更新 **0 行**，后端可以据此停止转账并回滚。

这正好说明两者各管什么。**MVCC 让普通查询读到对它可见的数据版本，同一行的并发写入仍由数据库协调。** 对扣款这类操作，真正决定能否继续的是更新语句是否成功，而不是此前查到的余额。[PostgreSQL 并发更新规则](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
