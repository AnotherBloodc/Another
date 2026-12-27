# JAVA

- 📄 [前端](前端.md)
- 🍩 [图形化](图形化.md)
  - ⛈️ [AWT](AWT.md)
- 🥙 [框架](框架.md)
  - 🥩 [Spring](Spring.md)
    - 📄 [Spring Framework](Spring%20Framework.md)
  - 🧆 [MyBatis](我的技能/编程技术/JAVA/框架/MyBatis.md)
    - 😷 [MyBatis](我的技能/编程技术/JAVA/框架/MyBatis/MyBatis.md)
    - 🐌 [MyBatisPlus](MyBatisPlus.md)
      - 🌴 [问题](问题.md)
      - 😀 [注解](注解.md)
- 🥞 [基础](我的技能/编程技术/JAVA/基础.md)
  - 📄 [HTTP](HTTP.md)

### **一、基础阶段（0-1 年）：掌握编程范式与核心语法**

**核心目标**：能用 Java 解决简单问题，理解面向对象编程思想。

#### **1. 核心语法与数据结构**

- **基础语法**：变量、数据类型（基本类型 vs 引用类型）、控制流（if-else、循环）、异常处理（try-catch）。
- **面向对象**：类、对象、继承、多态、封装、抽象类、接口。
- **常用类库**：
  - `String`​、`StringBuilder`​、`Date`​、`Calendar`
  - 集合框架：`ArrayList`​、`LinkedList`​、`HashMap`​、`HashSet`（原理：数组 + 链表 / 红黑树）。
- **算法基础**：排序（冒泡、快速排序）、查找（二分法）、递归。

#### **2. 开发工具与环境**

- **IDE**：Eclipse、IntelliJ IDEA（推荐）的基本使用。
- **版本控制**：Git 常用命令（clone、add、commit、push）。
- **Maven/Gradle**：依赖管理（如引入 `fastjson`​、`lombok`）。

#### **3. 输入输出与文件操作**

- **IO 流**：
  - 字节流（`FileInputStream`​、`FileOutputStream`）
  - 字符流（`FileReader`​、`FileWriter`）
  - 缓冲流（`BufferedReader`​、`BufferedWriter`）。
- **文件操作**：文件读写、目录遍历。

#### **4. 数据库基础**

- **SQL**：增删改查（CRUD）、多表连接、索引优化。
- **JDBC**：连接 MySQL/Oracle，执行 SQL 语句。

#### **典型应用场景**

- 命令行工具（如文件批量重命名）。
- 简单 Web 应用（如基于 Servlet 的用户登录系统）。
- 数据处理脚本（如 Excel 数据清洗）。

### **二、中级阶段（1-3 年）：构建企业级应用的核心能力**

**核心目标**：能独立开发完整模块，理解 Java 生态与设计模式。

#### **1. 多线程与并发编程**

- **线程基础**：`Thread`​、`Runnable`​、`Callable`​、线程池（`ExecutorService`）。
- **并发工具**：`Lock`​、`Semaphore`​、`CountDownLatch`​、`ConcurrentHashMap`。
- **JUC 包**：原子类（`AtomicInteger`​）、阻塞队列（`LinkedBlockingQueue`）。
- **内存模型**：`volatile`​、`synchronized` 原理。

#### **2. Web 开发框架**

- **Spring 全家桶**：
  - Spring Core（IoC、AOP）
  - Spring MVC（请求映射、参数绑定）
  - Spring Boot（自动配置、Starter 依赖）。
- **数据库访问**：
  - MyBatis（SQL 映射）
  - Spring Data JPA（简化 CRUD）。
- **前端技术**：HTML、CSS、JavaScript 基础，Thymeleaf 模板引擎。

#### **3. 设计模式与代码优化**

- **常用模式**：单例、工厂、代理、观察者、责任链。
- **代码质量**：
  - 单元测试（JUnit、Mockito）
  - 代码规范（阿里巴巴 Java 开发手册）
  - 性能调优（JProfiler 分析内存泄漏）。

#### **4. 分布式基础**

- **微服务概念**：服务注册与发现（Eureka、Nacos）。
- **API 网关**：Spring Cloud Gateway。
- **消息队列**：RabbitMQ/Kafka（异步通信、削峰填谷）。

#### **典型应用场景**

- 企业级 Web 系统（如电商订单模块）。
- 高并发服务（如秒杀系统）。
- 微服务架构（如用户服务、商品服务）。

### **三、高级阶段（3 年 +）：架构设计与性能优化**

**核心目标**：能设计高可用、高性能的分布式系统，解决复杂技术问题。

#### **1. 分布式架构**

- **服务治理**：
  - 服务注册与发现（Consul、Etcd）
  - 负载均衡（Ribbon、Nginx）
  - 熔断限流（Sentinel、Hystrix）。
- **分布式事务**：TCC、Seata。
- **分布式缓存**：Redis（集群、哨兵模式）、Memcached。

#### **2. 高并发与性能优化**

- **JVM 调优**：
  - 内存模型（堆、栈、方法区）
  - GC 算法（CMS、G1）
  - 常用工具（jstat、jmap、Arthas）。
- **数据库优化**：
  - 索引优化（B + 树原理）
  - 分库分表（ShardingSphere）
  - 读写分离。
- **高并发框架**：Netty（高性能网络编程）。

#### **3. 云原生与容器化**

- **Docker**：镜像构建、容器编排。
- **Kubernetes**：服务部署、自动扩缩容。
- **DevOps**：CI/CD（Jenkins、GitLab CI）。

#### **4. 高级框架与中间件**

- **搜索引擎**：Elasticsearch（全文检索）。
- **分布式日志**：ELK 栈（Elasticsearch + Logstash + Kibana）。
- **分布式链路追踪**：Skywalking、Zipkin。

#### **5. 技术选型与架构设计**

- **架构模式**：
  - 单体架构 → 微服务 → 服务网格（Istio）
  - 分层架构（表现层、业务层、数据层）。
- **领域驱动设计（DDD）** ：聚合根、值对象、仓储模式。

#### **典型应用场景**

- 大型电商平台（如淘宝订单系统）。
- 金融交易系统（高并发、强一致性）。
- 数据中台（数据采集、清洗、分析）。

### **四、技术演进路径（从基础到高级）**

1. **基础阶段**（0-1 年）：
   - 掌握 Java 核心语法，能写简单程序。
   - 理解面向对象思想，会用集合框架。
   - 完成数据库增删改查。
2. **中级阶段**（1-3 年）：
   - 精通 Spring/Spring Boot，能开发 Web 应用。
   - 理解多线程与并发编程，解决线程安全问题。
   - 掌握数据库优化，能设计高可用架构。
3. **高级阶段**（3 年 +）：
   - 设计微服务架构，解决分布式系统问题。
   - 精通性能调优（JVM、数据库、缓存）。
   - 主导技术选型，推动技术栈升级。

### **五、实战建议**

1. **基础阶段**：
   - 做一个命令行工具（如学生信息管理系统）。
   - 用 Servlet 手写一个简单 Web 框架。
2. **中级阶段**：
   - 开发一个完整的电商系统（含用户、商品、订单模块）。
   - 实现一个分布式锁（基于 Redis 或 ZooKeeper）。
3. **高级阶段**：
   - 设计一个高并发的秒杀系统（支持 10 万 QPS）。
   - 搭建微服务架构（Spring Cloud + Kubernetes）。

通过这三个阶段的技术积累，你将从一个 Java 初学者成长为能独立架构和实现复杂系统的技术专家。
