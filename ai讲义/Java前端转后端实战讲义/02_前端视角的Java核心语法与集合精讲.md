# 第二篇：前端视角的 Java 核心语法与集合精讲

> **本篇目标**：用你熟悉的 **JavaScript / TypeScript** 心智模型做锚点，跳过教科书式的死记硬背，直击**看懂公司真实 Java 项目代码、自己动手写业务不踩坑**必须吃透的语法核心：类型与装箱坑、面向对象、`Lombok`、泛型、集合三件套、Stream API、Optional、异常与注解直觉。
>
> **版本约定**：本篇所有主线示例默认基于企业最常见的 **JDK 8（1.8）**，保证贴进公司老项目就能直接编译运行；涉及 **JDK 17 / 21** 的现代写法统一在文末第八章做差异对照。
>
> **系列导航**：[← 上一篇：本地环境配置与项目启动实战](./01_本地环境配置与项目启动实战.md) ｜ [返回总目录](./README.md) ｜ [下一篇：Spring 与 Spring Boot 核心机制与注解图鉴 →](./03_Spring与SpringBoot核心机制与注解图鉴.md)

---

## 一、思维切换：从 JS/TS 到 Java 最关键的 6 个差异

别把 Java 当成“带类型的 JS”，底层运行方式有 6 个根本区别，先立好直觉后面一路畅通：

| 维度 | JS / TS（前端直觉） | Java（后端现实） | 你看代码时的直接体感 |
| :--- | :--- | :--- | :--- |
| **代码容器** | 函数是一等公民，文件里可以随便 `export const fn = ...` | **一切代码必须写在 `class` 里**，不存在独立函数 | 工具函数全塞在 `XxxUtils` 类里写成 `public static` 方法 |
| **文件与模块** | 文件名随意，用相对路径 `./user` 导入 | **一个文件通常一个 `public class`，类名 = 文件名**；按 `package` 路径导入 | 文件顶部的 `package com.xxx.biz;` 必须和文件夹目录层级严格一致 |
| **类型检查** | TS 只在编译期检查，运行还是 JS（而且有 `any` 逃生舱） | **强静态类型**，编译期 + 运行期都强校验，没有 `any`（顶多 `Object`） | 拿到 `Object` 必须强转或用泛型声明，否则连字段都点不出来 |
| **空值体系** | 有 `null` 和 `undefined`，还有假值判断 `if (str)` | **只有 `null`**，且 `if (...)` 里**只能放 `boolean`** | 不能写 `if (user)` 或 `if (name)`，必须写 `if (user != null)`、`if (StringUtils.isNotBlank(name))` |
| **并发模型** | 单线程 + 事件循环（遇到 IO 必须 `async/await`） | **多线程 + 同步阻塞**（Tomcat 为每个请求分配一个线程） | 业务代码像写同步脚本一样从上往下写，不用满屏 `await`；但要注意**类成员变量在多线程下是共享的**！ |
| **对象比较** | `===` 比值或引用 | `==` 对对象只比**内存地址**，比内容必须用 `.equals()` | **铁律：字符串、包装类（`Integer`/`Long`）比较永远用 `Objects.equals(a, b)`！** |

> **给前端人的第一个安全警告（多线程共享坑）**：
> Spring 里的 Controller 和 Service **默认都是全局单例**（像 Vue 里的 Pinia Store，所有用户的 HTTP 请求共用同一个实例）。
> **绝对不要把当前请求的用户数据（如 `private Long currentUserId;`）定义成 Controller 或 Service 的成员变量**，否则 A 请求和 B 请求同时进来会互相串号！局部变量（写在方法体里的变量）每个线程独立一份，完全安全。

---

## 二、变量、类型与公司项目必踩的 4 个大坑

### 2.1 八大基本类型 vs 包装类型（拆箱 NPE 与缓存大坑）

Java 有两套类型系统：

