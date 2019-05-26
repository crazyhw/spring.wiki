##什么是spring -data jpa
Spring Data是**Spring下的一个子项目，用于简化数据库访问，并支持云服务的开源框架**。Spring Data支持NoSQL和 关系数据存储，其主要目标是

使得数据库的访问变得方便快捷。并支持map-reduce框架和云计算数据服务。对于拥有海量数据的项目，**可以用Spring Data来简化项目的开发**。 对

不同的数据储存访问使用相对的类库来操作访问。Spring Data中已经为我们提供了很多业务中常用的一些接口和实现类来帮我们快速构建项目，比页序DAO

一些常用的操作。 
## 常用接口
``` @RepositoryDefinition(domainClass=Person.class,idClass=Integer.class) ```
1.Repository 接口是 Spring Data 的一个核心接口，**它不提供任何方法，开发者需要在自己定义的接口中声明需要的方法**。

Repository是一个空接口，即是一个标记接口**若我们定义的接口继承了Repository，则该接口会被IOC容器识别为一个Repository Bean注入到IOC

容器中，只要遵循Spring Data的方法定义规范，就无需写实现类。与继承 Repository 等价的一种方式，就是在持久层接口上使

@RepositoryDefinition 注解，并为其指定 domainClass 和 idClass 属性。如下两种方式是完全等价的**
2.基础的 Repository 提供了最基本的数据访问功能，其几个子接口则扩展了一些功能。它们的继承关系如下： 

    Repository： 仅仅是一个标识，表明任何继承它的均为仓库接口类
    
    CrudRepository： 继承 Repository，实现了一组 CRUD 相关的方法 
    
     PagingAndSortingRepository： 继承 CrudRepository，实现了一组分页排序相关的方法 
    
    **JpaRepository： 继承 PagingAndSortingRepository，实现一组 JPA 规范相关的方法 **
###  CrudRepository 接口提供了最基本的对实体类的添删改查操作 

*     T save(T entity);//保存单个实体 
*     Iterable<T> save(Iterable<? extends T> entities);//保存集合        
*     T findOne(ID id);//根据id查找实体         
*     boolean exists(ID id);//根据id判断实体是否存在         
*     Iterable<T> findAll();//查询所有实体,不用或慎用!         
*     long count();//查询实体数量         
*     void delete(ID id);//根据Id删除实体         
*     void delete(T entity);//删除一个实体 
*     void delete(Iterable<? extends T> entities);//删除一个实体的集合         
*     void deleteAll();//删除所有实体,不用或慎用! 

### JpaRepository接口JpaRepository接口提供了JPA的相关功能： 

*     List<T> findAll(); //查找所有实体 
*     List<T> findAll(Sort sort); //排序、查找所有实体 
*     List<T> save(Iterable<? extends T> entities);//保存集合 
*     void flush();//执行缓存与数据库同步 
*     T saveAndFlush(T entity);//强制执行持久化 
*     void deleteInBatch(Iterable<T> entities);//删除一个实体集合 
## SessionFactory

*SessionFactory是Hibernate中的一个类，这个类主要负责保存HIbernate的配置信息，以及对Session的操作

*hibernate-configuration>表明以下的配置是针对session-factory配置的