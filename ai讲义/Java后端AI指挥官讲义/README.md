# Java 后端实战补课讲义（AI 指挥官版）

> **定位**：专为**借助 AI 开发企业级 Java 后端**的开发者编写的架构与排雷实战指南（默认以现代主流 **JDK 17/21 + Spring Boot 3 + MyBatis-Plus + MySQL 8 + Redis** 为主线，兼顾 JDK 8 / Boot 2 差异提示）。
> **与 [Java 前端转后端实战讲义](../Java前端转后端实战讲义/README.md) 的分工**：[Java 前端转后端实战讲义](../Java前端转后端实战讲义/README.md) 帮你打通本地环境启动、Java 语法集合、Spring/MyBatis 实战与日常业务开发；**本系列完全跳过基础入门**，聚焦 **架构红线、业内黑话、AI 最常埋的生产大雷、安全越权审计、报错定位与高命中率 Prompt 工作流**，让你像资深 Java Tech Lead 一样游刃有余地指挥 AI 交付稳健的后端系统。

---

## 阅读路线与目录

| 篇目 | 核心主题 | 看完你将掌握 |
| :--- | :--- | :--- |
| [第一篇：工程全景、技术选型与架构红线](./01_工程全景选型与架构红线.md) | JDK/Boot 版本坑、单体 vs 微服务、分层与 PO/DTO/VO 边界、7 大必建底座、Maven 冲突 | 开工第一句话就焊死正确地基，避开 `javax→jakarta` 冲突、雪花 ID 丢精度、实体裸露泄密 |
| [第二篇：数据层、SQL 性能与事务防雷指南](./02_数据层SQL性能与事务防雷指南.md) | 建表 6 条铁律、索引直觉与 EXPLAIN、MyBatis-Plus 7 大暗雷、事务 6 大失效现场、防超卖 | 一眼审出表结构缺陷、N+1、深分页、SQL 注入、长事务和隐性事务失效 |
| [第三篇：缓存、并发、异步与高可靠接口设计](./03_缓存并发异步与高可靠接口设计.md) | Redis 穿透/击穿/雪崩与双写一致、Redisson 锁、线程池与 `ThreadLocal` 防炸、MQ 防丢防重、幂等限流 | 扛住并发不超卖、不串号、不 OOM，接口狂点 10 次也不会重复建单/重复扣款 |
| [第四篇：安全红线、认证鉴权与线上排错指南](./04_安全红线认证鉴权与线上排错指南.md) | 7 大高危漏洞（越权/EasyExcel OOM/集群定时任务）、Security vs Sa-Token、倒序读堆栈、Arthas 诊断 | 堵死 AI 最容易漏的安全大坑，30 秒读懂满屏红字堆栈并掌握线上五大事故定位武器 |
| [第五篇：交付部署、测试防线与 Java AI 指挥心法](./05_交付部署测试防线与JavaAI指挥心法.md) | Docker 容器 JVM 内存防 OOMKill、优雅停机、防回归测试、四步派活工作流、Prompt 对比库、15 条上线验收单 | 平滑容器化上线不丢单，彻底锁死 AI 改 A 坏 B，形成可复用的后端交付 SOP |

---

## 一页纸速查：指挥 AI 写 Java 最高频的 25 个业内黑话

和 AI 对话卡壳、或者评审 AI 生成的后端代码时，直接照这张表点名关键词：

