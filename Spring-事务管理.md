## 什么是事务管理
* 原子性（Atomicity）：事务是一个原子操作，由一系列动作组成。**事务的原子性确保动作要么全部完成，要么完全不起作用。**

* 一致性（Consistency）：一旦事务完成（不管成功还是失败），**系统必须确保它所建模的业务处于一致的状态，而不会是部分完成部分失败。在现实的数据不应该被破坏。**

* 隔离性（Isolation）：可能有许多事务会同时处理相同的数据，**因此每个事务都应该与其他事务隔离开来，防止数据损坏。**

* 持久性（Durability）：一旦事务完成，无论发生什么系统错误，它的结果都不应该受到影响，这样就能从任何系统崩溃中恢复过来。通常情况下，

事务的结果被写到持久化存储器中。

### 什么是spring事务管理机制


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
