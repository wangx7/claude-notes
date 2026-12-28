# Java 前端转后端实战讲义

> **定位**：专为 **前端开发者（Vue / React / TS，macOS 环境）** 编写的 **企业级 Java 后端入门与日常开发实战手册**。
>
> **为什么重做这套讲义**：不走传统教科书“背语法 → 写玩具 Hello World → 背面试八股”的老路，直接以你已有的前端工程直觉做锚点，围绕 **真实公司项目最常见的 JDK 8 + Spring Boot 2（含多模块 / 微服务常见写法）** 为主线（同时标注 JDK 17 / Spring Boot 3 差异），帮你打通从 **「把项目干净跑起来」→「读懂公司代码」→「自己写/改日常接口」→「高质量配合 AI 交付」** 的完整闭环。

---

## Java 知识体系三件套（各司其职，互不重复）

| 讲义模块 | 核心职责 | 什么时候翻它 |
| :--- | :--- | :--- |
| **本系列（[Java 前端转后端实战讲义](./README.md)）** | Mac 本地环境、前端视角 Java 语法与集合、Spring 核心与注解图鉴、MyBatis / XML 实战、高频工程生态、IDEA 读代码与完整 CRUD 实战 | **环境跑不起来、看公司代码发懵、自己动手写/改业务接口** |
| [MySQL 教程](../mysql-tutorial.md) & [动手实战](../mysql-hands-on-tutorial.md) | SQL 语法、建表、多表 JOIN、聚合统计与索引基础 | 需要补齐 SQL 语法和查询写法时 |
| [Java 后端 AI 指挥官讲义](../Java后端AI指挥官讲义/README.md) | 架构红线、慢 SQL 与事务 6 大失效、Redis 并发锁与幂等、越权安全与 Arthas 排错、Docker 部署与上线验收 | **开新项目定底座、排查生产大雷、Code Review 与严格验收 AI 代码** |

---

## 阅读路线与目录

建议按 **01 → 06** 顺序通读一遍建立完整心智地图，日常干活时按痛点当作工具手册随查随用：

| 篇目 | 核心主题 | 看完你将掌握 |
| :--- | :--- | :--- |
| [第一篇：本地环境配置与项目启动实战](./01_本地环境配置与项目启动实战.md) | 前端 vs 后端工程对照、Mac 治理 `.m2` / Maven / JDK、`application.yml` 与 `bootstrap.yml`、MySQL/Redis/Nacos 定位、30 秒启动报错急救 | 告别 Windows 同事配置坑，拿到任意新后端仓库 5 分钟干净跑通并接上前端 `proxy` |
| [第二篇：前端视角的 Java 核心语法与集合精讲](./02_前端视角的Java核心语法与集合精讲.md) | 6 大思维差异、装箱拆箱坑、`BigDecimal`、`LocalDateTime`、OOP 与 Lombok、**泛型**、集合三件套、Stream API、Optional、异常与注解直觉、**JDK 8 vs 17/21 对照** | 彻底扫清语法硬骨头，不再被 `Result<T>`、拆箱 NPE、`Arrays.asList` 坑和 JDK 版本差异绊倒 |
| [第三篇：Spring 与 Spring Boot 核心机制与注解图鉴](./03_Spring与SpringBoot核心机制与注解图鉴.md) | **一条 HTTP 请求的完整生命周期**、Filter vs Interceptor vs AOP、IOC/DI/Bean 实战坑、自动装配与配置绑定、**40+ 高频注解速查图鉴**、Boot 2 vs 3 包名对照 | 看懂请求从进来到出去的每一层，看到任何 `@xxx` 注解 10 秒查清作用 |
| [第四篇：数据持久层实战（MyBatis 与 MyBatis-Plus）](./04_数据持久层实战_MyBatis与MyBatis-Plus.md) | Entity 注解、`BaseMapper` vs `ServiceImpl`、`LambdaQueryWrapper`、分页插件、**原生 MyBatis XML 动态 SQL 6 大标签**、`#{}` vs `${}`、打印真实 SQL、事务入门 | 双轨拿下 80% 单表零 SQL 和 20% 复杂 XML 多表联查，避开 `status != ''` 等高频暗坑 |
| [第五篇：日常开发高频能力与企业工程生态](./05_日常开发高频能力与企业工程生态.md) | 统一响应 `R<T>` 与全局异常、`@Validated` 分组校验、Jackson/FastJSON 与雪花 ID 精度、DTO/VO 拷贝、**4 大框架拿当前用户**、Redis/文件/EasyExcel、**多模块 + Gateway + OpenFeign**、Hutool | 一次性认齐真实业务每天都在用的组件积木，顺畅看懂微服务跨服务调用链路 |
| [第六篇：读懂陌生项目与完整接口实战](./06_读懂陌生项目与完整接口实战.md) | **IDEA Mac 读源码与断点 Debug 神技**、15 分钟解剖陌生仓库 SOP、**端到端「社区报修工单」完整模块实战**、配合 AI 改 JDK 8 老项目工作流 | 真正能独立接手陌生仓库、打断点定位问题，并结合 AI 高效交付规范的业务接口 |

