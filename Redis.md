
[ 一：具体操作](#%E4%B8%80%E5%85%B7%E4%BD%93%E6%93%8D%E4%BD%9C)
### 背景：<br/>
Mysql: 数据以文件格式存储在硬盘里面.mysql是运行在硬盘里面的，运行速度第一CPU，第二内存，第三硬盘，若想加快速度可以将数据加载到内存里面<br/>
`那么什么是资源的一个瓶颈？ 数据库资源`
### Redis:(端口号6379)
内存高速缓存数据库.可持久化，减轻数据库的负载（内存断电数据丢失，但是redis一边运行将数据从内存保存到硬盘里面）<br/>
缓存: 数据缓存（京东手机购买页面），页面缓存（smarty 新闻页面)<br/>
Redis和memcache区别<br/>  
1. Redis不仅仅支持String K/V类型的数据格式，还支持list，set，sorted set，hash数据结构存储.
1. Redis支持master - slave(主从)模式应用.
1. 支持数据的持久化，可以将数据从内存保持到磁盘里.
1. Redis单个value的最大限制是1GB，memcache最大限制只能存1MB.
### 一：具体操作<br/>
**1. Key的操作**<br/>
 * key的命名，除了"\n"和空格不能作为名字的组成部分之外，其他的都可以,命名格式最好使用object-type : id : field.<br/>
 * key是存储在redis内存的一个变量名，不能太长，占内存，查询速度慢<br/>
 * 不能太短，影响可读性，如u:1000:pwd就不如user:1000:password可读性高.
**指令**：<br>
```redis
1.exists key                     测试Key是否存在
2.del key1 key2 key3 ....keyN    删除N个key
3.type key                       返回给定key的value类型
4.keys pattern                   返回指定模式的所有key(pattern正则 keys * 返回所有的keys)
5.rename oldkey newkey           修改名字
6.dbsize                         返回本数据库里面key的数量
7.expires key seconds            指定key的过期时间
8.ttl key                        检测key的剩余时间秒数
9.select db-index                选择那个数据库(0-15)16个数据库最多在redis.conf里面的databases 16配置
10. move key db-index            将当前key移动到指定标号的数据库
11. flushdb                      将本db里面所有的key都删除
12. flushall                     将所有数据库的key都给删除
```
**2. String类型的操作**<br/>
* String类型是最基本的数据类型，可以包含任何数据，包括jpg图片或者序列化对象.<br/>
* 单个value值的上限是1G
* 如果只用String类型，redis可以被看成加上持久化特性的memcache
```redis
1. set key value                        设置key对应值为String类型的value
2. mset key1 value1 ...keyN valueN      设置N个key value值
3. mget key1 ....keyN                   得到N个key的value值
4. incr key                             对key值就行i++操作，并返回++之后的值
5. decr key                             对key值就行i--操作，并返回--之后的值
6. incrby key integer                   对key值进行+integer操作
7. decrby key integer                   对key值进行-integer操作
8. append key value                     对key进行追加value
9. substr key start end                 取子字符串
```  
**3.  List数据类型** <br/>
* List其实就是一个双向链表，通过push,pop在链表的表头或表尾插入数据删除元素，所以既可以当成栈(上进上出)又可以当成队列(上进下去).<br/>
`应用场景：类似于每次取访问系统的最新的5个用户，不用select * from user order by lastlogindate limit 5`<br/>
```redis
1. lpush key value                         往key对应的list的表头插入元素
2. rpop key                                从list的尾部进行删除元素，并且返回这个删除的元素
3. lrange key start end                    从list里面提取指定范围的list
4. llen key                                返回list的长度
5. ltrim key start end                     截取list，保留指定区间的数据
6. rpush key value                         往key的尾部插入元素
7. lpop  key value                         从list的头部删除元素 
```
**4. Set数据类型** <br/>
* set是String类型的无序集合，每个元素不能重复
* set可以包含最多（2的32-1）个元素
* 除了基本的增加删除操作之外，还有集合里面的交集，并集，和差集操作(比如QQ你和某某有几个共同好友功能)
```redis
1. sadd key value                            将值add到set类型的key中
2. sinter key1 key2 ... keyN                 返回给定key的交集
3. sunion key1 key  ... keyN                 返回给定key的并集
4. sdiff key1 key2  ... keyN                 返回指定key的差集(和顺序有关，只会返回key1的值)
5. smembers key                              返回set集合的所有元素，结果是无序的
6. sismember key member                      判断该元素是不是这个集合里面的
7. scard key                                 返回set元素的个数
9. smove p1 p2 member                        将member从p1里面移动到P2里面
10. srem key member[member]                  将member从指定key中移走
```
**5. Sort Set 排序集合类型** <br/>
* 和Set一样sort set也是String类型的集合
* 不同的是每一个元素都会关联一个权值
* 根据权值可以有序的获取集合里面的元素<br/>
`应用场景：获取最火的热门帖子的点击量前3的帖子：select * from message order by backnum limit 5`(上亿条信息都要受影响，加索引浪费资源)
```redis
1.zadd key score member                        添加元素到集合，如果元素在集合存在则更新score的值
2.zrevrange key start end                      按照权值由高到低进行排列，获得元素值的信息
3.zrange key start end                         按照权值由低到高进行排列，获得元素值的信息
4.zremrangebyrank min max                      删除集合中排名在指定范围的元素，权值由小到大进行排序
5.zrank key member                             返回下标，按照权值由小到大的排序， member是值
6.zrevrank key member                          返回下标，按照权值由大到小的顺序就行排列
7.zcard key                                    计算集合里面集合的数目
8.zscord key element                           返回指定值的权值
9.zrem key member                              删除指定值的数据
10.zincrby key incr member                     按照增量是incr的值去增长指定值的权值的值                      
```
`<color=:red关于重复元素：set 没有/sort set没有/list链表 有`
### 二. 持久化
1.snap shotting(快照持久化)<br/>
默认开启，一次性将所有数据进行备份，如果数据量大不适合频繁进行该持久化操作<br/>
```redis
save 900 1  //900秒超过1Key被修改(增删改)，开启快照保存
save 300 10
save 60  10000
bgsave(手动持久化)
```
2. append only file (AOF持久化)<br/>
`本质把用户的每一个写指令都备份到文件中，还原数据时执行指令`
默认不开启，一旦开启会清空redis内部的数据，所以如果想开启，要在刚开始时就开启.<br/>
aof追究持久化频率
```redis
appendfsync always  //服务器一直监听，性能最低
appendfsync everysec //性能和持久化持中考虑
appendfsync no  //根据服务性能考虑
```
2.1给aof配份文件appendonly.aof做优化压缩处理<br/> 
`之前10个incr num将备份十次，但是10个incr num等于一个set num 10`
```redis
./redis-cli bgrewirteaof
```
三.redis 主从服务器
slaveof ip

