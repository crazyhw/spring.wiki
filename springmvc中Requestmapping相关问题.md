## 映射的相关配置
在 SpringMVC 中，处理器映射器有两种配置方式，一种是基于 XML 的资源配置，也就是常说的非注解方式。另外一种方式是基于 Annotation 注解方

式的配置。
### 示例代码:
```
<bean class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping" />
<bean name="/test.do" class="com.fageweiketang.controller.TestController"/>
```
非注解处理器类 BeanNameUrlHandlerMapping，**这个类的映射规则是将 bean 的 name 作为 url 进行查找，需要在配置 Handler 时指定 

beanname**，这时的 url 地址就会根据 bean 的 name 去查找，也就是示例中配置的 name 的值 test.do，且这个必须以 / 开头。

## 基于注解处理器
非注解处理器类 ControllerClassNameHandlerMapping，它是将 Controller 控制器的名字作为映射的 url 地址，例如 TestController 控制器

则映射的地址就为 / test*，如果是 test 控制器下的 test 方法，则 url 为 test/test.action，示例代码如下：
```
<bean class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerMapping"/>

```
### 第二种是使用 <mvc:annotation-driven/> 标签来配置，这个标签是一种简写方式，它会自动去注册处理器映射器，配置示例如下：
```
<mvc:annotation-driven></mvc:annotation-driven>


//使用Controller来标识它是一个控制器
   @Controller
  public class TestControllerTest{
    @RequestMapping("/testurl")
    public ModelAndView testurl() throws Exception{
        
    }
}

```
在以上代码中 @Controller 是注解信息，**表示该类是一个控制器类，可以被注解的处理器适配器找到，而 TestControllerTest 类中的 testurl 

**方法上有一个 @RequestMapping 注解信息，作用是指定一个 url 与该方法绑定。**这时为了让注解的处理器映射器能找到 Handler 控制器**

**需要在 springmvc.xml 做下配置，方式有两种**

1，在 springmcv.xml 中声明 bean 信息，示例代码如下：

```<bean class="com.fageweiketang.controller.TestController"></bean>```

```
** 第二种是扫描配置，对某一个包下的所有类进行扫描，找出所有使用 @Controller 注解的 Handler 控制器类，示例代码如下 **

<context:component-scan base-package="com.fageweiketang.controller"></context:component-scan>
 ```

## 针对有关基于注解RequestMapping的主要六个参数解释，

1.value: 指定请求的实际地址，也就是想http uri中的请求参数是什么内容，才能跳入调用这个方法。

  method: 指定HTTP请求的method类型：GET,POST,PUT,DELETE等。

eg: 我若是想让以GET方式请求的http请求，并且它uri中包含test/getValue.do结尾，调用getValue方法，那么可以这样定义：

```@RequestMapping(value="/test/getValue.do",method=RequestMethod.GET)
   public String getValue(){...}
```
2.consumes: 指定处理http请求的提交内容类型（也就是HTTP头中的Content-Type参数），eg:application/json,text/html;也就是说，若是希 

望方法method处理的是json类型数据，那么就要求客户端提交过来到这个方法的请求参数是json类型。

3.produces: **指定该方法处理后返回的内容类型，仅当request请求头中的(Accept)类型中包含该指定类型才返回**这句话意思就是，若是客户端可

以接收text/html;application/json等类型的数据类型，那么我服务器端才在该函数处理完数据后，以这些格式将数据封装返回浏览器。

4.params: 指定request请求中必须包含某些参数值，才让该方法处理。
    
5.headers: 指定request中必须包含某些指定的header值，才让该方法处理。 

## 有关适配器
通过系统的映射器找到对应的handler(处理器),并返回给核心控制（DispatcherServlet）通过核心控制器在找到handler(处理器)对应的适配器，

由找到的适配器，调用对应的handler(处理器)，**并将结果返回给适配器:适配器将ModelandView对象返回给核心控制器**