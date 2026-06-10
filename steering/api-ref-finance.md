---
inclusion: manual
---

# Finance 服务 API 参考文档

> 源码路径：`D:\GEEKprojects\finance\service-finance\src`
> 统一响应格式：`{ "code": 0, "data": ..., "msg": "success" }`

---

## AccountingRecordController

> 类路径：`/finance/accountingRecord`
> 标签：对账

### POST /finance/accountingRecord/lastTime

**说明：** 查询上一次对账日期

**入参（RequestBody）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| AccountingRecordIn 各字段 | Object | 对账查询条件（schoolArea 等） |

**响应体：**
```json
{ "code": 0, "data": "2024-01-01" }
```

---

### POST /finance/accountingRecord/system

**说明：** 查询对账信息

**入参（RequestBody）：** `AccountingRecordIn`（同上）

**响应体：**
```json
{ "code": 0, "data": { ...对账信息对象... } }
```

---

### POST /finance/accountingRecord/all

**说明：** 查询对账记录列表

**入参（RequestBody）：** `AccountingRecordIn`

**响应体：**
```json
{ "code": 0, "data": [ ...对账记录列表... ] }
```

---

### POST /finance/accountingRecord/add

**说明：** 新增对账记录

**入参（RequestBody）：** `AccountingRecordIn`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/accountingRecord/remark

**说明：** 编辑对账备注

**入参（RequestBody）：** `AccountingRecordIn`

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## AppletStudentFinancialController

> 类路径：`/applet/financial`
> 标签：小程序电子钱包

### GET /applet/financial/wallet/remain

**说明：** 查询电子钱包余额

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学员ID |

**响应体：**
```json
{ "code": 0, "data": 100.00 }
```

---

### POST /applet/financial/wallet/detail

**说明：** 查询电子钱包流水

**入参（RequestBody）：** `FinancialWalletDetailIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## AppStudentFinancialController

> 类路径：`/app/financial`
> 标签：App 电子钱包（家长APP）

### GET /app/financial/epayDeductionByStudentIdForApp

**说明：** 极客数学帮(家长APP) 电子钱包余额

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学员ID |

**响应体：**
```json
{ "code": 0, "data": 100.00 }
```

---

### POST /app/financial/wallet/detail

**说明：** 查询电子钱包流水

**入参（RequestBody）：** `FinancialWalletDetailIn`（同小程序端）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```


---

## FinanceAccountController

> 类路径：`/finance`
> 标签：账户管理

### POST /finance/accounts/query

**说明：** 账户查询（分页）

**入参（RequestBody + RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RequestBody（Map） | Map | 是 | 查询条件键值对 |
| pageNum | int | 否 | 页码（从1开始，内部转为0-based） |
| pageSize | int | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### GET /finance/accounts/queryById

**说明：** 通过主键查询账户

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| compAccountId | String | 是 | 账户主键ID |

**响应体：**
```json
{ "code": 0, "data": { ...账户信息... } }
```

---

### POST /finance/accounts/add

**说明：** 新增账户

**入参（RequestBody）：** Map（账户信息键值对）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/accounts/update

**说明：** 修改账户

**入参（RequestBody）：** Map（账户信息键值对，含 id）

**响应体：**
```json
{ "code": 0, "data": { ...更新后账户信息... } }
```


---

## FinancialContributionsController

> 类路径：`/finance`
> 标签：缴款管理

### POST /finance/payin/add

**说明：** 新增缴款

**入参（RequestBody）：** `FinancialContributionsVo`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolArea | Long | 校区ID |
| amount | BigDecimal | 缴款金额 |
| payType | String | 缴款方式 |
| remark | String | 备注 |
| operater | String | 操作人（后端自动填充） |
| operaterId | Long | 操作人ID（后端自动填充） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /finance/payin/query

