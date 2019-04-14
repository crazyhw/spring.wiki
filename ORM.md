# 什么是orm
 ORM，即Object-Relational Mapping（对象关系映射），它的作用是在关系型数据库和业务实体对象之间作一个映射，这样，我们在具体的操作业务对

 **就不需要再去和复杂的SQL语句打交道，只需简单的操作对象的属性和方法。**
## 常用的ORM框架

  1.  Hibernate会自动需要些sql语句

  2.  iBATIS半自动自己写sql语句,可操作性强,小巧

  3. EclipseLink 一个可扩展的支持JPA的ORM框架，供强大的缓存功能，缓存支持集群。

  4.  Apache OJB等等象的时候，
### jpa orm 之间的关系
* ORM 是思想，

*    JPA是一种规范，参考ORM这种思想，再用java语法做出来的规范，就是接口

*    而hibernate就是ORM的一种实现者 
####    什么是spring data jpa？

spirng data jpa是spring提供的一套简化JPA开发的框架，按照约定好的【方法命名规则】写dao层接口，就可以在不写接口实现的情况下，实现对数据库的访问和操作。同时提供了很多除了CRUD之外的功能，如分页、排序、复杂查询等等。
### 在maven工程下ibernate的一般步骤：
1. 引入相关架包
2. 创建映射实体
3. 创建映射文件
4. 创建hibernate的配置文件
5. 创建工厂管理对象
### 
1. 在使用Hibernate执行持久化操作前，需要得到一个Session对象。有了Session对象，就可以以面向对象的方式保存、获取、更新和删除对象。
 
2. Configuration config=new Configuration().configure();
   SessionFactory sessionFactory=config.buildSessionFactory();//通过config创建sessionFactory的实例
 
默认加载classpath下面hibernate.cfg.xml文件,也可以指定为某个文件 的 时候Hibernate会自动在当前的CLASSPATH中搜寻 

hibernate.cfg.xml文件并将其读取到内存作为后继操作的基础配置。

3.SessionFactory 负责创建Session的实例。我们可以通过Configuation实例创建SessionFactory；

 这里用到了一个设计模式――工厂模式，用户程序从工厂类SessionFactory中取得Session的实例。
 
 Configuration 实例config 会根据当前的配置信息，构造SessionFactory实例并返回。SessionFactory一旦构建完毕，即被赋予特定的配置信
 
 息。也就是说，之后config的任何变更将不会影响到已经创建的SessionFactory实例（SessionFactory）。如果需要使用基于改动后的config实例
 
的SessionFactory，需要从config重新构建一个SessionFactory实例。

4.Session的实例化。

 Session 是持久层操作的基础，相当于JDBC中的Connnection。Session session=sessionFactory.openSession();       //获得session

 这一步之后，我们就可以调用Session所提供的save，find，flush等方法完成持久化操作.
### 例
1. 将要修改的数据从数据库读出，赋值给表对应的持久化类

 Query query = session.createQuery("from User as u where list = query.list();
 User usr = (User)list.get(0);

2. 对得到的持久化对象进行修改
 usr.setUsername("Look");

3. 启动事务管理
   Transaction ts = session.beginTransaction();创建事务管理对象

4. 将赋值后的持久化对象提交给session
  session.save(usr);
5. 结束事务管理并向数据库提交
 ts.commit();
