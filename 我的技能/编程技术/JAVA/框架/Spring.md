# Spring

> Spring能够快速整合其他技术，强调Spring里面的编程思想  
> JDK8以上的版本，才可以使用Spring框架
>
> 简化开发
>
> - IOC：Spring实现了IoC控制反转思想
> - AOP
>   - 事务处理
>
> 整合框架
>
> - Mybatis
> - MybatisPlus
> - Struts
> - Struts2
> - Hibernate
>
> Spring 全家桶包含很多技术，但所有技术都依赖Spring Framework执行
>
> ![c70ae6df-048e-4aba-8848-6672a43d7b4d](https://gitee.com/AnotherBloodc/typora/raw/master/IMG/c70ae6df-048e-4aba-8848-6672a43d7b4d-20260315023718-29y5cy7.png)Spring Boot：在Spring的基础上继续简化开发流程Spring Cloud：分布式开发框架
>
> Spring可以起到管理对象的作用，体现在[Spring Framework](Spring%20Framework.md)

# AOP

> 是一种编程思想，名字为面向切面编程
>
> 此思想实现的代码的相互关联性变得清晰，改代码的时候就不用一连串改一大堆地方，过去写好的代码不会在未来修改时变得麻烦
>
> 依赖于[Spring Framework](Spring%20Framework.md)中提到的核心容器的实现

# IoC/DI

> 是一种编程思想，叫控制反转，意思是在需要用到某个类的对象时，不用new进行创建，通过外部提供
>
> 好处是让代码之间的耦合性降低，可以动态的调整需要使用的对象，而不是用new固定一个对象值写死
>
> Spring提供了一个IoC容器，实现了从主动new产生对象，变成了由IoC容器产生对象
>
> DI：从Ioc容器中获取到的Bean会自动绑定所有的依赖关系，DI会管理好Bean与Bean之间的关系，减少了改动代码的代价

## Ioc容器

> 负责对象的创建，初始化等一系列工作，所有的对象在IoC容器中，统一称为Bean
>
> 在容器中建立Bean与Bean之间的依赖关系的连接，这个过程称为依赖注入
>
> 依赖注入可以让代码的耦合性降低，因为从手动让Bean之间相互关联，变成了统一有IoC容器来管理Bean与Bean之间的关系

![QQ20260315-043853](https://gitee.com/AnotherBloodc/typora/raw/master/IMG/QQ20260315-043853-20260315043910-y7xhsco.png)
