作者：moocbaby
日期：2019-2-18
标签：pgbouncer

-----------------------------------
原文出处：
德哥博客：
https://github.com/digoal/blog/blob/master/201005/20100511_03.md

postgresql连接池参数，建议是300左右，想必oracle 的确很小。pgbouncer是一个很好的利器。德哥总结如下：

pgbouncer是一个轻量级的连接池，效率高。有效解决了高并发(上下文切换或锁冲突)，短连接(连接开销)场景的性能问题。

建议用户活跃连接超过PostgreSQL实例实际CPU核数20倍(经验值，如果是select only业务，可以更多一些)时，使用pgbouncer缓解压力。配置连接池个数时，建议PB到PG的连接数为数据库实际CPU核数的2~4倍。

对于长事务用户，可以单独配置其POOL（使用pgbouncer database alias配置，防止长事务，短事务连接干扰）

目前pgbouncer的弊端：由于pgbouncer使用单进程模式，一个pgbouncer服务本身最多只能使用1核(本文测试可以看出，pgbouncer本身能处理的流量约5万qps)。要解决这个弊端，可以使用多个pgbouncer服务(再使用slb/lvs对pgbouncer做一下负载均衡)，或者可以使用数据库内核层面的连接池例如：
《阿里云 RDS PostgreSQL 高并发特性 vs 社区版本 (1.6万并发: 3倍吞吐，240倍响应速度)》

《PostgresPro buildin pool(内置连接池)版本 原理与测试》

附件：
Pgbouncer 源码
https://pgbouncer.github.io/downloads/


纸上得来终觉浅，绝知此事要躬行。
