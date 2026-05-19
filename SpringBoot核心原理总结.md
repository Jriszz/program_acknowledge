# Spring Boot 核心原理总结

## 一、Spring Boot 概述

Spring Boot 是基于 Spring Framework 的快速开发框架，核心目标：

- **自动配置（Auto-Configuration）**：根据 classpath 中的依赖自动装配 Bean
- **起步依赖（Starter）**：一站式依赖管理，消除版本冲突
- **内嵌容器**：内嵌 Tomcat/Jetty/Undertow，无需部署 WAR 包
- **生产级特性**：健康检查、指标监控、外部化配置开箱即用

**Spring Boot vs Spring Framework：**

| 特性 | Spring Framework | Spring Boot |
|------|------------------|-------------|
| 配置方式 | 大量 XML / Java Config | 自动配置 + 属性文件 |
| 应用部署 | 需要 Servlet 容器 | 内嵌容器，`java -jar` 直接运行 |
| 依赖管理 | 手动管理版本 | Starter POM 自动管理 |
| 微服务支持 | 需要手动集成 | Spring Cloud 一站式方案 |

---

## 二、核心原理

### 2.1 @SpringBootApplication 启动注解

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`@SpringBootApplication` 是一个组合注解，拆解如下：

```java
@SpringBootConfiguration    // 本质就是 @Configuration，标记当前类是配置类
@EnableAutoConfiguration    // 核心：开启自动配置机制
@ComponentScan              // 扫描当前包及子包下的 @Component/@Service/@Repository 等
public @interface SpringBootApplication { ... }
```

**面试问题：@SpringBootApplication 的三个注解各自的作用？**

> - `@SpringBootConfiguration`：声明当前类是配置类，等价于 `@Configuration`
> - `@EnableAutoConfiguration`：触发自动配置机制，通过 `spring.factories` / `AutoConfiguration.imports` 加载候选配置类
> - `@ComponentScan`：扫描主类所在包及子包的 Spring 组件，这是为什么主类要放在根包下的原因

---

### 2.2 自动配置原理（Auto-Configuration）

自动配置是 Spring Boot 最核心的特性。

**完整流程：**

```
main() 启动
  → SpringApplication.run()
    → 创建 ApplicationContext（默认 ServletWebServerApplicationContext）
      → @EnableAutoConfiguration 生效
        → AutoConfigurationImportSelector.selectImports()
          → 加载 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
            （Spring Boot 2.x 使用 META-INF/spring.factories）
          → 读取所有自动配置类的全限定名（约 150+ 个）
          → 根据 @Conditional 系列条件注解进行过滤
            → 满足条件的配置类被注册为 Bean
```

**@Conditional 条件装配注解：**

| 注解 | 生效条件 |
|------|----------|
| `@ConditionalOnClass` | classpath 中存在指定类 |
| `@ConditionalOnMissingClass` | classpath 中不存在指定类 |
| `@ConditionalOnBean` | 容器中已存在指定 Bean |
| `@ConditionalOnMissingBean` | 容器中不存在指定 Bean（最常用） |
| `@ConditionalOnProperty` | 配置文件中指定属性满足条件 |
| `@ConditionalOnWebApplication` | 当前是 Web 应用 |

**以 DataSource 自动配置为例：**

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)          // classpath 有 DataSource
@ConditionalOnMissingBean(DataSource.class)     // 用户没自己定义
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource(DataSourceProperties properties) {
        return DataSourceBuilder.create()
            .url(properties.getUrl())
            .username(properties.getUsername())
            .password(properties.getPassword())
            .build();
    }
}
```

**面试问题：Spring Boot 自动配置的原理是什么？**

> 启动时通过 `@EnableAutoConfiguration` 导入 `AutoConfigurationImportSelector`，它从 `AutoConfiguration.imports`（或 `spring.factories`）中读取所有候选自动配置类。然后逐一通过 `@ConditionalOnXxx` 条件注解进行过滤，只有满足条件的配置类才会被实例化并注册到容器。**核心思想是"约定优于配置" + "按条件装配"**。

**面试问题：如何自定义一个 Starter？**

> 1. 创建 `xxx-spring-boot-starter` 模块（只做依赖聚合）和 `xxx-spring-boot-autoconfigure` 模块（包含自动配置逻辑）
> 2. 在 autoconfigure 模块编写 `@AutoConfiguration` 类，配合 `@ConditionalOnClass` / `@ConditionalOnMissingBean`
> 3. 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中注册配置类全限定名
> 4. 在 Starter 模块的 `pom.xml` 中依赖 autoconfigure 模块和相关第三方库

---

### 2.3 SpringApplication 启动流程

`SpringApplication.run()` 的核心执行步骤：

```java
public ConfigurableApplicationContext run(String... args) {
    // 1. 创建并启动 StopWatch（计时器）
    StopWatch stopWatch = new StopWatch();
    stopWatch.start();

    // 2. 获取 SpringApplicationRunListeners，触发 starting 事件
    //    （用于最早的初始化 hook，如日志初始化）

    // 3. 准备 Environment（环境变量、配置文件、命令行参数）
    //    加载顺序：defaults → application.properties/yml → 命令行参数（后者覆盖前者）

    // 4. 创建 ApplicationContext（根据应用类型选择实现类）
    //    - Servlet Web → AnnotationConfigServletWebServerApplicationContext
    //    - Reactive Web → AnnotationConfigReactiveWebServerApplicationContext
    //    - 非 Web → AnnotationConfigApplicationContext

    // 5. 准备上下文（将 Environment 绑定到 Context，执行 initializers）

    // 6. 刷新上下文（refresh）—— 最核心的步骤
    //    - 解析 @Configuration 类
    //    - 注册 BeanDefinition
    //    - 执行 BeanFactoryPostProcessor
    //    - 注册 BeanPostProcessor
    //    - 实例化所有单例 Bean（懒加载除外）
    //    - 内嵌 Web 容器启动

    // 7. 执行 Runner（CommandLineRunner / ApplicationRunner）

    // 8. 发布 started 事件

    stopWatch.stop();
    return context;
}
```

**关键启动事件的执行顺序：**

```
ApplicationStartingEvent
  → ApplicationEnvironmentPreparedEvent
    → ApplicationContextInitializedEvent
      → ApplicationPreparedEvent
        → ContextRefreshedEvent
          → ServletWebServerInitializedEvent
            → ApplicationStartedEvent
              → ApplicationReadyEvent
