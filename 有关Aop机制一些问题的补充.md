本篇文章主要对spring的注解以及两种实现机制作出简要记录

# 1. @Autowired

作用:@Autowired表示被修饰的类需要注入对象,spring会扫描所有被@Autowired标注的类,然后根据 类型 在ioc容器中找到匹配的类注入。

示例代码:
Java代码 
```
    @Autowired  
    public class Car(Brand benz)  
    {  
       this.brand=benz;  
    }  
```
Car这个类被标注了,那么spring扫描到之后,发现需要Brand这个类的实例对象,那么spring会去ioc容器中找到类型匹配的对象注入。
## 
1.
 @component

作用:把普通pojo实例化到spring容器中，相当于配置文件中的<bean id="" class=""/>

虽然有了@Autowired,但是我们还是要写一堆bean的配置文件,相当麻烦,而@Component就是告诉spring,我是pojo类,把我注册到容器中吧,spring会自

动提取相关信息。那么我们就不用写麻烦的xml配置文件了

当然,实现这种功能需要在ApplicationContext.xml中进行配置。

 

4.spring有2种注册bean的方式,一种是xml文件配置,另外一个是通过注解完全去除xml文件中的bean配置,
### 
1.@Service注解的使用

首先，在applicationContext.xml文件中加一行：

```<context:component-scan base-package="com.hzhi.clas"/> ```

2.加上这一行以后，将自动扫描路径下面的包，如果一个类带了@Service注解，将自动注册到Spring容器，不需要再在applicationContext.xml文件定义bean了，类似的还包括@Component、@Repository、@Controller。

比如下面这个类：


```@Service("courseDAO")
@Scope("prototype")
public class CourseDAOImpl extends HibernateDaoSupport implements CourseDAO{

    ......
    
}

```

其作用就相当于applicationContext.xml文件里面的：

   ``` <bean id="courseDAO"
         class="com.hzhi.course.dao.CourseDAOImpl" scope="prototype">
         ......    
    </bean>  
  ```  
###
1.基于XML配置的Spring AOP

采用声明的方式实现（在XML文件中配置），大致步骤为：配置文件中配置pointcut, 在java中用编写实际的aspect 类, 针对对切入点进行相关的业务处理。

2.采用注解来做aop, 主要是将写在spring 配置文件中的连接点写到注解里面。
