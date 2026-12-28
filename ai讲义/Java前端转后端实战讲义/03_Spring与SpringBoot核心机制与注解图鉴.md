# 第三篇：Spring 与 Spring Boot 核心机制与注解图鉴

> **本篇目标**：打开一个公司 Spring Boot 项目，满屏 `@Component`、`@Service`、`@Autowired`、`@Resource`、`@Configuration`、`@Bean`、`@Aspect`……看完这篇，你会彻底打通**一条 HTTP 请求从进来到出去的完整链路**，真正理解 Spring 的 IOC / DI / AOP 和自动装配，并拿到一份**看到陌生注解 10 秒查明白**的实战速查图鉴。
>
> **版本约定**：本篇主线基于企业最常见的 **Spring Boot 2.x（`javax.*`）**，涉及 **Spring Boot 3.x（`jakarta.*`）** 的差异会同步标注。
>
> **系列导航**：[← 上一篇：前端视角的 Java 核心语法与集合精讲](./02_前端视角的Java核心语法与集合精讲.md) ｜ [返回总目录](./README.md) ｜ [下一篇：数据持久层实战（MyBatis 与 MyBatis-Plus） →](./04_数据持久层实战_MyBatis与MyBatis-Plus.md)

---

## 一、先打通全局：一条 HTTP 请求的完整生命周期

前端同学对 axios 请求/响应拦截器、Vue Router 导航守卫非常熟悉。其实 **Spring Boot 处理一个 HTTP 请求的过程，本质就是一条从外到内再从内到外的“洋葱管道”**！

```text
前端浏览器 / App 发起请求：POST /api/repair/create  (Header: Authorization: Bearer xxx)
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ① 内置 Tomcat（Servlet 容器）                                             │
│    从线程池分配一条独立线程处理本次请求，把原始字节流解析成 HttpServletRequest │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ② Filter 过滤器链（Servlet 规范，最外层，类比 Nginx / 全局请求中间件）       │
│    • 字符编码过滤、CORS 跨域处理、TraceId 写入 MDC                         │
│    • Spring Security 过滤器链就在这一层拦截未登录请求！                     │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ③ DispatcherServlet（Spring MVC 总调度中心，类比 Vue Router 核心）        │
│    根据 URL + HTTP Method 找到对应的 Controller 方法                      │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ④ HandlerInterceptor 拦截器（Spring MVC 层，类比 router.beforeEach）      │
│    • preHandle()：解析 Token 放进 ThreadLocal、验接口权限、记录开始时间     │
│    • （能拿到 Spring Bean 和具体要执行的 Controller 方法元信息）            │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ⑤ 参数解析 + Jackson JSON 反序列化 + @Validated 参数校验                  │
│    • @RequestBody：把 JSON 请求体反序列化成 Java DTO 对象                  │
│    • @RequestParam / @PathVariable：提取查询参数、路径参数                 │
│    • @Validated：校验 @NotBlank/@NotNull，不通过直接抛异常跳到 ⑧！         │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ⑥ Controller → Service（AOP 代理切入）→ Mapper → MySQL / Redis           │
│    • Controller 接参调用 Service                                          │
│    • Service 外面包着 AOP 代理（触发 @Transactional 事务、操作日志切面）    │
│    • Mapper 执行 SQL 读写数据库                                           │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ ⑦ 正常返回：Jackson 把 Java VO / R<T> 序列化为 JSON                       │
│ ⑧ ③~⑦ 阶段抛异常：被 @RestControllerAdvice 全局异常处理器兜底转成错误 JSON │
│    （注意：② Filter 层的异常归 Filter/Security 自己处理，进不到这里！）     │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
        Interceptor.afterCompletion()（清理 ThreadLocal！）→ Filter 收尾 → 返回前端
```

> **图里两个高频后端黑话（1 句话翻译）**：
> - **`ThreadLocal`（线程局部变量）**：每个 HTTP 请求线程自带的「专属储物柜」，用来暂存本次请求的登录用户信息或租户 ID，让 Service 随时能取到；请求结束必须清空，否则线程复用会导致串号。
> - **`MDC`（Mapped Diagnostic Context）**：日志框架基于 `ThreadLocal` 做的「请求标签袋」，往里塞一个 `traceId`，本次请求打出来的几十行日志就会自动带上同一个编号，排查并发日志必备。