```

**面试问题：ApplicationRunner 和 CommandLineRunner 的区别？**

> 两者都在应用启动完成后执行，用于初始化操作。`CommandLineRunner` 接收原始的 `String[] args`，`ApplicationRunner` 接收封装后的 `ApplicationArguments`（提供 `getOptionValues()` 等便捷方法）。多个 Runner 可用 `@Order` 控制执行顺序。

---

### 2.4 外部化配置与绑定机制

Spring Boot 的配置加载有一个明确的**优先级顺序**（高优先级覆盖低优先级）：

```
1. 命令行参数（--server.port=8081）
2. JNDI 属性
3. Java 系统属性（System.getProperties()）
4. 操作系统环境变量
5. jar 包外 application-{profile}.properties/yml
6. jar 包内 application-{profile}.properties/yml
7. jar 包外 application.properties/yml
8. jar 包内 application.properties/yml
9. @ConfigurationProperties 的默认值
```

**@ConfigurationProperties 绑定：**

```java
@ConfigurationProperties(prefix = "app.datasource")
public class DataSourceProperties {
    private String url;
    private String username;
    private int maxPoolSize = 10;  // 默认值
    private Duration timeout = Duration.ofSeconds(30);  // 支持 Duration 类型
    // getter/setter ...
}
```

```yaml
# application.yml
app:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    max-pool-size: 20       # 支持 relaxed binding：maxPoolSize / max_pool_size / max-pool-size 都可以
    timeout: 30s             # 自动转换为 Duration
```

**Relaxed Binding 规则：**

| 属性写法 | 是否有效 |
|----------|----------|
| `app.datasource.max-pool-size` | ✅（properties/yml 推荐） |
| `app.datasource.maxPoolSize` | ✅（驼峰） |
| `app.datasource.max_pool_size` | ✅（下划线） |
| `APP_DATASOURCE_MAX_POOL_SIZE` | ✅（环境变量） |

**面试问题：@Value 和 @ConfigurationProperties 的区别？**

> | 特性 | @Value | @ConfigurationProperties |
> |------|--------|--------------------------|
> | 绑定方式 | 逐个字段注入 | 批量绑定到 POJO |
> | Relaxed Binding | 不支持 | 支持 |
> | SpEL 表达式 | 支持 | 不支持 |
> | 类型安全 | 弱（运行时报错） | 强（启动时校验） |
> | 适用场景 | 少量配置值 | 一组相关配置 |

---

### 2.5 Bean 生命周期

Spring Bean 的完整生命周期：

```
1. 解析配置类 / 扫描组件
   → 生成 BeanDefinition（Bean 的元数据描述）

2. BeanFactoryPostProcessor 执行
   → 可以修改 BeanDefinition（如 PropertySourcesPlaceholderConfigurer 替换 ${} 占位符）

3. 实例化（Instantiation）
   → 通过反射调用构造方法创建对象

4. 属性填充（Populate）
   → 注入 @Autowired / @Value 依赖

5. Aware 接口回调
   → BeanNameAware / BeanFactoryAware / ApplicationContextAware

6. BeanPostProcessor#postProcessBeforeInitialization
   → @PostConstruct 注解的方法在此阶段执行（CommonAnnotationBeanPostProcessor）

7. InitializingBean#afterPropertiesSet()
   → 自定义初始化方法（@Bean(initMethod="xxx")）

8. BeanPostProcessor#postProcessAfterInitialization
   → AOP 代理在此阶段生成（AbstractAutoProxyCreator）

9. Bean 就绪，可被使用

10. 容器关闭时
    → @PreDestroy → DisposableBean#destroy() → 自定义 destroy 方法
```

**面试问题：Bean 的实例化和初始化有什么区别？**

> **实例化**是调用构造方法创建对象（内存分配），**初始化**是设置属性值、执行回调方法让 Bean 达到可用状态。实例化在前，初始化在后。AOP 代理在初始化阶段的后置处理中生成，而不是实例化阶段。

**面试问题：BeanFactory 和 ApplicationContext 的区别？**

> | 特性 | BeanFactory | ApplicationContext |
> |------|------------|---------------------|
> | Bean 加载 | 懒加载（首次使用时创建） | 预加载（启动时创建所有单例） |
> | 国际化 | 不支持 | 支持 MessageSource |
> | 事件发布 | 不支持 | 支持 ApplicationEvent |
> | AOP 集成 | 需手动注册 | 自动集成 |
> | 资源访问 | 需手动 | 自动支持 ResourceLoader |
> | 实际开发 | 基本不直接使用 | Spring Boot 默认容器 |

---

### 2.6 依赖注入与解决循环依赖

**注入方式对比：**

```java
// 1. 构造器注入（Spring 官方推荐）—— 保证不可变性和完整性
@Service
public class OrderService {
    private final UserRepository userRepo;
    private final PaymentService paymentService;

    public OrderService(UserRepository userRepo, PaymentService paymentService) {
        this.userRepo = userRepo;
        this.paymentService = paymentService;
    }
}

// 2. Setter 注入 —— 适合可选依赖
@Service
public class OrderService {
    private NotificationService notificationService;

    @Autowired
    public void setNotificationService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}