| 类别 | 基本类型（小写，存值本身） | 包装类型（大写，是对象，可为 `null`） | 常见用途 |
| :--- | :--- | :--- | :--- |
| 整数 | `int` / `long` / `short` / `byte` | **`Integer`** / **`Long`** / `Short` / `Byte` | 数量用 `Integer`，数据库主键 ID 几乎全用 **`Long`** |
| 浮点 | `double` / `float` | `Double` / `Float` | 经纬度、科学计算（**严禁算钱！**） |
| 布尔 | `boolean` | **`Boolean`** | 开关标识 |
| 字符 | `char`（单引号 `'A'`） | `Character` | 很少直接用，日常全用 `String`（双引号 `"A"`） |

**黄金使用规范**：
- **数据库实体类（Entity）、请求入参（DTO）、响应对象（VO）的字段，一律用包装类型**（`Long`、`Integer`、`Boolean`），因为数据库字段和前端传参都可能为 `null`；基本类型有默认值 `0` / `false`，会导致分不清“前端没传”还是“前端传了 0”。
- **方法内部的临时计数器、循环下标**用基本类型（`int i = 0;`）。

#### 必踩大坑 1：包装类用 `==` 比较（`-128 ~ 127` 缓存陷阱）
```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b); // true！（JDK 缓存了 -128~127，让你误以为 == 能用）

Integer c = 200;
Integer d = 200;
System.out.println(c == d); // false！！超过 127 是两个新对象，比的是内存地址！

// ✅ 正确写法：永远用 Objects.equals（自带防空指针，a 或 b 为 null 也不会报 NPE）
System.out.println(Objects.equals(c, d)); // true
```

#### 必踩大坑 2：自动拆箱引发空指针（NPE）
```java
Integer status = user.getStatus(); // 假设数据库里这个字段是 NULL
if (status == 1) {                 // ❌ 爆炸！Java 自动把 status 转成 int（status.intValue()），直接 NullPointerException！
    // ...
}

// ✅ 正确写法
if (Objects.equals(status, 1)) {   // 安全，status 为 null 时直接返回 false
    // ...
}
```

### 2.2 金额计算铁律：严禁 `double`，必须用 `BigDecimal`

和 JS 一样，Java 的 `0.1 + 0.2` 也是 `0.30000000000000004`。涉及金额、费用、账单、单价、汇率，一律使用 `BigDecimal`：

```java
// ❌ 错误：用 double 构造一样会带入浮点误差！
BigDecimal bad = new BigDecimal(0.1); // 实际值是 0.100000000000000005551115123...

// ✅ 正确：用字符串构造，或 BigDecimal.valueOf(...)
BigDecimal price = new BigDecimal("19.90");
BigDecimal count = BigDecimal.valueOf(3);

// 加减乘除（BigDecimal 是不可变对象，每次运算都会返回新对象！）
BigDecimal total = price.multiply(count);                             // 乘：59.70
BigDecimal discount = total.subtract(new BigDecimal("5.00"));         // 减：54.70
// 除法必须显式指定保留小数位和舍入模式，否则遇到除不尽（如 10/3）直接抛 ArithmeticException！
BigDecimal avg = discount.divide(BigDecimal.valueOf(3), 2, RoundingMode.HALF_UP);

// ✅ 比较大小：用 compareTo()，不要用 equals()！
BigDecimal x = new BigDecimal("1.0");
BigDecimal y = new BigDecimal("1.00");
x.equals(y);          // false！（equals 还会比较小数位精度）
x.compareTo(y) == 0;  // true！（返回 -1 小于，0 等于，1 大于）
```

### 2.3 字符串 `String` 与判空

Java 没有 JS 的反引号模板字符串（JDK 8 里用 `+`、`String.format` 或日志占位符 `{}`）：

