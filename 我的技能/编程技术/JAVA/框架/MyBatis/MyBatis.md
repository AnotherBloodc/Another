# MyBatis

# 缓存

> 大部分ORM框架都支持缓存，比如Hibernate就支持1级缓存和2级缓存，缓存启到的作用是把数据库的数据缓存到JVM内存中，减少和数据库的交互来提高查询速度，MyBatis也可以整合其他缓存技术

## 1级缓存

> 默认开启，和SqlSession同级，也就是说使用同一个SqlSession来执行同一条SQL和参数是，才有可能使用到缓存
>
> 当SqlSession执行了Delete，Update，Insert时，缓存会被清除

### 1级缓存在哪？

MyBatis中，处理的类都是Cache的实现类，主要实现缓存的是`PerpetualCache`​类  
此类中维护了一个`Map<Object，Object> cache = new HashMap<Object，Object>()`​结构来缓存数据  
而其他缓存类只是用了装饰模式对`PerpetualCache`​类做了加强  
比如`LruCache`​在`PerpetualCache`的基础上新增了把最近很少使用的数据清除的策略，当缓存上限时，就会删除最少使用的数据

‍