---

## 一页纸速查：前端 ↔ Java 高频概念与工具总表

| 前端世界（你已掌握） | Java 后端世界（本系列主线） | 详讲篇目 |
| :--- | :--- | :--- |
| Node.js + nvm | JDK 8 / 17 + `JAVA_HOME` | [第 1 篇](./01_本地环境配置与项目启动实战.md) |
| pnpm + `package.json` + `~/.npmrc` | Maven + `pom.xml` + `~/.m2/settings.xml` | [第 1 篇](./01_本地环境配置与项目启动实战.md) |
| `.env` / `.env.development` | `application.yml` + `application-dev.yml` + Nacos | [第 1 篇](./01_本地环境配置与项目启动实战.md) |
| `Array` / `Object` / `Set` | `ArrayList` / `HashMap` / `HashSet` | [第 2 篇](./02_前端视角的Java核心语法与集合精讲.md) |
| `.filter().map().find()` / `?. ??` | `Stream API` / `Optional` | [第 2 篇](./02_前端视角的Java核心语法与集合精讲.md) |
| `interface Result<T>` | 泛型类 `R<T>` + `TypeReference<...>` | [第 2 篇](./02_前端视角的Java核心语法与集合精讲.md) |
| Vue Router + `beforeEach` | `@RestController` + `Filter` / `HandlerInterceptor` | [第 3 篇](./03_Spring与SpringBoot核心机制与注解图鉴.md) |
| Pinia 全局单例 + `provide/inject` | Spring IOC 容器 + 单例 Bean + 构造器注入/`@Autowired` | [第 3 篇](./03_Spring与SpringBoot核心机制与注解图鉴.md) |
| 封装请求层 / ORM 查询 | `BaseMapper` / `LambdaQueryWrapper` + MyBatis XML | [第 4 篇](./04_数据持久层实战_MyBatis与MyBatis-Plus.md) |
| `axios` 拦截器判 `code` / Zod 校验 | `R<T>` + `@RestControllerAdvice` + `@Validated` | [第 5 篇](./05_日常开发高频能力与企业工程生态.md) |
| `localStorage` / Nginx 反向代理 | `StringRedisTemplate` / Spring Cloud `Gateway` | [第 5 篇](./05_日常开发高频能力与企业工程生态.md) |
| `lodash` + `dayjs` | **Hutool**（`StrUtil`/`CollUtil`/`BeanUtil`/`DateUtil`） | [第 5 篇](./05_日常开发高频能力与企业工程生态.md) |
| Chrome DevTools 断点 + Console | IDEA Debug + `Cmd+Option+B` 跳实现 + `Option+F8` 算表达式 | [第 6 篇](./06_读懂陌生项目与完整接口实战.md) |

---

## 按当下痛点直达

- **刚拉下来一个后端仓库跑不起来、Maven 标红、连不上库** → 直接翻 [第一篇](./01_本地环境配置与项目启动实战.md)（尤其是第六章报错急救表与第七章上车清单）
- **看到代码里的 `<T>`、`::`、`.stream()` 或被 AI 生成的 JDK 17 语法编译报错** → 翻 [第二篇](./02_前端视角的Java核心语法与集合精讲.md)
- **看到陌生 `@xxx` 注解不知道干嘛的、接口 401/403/400 不知卡在哪一层** → 翻 [第三篇](./03_Spring与SpringBoot核心机制与注解图鉴.md)
- **要改一段 MyBatis XML SQL、或报 `Invalid bound statement`** → 翻 [第四篇](./04_数据持久层实战_MyBatis与MyBatis-Plus.md)
- **要在接口里拿当前登录用户、导出 Excel、查微服务 Feign 调到哪去了** → 翻 [第五篇](./05_日常开发高频能力与企业工程生态.md)
- **要独立加一个新 CRUD 模块、或想用 IDEA 断点顺着前端 URL 追代码** → 翻 [第六篇](./06_读懂陌生项目与完整接口实战.md)
