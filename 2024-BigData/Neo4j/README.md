# Neo4j 实验
## 实验名称
Neo4j 图数据库操作实验

## 3.1 任务要求
构建一个符合要求的Neo4j数据库。向构建好的数据库中导入data_for_neo4j数据。Neo4j是一个图数据库，对数据结构的可视化非常友好。并且通过本地ip:7474端口进行访问。
学习Neo4j中的基础和复杂查询语句。

## 3.2 完成过程

---
### 3-1
#### 题目
查询标签是UserNode的节点, 返回nam和userid, 限制返回 10 条记录。
#### 源码
MATCH (u:UserNode)
RETURN u.name, u.userid
LIMIT 10

---
### 3-2
#### 题目
查询城市是 Ambridge 的商家节点, 限制返回 5 条。
#### 源码
MATCH (b:BusinessNode {city: "Ambridge"})
RETURN b
LIMIT 5

---
### 3-3
#### 题目
查询 reviewid 是 T_8OnmZbyRhnXutFWGqaRg 对应的 user 信息
#### 源码
MATCH (u:UserNode)-[r:Review]->(:ReviewNode {reviewid: "T_8OnmZbyRhnXutFWGqaRg"}) RETURN u

---
### 3-4
#### 题目
查询userid是d9GraD1OjVyTEd1zPjp7Yg的用户所评价的商家的name, stars, 以及该用户评价的 stars, 返回前 20 条记录
#### 源码
MATCH(u:UserNode{userid:"d9GraD1OjVyTEd1zPjp7Yg"})-[r:Review]->(rn:ReviewNode)-[:Reviewed]->(b:BusinessNode)
RETURN b.name, b.stars, rn.stars
LIMIT 20

---
### 3-5
#### 题目
查询被 userid 为 d9GraD1OjVyTEd1zPjp7Yg 的用户评论为 5 星的商家name, address 以及 stars。
#### 源码
MATCH(u:UserNode{userid: "d9GraD1OjVyTEd1zPjp7Yg"})-[r:Review]->(rn:ReviewNode)-[:Reviewed]->(b:BusinessNode)
WHERE rn.stars = "5.0"
RETURN b.name, b.address, b.stars
LIMIT 20

---
### 3-7
#### 题目
使用 where 查询粉丝数大于 200 的用户的名字和粉丝数, 这里要注意 fans的数据类型是字符串, 比较时使用 toInteger()将其类型转换为整型, 限制返回 20 条记录。
#### 源码
MATCH (u:UserNode)
WHERE toInteger(u.fans) > 200
RETURN u.name, u.fans
LIMIT 20

---
### 3-8
#### 题目
查询 businessid 是 tyjquHslrAuF5EUejbPfrw 商家包含的种类数,并使用PROFILE 查看执行计划, 进行说明
#### 源码
MATCH (b:BusinessNode{businessid: "tyjquHslrAuF5EUejbPfrw"})-[:IN_CATEGORY]->(c:CategoryNode)
RETURN count(c) AS categoryCount
#### 执行计划
![1-1](image/1-1.png)

---
### 3-9
#### 题目
查询 businessid 是 KWywu2tTEPWmR9JnBc0WyQ 商家包含的种类,以list 的形式返回, 同时返回商家的名字。
#### 源码
MATCH (b:BusinessNode{businessid: "KWywu2tTEPWmR9JnBc0WyQ"})-[:IN_CATEGORY]->(c:CategoryNode)
RETURN b.name, collect(c.category) AS categories

---
### 3-10
#### 题目
查询 userid 为 d7D4dYzF6THtOx9imf-wPw 的用户的朋友（直接相邻）分别有多少位朋友, 返回前20 条数据
#### 源码
MATCH(u:UserNode{userid: "d7D4dYzF6THtOx9imf-wPw"})-[:HasFriend]->(friend:UserNode)
WITH friend, SIZE((friend)-[:HasFriend]->()) AS friendCount
RETURN friend.userid AS friendId, friendCount
ORDER BY friendCount DESC
LIMIT 20

---
### 3-11
#### 题目
查询拥有类别为Salad的商家数量前5的城市, 返回城市名称和商家数量
#### 源码
MATCH (c:CityNode)<-[:IN_CITY]-(b:BusinessNode)-[:IN_CATEGORY]->(:CategoryNode {category: "Salad"})
RETURN c.city AS cityName, COUNT(b) AS businessCount
ORDER BY businessCount DESC
LIMIT 5

---
### 3-12
#### 题目
查询商家名重复次数前 10 的商家名及其次数。
#### 源码
MATCH (b:BusinessNode)
RETURN b.name AS businessName, COUNT(*) AS count
ORDER BY count DESC
LIMIT 10

---
### 3-13
#### 题目
统计评价过商户 id 为 nh_kQ16QAoXWwqZ05MPfBQ 的用户的 name 以及 useful, funny, cool 三者的和, 并按照该和降序排列。
#### 源码
MATCH(b:BusinessNode{businessid: "nh_kQ16QAoXWwqZ05MPfBQ"})<-[:Reviewed]-(r:ReviewNode)<-[:Review]-(u:UserNode)
RETURN u.name AS userName, toInteger(u.useful) + toInteger(u.funny) + toInteger(u.cool) AS score
ORDER BY score DESC

---
### 3-14
#### 题目
查询具有评分为 5.0 的 Propane 类别的商铺的名字和所在的城市以及地址。
#### 源码
MATCH (b:BusinessNode)-[:IN_CATEGORY]->(c:CategoryNode {name: "Propane"})
WHERE b.stars = "5.0"
RETURN b.name AS businessName, b.city AS cityName, b.address AS address

---
### 3-15
#### 题目
统计每个用户评价过多少个不同的商家, 按照此数量降序排列, 返回 name, fans, useful以及评价过的不同商家数结果限制20条记录。
#### 源码
MATCH (u:UserNode)-[r:Review]->(rn:ReviewNode)-[:Reviewed]->(b:BusinessNode)
WITH u.userid AS userId, u.name AS Name, toInteger(u.fans) AS Fans, toInteger(u.useful) AS Useful, COUNT(DISTINCT b) AS BusinessCount
RETURN Name, Fans, Useful, BusinessCount
ORDER BY BusinessCount DESC
LIMIT 20

---
### 3-17
#### 题目
查询与用户user1（userid: 4i4lyXBigT2HShIjw7TbDw）不是朋友关系的用户中和user1评价过相同的商家的用户, 返回用户名、共同评价的商家的数量
#### 源码
MATCH (user1:UserNode{userid: "4i4lyXBigT2HShIjw7TbDw"})-[:Review]->(:ReviewNode)-[:Reviewed]->(b:BusinessNode)<-[:Reviewed]-(:ReviewNode)<-[:Review]-(other:UserNode)
WHERE NOT (user1)-[:HasFriend]-(other) AND user1 <> other
WITH other, count(DISTINCT b) AS commonCount
RETURN other.name, commonCount
ORDER BY commonCount DESC

---
### 3-18
#### 题目
分别使用Neo4j 和 MongoDB 查询 review_id 为TIYgnDzezfeEnVeu9jHeEw 对应的 business 信息, 比较两者查询时间
#### 源码
MATCH(r:ReviewNode{reviewid: "TIYgnDzezfeEnVeu9jHeEw"})-[:Reviewed]->(b:BusinessNode)
RETURN b