# MYSQL查询语句使用文档

- SQL 对大小写不敏感：SELECT 与 select 是相同的。

- Primary Key （主键）：是**唯一**标识符，每行的primary key必不相同，且不为null。

- Foreign Key（外键）：一个字段 “链接” 到另一个表，被链接的字段必**唯一**。

  - “子表” 中的外键值，必须在 “父表” 中存在。因此，插入数据顺序要求：**先主表，后子表**。
  - 若某张表被其他表通过外键引用，则该表无法被直接删除。

- **<font color=red>SQL运行原理</font>**：

  >  **执行顺序：**子查询 > 准备表格 > 查询字段 > 处理函数
  >
  >  **常见：**子查询 > FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

  - 子查询：将一个查询（子查询）的结果作为另一个查询（主查询）的数据来源or判断条件的查询。

    - where子查询、having子查询、from子查询、select子查询、exists子查询

      ```sql
      -- 职位是salesman的员工占总员工的比例
      SELECT (SELECT COUNT(*) FROM EMP WHERE JOB='SALESMAN') / (SELECT COUNT(*) FROM EMP)
      FROM DUAL
      ```

    - 子查询使用小括号（）

  - 准备表格

    - from：从以下数据库中
    - join：连接表格
    - where：将数据按以下条件进行筛选
    - group by：按照以下字段和条件分组
    - **having**：对**作为分组依据的非聚合字段**和**分组后聚合运算**的结果进行筛选，除了对象，具体语法和where完全一致。<font color=red>能在where筛选的条件，优先在where执行，效率更高。</font>

  - 查询字段

    - order by：根据以下字段的升asc(默认)/降序desc进行排序

    - limit：留下指定行数或指定位置的数据

      `limit 开始行(默认0), 总行数`：如 limit 0, 3 表示从第1行开始，显示3行。

    - select：（在已经查询好了的数据中）查看以下字段

      `select最后运行，group by分组出什么数据，select找出的数据也必然包含在内`

  - 处理函数
  
    - distinct：去重
    - like、%通配符、_占位符模糊查询
    - 窗口函数：相当于对连接、筛选好的数据，创建“数据透视表”
    - 聚合函数
    - case when：条件判断函数，本质是一种计算，<font color=red>通常位于select语句中</font>。
    - coalesce：空值处理函数
    - over：窗口函数
  
    

# 01 书写规范

- 单行注释：-- 或 #
- 多行注释：/\*注释内容\*/
- 逗号写在字段前面：

```sql
select 
book                   - 书名
,category              - 类型
,count(distinct country)  - 国家
,sum(sell_num)            - 销量
```

- 注意换行

  - 每行尽量以核心语句开头
  - 核心语句后的内容能写在一行尽量写在一行
  - where条件过长时，每个都要换行

  ```sql
  where ...
  and ...
  and ...
  ```

- 注意缩进

  - case when 同一级别的条件
  - 子查询
  - 别名尽量统一缩进

- 代码结束处加；



# 02 数据类型

| INTEGER     | A whole number             |
| ----------- | -------------------------- |
| VARCHAR(10) | Up to 10 characters.       |
| CHAR(10)    | Fixed number of characters |
| DATE        | A date                     |
| TIMESTAMP   | Date and time              |
| FLOAT       | Floating point numbers     |





# 03 语法

## SELECT

构造列表，eg：

```sql
SELECT '[0-5>' AS bin UNION
SELECT '[5-10>' UNION
SELECT '[10-15>' UNION
SELECT '15 or more'
```

查询输出：

```
| bin        |
| ---------- |
| [0-5>      |
| [5-10>     |
| [10-15>    |
| 15 or more |
```



## CASE

**<font color=red>CASE  条件判断语句</font>**

```sql
CASE WHEN condition1 THEN value1 
	WHEN condition2 THEN value2 
	ELSE def_value 
END 
```

与`IF()`等价关系：

```sql
IF(store='store1', price, NULL)
--等价于
CASE WHEN store='store1' THEN price ELSE NULL END
```



## JOIN

<img src=".\pic\sql-join.png" alt="sql-join" style="zoom:50%;" />



**<font color=red>注：</font>**

**<font color=red>1. JOIN = INNER JOIN</font>**

**<font color=red>2. 除了`CROSS JOIN`不写连接条件，其余均带连接条件</font>**，即 xxx JOIN ... ON ...。

