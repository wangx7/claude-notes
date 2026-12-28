# 第四篇：数据持久层实战（MyBatis 与 MyBatis-Plus）

> **本篇目标**：国内 90% 的企业 Java 后端都采用 **MyBatis-Plus（负责 80% 单表 CRUD）+ 原生 MyBatis XML（负责 20% 复杂联表、统计与报表）** 的双轨模式。看完这篇，你能轻松读懂公司老项目里满屏的 `ServiceImpl`、`LambdaQueryWrapper` 和 `.xml` 动态 SQL，也能独立写出干净、安全的增删改查和分页联查。
>
> **与其他讲义的分工**：
> - 补 SQL 基础（建表、`JOIN`、索引、`GROUP BY`）→ [MySQL 基础教程](../mysql-tutorial.md) / [MySQL 动手实战](../mysql-hands-on-tutorial.md)
> - 慢 SQL 调优、`EXPLAIN`、N+1、深分页、分布式事务防雷 → [Java 后端 AI 指挥官讲义 · 第 2 篇](../Java后端AI指挥官讲义/02_数据层SQL性能与事务防雷指南.md)
>
> **系列导航**：[← 上一篇：Spring 与 Spring Boot 核心机制与注解图鉴](./03_Spring与SpringBoot核心机制与注解图鉴.md) ｜ [返回总目录](./README.md) ｜ [下一篇：日常开发高频能力与企业工程生态 →](./05_日常开发高频能力与企业工程生态.md)

---

## 一、先理清关系：MyBatis vs MyBatis-Plus

很多新人以为这是两套框架，其实 **MyBatis-Plus（简称 MP）是 MyBatis 的无侵入增强插件**（只做增强不做改变）：

```text
                 ┌─────────────────────────────────────────┐
                 │         你的 Java 业务代码 (Service)      │
                 └───────────────┬───────────┬─────────────┘
                                 │           │
         80% 简单单表增删改查      ▼           ▼    20% 复杂多表 JOIN / 聚合统计
                  ┌──────────────────┐   ┌──────────────────┐
                  │  MyBatis-Plus    │   │ 原生 MyBatis XML  │
                  │  BaseMapper /    │   │ XxxMapper.xml    │
                  │  LambdaWrapper   │   │ 手写动态 SQL      │
                  └────────┬─────────┘   └────────┬─────────┘
                           └──────────┬───────────┘
                                      ▼
                            MySQL 数据库（JDBC）
```

**一句话选型**：
- 单表按 ID 查、按条件筛选、单表分页、插入、修改、删除 → **直接用 MyBatis-Plus**，零 SQL；
- 跨 2~3 张表 `LEFT JOIN`、复杂 `GROUP BY` 统计报表、复杂 `CASE WHEN` → **直接写 MyBatis XML**，SQL 一目了然、好调优！

---

## 二、MyBatis-Plus 核心实战（单表零 SQL）

### 2.1 Entity 实体类注解全解析

数据库表是下划线命名（`create_time`），Java 类是驼峰命名（`createTime`），MP 默认开启了自动驼峰映射（`map-underscore-to-camel-case: true`）。核心注解就 4 个：

```java
@Data
@TableName("biz_repair_order") // 1. 绑定数据库表名（类名和表名不一致时必写）
public class RepairOrder {

    // 2. 主键策略：
    //    IdType.AUTO      → 数据库自增 BIGINT AUTO_INCREMENT
    //    IdType.ASSIGN_ID → MP 内置雪花算法（19位 Long，分布式/微服务最常见，BladeX/RuoYi-Plus 默认！）
    @TableId(value = "id", type = IdType.ASSIGN_ID)
    private Long id;

    private String orderNo;
    private String title;
    private Integer status;
    private Long reporterId;

    // 3. 字段映射与自动填充：
    //    fill = FieldFill.INSERT        → 插入时自动填 createTime（需配 MetaObjectHandler）
    //    fill = FieldFill.INSERT_UPDATE → 插入和更新时自动填 updateTime
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    // 数据库表里【不存在】的辅助字段，必须标 exist = false，否则 MP 生成的 SELECT 会报错 Unknown column！
    @TableField(exist = false)
    private String reporterName;

    // 4. 逻辑删除标记（0未删，1已删）：
    //    加了这个注解后，调用 deleteById(1L) 实际执行的是 UPDATE ... SET is_deleted = 1 WHERE id = 1
    //    且 MP 所有自动生成的 SELECT 都会自动追加 AND is_deleted = 0！
    //    ⚠️ 注意：你自己手写的 XML SQL 不会自动加 is_deleted = 0，必须手动写上！
    @TableLogic
    private Integer isDeleted;
}
```

