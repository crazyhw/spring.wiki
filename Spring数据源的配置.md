## 在Spring项目中使用apache的 dbcp数据源配置即org.apache.commons.dbcp.BasicDataSource（ DBCP）

DBCP类包为commons-dbcp.jar，**DBCP是一个依赖 Jakarta commons-pool对象池机制的数据库连接池，所以还应包含commons-pool.jar。**
```
for example(1):

<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"          

     destroy-method="close">  

    <property name="driverClassName" value="com.mysql.jdbc.Driver" />         

    <property name="url" value="jdbc:mysql://localhost:3306/sampledb" />         

    <property name="username" value="root" />         

    <property name="password" value="1234" />         

</bean>
```
### 常用属性：

BasicDataSource提供了close()方法关闭数据源，**所以必须设定destroy-method=”close”属性， 以便Spring容器关闭时，数据源能够正常关闭**  

defaultAutoCommit：设置从数据源中返回的连接是否采用自动提交机制，默认值为 true；   

defaultReadOnly：设置数据源是否仅能执行只读操作， 默认值为 false；   

maxActive：      最大连接数据库连接数，设置为0时，表示没有限制；   

maxIdle：        最大等待连接中的数量，设置为0时，表示没有限制；   

maxWait：        最大等待秒数，单位为毫秒， 超过时间会报出错误信息；   

validationQuery：用于验证连接是否成功的查询SQL语句，SQL语句必须至少要返回一行数据， 如你可以简单地设置为：“select count(*) from user”；   

removeAbandoned：是否自我中断，默认是 false ；   

removeAbandonedTimeout：几秒后数据连接会自动断开，在removeAbandoned为true，提供该值；   

logAbandoned：是否记录中断事件， 默认为 false；
 在Spring项目中使用org.springframework.jdbc.datasource.DriverManagerDataSource（DriverManagerDataSource）（没有连接池，适合测试）
## c3p0的 数据源配置
Class：ComboPooledDataSource
全限定名：com.mchange.v2.c3p0.ComboPooledDataSource
需要添加：com.springsource.com.mchange.v2.c3p0-0.9.1.2.jar

## Spring本身也提供了一个简单的数据源实现类DriverManagerDataSource ，它位于org.springframework.jdbc.datasource包中。

这个类实现了javax.sql.DataSource接口，**但 它并没有提供池化连接的机制，每次调用getConnection()获取新连接时，只是简单地创建一个新的

连接。因此，这个数据源类比较适合在单元测试 或简单的独立应用中使用，因为它不需要额外的依赖类**。

配置文件式：
```
 <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">   

              <property name="driverClassName"><value>${jdbc.driverClassName}</value></property>   

               <property name="url"><value>${jdbc.url}</value></property>   

               <property name="username"><value>${jdbc.username}</value></property>   

              <property name="password"><value>${jdbc.password}</value></property>   

 </bean>
```
## 引用外部的数据源配置信息设置对于以上三种数据源配置方式
```
<context:property-placeholder location="classpath:jdbc.properties" />
<context:property-placeholder location="classpath:jdbc.properties" />
<bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource">
<property name="driverClass" value="${jdbc.driver}"></property>
<property name="jdbcUrl" value="${jdbc.url}"></property>
<property name="user" value="${jdbc.user}"></property>
<property name="password" value="${jdbc.password}"></property>
</bean>
```
其中<context:property-placeholder location="classpath:jdbc.properties" />用于加载数据源配置文件

PropertyPlaceholderConfigurer实现了BeanFactoryPostProcessor接口，它能够对<bean/>中的属性值进行外在化管理。开发者可以提供单独的属

性文件来管理相关属性。--DI容器实例化userInfo前，PropertyPlaceholderConfigurer会修改userInfo的元数据信息（<bean/>定义）为简

PropertyPlaceholderConfigurer的使用**Spring提供了<context:property-placeholder/>元素开发者便不用PropertyPlaceholderConfigurer

对象了**果它未找到${xxx}中定义的xxx键，它还会去JVM系统属性（System.getProperty()）和环境变量（System.getenv()）中寻找。通过启用

systemPropertiesMode和searchSystemEnvironment属性，

载数据源配置文件：
```
driverclass=com.mysql.jdbc.Driver
url=jdbc:mysql://localhost:3306/springmvcdb?characterEncoding=utf-8
username=root
password=root

c3p0.pool.size.max=10
c3p0.pool.size.min=2
c3p0.pool.size.ini=3
c3p0.pool.size.increment=2

hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
hibernate.show_sql=true
```
