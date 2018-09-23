# Spring 基础
## 1、谈一下对 Spring 的 AOP 和 DI 的理解。
> Dependency injection (DI) is a process whereby objects define their dependencies (that is, the other objects with which they work) only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse (hence the name, Inversion of Control) of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes or the Service Locator pattern.

翻译：
依赖注入（DI，Dependency injection）是一个对象通过构造器参数、工程方法参数、对象实例的属性来定义它们依赖项的过程。依赖项是这些对象一起工作的对象。然后，容器在创建 bean 时注入这些依赖项。bean 本身的实例化或定位依赖项的控制权应该在 bean 对象的直接使用的类构造器中，现在控制权给了 Spring 容器。所以，Spring 容器也被称为 IoC 容器。

## 2、`ApplicationContext` 接口与 `BeanFactory` 接口
`BeanFactory` 接口只是定义了 Bean 创建相关的规范，而 `ApplicationContext` 接口是其子接口，它具有了更多的规范。例如，获取`getEnvironment` 等内容。

## 3、Spring 配置 Bean 实例化的方式
- 使用构造函数实例化
```xml 
<bean id="exampleBean" class="examples.ExampleBean"/>
```
- 使用静态工厂方法实例化
```xml
<bean id="clientService"
    class="examples.ClientService"
    factory-method="createInstance"/>
```
```java
public class ClientService {
    private static ClientService clientService = new ClientService();
    private ClientService() {}

    public static ClientService createInstance() {
        return clientService;
    }
} 
```
- 使用实例工厂方法实例化
```xml
<bean id="serviceLocator" class="examples.DefaultServiceLocator">
    <!-- inject any dependencies required by this locator bean -->
</bean>

<!-- the bean to be created via the factory bean -->
<bean id="clientService"
    factory-bean="serviceLocator"
    factory-method="createClientServiceInstance"/>
```
```java 
public class DefaultServiceLocator {

    private static ClientService clientService = new ClientServiceImpl();

    public ClientService createClientServiceInstance() {
        return clientService;
    }
}
```
## 4、Spring Bean 的生命周期

## 5、Spring Bean 的作用域

## 6、Spring 注入方式
- 基于构造函数的依赖注入
- 基于Setter的依赖注入

## 7、Spring 如何处理线程并发问题？
Spring 使用 `ThreadLocal` 解决线程安全问题

# 8、Spring 里面的 applicationContext.xml 文件可以改名吗？
可以，使用 ContextLoaderListener 进行修改。

## 9、Spring 的核心类有哪些？
- BeanFactory 产生新的实例，可以实现单例模式
- BeanWrapper 提供统一的 get 和 set 方法
- ApplicationContext 提供框架的实现，包括 BeanFactory 的所有功能

## 10、Spring 容器如何加载的？


# Spring AOP
## 1、什么是 AOP？
## 2、AOP 基本概念 
## 3、通知类型（5 中类型）
- 前置通知（Before Advice）
- 返回后通知（After Returning Advice）
- 抛出异常后通知（After Throwing Advice）
- 后通知（After final Advice）
- 环绕通知（Around Advice）


# Spring 事务管理
## 1、介绍一下 Spring 的事务管理
## 2、为什么有事务传播行为？

# 参考
- https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/core.html