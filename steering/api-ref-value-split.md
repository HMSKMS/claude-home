---
inclusion: manual
---

# value-split 对外 HTTP 接口参考

> 本文档仅收录 `controllers/` 目录下带有 `@RequestMapping` 的 Controller 类，不含内部 Feign ApiImpl 实现类。
>
> 扫描路径：`D:\GEEKprojects\value-split\service-value-split\src`
>
> 共发现 4 个 Controller 类：`ValueSigningController`、`ConfigController`、`TestController`、`TestFuncController`。
> 其中 `TestController` 和 `TestFuncController` 无类级 `@RequestMapping`，为内部测试接口，单独列出。

---

## ValueSigningController

> 类路径：`signing/controllers/ValueSigningController.java`
> 类级路径：`@RequestMapping("/valueSigning")`
> Swagger Tag：`价值链`

---

### GET /valueSigning/compensateSigns

**说明：** 班课签单补偿（手动触发，对指定订单 ID 列表重新执行签单处理逻辑）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| orderIds | List\<Long\> | 是 | 订单 ID 列表 |

**响应体：**

```json
{ "code": 0, "data": null, "msg": "success" }
```

> `data` 为 `Void`，成功时为 null。

---

### GET /valueSigning/dealSigns

**说明：** 签单提成数据处理（补偿历史低价班课签单的 `newSignFlag` 字段，判断是否为新签单）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| orderIds | List\<Long\> | 否 | 订单 ID 列表；不传则处理全量历史低价班课签单（createTime ≤ 2023-11-01） |

**响应体：**

```json
{ "code": 0, "data": null, "msg": "success" }
```

> `data` 为 `Void`，成功时为 null。

---

## ConfigController

> 类路径：`cfginfo/controller/ConfigController.java`
> 类级路径：`@RequestMapping("/configlesson")`
> Swagger Tag：`班课课时费配置`
>
> ⚠️ 注意：该类**未标注 `@RestController`**，仅有 `@RequestMapping`，实际是否对外暴露取决于是否被其他配置扫描到。代码中方法返回值也未加 `public`，属于包级访问。如需对外使用，需确认 Spring 扫描配置。

---

### POST /configlesson/updateLessonFeeBasic

**说明：** 更新基础课时费（`modifiedBy` 字段由服务端从请求上下文自动填充，无需客户端传入）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 记录 ID（更新时需传） |
| name | String | 是 | 教师姓名 |
| jobNumber | String | 是 | 教师工号 |
| basicFee | BigDecimal | 是 | 基础课时费 |
| highSchoolBasicFee | BigDecimal | 是 | 高中班基础课时费 |
| protectValue | BigDecimal | 是 | 保护阈值 |
| protectValuePercent | String | 否 | 保护阈值百分比 |
| batchNum | Long | 否 | 批次号 |
| status | Short | 否 | 状态：1=生效，0=失效 |

**响应体：**

```json
{ "code": 0, "data": true, "msg": "success" }
```

> `data` 为 `Boolean`，更新成功返回 `true`。

---

### GET /configlesson/queryLessonFeeBasic

**说明：** 查看基础课时费详情

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| feeId | Long | 是 | 课时费记录 ID |

**响应体：**

```json
{
  "code": 0,
  "data": {
    "id": 1,
    "name": "张三",
    "jobNumber": "T001",
    "basicFee": 100.00,
    "highSchoolBasicFee": 120.00,
    "protectValue": 80.00,
    "protectValuePercent": "80%",
    "batchNum": 202401,
    "status": 1,
    "createdBy": 1001,
    "createdTime": "2024-01-01T00:00:00.000+00:00",
    "modifiedBy": 1002,
    "modifiedTime": "2024-06-01T00:00:00.000+00:00"
  },
  "msg": "success"
}
```

---

### POST /configlesson/addLessonFeeBasic

**说明：** 新增基础课时费（带 `@Validated` 校验，必填字段不能为空）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 教师姓名（`@NotEmpty`） |
| jobNumber | String | 是 | 教师工号（`@NotEmpty`） |
| basicFee | BigDecimal | 是 | 基础课时费（`@NotNull`） |
| highSchoolBasicFee | BigDecimal | 是 | 高中班基础课时费（`@NotNull`） |
| protectValue | BigDecimal | 是 | 保护阈值（`@NotNull`） |
| protectValuePercent | String | 否 | 保护阈值百分比 |
| batchNum | Long | 否 | 批次号 |
| status | Short | 否 | 状态：1=生效，0=失效 |

**响应体：**

```json
{ "code": 0, "data": true, "msg": "success" }
```

> `data` 为 `Boolean`，新增成功返回 `true`。

---

## TestController

> 类路径：`common/controller/TestController.java`
> 类级路径：无（无 `@RequestMapping`）
> Swagger Tag：`测试`
>
> ⚠️ 内部测试接口，无类级路径前缀，仅供开发调试使用，不应在生产环境调用。

---

### GET /test

**说明：** 触发 `SchoolAreaPrincipalMonthLowRewardJobHandler`，硬编码参数 `{"date":1802224422000}`，用于手动测试校区负责人低价班月度奖励计算。

**入参：** 无

**响应体：** `void`（无返回值，HTTP 200 表示执行完成）

---

## TestFuncController

> 类路径：`common/controller/TestFuncController.java`
> 类级路径：无（无 `@RequestMapping`）
> Swagger Tag：`测试`
>
> ⚠️ 内部测试接口，无类级路径前缀，仅供开发调试使用，不应在生产环境调用。

---

### GET /test-func

**说明：** 触发 `OperationPrincipalMonthRewardJobHandler`（运营负责人月度奖励计算），参数为 null，用于手动测试。

**入参：** 无

**响应体：** `void`（无返回值，HTTP 200 表示执行完成）

---

## 附：通用响应结构

所有接口均使用 `com.jiuaoedu.common.Result<T>` 包装响应：

```json
{
  "code": 0,
  "data": "<业务数据>",
  "msg": "success"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| code | int | 0 = 成功，非 0 = 业务错误码 |
| data | T | 业务数据，类型随接口不同 |
| msg | String | 提示信息 |