| 类型                | 说明                                                         |
| :------------------ | :----------------------------------------------------------- |
| **INNER JOIN**      | 返回两个表中满足连接条件的记录（交集）。                     |
| **LEFT JOIN**       | 返回左表中的所有记录，即使右表中没有匹配的记录（保留左表）。 |
| **RIGHT JOIN**      | 返回右表中的所有记录，即使左表中没有匹配的记录（保留右表）。 |
| **FULL OUTER JOIN** | 返回两个表的并集，包含匹配和不匹配的记录。<br />（MYSQL不支持，代替方法：<font color=red>**LEFT JOIN + UNION + RIGHT JOIN**</font>） |
| **CROSS JOIN**      | 返回两个表的笛卡尔积，每条左表记录与每条右表记录进行组合。   |
| **SELF JOIN**       | 将一个表与自身连接。                                         |
| **NATURAL JOIN**    | 基于同名字段自动匹配连接的表。                               |

什么场景需要**自关联查询**（SELF JOIN）?

> #### 场景 1：处理「层级关系数据」
>
> 关联字段特点：**<font color=red>字段关联自身主键</font>**

| id (主键) | name | manager_id | 自关联后 | 员工姓名 | 上级姓名 |
| --------- | ---- | ---------- | :------: | -------- | -------- |
| 101       | 马云 | NULL       |          | 张勇     | 马云     |
| 102       | 张勇 | 101        |    ➡     | 小明     | 张勇     |
| 103       | 小明 | 102        |          | 小红     | 张勇     |
| 104       | 小红 | 102        |          |          |          |

```SQL
SELECT 
  e.name AS 员工姓名,
  m.name AS 上级姓名
FROM employee e  -- 别名e → 虚拟成【员工表】，取「普通员工」数据
JOIN employee m  -- 别名m → 虚拟成【上级表】，取「上级」数据
  ON e.manager_id = m.id;  -- 关联条件
```



> #### 场景 2：处理「表内关联记录」
>
> #### 比如：公交路线站点（同路线的上一站 + 下一站）、比赛赛程（同小组的上一场 + 下一场）、打卡记录（同员工的上一次 + 下一次打卡）
>
> 关联字段特点：**<font color=red>字段是有序数字</font>**

| num  | pos  | stop   | 业务含义                   | 自关联后 | 前一站 | 后一站 |
| ---- | ---- | ------ | -------------------------- | :------: | ------ | ------ |
| 1    | 1    | 车站 A | 1 路公交，第 1 站 → 车站 A |          | 车站 A | 车站 B |
| 1    | 2    | 车站 B | 1 路公交，第 2 站 → 车站 B |    ➡     | 车站 B | 车站 C |
| 1    | 3    | 车站 C | 1 路公交，第 3 站 → 车站 C |          |        |        |

```SQL
SELECT 
  r1.stop AS 前一站,
  r2.stop AS 后一站
FROM route r1  -- 别名r1 → 虚拟成【当前站表】，取「当前站点」数据
JOIN route r2  -- 别名r2 → 虚拟成【下一站表】，取「下一个站点」数据
  ON r1.num = r2.num  -- 条件1：必须是「同一条公交路线」
  AND r1.pos + 1 = r2.pos;  -- 条件2：下一站的顺序 = 当前站顺序+1
```



> #### 场景 3：处理「表内数据对比」
>
> 比如：商品表（同分类下，查询比 A 商品贵的其他商品）、成绩表（同班内，查询分数比张三高的同学）、销售表（同区域内，查询业绩比李四好的销售）
>
> 关联字段特点：**<font color=red>字段是分类/分组标识</font>**

| id   | category | name        | price | 自关联后 | 基准商品 | 高价商品    |
| ---- | -------- | ----------- | ----- | :------: | -------- | ----------- |
| 201  | 手机     | 小米 14     | 3999  |          | 小米 14  | 苹果 15     |
| 202  | 手机     | 苹果 15     | 5999  |    ➡     | 小米 14  | 华为 Mate70 |
| 203  | 手机     | 华为 Mate70 | 4999  |          |          |             |

```SQL
SELECT 
  p1.name AS 基准商品,
  p2.name AS 高价商品
FROM product p1  -- 别名p1 → 虚拟成【基准商品表】，取「对比的基准商品」
JOIN product p2  -- 别名p2 → 虚拟成【对比商品表】，取「被对比的商品」
  ON p1.category = p2.category  -- 条件1：必须是「同一商品分类」
  AND p2.price > p1.price       -- 条件2：对比商品价格 > 基准商品价格
  AND p1.id != p2.id;           -- 条件3：排除商品和「自己」对比
```