**说明：** 缴款信息查询

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolArea | String | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": { ...缴款信息... } }
```

---

### GET /finance/queryCashStatistics

**说明：** 现金账户统计

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupType | int | 否 | 分组类型 |
| pageNum | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| beginDate | String | 是 | 开始日期 |
| endDate | String | 是 | 结束日期 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### GET /finance/payin/delete

**说明：** 撤销缴款

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 缴款记录ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/payin/confirm

**说明：** 缴款确认

**入参（RequestBody）：** `List<Map<String, Object>>`（缴款ID列表等）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/payin/record

**说明：** 查询缴款记录

**入参（RequestBody）：** `QueryFinancialContributionsVo`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolArea | Long | 校区ID |
| beginDate | String | 开始日期 |
| endDate | String | 结束日期 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/pay-in/record/export

**说明：** 导出缴款记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryFinancialContributionsVo`（同查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /finance/payin/modifyRemark

**说明：** 修改缴款备注

**入参（RequestBody）：** `FinancialContributionsModifyRemarkVo`
| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 缴款记录ID |
| remark | String | 备注内容 |

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## FinancialFlowController

> 类路径：`/finance`
> 标签：收支管理

### POST /finance/financialFlow/query

**说明：** 查询收支记录

**入参（RequestBody + RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RequestBody（QueryFinancialFlowVo） | Object | 是 | 查询条件 |
| ↳ schoolAreas | List\<Long\> | 是 | 校区ID列表 |
| ↳ payChannel | List\<String\> | 否 | 支付渠道（THIRD_PARTY/CUP等） |
| ↳ beginDate | String | 否 | 开始日期 |
| ↳ endDate | String | 否 | 结束日期 |
| pageNum | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/financialFlow/export

**说明：** 导出收支记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryFinancialFlowVo`（同查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /finance/area/accounts/count

**说明：** 区域账户统计

**入参（RequestBody）：** Map（查询条件键值对）

**响应体：**
```json
{ "code": 0, "data": { ...区域账户统计数据... } }
```

---

### POST /finance/area/accounts/count/export

**说明：** 区域账户统计导出（异步，返回任务ID）

**入参（RequestBody）：** Map（查询条件键值对）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /finance/school/accounts/count

**说明：** 校区账户统计

**入参（RequestBody）：** Map（查询条件键值对）

**响应体：**
```json
{ "code": 0, "data": { ...校区账户统计数据... } }
```

---

### POST /finance/school/accounts/count/export

**说明：** 校区账户统计导出（异步，返回任务ID）

**入参（RequestBody）：** Map（查询条件键值对）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /finance/groupFinancialFlowByType

**说明：** 根据类型统计流水信息

**入参（RequestBody）：** `Map<String, Object>`（查询条件）

**响应体：**
```json
{ "code": 0, "data": [ { "type": "...", "amount": 1000.00 } ] }
```


---

## GeekCompAccountController

> 类路径：`/finance/geekCompAccount`
> 标签：分账对账 / 公司设置

### POST /finance/geekCompAccount/queryAll

**说明：** 查询所有公司列表（分页）

**入参（RequestBody）：** `GeekCompAccountIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |
| companyName | String | 公司名称（可选） |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/geekCompAccount/updateGeekCompAccount

**说明：** 修改公司支付设置信息（极运营-公司设置-支付设置）

**入参（RequestBody）：** `GeekCompAccountDTO`
| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 公司ID（必填） |
| companyName | String | 公司名称 |
| bankCardNo | String | 银行卡号 |
| status | Integer | 状态（0=启用，非0=停用） |
| subjectType | String | 学科类型 |
| schoolAreaId | Long | 校区ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/geekCompAccount/saveGeekCompAccount

**说明：** 新增公司信息

**入参（RequestBody）：** `GeekCompAccountDTO`（同上，id 可为空）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /finance/geekCompAccount/queryGeekCompById/{id}

**说明：** 通过ID查询公司信息

**入参（PathVariable）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 公司ID |

**响应体：**
```json
{ "code": 0, "data": { ...公司信息... } }
```

---

### GET /finance/geekCompAccount/getGeekCompBySchoolAreaAndSubject

