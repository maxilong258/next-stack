---
title: "什么是联合索引？最左前缀是什么意思？"
description: "用省份、城市、区县的地址查询说明 B 树联合索引的字段顺序、最左前缀，以及跳过中间列时如何定位记录。"
category: "technology"
date: "2026-11-13"
---

# 什么是联合索引？最左前缀是什么意思？

假设有一张地址表 `addresses`，每条地址都有省份、城市和区县。后台经常按省份查地址，也会进一步筛选城市和区县。可以把这三个字段按顺序放进**同一个索引**，这就叫联合索引。

```sql
CREATE INDEX idx_addresses_region
ON addresses (province, city, district);
```

## 联合索引是怎么排列的？

以常见的 B 树索引为例，先按 `province` 排。同一个省里，再按 `city` 排。同一个城市里，再按 `district` 排。索引里的键可以想象成这样：

```text
福建省  福州市  鼓楼区
福建省  福州市  台江区
福建省  厦门市  思明区
江苏省  南京市  鼓楼区
```

查「福建省福州市」时，数据库可以先定位到福建省，再在福建省那一段里找到福州市。福州市的各个区县都挨在一起，找到开头就可以顺着读。

## 最左前缀是什么意思？

**从索引定义的第一列开始，连续取一列或多列，就是这个索引的最左前缀。**

| 最左前缀 | 对应的查询 |
| --- | --- |
| `(province)` | 查福建省的地址 |
| `(province, city)` | 查福建省福州市的地址 |
| `(province, city, district)` | 查福建省福州市鼓楼区的地址 |

如果查的是「福建省的鼓楼区」，就跳过了 `city`。数据库仍然可以用 `province` 定位到福建省，但省内先按城市排列，各城市的「鼓楼区」可能散在不同位置。**这条查询能用上的连续前缀是 `(province)`。**

如果只查「鼓楼区」，连第一列 `province` 也没指定。就像上面示意里的福州鼓楼区和南京鼓楼区，它们分散在不同位置，数据库很难靠这个索引直接定位到一段连续的记录。具体是否仍会使用索引，由数据库选择。[PostgreSQL 多列索引](https://www.postgresql.org/docs/current/indexes-multicolumn.html)

## `WHERE` 条件的书写顺序有影响吗？

下面两条查询能利用的最左前缀都是 `(province, city)`：

```sql
SELECT * FROM addresses
WHERE province = '福建省' AND city = '福州市';

SELECT * FROM addresses
WHERE city = '福州市' AND province = '福建省';
```

这里的「左」指的是 **`CREATE INDEX` 里字段的顺序**。把索引改成 `(city, province, district)`，它就会先按城市排，单独按省份查时，`province` 也就成了被跳过第一列之后的字段。
