**What is the total number of viewers for shows on ABC? **
Overall
_Select sum(d.viewers) from(select a.tvshow, a.viewers from join2_gennum_a a union all select b.tvshow, b.viewers from join2_gennum_b b union all select c.tvshow, c.viewers from join2_gennum_c c ) d_
_inner join  (select a.tvshow, a.channel from join2_genchan_a a  union all select b.tvshow, b.channel from join2_genchan_b b union all select c.tvshow, c.channel from join2_genchan_c c) tv _
_on d.tvshow = tv.tvshow _
_where tv.channel = 'ABC';_

Job 0: Map: 6  Reduce: 1   Cumulative CPU: 8.89 sec   HDFS Read: 114495 HDFS Write: 117 SUCCESS
Job 1: Map: 1  Reduce: 1   Cumulative CPU: 1.75 sec   HDFS Read: 484 HDFS Write: 8 SUCCESS
Total MapReduce CPU Time Spent: 10 seconds 640 msec
OK
**# ### 1,115,974**
Time taken: 54.462 seconds

**What is the total number of viewers for shows on ABC? **
**Broken dy by show**
--Broken down by show
_Select d.tvshow, sum(d.viewers) from(select a.tvshow, a.viewers from join2_gennum_a a union all select b.tvshow, b.viewers from join2_gennum_b b union all select c.tvshow, c.viewers from join2_gennum_c c ) d_
_inner join  (select a.tvshow, a.channel from join2_genchan_a a  union all select b.tvshow, b.channel from join2_genchan_b b union all select c.tvshow, c.channel from join2_genchan_c c) tv _
_on d.tvshow = tv.tvshow _
_where tv.channel = 'ABC'_



