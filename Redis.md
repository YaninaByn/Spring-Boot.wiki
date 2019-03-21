### 背景：<br/>
Mysql: 数据以文件格式存储在硬盘里面.mysql是运行在硬盘里面的，运行速度第一CPU，第二内存，第三硬盘，若想加快速度可以将数据加载到内存里面<br/>
`那么什么是资源的一个瓶颈？ 数据库资源`
### Redis:
内存高速缓存数据库.可持久化，减轻数据库的负载（内存断电数据丢失，但是redis一边运行将数据从内存保存到硬盘里面）<br/>
缓存: 数据缓存（京东手机购买页面），页面缓存（smarty 新闻页面)<br/>
Redis和memcache区别<br/>  
1. Redis不仅仅支持String K/V类型的数据格式，还支持list，set，sorted set，hash数据结构存储.
1. Redis支持master - slave(主从)模式应用.
1. 支持数据的持久化，可以将数据从内存保持到磁盘里.
1. Redis单个value的最大限制是1GB，memcache最大限制只能存1MB.



