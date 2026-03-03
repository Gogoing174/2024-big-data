# MySQL for JSON 实验
## 实验名称
MySQL JSON 数据操作实验

---
### 1-1
#### 题目
在 business 表中,查询 state 为加利福尼亚州（CA）的商户的所有信息，结果按照商户评分（stars）降序排列，限制返回 5 条。

#### 解析
使用JSON_EXTRACT函数从business_info JSON列中提取state字段。
使用WHERE子句过滤出state为CA的记录。
使用ORDER BY子句按照stars字段降序排列。
使用LIMIT子句限制返回记录数为5条。

---
### 1-2
#### 题目
在 business 表中，查询城市为 Edmonton 的商户的 attributes 中的所有键，并返回 attributes 中键的个数，限制返回 5 条。

#### 解析
使用JSON_KEYS函数从attributes JSON列中提取所有键。
使用JSON_LENGTH函数计算attributes JSON列中键的数量。
使用WHERE子句过滤出城市为Edmonton的记录。
使用LIMIT子句限制返回记录数为5条。

---
### 1-3
#### 题目
在 business 表中,查询该表 business_info 列中 name, stars, hours, latitude 的内容和 JSON 类型, 限制返回行数为 5。

#### 解析
使用JSON_TYPE函数获取business_info JSON列中name, stars, hours, latitude字段的JSON类型。
使用LIMIT子句限制返回记录数为5条。

---
### 1-4
#### 题目
在 business 表中，查询位于佛罗里达州（FL）并且店内有电视(attributes列中 HasTV 为’True’)的商户的 name，city，stars，以及 WiFi 状态（在 attributes 列中），使用 JSON_UNQUOTE 去除 name 的引号并按照 stars降序排序，限制返回 20 条记录。

#### 解析
使用JSON_EXTRACT函数从business_info和attributes JSON列中提取name, city, stars和WiFi状态。
使用JSON_UNQUOTE函数去除name字段的引号。
使用WHERE子句过滤出state为FL且attributes中HasTV为True的记录。
使用ORDER BY子句按照stars字段降序排列。
使用LIMIT子句限制返回记录数为20条。

---
### 1-5
#### 题目
使用 explain 查看 select * from user where user_info->'$.cool'>200;的执行计划,其中执行计划按 JSON 格式输出;并且实际执行一次该查询,请注意观察语句消耗的时间并与 MongoDB 的查询方式进行对比。查看指定查询语句的JSON格式执行计划，执行查询并统计耗时，同时给出MongoDB对应的查询语句、执行计划，并完成查询效率对比。

#### 解析
explain查看执行计划
#### ![1-1](image/1-1.png)
实际执行该查询用时
#### ![1-2](image/1-2.png)
MongoDB执行计划
#### ![1-3](image/1-3.png)

---
### 1-6
#### 题目
在 business 表中,查询 id 为 --eBbs3HpZYIym5pEw8Qdw 的商户 business_info,这里对 info 列的显示需要使用 JSON_PRETTY(business_info)让可读性更高,然后在它的 attributes 中新增"BikeParking":"True"的键值对,并将其评论数量改为 42,属性的'WiFi'对应的值置为 "Paid",返回其 business_info,同样用 JSON_PRETTY(business_info)展示在修改前后的差异。

#### 解析
使用JSON_PRETTY函数来格式化显示business_info列，以提高可读性。
使用JSON_SET函数来更新attributes列，新增键值对"BikeParking":"True"，修改评论数量为42，并将'WiFi'对应的值设置为"Paid"。
使用JSON_PRETTY函数再次格式化显示修改后的business_info列，以展示修改前后的差异。

---
### 1-7
#### 题目
向 user 表插入一个 id 是 'change' 的商户,其商户信息与 id 为'--agAy0vRYwG6WqbInorfg'的商户完全一样,插入完成之后,将这个新记录的 user_info 中的 fans 以及 useful 键值对删去,为其增加一个'city':'New York'的键值对，最后查询'change'的所有信息。

#### 解析
向user表插入一个新的商户记录，其id为'change'，商户信息与id为'--agAy0vRYwG6WqbInorfg'的商户完全一样。
使用JSON_REMOVE函数从新记录的user_info列中删除fans和useful键值对。
使用JSON_SET函数为新记录的user_info列增加一个新的键值对'city':'New York'。
查询并显示id为'change'的新商户的所有信息。

---
### 1-8
#### 题目
在 business 表的所有商户中,按所在州(state)进行聚合,对于每个州返还一个 JSON 对象,这个对象的每一个键值对中,key 是城市,value 是城市总共出现的次数,结果按照州名升序排序。

#### 解析
使用GROUP BY子句按state字段进行分组。
使用JSON_OBJECTAGG函数聚合每个州的城市及其出现次数。
使用ORDER BY子句按州名升序排序。

---
### 1-9
#### 题目
从 tip 表中,选择所有用户的 user_id,以及与每个用户关联的business_id 和对应的 tip_info,使用 JSON_ARRAYAGG 函数将每个用户的 tips 聚合成一个 JSON 数组,限制返回 5 行。

#### 解析
使用JSON_ARRAYAGG函数将每个用户的tips聚合成一个JSON数组。
使用GROUP BY子句按user_id分组。
使用LIMIT子句限制返回记录数为5行。

---
### 1-10
#### 题目
在business表中,查询城市在Edmonton的商户,使用JSON_OVERLAPS()判断商户是否满足 WiFi 为'no', DogsAllowed 为'True'以及 HasTV 为'False'这三个条件中的任意一个,查询这些城市的 name 以及以上提及的三个属性,按名字排序,限制输出 10 行。

#### 解析
使用WHERE子句过滤出城市为Edmonton的商户。
使用JSON_OVERLAPS()函数判断商户的attributes列是否包含指定的条件。
查询满足条件的商户的name以及WiFi、DogsAllowed、HasTV这三个属性。
使用ORDER BY子句按商户名字排序。
使用LIMIT子句限制输出10行。

---
### 1-11
#### 题目
在 user 表中,查询 useful 大于 1000 的用户,返回非 json 数组下他们的name, funny, cool, useful 以及按 json 数组形式表示的 funny, useful, cool,以及三者的和,限制 10 条。

#### 解析
使用WHERE子句过滤出useful大于1000的用户。
返回这些用户的name、funny、cool、useful。
使用JSON_ARRAY()函数创建包含funny、useful、cool的JSON数组。
使用JSON_ARRAY_INSERT()函数在JSON数组中插入三者的和。
使用LIMIT子句限制返回10条记录。

---
### 1-12
#### 题目
在 tip 表中找到 business_id 为-1b2kNOowsPrPpBOK4lNkQ 的商户和 user_id 为--7XOV5T9yZR5w1DIy_Dog 的用户,合并二者的 info 列的JSON文档为一个文档显示,对于JSON文档中相同的key值,应该保留二者的value 值。

#### 解析
使用WHERE子句过滤出特定的business_id和user_id。
使用JSON_PRESERVE()函数合并两个JSON文档，对于相同的key值，保留二者的value值。

---
### 1-13
#### 题目
查询被评论数前 3 的商户,使用 JSON_TABLE()可以将 json 型数据转换为关系型表格,请使用 JSON_TABLE()将商户的 name, HasTV, 和所有的 attributes(不考虑顺序,一个属性就对应一行,对每个商户,从 1 开始对这些时段递增编号),最后按商户名字升序排序。

#### 解析
使用子查询找出被评论数前3的商户。
使用JSON_TABLE()函数将商户的name、HasTV和attributes转换为关系型表格。
使用ORDER BY子句按商户名字升序排序。