```java
String a = "hello";
String b = new String("hello");

// 1. 比较内容永远用 equals / Objects.equals
"hello".equals(b);           // 常量放前面可防 b 为 null 报 NPE
Objects.equals(a, b);        // 最推荐

// 2. 判空（公司项目几乎都引入了 Apache Commons Lang3 或 Hutool）
// isEmpty("") -> true,  isEmpty("   ") -> false
// isBlank("") -> true,  isBlank("   ") -> true（日常校验用户输入优先用 isBlank！）
if (StringUtils.isNotBlank(keyword)) {
    // 既不是 null，也不是空串或纯空格
}

// 3. 循环里拼接大量字符串用 StringBuilder（避免循环中 + 产生大量临时对象）
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 100; i++) {
    sb.append(i).append(",");
}
String res = sb.toString();

// 4. 高频方法对照 JS
"abc".length();               // JS: .length
"a,b,c".split(",");           // JS: .split(',')（注意：参数是正则！按点切分要写 "\\."）
"hello".substring(1, 4);      // "ell"（左闭右开，同 JS .slice(1, 4)）
"hello".contains("ell");      // JS: .includes('ell')
"  hi  ".trim();              // JS: .trim()
String.join(",", list);       // JS: list.join(',')
```

### 2.4 日期时间：`Date`（老代码）vs `LocalDateTime`（现代标准）

打开公司 JDK 8 老项目，两套日期 API 你都会见到：

```java
// 1. 老 API（java.util.Date）——很多老表 Entity 还在用
Date now = new Date();
// 格式化常用 Hutool：DateUtil.format(now, "yyyy-MM-dd HH:mm:ss")
// 注意：老式的 SimpleDateFormat 是线程不安全的，严禁定义成 static 成员变量共享！

// 2. JDK 8 现代 API（推荐！线程安全、不可变、计算日期超爽）
LocalDate today = LocalDate.now();                         // 2026-12-28（纯日期）
LocalDateTime nowTime = LocalDateTime.now();               // 2026-12-28T11:30:00（日期+时间）
LocalDateTime nextWeek = nowTime.plusDays(7);              // 7 天后
LocalDateTime startOfDay = today.atStartOfDay();           // 今天 00:00:00

// 格式化与解析（DateTimeFormatter 线程安全，可定义成 static final 常量）
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String str = nowTime.format(fmt);                          // 转字符串
LocalDateTime parsed = LocalDateTime.parse("2026-12-28 12:00:00", fmt); // 字符串转时间

// Date 与 LocalDateTime 互转（改老项目经常用）
LocalDateTime fromDate = now.toInstant().atZone(ZoneId.systemDefault()).toLocalDateTime();
Date toDate = Date.from(nowTime.atZone(ZoneId.systemDefault()).toInstant());
```

---

## 三、面向对象（看懂公司项目代码的钥匙）

前端的 `class` 大多只是封装组件或 SDK，而在 Java 里，**整个项目的目录与分层就是用面向对象的类、接口、抽象类搭起来的**。

### 3.1 两个看代码必懂的关键字：`static` 和 `final`

- **`static`（属于类本身，不依赖实例）**：
  - 类似 JS 里的 `class MathUtil { static add() {} }`，直接 `类名.方法()` 调用，不需要 `new`。
  - 公司项目里的 `XxxUtils`、`Constants`（常量类）全靠 `public static final` 实现：
    ```java
    public static final String STATUS_ENABLED = "1";
    ```
- **`final`（不可变）**：
  - 修饰变量 = JS 的 `const`（引用不能重新指向别的对象，但对象内部字段仍可改）；
  - 在 Spring Service 里看到的 `private final UserMapper userMapper;`，表示这个依赖在构造时注入一次，之后绝不会被改掉。

### 3.2 访问修饰符一眼看清

| 修饰符 | 谁能访问 | 日常习惯 |
| :--- | :--- | :--- |
| `private` | 仅当前类内部 | **所有实体字段、内部私有辅助方法** |
| *(不写)* | 同一个 `package` 包内 | 较少刻意使用 |
| `protected` | 同包 + 子类 | 抽象基类里暴露给子类重写或调用的钩子方法 |
| `public` | 全局任意类 | Controller、Service 对外方法、工具类方法、Entity 类本身 |

### 3.3 为什么公司项目里到处都是 `UserService` + `UserServiceImpl`？

刚看 Java 项目的最大困惑：“明明只有一个实现类，为什么非要写个接口 `UserService`，再写个 `UserServiceImpl implements UserService`？”