// 3. 字段注入（不推荐）—— 隐藏依赖关系，难以测试
@Service
public class OrderService {
    @Autowired
    private UserRepository userRepo;  // 无法声明为 final
}
```

**循环依赖与三级缓存：**

```java
@Service
public class A {
    @Autowired
    private B b;
}

@Service
public class B {
    @Autowired
    private A a;
}
```

Spring 通过**三级缓存**解决单例 Bean 的循环依赖：

| 缓存 | 名称 | 存储内容 |
|------|------|----------|
| 一级缓存 | `singletonObjects` | 完全初始化好的 Bean |
| 二级缓存 | `earlySingletonObjects` | 提前暴露的 Bean（可能被 AOP 代理） |
| 三级缓存 | `singletonFactories` | Bean 的 ObjectFactory（用于生成代理） |

**解决流程：**

```
1. 创建 A，实例化后将其 ObjectFactory 放入三级缓存
2. 填充 A 的属性，发现依赖 B
3. 创建 B，实例化后将其 ObjectFactory 放入三级缓存
4. 填充 B 的属性，发现依赖 A
5. 从三级缓存获取 A 的 ObjectFactory，调用 getObject()
   - 如果 A 需要 AOP 代理，返回代理对象；否则返回原始对象
   - 将结果放入二级缓存，移除三级缓存
6. B 完成初始化，放入一级缓存
7. A 拿到完整的 B，完成初始化，放入一级缓存
```

**面试问题：为什么需要三级缓存而不是两级？**

> 二级缓存也能解决循环依赖，但无法优雅处理 AOP 场景。三级缓存存储的是 `ObjectFactory`，只有在真正被循环引用时才决定是否创建代理对象。这样可以保证：1）没有被循环依赖的 Bean 不需要提前创建代理；2）被循环依赖的 Bean 只创建一次代理（通过二级缓存去重）。**三级缓存是为了延迟代理创建的决策**。

**面试问题：哪些情况下循环依赖无法解决？**

> - **构造器注入**的循环依赖：构造器注入要求在实例化时就拿到依赖，此时还没到填充属性阶段，无法提前暴露半成品
> - **原型（prototype）作用域**的 Bean：Spring 不会缓存原型 Bean，因此无法通过三级缓存解决
> - `@Async` 标注的 Bean：`@Async` 使用的是 `AsyncAnnotationBeanPostProcessor`，它不是 `SmartInstantiationAwareBeanPostProcessor`，无法提前暴露代理

---

### 2.7 AOP 面向切面编程

**核心概念：**

| 概念 | 说明 |
|------|------|
| JoinPoint | 连接点，程序执行的某个点（Spring AOP 中仅支持方法执行） |
| Pointcut | 切入点，定义在哪些 JoinPoint 上生效 |
| Advice | 通知，定义在切入点上的操作（Before/After/Around 等） |
| Aspect | 切面，Pointcut + Advice 的组合 |
| Target | 目标对象，被代理的原始对象 |
| Proxy | 代理对象，包含目标对象并增强其行为 |

**Spring AOP 的两种代理方式：**

| 方式 | JDK 动态代理 | CGLIB 代理 |
|------|-------------|------------|
| 条件 | 目标类实现了接口 | 目标类未实现接口（或被强制指定） |
| 原理 | `java.lang.reflect.Proxy` 生成接口的实现类 | 生成目标类的子类 |
| 限制 | 只能代理接口方法 | 不能代理 final 类/方法 |
| 性能 | 生成快，调用稍慢 | 生成慢，调用快 |

```java
@Aspect
@Component
public class LogAspect {

    @Pointcut("execution(* com.example.service..*.*(..))")
    public void serviceLayer() {}

    @Before("serviceLayer()")
    public void before(JoinPoint jp) {
        log.info("调用: {}.{}()", jp.getSignature().getDeclaringTypeName(),
                 jp.getSignature().getName());
    }

    @Around("serviceLayer()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();  // 执行目标方法
        long elapsed = System.currentTimeMillis() - start;
        log.info("耗时: {}ms", elapsed);
        return result;
    }
}
```

**面试问题：Spring AOP 和 AspectJ 的区别？**

> | 特性 | Spring AOP | AspectJ |
> |------|-----------|---------|
> | 实现方式 | 运行时代理（动态代理） | 编译时/加载时织入（字节码增强） |
> | 织入能力 | 仅方法执行 | 方法、字段、构造器、静态方法等 |
> | 性能 | 每次调用经过代理 | 编译期完成，无运行时开销 |
> | 依赖 | 只需 Spring | 需要 AspectJ 编译器/Agent |
> | 适用场景 | 大部分业务场景 | 需要细粒度织入的场景 |

---

### 2.8 事件机制

Spring 的事件机制基于观察者模式，用于解耦组件间通信。

```java
// 1. 定义事件
public class OrderCreatedEvent extends ApplicationEvent {
    private final Order order;
    public OrderCreatedEvent(Object source, Order order) {
        super(source);
        this.order = order;
    }
}

// 2. 发布事件
@Service
public class OrderService {
    @Autowired
    private ApplicationEventPublisher publisher;

    public void createOrder(Order order) {
        // 保存订单...
        publisher.publishEvent(new OrderCreatedEvent(this, order));
    }
}

// 3. 监听事件
@Component
public class NotificationListener {

    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        // 发送通知...
    }

    @Async  // 异步监听，不阻塞主流程
    @EventListener
    public void sendWelcomeEmail(OrderCreatedEvent event) {
        // 发送邮件...
    }
}
```

**事件执行顺序：**

```
同步监听器按 @Order 顺序执行，默认按注册顺序
@Async 异步监听器提交到线程池，不阻塞发布者
@TransactionalEventListener 在事务提交后才触发（phase = AFTER_COMMIT）
```

---

### 2.9 内嵌 Web 容器

Spring Boot 启动内嵌容器的核心流程：

```
SpringApplication.run()
  → createApplicationContext() → ServletWebServerApplicationContext
    → refresh() → onRefresh()
      → createWebServer()
        → 从容器获取 ServletWebServerFactory（如 TomcatServletWebServerFactory）
          → factory.getWebServer(servletContext)
            → new Tomcat() → 配置 Connector/Engine/Host/Context
              → tomcat.start()
