
# 谁至少连续 3 天参加活动？

```
WITH tbb as ( 
  select 
      name,
      joindate,
      row_number() over(partition by name order by joindate),
      joindate - row_number() over(partition by name order by joindate)::int grp
  from event
)
SELECT 
 DISTINCT name
FROM tbb
GROUP BY name,grp
HAVING COUNT(*) >= 3
```

# 列出每个人连续就诊时间最长的行

```
WITH tbb as (
  select 
      name,
      joindate,
      row_number() over(partition by name order by joindate),
      joindate - row_number() over(partition by name order by joindate)::int grp
  from event
),
count_stats AS ( 
  select 
    *,
    COUNT(*) over(partition by name,grp order by joindate rows BETWEEN unbounded preceding and unbounded following) cnt
  from tbb 
),
longest_streak AS (
  SELECT name, max(cnt) max_cnt
  FROM count_stats
  GROUP BY name
)
SELECT * From count_stats cs join longest_streak ls on cs.name = ls.name and cs.cnt = ls.max_cnt
```

# 无 tabibitosan，硬编码窗口大小

```
SELECT 
name,
    joindate,
    joindate-'2020-01-01' for_making_range_work,
    COUNT(*) over(partition by name order by joindate-'2020-01-01' range between 2 preceding and current row)
FROM event
```