背后有 3 个工程原因：
1. **面向契约编程（类比 TS 的 `interface`）**：Controller 只关心 `UserService` 暴露了哪些能力（方法签名），不关心底层实现细节，且随时可以切换另一套实现（比如 `AliyunOssServiceImpl` vs `MinioOssServiceImpl`）。
2. **配合 MyBatis-Plus 继承链**：国内框架（BladeX / RuoYi-Plus）的标准套路是：
   - 接口继承：`public interface IUserService extends IService<User>`
   - 实现类继承：`public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService`
   - 这样既拿到了框架送的几十个 CRUD 方法，又保持了清晰的接口边界。
3. **老版 Spring AOP / 动态代理的历史习惯**（JDK 动态代理基于接口，虽然 Spring Boot 2 默认改用 CGLIB 代理类了，但这套分层规范已经沉淀为团队约定）。

**顺带区分 `abstract class`（抽象类）和 `interface`（接口）**：
- **`interface`**：定义“能做什么”（能力契约），一个类可以 `implements` 多个接口（多实现）；JDK 8 起接口允许写 `default` 默认方法。
- **`abstract class`**：抽离多个子类的**公共代码骨架和公共字段**（如 `BaseEntity` 抽离 `id`/`createTime`/`updateTime`/`deleted`），一个类只能 `extends` 一个父类（单继承）。

### 3.4 枚举 `enum`（状态码与字典的终极利器）

Java 的 `enum` 比 TS 强很多——它本质是一个特殊的类，可以带属性和方法。公司项目写订单状态、工单状态、错误码几乎全用这种模板：

```java
@Getter
@AllArgsConstructor
public enum RepairStatusEnum {

    PENDING(0, "待受理"),
    PROCESSING(1, "处理中"),
    FINISHED(2, "已完成"),
    CANCELLED(3, "已取消");

    private final Integer code;
    private final String desc;

    /** 根据数据库存的 code 反查枚举（业务代码高频复用） */
    public static RepairStatusEnum of(Integer code) {
        if (code == null) {
            return null;
        }
        for (RepairStatusEnum item : values()) {
            if (Objects.equals(item.code, code)) {
                return item;
            }
        }
        return null;
    }
}

// 使用
RepairStatusEnum status = RepairStatusEnum.of(order.getStatus());
String label = status != null ? status.getDesc() : "未知状态";
```

### 3.5 Lombok（消灭 80% 样板代码）

如果没有 Lombok，一个 10 个字段的实体类光 `getXxx`/`setXxx`/`toString` 就要写 150 行。Lombok 在**编译期**自动帮你往 `.class` 字节码里塞这些方法。

| 注解 | 帮你在编译期生成什么 | 常见位置与注意事项 |
| :--- | :--- | :--- |
| **`@Data`** | `getter` + `setter` + `toString` + `equals` + `hashCode` | Entity / DTO / VO 标配。⚠️ 如果类继承了父类（如 `extends BaseEntity`），建议补上 `@EqualsAndHashCode(callSuper = true)`，否则比较对象时会忽略父类字段（如 `id`） |
| **`@Slf4j`** | 自动生成 `private static final Logger log = ...` | Service / Controller 打日志标配：`log.info("id={}", id);` |
| **`@RequiredArgsConstructor`** | 为所有 `final` 字段生成构造方法 | 配合 `private final XxxMapper` 实现 Spring 构造器注入 |
| **`@Builder`** | 链式构建对象 `User.builder().name("张三").build()` | 构造字段较多的对象时非常清爽（类比 JS 对象字面量） |
| **`@NoArgsConstructor` / `@AllArgsConstructor`** | 无参 / 全参构造方法 | ⚠️ **组合大坑**：用了 `@Builder` 后，Jackson 反序列化需要无参构造；但如果你只加 `@NoArgsConstructor` 不加 `@AllArgsConstructor`，`@Builder` 会直接编译报错！正确姿势是**三件套齐上：`@Builder` + `@NoArgsConstructor` + `@AllArgsConstructor`** |
| **`@Accessors(chain = true)`** | 让 setter 返回 `this`，支持 `user.setName("a").setAge(18)` 链式调用 | 注意：部分老工具（如 EasyExcel 旧版）和它有兼容性坑，实体类慎用 |