```

**切换容器只需更换 Starter 依赖：**

```xml
<!-- 默认：Tomcat -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 排除 Tomcat -->
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<!-- 使用 Undertow（高并发场景推荐） -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-undertow</artifactId>
</dependency>
```

**容器对比：**

| 特性 | Tomcat | Jetty | Undertow |
|------|--------|-------|----------|
| 默认线程模型 | BIO/NIO | NIO | NIO/XNIO |
| 内存占用 | 中等 | 较低 | 最低 |
| 高并发性能 | 良好 | 良好 | 优秀 |
| WebSocket | 支持 | 支持 | 支持 |
| 适用场景 | 通用 | 长连接/嵌入式 | 高并发/微服务 |

---

### 2.10 Spring Boot Actuator

Actuator 提供**生产级监控能力**：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,env,beans,loggers
  endpoint:
    health:
      show-details: always
```

**核心端点：**

| 端点 | 作用 |
|------|------|
| `/actuator/health` | 健康检查（可集成数据库、Redis、MQ 等） |
| `/actuator/metrics` | 应用指标（JVM、HTTP 请求、Tomcat 线程等） |
| `/actuator/env` | 查看所有环境变量和配置属性 |
| `/actuator/beans` | 查看所有注册的 Bean |
| `/actuator/loggers` | 动态调整日志级别（无需重启） |
| `/actuator/threaddump` | 获取线程转储（排查死锁） |
| `/actuator/heapdump` | 导出堆转储（排查内存泄漏） |

**自定义健康检查：**

```java
@Component
public class RedisHealthIndicator extends AbstractHealthIndicator {
    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    @Override
    protected void doHealthCheck(Health.Builder builder) throws Exception {
        try {
            redisTemplate.ping();
            builder.up().withDetail("version", redisTemplate.getConnectionFactory());
        } catch (Exception e) {
            builder.down().withException(e);
        }
    }
}
```

---

## 三、常见面试题

---

### 3.1 Spring、Spring MVC、Spring Boot 的关系？

> - **Spring Framework**：基础框架，提供 IoC、AOP、事务管理等核心能力
> - **Spring MVC**：Spring 中的 Web 层框架，基于 Servlet API，处理 HTTP 请求/响应
> - **Spring Boot**：基于 Spring 的快速开发框架，提供自动配置、内嵌容器、Starter 等能力，降低 Spring 的使用门槛

---

### 3.2 @SpringBootApplication 注解的本质是什么？

> 它是三个注解的组合：
> - `@SpringBootConfiguration`：等价于 `@Configuration`，标记当前类是配置类
> - `@EnableAutoConfiguration`：触发自动配置，通过 `AutoConfigurationImportSelector` 加载候选配置类
> - `@ComponentScan`：扫描主类所在包及子包的 `@Component`、`@Service`、`@Repository` 等注解
>
> 这就是为什么启动类必须放在项目的根包下——`@ComponentScan` 默认扫描启动类所在的包。

---

### 3.3 Spring Boot 自动配置的完整原理？

> 1. `@EnableAutoConfiguration` 导入 `AutoConfigurationImportSelector`
> 2. `selectImports()` 方法从 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（2.x 用 `spring.factories`）读取所有候选自动配置类全限定名（约 150+ 个）
> 3. 通过 `@ConditionalOnClass`、`@ConditionalOnMissingBean` 等条件注解逐一过滤
> 4. 满足条件的配置类被注册为 Bean，完成自动装配
> 5. 用户自定义的 Bean 优先级更高（`@ConditionalOnMissingBean` 保证），可以通过 `@Configuration` 类覆盖默认配置
> 6. 使用 `--debug` 启动可以查看哪些自动配置生效/未生效及原因

---

### 3.4 Spring Boot 的配置文件加载顺序？

> `application.yml` / `application.properties` 加载位置优先级（从高到低）：
> 1. `config/` 子目录（jar 包外部）
> 2. 当前目录（jar 包外部）
> 3. `config/` 子目录（jar 包内部）
> 4. classpath 根目录（jar 包内部）
>
> Profile 文件（`application-{profile}.yml`）优先级高于默认文件，外部位置优先级高于内部位置。

---

### 3.5 @Value 和 @ConfigurationProperties 的区别？

> | 特性 | @Value | @ConfigurationProperties |
> |------|--------|--------------------------|
> | 绑定方式 | 逐个字段注入 | 批量绑定到 POJO |
> | Relaxed Binding | 不支持 | 支持（`max-pool-size` → `maxPoolSize`） |
> | SpEL 表达式 | 支持 | 不支持 |
> | 类型安全 | 弱（运行时报错） | 强（启动时校验） |
> | 适用场景 | 少量配置值 | 一组相关配置 |

---

### 3.6 SpringApplication.run() 的启动流程？

> 1. 创建 `StopWatch` 计时
> 2. 获取 `SpringApplicationRunListeners`，触发 `starting` 事件
> 3. 准备 `Environment`（加载配置文件、系统属性、命令行参数）
> 4. 根据应用类型创建 `ApplicationContext`（Servlet / Reactive / 非 Web）
> 5. 准备上下文（绑定 Environment，执行 initializers）
> 6. **刷新上下文（refresh）**——最核心步骤：解析配置类 → 注册 BeanDefinition → 执行 BeanFactoryPostProcessor → 注册 BeanPostProcessor → 实例化单例 Bean → 启动内嵌 Web 容器
> 7. 执行 `CommandLineRunner` / `ApplicationRunner`
> 8. 发布 `ApplicationReadyEvent`