## UNION

| 合并多条 SELECT 查询结果集 | 特点                   |
| -------------------------- | ---------------------- |
| `UNION`                    | 自动去除重复行         |
| `UNION ALL`                | 保留所有行（包括重复） |



## PARTITION

对某一个字段进行分区，**必须配合窗口函数**使用，作用：**先分组（分区），再在每个分区内独立计算**。

和 `GROUP BY` 区别：

* `GROUP BY`：分组后**多行合并为一行**，只留聚合结果。

* `PARTITION BY`：分区之间互相隔离，**分组不合并行**，在分区内做排名等。

语法：

```sql
func([字段]) OVER (
	PARTITION BY 分组字段   
	ORDER BY 排序字段
) AS new_name
```

func() 常用函数：

* 排名类：`RANK()`、`DENSE_RANK()`、`ROW_NUMBER()`

* 偏移类：`LAG()`、`LEAD()`

* 聚合类（不常用）：`SUM()`、`AVG()`、`COUNT()`、`MAX()`、`MIN()`



## WITH

**临时生成一个结果集（临时表）**，只在当前 SQL 语句生效，执行完就销毁。

1. **单个临时表**

```sql
WITH cte AS (
    SELECT ...
)
SELECT * FROM cte WHERE ...
```

2. **多个临时表** -- 不要重复写多个 WITH

```sql
WITH 
cte1 AS (SELECT ...),
cte2 AS (SELECT ...)
SELECT * FROM cte1, cte2 ...
```



## GROUP BY 

<img src="./pic/tables.png" alt="学生数据" width="100%">

```sql
-- 查看所有课程的最高成绩
SELECT
  c.name AS "课程",
  MAX(score) AS "成绩"
FROM 
  score s 
  INNER JOIN course c ON s.c_id = c.id
GROUP BY c.name;
```

<mark>聚合后的字段只有 c.name 和 score 的聚合结果，不可以 SELECT 非聚合字段</mark>，若需要其他字段信息：

```sql
-- 查看所有课程的最高成绩以及班级、学生
SELECT cname AS "课程", class AS "班级", sname AS "学生", score AS "成绩"
FROM (
  SELECT
    c.name as cname,
    class,
    stu.name as sname,
    score,
    RANK() OVER (PARTITION BY class ORDER BY score DESC) AS rn
  FROM
    student stu
    INNER JOIN score s ON stu.id = s.s_id
    INNER JOIN course c ON s.c_id = c.id
) t
WHERE rn = 1;
```



# 04 比较/判断

| 比较                 |                                                              |
| -------------------- | ------------------------------------------------------------ |
| `=` / `>` / `<`      | 等于/大于/小于                                               |
| <> 或 !=             | 不等于                                                       |
| >= 或 <=             | 大于等于/小于等于                                            |
| BETWEEN ... AND ...  | 在某范围内，**含端点值**                                     |
| `GREATEST(a, b, c)`  | 同一**行**的多列数据求最大                                   |
| `MAX(column)`        | 同一**列**的多行数据求最大                                   |
| **判断**             |                                                              |
| `IN`                 | 判断是否在目标集中`WHERE skill IN ('Python', 'Tableau', 'PostgreSQL')` |
| `ALL`                | 判断是否满足所有项（MYSQL没有ANY）                           |
| `IFNULL(a, 0) AS a`  | a 为 NULL 时显示 0                                           |
| `IF(a = 0, b, NULL)` | 等价于`CASE WHEN a = 0 THEN b ELSE NULL END` (也可以设置其他默认值) |
| **逻辑运算**         |                                                              |
| `AND` / `OR` / `NOT` | 与 / 或 / 非                                                 |
| `条件1 XOR 条件2`    | 异或，两者不同时满足时为 1                                   |



# 05 函数

## <font color=red>函数书写位置</font>