### 2.2 `BaseMapper<T>` vs `IService<T>` / `ServiceImpl`（公司项目标准套路）

打开公司项目（如 BladeX、JeecgBoot、RuoYi-Plus），你会发现 Service 和 Mapper 长这样：

```java
// 1. Mapper 接口：继承 BaseMapper<实体类>，立刻获得 17+ 单表 CRUD 方法
@Mapper
public interface RepairOrderMapper extends BaseMapper<RepairOrder> {
    // 自定义复杂 SQL 方法写在这里，对应到 RepairOrderMapper.xml
}

// 2. Service 接口：继承 IService<实体类>
public interface IRepairOrderService extends IService<RepairOrder> {
    void createOrder(RepairCreateReq req);
}

// 3. Service 实现类：继承 ServiceImpl<Mapper, 实体类>
@Service
public class RepairOrderServiceImpl extends ServiceImpl<RepairOrderMapper, RepairOrder>
        implements IRepairOrderService {

    // ServiceImpl 内部已经自动注入了 baseMapper（即 RepairOrderMapper），直接可用！
}
```

**两者有什么区别？日常怎么用？**

| 层次 | 常见方法 | 适用场景 |
| :--- | :--- | :--- |
| **`BaseMapper`**（偏底层，贴近 SQL） | `insert`、`deleteById`、`updateById`、`selectById`、`selectBatchIds`、`selectList`、`selectOne`、`selectCount`、`selectPage` | 在本 Service 里调 `baseMapper.xxx()` 或跨业务注入别人 `XxxMapper` |
| **`IService` / `ServiceImpl`**（对 Mapper 的二次封装） | `save`、`saveBatch`（批量插入）、`saveOrUpdate`、`getById`、`listByIds`、`page`、链式 `lambdaQuery()` / `lambdaUpdate()` | 写本表业务非常简洁，特别是 **`saveBatch(list, 500)`** 和链式查询 |

> **团队规范提示**：虽然 `IService` 很方便，但**不要在 Controller 里直接调 `service.save(entity)` 或 `service.list(wrapper)`**，查询条件和入参转换一律收口在 Service 层方法内！

### 2.3 `LambdaQueryWrapper` & `LambdaUpdateWrapper` 高频写法

相比手写字符串列名的 `QueryWrapper`（如 `.eq("user_name", ...)`，字段改名不会报错），**公司一律推荐用 `LambdaQueryWrapper`**（编译期强类型检查，改字段名 IDEA 自动重构）：