### 读公司代码必分清：Filter vs Interceptor vs AOP

排查「我的请求怎么被拦了 / 怎么在每个接口前后加公共逻辑」时，就找这三层：

| 机制 | 归属层 | 典型用途 | 在公司项目里长什么样 |
| :--- | :--- | :--- | :--- |
| **Filter（过滤器）** | Servlet（Tomcat）层，最外层 | 跨域 CORS、改写请求/响应流、**Spring Security 认证链**、TraceId | `implements Filter` 或 `extends OncePerRequestFilter` |
| **Interceptor（拦截器）** | Spring MVC 层 | 自定义 Token 校验、解析租户/用户信息进上下文、接口耗时统计 | `implements HandlerInterceptor`（注册在 `WebMvcConfigurer`） |
| **AOP（切面）** | Spring 容器方法调用层 | **事务 `@Transactional`**、自定义注解 `@OperationLog` 操作日志、防重提交、数据权限 | `@Aspect` + `@Around` / `@Before` |

> **排错直觉**：请求还没进 Controller 就报 `401 / 403 / 400`？
> - `401/403` → 去搜项目里的 `Filter`、`Interceptor` 或 `SecurityConfig`（注意：`@RestControllerAdvice` 管不到 ② Filter 层抛出的异常，Spring Security 的 401/403 是在 `AuthenticationEntryPoint` / `AccessDeniedHandler` 里单独写出 JSON 的）；
> - `400 Bad Request` → 99% 卡在第 ⑤ 步（JSON 字段名/类型对不上、日期格式不对、或 `@Validated` 参数校验没过）。

---

## 二、IOC / DI 与 Bean 机制（Spring 的心脏）

### 2.1 一句话建立直觉

没有 Spring 时，A 用 B、B 用 C，你得一路自己 `new` 出来手动组装。
有了 Spring 后，**Spring 启动时会建一个全局大管家——IOC 容器（类比前端全局单例注册表 / 自动版 Vue `provide/inject`）**：
- **Bean**：被 Spring 容器创建并管理的对象（**默认都是全局单例**！整个应用只创建一份）。
- **IOC（控制反转）**：创建对象的控制权，从你手写 `new` 反转交给 Spring 容器。
- **DI（依赖注入）**：你在类里声明“我需要 `UserMapper`”，Spring 自动从容器里找到对应的 Bean 塞给你。

### 2.2 把一个类放进 Spring 容器（注册 Bean）的 2 种方式

#### 方式 1：类上贴扫描注解（给你自己写的业务类用）
```java
@RestController // Web 接口层（= @Controller + @ResponseBody，直接返回 JSON）
@Service        // 业务逻辑层
@Repository     // 数据访问层（MyBatis 的 Mapper 通常用 @Mapper 或 @MapperScan 扫描）
@Component      // 通用组件（工具组件、定时任务、拦截器、切面等不属于上面三层的类）
```
> 本质上它们功能几乎一致，只是为了语义分层清晰（`@RestController` 额外带了路由和 JSON 响应语义）。

#### 方式 2：`@Configuration` + `@Bean`（给第三方库或需要精细配置的对象用）
比如 `RestTemplate`、`RedisTemplate`、`MybatisPlusInterceptor` 这些类是别人 jar 包里的，你没法去改人家源码贴 `@Component`，就写一个配置类把它注册进容器：

```java
@Configuration // 告诉 Spring：这是一个配置类，里面有 @Bean 工厂方法
public class HttpClientConfig {

    @Bean // Spring 会执行这个方法，把返回值注册成一个单例 Bean（Bean 名字默认就是方法名 restTemplate）
    public RestTemplate restTemplate() {
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(5000);
        factory.setReadTimeout(10000);
        return new RestTemplate(factory);
    }
}
```
> **看公司项目时**：`config/` 目录下清一色都是 `@Configuration` + `@Bean`，用来配置数据库连接池、Redis 序列化、跨域、Swagger、MyBatis 分页插件、线程池等。

