`Select d.tvshow, sum(d.viewers) from(select a.tvshow, a.viewers from join2_gennum_a a union all select b.tvshow, b.viewers from join2_gennum_b b union all select c.tvshow, c.viewers from join2_gennum_c c ) d`
`inner join  (select a.tvshow, a.channel from join2_genchan_a a  union all select b.tvshow, b.channel from join2_genchan_b b union all select c.tvshow, c.channel from join2_genchan_c c) tv `
`on d.tvshow = tv.tvshow `
`where tv.channel = 'ABC' group by d.tvshow;`
Job 1: Map: 1  Reduce: 1   Cumulative CPU: 1.77 sec   HDFS Read: 1113 HDFS Write: 370 SUCCESS
Total MapReduce CPU Time Spent: 10 seconds 540 msec
OK
Almost_Games	49237
Almost_News	46592
Almost_Show	50202
Baked_Games	51604
Baked_News	47211
Cold_News	47924
Cold_Sports	52005
Dumb_Show	53824
Dumb_Talking	103894
Hot_Games	50228
Hot_Show	54378
Hourly_Cooking	54208
Hourly_Show	48283
Hourly_Talking	108163
Loud_Games	49482
Loud_Show	50820
PostModern_Games	50644
PostModern_News	50021
Surreal_News	50420
Surreal_Sports	46834
Time taken: 58.28 seconds

