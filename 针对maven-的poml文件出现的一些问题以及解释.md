
在开始创建maven项目出在pom.xml可能缺乏依赖包暂时给出的解决方案时手动添加代码内容如下
<dependency>
  <groupId>junit</groupId>   
  <artifactId>junit</artifactId>
  <version>4.8.2</version>
  <scope>test</scope>
</dependency>
具体要引用哪个版本的JUnit，在version节点配置，scope节点配置一般情况是test，二般情况下也配置的是test，我们引用JUnit只是为了在测试阶段去使用，软件的运行其实是不需要依赖JUnit的，软件的打包部署发布，也不需要将JUnit相关的库带上
注释:
相对于dependencyManagement，所有声明在dependencies里的依赖都会自动引入，并默认被所有的子项目继承。dependencyManagement 中的 dependencies 并不影响项目的依赖项；而独立dependencies元素则影响项目的依赖项。只有当外层的dependencies元素中没有指明版本信息时，dependencyManagement 中的 dependencies 元素才起作用。一个是项目依赖，一个是maven项目多模块情况时作依赖管理控制的
附:对poml中一些标签的解释
https://blog.csdn.net/xupeng874395012/article/details/72921857