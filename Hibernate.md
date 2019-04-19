http://docs.jboss.org/hibernate/orm/5.4/userguide/html_single/Hibernate_User_Guide.html#sql-dto-query
read only的数据，比如说是report，最好不要用hibernate的PO，因为这样hibernate会持续监控.<br/>
Native sql<br/>
**1.addScalar**<br/>
```mysql
session.createSQLQuery("select * from student").list();  
session.createSQLQuery("select id,name,age from student").list();  
```
` 它们都将返回一个Object数组组成的List，数组每个元素都是student表的一个字段值。Hibernate会使用ResultSetMetadata来判定返回的标量值的实际顺序和类型。<br/>
但是在JDBC中过多的使用ResultSetMetadata会降低程序的性能。所以为了过多的避免使用ResultSetMetadata或者为了指定更加明确的返回值类型，我们可以使用addScalar()方法：
`
```mysql
session.createSQLQuery("select * from person_inf")  
  
.addScalar("name",StandardBasicTypes.STRING)  
  
.addScalar("age",StandardBasicTypes.INT)  
  
.list();  
```
`
   它仍然会返回Object数组,但是此时不再使用ResultSetMetdata,而是明确的将name和age按照String和int类型从resultset中取出。同时，也指明了就算query是使用*来查询的，可能获得超过列出的这三个字段，也仅仅会返回这三个字段。
   如果仅仅只需要选出某个字段的值，而不需要明确指定该字段的数据类型，则可以使用addScalar(String columnAlias)。
`
* 提高性能
* 指定要返回哪几个字段，为指定的不返回（主要用于select *查询全部）
* 也可指定返回字段的具体类型<br/>
2.游离态/持久态  回写 没有ORM不能save
3.left join 驱动表的概念（静态数据分析，没有分析就不会执行）