**说明：** 通过校区和学科类型查询公司

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreaId | Long | 是 | 校区ID |
| subjectType | String | 是 | 学科类型 |

**响应体：**
```json
{ "code": 0, "data": { ...公司信息... } }
```

---

### GET /finance/geekCompAccount/queryAllCompany

**说明：** 查询所有公司（不分页）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ ...公司列表... ] }
```

---

### GET /finance/geekCompAccount/getSchoolAreaByCompId/{compId}

**说明：** 根据公司ID查询校区列表

**入参（PathVariable）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| compId | Long | 是 | 公司ID |

**响应体：**
```json
{ "code": 0, "data": [ ...校区列表... ] }
```

---

### POST /finance/geekCompAccount/modifyGeekCompAccount

**说明：** 修改公司基础配置（极运营-公司设置-编辑）

**入参（RequestBody）：** `GeekCompAccountDTO`（同 updateGeekCompAccount）

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## HandCashController

> 类路径：`/handCash`
> 标签：库存现金管理

### POST /handCash/queryRecord

**说明：** 查询库存现金记录

**入参（RequestBody + RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RequestBody（QueryHandCashLogVo） | Object | 是 | 查询条件 |
| ↳ schoolAreaId | Long | 否 | 校区ID |
| ↳ beginDate | String | 否 | 开始日期 |
| ↳ endDate | String | 否 | 结束日期 |
| pageNum | int | 否 | 页码（默认1） |
| pageSize | int | 否 | 每页条数（默认10） |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /handCash/export-record

**说明：** 导出库存现金记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryHandCashLogVo`（同查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

## IntroducedRecordController

> 类路径：`/finance/introduce/record`
> 标签：转介绍记录

### POST /finance/introduce/record/deal/receive/list

**说明：** 学员领取明细（分页）

**入参（RequestBody）：** `IntroduceRecordDetailListIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolAreas | List\<Long\> | 校区ID列表（必填） |
| keyword | String | 关键词（手机号/学号/姓名） |
| startDay | Date | 开始日期（无关键词时必填，范围≤3个月） |
| endDay | Date | 结束日期 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/introduce/record/deal/receive/list-collection

**说明：** 学员领取汇总（分页）

**入参（RequestBody）：** `IntroduceRecordSummaryListIn`（同明细，时间范围≤4个月）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/introduce/record/deal/receive/deal-records

**说明：** 转介绍领取分摊补偿接口（幂等）

**入参（RequestBody）：** `IntroduceRecordIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| introduceRecordIds | List\<Long\> | 转介绍记录ID列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /finance/introduce/record/deal/history

**说明：** 处理转介绍历史数据（补偿接口）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学员ID |

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## IntroduceRuleController

> 类路径：`/finance/introduce`
> 标签：转介绍金额设置

### POST /finance/introduce/rule/list

**说明：** 获取转介绍金额设置分页列表

**入参（RequestBody）：** `IntroduceRuleIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| keyword | String | 关键词（纯数字时转为 keywordNum） |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /finance/introduce/rule/add

**说明：** 添加转介绍金额设置

**入参（RequestBody）：** `IntroduceRule`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolAreaId | Long | 校区ID |
| amount | BigDecimal | 转介绍金额 |
| subjectType | String | 学科类型 |
| status | Short | 状态 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### POST /finance/introduce/rule/update

**说明：** 更新转介绍金额设置

**入参（RequestBody）：** `IntroduceRule`（含 id）

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### GET /finance/introduce/rule/switch

**说明：** 更新规则启用/停用状态

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| introduceRuleId | long | 是 | 规则ID |
| status | short | 是 | 状态值 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

## KingdeeController

> 类路径：`/`（无类级前缀）
> 标签：金蝶推送（内部补偿接口）

### GET /pushClassChangeToKingdeeJobHandler

**说明：** 推送转班数据到金蝶

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| day | String | 是 | 日期（yyyy-MM-dd） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /pushConsumptionToKingdeeJobHandler

**说明：** 推送课消数据到金蝶

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| day | String | 是 | 日期（yyyy-MM-dd） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /pushFailConsumptionBillToKingdeeJobHandler

**说明：** 推送预收数据到金蝶

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| day | String | 是 | 日期（yyyy-MM-dd） |

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## ReturnController

> 类路径：`/finance`
> 标签：结转退费管理
> 注：使用 `@ResultWrapperRestController`，响应自动包装

### POST /finance/refund/queryRecord

**说明：** 查询退费记录（分页）

**入参（RequestBody）：** `QueryReturnVo`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolAreas | List\<Long\> | 校区ID列表（必填） |
| approveStatus | String | 审批状态（approving/pass/reject/paid 等） |
| queryType | String | 查询类型（finance=财务视角） |
| beginDate | String | 开始日期 |
| endDate | String | 结束日期 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "list": [...], "total": 100, "hasNextPage": false }
```