---

## 四、泛型精讲（看懂 `Result<T>`、`IPage<T>`、`BaseMapper<T>`）

打开任何公司项目，满屏都是尖括号：`R<IPage<UserVO>>`、`BaseMapper<Order>`、`ResponseEntity<?>`。其实你写过 TypeScript，泛型概念 **90% 都是相通的**！

### 4.1 泛型类、泛型接口、泛型方法（对照 TS 秒懂）

```java
// 1. 泛型类：统一接口响应（对比 TS: interface Result<T> { code: number; data: T }）
@Data
public class Result<T> {
    private Integer code;
    private String msg;
    private T data;

    // 2. 泛型方法：注意返回值前面必须先声明 <T>！
    public static <T> Result<T> ok(T data) {
        Result<T> r = new Result<>();
        r.setCode(200);
        r.setMsg("success");
        r.setData(data);
        return r;
    }
}

// 3. 泛型接口：MyBatis-Plus 的核心套路
// 传入具体实体类型 User，BaseMapper 里的 selectById 返回值就自动变成 User！
public interface UserMapper extends BaseMapper<User> {
}
```

### 4.2 读源码最容易发懵的通配符：`?`、`? extends T`、`? super T`

| 写法 | 白话翻译 | 真实常见场景 |
| :--- | :--- | :--- |
| **`Result<?>`** | “里面装的啥类型我都行”（未知类型） | 失败响应不返回具体数据时：`public Result<?> fail(String msg)` |
| **`List<? extends BaseEntity>`** | 上界通配符：“只要是 `BaseEntity` 或它的子类都行”（**只读安全**） | 写公共方法遍历任意实体列表读取 `getId()` |
| **`List<? super User>`** | 下界通配符：“只要是 `User` 或它的父类都行”（**写入安全**） | `Collections.copy`、`Comparator` 等框架源码常见 |

> **口诀（PECS）**：只往外读数据用 `extends`（Producer Extends），只往里写数据用 `super`（Consumer Super）。日常写业务 99% 只需要看懂它，自己写用 `<T>` 就够了。

### 4.3 必懂特性：类型擦除（为什么反序列化要传 `TypeReference`？）

Java 的泛型只在**编译期**做检查，编译成 `.class` 字节码之后，尖括号里的类型会被擦除（`List<User>` 在运行时只剩下原始 `List`）。

这就解释了你在公司项目里经常看到的一行神奇代码：
```java
// 如果想把 JSON 字符串还原成嵌套泛型 Result<List<UserVO>>
// ❌ 直接传 Result.class，Jackson 不知道 data 里装的是 UserVO，会默认转成 LinkedHashMap！
Result bad = objectMapper.readValue(json, Result.class);

// ✅ 用匿名内部类 TypeReference 保留泛型信息（Jackson / FastJSON / RestTemplate 都有这个套路）
Result<List<UserVO>> good = objectMapper.readValue(
    json,
    new TypeReference<Result<List<UserVO>>>() {}
);
```

---

## 五、集合三件套实战（对照 JS 数组与对象）

Java 的集合体系接口看着庞大，日常业务开发 **95% 就用这 3 个实现类**：

| 业务需求 | JS 写法 | Java 首选类 | 特点与补充变体 |
| :--- | :--- | :--- | :--- |
| **有序列表（可重复）** | `Array` `[]` | **`ArrayList<T>`** | 查询快、遍历快；日常 99% 列表就用它 |
| **键值对字典** | `Object` `{}` / `Map` | **`HashMap<K, V>`** | 查 key O(1)；需要**保持插入顺序**用 `LinkedHashMap`；**多线程共享**必须用 `ConcurrentHashMap` |
| **去重集合** | `Set` | **`HashSet<T>`** | 快速去重 + `contains()` O(1) 判断存在；保序用 `LinkedHashSet` |

### 5.1 增删改查速查（JDK 8 标准写法）

