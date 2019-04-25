## 默认（default）的生命周期包括以下阶段（注意：这里是简化的阶段，用于生命周期阶段的完整列表，请参阅下方生命周期参考）：

*  验证（validate） - 验证项目是否正确，所有必要的信息可用

*     编译（compile） - 编译项目的源代码

*     测试（test） - 使用合适的单元测试框架测试编译的源代码。这些测试不应该要求代码被打包或部署

*     打包（package） - 采用编译的代码，并以其可分配格式（如JAR）进行打包。

*     验证（verify） - 对集成测试的结果执行任何检查，以确保满足质量标准


*     安装（install） - 将软件包安装到本地存储库中，用作本地其他项目的依赖项
*     部署（deploy） - 在构建环境中完成，将最终的包复制到远程存储库以与其他开发人员和项目共享。

**这些生命周期阶段（以及此处未显示的其他生命周期阶段）依次执行，**每个Maven阶段命令最终是通过Maven的插件来运行的。插件可以具有一个或

多个目标，其中每个目标代表该插件的能力。例如，编译器（compiler）插件有两个目标：compile和testCompile。前者编译主代码的源代码，后者

编译测试代码的源代码。每个被调用的阶段命令自动调用其生命周期前面的阶段命令，比如mvn package 会依次运行compile , test 阶段命令**。

给定上述生命周期阶段，这意味着当使用默认生命周期时，Maven将首先验证项目，然后尝试编译源代码，运行这些源代码，打包二进制文件（例如

jar），运行集成测试软件包，验证集成测试，将验证的软件包安装到本地存储库，然后将安装的软件包部署到远程存储库。此命令在执行安装之前按顺

序（验证（validate），编译（compile），打包（package）等）执行每个默认生命周期阶段。**在这种情况下，您只需要调用最后一个构建阶段来

执行，安装（install**其中的build标签描述了如何来编译及打包项目，

**而具体的编译和打包工作是通过build中配置的 plugin 来完成。当然plugin配置不是必须的，默认情况下，Maven 会绑定以下几个插件来完成基本操作。**
## mavenbuild标签
1.一种<build>被称为Project Build，即是<project>的直接子元素。另一种<build>被称为Profile Build，即是<profile>的直接子元素。

Profile Build包含了基本的build元素，而Project Build还包含两个特殊的元素，即各种<...Directory>和<extensions>。

2.Profile Build和Project Build的共有元素
1) 共用的基本build元素

    defaultGoal，执行构建时默认的goal或phase，如jar:jar或者package等
    
    directory，构建的结果所在的路径，默认为${basedir}/target目录
    
    finalName，构建的最终结果的名字，该名字可能在其他plugin中被改变


   <resources>
  资源往往不是代码，无需编译，而是一些properties或XML配置文件，构建过程中会往往会将资源文件从源路径复制到指定的目标路径。
  
  <resources>给出各个资源在Maven项目中的具体路径。示例如下：

说明：

    resources，build过程中涉及的资源文件

    targetPath，资源文件的目标路径
    filtering，构建过程中是否对资源进行过滤，默认false
    directory，资源文件的路径，默认位于${basedir}/src/main/resources/目录下
    includes，一组文件名的匹配模式，被匹配的资源文件将被构建过程处理
    excludes，一组文件名的匹配模式，被匹配的资源文件将被构建过程忽略。同时被includes和excludes匹配的资源文件，将被忽略。

    filters，给出对资源文件进行过滤的属性文件的路径，默认位于${basedir}/src/main/filters/目录下。属性文件中定义若干键值对。在构建过程中，对于资源文件中出现的变量（键），将使用属性文件中该键对应的值替换。
    testResources，test过程中涉及的资源文件，默认位于${basedir}/src/test/resources/目录下。这里的资源文件不会被构建到目标构件中


3.plugins>
<plugins>给出构建过程中所用到的插件。
说明：

    groupId
    
   artifactId
    version
    
    extensions，是否加载该插件的扩展，默认false
   
    inherited，该插件的configuration中的配置是否可以被（继承该POM的其他Maven项目）继承，默认true
   
    configuration，该插件所需要的特殊配置，在父子项目之间可以覆盖或合并
    
    dependencies，该插件所特有的依赖类库
    executions，该插件的某个goal（一个插件中可能包含多个goal）的执行方式。一个execution有如下设置：

    id，唯一标识
   
    goals，要执行的插件的goal（可以有多个），如<goal>run</goal>
   
    phase，插件的goal要嵌入到Maven的phase中执行，如verify
   
    inherited，该execution是否可被子项目继承
    configuration，该execution的其他配置参数

4) <pluginManagement>
在<build>中，<pluginManagement>与<plugins>并列，**两者之间的关系类似于<dependencyManagement>与<dependencies>之间的关系**

<pluginManagement>中也配置<plugin>，其配置参数与<plugins>中的<plugin>完全一致。只是，<pluginManagement>往往出现在父项目中，其

中配置的<plugin>往往通用于子项目。子项目中只要在<plugins>中以<plugin>声明该插件，该插件的具体配置参数则继承自父项目中

<pluginManagement>对该插件的配置，从而避免在子项目中进行重复配置。

3. Project Build特有的<...Directory>
往往配置在父项目中，供所有父子项目使用。示例如下：

目录可以使用绝对路径，如示例所示。如果使用相对路径，则所有的相对路径都是在${basedir}目录下。

4. Project Build特有的<extensions>
**<extensions>是执行构建过程中可能用到的其他工具，在执行构建的过程中被加入到classpath中**

也可以通过<extensions>激活构建插件，从而改变构建的过程。

通常，通过<extensions>给出通用插件的一个具体实现，用于构建过程。