---

### POST /finance/refund/export-record

**说明：** 导出退费记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryReturnVo`（同查询）

**响应体：** `Long`（任务ID）

---

### POST /finance/refund/boutique/exportRecord

**说明：** 导出一对一退费记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryReturnVo`（queryType=finance 时导出财务视角）

**响应体：** `Long`（任务ID）

---

### POST /finance/refund/boutique/exportApprovingRecord

**说明：** 导出一对一退费审批记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryReturnVo`

**响应体：** `Long`（任务ID）

---

### POST /finance/refund/normal-class/exportRecord

**说明：** 导出班课退费记录（前台/财务/审批中，异步，返回任务ID）

**入参（RequestBody）：** `QueryReturnVo`（approveStatus=approving 时导出审批中）

**响应体：** `Long`（任务ID）

---

### POST /finance/carryover/queryRecord

**说明：** 查询结转记录（分页）

**入参（RequestBody）：** `QueryReturnVo`（schoolAreas 必填）

**响应体：**
```json
{ "list": [...], "total": 100, "hasNextPage": false }
```

---

### POST /finance/carryover/exportRecord

**说明：** 导出结转记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryReturnVo`（newBoutique=true 时导出一对一格式）

**响应体：** `Long`（任务ID）

---

### GET /finance/refundReasonLog

**说明：** 查询退费原因日志

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| returnId | Long | 是 | 退费记录ID |

**响应体：**
```json
[ { "returnId": 1, "reason": "...", "createTime": "..." } ]
```

---

### GET /finance/refundExceptionLog

**说明：** 查询退费异常情况

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| returnId | Long | 是 | 退费记录ID |

**响应体：**
```json
[ { "returnId": 1, "exceptionDesc": "..." } ]
```

---

### POST /finance/addRefundExceptionLog

**说明：** 增加退费异常情况

**入参（RequestBody）：** `ReturnExceptionLogDTO`
| 字段 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费记录ID |
| exceptionDesc | String | 异常描述 |

**响应体：** 无（void）

---

### POST /finance/edit/refundReason

**说明：** 修改退费原因

**入参（RequestBody）：** `ReturnReasonLogIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费记录ID |
| reason | String | 退费原因 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/query/returnAccount

**说明：** 查询退电子钱包/转费记录（分页）

**入参（RequestBody）：** `QueryStudent`
| 字段 | 类型 | 说明 |
|------|------|------|
| schoolAreas | List\<Long\> | 校区ID列表（必填） |
| studentName | String | 学员姓名/学号/手机号 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "list": [...], "total": 100 }
```

---

### POST /finance/export/returnAccount

**说明：** 导出退电子钱包/转费记录（异步，返回任务ID）

**入参（RequestBody）：** `QueryStudent`（type=return 时导出退钱包，否则导出转费）

**响应体：** `Long`（任务ID）

---

### GET /finance/returnAccountExceptionLog

**说明：** 查询退电子钱包异常情况

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| returnAccountId | Long | 是 | 退钱包记录ID |

