## mvn jpa-schema generate
作用：Gradle plugin for generate schema or DDL scripts from JPA entities using JPA 2.1 schema generator. for Maven, see Maven Plugin.

注DDL是数据库模式定义语言，**是用于描述数据库中要存储的现实世界实体的语言。DDL数据库模式定义语言是SQL语言（结构化查询语言）的组成部分。

常见的DDL语句例如：创建数据库：CREATE DATABASE；创建表：CREATE TABLE**

DML(Data Manipulation Language)数据操纵语言命令使用户能够查询数据库以及操作已有数据库中的数据。如insert,delete,update,select等都是DML。
具体用法参考:
[maven -plugs]
(https://github.com/divinespear/jpa-schema-gradle-plugin/blob/master/README.md#jpa-schema-gradle-plugin?tdsourcetag=s_pcqq_aiomsg)
注可能出现的错误:
``` The server time zone value '???ú±ê×??±??' is unrecognized or represents more than one time zone. 
    You must configure either the server or
```
 JDBC driver (via the serverTimezone configuration property) 原因时区错误数据库中日期数据比实际晚了八个小时，
解决办法:

 查使用root用户登录mysql，执行以下语句
```set global time_zone='+8:00';```