---

### 3.7 Bean 的完整生命周期？

> ```
> BeanDefinition 注册
>   → BeanFactoryPostProcessor 修改元数据
>     → 实例化（构造方法）
>       → 属性填充（@Autowired / @Value）
>         → Aware 接口回调（BeanNameAware / ApplicationContextAware）
>           → BeanPostProcessor#postProcessBeforeInitialization
>             → @PostConstruct
>               → InitializingBean#afterPropertiesSet()
>                 → 自定义 init-method
>                   → BeanPostProcessor#postProcessAfterInitialization（AOP 代理在此生成）
>                     → Bean 就绪
>                       → @PreDestroy → DisposableBean#destroy() → 自定义 destroy-method
> ```

---

### 3.8 BeanFactory 和 ApplicationContext 的区别？

> | 特性 | BeanFactory | ApplicationContext |
> |------|------------|---------------------|
> | Bean 加载 | 懒加载（首次使用时创建） | 预加载（启动时创建所有单例） |
> | 国际化 | 不支持 | 支持 MessageSource |
> | 事件发布 | 不支持 | 支持 ApplicationEvent |
> | AOP 集成 | 需手动注册 | 自动集成 |
> | 资源访问 | 需手动 | 自动支持 ResourceLoader |
> | 实际开发 | 基本不直接使用 | Spring Boot 默认容器 |

---

### 3.9 Bean 的作用域有哪些？

> | 作用域 | 说明 |
> |--------|------|
> | `singleton`（默认） | 整个容器中只有一个实例 |
> | `prototype` | 每次获取都创建新实例 |
> | `request` | 每个 HTTP 请求一个实例（仅 Web 应用） |
> | `session` | 每个 HTTP Session 一个实例（仅 Web 应用） |
> | `application` | 整个 ServletContext 一个实例（仅 Web 应用） |
>
> **注意**：如果一个 singleton Bean 注入了 prototype Bean，prototype 只会注入一次。解决方案：使用 `@Lookup` 方法注入或 `ObjectProvider<T>`。

---

### 3.10 三级缓存如何解决循环依赖？

> | 缓存 | 名称 | 存储内容 |
> |------|------|----------|
> | 一级 | `singletonObjects` | 完全初始化好的 Bean |
> | 二级 | `earlySingletonObjects` | 提前暴露的 Bean（可能已被 AOP 代理） |
> | 三级 | `singletonFactories` | Bean 的 ObjectFactory（延迟决定是否创建代理） |
>
> 流程：A 实例化后将其 ObjectFactory 放入三级缓存 → A 填充属性时发现依赖 B → B 实例化后放入三级缓存 → B 填充属性时从三级缓存获取 A 的工厂，决定是否需要代理 → 结果放入二级缓存 → B 完成后放入一级缓存 → A 拿到 B 完成初始化。
>
> **为什么需要三级而不是两级？** 三级缓存存储 `ObjectFactory`，延迟代理创建决策。只有被循环引用的 Bean 才需要提前创建代理，且通过二级缓存保证代理只创建一次。

---

### 3.11 哪些情况循环依赖无法解决？

> - **构造器注入**：实例化时就需要依赖，还没到属性填充阶段，无法提前暴露半成品
> - **prototype 作用域**：Spring 不缓存 prototype Bean
> - **@Async 标注的 Bean**：`AsyncAnnotationBeanPostProcessor` 不是 `SmartInstantiationAwareBeanPostProcessor`，无法提前暴露代理
> - 解决方案：重构设计消除循环依赖，或使用 `@Lazy` 延迟注入

---

### 3.12 Spring 如何解决并发下的 Bean 创建问题？

> 单例 Bean 的创建使用三级缓存 + **双重检查锁（DCL）**。`getSingleton()` 方法中使用 `synchronized` 保证同一时刻只有一个线程能创建某个 Bean。其他线程会通过 `isSingletonCurrentlyInCreation()` 判断该 Bean 正在创建中，等待创建完成后从一级缓存获取。

---

### 3.13 JDK 动态代理和 CGLIB 代理的区别？

> | 方式 | JDK 动态代理 | CGLIB 代理 |
> |------|-------------|------------|
> | 条件 | 目标类实现了接口 | 目标类未实现接口 |
> | 原理 | `Proxy.newProxyInstance()` 生成接口实现类 | 生成目标类的子类（字节码增强） |
> | 限制 | 只能代理接口方法 | 不能代理 final 类/方法 |
> | 性能 | 生成快，调用稍慢 | 生成慢，调用快 |
>
> Spring Boot 2.x 起默认使用 CGLIB（`spring.aop.proxy-target-class=true`），即使目标类实现了接口也会用 CGLIB。

---

### 3.14 Spring AOP 和 AspectJ 的区别？

> | 特性 | Spring AOP | AspectJ |
> |------|-----------|---------|
> | 实现方式 | 运行时动态代理 | 编译时/加载时字节码织入 |
> | 织入能力 | 仅方法执行 | 方法、字段、构造器、静态方法等 |
> | 性能 | 每次调用经过代理链 | 编译期完成，无运行时开销 |
> | 依赖 | 只需 Spring | 需要 AspectJ 编译器或 Agent |
>
> Spring AOP 是**基于代理**的轻量实现，足够覆盖大多数业务场景。

---

### 3.15 Filter、Interceptor、AOP 的区别和执行顺序？