### 2.3 取出 Bean（依赖注入）的 3 种写法：读懂老代码 + 写好新代码

你在公司项目里会同时见到这三种注入写法：

```java
// ✅ 写法 1：构造器注入 + Lombok（最推荐！依赖明确、可 final 不可变、方便单测）
@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {
    private final OrderMapper orderMapper;
    private final UserService userService;
}

// 🟡 写法 2：@Autowired 字段注入（公司老项目满屏都是！）
@Service
public class OrderServiceImpl implements OrderService {
    @Autowired // 默认按【类型 byType】从容器里找 Bean
    private OrderMapper orderMapper;
}

// 🟡 写法 3：@Resource 字段注入（老项目也很常见，JDK 标准注解 javax.annotation.Resource）
@Service
public class OrderServiceImpl implements OrderService {
    @Resource  // 默认先按【字段名称 byName】找，找不到再按【类型 byType】找！
    private OrderMapper orderMapper;
}
```

> **快速记忆 `@Autowired` vs `@Resource`**：
> - `@Autowired` 是 Spring 亲生的，**先按类型找**；如果同类型有多个实现，要配合 `@Qualifier("beanName")` 指定名字。
> - `@Resource` 是 JDK 自带的（Boot 2 是 `javax.annotation.Resource`，Boot 3 变成 `jakarta.annotation.Resource`），**先按名字找，再按类型找**，多实现时经常直接 `@Resource(name = "alipayService")`。

### 2.4 看老项目最常遇到的 4 个 Bean 实战坑

1. **同一接口有两个实现类，启动报错 `NoUniqueBeanDefinitionException`**：
   - 比如 `PayService` 同时有 `AlipayServiceImpl` 和 `WechatPayServiceImpl`，`@Autowired private PayService payService;` Spring 不知道该注入哪一个。
   - **解法**：在默认实现类上加 **`@Primary`**，或在注入点加 **`@Qualifier("alipayServiceImpl")`** / **`@Resource(name = ...)`**，或者直接注入 `Map<String, PayService>` 做策略模式分发！
2. **Bean 注入为 `null`，报 `NullPointerException`**：
   - **99% 是因为你自己 `new` 了当前对象！**
   - 记住铁律：**只有 Spring 创建的 Bean，它里面的 `@Autowired` 才会生效**。如果你手动 `new OrderServiceImpl()`，Spring 根本不知道你造了个野孩子，它里面的 `orderMapper` 全是 `null`！
3. **在 `static` 工具类或非 Spring 管理的对象里，怎么拿 Spring Bean？**
   - 公司老项目（尤其是引入了 Hutool 的项目）经常直接调用：
     ```java
     UserMapper mapper = SpringUtil.getBean(UserMapper.class);
     ```
   - 或者自己实现 `ApplicationContextAware` 缓存一份全局 `ApplicationContext`。
4. **循环依赖（`BeanCurrentlyInCreationException`）**：
   - `OrderService` 注入了 `UserService`，`UserService` 又反过来注入了 `OrderService`。
   - **根治**：把公共逻辑下沉到第三层（如 `Manager` / 独立 Service），或者改查底层 `Mapper`；应急可在其中一方构造器参数加 `@Lazy`（延迟加载）。

---

## 三、AOP 面向切面编程（为什么贴个注解就能干活？）

### 3.1 白话直觉：隐身经纪人（动态代理）

假设你想给 50 个接口加上「记录操作日志（谁、什么时候、调了哪个接口、耗时多久、有没有报错）」，不可能去每个 Controller 里复制粘贴 50 遍。

**AOP 的思路**：不改你原本的业务代码，Spring 在运行期偷偷给你的 Bean 外面套一层**代理壳子（经纪人）**。外部调用你方法时，实际先经过经纪人：