```java
// 场景 1：动态条件查询（最常见！第一个 boolean 参数为 true 才拼这个条件）
List<RepairOrder> list = baseMapper.selectList(
    new LambdaQueryWrapper<RepairOrder>()
        // 等价 SQL: WHERE status = ? AND title LIKE '%漏水%' AND create_time >= ?
        .eq(query.getStatus() != null, RepairOrder::getStatus, query.getStatus())
        .like(StringUtils.isNotBlank(query.getKeyword()), RepairOrder::getTitle, query.getKeyword())
        .ge(query.getStartTime() != null, RepairOrder::getCreateTime, query.getStartTime())
        .in(CollectionUtils.isNotEmpty(query.getIds()), RepairOrder::getId, query.getIds())
        // 只查需要的列，避免 SELECT * 拖慢网络和内存
        .select(RepairOrder::getId, RepairOrder::getOrderNo, RepairOrder::getTitle, RepairOrder::getStatus)
        .orderByDesc(RepairOrder::getCreateTime)
);

// 场景 2：带括号的 AND + OR 嵌套查询
// 目标 SQL: WHERE is_deleted = 0 AND status = 1 AND (title LIKE '%电梯%' OR order_no LIKE '%电梯%')
List<RepairOrder> orList = baseMapper.selectList(
    new LambdaQueryWrapper<RepairOrder>()
        .eq(RepairOrder::getStatus, 1)
        .and(StringUtils.isNotBlank(kw), w -> w
            .like(RepairOrder::getTitle, kw)
            .or()
            .like(RepairOrder::getOrderNo, kw)
        )
);

// 场景 3：查单条记录防报错（⚠️ selectOne 查出超过 1 条会直接抛 TooManyResultsException！）
RepairOrder latest = baseMapper.selectOne(
    new LambdaQueryWrapper<RepairOrder>()
        .eq(RepairOrder::getReporterId, userId)
        .orderByDesc(RepairOrder::getCreateTime)
        .last("LIMIT 1") // 确保最多返回 1 条（注意 last 严禁拼接用户输入，防 SQL 注入！）
);

// 场景 4：精准更新字段（含把某个字段显式更新为 NULL！）
// ⚠️ 经典坑 1：baseMapper.updateById(entity) 默认会忽略 null 字段，想把某列清空成 NULL 用它改不掉！
// ⚠️ 经典坑 2：update(null, wrapper) 第一参数传 null 时，不会触发 MetaObjectHandler 自动更新 updateTime，
//              需要手动 .set(updateTime, now) 或传 new RepairOrder()，或依赖建表时的 ON UPDATE CURRENT_TIMESTAMP！
// ✅ 正确解法：使用 LambdaUpdateWrapper.set(...)
baseMapper.update(null,
    new LambdaUpdateWrapper<RepairOrder>()
        .eq(RepairOrder::getId, orderId)
        .eq(RepairOrder::getStatus, 0)          // 附带状态条件防并发误改
        .set(RepairOrder::getStatus, 1)
        .set(RepairOrder::getCancelReason, null) // 显式清空字段为 NULL
        .set(RepairOrder::getUpdateTime, LocalDateTime.now())
);
```

### 2.4 分页查询（MyBatis-Plus 分页 vs 老项目 `PageHelper`）

#### 方式 A：MyBatis-Plus 内置分页（主流）
前提：项目里必须配置了分页插件（如果发现查分页 `total` 永远为 `0` 且查出了全表数据，99% 是忘配或少配了 `PaginationInnerInterceptor`！）：

```java
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}
```

业务代码里查分页并把 `Entity` 分页转成 `VO` 分页：
```java
Page<RepairOrder> pageParam = new Page<>(query.getCurrent(), query.getSize());
IPage<RepairOrder> entityPage = baseMapper.selectPage(pageParam, wrapper);

// ⭐ 超优雅：IPage.convert() 直接把内部 records 逐条转成 VO，保留 total/current/size/pages！
IPage<RepairOrderVO> voPage = entityPage.convert(entity -> {
    RepairOrderVO vo = new RepairOrderVO();
    BeanUtils.copyProperties(entity, vo);
    return vo;
});
```

#### 方式 B：老项目常见 `PageHelper`（如若依 RuoYi-Vue）
如果你在老代码里看到下面这三行，别发懵，这是另一款分页插件 **PageHelper**：
```java
PageHelper.startPage(pageNum, pageSize);   // 通过 ThreadLocal 拦截【紧跟在后面的第一条】SQL 加上 LIMIT！
List<RepairOrder> list = mapper.selectList(query);
PageInfo<RepairOrder> pageInfo = new PageInfo<>(list);
```
> **⚠️ `PageHelper` 经典暗坑**：`startPage()` 只对**紧接着的第一条查询 SQL**生效；如果中间插了一句查字典表 SQL，分页就错加到字典表上去了！