```java
// 1. List（声明变量习惯用接口 List，实例化用具体类 ArrayList）
List<String> list = new ArrayList<>();
list.add("张三");
list.add("李四");
String first = list.get(0);           // JS: list[0]
int len = list.size();                // JS: list.length
boolean has = list.contains("张三");   // JS: list.includes('张三')
list.remove("李四");

// 2. Map
Map<String, Integer> scoreMap = new HashMap<>();
scoreMap.put("张三", 95);
scoreMap.put("李四", 88);
Integer score = scoreMap.get("张三");               // 不存在返回 null
Integer safe = scoreMap.getOrDefault("王五", 0);    // 不存在返回默认值 0（超实用！）
boolean hasKey = scoreMap.containsKey("张三");

// 遍历 Map（最推荐的两种写法）
for (Map.Entry<String, Integer> entry : scoreMap.entrySet()) {
    System.out.println(entry.getKey() + "=" + entry.getValue());
}
scoreMap.forEach((k, v) -> System.out.println(k + "=" + v));

// 3. Set（快速对 List 去重）
Set<String> uniqueNames = new HashSet<>(list);
```

### 5.2 JDK 8 集合开发 3 大高频暗坑

#### 坑 1：`Arrays.asList(...)` 不能 `add` / `remove`！
JDK 8 没有 `List.of()`，老代码经常用 `Arrays.asList("a", "b")` 快捷建列表。注意它返回的是**定长视图**，往里增删元素会直接炸 `UnsupportedOperationException`！
```java
List<String> fixed = Arrays.asList("A", "B");
fixed.add("C"); // ❌ 运行时直接抛 UnsupportedOperationException！

// ✅ 需要可变列表时，包一层 new ArrayList<>(...) 或用工具库
List<String> mutable = new ArrayList<>(Arrays.asList("A", "B"));
mutable.add("C"); // ✅ 正常
// 或者 Guava: Lists.newArrayList("A", "B")
// 或者 Hutool: CollUtil.newArrayList("A", "B")
```

#### 坑 2：在 `for-each` 循环里边遍历边 `remove`
```java
// ❌ 直接抛 ConcurrentModificationException（并发修改异常）！
for (String s : list) {
    if ("A".equals(s)) {
        list.remove(s);
    }
}

// ✅ JDK 8 最优雅解法：removeIf
list.removeIf(s -> "A".equals(s));
```

#### 坑 3：永远用工具类判空，别手写 `list != null && list.size() > 0`
```java
// Spring 自带 CollectionUtils 或 Hutool CollUtil
if (CollectionUtils.isEmpty(userList)) {
    return Collections.emptyList(); // 返回空列表，不要返回 null 给调用方埋雷！
}
```

---

## 六、Lambda、Stream API 与 Optional（JS 数组链式操作完全映射）

JDK 8 引入的 Stream API，基本就是 **Java 版的 JS 数组 `.filter().map().reduce()` 链式操作**，写业务数据清洗、ID 批量组装几乎天天用！

### 6.1 方法引用（看到 `User::getName` 别慌）

`User::getName` 就是 `u -> u.getName()` 的语法糖缩写，读作「调用 User 的 getName 方法」。

### 6.2 Stream API 10 大企业高频场景（对照 JS 一次记牢）

假设你从数据库查出了一个列表 `List<User> users`：

