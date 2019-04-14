*  @GeneratorValue注解----JPA通用策略生成器
  
*    @GenericGenerator注解----自定义主键生成策略 一般情况下，hibernate中使用annotation的主键生成策略，都是使用annotation的标准注  解

*  （javax.persistence.GeneratedValue），而不是使用hibernate的扩展的annotation方式，当然，使用也是没有错的，推荐使用annotation。
    
    JPA提供的四种标准用法为TABLE,SEQUENCE,IDENTITY,AUTO. 
    
    GeneratorValue属于一个JPA接口，其接口下包含了两个抽象的参数，GenerationType类型的strategy和String类型的generator，
    
    并且两个参数数都有相应的默认值。

*     标准的annotation方式的主键生成策略如下：

*      AUTO - 可以是identity column类型,或者sequence类型或者table类型,取决于不同的底层数据库.

*     TABLE - 使用表保存id值（也就是会为应用的表创建一张专门保存Id的表，记录对应的表的对应最大的ID值,如下图）

*     SEQUENCE：根据底层数据库的序列来生成主键，条件是数据库支持序列。 

*     IDENTITY：主键由数据库自动生成（主要是自动增长型） 

*     AUTO：主键由程序控制。 

例
```
 @Id
  
 @GeneratedValue()//默认native @GeneratedValue(）
 
//@GeneratedValue(generator = "x") //  使用uuid id的类型必须是String类型

 //@GenericGenerator(name = "x", strategy = "uuid") // 使用hibernate的uuid策略
```