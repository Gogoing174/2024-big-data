# 多数据库交互应用实验
## 实验名称
多数据库交互应用实验

## 4.1 任务要求
通过使用在之前已经构建并且进行了实验1、2、3的三个数据库：Mysql、Neo4j、MongoDB。综合使用这三个数据库，在进行查询语句后，将结果导出或者导入相应数据库，进行多数据库的交互应用和交互查询。
要求：学习了不同数据库的查询语句，并且能够灵活运用。

## 4.2 完成过程

### 4.2.1 neo4j和MongoDB的交互使用

---
### 4-1
#### 题目
使用 neo4j 查找：找出被超过五个用户评论过的商家, 返回 name, stars, city 以及 address。
#### 源码
##### Neo4j查询语句
MATCH (u:UserNode)-[:Review]->(r:ReviewNode)-[:Reviewed]->(b:BusinessNode)
WITH b, COUNT(DISTINCT u) AS userCount
WHERE userCount > 4
RETURN b.name AS name, b.stars AS stars, b.city AS city, b.address AS address

---
### 4-2
#### 题目
将 1 得到的结果导入 MongoDB, 并使用该表格数据, 统计每个城市对应的商户数量, 使用 aggregate 实现。
#### 源码
##### Mongo查询语句
导出neo4j

导入Mongo：
mongoimport --db yelp --collection businessnode --type csv --headerline --file /root/export3.csv

Mongo查询语句：
db.businessnode.aggregate([
  { $group: { _id: "$city", businessCount: { $sum: 1 } } },
  { $sort: { businessCount: -1 } }
]);
#### 结果：
![1-1](image/屏幕截图%202024-12-11%20163317.png)
---

### 4.2.2 Neo4j和Mongo相互导入导出

---
### 4-3
#### 题目
在 Neo4j 中查找所有商家，要求返回商家的名字，所在城市、商铺类型。
#### 源码
MATCH (b:BusinessNode)-[:IN_CATEGORY]->(c:CategoryNode)
RETURN b.name AS business_name, b.city AS city, c.category AS category

---
### 4-4
#### 题目
(1) 将查找结果导入MongoDB中实现对数据的去重（提示：使用aggregate，仅保留城市、商铺类型即可）

(2) 将去重后的结果导入Neo4j 中的新库result中 ，完成（City-[Has]->Category）图谱的构建。
#### 源码
导出数据：mongoexport --db=yelp --collection=businessall --out=output.csv --type=csv 

导入Neo4j：
LOAD CSV WITH HEADERS FROM 'file:///export3.csv' AS row

WITH row WHERE row.city IS NOT NULL AND row.category IS NOT NULL

MERGE (c:City {name: row.city})

MERGE (cat:Category {name: row.category})

MERGE (c)-[:HAS]->(cat);

查询结果：![1-2](image/屏幕截图%202024-12-11%20170230.png)