```java
// 1. 过滤 + 提取某个字段列表（JS: users.filter(...).map(u => u.id)）
List<Long> activeIds = users.stream()
    .filter(u -> Objects.equals(u.getStatus(), 1))
    .map(User::getId)
    .distinct()                          // 去重
    .collect(Collectors.toList());

// 2. 排序（按年龄倒序，处理 age 可能为 null 的情况！）
List<User> sorted = users.stream()
    .sorted(Comparator.comparing(User::getAge, Comparator.nullsLast(Comparator.reverseOrder())))
    .collect(Collectors.toList());

// 3. 转 Map：ID → 对象（解决 N+1 关联查询的最强武器！）
// ⚠️ 必记：一定要加第 3 个合并参数 (oldVal, newVal) -> oldVal，防止出现重复 key 直接抛 IllegalStateException！
Map<Long, User> userMap = users.stream()
    .collect(Collectors.toMap(
        User::getId,
        Function.identity(),             // 等价于 u -> u
        (oldVal, newVal) -> oldVal       // key 冲突时保留旧值，不报错
    ));

// ⚠️ Collectors.toMap 的 2 号隐形坑：如果 value 为 null（如 User::getName 返回 null），toMap 会直接抛 NPE！
// 如果 value 可能为 null，改用普通 for 循环或先 filter(u -> u.getName() != null)

// 4. 分组（按部门 ID 分成 Map<Long, List<User>>）
// ⚠️ groupingBy 隐形坑：如果某条数据的 deptId 为 null，会直接抛 NPE！存在空值时需先 filter(u -> u.getDeptId() != null)
Map<Long, List<User>> deptGroup = users.stream()
    .filter(u -> u.getDeptId() != null)
    .collect(Collectors.groupingBy(User::getDeptId));

// 5. 扁平化（JS: flatMap，比如把每个用户的角色列表拍平成一个总列表）
List<String> allRoles = users.stream()
    .flatMap(u -> u.getRoles().stream())
    .distinct()
    .collect(Collectors.toList());

// 6. 拼接成逗号字符串（JS: users.map(u => u.name).join(',')）
String names = users.stream()
    .map(User::getName)
    .collect(Collectors.joining(","));

// 7. 找第一个（JS: users.find(...)）
User firstAdmin = users.stream()
    .filter(u -> "ADMIN".equals(u.getRole()))
    .findFirst()
    .orElse(null);

// 8. 匹配判断（JS: .some() / .every()）
boolean hasDisabled = users.stream().anyMatch(u -> Objects.equals(u.getStatus(), 0));
boolean allActive   = users.stream().allMatch(u -> Objects.equals(u.getStatus(), 1));

// 9. 求和（注意金额用 BigDecimal.reduce，不用 mapToDouble）
BigDecimal totalFee = orders.stream()
    .map(Order::getAmount)
    .filter(Objects::nonNull)
    .reduce(BigDecimal.ZERO, BigDecimal::add);

// 10. 计数
long activeCount = users.stream()
    .filter(u -> Objects.equals(u.getStatus(), 1))
    .count();
```

### 6.3 `Optional`：Java 版的 `?.` 和 `??`

```java
// JS: const city = user?.address?.city ?? '未知城市'
String city = Optional.ofNullable(user)
    .map(User::getAddress)
    .map(Address::getCity)
    .orElse("未知城市");

// 查不到直接抛业务异常（Service 层非常干净！）
User target = Optional.ofNullable(userMapper.selectById(id))
    .orElseThrow(() -> new BizException("用户不存在"));
```

> **提醒**：`Optional` 主要用作**链式判空或方法返回值**，**不要**把它用作实体类字段类型或方法参数类型（会导致 JSON 序列化和调用方都很别扭）。

---

## 七、异常体系与注解/反射直觉

### 7.1 异常分类：为什么有些方法不 `try-catch` 编译器就报错？

```text
Throwable
 ├── Error（JVM 挂了，如 OutOfMemoryError，代码管不了）
 └── Exception
      ├── 受检异常 Checked Exception（如 IOException、SQLException）
      │    └── 编译器强迫你必须 try-catch 或方法签名声明 throws，否则编不过！
      └── 非受检异常 RuntimeException（如 NullPointerException、IllegalArgumentException）
           └── 编译器不强迫捕获；自定义业务异常 BizException 必须继承 RuntimeException！
```

**日常写业务异常的 3 条铁律**：
1. **自定义业务异常一律继承 `RuntimeException`**（否则每个调用方都要被迫写 `throws`，而且 Spring 默认 `@Transactional` 只对 `RuntimeException` 回滚）。
2. **严禁空 `catch` 吞掉异常**：
   ```java
   // ❌ 绝对禁止！出了 Bug 控制台连个屁都不打，查到怀疑人生
   try {
       doSomething();
   } catch (Exception e) {
   }

   // ✅ 至少打完整堆栈日志 log.error("说明", e) 或包装成业务异常重新抛出
   ```
