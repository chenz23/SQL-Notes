# **TABLE world**

|    name     | continent |  area   | population |     gdp     |
| :---------: | :-------: | :-----: | :--------: | :---------: |
| Afghanistan |   Asia    | 652230  |  25500100  | 20343000000 |
|   Albania   |  Europe   |  28748  |  2831741   | 12960000000 |
|   Algeria   |  Africa   | 2381741 |  37100000  | 1.88681E+11 |
|   Andorra   |  Europe   |   468   |   78115    | 3712000000  |
|   Angola    |  Africa   | 1246700 |  20609294  | 1.0099E+11  |
|             |           |    …    |            |             |

## [0 SELECT basics](https://sqlzoo.net/wiki/SELECT_basics)

1.  顯示德國 Germany 的人口。

**<font color=red>WHERE 条件语句</font>**

```sql
SELECT population FROM world
WHERE name = 'Germany'
```

2. 查詢面積為 5,000,000 以上平方公里的國家,對每個國家顯示她的名字和人均國內生產總值(gdp/population)。

```sql
SELECT name, gdp/population FROM world
WHERE area > 5000000
```

3. 顯示“Ireland 愛爾蘭”,“Iceland 冰島”,“Denmark 丹麥”的國家名稱和人口。

**<font color=red>IN() 指定多个可能的值</font>**

```sql
SELECT name, population FROM world
WHERE name IN ('Ireland', 'Iceland', 'Denmark');
```

4. 顯示面積為 200,000 及 250,000 之間的國家名稱和該國面積。

**<font color=red>BETWEEN ... and ... 在某范围内</font>**

```sql
SELECT name, area FROM world
WHERE area BETWEEN 200000 AND 250000
```

### [SELECT Quiz](https://sqlzoo.net/wiki/SELECT_Quiz)




## [1 SELECT name](https://sqlzoo.net/wiki/SELECT_names)

1. 找出以 Y 為開首的國家。

**<font color=red>LIKE 查找匹配模式的字符</font>**

**<font color=red>% 萬用字元,可以代表任何字符</font>**

```sql
SELECT name FROM world
WHERE name LIKE 'Y%'
```

2. 找出以 Y 為結尾的國家。

```sql
SELECT name FROM world
WHERE name LIKE '%Y'
```

3. 找出所有國家,其名字包括字母x。

```sql
SELECT name FROM world
WHERE name LIKE '%x%'
```

4. 找出所有國家,其名字以 land 作結尾。

```sql
SELECT name FROM world
WHERE name LIKE '%land'
```

5. 找出所有國家,其名字以 C 作開始,ia  作結尾。

```sql
SELECT name FROM world
WHERE name LIKE 'C%ia'
```

7. 找出所有國家,其名字包括三個或以上的a。

```sql
SELECT name FROM world
WHERE name LIKE '%a%a%a%'
```

8. 找出所有國家,其名字以t作第二個字母。

**<font color=red>_ 代表單一個字母</font>**

```sql
SELECT name FROM world
WHERE name LIKE '_t%'
ORDER BY name
```

9. 找出所有國家,其名字都有兩個字母 o,被另外兩個字母相隔着。

```sql
SELECT name FROM world
WHERE name LIKE '%o__o%'
```

10. 找出所有國家,其名字都是 4 個字母的。

```sql
SELECT name FROM world
 WHERE name LIKE '____'
```

12. 顯示所有國家名字,其首都是國家名字加上”City”。

**<font color=red>concat( , ) 用來合拼兩個或以上的字串</font>**

```sql
SELECT name
FROM world
WHERE capital = concat(name, ' City')
```

13. 找出所有首都和其國家名字,而首都要有國家名字中出現。

```sql
SELECT capital, name FROM world
WHERE capital LIKE concat('%',name,'%')
```

14. 找出所有首都和其國家名字,而首都是國家名字的延伸（至少多一个字符）。

```sql
SELECT name, capital FROM world
WHERE capital LIKE concat('%',name,'_%')
```

15. 顯示國家名字，及其延伸詞，如首都是國家名字的延伸。

**<font color=red>REPLACE(f,s1,s2)  返回字符串f，将 f 中出现的 s1 都替换为 s2</font>**

**<font color=red>AS 将变量重命名</font>**

```sql
SELECT name,
       REPLACE(capital, name, '') AS ext  -- 列名记为ext
FROM world
WHERE capital LIKE concat(name,'_%')
```



## [2 SELECT from World](https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial)

8. 顯示以人口或面積為大國的國家，但不能同時兩者。顯示國家名稱，人口和面積。

**<font color=red>XOR 异或，二选一，不同时满足</font>**

```sql
SELECT name, population, area FROM world
WHERE (population > 250000000 OR area > 3000000)
AND NOT (population > 250000000 AND area > 3000000)
-- 等价于
WHERE (area > 3000000) XOR (population > 250000000);
```

9. 對於南美顯示以百萬計人口，以十億計2位小數GDP。

**<font color=red>ROUND(f,p)  返回四舍五入到小数点后p位</font>**

**<font color=red>ROUND(f)  默认取整数</font>**

**<font color=red>CEIL(f)  返回 ≥f 的最小整数，向上取整</font>**

**<font color=red>FLOOR(f)  返回 ≤f 的最小整数，向下取整</font>**

**<font color=red>MOD(a,b)  返回余数</font>**

```sql
SELECT name,
       ROUND(population/1000000, 2),
       ROUND(gdp/1000000000, 2) FROM world
WHERE continent = 'South America'
```

11. Show the name - but substitute Australasia for Oceania - for  countries beginning with N.

**<font color=red>CASE  条件判断语句</font>**

