## 什么是事务管理机制事务
事务是访问数据库的一个操作序列，数据库应用系统通过事务集来完成对数据库的存取。事务的正确执行使得数据库从一种状态转换为另一种状态。可以

“用一荣俱荣一损俱损” 简要概括事务必须服从ISO/IEC所制定的ACID原则。ACID是原子性（atomicity）、一致性（consistency）、隔离性

（isolation）、持久性（durability）的

缩写，这四种状态的意思是：

* 原子性（Atomicity）：事务是一个原子操作，由一系列动作组成。**事务的原子性确保动作要么全部完成，要么完全不起作用。**

* 一致性（Consistency）：一旦事务完成（不管成功还是失败），**系统必须确保它所建模的业务处于一致的状态，而不会是部分完成部分失败。在现实的数据不应该被破坏。**

* 隔离性（Isolation）：可能有许多事务会同时处理相同的数据，**因此每个事务都应该与其他事务隔离开来，防止数据损坏**

* 持久性（Durability）：一旦事务完成，无论发生什么系统错误，它的结果都不应该受到影响，这样就能从任何系统崩溃中恢复过来。通常情况下，

事务的结果被写到持久化存储器中。

### 什么是spring事务隔离机制
事务A和事务B操纵的是同一个资源，事务A有若干个子事务，事务B也有若干个子事务，**事务A和事务B在并发的情况下，会出现各种各样的问题。"各种

各样的问题"，总结一下主要就是五种：第一类丢失更新、第二类丢失更新、脏读、不可重复读、幻读。五种之中，第一类丢失更新、第二类丢失更新不

重要**因此当某一个事务访问某一个资源时就需对该资源加锁，但程序开发者自己加锁太麻烦所以spring提供了事务隔离机制，它会自动分析sql语句


但是像Spring会提供给用户5种，来看一下：

1.DEFAULT

默认隔离级别，每种数据库支持的事务隔离级别不一样，如果Spring配置事务时将isolation设置为这个值的话，那么将使用底层数据库的默认事务隔

离级别。顺便说一句，如果使用的MySQL，可以使用"select @@tx_isolation"来查看默认的事务隔离级别

2.READ_UNCOMMITTED

**读未提交，即能够读取到没有被提交的数据**，所以很明显这个级别的隔离机制无法解决脏读、不可重复读、幻读中的任何一种，因此很少使用

3.READ_COMMITED

**读已提交，即能够读到那些已经提交的数据，自然能够防止脏读，但是无法限制不可重复读和幻读**

4.REPEATABLE_READ

**重复读取，即在数据读出来之后加锁，类似"select * from XXX for update"** **明确数据读取出来就是为了更新用的，所以要加一把锁，防止别

人修改它** REPEATABLE_READ的意思也类似，读取了一条数据，这个事务不结束，别的事务就不可以改这条记录，**这样就解决了脏读、不可重复读

的问题，但是幻读的问题还是无法解决**

5、SERLALIZABLE

串行化，最高的事务隔离级别，**不管多少事务，挨个运行完一个事务的所有子事务之后才可以执行另外一个事务里面的所有子事务，这样就解决了脏

读、不可重复读和幻读的问题了**



### 什么是springs事务管理器

**Spring并不直接管理事务，而是提供了多种事务管理器，他们将事务管理的职责委托给Hibernate或者JTA等持久化机制所提供的相关平台框架的事务

来实现** Spring事务管理器的接口是org.springframework.transaction.PlatformTransactionManager，通过这个接口，Spring为各个平台如

JDBC、Hibernate等都提供了对应的事务管理器，但是具体的实现就是各个平台自己的事情了。此接口的内容如下：


