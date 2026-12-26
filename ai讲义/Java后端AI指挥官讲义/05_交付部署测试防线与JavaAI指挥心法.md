# 第五篇：交付部署、测试防线与 Java AI 指挥心法 —— 像架构师一样稳健交付

> **本篇目标**：把前四篇的知识收拢成一套完整的交付闭环。学会用 Docker 稳妥部署 Java 服务不触发 OOMKill、用最小代价的测试锁死 AI “改 A 坏 B”的毛病，并掌握一套可直接套用的 **Java 后端 AI 指挥四步法、高命中率 Prompt 对比库与 15 条上线生死验收清单**。

---

## 目录

1. [一、Docker 生产级打包与 JVM 内存防炸指南](#一docker-生产级打包与-jvm-内存防炸指南)
2. [二、用最小成本测试防线，锁死 AI 的“改 A 坏 B”](#二用最小成本测试防线锁死-ai-的改-a-坏-b)
3. [三、Java 后端 AI 指挥四步工作流（从 0 到上线不翻车）](#三java-后端-ai-指挥四步工作流从-0-到上线不翻车)
4. [四、5 组“烂 Prompt vs 架构师 Prompt”实战对比](#四5-组烂-prompt-vs-架构师-prompt实战对比)
5. [五、Java 报错排错的“投喂五件套”](#五java-报错排错的投喂五件套)
6. [六、上线前终极 15 条生死验收清单](#六上线前终极-15-条生死验收清单)

---

## 一、Docker 生产级打包与 JVM 内存防炸指南

本地在 IDEA 里跑得好好的，一打包上 Docker 容器部署到服务器，就出现三大怪事：**跑着跑着突然重启（Exit Code 137）、日志时间差 8 小时、发版瞬间正在付款的请求全断掉报错！**

根源几乎全在下面 4 个细节里（直接要求 AI 写进 `Dockerfile` 和 `application-prod.yml` 即可一劳永逸）：

### 1.1 容器内 JVM 内存参数（防 Linux OOMKill 杀进程！）
- **坑点**：Java 进程的内存 = **堆内存（Heap） + 堆外内存（Metaspace、线程栈、DirectMemory 等）**。如果你给 Docker 容器限了 `2GB` 内存，又把 `-Xmx` 设为 `2g`，或者什么都不设导致老版本误读宿主机内存，只要堆外内存涨一点超过 2GB，Linux 内核就会直接触发 **OOM Killer（退出码 137）** 把你的服务无情秒杀！
- **生产黄金指令**：
  - 使用 **`-XX:MaxRAMPercentage=70.0`**（自动按容器内存限额的 70% 分配堆内存，稳稳留 30% 给堆外内存和操作系统，容器扩容时都不用改参数！）；
  - 必带 **`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/app/logs/heap.hprof`**（真 OOM 时留下现场证据，挂载卷映射出来分析）。

### 1.2 优雅停机（Graceful Shutdown）：发版不丢单！
- **坑点**：直接 `docker stop` 或发版重启，正在执行扣款/写库到一半的 HTTP 请求被瞬间腰斩，留下半截脏数据！
- **两步配置**：
  1. `application-prod.yml` 中开启：
     ```yaml
     server:
       shutdown: graceful
     spring:
       lifecycle:
         timeout-per-shutdown-phase: 30s
     ```
     停机时不再接新请求，而是等当前正在处理的请求安稳跑完（最多等 30 秒）再安全退出！
  2. **`Dockerfile` 隐形大坑**：`ENTRYPOINT` 必须写成 **exec JSON 数组形式** `["java", ...]`，绝不能写成 `ENTRYPOINT java -jar ...`（Shell 形式会套一层 `/bin/sh` 导致 `SIGTERM` 优雅停机信号根本传不到 Java 进程，最后只能等超时被 `SIGKILL` 强杀！）。

### 1.3 多阶段构建 + 瘦身镜像 + 时区 + 非 Root 运行
- **多阶段构建（Multi-stage Build）**：构建阶段用 `maven:3.9-eclipse-temurin-21` 编译打 jar 包，运行阶段只用轻量的 **`eclipse-temurin:21-jre`**（体积从 800MB 降到 200MB 左右，且不含源码和编译器更安全）。
- **强制中国时区**：镜像里加 `ENV TZ=Asia/Shanghai` 并同步系统时区（或 JVM 参数加 `-Duser.timezone=Asia/Shanghai`），否则容器里默认是 UTC 时间，定时任务全晚 8 小时！
- **安全规范**：创建非 root 用户运行 Java 进程，挂载日志目录，配置 `/actuator/health` 容器健康检查（`HEALTHCHECK` / K8s `livenessProbe` & `readinessProbe`）。

---

## 二、用最小成本测试防线，锁死 AI 的“改 A 坏 B”

用 AI 开发后端，最大的痛点不是“写不出代码”，而是**“改新功能时，AI 顺手把上周好好的老功能改坏了，你肉眼根本看不出来！”**

别让 AI 瞎写“测试 `getter/setter` 凑 80% 覆盖率”的垃圾单测，只要让 AI 维护好下面 **3 层极低成本、超高回报的测试防线**：

| 测试层级 | 测什么（把刀刃用在最值钱的地方） | 工具黑话 | 什么时候跑 |
| :--- | :--- | :--- | :--- |
| **1. 核心逻辑单元测试** | 金额与折扣计算、状态机流转规则、防超卖条件分支、参数边界与异常分支 | **JUnit 5 + Mockito + AssertJ**（纯内存，1 秒跑完 100 个用例） | 每次 AI 改完 Service 代码后立刻 `mvn test` |
| **2. 关键链路集成/切片测试** | 验证 Controller 参数 `@Valid` 拦截、全局异常处理、鉴权 401/403、**账号 B 访问账号 A 资源的越权拦截** | `@WebMvcTest` / `@SpringBootTest` + **Testcontainers**（启动真实临时 MySQL/Redis 容器，最逼真！） | 每个核心模块收尾 & 发版前 |
| **3. 自动化冒烟脚本** | 把核心业务闭环（登录 → 建单 → 查询 → 修改 → 越权拦截校验 → 取消）写成一份 `smoke.http` 或 `smoke.sh` 脚本 | **IDEA HTTP Client / curl / Apifox** | 每次部署测试环境后一键运行，10 秒确认大动脉全通 |

> **指挥 AI 写测试的秘诀**：明确告诉 AI —— “不要测简单 getter/setter，请重点覆盖：**正常主路径、边界值（0/负数/超长/空集合）、并发/重复提交幂等路径、越权拒绝路径、异常回滚路径**。”

---

## 三、Java 后端 AI 指挥四步工作流（从 0 到上线不翻车）

永远不要一句话扔给 AI：“帮我写一个完整的电商/CRM/OA 后端系统！”
按照下面 **4 步导演式节奏** 派活，你会发现 AI 几乎不犯低级错误，而且代码整洁得像 10 年资深工程师手写的：

```
第 1 步：契约先行（先定表 + 定接口，暂不写 Java 业务代码！）
  └─ 输出 Flyway 建表 DDL + 核心索引设计 + OpenAPI 接口入参/出参定义
  └─ 你按第 2 篇“建表 6 条铁律”审批过关！
          │
          ▼
第 2 步：焊死工程底座（一次性搭齐，后面所有业务复用）
  └─ 第 1 篇 7 大底座 + 认证鉴权基座（Sa-Token / Spring Security）+ 线程池与 Redis 封装
  └─ 启动跑通 `/api/health` 与登录接口，确认零报错！
          │
          ▼
第 3 步：纵向切片，逐模块交付（严禁一口气吐 30 个文件！）
  └─ 每次只做一个清晰闭环（例如：先做“商品模块”，跑通再做“订单模块”）
  └─ 每个模块强制交付：DTO/VO → Mapper/SQL → Service → Controller → 核心单测 + 冒烟用例
          │
          ▼
第 4 步：强制两轮 AI 专项自审（让 AI 自己当严格的 Code Reviewer！）
  └─ 第一轮：发第 2+3 篇“SQL 性能 + 事务 + 并发缓存”排雷审计 Prompt
  └─ 第二轮：发第 4 篇“安全越权 + OOM + 生产红线”审计 Prompt
  └─ 修完所有高危/中危项，跑完测试与冒烟，容器化打包上线！
```

---

## 四、5 组“烂 Prompt vs 架构师 Prompt”实战对比

下面 5 个场景覆盖了企业 Java 后端 80% 的日常需求，直接感受下**加了业内黑话和红线约束**后的威力差距：

### 场景 1：创建订单与扣库存
- **❌ 烂 Prompt**：“帮我写一个创建订单接口，要扣减商品库存并调用微信支付。”
  - *AI 翻车结果*：先查库存再更新（并发超卖）；把微信支付 HTTP 写进 `@Transactional`（长事务拖垮连接池）；直接用前端传的总价扣款（0.01 元漏洞）；不防重复点击。
- **✅ 架构师 Prompt**：
  > “请实现创建订单接口 `POST /api/orders`：
  > 1. 接入 `Idempotency-Key` + Redis 防重拦截；入参 `OrderCreateReq` 只传 `items(productId, qty)`，严禁信任前端传入的价格与 `userId`（`userId` 从当前登录上下文取，金额由后端查库用 `BigDecimal` 计算）；
  > 2. 扣库存采用数据库原子条件更新 `WHERE id=? AND stock>=?`，影响行数不为 1 抛 `BusinessException(STOCK_NOT_ENOUGH)`；
  > 3. 数据库写操作用 `TransactionTemplate`（或短 `@Transactional(rollbackFor = Exception.class)`）包住，**预支付 HTTP 调用必须放在本地事务提交之后**，且设置 5 秒超时；
  > 4. 补齐核心单测覆盖：正常下单、库存不足回滚、重复请求幂等拦截。”

### 场景 2：带关联信息与动态排序的分页查询
- **❌ 烂 Prompt**：“写一个订单分页查询接口，要返回下单人昵称，支持按创建时间或金额排序。”
  - *AI 翻车结果*：循环里 `selectById` 查用户（N+1）；XML 里写 `ORDER BY ${sortField}`（SQL 注入）；不限制 `pageSize`（前端传 999999 直接 OOM）。
- **✅ 架构师 Prompt**：
  > “请实现订单分页接口 `GET /api/orders`：
  > 1. 强校验当前租户/用户数据归属，限制最大 `pageSize <= 100`；
  > 2. 返回 `OrderVO` 需附带创建人昵称，**严禁在循环内查库**，请收集本页 `userIds` 批量 `selectBatchIds` 转 Map 组装；
  > 3. 支持按 `createdAt`、`totalAmount` 动态排序，**严禁 `${}` 裸拼接**，请通过后端白名单 Map 映射合法列名；
  > 4. 给出该查询对应的 MySQL 联合索引建议，确保 `EXPLAIN` 无全表扫描。”

### 场景 3：导出几万条财务明细 Excel
- **❌ 烂 Prompt**：“加一个导出订单 Excel 的接口。”
  - *AI 翻车结果*：用 `selectList` 一把全拉进内存 + Apache POI `XSSFWorkbook`，上线 2 个人点导出直接 OOM 崩溃。
- **✅ 架构师 Prompt**：
  > “请实现订单明细导出接口：
  > 1. 校验导出权限并按当前租户/用户过滤数据，同时加 Redis 限流防连续点击；
  > 2. **严禁一次性全量查库和使用原生 POI**，请采用 **EasyExcel + 游标分页（每次 2000 条）流式写入** HTTP 响应流，并设置最大导出条数上限（如 5 万条，超过提示走异步导出）；
  > 3. 金额、时间、手机号在导出 VO 中按规范格式化和脱敏。”

### 场景 4：接收第三方支付/回调通知
- **❌ 烂 Prompt**：“写一个接收第三方支付成功回调的接口，收到后把订单状态改成已支付并给用户加积分。”
  - *AI 翻车结果*：没验签（黑客伪造回调 0 元购！）；回调发 3 次就给用户加了 3 次积分；加积分挂了整个回调报 500 引发无限重试。
- **✅ 架构师 Prompt**：
  > “请实现支付结果回调接口 `POST /api/callbacks/pay`：
  > 1. **第一行必须校验第三方请求签名**（验签失败记告警日志直接拒绝）；
  > 2. 校验回调金额与我方订单实付金额严格一致；
  > 3. 使用状态机原子条件更新 `WHERE order_no=? AND status='UNPAID'` 保证**天然幂等**，若订单已是 `PAID` 直接返回第三方要求的 `SUCCESS` 应答；
  > 4. 事务提交成功后（`afterCommit`），发 MQ 事件异步发放积分，主回调接口快速返回。”

### 场景 5：构建生产级 Dockerfile
- **❌ 烂 Prompt**：“帮我写个 Dockerfile 打包这个 Spring Boot 项目。”
  - *AI 翻车结果*：用 800MB JDK 完整镜像 + root 运行 + Shell 形式启动导致优雅停机失效 + 没设 JVM 容器内存比例 + 容器时区错差 8 小时。
- **✅ 架构师 Prompt**：
  > “请编写生产级多阶段 `Dockerfile`：
  > 1. 构建阶段使用 `maven:3.9-eclipse-temurin-21`，运行阶段使用精简 `eclipse-temurin:21-jre`，创建非 root 用户运行；
  > 2. 设置 `TZ=Asia/Shanghai` 时区；
  > 3. JVM 参数使用 `-XX:MaxRAMPercentage=70.0 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/app/logs/heap.hprof`；
  > 4. `ENTRYPOINT` 必须采用 **exec JSON 数组形式**确保接收 `SIGTERM` 配合 Spring Boot `server.shutdown=graceful` 优雅停机，并配好 `HEALTHCHECK`。”

---

## 五、Java 报错排错的“投喂五件套”

后端报错时，**千万不要只跟 AI 说“报 500 了帮我修一下”**，也不要把 500 行无关日志全糊脸上。直接把下面 **5 样精准情报** 贴给 AI，95% 的 Bug 一次定位根治：

1. **最底层的 `Caused by:` + 第一行你项目包名的堆栈**（见第 4 篇倒序抓凶手法）；
2. **完整的请求信息**：URL、HTTP Method、请求头关键字段、原始 JSON 入参和后端返回体；
3. **案发相关的最小代码切片**：报错行上下 30 行代码 + 相关 Entity/Mapper/SQL；
4. **环境与配置上下文**：JDK 版本、Spring Boot 版本、脱敏后的相关 `application.yml` 配置片段；
5. **如果是数据库或并发问题**：贴上实际执行的 SQL（开启 `mybatis-plus` 日志拿到）、`EXPLAIN` 输出或 `show create table` 表结构！

---

## 六、上线前终极 15 条生死验收清单

任何一个 Java 后端服务准备上生产环境前，拿这张清单过一遍，能替你挡掉 99% 的半夜告警电话：

### 工程底座与规范
1. [ ] **环境与密钥隔离**：`application-prod.yml` 无任何硬编码明文密码/密钥，全部通过环境变量或配置中心注入。
2. [ ] **前后端序列化无坑**：雪花 `Long` ID 自动转 `String`，`LocalDateTime` 格式与 `Asia/Shanghai` 时区统一无 8 小时偏差。
3. [ ] **异常与日志规范**：全局异常拦截绝不向前端吐 SQL/Java 堆栈；全链路 `traceId` 正常串联且 `MDC.clear()` 已落位。

### 数据层与事务
4. [ ] **SQL 体检过关**：高频查询已用 `EXPLAIN` 确认命中索引无全表扫描；无循环查库（N+1）；无 `${}` 裸拼注入。
5. [ ] **事务与金额安全**：所有 `@Transactional` 均显式指定 `rollbackFor = Exception.class`，事务内无外部 HTTP/长耗时 IO；金额全用 `DECIMAL` + `BigDecimal`。
6. [ ] **变更脚本与防误删**：Flyway 迁移脚本可在空库从头跑通；MyBatis-Plus 已开启 `BlockAttackInnerInterceptor` 防全表删改；JDBC 已开 `rewriteBatchedStatements=true`。

### 并发、缓存与高可靠
7. [ ] **线程池与 `ThreadLocal` 安全**：代码库零 `Executors.new*`，全部使用有界自定义线程池；所有 `ThreadLocal` 均在 `finally` 清理。
8. [ ] **Redis 与外部调用安全**：无生产 `KEYS *`；缓存 Key 全带随机抖动 TTL；外部 HTTP 客户端全复用连接池且设了连接/读取超时。
9. [ ] **幂等与防重**：创建订单、支付回调、MQ 消费等核心写操作全部经过重复提交测试，发 3 遍结果依然准确唯一。

### 安全红线
10. [ ] **越权专项测试通过**：拿账号 B 的 Token 实测读写删除账号 A 的资源 ID，全部被拦截返回 403/404。
11. [ ] **敏感数据与大文件安全**：密码 BCrypt 加密；日志和返回体已脱敏；大 Excel 使用 EasyExcel 流式分页导出。
12. [ ] **生产入口收敛**：生产环境已关闭 Swagger/Knife4j 在线文档，`/actuator/**` 仅开放 `/health` 探活（禁止公网暴露 `/env`、`/heapdump`）。

### 部署与稳定性
13. [ ] **集群多实例安全**：多副本部署时，所有 `@Scheduled` 定时任务已加 ShedLock/XXL-JOB 互斥，不会重复执行。
14. [ ] **容器化参数正确**：Dockerfile 采用 exec 数组 `ENTRYPOINT` + 非 root + `TZ=Asia/Shanghai` + `-XX:MaxRAMPercentage=70.0` + `HeapDumpOnOutOfMemoryError` + `server.shutdown=graceful`。
15. [ ] **核心链路自动化验证**：`mvn test` 全部绿灯，核心业务闭环冒烟脚本在预发/测试环境一键跑通！
