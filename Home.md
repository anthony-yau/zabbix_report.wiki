select a.`周数`,a.`组名`,a.`IP地址`,m.`用途`,a.`CPU平均利用率`,a.`CPU最大利用率`,b.`内存平均利用率`,b.`内存最大利用率`,d.`TCP平均连接数`,d.`TCP最大连接数`,e.`data分区使用率`,f.`根分区使用率`,i.`C盘使用率`,g.`D盘使用率`,h.`E盘使用率`
from ((select i.`周数`,i.`组名`,i.`IP地址`,
round(avg(i.`CPU_user平均利用率`+j.`CPU_system平均利用率`+k.`CPU_iowait平均利用率`+l.`CPU_softirq平均利用率`),2) as CPU平均利用率,
round(avg(i.`CPU_user最大利用率`+j.`CPU_system最大利用率`+k.`CPU_iowait最大利用率`+l.`CPU_softirq最大利用率`),2) as CPU最大利用率
from (
(SELECT
  CONCAT('第',WEEK(from_unixtime(hi.clock, '%Y-%m-%d'))-1,'周') AS 周数,
	g.name AS 组名,
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS CPU_user平均利用率,
	round(max(hi.value_max), 2) AS CPU_user最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ IN (
 'system.cpu.util[,user]'
)
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
	'Linux-搜索引擎',
  'Linux-缓存与图片'
)
GROUP BY 
h.HOST
) as i,
(SELECT
  CONCAT('第',WEEK(from_unixtime(hi.clock, '%Y-%m-%d'))-1,'周') AS 周数,
	g.name AS 组名,
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS CPU_system平均利用率,
	round(max(hi.value_max), 2) AS CPU_system最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ IN (
 'system.cpu.util[,system]'
)
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
	'Linux-搜索引擎',
  'Linux-缓存与图片'
)
GROUP BY 
h.HOST
) as j,
(SELECT
  CONCAT('第',WEEK(from_unixtime(hi.clock, '%Y-%m-%d'))-1,'周') AS 周数,
	g.name AS 组名,
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS CPU_iowait平均利用率,
	round(max(hi.value_max), 2) AS CPU_iowait最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ IN (
 'system.cpu.util[,iowait]'
)
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
	'Linux-搜索引擎',
  'Linux-缓存与图片'
)
GROUP BY 
h.HOST
) as k,
(SELECT
  CONCAT('第',WEEK(from_unixtime(hi.clock, '%Y-%m-%d'))-1,'周') AS 周数,
	g.name AS 组名,
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS CPU_softirq平均利用率,
	round(max(hi.value_max), 2) AS CPU_softirq最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ IN (
 'system.cpu.util[,softirq]'
)
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
	'Linux-搜索引擎',
  'Linux-缓存与图片'
)
GROUP BY 
h.HOST
) as l)
GROUP BY 
`IP地址`
)
UNION ALL
(SELECT
  CONCAT('第',WEEK(from_unixtime(hi.clock, '%Y-%m-%d'))-1,'周') AS 周数,
	g.name AS 组名,
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS CPU平均利用率,
	round(max(hi.value_max), 2) AS CPU最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ IN (
		'system.cpu.util[,system,avg5]'
	)
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
)
GROUP BY
	h.HOST
)) as a JOIN (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS 内存平均利用率,
	round(max(hi.value_max), 2) AS 内存最大利用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vm.memory.size[pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
	'Linux-搜索引擎',
  'Linux-缓存与图片',
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
)
GROUP BY
	h.HOST) as b
ON a.`IP地址`=b.`IP地址`
join (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS TCP平均连接数,
	round(max(hi.value_max), 2) AS TCP最大连接数
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends_uint hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'tcp.conn' 
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
  'Linux-缓存与图片',
	'Linux-搜索引擎'
)
GROUP BY
	h.HOST 
union all
SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS TCP平均连接数,
	round(max(hi.value_max), 2) AS TCP最大连接数
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'perf_counter["\\TCPv4\\Connections Established"]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
)
GROUP BY
	h.HOST) as d 
on a.`IP地址`=d.`IP地址`
left JOIN (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS data分区使用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vfs.fs.size[/data,pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
  'Linux-缓存与图片',
	'Linux-搜索引擎'
)
GROUP BY
	h.HOST) as e
on a.`IP地址`=e.`IP地址`
left JOIN (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS 根分区使用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vfs.fs.size[/,pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Linux-数据库服务器',
	'Linux-负载均衡',
	'Linux-Mongodb',
  'Linux-缓存与图片',
	'Linux-搜索引擎'
)
GROUP BY
	h.HOST) as f
on a.`IP地址`=f.`IP地址`
left JOIN (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS C盘使用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vfs.fs.size[C:,pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
)
GROUP BY
	h.HOST) as i
on a.`IP地址`=i.`IP地址`
left JOIN (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS D盘使用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vfs.fs.size[D:,pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
	
)
GROUP BY
	h.HOST) as g
on a.`IP地址`=g.`IP地址`
left join (SELECT
	h.host AS IP地址,
	round(avg(hi.value_avg), 2) AS E盘使用率
FROM
	hosts_groups hg
JOIN groups g ON g.groupid = hg.groupid
JOIN items i ON hg.hostid = i.hostid
JOIN hosts h ON h.hostid = i.hostid
JOIN trends hi ON i.itemid = hi.itemid
WHERE
	i.key_ = 'vfs.fs.size[E:,pused]'
AND hi.clock >= UNIX_TIMESTAMP(DATE_FORMAT((DATE_ADD(now(),INTERVAL -7 DAY)),'%Y%m%d'))
AND hi.clock < UNIX_TIMESTAMP(DATE_FORMAT(now(),'%Y%m%d'))
AND g. NAME IN (
	'Windows-WEB服务器',
	'Windows-数据库服务器',
	'Windows-项目WEB'
)
GROUP BY
	h.HOST) as h
on a.`IP地址`=h.`IP地址`
LEFT JOIN ( SELECT ip,`usage` AS 用途
from machine_info
) as m
on a.`IP地址`=m.ip
ORDER BY a.`组名`,a.`IP地址`;