https://www.boraji.com/spring-resource-annotation-example

The JSR 250 **@Resource annotation is used to mark a reference as a resource. This annotation may be applied on class, field and method.**
**Spring supports injection using the @Resource annotation, when it is applied on a field or setter method of a bean.**

The **@Resource annotation follows by-name semantics** i.e. it takes a name attribute for injection, which is analogous to ‘autowiring by Name’ in XML based configuration.

 In this post, we will show you how the @Resource annotation works in spring application.

Consider the following beans - BeanOne and BeanTwo.

BeanTwo is injected into BeanOne by applying @Resource over the setter method of the BeanOne  class as follows.