> **WHERE：过滤原始行，窗口函数还没算出来 → 窗口函数（LAG/LEAD/RANK/ROW_NUMBER 等）不能放 WHERE**，**可以放普通列、表达式、标量函数（单行函数）**，每一行自己就能算出结果，不需要参考其他行。
>
> - 表原始字段：`free = 1`，`seat_id > 3`
> - 单行函数：`UPPER(name)`、`DATE(event_date)`、`IF()`、`SUBSTR()`
> - 普通运算：`price * 2 > 100`
>
> **SELECT：生成计算列，窗口函数在这里执行** 
>
> **HAVING：过滤聚合结果，放聚合函数（SUM/COUNT/MIN/MAX）**

## 数学

| 运算                 |                                     |
| -------------------- | ----------------------------------- |
| `AVG()`              | 求平均值                            |
| `MOD(a,b)` / `a % b` | 求余数                              |
| `ABS(x)`             | 求绝对值                            |
| **取整**             |                                     |
| `ROUND(f,[p])  `     | 返回四舍五入到小数点后p位，默认取整 |
| `CEIL(f)  `          | 返回 ≥f 的最小整数，向上取整        |
| `FLOOR(f)`           | 返回 ≤f 的最小整数，向下取整        |



## 字符串

| 函数                                                      | 说明                                 |
| --------------------------------------------------------- | ------------------------------------ |
| `LENGTH(s)`                                               | 字符串长度（英文适用）               |
| `CHAR_LENGTH(s)`                                          | 字符串长度（中、英文均适用）         |
| `LEFT(s, n)`                                              | 返回字符串 s 的前 n 个字符           |
| `RIGHT(s, n)`                                             | 返回字符串 s 的后 n 个字符           |
| `UPPER(s)`                                                | 全部大写                             |
| `LOWER(s)`                                                | 全部小写                             |
| `REPLACE(f,s1,s2)`                                        | 将字符串 f 中出现的子串 s1 替换为 s2 |
| `LIKE` 通常搭配：<br />`%` 代表任何字符，`_` 代表单个字符 | 查找匹配模式的字符<br />             |



| 拼接与分割字符串                                             | 说明                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `CONCAT(s1,s2,...)`                                          | 拼接多个字符串                                               |
| `CONCAT_WS(sep, col1, col2, col3...)`<br />- **sep**：分隔符 | 多个字段拼接，分隔符逗号                                     |
| `SUBSTRING_INDEX(str,sep,index)`<br />- **sep**：分隔符<br />- **index**：子串索引，**-1**代表取最后一个 | 将字符串以分隔符分割并取指定位置的子串<br />例如：找邮箱域名163.com，分隔符@，索引-1 |



| 字符串转数字                       | 说明   |
| ---------------------------------- | ------ |
| `CAST('123' AS SIGNED)`            | 转整数 |
| `CAST('123.45' AS DECIMAL(10, 2))` | 转小数 |