| 你想解决的问题 / 防的坑 | 必说黑话 / 关键词 | 所属篇目 |
| :--- | :--- | :--- |
| Spring Boot 3 启动报 `javax` 或 Swagger 错 | 严禁 `javax.*` 与 `springfox`，统一用 **`jakarta.*`** + **`springdoc-openapi` / `knife4j-openapi3`** | [第 1 篇](./01_工程全景选型与架构红线.md) |
| 防止 AI 直接拿数据库实体接参/返回泄密 | 严守 **`Entity / Req(DTO) / VO`** 边界，Controller 禁收发 Entity，配合 **`@Valid` + MapStruct** | [第 1 篇](./01_工程全景选型与架构红线.md) |
| 前端拿到雪花 `Long` ID 末尾两位变 `00` | 全局 Jackson 配置将 **`Long` / `BigInteger` 序列化为 `String`**，时间统一 `yyyy-MM-dd HH:mm:ss` + `GMT+8` | [第 1 篇](./01_工程全景选型与架构红线.md) |
| 每次上线忘同步执行改表 SQL | 引入 **Flyway**（`db/migration/V{n}__desc.sql`）做数据库版本迁移 | [第 1 篇](./01_工程全景选型与架构红线.md) |
| 并发日志混在一起查不到某次请求 | `TraceIdFilter` + SLF4J **MDC `traceId`**（`finally` 必 `MDC.clear()`） | [第 1 篇](./01_工程全景选型与架构红线.md) |
| 存钱不能差 1 分钱 | 数据库 **`DECIMAL(12,2)`** + Java **`BigDecimal`**（用字符串或 `valueOf` 构造，除法显式指定 `RoundingMode`） | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 逻辑删除后同邮箱无法重新注册 | `deleted_at BIGINT DEFAULT 0`（删除写时间戳）+ 联合唯一索引 **`UNIQUE(email, deleted_at)`** | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 循环查关联表性能雪崩 | 消除 **N+1 查询**：收集 ID 集合批量 `selectBatchIds` 转 `Map` 内存组装 | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 翻到 50 万页后卡死 | 解决**深分页**：用**游标分页**（`WHERE id < lastId`）或**延迟关联** | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 动态排序防 SQL 注入 & 防误删全表 | 禁用 `${}`，动态排序做**白名单 Map 映射**；开启 MyBatis-Plus **`BlockAttackInnerInterceptor`** | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 批量插入 5000 条慢如蜗牛 | JDBC URL 追加 **`rewriteBatchedStatements=true`** + 分批 500 条写入 | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 事务莫名其妙没回滚 / 拖垮连接池 | 强制 **`@Transactional(rollbackFor = Exception.class)`**，禁同类自调用与吞异常，**严禁在事务内调外部 HTTP**（可用 `TransactionTemplate`） | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| 并发扣库存超卖 / 重复状态流转 | 禁止先查后改，改用数据库**原子条件更新（`WHERE id=? AND stock>=?` / `AND status='UNPAID'`）** | [第 2 篇](./02_数据层SQL性能与事务防雷指南.md) |
| Redis 防乱码、防穿透/击穿/雪崩、双写一致 | **`StringRedisTemplate` + 纯 JSON**、空值缓存 + 随机抖动 TTL、**Cache-Aside（事务 `afterCommit` 后删缓存）**、禁 `KEYS *` | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 集群分布式锁防提前过期误删 | 用 **Redisson `RLock`**（Watchdog 自动续期），**锁包在事务外**，`finally` 校验 `isHeldByCurrentThread()` | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 线程池 OOM & 用户身份串号 | 禁用 `Executors.new*`，显式配置**有界 `ThreadPoolExecutor`**；`ThreadLocal` 必 `remove()`，跨线程配 **`TaskDecorator` / TTL** | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 聚合页面查 5 个接口太慢 | **`CompletableFuture.allOf` + 自定义业务线程池**并行查询 + `orTimeout` + `exceptionally` 降级 | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 防止连点重复下单 / 支付重复回调 | **`Idempotency-Key` + Redis 防重** + 数据库唯一约束 + 状态机条件更新；MQ 消费者**手动 ACK + 消费幂等 + 死信队列 DLQ** | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 调第三方 HTTP 接口防拖挂主站 | 全局单例连接池化 **`RestClient`/OkHttp**，强制设置 `connectTimeout` / `readTimeout` | [第 3 篇](./03_缓存并发异步与高可靠接口设计.md) |
| 防止用户改 ID 偷看或删别人数据 | 全量接口补齐 **IDOR 越权校验**（强制绑定 `currentUserId`/`tenantId`），绝不信任前端传来的金额/角色/userId | [第 4 篇](./04_安全红线认证鉴权与线上排错指南.md) |
| 想要简单好用的登录踢人 & RBAC 鉴权 | **Sa-Token + Redis**（或 Spring Security 6 `SecurityFilterChain` + Access/Refresh 双 Token） | [第 4 篇](./04_安全红线认证鉴权与线上排错指南.md) |
| 导出几万行 Excel 把服务器干 OOM | 禁用原生 POI 全量写，改用 **EasyExcel + 游标分页流式导出** | [第 4 篇](./04_安全红线认证鉴权与线上排错指南.md) |
| 多台副本部署时 `@Scheduled` 跑两遍 | 引入 **ShedLock**（轻量）或 **XXL-JOB** 做集群定时任务互斥 | [第 4 篇](./04_安全红线认证鉴权与线上排错指南.md) |
| 看懂报错堆栈 & 定位线上疑难慢接口 | 倒序找**最底层 `Caused by:` + 第一行自己项目包名**；线上用 **Arthas（`thread -n 3` / `trace` / `watch`）** | [第 4 篇](./04_安全红线认证鉴权与线上排错指南.md) |
| Docker 部署防 OOMKill & 发版不断单 | 多阶段 `temurin-jre` + `TZ=Asia/Shanghai` + **`-XX:MaxRAMPercentage=70.0`** + **exec JSON 数组 `ENTRYPOINT`** + `server.shutdown=graceful` | [第 5 篇](./05_交付部署测试防线与JavaAI指挥心法.md) |

---

## 搭配使用建议

1. **查本地启动/语法/Spring/MyBatis 日常实战** → 翻 [Java 前端转后端实战讲义](../Java前端转后端实战讲义/README.md)
2. **开新项目 / 指挥 AI 写代码 / 做 Code Review / 上线验收** → 按本系列 1→5 篇建立全局直觉，干活时直接复制各篇末尾的 **「指挥 AI 实操卡片」**！
