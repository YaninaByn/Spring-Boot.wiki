https://github.com/camille0912/mysql/wiki/create-procedure

### 一：配置文件
**1. 如何配置** <br/>
windows: my.ini文件<br/>
Linux: /etc/my.cnf文件<br/>
**2. 配置内容** <br/>
* 二进制日志log-bin<br/>
`log-bin=D:/schoolProjrct/document/mysql-5.7.21-winx64/data/mysqlbin`<br/>
主要作用：主从复制<br/>
* 错误日志log-error<br/>
默认是关闭的，记录严重的警告和错误信息，每次启动和关闭的详细信息等<br/>
`log-err=D:/schoolProjrct/document/mysql-5.7.21-winx64/data/mysqlerr`<br/>
* 查询日志log<br/>
默认是关闭，记录查询的sql语句（慢查询日志假设只要查询超过5s就属于），如果开启会降低mysql的整体性能，=因为记录日志也需要消耗系统的性能<br/>
**3. 数据文件** <br/>
* 路径 <br/>
windows: D:/schoolProjrct/document/mysql-5.7.21-winx64/data<br/>
Linux: 默认路径：/var/lib/mysql<br/>
* frm文件<br/>
存放表结构， 导出建表语句等<br/>
* myd文件<br/>
存放表数据<br/>
* myi文件<br/>
存放表索引<br/>
### 二：索引优化
**1. 性能下降sql慢(执行时间长，等待时间长)** <br/>
* 查询语句写的烂
* 索引失效(单值.复值)
* 关联查询太多join(设计缺陷或不得已)
* 服务器调优及各个参数设置(缓冲.线程数等)<br/>
**2.常见通用的join查询**
* SQL执行顺序<br/>
手写：
```sql
select distinct 
    <select_list>
from
    <left_table><join_type>
join <right_table> on <join_condition>
where
    <where_condition>
group by
    <group_by_list>
having
    <having_condition>
order by
    <order_by_condition>
limit <limit_number>
```
机读：<br/>
```sql
from <left_table>
on <join_condition><join_type> 
join <right_table>
where <where_condition>
group by <group_by_list>
having <having_condition>
select
distinct <select_list>
order_by <order_by_condition>
limit <limit_number>
```
**3. 索引**
`索引是数据结构，帮助Mysql高效获得数据的数据结构，排好序的快速查找数据结构，在数据之外，数据库系统还维护着满足特定查找算法的数据结构，这些数据结构以某种方式引用（指向）数据，这样可以在这些数据结构上实现高级算法，这种数据结构就是索引`