> CASE WHEN condition1 THEN value1 
>
> ​          WHEN condition2 THEN value2 
>
> ​          ELSE def_value 
>
> END 

```sql
SELECT name,
CASE
  WHEN continent = 'Oceania' THEN 'Australasia'
  ELSE continent 
END
FROM world
WHERE name LIKE 'N%'
```

12. Show the name and the continent - but substitute Eurasia for  Europe and Asia; substitute America - for each country in North America or  South America or Caribbean. Show countries beginning with A or B.

```sql
SELECT name,
CASE 
  WHEN continent IN ('Europe', 'Asia') THEN 'Eurasia'
  WHEN continent IN ('North America', 'South America', 'Caribbean') THEN 'America'
  ELSE continent
END
FROM world
WHERE name LIKE 'A%' OR name LIKE 'B%'
```

13. Put the continents right…     

    • Oceania becomes Australasia     

    • Countries in Eurasia and Turkey go to Europe/Asia     

    • Caribbean islands starting with 'B' go to North America, other Caribbean  islands go to South America     Show the name, the original continent and the new continent of all  countries.

**<font color=red>ORDER  BY 以特定顺序查看SELECT的结果     (默认升序ASC, 降序DESC)</font>**

```sql
SELECT name, continent,
CASE 
  WHEN continent = 'Oceania' THEN 'Australasia'
  WHEN continent = 'Eurasia' OR name = 'Turkey' THEN 'Europe/Asia'
  WHEN continent = 'Caribbean' THEN CASE 
       WHEN name LIKE 'B%' THEN 'North America'  -- 嵌套
       ELSE 'South America'
       END
  ELSE continent
END AS new_continent  -- 重新命名新变量
FROM world
ORDER BY name ASC;  -- 按name字母升序排序
```

### [BBC QUIZ](https://sqlzoo.net/wiki/BBC_QUIZ)



## [4 SELECT within SELECT](https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial)