> | 层级 | 技术 | 作用范围 | 能否获取 Handler 信息 |
> |------|------|----------|----------------------|
> | Servlet 层 | Filter | 所有请求（包括静态资源） | 不能 |
> | Spring MVC 层 | HandlerInterceptor | 仅 Controller 请求 | 能（HandlerMethod） |
> | 业务层 | AOP | Spring 管理的 Bean 方法 | 能（方法签名、参数） |
>
> **执行顺序：**
> ```
> 请求进入
>   → Filter#doFilter()
>     → DispatcherServlet
>       → HandlerInterceptor#preHandle()
>         → Controller 方法
>           → AOP @Before
>             → 目标方法执行
>           → AOP @AfterReturning / @AfterThrowing
>         → HandlerInterceptor#postHandle()
>       → 视图渲染
>     → HandlerInterceptor#afterCompletion()
>   → Filter 退出
> ```
>
> **选择建议**：认证/鉴权用 Filter 或 Interceptor，日志/性能/事务用 AOP。

---

### 3.16 Spring MVC 的请求处理流程？

> ```
> 1. 客户端发送请求到 DispatcherServlet（前端控制器）
> 2. DispatcherServlet 查询 HandlerMapping，找到对应的 Handler（Controller 方法）
> 3. HandlerMapping 返回 HandlerExecutionChain（Handler + Interceptor 列表）
> 4. DispatcherServlet 调用 HandlerAdapter 执行 Handler
>    → 执行 Interceptor#preHandle()
>    → 执行 Controller 方法（参数解析、数据绑定、数据校验）
>    → 执行 Interceptor#postHandle()
> 5. Controller 返回 ModelAndView（或 @ResponseBody 直接序列化响应）
> 6. ViewResolver 解析视图（如果是视图渲染）
> 7. 渲染响应，执行 Interceptor#afterCompletion()
> 8. 返回响应给客户端
> ```

---

### 3.17 @RestController 和 @Controller 的区别？

> - `@Controller`：标记为 MVC 控制器，方法返回视图名（配合 ViewResolver 渲染页面）
> - `@RestController` = `@Controller` + `@ResponseBody`，方法返回值直接序列化为 JSON/XML 写入响应体
> - 在前后端分离项目中几乎全部使用 `@RestController`

---

### 3.18 Spring 事务传播行为有哪些？

> | 传播行为 | 说明 |
> |----------|------|
> | `REQUIRED`（默认） | 有事务就加入，没有就新建 |
> | `REQUIRES_NEW` | 总是新建事务，挂起当前事务 |
> | `NESTED` | 嵌套事务（Savepoint），外层回滚则内层也回滚 |
> | `SUPPORTS` | 有事务就加入，没有就非事务执行 |
> | `NOT_SUPPORTED` | 总是非事务执行，挂起当前事务 |
> | `MANDATORY` | 必须在事务中，否则抛异常 |
> | `NEVER` | 不能在事务中，否则抛异常 |

---

### 3.19 @Transactional 失效的常见场景？

> 1. **方法不是 public**：Spring AOP 默认只代理 public 方法
> 2. **同类内部调用**：`this.method()` 不经过代理对象，事务不生效。解决方案：注入自身、使用 `AopContext.currentProxy()` 或拆分到不同类
> 3. **异常被 catch 吞掉**：事务通知感知不到异常，不会回滚
> 4. **抛出 checked 异常**：默认只对 `RuntimeException` 和 `Error` 回滚，需要指定 `rollbackFor = Exception.class`
> 5. **数据库引擎不支持**：MySQL 的 MyISAM 不支持事务，需用 InnoDB
> 6. **未被 Spring 管理**：类没有加 `@Service` 等注解，不是 Spring Bean

---

### 3.20 @Transactional(readOnly = true) 有什么作用？

> - 标记事务为只读，数据库驱动可以进行优化（如 MySQL InnoDB 不加排他锁）
> - Hibernate/JPA 在只读事务中不会做脏检查（dirty checking），提升性能
> - 如果在只读事务中执行写操作，部分数据库会抛异常
> - **最佳实践**：查询方法都加上 `readOnly = true`

---

### 3.21 如何理解 Spring 的 IoC 容器？

> IoC（控制反转）是将对象的创建和依赖管理从程序代码中转移到外部容器。**控制**指的是对象生命周期和依赖关系的控制权，**反转**是指这个控制权从应用代码转移到了框架。IoC 容器（ApplicationContext）负责实例化、配置和组装 Bean，开发者只需通过注解或配置声明需要什么，容器负责提供。

---

### 3.22 Spring 中的设计模式有哪些？

> | 设计模式 | 应用场景 |
> |----------|----------|
> | 工厂模式 | `BeanFactory` / `ApplicationContext` 创建 Bean |
> | 单例模式 | Bean 默认 singleton 作用域 |
> | 代理模式 | AOP（JDK 动态代理 / CGLIB） |
> | 模板方法 | `JdbcTemplate`、`RestTemplate`、`RedisTemplate` |
> | 观察者模式 | `ApplicationEvent` / `@EventListener` 事件机制 |
> | 适配器模式 | `HandlerAdapter` 适配不同类型的 Handler |
> | 策略模式 | `ResourceLoader` 根据路径选择不同的 Resource 实现 |
> | 装饰器模式 | `BeanWrapper` 对 Bean 的包装和操作 |
> | 责任链模式 | Filter 链、Interceptor 链 |

---

### 3.23 @Component 和 @Bean 的区别？

> | 特性 | @Component | @Bean |
> |------|------------|-------|
> | 使用位置 | 标注在类上 | 标注在 `@Configuration` 类的方法上 |
> | 注册方式 | `@ComponentScan` 自动扫描 | 手动在配置类中声明 |
> | 适用场景 | 自己写的类 | 第三方库的类（无法加注解） |
> | Bean 名称 | 类名首字母小写 | 方法名（或 `@Bean("name")` 指定） |
> | 定制能力 | 较弱 | 可以在方法中编写复杂初始化逻辑 |

---

