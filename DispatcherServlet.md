ava中dynamic web project与web project 的区别：

* Dynamic web project ：  **动态web，页面中可以包含动态信息，如：JSP页面等。创建动态信息的工程，需要指定Web运行的容器（Tomcat，等)**

* Static web project：    **静态web，页面中不能包含动态信息，全部内容都是写死了的，直接点击就可以看到效果**

* dynamic web project是Eclipse的项目，与其对应的有static web project，前者指动态web项目，包含一些动态代码，如java；staticweproject

* 则仅包含静态页面文件。MyEclipse对Eclipse进行了扩展，如：web project可以添加一些开源的框架支持，比如Struts、Hibernate等等。

* 也就是说，web project是Myeclipse扩展后的项目，而dynamic web project是Eclipse自带的分类，在Myeclipse中，web project具有dynamic 

* web project特性并具有一些方便开发的集成功能。

## Servlet是什么

1. Servlet是服务器端运行的一个程序，是一个被编译好的Java类。它不是框架等。

2. Web容器的启动，需要依赖Servlet。当web服务器开始执行时，servlet类就被初始化

3. 当用户通过浏览器访问的时候，会输入URI，这个时候，web服务器就通过Servlet来分发请求执行不同的内容。

一般我们会使用Tomcat来运行Java的web项目。通常我们可以在web项目的目录中可以看到WEB-INF这样的文件夹。这个文件夹是受保护的，外部无法通

过url来访问的。文件夹里面包含了web.xml以及class和libs目录。**我们要将web项目运行起来，就得在web.xml中定义一个Servlet，因为定义了

Servlet，web容器才能知道需要如何去分发请求进行业务处理的**
例:
```
	<servlet>
		<servlet-name>apiServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>classpath:spring-common.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>apiServlet</servlet-name>
		<url-pattern>/api/*</url-pattern>
	</servlet-mapping>
```
HttpServlet最上层是继承Servlet这个接口类。Servlet这个接口类非常简单，只定义了5个方法。

可以看下下面的Servlet接口：
```
package javax.servlet;
 
import java.io.IOException;
 
 
 
 
public interface Servlet {
 
    //容器初始化
    public void init(ServletConfig config) throws ServletException;
    
    
    //获取配置信息
    public ServletConfig getServletConfig();
    
    //具体的service 请求分发
    public void service(ServletRequest req, ServletResponse res)
	throws ServletException, IOException;
	
	
   //获取servlet信息
    public String getServletInfo();
    
    //容器销毁的时候
    public void destroy();
}
```
### 三者关系
* **HttpServlet是一个抽象类，具体的实现自己需要的Servlet需要通过继承该类来实现 。

* **Spring主要通过DispatcherServlet实现了Servlet。DispatcherServlet最上层也是继承的是HttpServlet这个类**

* **DispatcherServlet实现了Servlet。DispatcherServlet最上层也是继承的是HttpServlet这个类**
## ModelAndView
ModelAndView对象有两个作用：

*作用一 设置转向地址,如下所示（这也是ModelAndView和ModelMap的主要区别）

```ModelAndView view = new ModelAndView("path:ok");```

* 作用二 用于传递控制方法处理结果数据到结果页面，**也就是说我们把需要在结果页面上需要的数据放到ModelAndView对象中即可添加模型数据用

addObject它的作用类似于request对象的setAttribute方法的作用**


