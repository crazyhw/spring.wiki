# 

## 什么是断言
 **断言是编写测试用例的核心实现方式，即期望值是多少，测试的结果是多少，以此来判断测试是否通过**。
 断言核心方法：

assertArrayEquals(expecteds, actuals)	    查看两个数组是否相等。

assertEquals(expected, actual)	            查看两个对象是否相等。类似于字符串比较使用的equals()方法

assertNotEquals(first, second)	             查看两个对象是否不相等。

assertNull(object)	                     查看对象是否为空。

assertNotNull(object)	                    查看对象是否不为空。

assertSame(expected, actual)	            查看两个对象的引用是否相等。类似于使用“==”比较两个对象

assertNotSame(unexpected, actual)	    查看两个对象的引用是否不相等。类似于使用“!=”比较两个对象

assertTrue(condition)	                    查看运行结果是否为true。

assertFalse(condition)	                    查看运行结果是否为false。

assertThat(actual, matcher)	             查看实际值是否满足指定的条件
fail()	让测试失败
#### JUnit的一些注意事项：

    测试方法必须使用@Test修饰

    1.测试方法必须使用public void进行修饰，不能带参数

    2.一般使用单元测试会新建一个test目录存放测试代码，在生产部署的时候只需要将test目录下代码删除即可

    3.测试代码的包应该和被测试代码包结构保持一致

    4.测试单元中的每个方法必须可以独立测试，方法间不能有任何依赖

    5.测试类一般使用Test作为类名的后缀

    6.测试方法使一般用test作为方法名的前缀

[https://jingyan.baidu.com/article/64d05a02245551de54f73b6f.html](断言的详细使用)