### 3.24 Spring Boot 如何实现条件装配？

> 通过 `@Conditional` 系列注解：
> - `@ConditionalOnClass`：classpath 中存在指定类时生效
> - `@ConditionalOnMissingClass`：classpath 中不存在指定类
> - `@ConditionalOnBean`：容器中已存在指定 Bean
> - `@ConditionalOnMissingBean`：容器中不存在指定 Bean（最常用，保证用户自定义优先）
> - `@ConditionalOnProperty`：配置属性满足指定值
> - `@ConditionalOnWebApplication` / `@ConditionalOnNotWebApplication`
> - `@ConditionalOnExpression`：SpEL 表达式为 true
>
> 本质是 `Condition` 接口的 `matches()` 方法在 Bean 注册前做判断。

---

### 3.25 Spring Boot 中的 Profile 如何使用？

> ```yaml
> # application.yml
> spring:
>   profiles:
>     active: dev  # 激活 dev 环境
> ```
>
> ```yaml
> # application-dev.yml
> server:
>   port: 8080
>
> # application-prod.yml
> server:
>   port: 80
> ```
>
> 激活方式（优先级从高到低）：
> 1. 命令行参数：`--spring.profiles.active=prod`
> 2. JVM 参数：`-Dspring.profiles.active=prod`
> 3. 环境变量：`SPRING_PROFILES_ACTIVE=prod`
> 4. 配置文件：`spring.profiles.active=dev`
>
> 还可以在代码层面使用 `@Profile("prod")` 控制 Bean 是否注册。

---

### 3.26 @Async 如何使用？注意事项？

> ```java
> @EnableAsync  // 启动类或配置类上开启
> @SpringBootApplication
> public class Application { ... }
>
> @Service
> public class EmailService {
>     @Async
>     public CompletableFuture<Void> sendEmail(String to) {
>         // 异步执行，不阻塞调用者
>         return CompletableFuture.completedFuture(null);
>     }
> }
> ```
>
> **注意事项：**
> 1. 必须加 `@EnableAsync` 开启异步支持
> 2. 同类内部调用 `@Async` 不生效（不走代理）
> 3. 默认使用 `SimpleAsyncTaskExecutor`（每次新建线程），生产环境应自定义线程池
> 4. 方法返回值只能是 `void` 或 `Future`/`CompletableFuture`

---

### 3.27 Spring Boot 如何自定义 Starter？

> **步骤：**
> 1. 创建 `xxx-spring-boot-autoconfigure` 模块，编写自动配置类：
>    ```java
>    @AutoConfiguration
>    @ConditionalOnClass(XxxService.class)
>    @EnableConfigurationProperties(XxxProperties.class)
>    public class XxxAutoConfiguration {
>        @Bean
>        @ConditionalOnMissingBean
>        public XxxService xxxService(XxxProperties props) {
>            return new XxxService(props.getHost(), props.getPort());
>        }
>    }
>    ```
> 2. 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中注册配置类全限定名
> 3. 创建 `xxx-spring-boot-starter` 模块，仅做依赖聚合（依赖 autoconfigure 模块和第三方库）
> 4. 使用方只需引入 starter 依赖即可自动装配

---

### 3.28 如何排查 Spring Boot 自动配置是否生效？

> 1. 启动时加 `--debug` 参数，控制台会打印 `CONDITIONS EVALUATION REPORT`，列出所有自动配置类的匹配/不匹配原因
> 2. 注入 `AutoConfigurationReport` 查看条件评估报告
> 3. 使用 Actuator 的 `/actuator/conditions` 端点查看
> 4. `/actuator/beans` 查看所有已注册的 Bean

---

### 3.29 Spring Boot 的异常处理机制？

> **全局异常处理：**
> ```java
> @RestControllerAdvice
> public class GlobalExceptionHandler {
>
>     @ExceptionHandler(MethodArgumentNotValidException.class)
>     public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException e) {
>         Map<String, String> errors = new HashMap<>();
>         e.getBindingResult().getFieldErrors()
>             .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
>         return ResponseEntity.badRequest().body(errors);
>     }
>
>     @ExceptionHandler(Exception.class)
>     public ResponseEntity<String> handleAll(Exception e) {
>         return ResponseEntity.status(500).body("内部错误");
>     }
> }
> ```
>
> **异常处理优先级：**
> 1. 方法级 `@ExceptionHandler`（当前 Controller 内）
> 2. 全局 `@RestControllerAdvice` / `@ControllerAdvice`
> 3. Spring 默认的 `BasicErrorController`（`/error` 路径）

---

### 3.30 Spring Boot 如何进行参数校验？

> ```java
> @PostMapping("/users")
> public User create(@Valid @RequestBody UserDTO dto) { ... }
>
> public class UserDTO {
>     @NotBlank(message = "用户名不能为空")
>     @Size(min = 3, max = 50)
>     private String username;
>
>     @Email(message = "邮箱格式不正确")
>     private String email;
>
>     @Min(value = 0, message = "年龄不能为负数")
>     @Max(value = 150)
>     private Integer age;
> }
> ```
>
> 校验失败会抛出 `MethodArgumentNotValidException`，在 `@RestControllerAdvice` 中统一捕获处理。底层使用 Hibernate Validator（Bean Validation 的实现）。

---

### 3.31 Spring Boot 如何配置跨域（CORS）？

> **方式一：全局配置**
> ```java
> @Configuration
> public class WebConfig implements WebMvcConfigurer {
>     @Override
>     public void addCorsMappings(CorsRegistry registry) {
>         registry.addMapping("/api/**")
>                 .allowedOrigins("https://example.com")
>                 .allowedMethods("GET", "POST", "PUT", "DELETE")
>                 .allowCredentials(true)
>                 .maxAge(3600);
>     }
> }
> ```
>
> **方式二：Controller 方法级别**
> ```java
> @CrossOrigin(origins = "https://example.com")
> @GetMapping("/api/data")
> public List<Data> getData() { ... }
> ```
>
> **方式三：Filter（最底层，优先级最高）**

