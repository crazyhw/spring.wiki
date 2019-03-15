**XML 声明**
通常在 XML 文档的第一行出现关于版本和编码信息的，而事实也的确如此。1998年，W3C就发布了XML1.0规范，也许将来会发布新版本，但是目前仍然是

1.0版本。encoding是编码声明，代表xml文件采用utf-8的编码格式。
**命名空间**
* 1. 1. xmlns
* 1. 1. XML NameSpace的缩写，因为XML文件的标签名称都是自定义的，自己写的和其他人定义的标签很有可能会重复命名，而功能却不一样，Spring默认的命名空间就是http://www.springframework.org/schema/beans。Spring容器在解析xml文件时，会获取标签的命名空间来跟上述url比较，判断是否为默认命名空间。

* 1. 1. xmlns:xsi
* 1. 1. 全名xml schema instance，是指具体用到的schema资源文件里定义的元素所准守的规范。即http://www.w3.org/2001/XMLSchema-instance这个文件里定义的元素遵守什么标准 。

* 1. 1. xsi:schemaLocation
* 1. 1. 本文档里的xml元素所遵守的规范，这些规范都是由官方制定的，可以进你写的网址里面看版本的变动。xsd的网址还可以帮助你判断使用的代码是否合法。

* 1. 1. 那么问题来了，感觉上述信息都要在线验证，如果我的应用离线运行，那怎么办呢？Spring也考虑到了这个问题，所以都会在jar包中附带上相应的的xsd文件
**context标签**
spring从2.5版本开始支持注解注入，注解注入可以省去很多的xml配置工作。由于注解是写入java代码中的，所以注解注入会失去一定的灵活性，我们

要根据需要来选择是否启用注解注入。
```<context:annotation-config />
   <context:component-scan base-package="xxxxxxxxx"/>
```
前者的作用是隐式地向Spring容器注册AutowiredAnnotationBeanPostProcessor、CommonAnnotationBeanPostProcessor、

PersistenceAnnotationBeanPostProcessor、RequiredAnnotationBeanPostProcessor 这 4 个BeanPostProcessor。

后者启用了对类包进行扫描以实施注释驱动 Bean 定义的功能，同时还启用了注释驱动自动注入的功能。当使用 < context:component-scan/ >

后，就可以将 < context:annotation-config/ > 移除了。

base-package 属性指定了需要扫描的类包，类包及其递归子包中所有的类都会被处理。
** aop标签 **
aop:aspectj-autoproxy声明自动为spring容器中那些配置@aspectJ切面的bean创建代理，织入切面。它有一个proxy-target-class属性，默认为

false，表示使用jdk动态代理织入增强，当配为true时，表示使用CGLib动态代理技术织入增强。不过即使proxy-target-class设置为false，如果目

标类没有声明接口，则spring将自动使用CGLib动态代理。aop:aconfig便是具体的AOP信息了

定义私有仓库 **repositories**
repositories本来就是仓库的意思。这部分的内容不是必须的，因为maven有自己默认的中央仓库，如果我们仅使用中央仓库（没有自己自定义一些jar

包），而不需要自己的私有仓库的话，是不需要写这一部分的。
```
<dependencies> 
<dependency>
 <groupId>junit</groupId> <artifactId>junit</artifactId> <version>3.8.1</version> </dependency> 
<dependency>
 <groupId>javax.servlet</groupId>
 <artifactId>servlet-api</artifactId> <version>2.5</version> <scope>provided</scope> </dependency>
 <dependency> <groupId>javax.servlet.jsp</groupId> <artifactId>jsp-api</artifactId<version>2.1</version<scope>provided</scope> </dependency> <dependency> 
<groupId>javax.servlet</groupId> <artifactId>jstl</artifactId> <version>1.2</version> </dependency>
```

可以用groupId，artifactId和version来定义唯一的一个maven项目另外有个标签scope，表明了依赖的范围，这个标签通常有这么几种赋值：

1. compile，也是默认值。它表示这个被依赖的maven项目会参与项目编译，测试和运行，打包的话也会将这个项目打包进去。这是一个比较强的依赖范围

2. test，表示这个被依赖的maven项目仅参与测试代码的编译和运行，比较典型的是junit

3. runtime，表示被依赖项目无需参与项目的编译，不过后期的测试和运行周期需要其参与。与compile相比，跳过编译而已

4. provided，表示只有当JDK或者一个容器已经提供了这个依赖后才使用。例如，如果你开发了一个web应用，你可能在编译classpath的过程中需要可

用的servlet API来编译一个servlet。但是你不会想要在打包好的war文件中包含这个servlet API。这个API会由你的应用服务器或者servlet容器来


5. system，与provided类似，但是你必须显式的提供一个本地jar包的路径（systemPath）
**build标签有两种**。
上面我们写的这种，是直接在project下面的标签，还有一种，是在profile下面的标签，其中，finalName是最终编译生成的名字，比如如果最终我们

生成了一个.war文件，那么这个文件的名字就是finalName.wardefaultGoal是执行构建时默认的goal或phase，如jar:jar或者package等

plugins给出构建过程中所用到的插件。

这里我们常用到的插件有：

* maven-compiler-plugin插件，因为maven的核心插件compile插件默认只支持编译JAVA1.3，如果你要使用java6，必须要使用这个maven-compiler-
* plugin插件才可以使用JAVA的更高版本

* maven-surefire-plugin插件，这个插件用来在maven构建生命周期的test phase执行一个应用的单元测试。使用这个插件后，你可以使用mvn 
* surefire:test或者mvn test可以运行工程下的单元测试

* resources标签，通常这里面放的是我们项目的各种资源，最常见的就是.properties文件，用来定义一些编译时用到的变量。

* directory标签，制定了资源的路径

* filtering是否开启filtering功能。filtering主要用来替换项目中的资源文件（.xml、.properties）当中的...，比如
* {db.url}，那么如果配置了db.url=aaa的话，在项目编译的时候，就会自动的把${db.url}替换为aaa
* includes标签，配置包含了directory下面哪些文件，如果不陪着includes，那就默认包含directory的所有文件
*** properties定义常量 ***
这部分比较简单，定义了一些常量，用来避免一些重复的东西：

  ```  <properties>
        <springframework-version>3.2.2.RELEASE</springframework-version>
        <spring.security.version>3.2.3.RELEASE</spring.security.version>
        <spring.version>3.2.11.RELEASE</spring.version>
        <slf4j.version>1.7.5</slf4j.version>
    </properties>
```
**profiles部分**
允许在pom.xml里面定义若干个profile段，然后在编译时选择其中的一个用于覆盖项目文件原先的定义。最经常被用来配置不用的环境，比如生和环境

这里我们定义了2个profile，分别是dev和prod。dev是开发环境，prod是生产环境。


