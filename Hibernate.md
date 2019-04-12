http://docs.jboss.org/hibernate/orm/5.4/userguide/html_single/Hibernate_User_Guide.html#sql-dto-query
read only的数据，比如说是report，最好不要用hibernate的PO，因为这样hibernate会持续监控.<br/>
Native sql<br/>
1.addScalar提升性能<br/>
2.游离态/持久态  回写 没有ORM不能save
3.left join 驱动表的概念（静态数据分析，没有分析就不会执行）