---

### 3.32 Spring Boot 的日志体系？

> Spring Boot 默认使用 SLF4J + Logback 日志框架。
>
> ```yaml
> logging:
>   level:
>     root: INFO
>     com.example.service: DEBUG
>   file:
>     name: logs/app.log
>   logback:
>     rollingpolicy:
>       max-file-size: 10MB
>       max-history: 30
> ```
>
> **日志门面 vs 实现：**
> - **SLF4J**：日志门面（接口），统一 API
> - **Logback**：日志实现（Spring Boot 默认）
> - Spring Boot 自动将 Commons Logging、Log4j、JUL 的日志桥接到 SLF4J

---

### 3.33 Spring Boot 如何实现定时任务？

> ```java
> @EnableScheduling  // 启动类开启
> @SpringBootApplication
> public class Application { ... }
>
> @Component
> public class MyTask {
>     @Scheduled(fixedRate = 5000)           // 每 5 秒执行（从上次开始时间算起）
>     public void task1() { ... }
>
>     @Scheduled(cron = "0 0 2 * * ?")       // 每天凌晨 2 点
>     public void task2() { ... }
>
>     @Scheduled(fixedDelay = 3000)          // 上次执行完毕后 3 秒再执行
>     public void task3() { ... }
> }
> ```
>
> **注意**：默认单线程执行，如果任务耗时会长导致后续任务延迟。解决方案：配置自定义 `TaskScheduler` 线程池，或使用 `@Async` + `@Scheduled` 组合。

---

### 3.34 Spring 中的 @Lazy 注解有什么用？

> `@Lazy` 将 Bean 的创建延迟到首次使用时，而不是容器启动时。
>
> **典型场景：**
> - 解决循环依赖：在注入时加 `@Lazy`，Spring 会注入一个代理对象而不是立即创建真实 Bean
> - 加速启动：某些 Bean 初始化很耗时但使用频率低，可以用 `@Lazy` 延迟加载
>
> ```java
> @Service
> public class A {
>     @Autowired
>     @Lazy  // 注入 B 的代理对象，避免循环依赖
>     private B b;
> }
> ```

---

### 3.35 Spring Boot 如何实现统一响应格式？

> ```java
> // 统一响应体
> public class Result<T> {
>     private int code;
>     private String message;
>     private T data;
>
>     public static <T> Result<T> ok(T data) {
>         return new Result<>(200, "success", data);
>     }
>
>     public static <T> Result<T> error(int code, String msg) {
>         return new Result<>(code, msg, null);
>     }
> }
>
> // 结合 ResponseBodyAdvice 自动包装
> @RestControllerAdvice(basePackages = "com.example.controller")
> public class ResponseAdvice implements ResponseBodyAdvice<Object> {
>     @Override
>     public Object beforeBodyWrite(Object body, MethodParameter returnType,
>             MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> converterType,
>             ServerHttpRequest request, ServerHttpResponse response) {
>         if (body instanceof Result) return body;
>         if (body instanceof String) return JSON.toJSONString(Result.ok(body)); // String 特殊处理
>         return Result.ok(body);
>     }
> }
> ```

---

### 3.36 Spring Boot 的嵌入式容器启动原理？

> 在 `ApplicationContext.refresh()` 的 `onRefresh()` 阶段，`ServletWebServerApplicationContext` 调用 `createWebServer()`：
> 1. 从容器获取 `ServletWebServerFactory`（根据 classpath 自动配置，如引入了 `spring-boot-starter-tomcat` 则是 `TomcatServletWebServerFactory`）
> 2. 调用 `factory.getWebServer()` 创建并配置 Tomcat/Jetty/Undertow
> 3. 注册 `DispatcherServlet` 作为 Servlet
> 4. 在 `finishRefresh()` 时调用 `WebServer.start()` 启动容器
>
> 切换容器只需更换 Starter 依赖（排除默认的 Tomcat，引入 Jetty 或 Undertow）。

---

### 3.37 Spring Boot 如何优化启动速度？

> 1. **开启懒加载**：`spring.main.lazy-initialization=true`（启动时不创建 Bean，首次使用时创建）
> 2. **减少组件扫描范围**：`@ComponentScan(basePackages = "com.example")` 精确指定
> 3. **排除不需要的自动配置**：`@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`
> 4. **使用 Spring Boot 3.x 的 GraalVM Native Image**：编译为本地可执行文件，启动时间降到毫秒级
> 5. **临时禁用不需要的 Starter**（如 Actuator、DevTools）
> 6. **JVM 参数优化**：`-Xverify:none`（跳过字节码验证，仅开发环境）

---

## 四、核心注解速查

| 注解 | 作用 |
|------|------|
| `@SpringBootApplication` | 启动类组合注解 |
| `@Configuration` | 声明配置类 |
| `@Bean` | 在配置类中声明 Bean |
| `@Component` / `@Service` / `@Repository` | 组件扫描注册 |
| `@Autowired` | 自动注入依赖 |
| `@Qualifier` | 指定注入的 Bean 名称 |
| `@Value` | 注入配置值 |
| `@ConfigurationProperties` | 批量绑定配置到 POJO |
| `@ConditionalOnXxx` | 条件装配 |
| `@Profile` | 按环境激活 Bean |
| `@Scope` | 指定 Bean 作用域（singleton/prototype） |
| `@Transactional` | 声明事务 |
| `@Async` | 异步执行 |
| `@EventListener` | 事件监听 |
| `@Scheduled` | 定时任务 |
| `@RestController` | REST 控制器（=@Controller + @ResponseBody） |
| `@RequestMapping` | 路由映射 |
