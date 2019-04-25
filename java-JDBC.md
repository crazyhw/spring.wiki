****# java JDBC
java jdbc  是针对java项目访问dao层的统一接口，其提供了连接数据库的的方法，和访问数据库的接口，对于不同的数据库只需通过接口便可以实现

和数据库的连接

** JDBC 提供了一个通用的 JDBC Driver Manger， 用来管理各种数据库软件商提供的 JDBC 驱动程序，用于实现访问数据库** 从而访问其数据

库。此外， 对没有提供相应 

* JDBC 驱动程序的数据库系统， 开发了特殊的驱动程序: JDBC- ODBC 桥， 该驱动程序支持 JDBC 通过现有的 ODBC 驱动程序访问其数据库系统。JDBC 

* 的基本层次结构由 Java 程序、JDBC 驱动程序管理器、驱动程序和数据库四部分组成 
**Statement 接口提供了三种执行 SQL 语句的方法**：executeQuery、executeUpdate 和 execute。使用哪一个方法由 SQL 语句所产生的内容决定**

## statements的方法
1. 方法executeQuery 
用于产生单个结果集（ResultSet）的语句，例如 SELECT 语句。 被使用最多的执行 SQL 语句的方法。这个方法被用来执行 SELECT 语句，它几乎是使

用最多的 SQL 语句。**但也只能执行查询语句**，执行后返回代表查询结果的ResultSet对象。

2. 方法execute： 
可用于执行任何SQL语句，返回一个boolean值，表明执行该SQL语句是否返回了ResultSet。如果执行后第一个结果是ResultSet，则返回true，否

则返回false。**但它执行SQL语句时比较麻烦，通常我们没有必要使用execute方法来执行SQL语句**，而是使用executeQuery或executeUpdate  更适        合，但如果在不清楚SQL语句的类型时则只能使用execute方法来执行该SQL语句了。
### getString()方法与getObject()方法有什么区别
当查询结果集中的数据量较小时，不用考虑性能，使用这些方法完全能够满足需求，但是当查询结果集中的数据量非常大时，则会抛出异

常：OrcelException为处理：ORA-01000:maximum open cursors exceedde(以Orcel数据库为例)。而通常情况下，使用getObject()方法就可

以解决这个问题。

getString()或getInt()等方法在被调用时，**程序会一次性地把数据都放到内存**中，然后通过调用ResultSet的next()和getString()等方法来获取数据。

当数据量大到内存中放不下时就会抛出异常，而使用getObject()方法就不会出现这种问题，** 因为数据不会一次性被读到内存中，每次调用时会直接

从数据库中去获取数据，因此使用这种方法不会因为数据量过大而出错 **。

注意
** 一般来讲，在使用JDBC访问数据库是，createStatement和prepartStatement最好放在循环外面，而且使用了这些Statement后需要及时关闭。

最好是在执行了一次executeQuery、executeUpdate等之后** 如果不需要使用结果集（ResultSet）的数据，就马上将Statement关闭。因为每次行

conn.createStatement()或conn.prepareStatement(),实际上都相当于在数据库中打开了一个cursor(游标)，如果把对这两个方法调用放到循环

内，会一直不停地打开cursor。如果不能及时地关闭，会导致出现抛出异常。