**响应体：**
```json
[ { "returnAccountId": 1, "exceptionDesc": "..." } ]
```

---

### POST /finance/addReturnAccountExceptionLog

**说明：** 增加退电子钱包异常情况

**入参（RequestBody）：** `ReturnAccountExceptionLogDTO`

**响应体：** 无（void）

---

### POST /finance/approveReturnAccount

**说明：** 审批退电子钱包

**入参（RequestBody）：** `ReturnAccountDO`
| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 退钱包记录ID |
| approveStatus | String | 审批结果（pass/reject） |
| approveRemark | String | 审批备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/resubmitReturnAccount

**说明：** 重新提交退电子钱包申请

**入参（RequestBody）：** `ReturnAccountDO`（含 id）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/applyTransferAccount

**说明：** 发起转费申请

**入参（RequestBody）：** `ReturnAccountDO`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/approveTransferAccount

**说明：** 审批转费申请

**入参（RequestBody）：** `ReturnAccountDO`（含 id 和审批结果）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/return/confirmation-slip/download

**说明：** 退费确认单下载（生成PDF并上传，返回URL）

**入参（RequestBody）：** `RefundConfirmationSlipIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费记录ID |

**响应体：**
```json
{ "code": 0, "data": "https://cos.xxx.com/xxx.pdf" }
```

---

### GET /finance/query/bankList

**说明：** 查询银行列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "bankCode": "ICBC", "bankName": "工商银行" } ] }
```

---

### POST /finance/changeOperater

**说明：** 修改精品结转申请人

**入参（RequestBody）：** `ReturnResultVo`
| 字段 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费/结转记录ID |
| operaterId | Long | 新操作人ID |
| operater | String | 新操作人姓名 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /finance/refund/changeOperator

**说明：** 修改退费记录操作人

**入参（RequestBody）：** `ChangeRefundOperatorIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费记录ID |
| operatorId | Long | 新操作人ID |
| operatorName | String | 新操作人姓名 |

**响应体：**
```json
{ "code": 0, "data": null }
```


---

## StudentAccountController

> 类路径：`/v2/finance`
> 标签：学生账户管理（v2）

### POST /v2/finance/query/student/school/account

**说明：** 分校区查询学生账户

**入参（RequestBody）：** `QueryStudent`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID |

**响应体：**
```json
{ "code": 0, "data": { ...各校区账户信息... } }
```

---

### POST /v2/finance/students/recharge/add

**说明：** 学生账户充值（增加余额）

**入参（RequestBody）：** `StudentAccountLogDTO`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID |
| accountChange | BigDecimal | 充值金额（取绝对值） |
| schoolAreaId | Long | 校区ID |
| remark | String | 备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /v2/finance/students/recharge/reduce

**说明：** 学生账户扣减余额

**入参（RequestBody）：** `StudentAccountLogDTO`（accountChange 取负值）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /v2/finance/query/recharge

**说明：** 充值记录查询（分页）

**入参（RequestBody）：** `QueryStudent`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID |
| schoolAreas | List\<Long\> | 校区ID列表 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /v2/finance/update/recharge

**说明：** 充值记录修改

**入参（RequestBody）：** `StudentAccountLog`
| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 充值记录ID |
| remark | String | 备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /v2/finance/export/recharge

**说明：** 充值记录导出（异步，返回任务ID）

**入参（RequestBody）：** `QueryStudent`（同查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /v2/finance/refund/studentAccount

**说明：** 退电子钱包余额

**入参（RequestBody）：** `StudentAccountLogDTO`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID |
| accountChange | BigDecimal | 退款金额 |
| schoolAreaId | Long | 校区ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /v2/finance/query/refund/studentAccount

**说明：** 查询退余额记录（分页）

**入参（RequestBody）：** `QueryStudent`（type 自动设为 REFUND_BALANCE）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## TestController2

> 类路径：`/test`
> 标签：测试接口（仅开发环境使用）

### GET /test/test3

**说明：** 测试接口（方法体为空，无实际业务逻辑）

**入参：** 无

**响应体：** 无（void）


---

## AppIntroduceController

> 类路径：`/app/finance/introduce`
> 标签：App 转介绍

### GET /app/finance/introduce/user/amount

**说明：** 查询用户转介绍相关金额

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学员ID（必须 > 0） |

**响应体：**
```json
{ "code": 0, "data": { "totalAmount": 100.00, "receivedAmount": 50.00, "pendingAmount": 50.00 } }
```

---

### POST /app/finance/introduce/receive/introduced/query

**说明：** 用户新的转介绍记录（排除历史数据，分页）

**入参（RequestBody）：** `IntroduceRecordPageIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID（必填） |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "hasNextPage": false } }
```

---

### POST /app/finance/introduce/receive/query/detail

**说明：** 用户已领取转介绍记录（分页）

**入参（RequestBody）：** `IntroduceRecordPageIn`（同上）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "hasNextPage": false } }
```

