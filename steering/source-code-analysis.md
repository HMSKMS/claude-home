---
inclusion: manual
---

# 后端源码分析指南

> 手动引用：在 chat 中输入 `#source-code-analysis` 获取此指南。
> 帮我分析后端代码时，优先参考此文件的约定，减少摸索时间。

---

## 源码位置

所有后端源码在 `D:\GEEKprojects\` 下，每个子目录是一个独立 git 仓库。
（已从工作区迁出，避免 Kiro 对大量 Java 文件做索引）

---

## 模块结构约定

每个后端模块通常分为两层：

| 子目录 | 作用 |
|--------|------|
| `contract-{模块名}/` | 跨服务共享的 DTO、接口定义、枚举、常量。其他模块通过 Feign 调用时，入参/出参类型来自这里 |
| `service-{模块名}/` | 实际业务实现：Controller、Service、Mapper、JobHandler |

**查接口实现**：去 `service-*/src/main/java/` 下找  
**查跨模块调用的数据结构**：去 `contract-*/src/main/java/` 下找

---

## 数据库表名前缀与模块对应

| 表名前缀 | 所属模块 | 说明 |
|---------|---------|------|
| `service_crm.` | `crm` | 线索、商圈、周边信息、情报 |
| `service_profile.` | `profile` | 学员、班级、课程、报名、转班 |
| `service_finance.` | `finance` | 退款、支付、财务 |
| `service_intelligence.` | `intelligence-center` | 选址、宏观数据、地区排名 |
| `service_report.` | `report-form` | 报表统计 |
| `service_user.` | `user` | 员工、校区、权限 |
| `service_value.` | `value-split` | 业绩拆分 |

---

## 快速定位接口的方法

### 1. 已知接口路径（如 `/service-crm/clue/manualInputAdd`）

1. 路径前缀 `service-crm` → 去 `crm` 模块
2. 搜 `@RequestMapping` + `@PostMapping`/`@GetMapping`：
   ```
   搜索关键词：manualInputAdd
   文件范围：source/GEEKprojects/crm/**/*.java
   ```

### 2. 已知字段名（如 `peopleCount`）

1. 先搜 Java 文件找 `setPeopleCount`（写入）和 `getPeopleCount`（读取）
2. 再搜 XML 文件找 `people_count`（SQL 层面的写入）
3. 重点关注 `updateByPrimaryKey`、`insert`、`batchUpdate` 等写操作

### 3. 已知表名（如 `external_information_business_district`）

1. 搜 Mapper XML 文件中的 `UPDATE`、`INSERT` 语句
2. 搜对应的 `*Mapper.java` 接口方法
3. 搜调用这些 Mapper 方法的 Service 和 JobHandler

---

## 定时任务（JobHandler）约定

- 注解：`@JobHandler(value = "beanName")` + `@Component`
- 继承：`extends AbstractXxlJob`
- 入口方法：`doExecute(String param)`
- 位置：各模块的 `jobhandler/` 包下

**快速找所有定时任务**：
```
搜索关键词：@JobHandler
文件范围：source/GEEKprojects/**/*.java
```

---

## 前端代码约定（jky-admin，Vue2）

| 目录 | 作用 |
|------|------|
| `src/service/` | API 调用层，找前端调了哪个后端接口从这里入手 |
| `src/views/` | 页面组件，找某个页面的交互逻辑 |
| `src/store/` | Vuex 状态管理 |
| `src/router/` | 路由配置，找页面路径对应的组件 |

---

## 跨模块调用链路

各模块通过 Feign 客户端互相调用，调用方在 `client/` 包下定义接口：

```
调用方模块/client/I{被调用模块}Client.java
  → 对应 contract-{被调用模块} 里的接口定义
    → 被调用模块的 Controller 实现
```

例如：`crm` 调用 `user` 模块的员工信息：
```
crm/client/IUserClient.java → contract-user → service-user/controller
```

---

## 常见分析场景速查

| 场景 | 搜索关键词 | 搜索范围 |
|------|-----------|---------|
| 找接口实现 | `@PostMapping("/xxx")` 或方法名 | `**/*.java` |
| 找字段写入 | `set字段名` 或 `字段名 =` | `**/*.java` + `**/*.xml` |
| 找定时任务 | `@JobHandler` | `**/*.java` |
| 找数据库写操作 | `UPDATE 表名` 或 `INSERT INTO 表名` | `**/*.xml` |
| 找 Feign 调用 | `@FeignClient` 或 `Client.java` | `**/*.java` |
| 找事务边界 | `@Transactional` 或 `transactionTemplate` | `**/*.java` |
