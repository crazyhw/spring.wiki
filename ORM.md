# 什么是orm
 ORM，即Object-Relational Mapping（对象关系映射），它的作用是在关系型数据库和业务实体对象之间作一个映射，这样，我们在具体的操作业务对

 **就不需要再去和复杂的SQL语句打交道，只需简单的操作对象的属性和方法。**
## 常用的ORM框架

  1.  Hibernate全自动需要些hql语句

  2.  iBATIS半自动自己写sql语句,可操作性强,小巧

  3. EclipseLink 一个可扩展的支持JPA的ORM框架，供强大的缓存功能，缓存支持集群。

  4.  Apache OJB等等象的时候，
### jpa orm 之间的关系
* ORM 是思想，

*    JPA是一种规范，参考ORM这种思想，再用java语法做出来的规范，就是接口

*    而hibernate就是ORM的一种实现者 
####    什么是spring data jpa？

spirng data jpa是spring提供的一套简化JPA开发的框架，按照约定好的【方法命名规则】写dao层接口，就可以在不写接口实现的情况下，实现对数据库的访问和操作。同时提供了很多除了CRUD之外的功能，如分页、排序、复杂查询等等。