## spring 事务管理配置的三种方式
在 Spring 中通常可以通过以下三种方式来实现对事务的管理： 
1.使用 Spring 的事务代理工厂管理事务 
```
<?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xmlns:context="http://www.springframework.org/schema/context" xsi:schemaLocation="
         http://www.springframework.org/schema/beans 
         http://www.springframework.org/schema/beans/spring-beans.xsd
         http://www.springframework.org/schema/context 
         http://www.springframework.org/schema/context/spring-context.xsd">
      <!-- 注册JDBC属性文件 -->
     <context:property-placeholder location="classpath:jdbc.properties"/>
        <!-- 注册数据源：jdbc -->
     <bean id="myDataSource" class="db.proties">
         <property name="driverClass" value="${jdbc.driverClass}" />
         <property name="jdbcUrl" value="${jdbc.url}" />
         <property name="user" value="${jdbc.user}" />
         <property name="password" value="${jdbc.password}" />
     </bean>
   
    
    <!-- 注册Dao -->
    <bean id="accountDao" class="com.tongji.dao.AccountDaoImpl">
        <property name="dataSource" ref="myDataSource"/>     </bean>
     <bean id="stockDao" class="com.tongji.dao.StockDaoImpl">
        <property name="dataSource" ref="myDataSource"/>
     </bean>

     <!-- 注册Service -->
    <bean id="stockService" class="com.tongji.service.StockProcessServiceImpl">
       <property name="accountDao" ref="accountDao"/>
        <property name="stockDao" ref="stockDao"/>
     </bean>    
   </beans>

  <!-- 事务 -->
     <!-- 注册事务管理器 -->
    <bean id="myTxManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
         <property name="dataSource" ref="myDataSource"/>
    </bean>
    <!-- 生成事务代理 -->
    <bean id="stockServiceProxy" class="org.springframework.transaction.interceptor.TransactionProxyFactoryBean">
         <property name="transactionManager" ref="myTxManager"/>
         <property name="target" ref="stockService"/>
          <property name="transactionAttributes">
          <props>
          <prop key="open*">ISOLATION_DEFAULT,PROPAGATION_REQUIRED</prop>  <!--需要管理的方法-->
           <prop key="buyStock">ISOLATION_DEFAULT,PROPAGATION_REQUIRED,-StockException</prop>
          </props>
         </property>
     </bean>
 </beans>
``` 

2.使用 Spring 的事务注解管理事务 
**通过@Transactional 注解方式，也可将事务织入到相应方法中。而使用注解方式，只需在配置文件中加入一个 tx 标签**，以告诉 spring 使解来

完成事务的织入。该标签只需指定一个属性，事务管理器。
<!-- 注册事务管理器 -->
```


<?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:context="http://www.springframework.org/schema/context"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xmlns:tx="http://www.springframework.org/schema/tx" 
         xsi:schemaLocation="
         http://www.springframework.org/schema/beans 
         http://www.springframework.org/schema/beans/spring-beans.xsd
         http://www.springframework.org/schema/context 
         http://www.springframework.org/schema/context/spring-context.xsd
         <!-- -->
         http://www.springframework.org/schema/tx 
         http://www.springframework.org/schema/tx/spring-tx.xsd
         http://www.springframework.org/schema/aop 
         http://www.springframework.org/schema/aop/spring-aop.xsd">
    <bean id="myTxManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="myDataSource"/>
    </bean>
     <!-- 开启注解驱动 -->
     <tx:annotation-driven transaction-manager="myTxManager"/>
48 </beans>


3.使用 AspectJ 的 AOP 配置管理事务 
**@Transactional 若用在方法上，只能用于 public 方法上。对于其他非public 方法，如果加上了注解@Transactional，虽然 Spring 不会报

错**但不会将指定事务织入到该方法中。因为 Spring 会忽略掉所有非 public 方法上的@Transaction 注解**若@Transaction 注解在类上，则表示

该类上所有的方法均将在执行时织入事务。** 

　使用 AspectJ 的 AOP 配置管理事务（重点）:

　　　　使用 XML 配置事务代理的方式的不足是，每个目标类都需要配置事务代理。当目标类较多，配置文件会变得非常臃肿。使用 XML 配置顾问方式可以自动为每个符合切入点表达式的类生成事务代理。