**<font color=red>SELECT…  (SELECT… 外部查询+子查询</font>**

1. 列出每個國家的名字 name，當中人口 population 是高於俄羅斯'Russia'的人口。

```sql
SELECT name FROM world
WHERE population > (SELECT population FROM world 
                    WHERE name='Russia')
```

2. 列出歐州每國家的人均GDP，當中人均GDP要高於英國'United Kingdom'的數值。

```sql
SELECT name FROM world
WHERE continent = 'Europe' AND 
      gdp/population > (SELECT gdp/population FROM world
                        WHERE name='United Kingdom')
```

3. 在阿根廷Argentina及澳大利亞Australia所在的洲份中，列出當中的國家名字name及洲分continent。按國字名字順序排序。

```sql
SELECT name, continent FROM world
WHERE continent IN (SELECT continent FROM world
      WHERE name IN ('Argentina', 'Australia'))
ORDER BY name
```

4. 哪一個國家的人口比加拿大Canada的多，但比波蘭Poland的少? 列出國家名字name和人口population。

```sql
SELECT name, population FROM world
WHERE population > (SELECT population FROM world
      WHERE name = 'Canada') AND 
          population < (SELECT population FROM world
      WHERE name = 'Poland')
```

5. 顯示歐洲的國家名稱name和每個國家的人口population。以德國的人口的百分比作人口顯示。

```sql
SELECT name, 
       CONCAT(ROUND(100 * population / (
       SELECT population FROM world WHERE name = 'Germany')), '%')
FROM world
WHERE continent = 'Europe'
```

6. 哪些國家的GDP比Europe歐洲的全部國家都要高呢? [只列出name]  (有些國家的記錄中GDP是NULL)

**<font color=red>ALL  判断是否满足所有项</font>**

```sql
SELECT name FROM world
  WHERE gdp > ALL(SELECT gdp FROM world
        WHERE gdp > 0 AND continent = 'Europe')
```

7. 在每一個州中找出最大面積的國家，列出洲份continent, 國家名字name及面積area。 (有些國家的記錄中，AREA是NULL)

**<font color=red>重命名查询表（不需要AS）</font>**

> 重命名的 x、y 表是独立的两个表

```sql
SELECT continent, name, area FROM world x  --重命名为x
WHERE area >= ALL(
      SELECT area FROM world y  --重命名为y
      WHERE y.continent = x.continent
      AND area > 0)
```

8. 列出洲份名稱，和每個洲份中國家名字按子母順序是排首位的國家名。(即每洲只列一國)

**<font color=red>MIN  获取最小值</font>**

```sql
SELECT continent, MIN(name) FROM world
GROUP BY continent
```

9. 找出洲份當中全部國家都有少於或等於25000000人口.在這些洲份中，列出國家名字name，continent洲份和population人口。

**<font color=red>MAX  获取最大值</font>**

```sql
SELECT name, continent, population FROM world
WHERE continent IN(
  SELECT continent FROM world
  GROUP BY continent
  HAVING MAX(population) <= 25000000)
```

10. 有些國家的人口是同洲份的所有其他國的3倍或以上。列出國家名字name和洲份continent。

```sql
SELECT name, continent FROM world x
WHERE population >= 3*(
      SELECT MAX(population) FROM world y
      WHERE y.name != x.name AND y.continent = x.continent)
```

### [Nested SELECT Quiz](https://sqlzoo.net/wiki/Nested_SELECT_Quiz)



## [5 SUM and COUNT](https://sqlzoo.net/wiki/SUM_and_COUNT)

2. 列出所有的洲份, 每個只有一次。

**<font color=red>DISTINCT  对结果去重</font>**

```sql
SELECT DISTINCT continent FROM world
```

3. 找出非洲(Africa)的GDP總和。

**<font color=red>SUM  求和</font>**

```sql
SELECT SUM(gdp) FROM world
WHERE continent = 'Africa'
```

4. 有多少個國家具有至少百萬(1000000)的面積。

**<font color=red>COUNT  计数</font>**

```sql
SELECT COUNT(name) FROM world
WHERE area >= 1000000
```



### [Use GROUP BY & HAVING](https://sqlzoo.net/wiki/Using_GROUP_BY_and_HAVING.)

3. For each relevant continent show the number of countries that  has a population of at least 200000000.

**<font color=red>GROUP BY 聚合语句</font>**

**<font color=red>非聚合字段，必须一个不落全部写在 `GROUP BY` 后面，才合语法</font>** 见 more the same 12 & JOIN 11 

>  当GROUP BY continent，结果是对每个不同的continent值只得到一行，所有其他列为SUM、COUNT…中的一个“聚合”。

**<font color=red>WHERE  在GROUP BY之前，过滤聚合之前的行。</font>**

```sql
SELECT continent, COUNT(name)
FROM world
WHERE population > 200000000
GROUP BY continent
```

4. Show  the total population of those continents with a total population of at least  half a billion.

**<font color=red>HAVING 在GROUP  BY之后，过滤聚合之后的行。</font>**

```sql
SELECT continent, SUM(population)
FROM world
GROUP BY continent
HAVING SUM(population)>500000000
```



### [more the same](https://sqlzoo.net/wiki/The_nobel_table_can_be_used_to_practice_more_SUM_and_COUNT_functions.)

7. Show the number of different winners for each subject (Exist  winner has won the prize more than once).

```sql
SELECT subject, COUNT(DISTINCT winner) FROM nobel
GROUP BY subject
```

9. Show the years in which three prizes were given for Physics.

```sql
SELECT yr FROM nobel
WHERE subject = 'Physics'
GROUP BY yr
HAVING COUNT(*) = 3  -- 或者COUNT(yr)
```

11 Show winners who have won more than one subject.

```sql
SELECT winner FROM nobel
GROUP BY winner
HAVING COUNT(DISTINCT subject) > 1
```

12. Show the year and subject where 3 prizes were given. Show only  years 2000 onwards.

>GROUP BY yr, subject 两种聚合维度，聚合结果：
> 	 yr1 subject1
>  	yr1 subject2
>  			…
> 	 yr2 subject1
>  	yr2 subject2

```sql
SELECT yr, subject FROM nobel
WHERE yr >= 2000
GROUP BY yr, subject 
HAVING COUNT(*) = 3
```

### [SUM and COUNT Quiz](https://sqlzoo.net/wiki/SUM_and_COUNT_Quiz)



# [3 SELECT from Nobel](https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial)

## TABLE nobel

|  yr  |  subject   |            winner            |
| :--: | :--------: | :--------------------------: |
| 1960 | Chemistry  |      Willard  F. Libby       |
| 1960 | Literature |      Saint-John  Perse       |
| 1960 |  Medicine  | Sir  Frank Macfarlane Burnet |
| 1960 |  Medicine  |        Peter  Madawar        |
|      |    ...     |                              |

4. 顯示2000年及以後的和平獎(‘Peace’)得獎者。

**<font color=red>>=</font>**

```sql
SELECT winner FROM nobel
WHERE yr >= 2000 AND subject = 'Peace'
```

5. 顯示1980年至1989年(包含首尾)的文學獎(Literature)獲獎者所有細節（年，主題，獲獎者）。

**<font color=red>... >= ... AND ... <= ...</font>**

```sql
SELECT yr, subject, winner FROM nobel
WHERE yr >= 1980 AND yr <= 1989 AND subject = 'Literature'
```

8. 顯示1980年物理學(physics)獲獎者，及1984年化學獎(chemistry)獲得者。

**<font color=red>*  输出所有信息</font>**

```sql
SELECT * FROM nobel 
WHERE (yr, subject) IN ((1980, 'physics'), (1984, 'chemistry')); -- 多列对应判断
```

9. 查看1980年獲獎者，但不包括化學獎(Chemistry)和醫學獎(Medicine)。

**<font color=red>NOT  IN 与IN相反，不在某范围内</font>**

```sql
SELECT * FROM nobel
WHERE yr = 1980 AND subject NOT IN ('Medicine','chemistry')
```

10. 顯示早期的醫學獎(Medicine)得獎者（1910前，不包括1910），及近年文學獎(Literature)得獎者（2004後，包括2004）。

```sql
SELECT * FROM nobel
WHERE (yr < 1910 AND subject = 'Medicine') OR 
      (yr >= 2004 AND subject ='Literature')
```

12. 查找尤金•奧尼爾EUGENE O'NEILL得獎的所有細節。

```sql
SELECT * FROM nobel
WHERE winner = "EUGENE O'NEILL"  -- 双引号
```

13. 列出爵士的獲獎者、年份、獎頁(爵士的名字以Sir開始)。先顯示最新獲獎者，然後同年再按名稱順序排列。

```sql
SELECT winner, yr, subject FROM nobel
WHERE winner LIKE 'Sir%'
ORDER BY yr DESC, winner ASC
```

14. Show the 1984 winners and subject ordered by subject and winner  name; but list Chemistry and Physics last.

**<font color=red>IN(  , , ...) 直接输出判断结果：0/1</font>**

```sql
SELECT winner, subject
FROM nobel
WHERE yr = 1984
ORDER BY subject IN ('Physics','Chemistry'), subject,winner  --直接利用数字输出0/1
```

##  [Nobel quiz](https://sqlzoo.net/wiki/Nobel_Quiz)



# [6 JOIN](https://sqlzoo.net/wiki/The_JOIN_operation)

>  **SELECT * **
>
>  **FROM movie JOIN casting ON (movie.id=movieid)**
>                             **JOIN actor ON (actorid=actor.id) **       -- 如果字段名不是唯一的，则必须包含表名

**<font color=red>FROM 表示合拼兩個表格 movie 和 casting 的數據</font>**

**<font color=red>ON 表示如何找出 movie 中每一列應該配對 casting 中的哪一列 -- movie 的 id 必須配對 casting 的 movieid, 简单来说就是 `ON (movie.id=casting.matchid)`</font>**



## TABLE game

|  id  |   mdate   |          stadium           | team1(主) | team2(客) |
| :--: | :-------: | :------------------------: | :-------: | :-------: |
| 1001 | 8-Jun-12  | National  Stadium, Warsaw  |    POL    |    GRE    |
| 1002 | 8-Jun-12  | Stadion  Miejski (Wroclaw) |    RUS    |    CZE    |
| 1003 | 12-Jun-12 | Stadion  Miejski (Wroclaw) |    GRE    |    CZE    |
| 1004 | 12-Jun-12 | National  Stadium, Warsaw  |    POL    |    RUS    |
|      |           |            ...             |           |           |

**TABLE goal**

| matchid | teamid (入球方) |   player(入球队员)    | gtime |
| :-----: | --------------- | :-------------------: | :---: |
|  1001   | POL             |  Robert  Lewandowski  |  17   |
|  1001   | GRE             | Dimitris  Salpingidis |  51   |
|  1002   | RUS             |     Alan  Dzagoev     |  15   |
|  1002   | RUS             |  Roman  Pavlyuchenko  |  82   |
|         | ...             |                       |       |

**TABLE eteam**

|  id  |    teamname     |       coach       |
| :--: | :-------------: | :---------------: |
| POL  |     Poland      | Franciszek  Smuda |
| RUS  |     Russia      |  Dick  Advocaat   |
| CZE  | Czech  Republic |   Michal  Bilek   |
| GRE  |     Greece      | Fernando  Santos  |
|      |       ...       |                   |

4. 列出球員名字叫Mario (`player LIKE 'Mario%'`)有入球的 隊伍1 team1, 隊伍2 team2 和 球員名 player。

```sql
SELECT team1, team2 , player
FROM game JOIN goal ON (id = matchid)
WHERE player LIKE 'Mario%'
```

6. 列出'Fernando Santos'作為隊伍1 team1 的教練的賽事日期，和隊伍名。

```sql
SELECT mdate, teamname
FROM game JOIN eteam ON (team1 = eteam.id)
WHERE coach = 'Fernando Santos'
```

8. 列出全部賽事，射入德國龍門的球員名字。

```sql
SELECT DISTINCT player
FROM game JOIN goal ON id = matchid
WHERE (team1 = 'GER' OR team2 = 'GER') AND teamid != 'GER'
```

9. 列出隊伍名稱 teamname 和該隊入球總數

```sql
SELECT teamname, COUNT(teamid)
FROM eteam JOIN goal ON id = teamid
GROUP BY teamname
```

11. 每一場波蘭'POL'有參與的賽事中，列出賽事編號 matchid, 日期date 和入球數字。

```sql
SELECT matchid, mdate, COUNT(*) AS goals
FROM game JOIN goal ON id = matchid 
WHERE team1 = 'POL' OR team2 = 'POL'
GROUP BY matchid, mdate
```

13. List every match with the goals scored by each team as shown. Sort your result by `mdate, matchid, team1 and team2`.

<img src=".\pic\1.png" alt="JOIN练习输出示例表" style="zoom:70%;" />

```sql
SELECT mdate,
  team1, SUM(CASE WHEN teamid=team1 THEN 1 ELSE 0 END) score1,
  team2, SUM(CASE WHEN teamid=team2 THEN 1 ELSE 0 END) score2
FROM game LEFT JOIN goal ON id = matchid
GROUP BY mdate, id, team1, team2
ORDER BY mdate, id, team1, team2
-- 组按照日期先分组，比赛场次再分组，最后两个分别是两个队伍的分组
```

## [previously music tutorial](https://sqlzoo.net/wiki/Music_Tutorial)

## **TABLE album**

| asin       | title                                 | artist            | price | release    | label   | rank |
| ---------- | ------------------------------------- | ----------------- | ----- | ---------- | ------- | ---- |
| B00000255F | Born to Run                           | Bruce Springsteen | 13.98 | 1975-08-25 | Sony    | 521  |
| B000002UAU | Sgt. Pepper's Lonely Hearts Club Band | The Beatles       | 13.49 | 1967-06-01 | Capitol | 218  |
|            |                                       | ...               |       |            |         |      |

**TABLE track**

| album      | dsk  | posn | song                    |
| ---------- | ---- | ---- | ----------------------- |
| B00000255F | 1    | 1    | Thunder Road            |
| B00000255F | 1    | 2    | Tenth Avenue Freeze-Out |
| B00000255F | 1    | 3    | Night                   |
| B00000255F | 1    | 4    | Backstreets             |
| B00000255F | 1    | 5    | Born to Run             |
|            |      | ...  |                         |

5. For each `album` show the `title` and the total number of tracks containing the word `'Heart'`

```sql
SELECT title, COUNT(*)
FROM album JOIN track ON (asin=album)
WHERE song LIKE '%Heart%'
GROUP BY title
```

8. Find the songs that appear on more than 2 albums. Include a count of the number of times each shows up.

```sql
SELECT song, COUNT(DISTINCT asin)
FROM album JOIN track ON (asin=album)
GROUP BY song
HAVING COUNT(DISTINCT asin) > 2
```

9. A "good value" album is one where the price per track is less than 50 pence. Find the good value album - show the title, the price and the number of tracks.

```sql
SELECT title, price, COUNT(song)
FROM album JOIN track ON (asin=album)
GROUP BY title, price
HAVING price / COUNT(song) < 0.5
```

10. List albums so that the album with the most tracks is first. Show the title and the number of tracks.

    Where two or more albums have the same number of tracks you should order alphabetically

```sql
SELECT title, COUNT(song)
FROM album JOIN track ON (asin=album)
GROUP BY asin, title   -- 主键asin，按专辑唯一分组
ORDER BY COUNT(song) DESC, title 
```

## [JOIN Quiz](https://sqlzoo.net/wiki/JOIN_Quiz)



# [7 More JOIN operations](https://sqlzoo.net/wiki/More_JOIN_operations)

## TABLE movie

數據庫有三個表格：

**movie**：`id` 編號, `title` 電影名稱, `yr` 首影年份, `director` 導演, `budget` 製作費, `gross` 票房收入.

**actor**：`id` 編號, `name` 姓名.

**casting**：`movieid` 電影編號, `actorid` 演員編號, `ord` 角色次序.

角色次序代表第1主角是1, 第2主角是2...如此類推.

11. Which were the busiest years for 'Rock Hudson', show the year and the number of movies he made each year for any year in which he made more than 2 movies.

```sql
SELECT yr,COUNT(title) FROM
  movie JOIN casting ON movie.id=movieid
        JOIN actor   ON actorid=actor.id
WHERE name='Rock Hudson'
GROUP BY yr
HAVING COUNT(title) > 2
```

12. 列出演員'Julie Andrews'曾參與的電影名稱及其第1主角（她於1980才參與電影'Little Miss Marker'，而原作於1934年，她没有參與。 電影title不是獨一的，在子查詢中使用電影編號）

```sql
SELECT title, name FROM
  movie JOIN casting ON movie.id=movieid
        JOIN actor   ON actorid=actor.id 
WHERE movieid IN (
  SELECT movieid 
  FROM actor JOIN casting ON actorid=actor.id
  WHERE name='Julie Andrews') AND ord = 1
```

13. Obtain a list, in alphabetical order, of actors who've had at least 15 **starring** roles.

```sql
SELECT name 
FROM actor JOIN casting ON actorid=actor.id 
WHERE ord = 1
GROUP BY name 
HAVING COUNT(*) >= 15
ORDER BY name
```

14. List the films released in the year 1978 ordered by the number of actors in the cast, then by title.

```sql
SELECT DISTINCT title, COUNT(actorid) AS num_actor 
FROM movie JOIN casting ON movie.id=movieid
WHERE yr = 1978
GROUP BY title
ORDER BY num_actor DESC, title 
```

15. List all the people who have worked with 'Art Garfunkel'.

```sql
SELECT DISTINCT name
FROM actor JOIN casting ON actorid=actor.id 
WHERE movieid IN (
  SELECT movieid 
  FROM actor JOIN casting ON actorid=actor.id 
  WHERE name='Art Garfunkel') AND name != 'Art Garfunkel'
```

## [JOIN Quiz 2](https://sqlzoo.net/wiki/JOIN_Quiz_2)



# [8 Using Null, INNER/LEFT/RIGHT JOIN](https://sqlzoo.net/wiki/Using_Null)

## TABLE teacher

|  id  | dept |    name    | phone |     mobile     |
| :--: | :--: | :--------: | :---: | :------------: |
| 101  |  1   |  Shrivell  | 2753  | 07986 555 1234 |
| 102  |  1   |   Throd    | 2754  | 07122 555 1920 |
| 103  |  1   |   Splint   | 2293  |                |
| 104  |      | Spiregrain | 3287  |                |
| 105  |  2   | Cutflower  | 3212  | 07996 555 6574 |
| 106  |      |  Deadyawn  | 3345  |                |
|      |      |    ...     |       |                |

**TABLE dept**

|  id  |    name     |
| :--: | :---------: |
|  1   |  Computing  |
|  2   |   Design    |
|  3   | Engineering |
| ...  |             |



**<font color=red>NULL</font>**

> xxx IS NULL
>
> xxx IS NOT NULL



2. Note the INNER JOIN misses the teachers with no department and the departments with no teacher.

**<font color=red>INNER JOIN 返回两个表中满足连接条件的记录（交集）</font>**

```sql
SELECT teacher.name, dept.name
FROM teacher INNER JOIN dept ON (teacher.dept=dept.id)
```

<img src=".\pic\i-join.png" alt="inner-join" style="zoom:60%;" />

3. Use a different JOIN so that all teachers are listed.

**<font color=red>LEFT JOIN 返回左表中的所有记录，即使右表中没有匹配的记录（保留左表）</font>**

```sql
SELECT teacher.name, dept.name
FROM teacher LEFT JOIN dept ON (teacher.dept=dept.id)
```

<img src=".\pic\l-join.png" alt="left-join" style="zoom:60%;" />

4. Use a different JOIN so that all departments are listed.

**<font color=red>RIGHT JOIN 返回右表中的所有记录，即使左表中没有匹配的记录（保留右表）</font>**

```sql
SELECT teacher.name, dept.name
FROM teacher RIGHT JOIN dept ON (teacher.dept=dept.id)
```

<img src=".\pic\r-join.png" alt="right-join" style="zoom:60%;" />

5. Use COALESCE to print the mobile number. Use the number '07986 444 2266' if there is no number given. **Show teacher name and mobile number or '07986 444 2266'**

**<font color=red>COALESCE 接受任意数量的参数，并返回第一个非空值，通常在想用其他值替换NULL值时使用</font>**

>COALESCE(x,y,z) = x if x is not NULL  
>
>COALESCE(x,y,z) = y if x is NULL and y is not NULL  
>
>COALESCE(x,y,z) = z if x and y are NULL but z is not NULL  
>
>COALESCE(x,y,z) = NULL if x and y and z are all NULL

```sql
SELECT teacher.name, 
       COALESCE(mobile, '07986 444 2266')
FROM teacher
```

6. Use the COALESCE function and a LEFT JOIN to print the teacher **name** and department name. Use the string 'None' where there is no department.

```sql
SELECT teacher.name, COALESCE(dept.name, 'None')
FROM teacher LEFT JOIN dept ON (teacher.dept=dept.id)
```

8. show each department and the number of staff. Use a RIGHT JOIN to ensure that the Engineering department is listed.

```sql
SELECT dept.name, COUNT(teacher.name)
FROM teacher RIGHT JOIN dept ON (teacher.dept=dept.id)
GROUP BY dept.name
```

10. Use CASE to show the name of each teacher followed by 'Sci' if the teacher is in dept 1 or 2, show 'Art' if the teacher's dept is 3 and 'None' otherwise.

```sql
SELECT name,
  CASE WHEN (dept = 1 OR dept = 2) THEN 'Sci'
       WHEN dept = 3 THEN 'Art'
       ELSE 'None'
  END
FROM teacher 
```

## [Using Null Quiz](https://sqlzoo.net/wiki/Using_Null_Quiz)



## [previously Scottish Parliament](https://sqlzoo.net/wiki/Scottish_Parliament)

### TABLE msp

| Name                    | Party                              | Constituency        |
| ----------------------- | ---------------------------------- | ------------------- |
| Adam MSP, Brian         | SNP                                | North East Scotland |
| Aitken MSP, Bill        | Con                                | Glasgow             |
| Alexander MSP, Ms Wendy | Lab                                | Paisley North       |
|                         | *... Total number of records: 129* |                     |

**TABLE party**

| Code  | Name                             | Leader                   |
| ----- | -------------------------------- | ------------------------ |
| Con   | Conservative                     | McLetchie MSP, David     |
| Green | Green                            |                          |
| Lab   | Labour                           | Dewar MSP, Rt Hon Donald |
|       | *... Total number of records: 9* |                          |

4. Obtain a list of all parties which have at least one MSP.  `和题6、7类似`

```sql
SELECT party.name
FROM party LEFT JOIN msp ON code=msp.party
GROUP BY party.name
HAVING COUNT(msp.name) >= 1
```

5. Obtain a list of all MSPs by name, give the name of the MSP and the name of the party where available. Be sure that `Canavan MSP, Dennis` is in the list. Use ORDER BY msp.name to sort your output by MSP.

```sql
SELECT msp.name, party.name
FROM party RIGHT JOIN msp ON code=msp.party
ORDER BY msp.name
```



# 8+ [Numeric Examples](https://sqlzoo.net/wiki/NSS_Tutorial)

## TABLE nss

| Field                   | Type         | Field （⬇️百分比）       | Type    | Field                  | Type    |
| ----------------------- | ------------ | ----------------------- | ------- | ---------------------- | ------- |
| **ukprn** (主键)        | varchar(8)   | **A_STRONGLY_DISAGREE** | int(11) | **CI_MIN**             | int(11) |
| **institution** (院校)  | varchar(100) | **A_DISAGREE**          | int(11) | **score**              | int(11) |
| **subject** (科目)      | varchar(60)  | **A_NEUTRAL**           | int(11) | **CI_MAX**             | int(11) |
| **level** (学历层次)    | varchar(50)  | **A_AGREE**             | int(11) | **response**  (响应数) | int(11) |
| **question** (问题编号) | varchar(10)  | **A_STRONGLY_AGREE**    | int(11) | **sample**             | int(11) |
| ⬆️ Q01 ... Q11 ...       |              | **A_NA**                | int(11) | **aggregate**          | char(1) |

2. Show the institution and subject where the score is at least 100 for question 15.

```sql
SELECT institution, subject FROM nss
WHERE question='Q15'AND score >= 100
```

4. Show the subject and total number of students who responded to question 22 for each of the subjects '(8) Computer Science' and '(H) Creative Arts and Design'.

```sql
SELECT subject, SUM(response) FROM nss
WHERE question='Q22'
  AND (subject='(8) Computer Science'
  OR subject='(H) Creative Arts and Design')
GROUP BY subject
```

5. Show the subject and total number of students who A_STRONGLY_AGREE to question 22 for each of the subjects '(8) Computer Science' and '(H) Creative Arts and Design'.

```sql
SELECT subject, SUM(response*A_STRONGLY_AGREE)/100  FROM nss
WHERE question='Q22'
  AND (subject='(8) Computer Science'
  OR subject='(H) Creative Arts and Design')
GROUP BY subject
```

6. Show the percentage of students who A_STRONGLY_AGREE to question 22 for the subject '(8) Computer Science' show the same figure for the subject '(H) Creative Arts and Design'.

```sql
SELECT subject, 
  ROUND(SUM(response*A_STRONGLY_AGREE)/SUM(response))  
FROM nss
WHERE question='Q22'
  AND (subject='(8) Computer Science'
  OR subject='(H) Creative Arts and Design')
GROUP BY subject
```

7. Show the average scores for question 'Q22' for each institution that include 'Manchester' in the name.

```sql
SELECT institution, ROUND(SUM(score*response)/SUM(response))
FROM nss
WHERE question='Q22'
  AND institution LIKE '%Manchester%'
GROUP BY institution
```

8. Show the institution, the total sample size and the number of computing students for institutions in Manchester for 'Q01'.

```sql
SELECT institution, SUM(sample),
  SUM(CASE WHEN subject='(8) Computer Science' THEN sample
           ELSE 0 END) AS comp
FROM nss
WHERE question='Q01'
  AND institution LIKE '%Manchester%'
GROUP BY institution 
```



# [9- Window function](https://sqlzoo.net/wiki/Window_functions)

TABLE ge

| yr   | firstName | lastName   | constituency | party                   | votes |
| ---- | --------- | ---------- | ------------ | ----------------------- | ----- |
| 2015 | Ian       | Murray     | S14000024    | Labour                  | 19293 |
| 2015 | Neil      | Hay        | S14000024    | Scottish National Party | 16656 |
| 2015 | Miles     | Briggs     | S14000024    | Conservative            | 8626  |
| 2015 | Phyl      | Meyer      | S14000024    | Green                   | 2090  |
| 2015 | Pramod    | Subbaraman | S14000024    | Liberal Democrat        | 1823  |
|      |           | ...        | ...          |                         |       |

2. Show the party and RANK for constituency S14000024 in 2017. List the output by party

**<font color=red>RANK() 对某一个字段进行排序，并给出排名(数字)，分数相同的排名也相同</font>**

```sql
SELECT party, votes,
       RANK() OVER (ORDER BY votes DESC) as posn  -- 排名列
FROM ge
WHERE constituency = 'S14000024' AND yr = 2017
ORDER BY party
```

3. The 2015 election is a different PARTITION to the 2017 election. We only care about the order of votes for each year.

**<font color=red>PARTITION 对某一个字段进行分区</font>**，之后再在各分区分别进行按 votes 字段RANK()降序排序

```sql
SELECT yr,party, votes,
       RANK() OVER (PARTITION BY yr ORDER BY votes DESC) as posn
FROM ge
WHERE constituency = 'S14000021'
ORDER BY party, yr
```

4. Use PARTITION BY constituency to show the ranking of each party in **Edinburgh** in 2017. Order your results so the winners are shown first, then ordered by constituency.

​      `Edinburgh constituencies are numbered S14000021 to S14000026.`

```sql
SELECT constituency,  party, votes, 
    RANK() OVER (PARTITION BY constituency ORDER BY votes DESC) as posn
FROM ge
WHERE (constituency BETWEEN 'S14000021' AND 'S14000026') AND yr  = 2017 
ORDER BY posn, constituency
```

5. Show the parties that won for each **Edinburgh** constituency in 2017.

```sql
SELECT constituency, party
FROM (
  SELECT constituency, party, votes,
    RANK() OVER (PARTITION BY constituency ORDER BY votes DESC) as posn
  FROM ge
  WHERE yr = 2017 AND 
    constituency BETWEEN 'S14000021' AND 'S14000026') AS a
WHERE posn = 1
```

6. Show how many seats for each party in Scotland in 2017.  —— 统计获胜选区的数量

​       `Scottish constituencies start with 'S'`

```sql
SELECT party, COUNT(*)
FROM (
  SELECT constituency, party, votes,
    RANK() OVER (PARTITION BY constituency ORDER BY votes DESC) as posn
  FROM ge
  WHERE yr = 2017 AND constituency LIKE 'S%') AS a
WHERE posn = 1
GROUP BY party
```



# [9+ COVID 19](https://sqlzoo.net/wiki/Window_LAG)

## TABLE covid

| name  | whn                           | confirmed(累积确诊) | deaths | recovered |
| ----- | ----------------------------- | ------------------- | ------ | --------- |
| Spain | Sun, 01 Mar 2020 00:00:00 GMT | 84                  | 0      | 2         |
| Spain | Mon, 02 Mar 2020 00:00:00 GMT | 120                 | 0      | 2         |
| Spain | Tue, 03 Mar 2020 00:00:00 GMT | 165                 | 1      | 2         |
| Spain | Wed, 04 Mar 2020 00:00:00 GMT | 222                 | 2      | 2         |
| Spain | Thu, 05 Mar 2020 00:00:00 GMT | 259                 | 3      | 2         |

3. The number of confirmed case is *cumulative* - **Show the number of new cases for each day, for Italy, for March.**

**<font color=red>LAG() 获取前一行的数据的数据，或指定前几行</font>**

```sql
SELECT name, DAY(whn), 
   confirmed - LAG(confirmed, 1) OVER (PARTITION BY name ORDER BY whn) AS new_cases
FROM covid
WHERE name = 'Italy'
AND MONTH(whn) = 3 AND YEAR(whn) = 2020
ORDER BY whn
```

4. Show the number of new cases in Italy for each week in 2020 - show Monday only.

**<font color=red>DATE_FORMAT 格式化输出日期</font>**

```sql
SELECT name, DATE_FORMAT(whn,'%Y-%m-%d'), 
  confirmed - LAG(confirmed) OVER (PARTITION BY name ORDER BY whn) AS new_cases
FROM covid
WHERE name = 'Italy'
AND WEEKDAY(whn) = 0 AND YEAR(whn) = 2020
ORDER BY whn
```

5. Show the number of new cases in Italy for each week - show Monday only.

**<font color=red>DATE_ADD 给日期添加指定的时间间隔</font>**

```sql
SELECT tw.name, 
  DATE_FORMAT(tw.whn,'%Y-%m-%d'), 
  tw.confirmed - lw.confirmed
FROM covid tw LEFT JOIN covid lw ON 
  DATE_ADD(lw.whn, INTERVAL 1 WEEK) = tw.whn AND tw.name=lw.name
WHERE tw.name = 'Italy' AND WEEKDAY(tw.whn) = 0
ORDER BY tw.whn
```

6. Add a column to show the ranking for the number of deaths due to COVID.

```sql
SELECT name, 
  confirmed, RANK() OVER (ORDER BY confirmed DESC) rc,
  deaths, RANK() OVER (ORDER BY deaths DESC) rd
FROM covid
WHERE whn = '2020-04-20'
ORDER BY confirmed DESC
```

7. Show the infection rate ranking for each country. Only include countries with a population of at least 10 million. **(rank不符合答案)**

```sql
SELECT world.name,
  ROUND(100000*confirmed/population, 2) AS infection,
  RANK() OVER (ORDER BY infection DESC) AS rank
FROM covid JOIN world ON covid.name = world.name
WHERE whn = '2020-04-20' AND population > 10000000
ORDER BY population DESC
```

8. For each country that has had at least 20000 new cases in a single day, show name of country, the date of the peak number of new cases and the peak value.

```sql
SELECT name, DATE_FORMAT(whn,'%Y-%m-%d') AS date, new_cases
FROM(
  SELECT name, whn, new_cases,
    RANK() OVER (PARTITION BY name ORDER BY new_cases DESC) AS rank
  FROM(
    SELECT name, whn, 
      confirmed - LAG(confirmed, 1) OVER (PARTITION BY name ORDER BY whn) AS new_cases
    FROM covid) T1
  ) T2
WHERE new_cases > 20000 AND rank = 1
```



# [9 Self join](https://sqlzoo.net/wiki/Self_join)

## TABLE Buses 

數據庫有三個表格：

**stops**：`id`, `name` 经停站站名.
**route**：`num` 路线号, `company` 公共汽车公司, `pos` 公交路线第几站, `stop` 经停站id, **This references the stops table**.

3. 列出巴士公司'LRT'的'4'號巴士線的站編號**id** 和 站名**name**

```sql
SELECT id, name 
FROM stops JOIN route ON id = stop
WHERE num = 4 AND company = 'LRT' 
ORDER BY pos
```

4. 以下查詢列出途經 London Road (149) 或 Craiglockhart (53)的巴士線號碼。注意有兩條路線會經過這兩個站兩次。 加入 HAVING 語句來限制只列出這兩條路線。

```sql
SELECT company, num, COUNT(*)
FROM route WHERE stop=149 OR stop=53
GROUP BY company, num
HAVING COUNT(*) = 2
```

5. 執行SELF JOIN，查询从`Craiglockhart` 站点出发，直达 `London Road` 站点的所有公交服务信息。

```sql
-- 无需换乘 → 两个站点在同一条公交线（同num+company）
SELECT a.company, a.num, a.stop, b.stop
FROM route a JOIN route b ON
  (a.company = b.company AND a.num = b.num)
WHERE a.stop = (SELECT id FROM stops 
                WHERE name = 'Craiglockhart') 
  AND b.stop = (SELECT id FROM stops 
                WHERE name = 'London Road') 
```

6. 类似题5

```sql
SELECT a.company, a.num, stopa.name, stopb.name
FROM route a JOIN route b ON
  (a.company=b.company AND a.num=b.num)
  JOIN stops stopa ON (a.stop=stopa.id)
  JOIN stops stopb ON (b.stop=stopb.id)
WHERE stopa.name='Craiglockhart' AND stopb.name='London Road'
```

7. 列出連接115 和 137 ('Haymarket' 和 'Leith') 的公司名和路線號碼。不要重覆。

```sql
SELECT DISTINCT a.company, a.num
FROM route a JOIN route b ON
  (a.company=b.company AND a.num=b.num)
WHERE a.stop = 115 AND b.stop = 137
```

8. 列出連接車站 **stops** 'Craiglockhart' 到 'Tollcross' 的公司名和路線號碼。

```sql
SELECT a.company, a.num
FROM route a JOIN route b ON
  (a.company=b.company AND a.num=b.num)
  JOIN stops stopa ON stopa.id = a.stop
  JOIN stops stopb ON stopb.id = b.stop
WHERE stopa.name = 'Craiglockhart' AND stopb.name = 'Tollcross'
```

9. 不重覆列出可以由 'Craiglockhart' 乘一程車到達的站 **stops**，包括'Craiglockhart'本身。 列出站名，公司名和路線號碼。

```sql
SELECT DISTINCT stopb.name, b.company, b.num
FROM route a JOIN route b ON
  (a.company=b.company AND a.num=b.num)
  JOIN stops stopa ON stopa.id = a.stop
  JOIN stops stopb ON stopb.id = b.stop
WHERE stopa.name = 'Craiglockhart'
```

10. 查找**需要换乘两次公交车**，可以从 `Craiglockhart`（起点站）前往 `Lochend`（终点站）的所有出行路线。返回：第一趟公交车的 num, company; 换乘站点的 name;  第二趟公交车的 num, company。

```sql
SELECT a.num, a.company, stopb.name, c.num, c.company
FROM route a 
  JOIN route b ON (a.company = b.company AND a.num = b.num)
  JOIN route c ON (b.stop = c.stop)
  JOIN route d ON (c.company = d.company AND c.num = d.num)
  JOIN stops stopa ON stopa.id = a.stop
  JOIN stops stopb ON stopb.id = b.stop
  JOIN stops stopd ON stopd.id = d.stop
WHERE stopa.name = 'Craiglockhart' AND stopd.name = 'Lochend'
ORDER BY a.num, stopb.name, c.num
```

## [Self join Quiz](https://sqlzoo.net/wiki/Self_join_Quiz)

# [10 Tutorial Quizzes](https://sqlzoo.net/wiki/Tutorial_Quizzes)

