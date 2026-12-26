# 第二篇：数据层、SQL 性能与事务防雷指南 —— 后端 80% 的线上故障都出在这里

> **本篇目标**：业务代码写得再漂亮，只要表结构建歪了、SQL 扫全表了、事务偷偷失效了，线上就会立刻变成“数据错乱 + 接口 10 秒超时 + 数据库 CPU 100%”。看完这篇，你就能一眼审出 AI 写的 DDL、SQL、MyBatis-Plus 和 `@Transactional` 里藏着的致命暗雷。

---

## 目录

1. [一、表结构设计 6 条铁律（表建烂了，代码救不了）](#一表结构设计-6-条铁律表建烂了代码救不了)
2. [二、3 分钟建立 MySQL 索引直觉（够审 95% 的 SQL）](#二3-分钟建立-mysql-索引直觉够审-95-的-sql)
3. [三、AI 写 MyBatis-Plus / SQL 最常埋的 7 颗隐形大雷](#三ai-写-mybatis-plus--sql-最常埋的-7-颗隐形大雷)
4. [四、`@Transactional` 事务失效的 6 大经典现场 + 长事务杀手](#四transactional-事务失效的-6-大经典现场--长事务杀手)
5. [五、并发更新冲突与防超卖（锁的正确选型）](#五并发更新冲突与防超卖锁的正确选型)
6. [六、指挥 AI 实操卡片](#六指挥-ai-实操卡片)

---

## 一、表结构设计 6 条铁律（表建烂了，代码救不了）

每次做新功能，**千万别让 AI 一上来就写 Java 代码**——先让它输出建表 DDL，你按下面 6 条铁律审核过关后再开工！

### 铁律 1：主键选自增 `BIGINT` 还是雪花 ID，别用随机 UUID！
- **单库常规业务**：`BIGINT UNSIGNED AUTO_INCREMENT`（简单、递增、占空间小、插入性能最优）。
- **防暴露业务量 / 分布式扩展**：`BIGINT` 存 **雪花算法 ID（Snowflake，MyBatis-Plus `IdType.ASSIGN_ID`）**，趋势递增且不暴露订单总数（别忘了第 1 篇说的：转给前端时转 `String`！）。
- **为什么别用随机 `UUID` 当 MySQL InnoDB 主键？** 因为 InnoDB 表数据是按主键顺序存在 B+ 树里的，随机 UUID 会导致每次插入都在树中间硬塞，引发剧烈的**页分裂（Page Split）**，数据上百万后写入性能直接腰斩，且所有二级索引都要冗余存超长的 36 字节主键！

### 铁律 2：存钱绝不用 `FLOAT`/`DOUBLE`，Java 里绝不 `new BigDecimal(double)`！
- 二进制浮点数天生无法精确表示 `0.1 + 0.2`（会变成 `0.30000000000000004`），金融/电商账目差一分钱都对不上！
- **正确规范**：
  - 数据库一律用 **`DECIMAL(12, 2)`**，或者直接以“分”为单位存 **`BIGINT`**（彻底消灭小数）；
  - Java 对应 `BigDecimal`，创建时**必须用字符串 `new BigDecimal("0.1")` 或 `BigDecimal.valueOf(0.1)`**，除法必须显式指定精度与舍入模式（如 `RoundingMode.HALF_UP`），否则遇到 `10 / 3` 无限循环小数直接抛 `ArithmeticException` 崩溃！

### 铁律 3：破解“逻辑删除 + 唯一索引”的经典死局！
AI 非常喜欢在表里同时加上 `deleted TINYINT DEFAULT 0`（逻辑删除）和 `UNIQUE KEY uk_email (email)`。
- **必踩死局**：用户 A 用 `a@test.com` 注册 → 注销账号（`deleted` 改成 `1`）→ 过两天又用 `a@test.com` 重新注册 → 数据库直接报错 `Duplicate entry 'a@test.com'`！甚至把 `UNIQUE(email, deleted)` 建在一起也没用，注销第二次照样冲突！
- **架构师级解法**：把 `deleted` 改成 **`deleted_at BIGINT NOT NULL DEFAULT 0`**（未删除是 `0`，删除时写入当前毫秒时间戳），再建联合唯一索引 **`UNIQUE KEY uk_email_deleted (email, deleted_at)`**！既能无限次删了重建，又严格保证未删除记录全局唯一！

### 铁律 4：字符集统一 `utf8mb4`，字段尽量 `NOT NULL` 并给默认值
- 绝不用老旧的 `utf8`（MySQL 里的 `utf8` 其实是残血 3 字节 `utf8mb3`，用户昵称里带个 Emoji 表情直接插入报错！），一律 **`utf8mb4` + `utf8mb4_0900_ai_ci`**（MySQL 8）。
- 尽量设置 `NOT NULL DEFAULT ''` 或 `DEFAULT 0`，避免 `NULL` 引发 `COUNT(col)` 漏算、`!=` 查不出来、以及 Java 里满天飞的空指针 `NullPointerException`。

### 铁律 5：时间字段用 `DATETIME`，标配审计字段
- `TIMESTAMP` 在 2038 年会溢出，普通业务时间统一推荐 **`DATETIME`**（带毫秒需求用 `DATETIME(3)`）。
- 每张核心业务表标配：`created_at`、`updated_at`、`created_by`、`updated_by`、`deleted_at`（需要并发控制的核心表加 `version INT NOT NULL DEFAULT 0`）。

### 铁律 6：不建数据库物理外键（Foreign Key），但关联字段必加索引！
- 物理外键在并发写时容易引发隐形锁竞争和死锁，且后续做数据归档、逻辑删除、表迁移极其痛苦。
- 业界主流规范：**外键约束放在 Service 应用层保证**，但 `user_id`、`order_id` 这类关联字段**必须加普通索引**！

---

## 二、3 分钟建立 MySQL 索引直觉（够审 95% 的 SQL）

你不用背 B+ 树底层源码，只需要记住这 3 个概念，就能秒杀 95% 的慢查询：

1. **查字典类比（聚簇索引 vs 二级索引 vs 回表）**：
   - **主键索引（聚簇索引）** = 字典正文（按页码排好，找到主键就拿到整行数据）。
   - **普通索引（二级索引）** = 字典前面的部首目录（查完目录拿到主键 ID，再回正文翻一次拿到整行数据，这个过程叫**回表**）。
   - **覆盖索引**：你要查的字段刚好全在目录里（比如 `SELECT id, status FROM orders WHERE user_id = 1`，建了联合索引 `(user_id, status)`），连正文都不用翻，**速度飙升！**
2. **联合索引的“最左前缀原则”**：
   - 建了一个联合索引 `(tenant_id, status, created_at)`，相当于同时拥有了 `(tenant_id)`、`(tenant_id, status)`、`(tenant_id, status, created_at)` 三个索引。
   - **关键规律**：把**等值查询（`=`）的列放左边，范围查询（`>` / `<` / `BETWEEN`）或排序列放右边**！如果条件里根本没带 `tenant_id`，单查 `status` 这个联合索引就废了！
3. **5 秒体检任意 SQL 的终极神器：`EXPLAIN`**
   只要觉得某个查询可能慢，立刻让 AI 在 MySQL 里跑 `EXPLAIN <你的 SQL>`，**只盯这 3 列**：

| `EXPLAIN` 字段 | 健康（绿灯） | 危险（红灯，立刻让 AI 改！） |
| :--- | :--- | :--- |
| **`type`** | `const` / `eq_ref` / `ref` / `range` | **`ALL`（全表扫描！）** 或 `index`（全索引扫描） |
| **`key`** | 显示命中了具体索引名 | **`NULL`（没走任何索引！）** |
| **`Extra`** | `Using index`（覆盖索引，极佳！） | `Using filesort`（额外文件排序）、`Using temporary`（建临时表） |

---

## 三、AI 写 MyBatis-Plus / SQL 最常埋的 7 颗隐形大雷

下面这 7 个坑，在本地测试库只有 10 条数据时完全看不出来，一上生产 10 万条数据立刻爆雷！

### 雷 1：N+1 查询（第一高发性能杀手！）
- **AI 的偷懒写法**：先查出 100 条订单列表，然后在 `for` 循环里对每条订单调一次 `userMapper.selectById(order.getUserId())` 补全用户名。
- **后果**：查 1 页数据打了 **101 次数据库**！并发一上来连接池直接被打穿。
- **指挥 AI 的标准写法**：
  > “严禁在循环内查库！先提取所有 `userId` 去重成 `Set<Long>`，用 `selectBatchIds` 一次批量查出并转成 `Map<Long, User>`，再在内存组装 VO。”

### 雷 2：深分页卡死（`LIMIT 500000, 20`）
- **原理**：MySQL 执行 `LIMIT 500000, 20` 不是直接跳到第 50 万条，而是把前 **500020 条完整行全部读出来排序再扔掉前 50 万条**！翻到后面页数接口直接 5 秒起步。
- **解法黑话**：
  - **游标分页 / 滚动加载**（最优，适合无限下拉、定时同步任务）：记住上一页最后一条的 `id`，下一页查 `WHERE id < #{lastId} ORDER BY id DESC LIMIT 20`（无论翻多少页永远 5 毫秒！）；
  - **延迟关联**（适合必须跳页的后台表格）：先在覆盖索引里只查出那 20 个主键 `id`，再 `JOIN` 回原表拿详情！

### 雷 3：SQL 注入暗雷（`${}` vs `#{}`）
- MyBatis 里 **`#{param}` 是预编译占位符（安全）**，而 **`${param}` 是裸字符串拼接（高危 SQL 注入！）**。
- **高频失守点**：表格支持前端传参按不同列排序（`sortField`、`sortOrder`），`ORDER BY` 后面不能用 `#{}`，AI 经常直接写 `ORDER BY ${sortField} ${sortOrder}`——黑客传个 `; DROP TABLE users;--` 或时间盲注就直接沦陷！
- **红线指令**：任何动态排序字段和方向，必须通过后端**严格白名单 `Map<String, String>` 映射**（不在白名单里的字段直接忽略或报错），绝对禁止直接拼接前端传来的列名！

### 雷 4：索引失效的 4 种“AI 常见蠢写法”
| AI 容易写的坏 SQL | 为什么索引废了 | 正确的改写指令 |
| :--- | :--- | :--- |
| `WHERE DATE(created_at) = '2026-12-26'` | 对索引列套函数，MySQL 无法走索引 | 改为范围查询：`created_at >= '2026-12-26 00:00:00' AND created_at < '2026-12-27 00:00:00'` |
| `WHERE name LIKE '%张三%'` | 左模糊 `%` 开头无法走 B+ 树索引 | 尽量右模糊 `LIKE '张三%'`；真需要全文搜索上 **Elasticsearch** 或 MySQL 全文索引 |
| `WHERE phone = 13800138000`（列是 `VARCHAR`） | 字符串列传数字引发隐式类型转换 | 保证参数类型与表字段严格一致（字符串传 String） |
| `WHERE user_id = 1 OR remark = 'vip'` | `OR` 右边字段没索引导致整句退化全表扫描 | 拆成 `UNION ALL` 或补齐索引 |

### 雷 5：假批量写入（插 1 万条要 30 秒！）
- **AI 常见误区**：以为调了 MyBatis-Plus 的 `service.saveBatch(list)` 就很快了！
- **真相**：MySQL JDBC 驱动默认并不会真的合并批量插入包，依然是一条条发给数据库！
- **救命配置**：必须在 `application.yml` 的数据库连接 URL 后面加上 **`rewriteBatchedStatements=true`**，并且每次分批大小控制在 `500~1000` 条（防止单包超过 `max_allowed_packet`），速度瞬间提速 10~50 倍！

### 雷 6：无上限 `selectList()` 拉爆内存
- AI 写导出或下拉选项接口时，经常一把 `mapper.selectList(wrapper)` 不加限制。表里涨到 50 万行后，一次请求直接把 JVM 堆内存干爆（OOM）。
- **红线指令**：任何列表接口强制分页（且限制最大 `pageSize <= 200`）；大数据导出严禁一次性全查，必须走游标/分批流式写入（见第 4 篇 EasyExcel）。

### 雷 7：动态条件没判空导致全表更新/删除
- 写 `LambdaUpdateWrapper` 更新状态时，如果前端传的 `orderId` 为 `null` 且条件没做强制校验，一旦漏了 `WHERE` 条件就会把整张表全改掉！
- **安全护栏**：开启 MyBatis-Plus 的 **`BlockAttackInnerInterceptor`（防全表更新与删除插件）**，任何没有 `WHERE` 条件的 `UPDATE`/`DELETE` 直接在底层拦截报错！

---

## 四、`@Transactional` 事务失效的 6 大经典现场 + 长事务杀手

数据库事务保证“扣钱和加积分要么一起成功，要么一起回滚”。Spring 的 `@Transactional` 看似一个注解搞定，但 **AI 写出来的代码十有八九藏着下面 6 种“加了注解却根本没生效”的幽灵 Bug**：

| 失效现场 | 为什么失效（通俗原理） | 怎么一眼揪出并让 AI 修 |
| :--- | :--- | :--- |
| **1. 同类内部自调用（最高频！）** | Service 里方法 A 调了同一个类里带 `@Transactional` 的方法 B（`this.methodB()`）。Spring 事务靠动态代理生效，`this.` 直接绕过了代理！ | 把方法 B 拆到另一个 Service/Manager，或使用 `TransactionTemplate` 编程式事务（最稳，彻底告别代理坑！） |
| **2. 异常被 `try-catch` 吞掉了** | AI 在事务方法里写了 `try { ... } catch (Exception e) { log.error(...); }` 没往外抛，Spring 以为执行成功，直接提交了脏数据！ | 捕获记录日志后必须重新抛出 `throw e;`（或手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`） |
| **3. 没写 `rollbackFor`** | Spring 默认**只对 `RuntimeException` 和 `Error` 回滚**！如果抛出了 `IOException`、`SQLException` 等受检异常，事务竟然不回滚！ | 团队铁律：所有注解一律强制写全 **`@Transactional(rollbackFor = Exception.class)`**！ |
| **4. 方法不是 `public`** | 加在 `private` / `protected` 方法上，Spring AOP 代理拦截不到（甚至连报错都不给你报，静默失效！） | 事务方法必须是 `public` |
| **5. 事务里开了新线程** | 在 `@Transactional` 方法里用线程池或 `CompletableFuture` 异步写库，子线程拿到的是另一个数据库连接，主线程回滚管不到子线程！ | 不要在事务内跨线程写库；把异步通知放到**事务提交成功后（`TransactionSynchronization.afterCommit`）**再触发！ |
| **6. 传播行为用错** | 子方法想独立记一条操作日志（不管主业务成败都要保留），没配 `Propagation.REQUIRES_NEW` 导致一起被回滚 | 明确区分 `REQUIRED`（默认共生死）和 `REQUIRES_NEW`（独立新事务） |

### ⚠️ 比事务失效更可怕的隐藏杀手：**长事务拖垮整个系统！**

```java
// ❌ 极其危险的 AI 常见写法：
@Transactional(rollbackFor = Exception.class)
public void createOrder(OrderReq req) {
    orderMapper.insert(order);           // 占用 1 个数据库连接 + 加上了行锁
    ossClient.uploadContract(file);      // ❌ 外部网络上传耗时 5 秒！连接一直被霸占！
    thirdPartyPayClient.prepay(order);   // ❌ 外部 HTTP 调用耗时 3 秒！
    smsClient.sendNotice(userPhone);     // ❌ 发短信耗时 1 秒！
}
```
- **后果**：数据库连接池（HikariCP）默认只有 10~20 个连接！只要同时有 20 个人下单，全部连接被外部 HTTP 卡死 9 秒，**全公司所有其他接口瞬间全部超时雪崩！**
- **铁律**：**数据库事务里只做纯粹的本地数据库读写，绝对禁止包含 HTTP 远程调用、文件上传、发短信/邮件、复杂大循环计算！** 缩小事务粒度，优先用 `TransactionTemplate` 只包住那几毫秒的 DB 写操作。

---

## 五、并发更新冲突与防超卖（锁的正确选型）

当两个人**同一毫秒**点击抢购最后 1 件商品，或者两笔扣款同时打到同一个账户，普通的“先查余额 → 判断够不够 → 再 `UPDATE` 写回”写法（AI 默认 99% 会这么写！）**100% 会发生超卖或扣成负数**！

```
线程 A：SELECT stock (读到 1) ──► 判断 1>=1 ──► UPDATE stock = 0
线程 B：SELECT stock (也读到 1!) ──► 判断 1>=1 ──► UPDATE stock = 0  ← 卖出了 2 件，库存却只扣了 1！
```

### 三种标准解法怎么选？

| 方案 | 实现方式（直接说给 AI 听） | 适用场景 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **1. 数据库原子条件更新（最简最香！）** | `UPDATE product SET stock = stock - #{qty} WHERE id = #{id} AND stock >= #{qty}`，校验返回受影响行数 `== 1` | 扣库存、扣余额、领取优惠券、**状态机流转（`WHERE id = ? AND status = 'UNPAID'`）** | **一行 SQL 解决并发安全，性能极高、无死锁烦恼，强烈首选！** |
| **2. 乐观锁（`@Version`）** | 表加 `version` 字段，更新时带 `WHERE id = ? AND version = #{oldVersion}` 并 `version = version + 1`（MyBatis-Plus 内置 `OptimisticLockerInnerInterceptor`） | 读多写少、协同编辑表单防互相覆盖 | 不加数据库长锁，但冲突高时需业务层重试或提示用户刷新 |
| **3. 悲观锁（`FOR UPDATE`）** | 事务内 `SELECT * FROM account WHERE id = ? FOR UPDATE` | 写冲突极高、多字段强一致复杂金融账务 | **红线警告：WHERE 条件必须走索引，否则行锁升级成锁整张表！** 多行加锁必须按主键 ID 升序锁定防止死锁 |

---

## 六、指挥 AI 实操卡片

### 6.1 数据层与事务黑话对照表

| 你脑子里的想法 | 对 AI 说的专业黑话 |
| :--- | :--- |
| “删过的用户再用同邮箱注册居然报错唯一冲突” | 将 `deleted` 改为 `deleted_at BIGINT DEFAULT 0`（删除写毫秒时间戳），建联合唯一索引 `UNIQUE(email, deleted_at)` |
| “循环查关联表太慢了” | 消除 **N+1 查询**：先提取关联 ID 集合批量 `IN` 查询构造成 `Map`，再在内存中组装 VO |
| “翻到第 5000 页接口卡死” | 解决**深分页**：滚动列表改用**游标分页（Seek/Cursor Pagination）**，跳页表格改用**延迟关联（先覆盖索引查主键再 JOIN）** |
| “批量导 5000 条数据太慢了” | 开启 JDBC 参数 `rewriteBatchedStatements=true`，按每批 500 条执行批量写入 |
| “怕 AI 写错代码不小心把整张表全删/全改了” | 注册 MyBatis-Plus `BlockAttackInnerInterceptor` 防止全表更新/删除 |
| “这个转账/下单要保证同时成功或回滚，且别拖垮连接池” | 外部 HTTP/通知放在事务外，核心 DB 变更使用 **`TransactionTemplate`（或 `@Transactional(rollbackFor = Exception.class)`）**，通知放 `afterCommit` 回调 |
| “防止两人同时买最后一件商品超卖 / 重复支付改状态” | 禁止先查后改，使用数据库**原子条件更新（CAS：`WHERE id=? AND stock>=?` / `AND status='PENDING'`）**校验受影响行数 |

### 6.2 数据层设计 & 排雷审查 Prompt 模板

> **模板（让 AI 先交 DDL 审批）**：
> 请先为【订单与库存】模块设计 MySQL 8 建表 DDL（编写为 Flyway 迁移脚本 `V2__order.sql`），**暂不要写 Java 代码**。要求：
> 1. 字符集 `utf8mb4`，金额一律用 `DECIMAL(12,2)`，时间用 `DATETIME`，包含标准审计字段，逻辑删除采用 `deleted_at BIGINT DEFAULT 0` 解决唯一索引冲突；
> 2. 不建物理外键，但列出所有高频查询场景并设计合理的**联合索引**（符合最左前缀原则，附带索引设计理由）；
> 3. 说明并发扣库存与订单状态流转如何通过原子条件更新防超卖和重复处理。

> **模板（写完代码后让 AI 自我排雷）**：
> 请以资深 DBA 和 Java 架构师的身份审查上述 Service 与 Mapper 代码，逐条检查以下 7 项，有问题直接指出并重构：
> 1. 是否存在循环查库（N+1）或无分页上限查询？
> 2. 是否存在 `${}` SQL 注入风险（尤其是动态排序）？
> 3. 查询条件是否会触发索引失效（对索引列用函数、左模糊、隐式转换）？
> 4. `@Transactional` 是否显式声明了 `rollbackFor = Exception.class`？是否存在同类自调用、异常被吞、或事务内包含远程 HTTP/文件 IO 等长事务问题？
> 5. 金额计算是否全部安全使用 `BigDecimal`？
> 6. 并发写操作（扣减/状态流转）是否存在先查后改的竞态漏洞？

### 6.3 数据层验收自检清单

- [ ] 钱相关字段全部是 `DECIMAL` / `BigDecimal`（无 `double`/`float`）？
- [ ] 需要唯一约束且支持逻辑删除的表，是否采用了 `deleted_at` 方案？
- [ ] 核心复杂查询是否用 `EXPLAIN` 检查过，没有出现 `type = ALL` 全表扫描？
- [ ] 所有动态排序字段是否经过了白名单校验，零 `${}` 裸拼用户输入？
- [ ] 所有 `@Transactional` 是否都带 `rollbackFor = Exception.class`，且事务内不含外部网络请求？
- [ ] `BlockAttackInnerInterceptor` 防全表误删插件和 `rewriteBatchedStatements=true` 是否已配置？