```text
调用方 ──▶ [代理壳子：记开始时间 / 开启事务] ──▶ 你的真实业务方法 ──▶ [代理壳子：记日志 / 提交或回滚事务]
```

### 3.2 实战示例：看懂公司项目里的自定义注解切面

几乎每个后台管理系统里都有类似下面这样的代码（操作日志 `@Log`、防重复提交 `@RepeatSubmit`、接口限流 `@RateLimit` 全是这套模子）：

```java
// 1. 定义一个自定义注解（便利贴）
@Target(ElementType.METHOD)           // 贴在方法上
@Retention(RetentionPolicy.RUNTIME)   // 运行期保留，允许反射读取
public @interface OperationLog {
    String value() default "";        // 操作描述，如 "删除报修单"
}

// 2. 写一个切面类（读便利贴干活的经纪人）
@Aspect
@Component
@Slf4j
public class OperationLogAspect {

    // @Around 环绕通知：拦截所有贴了 @OperationLog 注解的方法
    @Around("@annotation(opLog)")
    public Object recordLog(ProceedingJoinPoint joinPoint, OperationLog opLog) throws Throwable {
        long start = System.currentTimeMillis();
        String methodName = joinPoint.getSignature().toShortString();
        try {
            Object result = joinPoint.proceed(); // ⭐ 真正执行原业务方法！
            log.info("操作[{}] 方法={} 耗时={}ms", opLog.value(), methodName, System.currentTimeMillis() - start);
            return result;
        } catch (Throwable ex) {
            log.error("操作[{}] 失败 方法={}", opLog.value(), methodName, ex);
            throw ex; // 必须继续抛出，不要吞掉异常！
        }
    }
}

// 3. 在 Controller 上像贴标签一样使用
@OperationLog("审核通过工单")
@PostMapping("/approve/{id}")
public R<Void> approve(@PathVariable Long id) {
    repairService.approve(id);
    return R.ok();
}
```

### 3.3 必须记住的 AOP 1 号经典坑：同类内部自调用失效！

```java
@Service
public class OrderService {

    public void createOrder() {
        // ❌ 坑！这里用 this.saveAndDeduct() 直接调用本类方法，绕过了 Spring 的代理壳子！
        // 结果：saveAndDeduct 上的 @Transactional、@Async、@OperationLog 全部不生效！
        this.saveAndDeduct();
    }

    @Transactional(rollbackFor = Exception.class)
    public void saveAndDeduct() {
        // 写订单 + 扣库存
    }
}
```
**解法**：把 `saveAndDeduct()` 拆到另一个 Service 里调用，或者通过 `SpringUtil.getBean(OrderService.class).saveAndDeduct()` 走代理调用。

---

## 四、Spring Boot 自动装配与配置读取体系

### 4.1 为什么引入一个依赖就能直接用？（Starter 自动装配）

前端用 Vite 插件需要手动在 `vite.config.ts` 里 `plugins: [...]` 注册；而 Spring Boot 里，你往 `pom.xml` 加一个 `mybatis-plus-boot-starter` 或公司自研的 `company-oss-spring-boot-starter`，啥都不写，对应的 Bean 就自动注册进容器了！