MySQL 字符串中，**单个反斜杠 `\` 是转义符**，比如正则的 `\s` 必须写成 `\\s`。

| 正则表达式                                                   | 说明                       |
| ------------------------------------------------------------ | -------------------------- |
| `|`                                                          | 逻辑或                     |
| `\\s`                                                        | 空白字符（空格、制表符等） |
| `REGEXP`                                                     | 正则匹配运算符             |
| `REGEXP_LIKE(expr, pat, [match_type])`<br />- **expr**：待检测字符串<br />- **pat**：正则表达式（字符串）<br />- **match_type**：（可选）匹配模式，eg.<br />  -`c`：区分大小写 | 正则匹配函数               |



### [COALESCE](https://sqlzoo.net/wiki/COALESCE)

接受任意数量的参数，并返回第一个非空值，通常在想用其他值替换 NULL 时使用。

```sql
COALESCE(x,y,z) = x if x is not NULL
COALESCE(x,y,z) = y if x is NULL and y is not NULL
COALESCE(x,y,z) = z if x and y are NULL but z is not NULL
COALESCE(x,y,z) = NULL if x and y and z are all NULL
```



### [NULLIF](https://sqlzoo.net/wiki/NULLIF)

如果两个参数相等，NULLIF返回NULL；否则NULLIF返回第一个参数。

```sql
NULLIF(x,y) = NULL if x=y
NULLIF(x,y) = x if x != y     
```



## 聚合函数

| 函数                                                         | 说明                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `GROUP_CONCAT([DISTINCT] 字段 [ORDER BY 排序字段] [SEPARATOR '分隔符'] )` | 分组后，把组内多条记录的指定字段拼接成一个字符串。默认分隔符：**逗号 `,`** |



## 窗口函数

These functions operate over a "window" of rows - typically these are rows in the table that are in some sense adjacent. 

四大排名函数：https://cloud.tencent.com/developer/article/2072312

### ROW_NUMBER

不重复编号：`这里number就是每个学生的序号 根据studentScore(分数)进行desc倒序`，当存在相同成绩的学生时，`ROW_NUMBER()` 会依次进行排序。

![](./pic/rowNumber.png)

### RANK

跳跃排名函数：当存在相同成绩的学生时，其排名相同。

![](./pic/rank.png)

### DENSE_RANK

密集排名函数：当存在相同成绩的学生时，其排名相同，但`DENSE_RANK()`的排名是连续的，`RANK()`是跳跃的排名。

![](./pic/denseRank.png)

### NTILE

将有序分区中的行分发到指定数目的组中：**给数据排好序 → 平均分 N 桶 → 标记每一行在第几桶**。

* `NTILE(n)`： 想把数据分成n组
* `OVER(ORDER BY ...)`：**必须排序**，不排序 NTILE 无意义

![](./pic/ntile.png)



## 滑动窗口

语法：

```sql
func([字段]) OVER (
        PARTITION BY 分组字段 
        ORDER BY 排序字段
        ROWS/RANGE BETWEEN 起始范围 AND 结束范围
)
```

func() 常用函数：

* 聚合类：`SUM()`、`AVG()`、`COUNT()`、`MAX()`、`MIN()`

* 排名类：`RANK()`、`DENSE_RANK()`、`ROW_NUMBER()`

| 边界值（起始范围 & 结束范围） | ROWS 含义         | RANGE 含义     |
| ----------------------------- | ----------------- | -------------- |
| `CURRENT ROW`                 | 当前**行**        | 当前行的**值** |
| `N preceding`                 | 前 N **行**       | 当前值 - N     |
| `UNBOUNDED preceding`         | 从第 1 **行**开始 | 从最小值开始   |
| `M following`                 | 后 M **行**       | 当前值 + M     |
| `UNBOUNDED following`         | 到最后 1 **行**   | 到最大值结束   |



### ROWS

按**行数**滑动（固定行数）

```sql
-- 按id号累计员工的薪资
SELECT
    SUM(Salary) OVER (ORDER BY Id) AS '累计工资',
    SUM(Salary) OVER (ORDER BY Id ROWS BETWEEN 1 preceding AND CURRENT ROW) AS '前1行到当前行',
    SUM(Salary) OVER (ORDER BY Id ROWS BETWEEN 2 preceding AND 1 following) AS '前2行到后1行',
    SUM(Salary) OVER (ORDER BY Id ROWS BETWEEN CURRENT ROW AND UNBOUNDED following) AS '当前行到最后一行'
FROM salary;
```



### RANGE

按**值范围**滑动

```sql
-- 求每个员工的薪资情况以及对应±1万元及±5千元薪资范围内的人数
SELECT
    COUNT(*) OVER (ORDER BY Salary RANGE BETWEEN 10000 preceding AND 10000 following) AS '人数 (+-10000)',
    COUNT(*) OVER (ORDER BY Salary RANGE BETWEEN 5000 preceding AND 5000 following) AS '人数 (+-5000)'