---

## AppletIntroduceController

> 类路径：`/applet/finance/introduce`
> 标签：小程序转介绍

### GET /applet/finance/introduce/user/amount

**说明：** 查询用户转介绍相关金额

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学员ID（必须 > 0） |

**响应体：**
```json
{ "code": 0, "data": { "totalAmount": 100.00, "receivedAmount": 50.00, "pendingAmount": 50.00 } }
```

---

### POST /applet/finance/introduce/receive/introduced/query

**说明：** 用户新的转介绍记录（分页）

**入参（RequestBody）：** `IntroduceRecordPageIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员ID（必填） |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "hasNextPage": false } }
```

---

### POST /applet/finance/introduce/receive/query/detail

**说明：** 用户已领取转介绍记录（分页）

**入参（RequestBody）：** `IntroduceRecordPageIn`（同上）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "hasNextPage": false } }
```

---

## WebIntroduceController

> 类路径：`/web/finance/introduce`
> 标签：Web 转介绍

### GET /web/finance/introduce/change/introducer

**说明：** 修改介绍人

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| introducerStudentId | Long | 是 | 介绍人学员ID（必须 > 0） |

**响应体：**
```json
{ "code": 0, "data": true }
```


---

## WebPerformanceController

> 类路径：`/`（无类级前缀，方法级含完整路径）
> 标签：业绩归属

### POST /web/performance/change/employee/id

**说明：** 修改业绩归属人

**入参（RequestBody）：** `ChangeEmployeeIdIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| orderNo | String | 订单号 |
| employeeId | Long | 新归属员工ID |
| operaterId | Long | 操作人ID（后端自动填充） |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### POST /web/performance/change/introducerStudent/id

**说明：** 修改介绍人

**入参（RequestBody）：** `ChangeIntroducerStudentIdIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| orderNo | String | 订单号 |
| introducerStudentId | Long | 新介绍人学员ID |
| operaterId | Long | 操作人ID（后端自动填充） |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### POST /web/performance/queryOrderDetailList

**说明：** 查询业绩归属详情列表（订单维度，分页）

**入参（RequestBody）：** `PerformanceOrderDetailListIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentNameOrTelephone | String | 学员姓名/手机号/学号（与时间二选一） |
| startTime | Date | 开始时间（无关键词时必填，范围≤半年） |
| endTime | Date | 结束时间 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /web/performance/queryPerformanceDetailList

**说明：** 查询业绩归属详情列表（业绩归属维度，分页）

**入参（RequestBody）：** `PerformanceDetailListIn`（同订单维度）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## WebPerformanceMessageController

> 类路径：`/`（无类级前缀，方法级含完整路径）
> 标签：业绩归属消息补偿（临时接口）

### GET /web/performance/compensation/message

**说明：** 业绩归属消息补偿接口

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderNo | String | 是 | 订单号 |

**响应体：** 无（void）

---

### GET /web/performance/compensation/introduce

**说明：** 转介绍消息补偿接口

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderNo | String | 是 | 订单号 |

**响应体：** 无（void）