背后的秘密就藏在启动类顶上的 `@SpringBootApplication` 里，它其实是 **3 个注解的合体**：
1. `@SpringBootConfiguration`：标记这是主配置类；
2. `@ComponentScan`：默认扫描**启动类所在包及其所有子包**下的 `@Controller`/`@Service`/`@Component`（⚠️ 所以启动类通常放在最外层根包，如 `com.company.app`，如果放太深会导致外层包扫描不到！多模块项目如果跨包名，需要显式写 `@ComponentScan({"com.company.app", "com.company.common"})`）；
3. `@EnableAutoConfiguration`：启动时去扫描所有引入 jar 包里的配置文件——
   - **Spring Boot 2**：读 `META-INF/spring.factories`；
   - **Spring Boot 3**：读 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`；
   把里面声明的自动配置类加载进来，并按**条件注解**按需生效！

### 4.2 读懂公司 Starter 源码必识的 3 个条件注解

| 条件注解 | 翻译成人话 | 常见场景 |
| :--- | :--- | :--- |
| **`@ConditionalOnProperty(prefix = "oss", name = "enabled", havingValue = "true")`** | 只有 `application.yml` 里配了 `oss.enabled=true`，这个配置类/Bean 才生效 | 各种功能开关（短信开关、国密加密开关、定时任务开关） |
| **`@ConditionalOnMissingBean`** | 如果用户自己没定义这个 Bean，才用框架/Starter 提供的默认版本 | 允许业务项目写一个同名 Bean 覆盖掉公司公共 Starter 的默认实现 |
| **`@ConditionalOnClass(RedisOperations.class)`** | 只有项目 `pom.xml` 引入了对应的类，才启用这段自动装配 | 没引 Redis 依赖时不会因为找不到类报错 |

### 4.3 在 Java 代码里读取 `application.yml` 配置的 2 种姿势

假设 `application.yml` 里有如下配置：
```yaml
app:
  oss:
    endpoint: https://oss-cn-hangzhou.aliyuncs.com
    bucket-name: community-files
    max-size-mb: 20
```

#### 姿势 1：`@Value`（适合零散的 1~2 个配置项）
```java
@Service
public class FileService {
    // 冒号后面是默认值（强烈建议写上，防止没配时启动直接报错 Could not resolve placeholder！）
    @Value("${app.oss.bucket-name:default-bucket}")
    private String bucketName;

    @Value("${app.oss.max-size-mb:10}")
    private Integer maxSizeMb;
}
```

#### 姿势 2：`@ConfigurationProperties`（成组配置首选！支持类型安全 + 宽松绑定）
```java
@Data
@Component
@ConfigurationProperties(prefix = "app.oss")
public class OssProperties {
    private String endpoint;
    private String bucketName; // 自动把 yml 里的 bucket-name 映射到驼峰 bucketName！
    private Integer maxSizeMb = 10; // 直接赋字段默认值
}

