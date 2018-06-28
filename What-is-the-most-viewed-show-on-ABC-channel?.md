`Select d.tvshow, sum(d.viewers) as summary from(select a.tvshow, a.viewers from join2_gennum_a a union all select b.tvshow, b.viewers from join2_gennum_b b union all select c.tvshow, c.viewers from join2_gennum_c c ) d`
`inner join  (select a.tvshow, a.channel from join2_genchan_a a  union all select b.tvshow, b.channel from join2_genchan_b b union all select c.tvshow, c.channel from join2_genchan_c c) tv `
`on d.tvshow = tv.tvshow `
`where tv.channel = 'ABC'`
`group by d.tvshow`
`order by  summary desc`

# Hourly_Talking	108163