### 2.5 公共字段自动填充（`MetaObjectHandler`）

看到实体类字段上贴着 `@TableField(fill = FieldFill.INSERT)` 却没人手动 `setCreateTime()`，去全局搜 `implements MetaObjectHandler` 就能找到幕后功臣：

```java
@Component
public class AuditMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void insertFill(MetaObject metaObject) {
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}
```

---

## 三、原生 MyBatis XML 实战（读懂、写懂公司老项目必过关）

只要涉及多表 `LEFT JOIN`、复杂统计、或者接手传统企业项目，**XML 就是每天打交道的主战场**。其实结构非常简单！

### 3.1 Mapper 接口与 XML 是怎么绑定上的？

三要素一一对应，缺一不可：
1. **XML 的 `namespace`** = Mapper 接口的**完整包名 + 类名**；
2. **XML 里 `<select>`/`<update>` 标签的 `id`** = Mapper 接口里的**方法名**；
3. **`application.yml` 里的路径扫描配置**覆盖到这个 XML 文件所在位置：
   ```yaml
   mybatis-plus:
     mapper-locations: classpath*:/mapper/**/*.xml   # 注意 classpath* 能扫描多模块 jar 里的 XML！
   ```

> **30 秒排错：`Invalid bound statement (not found): com.xxx.RepairOrderMapper.selectPageVO`**
> 遇到这个 MyBatis 第一高频报错，按顺序查这 5 处，百发百中：
> 1. `namespace` 有没有拼错包名或类名？
> 2. `<select id="...">` 和接口方法名是不是差了一个字母？
> 3. `mapper-locations` 路径配对了没？（多模块项目必须用 `classpath*:` 带星号！）
> 4. 检查 `target/classes/` 里有没有把 `.xml` 文件拷贝进去？（如果 XML 放在 `src/main/java` 下而非 `src/main/resources` 下，必须在 `pom.xml` 的 `<build><resources>` 里放行 `**/*.xml` 否则 Maven 编译会直接丢弃 XML！）
> 5. 启动类加了 `@MapperScan("com.xxx.**.mapper")` 或接口加了 `@Mapper` 吗？

### 3.2 Mapper 接口传参与 `@Param` 规则

```java
@Mapper
public interface RepairOrderMapper extends BaseMapper<RepairOrder> {

    // ✅ 规则 1：多表自定义分页，只要把 IPage<?> 放在【第一个参数】，MP 分页插件就会自动给你的 XML SQL 拼 COUNT 和 LIMIT！
    // ✅ 规则 2：多个参数时，必须用 @Param("别名")，XML 里用 #{q.status}、#{tenantId} 取值！
    IPage<RepairOrderVO> selectOrderPage(
        IPage<RepairOrderVO> page,
        @Param("q") RepairPageQuery query,
        @Param("tenantId") Long tenantId
    );

    // 批量更新状态
    int batchUpdateStatus(@Param("ids") List<Long> ids, @Param("status") Integer status);
}
```