// 业务代码里直接像普通 Bean 一样注入使用，干净利落！
@Service
@RequiredArgsConstructor
public class FileService {
    private final OssProperties ossProperties;
}
```

---

## 五、看公司代码必备：高频 Spring 注解分类速查图鉴

读陌生后端代码遇到不认识的 `@xxx`，直接回这里按分类 10 秒查明白！

### 5.1 Web 路由与参数接收（Controller 层）

| 注解 | 作用 | 示例 / 前端对应 |
| :--- | :--- | :--- |
| **`@RestController`** | 标记接口类，所有方法返回值自动转 JSON | `= @Controller + @ResponseBody` |
| **`@RequestMapping("/api/order")`** | 定义类或方法的公共路由前缀 | 类似路由 group 前缀 |
| **`@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping`** | 绑定对应 HTTP 方法和子路径 | `@GetMapping("/{id}")` |
| **`@PathVariable`** | 获取 URL 路径里的动态参数 | `/users/{id}` → `@PathVariable("id") Long id` |
| **`@RequestParam`** | 获取 URL Query 参数 `?page=1&name=张` | `@RequestParam(defaultValue = "1") Integer page`；⚠️ 不传会 400，非必填要加 `required = false` |
| **`@RequestBody`** | 把请求体里的 **JSON** 反序列化成 Java DTO 对象 | POST/PUT 传 JSON 必加！一个方法最多只能有一个 `@RequestBody` |
| **`@RequestHeader`** | 获取 HTTP 请求头 | `@RequestHeader("Authorization") String token` |
| **`@RequestPart`** | 接收 `multipart/form-data` 中的文件或混合 JSON | 文件上传 `@RequestPart("file") MultipartFile file` |
| **`@Validated` / `@Valid`** | 开启参数校验（配合 `@NotBlank`/`@NotNull` 等） | 贴在 DTO 参数前，校验失败自动抛异常 |
| **`@CrossOrigin`** | 单独给某个接口/类开跨域（全局跨域通常在 Filter 或网关配） | 调试临时放行 |

> **前端人最容易踩的传参混用坑**：
> - GET 请求用 query 传参 `?a=1&b=2`：后端直接接 DTO 对象（**不加 `@RequestBody`**），Spring 会自动把 query 字段绑进对象！
> - POST 请求用 `Content-Type: application/json` 传参：后端参数**必须加 `@RequestBody`**，否则接到的字段全是 `null`！
> - POST 请求用 `form-data` 传参：后端**不加 `@RequestBody`**。

### 5.2 容器管理与依赖注入

| 注解 | 作用 |
| :--- | :--- |
| **`@Component` / `@Service` / `@Repository`** | 把类注册成 Spring 单例 Bean |
| **`@Configuration` + `@Bean`** | 配置类 + 手动声明第三方对象为 Bean |
| **`@Autowired` / `@Resource`** | 依赖注入（前者按类型，后者先按名再按类型） |
| **`@Qualifier("name")` / `@Primary`** | 解决同接口多个实现类的注入歧义 |
| **`@Lazy`** | 延迟初始化 Bean（启动时不创建，第一次用到才创建；常用于打破循环依赖） |
| **`@Scope("prototype")`** | 改成每次获取都建新实例（极少用，默认是 singleton 单例） |
| **`@PostConstruct` / `@PreDestroy`** | Bean 创建并注入完成后执行的初始化钩子 / 应用关闭前的销毁钩子（类似 Vue `onMounted` / `onUnmounted`） |

### 5.3 配置、切面、异步、定时与异常处理

| 注解 | 作用 |
| :--- | :--- |
| **`@Value` / `@ConfigurationProperties`** | 读取 `application.yml` / Nacos 配置 |
| **`@RefreshScope`** | Spring Cloud Nacos 专属：配置中心改了配置后，不用重启服务自动热刷新该 Bean 的配置值 |
| **`@Transactional(rollbackFor = Exception.class)`** | 开启数据库事务，异常自动回滚 |
| **`@RestControllerAdvice` + `@ExceptionHandler`** | 全局异常捕获与统一错误响应 |
| **`@Aspect` + `@Around` / `@Before` / `@After`** | AOP 切面编程 |
| **`@Scheduled(cron = "...")`** | 定时任务（需在启动类加 `@EnableScheduling`） |
| **`@Async`** | 异步线程池执行该方法，不阻塞主请求（需加 `@EnableAsync`，同样有同类自调用失效坑） |
| **`@Order(1)`** | 控制多个过滤器、拦截器、切面的执行先后顺序（数字越小越先执行） |

### 5.4 Spring Boot 2 vs Spring Boot 3 核心包名对照（避坑必看）

如果你哪天从公司老项目（Boot 2）切到新项目（Boot 3），下面这组 `import` 差异会第一时间撞见：

| 功能 | Spring Boot 2（JDK 8 主线） | Spring Boot 3（JDK 17+） |
| :--- | :--- | :--- |
| Servlet 请求/响应/过滤器 | `javax.servlet.http.HttpServletRequest` | `jakarta.servlet.http.HttpServletRequest` |
| 参数校验注解 | `javax.validation.constraints.NotBlank` | `jakarta.validation.constraints.NotBlank` |
| `@Resource` / `@PostConstruct` | `javax.annotation.Resource` | `jakarta.annotation.Resource` |
| 接口文档 Swagger / Knife4j | `springfox` / `knife4j-spring-boot-starter`（`@Api`, `@ApiOperation`） | `springdoc-openapi` / `knife4j-openapi3`（`@Tag`, `@Operation`） |
| 自动装配清单文件 | `META-INF/spring.factories` | `META-INF/spring/...AutoConfiguration.imports` |

---

> **下一篇**：请求已经顺畅打进 Service 了，接下来就该操作数据库了——公司项目里 MyBatis-Plus 的 `LambdaQueryWrapper` 和满屏 `<if>` `<foreach>` 的原生 MyBatis XML 怎么读、怎么写、怎么排错？→ [第四篇：数据持久层实战（MyBatis 与 MyBatis-Plus）](./04_数据持久层实战_MyBatis与MyBatis-Plus.md)