FROM employeesalary;
```



## 偏移窗口函数

### LAG

```SQL
-- 返回当前行的**前**几行数据
LAG(Expression, OffSetValue, DefaultVar) OVER (
    PARTITION BY [Expression]
    ORDER BY Expression [ASC|DESC]
);
```

>  `expression ` 🍔: 想要获取的列或表达式。
> `offset` (可选): 向前偏移的行数，默认为 1，表示获取前一行的数据。
> `default_value` (可选): 如果当前行之前没有足够的行，返回的默认值 NULL。
> `PARTITION BY` (可选): 按某列分区计算窗口函数，类似于 GROUP BY。
> `ORDER BY `: 按照某列排序。

**eg**. 获取按月排序后的“revenue”列的前一行的值，比较当期收入与上一期收入的差异：

| revenue | LAG(revenue) OVER (ORDER BY month) | LAG(revenue, 2) OVER (ORDER BY month) | LAG(revenue, 1, 0) OVER (ORDER BY month) AS prev_revenue |
| ------- | ---------------------------------- | ------------------------------------- | -------------------------------------------------------- |
| 100     | NULL                               | NULL                                  | 0                                                        |
| 150     | 100                                | NULL                                  | 100                                                      |
| 200     | 150                                | 100                                   | 150                                                      |



### LEAD

```SQL
-- LEAD() 与 LAG() 类似，但它返回的是当前行的**后**几行数据。
LEAD(Expression, OffSetValue, DefaultVar) OVER (
    PARTITION BY [Expression]
    ORDER BY Expression [ASC|DESC]
);
```

**eg**. 获取按月排序后的“revenue”列的后一行的值，比较当期收入与下一期收入的差异：

| revenue | LEAD(revenue) OVER (ORDER BY month) | LEAD(revenue, 2) OVER (ORDER BY month) | LEAD(revenue, 1, 0) OVER (ORDER BY month) AS prev_revenue |
| ------- | ----------------------------------- | -------------------------------------- | --------------------------------------------------------- |
| 100     | 150                                 | 200                                    | 150                                                       |
| 150     | 200                                 | NULL                                   | 200                                                       |
| 200     | NULL                                | NULL                                   | 0                                                         |



## 日期

### 数据类型

| 类型                                         | 说明               | 标准格式              | 示例 & 说明           |
| -------------------------------------------- | ------------------ | --------------------- | --------------------- |
| `DATE`                                       | 日期（年月日）     | `yyyy-mm-dd`          | `2026-02-05`          |
| `TIME`                                       | 时间（时分秒）     | `hh:mm:ss`            | `21:30:00`            |
| `TIMESTAMP`                                  | 日期 + 时间        | `yyyy-mm-dd hh:mm:ss` | `2026-02-05 21:30:00` |
| **<font color=red>CURRENT_DATE</font>**      | 当前日期（年月日） | `yyyy-mm-dd`          | SQL 标准函数          |
| **<font color=red>CURRENT_TIME</font>**      | 当前时间（时分秒） | `hh:mm:ss`            | SQL 标准函数          |
| **<font color=red>CURRENT_TIMESTAMP</font>** | 当前日期+时间      | `yyyy-mm-dd hh:mm:ss` | SQL 标准函数          |



### 函数

| 提取年/月/日...      | 说明                                   |
| -------------------- | -------------------------------------- |
| `YEAR(date)`         | 提取**年份数字**                       |
| `MONTH(date)`        | 提取**月份数字**                       |
| ``MONTHNAME(date)` ` | 返回**月份英文名**：January、February… |
| `DAY(date)`          | 提取日，范围`1 ~ 31`                   |



| **格式转换**                 | 说明                 |
| ---------------------------- | -------------------- |
| `DATE_FORMAT(date, '%Y-%m')` | 2026-09-15 → 2026-09 |



| **时间计算**                                                 | 说明                                                        |
| ------------------------------------------------------------ | ----------------------------------------------------------- |
| `DATEDIFF(date1, date2)`                                     | 返回 date1 减去 date2 的**天数差**                          |
| `DATE_ADD(date, INTERVAL expr type)`<br />`expr`：希望添加的时间间隔。<br />`type`：常用 SECOND、MINUTE、HOUR、DAY、WEEK、MONTH、QUARTER、YEAR ... | 给时间➕指定时间间隔                                         |
| `DATE_SUB(date, INTERVAL expr type)`                         | 给时间➖指定时间间隔                                         |
| `WEEKDAY(date)`<br />返回：**0 ～ 6** 依次对应 **星期一 ～ 星期天** | 返回该日期对应的**星期数字**。<br />用于筛选工作日、周末... |
| `DAYNAME(date)`                                              | 返回该日期对应的**星期英文**：<br />Monday、Tuesday...      |
| `HOUR(time)`                                                 | 提取小时，范围 `0 ~ 23`                                     |



* 指定日期查询：

```sql
SELECT * FROM totp
  WHERE wk = DATE '1982-05-20'
```



* 日期范围查询：

```sql
SELECT * FROM totp
  WHERE wk BETWEEN DATE '1980-05-20' AND DATE '1980-05-26'

-- 等价写法
SELECT * FROM totp
  WHERE wk >= DATE '1980-05-20' AND wk <= DATE '1980-05-26';
```



```sql
-- 查找“1976年5月20日”前7天内的TOTP节目记录
SELECT * FROM totp
  WHERE DATE '1976-05-20' BETWEEN wk - INTERVAL '7' DAY AND wk
```

