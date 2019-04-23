在hibernate中，**  通常配置对象关系映射关系有两种，一种是基于xml的方式，另一种是基于annotation的注解方式 **，熟话说，萝卜青菜，可

有所爱，每个人都有自己喜欢的配置方式，我在试了这两种方式以后，但annotation的方式可以更简单，所以这里就简单记录下通过annotation来配置

各种映射关系，在hibernate4以后已经将annotation的jar包集成进来了，如果使用hibernate3的版本就需要引入annotation的jar包。
## 映射文件
### 基于xml文件
``` 


<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
    "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
    "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">

<hibernate-configuration>
    <session-factory>
        <!-- property 元素用于配置Hibernate中的属性
            键:值 
          -->
          <!-- hibernate.connection.driver_class : 连接数据库的驱动  -->
        <property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
          <!-- hibernate.connection.username :     连接数据库的用户名 -->
        <property name="hibernate.connection.username">root</property>
          <!-- hibernate.connection.password :      连接数据库的密码 -->
        <property name="hibernate.connection.password">123</property>
          <!-- hibernate.connection.url :           连接数据库的地址,路径 -->
       ** <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/hibernatedemｏ</property> **
        <!-------------------------------------------------------------------------------->
        <!-- show_sql: 操作数据库时,会 向控制台打印sql语句 -->
        <property name="show_sql">true</property>
        <!-------------------------------------------------------------------------------->
        <!-- format_sql: 打印sql语句前,会将sql语句先格式化  -->
        <property name="format_sql">true</property>
        <!-------------------------------------------------------------------------------->
        <!-- hbm2ddl.auto: 生成表结构的策略配置
             update(最常用的取值): 如果当前数据库中不存在表结构,那么自动创建表结构. 
                     
             如果存在表结构,并且表结构与实体一致,那么不做修改
                     
             如果存在表结构,并且表结构与实体不一致,那么会修改表结构.会保留原有列.
            
             create(很少):无论是否存在表结构.每次启动Hibernate都会重新创建表结构.(数据会丢失)
             
             create-drop(极少): 无论是否存在表结构.每次启动Hibernate都会重新创建表结构.每次Hibernate运行结束时,删除表结构.
             
             validate(很少):不会自动创建表结构.也不会自动维护表结构.Hibernate只校验表结构. 如果表结构不一致将会抛出异常.
          -->
        <property name="hbm2ddl.auto">update</property>
        <!-------------------------------------------------------------------------------->
        <!-- 数据库方言配置 
         org.hibernate.dialect.MySQLDialect (选择最短的)
         -->
        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
        <!-------------------------------------------------------------------------------->
        <!-- hibernate.connection.autocommit: 事务自动提交  -->
        <property name="hibernate.connection.autocommit">true</property>
        <!-------------------------------------------------------------------------------->
        <!-- 将Session与线程绑定=> 只有配置了该配置,才能使用getCurrentSession -->
        <property name="hibernate.current_session_context_class">thread</property>
        <!-------------------------------------------------------------------------------->
        <!-- 引入ORM 映射文件 
            填写src之后的路径
         -->
        *** <mapping resource="com/itheima/a_hello/User.hbm.xml"/> ***
    </session-factory>
</hibernate-configuration>


```
### 基于注解（Hibernate Annotation）

使用Hibernate Annotation来做对象关系映射

 1) 添加必须包： 

    hibernate-jpa-2.0-api-1.0.0.Final.jar

 2) 在实体类中添加JPA的标准注解来进行对象关系映射.注解可以添加在属性上，也可以添加在getXxx()方法之上。

    a) @Entity 映射一个实体类

       @Table　指定关联的表

    b) @Id 映射OID

    c) @GeneratedValue 指定OID的生成策略

    d) @Version 映射版本号属性

    e) @Column 指定属性对应的列的信息

    f) @Temporal 指定日期时间的类型(TIMESTAMP,DATE,TIME)

    g) 简单属性可以不用注解。默认就是@Basic

    h) @Transient 指定属性不需要映射

    i) 复杂属性：关联，继承，组件，联合主键，集合

    

 3) 在Hibernate全局配置文件中使用声明映射类的方式：

    <mapping class="实体类的全限定名"/>

    

 4) 使用Annotation来映射对象关系时，加载Hibernate全局配置要使用AnnotationConfiguration类

 5) 持久化操作与之前没有区别。

 

2. Hibernate Annotation 基本映射

  

3. 映射多对一

  1) @ManyToOne

  2) 指定关联列@JoinColumn(name="xxx_id")

  

4. 映射一对多

  1) @OneToMany  默认会使用连接表做一对多的关联

  2) 添加@JoinColumn(name="xxx_id")后，就会使用外键关联，而不使用连接表了。



5. 映射双向一对多

  1) 在多端： 

     @ManyToOne

  2) 在一端：

     @OneToMany(mappedBy="多端的关联属性名"):----升级后-->  @OneToMany

     @JoinColumn(name="外键名")

 ### 注在一个类中有多个实体要注明实体间的关系 @ManyToOne和@OneToMany 

1.ManyToOne（多对一）单向：** 不产生中间表 **，但可以用@Joincolumn（name="  "）来指定生成外键的名字，** 外键在多的一方表中产生**！

2.OneToMany（一对多）单向：** 会产生中间表，此时可以用@onetoMany @Joincolumn（name=" "）避免产生中间表 **，并且指定了外键的名字（别看  @joincolumn在一中写着，但它存在在多的那个表中）