3. **日常接口别到处手写 `try-catch` 返回错误 JSON**：直接 `throw new BizException("余额不足")`，交给全局异常处理器 `@RestControllerAdvice` 统一兜底返回（第五篇详解）。

### 7.2 为什么 Java 满屏 `@注解` 就能干活？（1 分钟建立直觉）

刚转后端会觉得 Java 像魔法：类上贴个 `@RestController`、字段上贴个 `@NotBlank`、方法上贴个 `@Transactional`，功能就自动有了。

其实底层只有两步，一点都不神秘：
1. **注解本身啥也不干，它只是贴在类/方法/字段上的“便利贴标签”**（携带元数据，比如 `@GetMapping("/list")` 贴了个路径标签）。
2. **框架（Spring / MyBatis / Jackson）启动或运行时，通过「反射（Reflection）」读取这些便利贴，再用「动态代理」把增强逻辑包在你的方法外面**：
   - Spring 启动时扫描到 `@GetMapping("/list")` → 把路径和方法登记进路由表；
   - 扫描到 `@Transactional` → 生成一个代理对象，在你方法执行前自动 `BEGIN`、正常结束自动 `COMMIT`、抛异常自动 `ROLLBACK`。

理解了这个原理，下一篇看 Spring 源码和注解就会通透得多！

---

## 八、JDK 8 vs JDK 17 / 21 语法差异速查表

你在公司维护老项目大概率是 **JDK 8**，但自己开新项目或看 [Java 后端 AI 指挥官讲义](../Java后端AI指挥官讲义/README.md) 时会碰到 **JDK 17 / 21**。这张表帮你一眼识别「哪些新语法在 JDK 8 会编译报错」：

| 特性 | JDK 8（老项目主线） | JDK 17 / 21（新项目现代写法） | 踩坑提示 |
| :--- | :--- | :--- | :--- |
| **局部变量推断** | 必须写完整类型 `List<User> list = ...` | `var list = new ArrayList<User>();`（JDK 10+） | **AI 默认爱写 `var`，JDK 8 直接编译失败！** |
| **不可变集合创建** | `Arrays.asList(...)` / `Collections.singletonList(...)` | `List.of("a", "b")` / `Map.of("k", "v")`（JDK 9+） | **`List.of` 在 JDK 8 不存在** |
| **Stream 转列表** | `.collect(Collectors.toList())` | `.toList()`（JDK 16+，返回不可变列表） | **`.toList()` 在 JDK 8 不存在** |
| **多行字符串** | `"SELECT * \n" + "FROM user"` | 文本块 `""" SELECT * FROM user """`（JDK 15+） | 写长 SQL / JSON 模板很爽，JDK 8 不支持 |
| **简洁 Switch** | `case "A": ...; break;` | `case "A" -> ...;`（JDK 14+） | 箭头 switch 在 JDK 8 编译报错 |
| **纯数据载体类** | `@Data class Point { ... }`（靠 Lombok） | `public record Point(int x, int y) {}`（JDK 16+） | 不可变数据类，JDK 8 不支持 |
| **`instanceof` 强转** | `if (obj instanceof User) { User u = (User) obj; }` | `if (obj instanceof User u) { ... }`（JDK 16+） | 模式匹配强转，JDK 8 需手动强转 |
| **Spring 包名（Boot 2 vs 3）** | **`javax.servlet.*` / `javax.validation.*`** | **`jakarta.servlet.*` / `jakarta.validation.*`** | **切项目时最高频编译报错来源！** |

> **配合 AI 写公司老项目时的必加提示**：
> 只要你接手的是 JDK 8 项目，开工第一句告诉 AI：**「本项目为 JDK 8 + Spring Boot 2，严禁使用 `var`、`List.of`、`stream().toList()`、`record`、文本块和 `jakarta.*` 包！」**

---

> **下一篇**：语法看懂了，但 Spring Boot 项目里满屏的 `@Autowired`、`@Configuration`、`@Bean`、Filter、Interceptor 到底是怎么把一个 HTTP 请求串起来的？→ [第三篇：Spring 与 Spring Boot 核心机制与注解图鉴](./03_Spring与SpringBoot核心机制与注解图鉴.md)
