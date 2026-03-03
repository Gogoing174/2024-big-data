# MongoDB 实验
## 实验名称
MongoDB 数据操作实验

## 2.1 任务要求
构建一个符合要求的MongoDB数据库。向构建好的数据库中导入data_for_mongo数据。
学习MongoDB中的基础和复杂查询语句。
a) 条件查询与执行计划
b) 聚合与索引
c) MapReduce 的使用

## 2.2 完成过程

### 2.2.1 条件查询与执行计划

---
### 2-1
#### 题目
查询 business 集合的 5 条数据, 跳过前 5 条

#### 源码
db.business.find().skip(5).limit(5)

---
### 2-2
#### 题目
查询 business 集合中 state 是CA并且 BikeParking 为True 的5条数据

#### 源码
db.business.find({ "state": "CA", "BikeParking": true }).limit(5)

---
### 2-2
#### 题目
查询 review 集合中 useful 大于 500 的评论, 只需要返回 business_id,user_id 和 useful,限制 10 条数据

#### 源码
db.review.find({ "useful": { "$gt": 500 } }, { "business_id": 1, "user_id": 1, "useful": 1 }).limit(10)

---
### 2-4
#### 题目
查询 user 集合中 useful 属于[10, 20, 20, 40, 50, 60, 70, 80, 90, 100]的 user, 返回 name 和 useful, 限制 20 条数据

#### 源码
db.user.find({ "useful": { "$in": [10, 20, 20, 40, 50, 60, 70, 80, 90, 100] } }, { "name": 1, "useful": 1 }).limit(20)

---
### 2-5
#### 题目
查询 user 集合中 100 <= fans < 200 且 useful >= 1000 的 user, 返回 name, fans, 以及 useful, 限制 10 条

#### 源码
db.user.find({ "fans": { "$gte": 100, "$lt": 200 }, "useful": { "$gte": 1000 } }, { "name": 1, "fans": 1, "useful": 1 }).limit(10)

---
### 2-6
#### 题目
统计 business 一共有多少条数据，并使用 explain 查询执行计划，了解MongoDB 对集函数的执行方式

#### 源码
db.business.countDocuments()
db.business.find().explain("executionStats")

#### 结果图片
![1-1](image/1-1.png)
---
### 2-7
#### 题目
查询 business 集合 city 为 Westlake 或者 Las Vegas 的数据, 限制返回5条

#### 源码
db.business.find({ "city": { "$in": ["Westlake", "Las Vegas"] } }).limit(5)

---
### 2-8
#### 题目
查询 business 集合中, 找出 categories 的数量为 5 的商户, 返回商户的 name, categories 以及 stars, 限制 10 条

#### 源码
db.business.find({ "categories": { "$size": 5 } }, { "name": 1, "categories": 1, "stars": 1 }).limit(10)

---
### 2-9
#### 题目
使用 explain 看 db.business.find({business_id: "5JucpCfHZltJh5r1JabjDg"})的执行计划，了解该查询的执行计划及查询执行时间，并给出物理优化手段，以提高查询性能，通过优化前后的性能对比展现优化程度

#### 源码
db.business.find({business_id: "5JucpCfHZltJh5r1JabjDg"}).explain("executionStats")
db.business.createIndex({business_id:1})

#### 结果图片
![1-2](image/1-2.png)

---

### 2.2.2 聚合与索引

---
### 2-10
#### 题目
统计各个州的商店数量, 结果按照商店数量降序排序

#### 源码
db.business.aggregate([{ "$group": { "_id": "$state", "count": { "$sum": 1 } } },{ "$sort": { "count": -1 } }])

---
### 2-12
#### 题目
在Subreview 集合中统计评价中, 找出 useful 大于 50 的所有评论, 并返回 business_id, 以及平均打星, 按照商家 id 排序, 限制返回 20 条记录

#### 源码
db.Subreview.insert(db.review.find().limit(500000))
db.Subreview.createIndex({ "text": "text" })
db.Subreview.createIndex({ "useful": 1 })
db.Subreview.find({"$text": { "$search": "delicious" },"useful": { "$gte": 50 }}).limit(5)

---
### 2-13
#### 题目
在 business 表中, 查询距离商家 xvX2CttrVhyG2z1dFg_0xw(business_id)2公里以内的所有商家, 返回商家名字, 地址和星级, 按照星级降序排序, 限制返回 20 条

#### 解析
使用2dsphere索引建立地理位置索引。
使用geoNear或者$geoNear查询地理位置范围内的商家。
返回商家名字、地址和星级，并按星级降序排序。
#### 源码
db.business.createIndex({location:"2dsphere"})
db.business.aggregate([{$geoNear:{near:{type:"Point",coordinates:[经度,纬度]},distanceField:"distance",maxDistance:2000,spherical:true}},{$project:{name:1,address:1,stars:1,_id:0}},{$sort:{stars:-1}},{$limit:20}])

---

### 2.2.3 MapReduce 的使用

---
#### 题目
使用 map reduce 计算 Subreview 集合中每个商店的平均得分, (不要直接使用聚合函数), 输出为一个集合Map_Reduce, 其中应该包括business_id以及values{count( 打分次数 ), sum_stars(总的打分 ), avg_stars(平均打分)}, 最后查询 Map_Reduce, 返回前 20 条数据

#### 源码
Map
##### var mapFunction = function() { emit(this.business_id, { count: 1, sum_stars: this.stars }); };
Reduce
##### var reduceFunction = function(business_id, values) { var result = { count: 0, sum_stars: 0 }; values.forEach(function(value) { result.count += value.count; result.sum_stars += value.sum_stars; }); result.avg_stars = result.sum_stars / result.count; return result; };
执行作业
##### db.Subreview.mapReduce(mapFunction, reduceFunction, { out: "Map_Reduce" });
db.Map_Reduce.find().limit(20)