3.OneToMany ,ManyToOne 双向（两个注解一起用的）：如果不在@OneToMany中加mappedy属性就会产生中间表，此时通常在@ManyToOne的注      
 解下再添上注解@Joincolumn(name=" ")来指定外键的名字** (说明：多的一方为关系维护端，关系维护端负责外键记录的更新，关系被维护端没有
 
  权利更新外键记录)！**更新时先更新没有关系维护的一方然后再更新关系被维护端（@OneToMany(mappedBy="一对多中，多中一的属性")出mapby
 
   为被维护端|||默认为延迟加载)
## 核心配置文件
### hibernate.hbm2ddl.auto配置详解
create：
每次加载hibernate时都会删除上一次的生成的表，**然后根据你的model类再重新来生成新表 **，哪怕两次没有任何改变也要这样执行，这就是导致数

据库表数据丢失的一个重要原因。
create-drop ：

每次加载hibernate时根据model类生成表，但是sessionFactory一关闭,表就自动删除。
update：
最常用的属性，第一次加载hibernate时根据model类会自动建立起表的结构（前提是先建立好数据库），**以后加载hibernate时根据 model类自动更

新****表结构，即使表结构改变了但表中的行仍然存在不会删除以前的行**。要注意的是当部署到服务器后，表结构是不会被马上建立起来的，是要等 

应用第一次

运行起来后才会。
validate ：
每次加载hibernate时，验证创建数据库表结构，**只会和数据库中的表进行比较，不会创建新表，但是会插入新值。**

### @Column属性详解：

name
定义了被标注字段在数据库表中所对应字段的名称；

unique
表示该字段是否为唯一标识，默认为false。如果表中有一个字段需要唯一标识，则既可以使用该标记，也可以使用@Table标记中的@UniqueConstraint。

nullable
表示该字段是否可以为null值，默认为true。

insertable
表示在使用“INSERT”脚本插入数据时，是否需要插入该字段的值。

updatable
表示在使用“UPDATE”脚本插入数据时，是否需要更新该字段的值。insertable和updatable属性一般多用于只读的属性，例如主键和外键等。这些字段的值通常是自动生成的。

columnDefinition（大多数情况，几乎不用）
表示创建表时，该字段创建的SQL语句，一般用于通过Entity生成表定义时使用。（也就是说，如果DB中表已经建好，该属性没有必要使用。）

table
表示当映射多个表时，指定表的表中的字段。默认值为主表的表名。

length
表示字段的长度，当字段的类型为varchar时，该属性才有效，默认为255个字符。

precision和scale
precision属性和scale属性表示精度，当字段类型为double时，precision表示数值的总长度，scale表示小数点所占的位数。

注
@Column可以标注在属性前或getter方法前也可以在属性前JPA规范中并没有明确指定那种标注方法，只要两种标注方式任选其一都可以。
### 名词解析
1.Configuration类
作用：（1）读取hibernate.cfg.xml文件

                 （2）管理对象关系映射文件<mapping resource="">

                 （3）加载hibernate的驱动，例如：url,用户名

                 （4）管理hibernate配置信息

即An instance of org.hibernate.cfg.Configuration represents an entire set of mapping of an application's java types to an SQL database.
2.SessionFactory（会话工厂）接口

    *缓存sql语句和某些数据（称为Session级缓存）
    *
    *在应用程序初始化的时候创建，是一个重量级类（耗内存），一般使用单例模式保证一个应用中只需要一个SessionFactory实例
    * **在如果某个应用访问多个数据库，则要创建多个会话工厂实例，一般是一个数据库一个会话工厂实例。**
    ** 通过SessionFactory接口可以获得Session（会话）实例。**
    
示意代码如下：
```
    1. Configuration cf = new Configuration().configure();
    2. SessionFactory sf = cf.buildSessionFactory();
    3. Session s = sf.getCurrentSession();
      //或者是：Session s = sf.openSession();

    注意： 这里有关sf.getCurrentSession()和sf.oopenSession()的区别：openSession()是每次可以获取一个全新的  

    **session；getCurrentSession()获取的是和当前线程绑定的session，即：在同一个线程中我们获取的session是同一个session**，
  
    这样的话可以利于事务的控制。如果是使用getCurrentSessionn()，需要再hibernate.cfg.xml文件中配置如下：

    1 <!--配置可以使用getCurrentSession-->
    2 <property name="hibernate.current_session_context_class">thread</property>

     在使用过程中openSession()和getCurrentSession()的选择原则：①如果需要在同一个线程中，保证使用同一个Session时，则使用

     **getCurrentSession();②如果在一个线程中，需要使用不同的Session,则使用openSession();**

    openSession()和getCurrentSession区别：

    采用getCurrentSession（）创建的session会绑定到当前线程中，而采用openSession（） 创建的session则不会
    
    **采用getCurrentSession（）创建的session在commit或rollback时，会自动关闭，而采用openSession（）创建的session必须手动关闭。**
   
     使用getCurrentSession（）需要在hibernate.cfg.xml文件中加入如下配置:

    1 <!--如果使用的是本地事务（jdbc事务）配置可以使用getCurrentSession,-->
    2 <property name="hibernate.current_session_context_class">thread</property>
    3 <!-- 如果使用的是全局事务（jta事务）-->
    4 <properity name="hibernate.current_session_context_class">jta</properity>

     


