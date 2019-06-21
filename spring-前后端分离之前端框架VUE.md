##VUE
Vue (读音 /vjuː/，类似于 view) 是一套用于构建用户界面的渐进式框架。与其它大型框架不同的是，Vue 被设计为可以自底向上逐层应用。Vue 的

核vue是一个mvvm框架，即数据双向绑定，即当数据发生变化的时候，视图也就发生变化，当视图发生变化的时候，数据也会跟着同步变化。

心库只关注视图层，不仅易于上手，还便于与第三方库或既有项目整合。另一方面，当与现代化的工具链以及各种支持类库结合使用时，Vue 也完全能够为

复杂的单页应用提供驱动。
##使用：
1. 在html中引入vue:<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>

2.通过安装vue脚手架安装vue模板从而创建vue工程
##指令系统 形式如v-

在 Vue 里，一个组件本质上是一个拥有预定义选项的一个 Vue 实例

变化时更新 DOM 等。同时在这个过程中也会运行一些叫做生命周期钩子的函数，这给了用户在不同阶段添加自己的代码的机会。


实例生命周期的不同阶段被调用，如 mounted、updated 和 destroyed。生命周期钩子的 this 上下文指向调用它的 Vue 实例。



开发一步骤:
声明子组件

在根组件中注册子组件

使用根组件渲染人口文件main,js

将main.js挂载到html中

注意局部注册的组件在其子组件中不可用。例如，如果你希望 ComponentA 在 ComponentB 中可用，则你需要这样写

##路由的使用

配置路由文件暂定为route.js然后将其在main.js注册其中要使用二级路由只需在组件加入childrens属性

##使用axios向后台请求数据

利用axios提供的方法向后台请求数据（现在app.vue定义route-link）

## 页面渲染
使用iview或elementui框架

##vuex