### 3.3 XML 动态 SQL 6 大核心标签实战（看懂这一段，95% XML 全通）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.community.mapper.RepairOrderMapper">

    <!-- 1. <sql> 抽离可复用字段片段，避免多处复制粘贴 -->
    <sql id="Base_Columns">
        o.id, o.order_no, o.title, o.status, o.reporter_id, o.create_time,
        u.real_name AS reporter_name,
        u.phone     AS reporter_phone
    </sql>

    <!-- 2. 自定义多表联查分页 SQL -->
    <select id="selectOrderPage" resultType="com.company.community.vo.RepairOrderVO">
        SELECT
            <include refid="Base_Columns"/>
        FROM biz_repair_order o
        LEFT JOIN sys_user u ON o.reporter_id = u.id AND u.is_deleted = 0
        <!-- 3. <where> 自动加 WHERE，并自动去掉开头多余的 AND / OR！ -->
        <where>
            <!-- ⚠️ 手写 XML 不会自动拼逻辑删除条件，务必手动写！ -->
            o.is_deleted = 0
            AND o.tenant_id = #{tenantId}

            <!-- 4. <if> 动态判空：字符串判断 != null and != '' -->
            <if test="q.keyword != null and q.keyword != ''">
                AND (
                    o.title LIKE CONCAT('%', #{q.keyword}, '%')
                    OR o.order_no LIKE CONCAT('%', #{q.keyword}, '%')
                )
            </if>

            <!-- ⚠️ 超级经典坑！Integer/Long 数字类型绝不能写 q.status != ''！
                 因为 MyBatis 解析 test 表达式的 OGNL 引擎会把数字 0 当成空串 '' 处理，导致 status=0（待受理）时条件直接失效！ -->
            <if test="q.status != null">
                AND o.status = #{q.status}
            </if>

            <!-- 5. XML 里不能直接写 < 或 >（会被当成标签语法报错），用 <![CDATA[ ... ]]> 包起来！ -->
            <if test="q.startTime != null">
                <![CDATA[ AND o.create_time >= #{q.startTime} ]]>
            </if>
            <if test="q.endTime != null">
                <![CDATA[ AND o.create_time <= #{q.endTime} ]]>
            </if>

            <!-- 6. <foreach> 拼接 IN (1, 2, 3) -->
            <if test="q.statusList != null and q.statusList.size() > 0">
                AND o.status IN
                <foreach collection="q.statusList" item="st" open="(" separator="," close=")">
                    #{st}
                </foreach>
            </if>
        </where>
        ORDER BY o.create_time DESC
    </select>

    <!-- <set> 自动去掉最后一个字段后面多余的逗号 -->
    <!-- ⚠️ 安全提醒：Java 层调用 batchUpdateStatus 前必须先判断 CollectionUtils.isEmpty(ids) 直接 return，
         绝不能传空集合进来，否则会拼出 "AND id IN" 直接报 SQL 语法错误！ -->
    <update id="batchUpdateStatus">
        UPDATE biz_repair_order
        <set>
            status = #{status},
            update_time = NOW(),
        </set>
        WHERE is_deleted = 0
        AND id IN
        <foreach collection="ids" item="id" open="(" separator="," close=")">
            #{id}
        </foreach>
    </update>

</mapper>
```

### 3.4 `resultType` vs `resultMap`

- **`resultType`（90% 情况用它）**：只要 SQL 查出来的列名（或 `AS` 别名）和 Java VO 的属性名符合下划线转驼峰（如 `reporter_name` → `reporterName`），直接用 `resultType="...RepairOrderVO"` 即可自动映射！
- **`resultMap`（复杂嵌套才用）**：当一条主记录要同时带出一个嵌套对象（`<association>`）或嵌套子列表（`<collection>`，如「一个工单带多张现场照片列表」），才需要写 `<resultMap>`：
  ```xml
  <resultMap id="OrderDetailMap" type="com.company.community.vo.RepairDetailVO">
      <id     column="id"       property="id"/>
      <result column="title"    property="title"/>
      <!-- 一对多：子表图片列表 -->
      <collection property="images" ofType="com.company.community.vo.OrderImageVO">
          <id     column="img_id"  property="id"/>
          <result column="img_url" property="url"/>
      </collection>
  </resultMap>
  ```
  > **工程经验**：如果遇到一对多 + 分页，**不要在 SQL 里 `LEFT JOIN` 子表做 `<collection>` 分页**（会导致总条数和每页条数错乱！），正确做法是**先分页查主表，再收集主表 ID 用 `IN` 批量查子表，在 Java 内存里 `groupingBy` 组装**。

### 3.5 `#{}` vs `${}` 铁律（安全红线！）

| 写法 | 底层行为 | 安全性 | 使用场景 |
| :--- | :--- | :--- | :--- |
| **`#{param}`** | 编译成预编译占位符 `?`，再安全传值（自动加引号防注入） | **安全（防 SQL 注入）** | **99.9% 的参数传值全用 `#{}`** |
| **`${param}`** | 纯字符串直接拼进 SQL | **高危！直接导致 SQL 注入！** | 仅允许动态表名、动态 `ORDER BY` 排序列，且**必须在 Java 层用白名单 Map 映射校验后才能传入**！ |

### 3.6 联调必备：怎么在控制台打印真实执行的 SQL？

开发时想确认 MP 或 XML 到底拼出了什么 SQL、传了什么参数，在 `application-dev.yml` 里打开 SQL 日志即可（注意不要开到 `prod` 生产环境）：

```yaml
# 方式 1（最直观，直接输出带参数替换的 SQL 到控制台）
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

# 方式 2（更规范，只针对 mapper 包开 DEBUG 日志，走 SLF4J 日志框架）
logging:
  level:
    com.company.community.mapper: debug
```

---

## 四、数据库事务入门（日常写业务不翻车的底线）

只要一个接口里包含**两次以上的数据库写操作**（例如：新增报修单 + 写入处理流水记录；或者先删旧关联关系 + 再插新关联关系），必须保证“**要么全成功，要么全回滚**”。

### 4.1 标准写法

```java
@Service
@RequiredArgsConstructor
public class RepairOrderServiceImpl extends ServiceImpl<RepairOrderMapper, RepairOrder>
        implements IRepairOrderService {

    private final RepairLogMapper repairLogMapper;

    // ⭐ 黄金写法：显式指定 rollbackFor = Exception.class！
    @Override
    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(RepairCreateReq req) {
        // 1. 插入主表
        RepairOrder order = new RepairOrder();
        BeanUtils.copyProperties(req, order);
        order.setStatus(0);
        baseMapper.insert(order);

        // 2. 插入操作流水表（如果这步报错，上面插入的主表会自动回滚！）
        RepairLog logRecord = new RepairLog();
        logRecord.setOrderId(order.getId());
        logRecord.setAction("SUBMIT");
        repairLogMapper.insert(logRecord);

        return order.getId();
    }
}
```

### 4.2 新手最常踩的 4 个事务失效坑（先记直觉）

1. **忘写 `rollbackFor = Exception.class`**：Spring 默认只对 `RuntimeException` 回滚，遇到 `IOException` 等受检异常不回滚！养成条件反射每次都写全。
2. **把异常 `catch` 住了没重新抛出去**：切面看不到异常，会以为方法执行成功直接 `COMMIT`！
3. **同类内部自调用（`this.methodB()`）**：绕过了 Spring AOP 代理，`@Transactional` 形同虚设（上一篇第三章已讲）。
4. **把调外部慢 HTTP 接口（微信/短信/第三方设备）塞在事务里**：接口卡 10 秒就白白占着数据库连接池 10 秒，高并发直接把全站拖死！外部调用尽量放事务外。

> 想系统掌握事务 6 大失效现场、索引 `EXPLAIN` 分析、N+1 消除、深分页和防超卖原子更新，可直接进阶阅读 [Java 后端 AI 指挥官讲义 · 第 2 篇](../Java后端AI指挥官讲义/02_数据层SQL性能与事务防雷指南.md)。

---

> **下一篇**：数据库已经玩转了，接下来把公司项目里每天都要碰的“业务积木”一次性打通：统一响应与全局异常、参数校验、Jackson/FastJSON、拿当前登录用户、Redis、文件与 EasyExcel、多模块 OpenFeign/Gateway 微服务调用！→ [第五篇：日常开发高频能力与企业工程生态](./05_日常开发高频能力与企业工程生态.md)
