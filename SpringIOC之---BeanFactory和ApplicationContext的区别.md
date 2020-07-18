* org.springframework.beans.factory.**BeanFactory**是Spring的Bean容器的一个非常基本的接口，位于spring-beans模块。它包括了各种getBean方法，如通过名称、类型、参数等，试图从Bean容器中返回一个Bean实例。还包括诸如containsBean, isSingleton, isPrototype等方法判断Bean容器中是否存在某个Bean或是判断Bean是否为单例/原型等等
* org.springframework.context.ApplicationContext是Spring上下文的底层接口，位于spring-context模块。它可以视作是Spring IOC容器的一种高级形式，也是我们用Spring企业开发时必然会用到的接口，它含有许多面向框架的特性，也对应用环境作了适配。
ApplicationContext作为BeanFactory的子接口，与BeanFactory之间也是通过HierarchicalBeanFactory与ListableBeanFactory桥接的。
![11](https://images2017.cnblogs.com/blog/584724/201709/584724-20170909003127913-257740840.png)

***

区分：
BeanFactory，1.懒加载（也就是要用的时才加载Bean）2.使用语法显示的提供资源对象 3.不支持国际化（国际化意思就是支持多国语言）4.不支持基于依赖的注解

***

ApplicationContext 1.使用即时加载（也就是应用一启动就加载所有的Bean）2.它自己创建和管理资源对象 3.支持国际化 4.支持基于依赖的注解