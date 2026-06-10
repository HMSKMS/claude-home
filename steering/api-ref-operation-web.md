---
inclusion: manual
---

# api-operation-web 接口参考文档

> 路径前缀：`/api-operation-web`（来自网关路由）
> 所有接口响应体统一格式：`{ "code": 0, "msg": "success", "data": ... }`

---

## StudentController

> 类路径：`/student`

### POST /api-operation-web/student/add

**说明：** 新增学生

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentName | String | 是 | 学生姓名 |
| studentSex | String | 否 | 性别 |
| studentSource | String | 否 | 学生来源 |
| sourceIdFirst | Long | 否 | 来源一级ID |
| sourceIdSecond | Long | 否 | 来源二级ID |
| sourceIdThird | Long | 否 | 来源三级ID |
| firstUserPhone | String | 是 | 主联系人手机号 |
| firstUserIdentity | String | 否 | 主联系人身份（如：父/母） |
| secondUserPhone | String | 否 | 副联系人手机号 |
| secondUserIdentity | String | 否 | 副联系人身份 |
| schoolArea | Long | 否 | 校区ID |
| attendSchoolId | Long | 否 | 就读公立学校ID |
| attendSchool | String | 否 | 就读公立学校名称 |
| attendGrade | String | 否 | 就读年级 |
| attendClass | String | 否 | 就读班级（数字，≤50） |
| attendTeacher | String | 否 | 班主任 |
| birthday | Date | 否 | 生日 |
| introducer | String | 否 | 介绍人姓名 |
| introducerId | Long | 否 | 介绍人ID |
| address | String | 否 | 家庭详细地址 |
| homeProvinceId | Long | 否 | 家庭省份ID |
| homeCityId | Long | 否 | 家庭城市ID |
| homeDistrictId | Long | 否 | 家庭区县ID |
| homeCountyId | Long | 否 | 家庭县ID |
| homeAddress | String | 否 | 家庭地址 |
| city | Long | 否 | 填报城市ID |
| entrancePaper | String | 否 | 入学试卷 |
| score | BigDecimal | 否 | 分数 |
| remark | String | 否 | 备注 |
| childType | String | 是 | 学生类型 |
| clueId | Long | 否 | 线索ID |
| demandSubject | String | 否 | 需求学科 |

**响应体：**
```json
{ "code": 0, "data": { "studentId": 123, "studentNo": "S20210001", "studentName": "张三", "studentPrimPhoneNo": "13800000000" } }
```

---

### POST /api-operation-web/student/update

**说明：** 修改学生信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| studentName | String | 是 | 学生姓名 |
| studentSex | String | 否 | 性别 |
| firstUserPhone | String | 是 | 主联系人手机号 |
| firstUserIdentity | String | 否 | 主联系人身份 |
| secondUserPhone | String | 否 | 副联系人手机号 |
| secondUserIdentity | String | 否 | 副联系人身份 |
| schoolArea | Long | 否 | 校区ID |
| attendSchoolId | Long | 否 | 就读公立学校ID |
| attendGrade | String | 否 | 就读年级 |
| attendClass | String | 否 | 就读班级（数字，≤50） |
| birthday | Date | 否 | 生日 |
| childType | String | 是 | 学生类型 |
| remark | String | 否 | 备注 |

**响应体：**
```json
{ "code": 0, "data": { "studentId": 123, "studentName": "张三" } }
```

---

### POST /api-operation-web/student/updateContactInfo

**说明：** 更新联系人信息

**入参（RequestBody）：** `StudentUpdateIn`（profile 合约对象）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolArea | Long | 是 | 校区（不能为空） |
| studentId | Long | 是 | 学生ID |
| bindUserItems | List | 否 | 绑定用户列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/student/getEditContactInfoRecord

**说明：** 查询联系人修改记录

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [ { "studentId": 123, "changeTime": "2024-01-01" } ] }
```

---

## UserController

> 类路径：`/user`

### GET /api-operation-web/user/bindStudent/infos

**说明：** 根据手机号查询绑定学生信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| phone | String | 是 | 手机号 |

**响应体：**
```json
{ "code": 0, "data": [ { "studentId": 123, "studentNo": "S001", "studentName": "张三", "attendGrade": "三年级", "attendSchool": "XX小学", "studentSex": "男", "firstUserPhone": "138xxxx", "secondUserPhone": null } ] }
```

---

## EmployeeController

> 无类级 RequestMapping，方法级路径完整

### POST /api-operation-web/employee/principal/query

**说明：** 查询校长/运营负责人员工列表

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| principalType | Enum | 是 | 负责人类型：SCHOOL_AREA（校区校长）/ OPERATION（运营负责人） |
| schoolIds | List&lt;Long&gt; | 是 | 校区ID列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1001, "employeeName": "李四", "schoolAreaId": [101, 102] } ] }
```

---

## OrderController

> 类路径：`/order`

### POST /api-operation-web/order/saveOrder

**说明：** 新增订单（报名下单）

**入参（RequestBody）：** `PurchaseOrderIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 否 | 享受者（学生）ID |
| creatorStoreId | Long | 是 | 下单校区ID |
| creator | Object | 是 | 下单人信息（系统自动填充operatorId/Name） |
| orderGroup | List | 是 | 订单商品分组列表 |
| orderGroup[].goodsDetailList | List | 是 | 商品明细 |
| orderGroup[].goodsDetailList[].goodsId | Long | 是 | 商品ID |
| orderGroup[].goodsDetailList[].buyNum | Integer | 是 | 购买数量 |
| orderGroup[].goodsDetailList[].shareId | Long | 否 | 分享ID |
| orderGroup[].goodsDetailList[].seat | String | 否 | 座位 |
| payAmount | BigDecimal | 否 | 支付金额 |
| couponItemIds | List&lt;Long&gt; | 否 | 优惠券ID列表 |
| manualDiscount | BigDecimal | 否 | 手动折扣 |
| remark | String | 否 | 备注 |
| batchNum | String | 否 | 结转批次号（结转重报时传） |
| doCarryOverOrder | Boolean | 否 | 是否结转重报 |
| electronicAccount | Object | 否 | 电子账户信息 |
| customerOfferItemsIds | List&lt;Long&gt; | 否 | 客户优惠项ID列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "orderId": 100001, "orderNo": "ORD20240101001" } ] }
```

---

### GET /api-operation-web/order/queryQrOrder

**说明：** 二维码查询订单详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| enjoyerId | Long | 否 | 享受者ID（安全校验用） |

**响应体：**
```json
{ "code": 0, "data": { "orderId": 100001, "orderNo": "ORD001", "student": { "studentId": 123, "studentName": "张三" }, "details": [...] } }
```

---

### POST /api-operation-web/order/query

**说明：** 查询订单列表（分页）

**入参（RequestBody）：** `OrderManageParam`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | String | 否 | 关键词（学生名/班级ID） |
| startCreateTime | Date | 否 | 创建时间起 |
| endCreateTime | Date | 否 | 创建时间止 |
| pageNum | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页条数，默认20 |
| searchType | String | 否 | 搜索类型（class/student） |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "pageNum": 1, "pageSize": 20 } }
```

---

### POST /api-operation-web/order/download

**说明：** 导出订单收据

**入参（RequestBody）：** `OrderManageParam`（同查询列表，keyword 或时间范围必填其一）

**响应体：**
```json
{ "code": 0, "data": [ { "order": { "orderId": 1, "orderNo": "ORD001" }, "compAccount": { "companyName": "极客未来" } } ] }
```

---

### GET /api-operation-web/order/queryMergeOrderInfo

**说明：** 查询同批次合并支付订单信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 100001, "orderNo": "ORD001" } ] }
```

---

### GET /api-operation-web/order/queryOrderDetail

**说明：** 查询订单详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| orderDetailId | Long | 否 | 订单明细ID |

**响应体：**
```json
{ "code": 0, "data": { "orderId": 1, "orderNo": "ORD001", "student": {...}, "details": [...], "payInfos": [...] } }
```

---

### POST /api-operation-web/order/cancelOrder

**说明：** 取消订单

**入参（RequestBody）：** `UpdateOrderStatusIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| remark | String | 否 | 取消原因 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/order/modifyFinancialFlow

**说明：** 修改收据（财务流水）

**入参（RequestBody）：** `PayInfoVo`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| payChannel | String | 否 | 支付渠道 |
| payAmount | BigDecimal | 否 | 支付金额 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/order/modifyRemark

**说明：** 修改订单备注

**入参（RequestBody）：** `OrderManageInfoIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| remark | String | 否 | 备注内容 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/order/scrapOrder

**说明：** 订单作废

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |
| operaterId | Long | 否 | 操作人ID |
| operater | String | 否 | 操作人姓名 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/order/queryStatus

**说明：** 查询订单状态

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |

**响应体：**
```json
{ "code": 0, "data": { "orderId": 1, "status": "PAID" } }
```

---

### POST /api-operation-web/order/export

**说明：** 导出订单管理列表（Excel 文件流）

**入参（RequestBody）：** `OrderManageParam`（同查询列表）

**响应体：** Excel 文件流（Content-Disposition: attachment）

---

### GET /api-operation-web/order/handleOrder

**说明：** 订单入班前置处理

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Long | 是 | 订单ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/order/export/order-manager

**说明：** 异步导出订单（返回任务ID）

**入参（RequestBody）：** `OrderManageParam`（同查询列表）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### GET /api-operation-web/order/query/simple-order-info

**说明：** 根据订单号查询简单订单信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderNo | String | 是 | 订单号 |

**响应体：**
```json
{ "code": 0, "data": { "orderNo": "ORD001", "payAmount": 9800.00 } }
```

---

### POST /api-operation-web/order/query/simple-order-list

**说明：** 批量查询订单简单信息

**入参（RequestBody）：** `List<String>`（订单号列表）

**响应体：**
```json
{ "code": 0, "data": [ { "orderNo": "ORD001", "payAmount": 9800.00 } ] }
```

---

## PayController

> 类路径：`/`（无类级前缀）

### POST /api-operation-web/pay

**说明：** 报名支付（PC端）

**入参（RequestBody）：** `PayIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | String | 是 | 订单ID（单个） |
| payInfos | List | 是 | 支付信息列表 |
| payInfos[].payChannel | String | 是 | 支付渠道 |
| payInfos[].payAmount | BigDecimal | 是 | 支付金额 |
| payInfos[].openId | String | 否 | 微信openId |

**响应体：**
```json
{ "code": 0, "data": "pay_token_xxx" }
```

---

### POST /api-operation-web/pay/H5

**说明：** H5支付（支持合并支付）

**入参（RequestBody）：** `PayIn`（同上，orderId 可为逗号分隔多个）

**响应体：**
```json
{ "code": 0, "data": "pay_token_xxx" }
```

---

### POST /api-operation-web/mergePay

**说明：** 合并支付

**入参（RequestBody）：** `MergePayIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderIds | List&lt;Long&gt; | 是 | 订单ID列表 |
| payInfos | List | 是 | 支付信息列表 |
| payInfos[].payChannel | String | 是 | 支付渠道 |
| payInfos[].payAmount | BigDecimal | 是 | 支付金额 |

**响应体：**
```json
{ "code": 0, "data": [ { "orderId": 1, "token": "pay_token_xxx" } ] }
```

---

### POST /api-operation-web/order-pay/group

**说明：** 查询订单支付分组信息（按支付方式分组）

**入参（RequestBody）：** `OrderPayGroupIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderIds | List&lt;Long&gt; | 是 | 订单ID列表 |

**响应体：**
```json
{ "code": 0, "data": [ [ { "id": 1, "orderNo": "ORD001" } ], [ { "id": 2, "orderNo": "ORD002" } ] ] }
```

---

### POST /api-operation-web/merge/company-config

**说明：** 查询合并支付商户配置（是否全是间联）

**入参（RequestBody）：** `List<MergeCompanyConfigIn>`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| creatorStoreId | Long | 是 | 下单校区ID |
| subjectType | String | 是 | 科目类型 |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### POST /api-operation-web/modify/random/vspcusid

**说明：** 维护通联商户号

**入参（RequestBody）：** `UpdateVspCusIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| vspCusId | String | 是 | 通联商户号 |
| storeId | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### GET /api-operation-web/query/random/vspcusid

**说明：** 查询通联商户号列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": ["vsp001", "vsp002"] }
```

---

## OrderFlowController

> 类路径：`/orderFlow`

### POST /api-operation-web/orderFlow/calculateOrderPrice

**说明：** 计算订单总价

**入参（RequestBody）：** `CalculatePriceIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 是 | 享受者ID |
| creatorStoreId | Long | 是 | 下单校区ID |
| goodsDetailList | List | 是 | 商品明细列表 |
| couponItemIds | List&lt;Long&gt; | 否 | 优惠券ID列表 |
| manualDiscount | BigDecimal | 否 | 手动折扣 |

**响应体：**
```json
{ "code": 0, "data": { "totalPrice": 9800.00, "discountAmount": 200.00, "payAmount": 9600.00 } }
```

---

### POST /api-operation-web/orderFlow/calculatePromotion

**说明：** 计算促销优惠

**入参（RequestBody）：** `OrderCalculatePromotionIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 是 | 享受者ID |
| goodsDetailList | List | 是 | 商品明细 |
| promotionId | Long | 否 | 促销ID |

**响应体：**
```json
{ "code": 0, "data": { "discountAmount": 500.00, "promotionName": "暑期优惠" } }
```

---

### POST /api-operation-web/orderFlow/preValidOrderCondition

**说明：** 下单前预验证

**入参（RequestBody）：** `PreValidIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 是 | 享受者ID |
| goodsDetailList | List | 是 | 商品明细 |
| creatorStoreId | Long | 是 | 下单校区ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### POST /api-operation-web/orderFlow/queryMatchDiscountAndCoupon

**说明：** 查询可使用的优惠券和折扣

**入参（RequestBody）：** `MatchDiscountAndCouponIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 是 | 享受者ID |
| goodsDetailList | List | 是 | 商品明细 |
| storeId | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": { "coupons": [...], "discounts": [...] } }
```

---

### GET /api-operation-web/orderFlow/queryOperator

**说明：** 查询下单经办人列表

**入参：** 无（从 Token 获取当前用户）

**响应体：**
```json
{ "code": 0, "data": [ { "operatorId": 1001, "operatorName": "张三(EMP001)" } ] }
```

---

### POST /api-operation-web/orderFlow/queryMatchPromotion

**说明：** 查询可使用的促销列表

**入参（RequestBody）：** `QueryMatchPromotionIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enjoyerId | Long | 是 | 享受者ID |
| goodsDetailList | List | 是 | 商品明细 |
| storeId | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": [ { "promotionId": 1, "promotionName": "暑期优惠", "discountAmount": 500.00 } ] }
```

---

## PurchaseController

> 类路径：`/purchaseList`

### GET /api-operation-web/purchaseList/query

**说明：** 查询购课单列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [ { "purchaseId": 1, "goodsName": "数学精品班", "payAmount": 9800.00 } ] }
```

---

## RefundController

> 类路径：`/refund`

### POST /api-operation-web/refund/order/origin/judge

**说明：** 实时判断订单原路退回可行性

**入参（RequestBody）：** `OriginalReturnQueryInList`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| originalReturnQueryList | List | 是 | 原路退回查询列表 |
| originalReturnQueryList[].orderNo | String | 是 | 订单号 |
| originalReturnQueryList[].actualRefundAmount | BigDecimal | 是 | 实际退款金额 |

**响应体：**
```json
{ "code": 0, "data": [ { "orderNo": "ORD001", "canOriginalReturn": true } ] }
```

---

### POST /api-operation-web/refund/apply

**说明：** 退费申请（支持班课/精品班）

**入参（RequestBody）：** `RefundApplyIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| applyAccountType | String | 是 | 班型：normalClass（班课）/ boutique（精品班） |
| third | List | 否 | 第三方支付订单退费列表 |
| nonThird | List | 否 | 非第三方支付订单退费列表 |
| third/nonThird[].id | Long | 是 | 课时账户ID |
| third/nonThird[].orderNo | String | 是 | 订单号 |
| third/nonThird[].refundNum | BigDecimal | 是 | 退费课时数 |
| third/nonThird[].actualRefundAmount | BigDecimal | 是 | 实际退款金额 |
| third/nonThird[].changeAmount | BigDecimal | 否 | 差异调整金额 |
| third/nonThird[].changeType | String | 否 | 调整类型：add/sub |
| third/nonThird[].remark | String | 否 | 备注 |
| returnMethod | String | 否 | 退款方式：KINGDEE（银行卡）/ ALLINPAY（原路退回） |
| bankInfo | Object | 否 | 银行账户信息（KINGDEE时必填） |
| bankInfo.branchBank | String | 是 | 银行名称 |
| bankInfo.accountNumber | String | 是 | 银行账号 |
| bankInfo.bankCode | String | 是 | 银行联行号 |
| refundTalk | Object | 否 | 退款恳谈信息 |
| refundTalk.mainReason | Object | 否 | 主要原因 |

**响应体：**
```json
{ "code": 0, "data": "申请已提交" }
```

---

### POST /api-operation-web/refund/resubmit

**说明：** 重新提交退费申请

**入参（RequestBody）：** `RefundResubmitIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| returnId | Long | 是 | 退费记录ID |
| returnMethod | String | 是 | 退款方式：KINGDEE / ALLINPAY |
| bankInfo | Object | 否 | 银行账户信息（KINGDEE时必填） |

**响应体：**
```json
{ "code": 0, "data": "申请已提交" }
```

---

### POST /api-operation-web/refund/count

**说明：** 退费数量统计

**入参（RequestBody）：** `RefundCountIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 否 | 学生ID |
| schoolArea | Long | 否 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": { "waitCount": 5, "approvedCount": 10 } }
```

---

### POST /api-operation-web/refund/approve

**说明：** 退费审批

**入参（RequestBody）：** `RefundApproveIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| returnId | Long | 是 | 退费记录ID |
| approveStatus | String | 是 | 审批状态：PASS / REJECT |
| rejectReason | String | 否 | 拒绝原因 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## BoutiqueRefundController

> 类路径：`/refund/boutique`

### POST /api-operation-web/refund/boutique/refundable/query

**说明：** 精品班可退费查询

**入参（RequestBody）：** `RefundableQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classType | String | 否 | 班型 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "orderNo": "ORD001", "schoolAreaName": "成都校区", "remainHour": 20.0, "price": 200.00 } ] }
```

---

### POST /api-operation-web/refund/boutique/wait/query

**说明：** 精品班待退费详情查询

**入参（RequestBody）：** `WaitRefundDetailQueryInList`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| waitRefundDetailQueryList | List | 是 | 待退费查询列表 |
| waitRefundDetailQueryList[].id | Long | 是 | 课时账户ID |
| waitRefundDetailQueryList[].refundHour | BigDecimal | 是 | 退费课时数 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "orderNo": "ORD001", "schoolAreaName": "成都校区", "refundAmount": 4000.00, "thirdPay": false } ] }
```

---

## NormalClassRefundController

> 类路径：`/refund/normal-class`

### POST /api-operation-web/refund/normal-class/refundable/query

**说明：** 查询班课可退费班级课次

**入参（RequestBody）：** `StudentLessonQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolArea | Long | 否 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": [ { "classId": 1, "className": "三年级数学班", "remainLesson": 10 } ] }
```

---

### POST /api-operation-web/refund/normal-class/wait/query

**说明：** 查询班课待退费班级课次

**入参（RequestBody）：** `List<RefundWaitQueryIn>`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| [].classId | Long | 是 | 班级ID |
| [].studentId | Long | 是 | 学生ID |
| [].refundLesson | Integer | 是 | 退费课次数 |

**响应体：**
```json
{ "code": 0, "data": [ { "classId": 1, "refundAmount": 2000.00, "thirdPay": false } ] }
```

---

## GoodsController

> 类路径：`/goods`

### POST /api-operation-web/goods/generalPageList

**说明：** 商品通用分页查询

**入参（RequestBody）：** `GoodsCourseListReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |
| goodsCoursePageIn | Object | 是 | 商品查询条件 |
| goodsCoursePageIn.storeIds | List&lt;Long&gt; | 否 | 校区ID列表 |
| goodsCoursePageIn.courseClsTypes | List&lt;String&gt; | 否 | 班型列表 |
| goodsCoursePageIn.goodsStatuses | List | 否 | 商品状态列表 |
| courseSubType | String | 否 | 课程子类型 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "数学精品班", "price": 9800.00, "courseType": "BOUTIQUE" } ], "total": 50 } }
```

---

### POST /api-operation-web/goods/pageList

**说明：** 商品选购列表（报名时使用）

**入参（RequestBody）：** `GoodsCourseListReq`（同上，storeIds 必填）

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "数学精品班", "price": 9800.00, "restNum": 5, "teacherName": "王老师" } ], "total": 20 } }
```

---

### GET /api-operation-web/goods/manage/detail

**说明：** 商品详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 商品ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "数学精品班", "price": 9800.00, "courseType": "BOUTIQUE", "classInfo": { "classId": 101, "className": "三年级数学A班" } } }
```

---

### POST /api-operation-web/goods/manage/create

**说明：** 创建商品

**入参（RequestBody）：** `GoodsCourseAddReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 商品名称 |
| price | BigDecimal | 是 | 售价 |
| originalPrice | BigDecimal | 否 | 原价 |
| courseType | Enum | 是 | 课程类型：CLASS/BOUTIQUE |
| sourceId | Long | 是 | 关联班级/课程ID |
| channels | List | 是 | 销售渠道列表 |
| saleBeginTime | Date | 否 | 销售开始时间 |
| saleEndTime | Date | 否 | 销售结束时间 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PUT /api-operation-web/goods/manage/update

**说明：** 修改商品

**入参（RequestBody）：** `GoodsCourseUpdateReq`（同创建，增加 id 字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/goods/manage/sale

**说明：** 上下架商品

**入参（RequestBody）：** `GoodsCourseSaleReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 商品ID |
| status | Enum | 是 | 状态：ON_SALE / OFF_SALE |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### DELETE /api-operation-web/goods/manage/delete

**说明：** 删除商品

**入参（RequestBody）：** `List<Long>`（商品ID列表）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/goods/manage/pageList

**说明：** 商品管理列表（含状态统计）

**入参（RequestBody）：** `GoodsCourseManageListReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| storeIds | List&lt;Long&gt; | 是 | 校区ID列表 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "statusStat": { "ON_SALE": 50, "OFF_SALE": 30 } } }
```

---

### GET /api-operation-web/goods/category

**说明：** 商品类目查询

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 类目编码 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "数学", "subCategories": [...] } ] }
```

---

### POST /api-operation-web/goods/politicsArea/category/pageList

**说明：** 行政区域类目分页查询

**入参（RequestBody）：** `PoliticsAreaCategoryReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |
| name | String | 否 | 类目名称 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "成都市", "subjects": ["数学", "语文"] } ], "total": 10 } }
```

---

### POST /api-operation-web/goods/politicsArea/category

**说明：** 新增行政区域类目

**入参（RequestBody）：** `PoliticsAreaCategoryAddReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 类目名称 |
| subjects | List&lt;String&gt; | 否 | 关联学科列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PUT /api-operation-web/goods/politicsArea/category

**说明：** 修改行政区域类目

**入参（RequestBody）：** `PoliticsAreaCategoryUpdateReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 类目ID |
| subjects | List&lt;String&gt; | 否 | 关联学科列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### DELETE /api-operation-web/goods/politicsArea/category

**说明：** 删除行政区域类目

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 类目ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PUT /api-operation-web/goods/originalTimeSetting

**说明：** 商品关联原班设置

**入参（RequestBody）：** `GoodsPayTimeIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| goodsId | Long | 是 | 商品ID |
| payBeginTime | Date | 否 | 支付开始时间 |
| payEndTime | Date | 否 | 支付结束时间 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## CourseController

> 无类级 RequestMapping

### POST /api-operation-web/course/export

**说明：** 课程导出（异步，返回任务ID）

**入参（RequestBody）：** `CourseExportIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreaId | Long | 否 | 校区ID |
| courseType | String | 否 | 课程类型 |

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

## GroupController

> 无类级 RequestMapping

### POST /api-operation-web/group/activity/save

**说明：** 新增/编辑拼团活动

**入参（RequestBody）：** `ActivityIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 活动ID（编辑时传） |
| name | String | 是 | 活动名称 |
| goodsId | Long | 是 | 商品ID |
| groupNum | Integer | 是 | 成团人数 |
| startTime | String | 是 | 活动开始时间 |
| endTime | String | 是 | 活动结束时间 |
| price | BigDecimal | 是 | 拼团价格 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/group/activity/list

**说明：** 查询拼团活动列表

**入参（RequestBody）：** `ActivityQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keywords | String | 否 | 关键词（活动ID或名称） |
| startTime | String | 否 | 开始时间（yyyy-MM-dd） |
| endTime | String | 否 | 结束时间（yyyy-MM-dd） |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "暑期拼团", "groupNum": 3 } ], "total": 10 } }
```

---

### GET /api-operation-web/group/activity/detail

**说明：** 活动详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 活动ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "暑期拼团", "goodsId": 101 } }
```

---

### POST /api-operation-web/group/activity/status/update

**说明：** 停用/启用活动

**入参（RequestBody）：** `UpdateActivityStatusIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 活动ID |
| status | Integer | 是 | 状态：1启用 / 0停用 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/group/activity/delete

**说明：** 删除活动（逻辑删除）

**入参（RequestBody）：** `DeleteActivityIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 活动ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/group/list

**说明：** 获取活动组团列表

**入参（RequestBody）：** `GroupQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityId | Long | 否 | 活动ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "groupId": 1, "status": "FORMING" } ], "total": 5 } }
```

---

### GET /api-operation-web/group/detail

**说明：** 获取组团详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupId | Long | 是 | 组团ID |

**响应体：**
```json
{ "code": 0, "data": [ { "groupId": 1, "members": [...] } ] }
```

---

### POST /api-operation-web/group/order/list

**说明：** 拼团订单查询

**入参（RequestBody）：** `OrderQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityId | Long | 否 | 活动ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 20 } }
```

---

### POST /api-operation-web/group/order/total/amount

**说明：** 获取订单总收入、总退费

**入参（RequestBody）：** `OrderQueryIn`（同上）

**响应体：**
```json
{ "code": 0, "data": { "totalIncome": 50000.00, "totalRefund": 2000.00 } }
```

---

### GET /api-operation-web/group/order/status

**说明：** 获取拼团订单状态

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupOrderId | Long | 是 | 拼团订单ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### POST /api-operation-web/group/merge

**说明：** 虚拟成团

**入参（RequestBody）：** `VirtualGroupFormationIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupId | Long | 是 | 组团ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/group/order/refund

**说明：** 拼团订单退款

**入参（RequestBody）：** `RefundOrderIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupOrderId | Long | 是 | 拼团订单ID |
| refundAmount | BigDecimal | 是 | 退款金额 |

**响应体：**
```json
{ "code": 0, "data": { "groupId": 1, "status": "REFUNDED" } }
```

---

### GET /api-operation-web/group/order/refund/detail

**说明：** 退款详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupOrderId | Long | 是 | 拼团订单ID |

**响应体：**
```json
{ "code": 0, "data": { "refundAmount": 2000.00, "refundTime": "2024-01-01" } }
```

---

### POST /api-operation-web/group/order/export

**说明：** 导出团购订单列表（异步）

**入参（RequestBody）：** `OrderQueryIn`（同查询列表）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### GET /api-operation-web/group/get-activity-qr-params

**说明：** 获取团购活动二维码参数

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityId | Long | 是 | 活动ID |

**响应体：**
```json
{ "code": 0, "data": { "activityId": 1, "schoolId": 101, "provinceId": 51, "cityId": 5101, "districtId": 510104, "employeeId": 1001 } }
```

---

## GroupLessonAccountController

> 类路径：`/groupLessonAccount`

### POST /api-operation-web/groupLessonAccount/getGroupLessonAccountPageList

**说明：** 分页查询精品课时账户

**入参（RequestBody）：** `GroupLessonAccountListReq`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 否 | 学生ID |
| schoolArea | Long | 否 | 校区ID |
| status | String | 否 | 状态（如 UNEND） |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "studentId": 123, "classHour": 20.0, "remainHour": 15.0, "price": 200.00 } ], "total": 5 } }
```

---

## ChangeBoutiqueClassController

> 类路径：`/inAnOut/class`

### POST /api-operation-web/inAnOut/class/change/boutique

**说明：** 查询校区下出入班班级列表

**入参（RequestBody）：** `ChangeBoutiqueQueryIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolArea | Long | 是 | 校区ID |
| classType | String | 否 | 班型 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "classId": 1, "className": "精品数学A班" } ], "total": 10 } }
```

---

### POST /api-operation-web/inAnOut/class/handleChange/classOut

**说明：** 批量转出

**入参（RequestBody）：** `ChangeBoutiqueClassIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentIds | List&lt;Long&gt; | 是 | 学生ID列表 |
| schoolArea | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/inAnOut/class/handleChange/classIn

**说明：** 批量转入

**入参（RequestBody）：** `ChangeBoutiqueClassIn`（同转出）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/inAnOut/class/handleChange/classOutAndIn

**说明：** 批量转出并转入

**入参（RequestBody）：** `ChangeBoutiqueClassOutAndIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| outClassId | Long | 是 | 转出班级ID |
| inClassId | Long | 是 | 转入班级ID |
| studentIds | List&lt;Long&gt; | 是 | 学生ID列表 |
| schoolArea | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/inAnOut/class/checkChange/classOutAndIn

**说明：** 出入班前验证冲突

**入参（RequestBody）：** `ClassStudentInfoByStudentIdsIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentIds | List&lt;Long&gt; | 是 | 学生ID列表 |
| classId | Long | 是 | 目标班级ID |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "studentId": 123, "conflict": false } ] } }
```

---

### POST /api-operation-web/inAnOut/class/boutique/record

**说明：** 查询出入班记录

**入参（RequestBody）：** `ChangeBoutiqueRecordIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolArea | Long | 否 | 校区ID |
| studentId | Long | 否 | 学生ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "studentId": 123, "changeType": "IN", "changeTime": "2024-01-01" } ], "total": 5 } }
```

---

### POST /api-operation-web/inAnOut/class/boutique/record/export

**说明：** 导出出入班记录（异步）

**入参（RequestBody）：** `ChangeBoutiqueRecordIn`（同查询）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/inAnOut/class/remain/student

**说明：** 查询校区下有课时的学生

**入参（RequestBody）：** `RemainHouresStudentIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolArea | Long | 是 | 校区ID |
| classType | String | 否 | 班型 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "studentId": 123, "studentName": "张三", "remainHour": 10.0 } ], "total": 20 } }
```

---

### GET /api-operation-web/inAnOut/class/studentStudyByClassId

**说明：** 查询班级下在读学生列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| schoolArea | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": [ { "studentId": 123, "studentName": "张三", "remainHour": 10.0 } ] }
```

---

### POST /api-operation-web/inAnOut/class/queryBoutiqueClassStudent

**说明：** 学员管理（在读/未入班/结业/全部）

**入参（RequestBody）：** `BoutiqueClassStudentIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| schoolArea | Long | 是 | 校区ID |
| status | String | 否 | 状态：STUDY/NOT_IN/GRADUATE/ALL |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "studentId": 123, "studentName": "张三", "status": "STUDY" } ], "total": 30 } }
```

---

### POST /api-operation-web/inAnOut/class/exportBoutiqueClassStudent

**说明：** 导出学员管理（异步）

**入参（RequestBody）：** `BoutiqueClassStudentIn`（同查询）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/inAnOut/class/exportBoutiqueClassStudentDetail

**说明：** 导出学员管理明细（异步）

**入参（RequestBody）：** `BoutiqueClassStudentIn`（同查询）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## CarryOverController

> 类路径：`/carryOver`

### POST /api-operation-web/carryOver/order/batchNo

**说明：** 生成结转重报操作批次号

**入参（RequestBody）：** `GeneratorBatchNumIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| batchPojoList | List | 是 | 结转项列表 |
| batchPojoList[].carryOverReason | String | 否 | 结转原因 |
| batchPojoList[].groupLessonId | Long | 否 | 精品课时账户ID |
| batchPojoList[].expenseDetailId | Long | 否 | 班课消费明细ID |
| batchPojoList[].returnId | Long | 否 | 退费记录ID |

**响应体：**
```json
{ "code": 0, "data": { "batchNum": "20240101120000001", "classCarryOverAmount": 5000.00 } }
```

---

### GET /api-operation-web/carryOver/queryCarryNewOrderInfo

**说明：** 根据批次号查询结转重报订单信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchNum | String | 是 | 批次号 |

**响应体：**
```json
{ "code": 0, "data": { "batchNum": "20240101120000001", "newOrderNo": "ORD001", "newOrderStatus": "PAY_WAIT" } }
```

---

### GET /api-operation-web/carryOver/querySimpleCarryOrderInfo

**说明：** 根据结转重报订单号查询订单信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| newOrderNo | String | 是 | 新订单号 |

**响应体：**
```json
{ "code": 0, "data": { "newOrderNo": "ORD001", "newOrderId": 100001, "newOrderStatus": "PAY_WAIT" } }
```

---

### GET /api-operation-web/carryOver/queryCarryOverAmountByBatchNo

**说明：** 结转重报临时金额获取

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchNum | String | 是 | 批次号 |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": 5000.00 }
```

---

### GET /api-operation-web/carryOver/order/carryAmount

**说明：** 订单结转重报完成前临时金额查询

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| newOrderNo | String | 是 | 新订单号 |

**响应体：**
```json
{ "code": 0, "data": 3000.00 }
```

---

### POST /api-operation-web/carryOver/class/wait/query

**说明：** 班课结转待结转查询

**入参（RequestBody）：** `WaitCarryOverQuery`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolArea | Long | 否 | 校区ID |
| handleType | String | 否 | 处理类型：CARRY_ACCOUNT / CARRY_ORDER |
| needApply | Boolean | 否 | 是否需要申请 |
| canCarryOver | Boolean | 否 | 是否可结转 |

**响应体：**
```json
{ "code": 0, "data": [ { "returnId": 1, "classId": 101, "carryStatus": 0, "canCarryOver": true, "canNeedApply": false, "duration": 60 } ] }
```

---

### POST /api-operation-web/carryOver/boutique/wait/query

**说明：** 精品班（一对一）待结转查询

**入参（RequestBody）：** `WaitCarryOverQuery`（同上）

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "remainHour": 10.0, "canCarryOver": true } ], "total": 3 } }
```

---

## PublicSchoolController

> 类路径：`/intelligence/public-school`

### POST /api-operation-web/intelligence/public-school/list

**说明：** 公立校列表查询（分页）

**入参（RequestBody）：** `PublicSchoolSearchIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 学校名称 |
| provinceId | Long | 否 | 省份ID |
| cityId | Long | 否 | 城市ID |
| districtId | Long | 否 | 区县ID |
| status | Integer | 否 | 状态：1启用 / 0停用 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "XX小学", "address": "成都市XX区", "inSchoolStudentNum": 1200 } ], "total": 50 } }
```

---

### POST /api-operation-web/intelligence/public-school/detail

**说明：** 公立校详情

**入参（RequestBody）：** `IdIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 公立校ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "XX小学", "grades": [...], "inSchoolStudentNum": 1200 } }
```

---

### POST /api-operation-web/intelligence/public-school/add

**说明：** 新增公立校

**入参（RequestBody）：** `PublicSchoolAddIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 学校名称 |
| address | String | 否 | 地址 |
| provinceId | Long | 否 | 省份ID |
| cityId | Long | 否 | 城市ID |
| districtId | Long | 否 | 区县ID |
| inSchoolStudentNum | Integer | 否 | 在校学生数（需≥各年级班级数×平均人数之和） |
| grades | List | 否 | 年级信息列表 |
| grades[].gradeName | String | 否 | 年级名称 |
| grades[].classNum | Integer | 否 | 班级数量 |
| grades[].avgClassStudentNum | Integer | 否 | 平均班级人数 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/intelligence/public-school/update

**说明：** 修改公立校信息

**入参（RequestBody）：** `PublicSchoolUpdateIn`（同新增，增加 id 字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/intelligence/public-school/update-status

**说明：** 启用/停用公立校

**入参（RequestBody）：** `PublicSchoolStatusEditIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 公立校ID |
| status | Integer | 是 | 状态：1启用 / 0停用 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/intelligence/public-school/update-grade

**说明：** 更新公立校年级信息

**入参（RequestBody）：** `PublicSchoolGradeUpdateIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 公立校ID |
| grades | List | 是 | 年级信息列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/intelligence/public-school/export

**说明：** 导出公立校列表（异步）

**入参（RequestBody）：** `PublicSchoolSearchIn`（同列表查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /api-operation-web/intelligence/public-school/export-grade

**说明：** 导出公立校年级信息（异步）

**入参（RequestBody）：** `IdIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 公立校ID |

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

## AddressController

> 类路径：`/address`（注：当前为 Mock 数据，实际业务待接入）

### POST /api-operation-web/address/confirm

**说明：** 获取选址周边外部信息（住宅/商圈/竞品/公立校）

**入参（RequestBody）：** `LocationIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lat | Double | 是 | 纬度 |
| lng | Double | 是 | 经度 |

**响应体：**
```json
{ "code": 0, "data": { "houseList": [...], "mallList": [...], "trainingAgencyList": [...], "publicSchoolList": [...] } }
```

---

### POST /api-operation-web/address/collect

**说明：** 收藏选址

**入参（RequestBody）：** `CollectAddressIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| addressName | String | 是 | 选址名称 |
| lat | Double | 是 | 纬度 |
| lng | Double | 是 | 经度 |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

### GET /api-operation-web/address/query

**说明：** 查询已收藏选址列表

**入参：** 无

**响应体：**
```json
[ { "id": 10, "addressName": "测试选址0", "lat": 104.26, "lng": 30.88 } ]
```

---

### GET /api-operation-web/address/compare

**说明：** 选址对比

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "addressName": "选址对比1", "houseList": [...], "publicSchoolList": [...] } }
```

---

### GET /api-operation-web/address/un-collect

**说明：** 取消收藏选址

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

## AddressFeedbackController

> 类路径：`/intelligence/address-feedback`

### POST /api-operation-web/intelligence/address-feedback/notify

**说明：** 获取地址反馈通知消息（公立校 + 外部信息）

**入参：** 无（从 Token 获取当前员工ID）

**响应体：**
```json
{ "code": 0, "data": [ { "name": "XX小学", "updateTime": "2024-01-01T10:00:00" } ] }
```

---

### POST /api-operation-web/intelligence/address-feedback/add

**说明：** 新增地址反馈

**入参（RequestBody）：** `AddressFeedbackAddIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | String | 是 | 目标ID（公立校ID或外部信息ID） |
| type | String | 是 | 类型：PUBLIC_SCHOOL / BUSINESS_DISTRICT / COMPETITOR / RESIDENTIAL |
| oldDto | Object | 是 | 原地址信息 |
| oldDto.name | String | 是 | 名称 |
| oldDto.address | String | 是 | 地址 |
| oldDto.lat | Double | 是 | 纬度 |
| oldDto.lng | Double | 是 | 经度 |
| newDto | Object | 是 | 新地址信息（同 oldDto 结构） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## CouponController

> 类路径：`/coupon`

### POST /api-operation-web/coupon/sendByStudentInfo

**说明：** 按学生信息批量发放优惠券

**入参（RequestBody）：** `SendByStudentInfoAdminIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponId | Long | 是 | 优惠券配置ID |
| type | Enum | 是 | 筛选类型：CLASS_STUDENT（按班级）/ 其他 |
| schoolAreaIds | List&lt;Long&gt; | 条件必填 | 校区ID列表（非CLASS_STUDENT时必填） |
| year | Integer | 条件必填 | 年份（CLASS_STUDENT时必填） |
| term | String | 条件必填 | 期段（CLASS_STUDENT时必填） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/coupon/sendByStudentNo

**说明：** 根据学号发放优惠券

**入参（RequestBody）：** `SendByStudentNoAdminIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponId | Long | 是 | 优惠券配置ID |
| studentNos | List&lt;String&gt; | 是 | 学号列表 |

**响应体：**
```json
{ "code": 0, "data": { "successCount": 10, "failCount": 0 } }
```

---

### POST /api-operation-web/coupon/sendByFile

**说明：** 通过 Excel 文件批量发放优惠券

**入参（multipart/form-data）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件 |
| couponId | Long | 是 | 优惠券配置ID |

**响应体：**
```json
{ "code": 0, "data": { "successCount": 50, "failCount": 2 } }
```

---

### GET /api-operation-web/coupon/studentSelf

**说明：** 根据学生信息查询优惠券列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| status | Enum | 否 | 优惠券状态 |

**响应体：**
```json
{ "code": 0, "data": [ { "couponId": 1, "couponName": "满减券", "discountAmount": 200.00, "status": "UNUSED" } ] }
```

---

### GET /api-operation-web/coupon/receive/list

**说明：** 优惠券领取记录列表查询（分页）

**入参（RequestParam）：** `CouponUserStatusAdminIn`

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponId | String | 否 | 优惠券配置ID |
| status | String | 否 | 状态 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "studentId": 123, "couponName": "满减券", "receiveTime": "2024-01-01" } ], "total": 100 } }
```

---

### GET /api-operation-web/coupon/export/list

**说明：** 导出优惠券使用明细（异步）

**入参（RequestParam）：** `CouponUserStatusAdminIn`（同领取记录查询）

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /api-operation-web/coupon/del

**说明：** 撤回优惠券

**入参（RequestBody）：** `DelOrUnDelAdminIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponId | Long | 是 | 用户优惠券ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/coupon/del/batch

**说明：** 批量撤回优惠券

**入参（RequestBody）：** `DelBatchAdminIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponIds | List&lt;Long&gt; | 是 | 用户优惠券ID列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-operation-web/coupon/unDel

**说明：** 取消撤回优惠券

**入参（RequestBody）：** `DelOrUnDelAdminIn`（同撤回）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/coupon/matchGoods

**说明：** 查询商品可使用的优惠券

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| goodsIds | Long[] | 是 | 商品ID数组 |

**响应体：**
```json
{ "code": 0, "data": [ { "couponId": 1, "couponName": "满减券", "discountAmount": 200.00 } ] }
```

---

## CouponConfigController

> 类路径：`/coupon`

### GET /api-operation-web/coupon/config

**说明：** 获取优惠券配置详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 优惠券配置ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "满减券", "discountAmount": 200.00, "validStatus": "DOING" } }
```

---

### POST /api-operation-web/coupon/config

**说明：** 新增优惠券配置

**入参（RequestBody）：** `CouponDetailAddIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 优惠券名称 |
| discountAmount | BigDecimal | 是 | 优惠金额 |
| minAmount | BigDecimal | 否 | 最低使用金额 |
| validTimePolicyData | Object | 否 | 有效期策略 |
| goodsRulesData | Object | 否 | 商品规则 |

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### PUT /api-operation-web/coupon/config

**说明：** 修改优惠券配置

**入参（RequestBody）：** `CouponDetailUpdateIn`（同新增，增加 id 字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### DELETE /api-operation-web/coupon/config

**说明：** 删除优惠券配置（已有人领取则不允许删除）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ids | Long[] | 是 | 优惠券配置ID数组 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PUT /api-operation-web/coupon/config/status

**说明：** 更新优惠券配置状态（启用/停用）

**入参（RequestBody）：** `CouponUpdateStatusIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 优惠券配置ID |
| status | Enum | 是 | 状态 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/coupon/config/list

**说明：** 优惠券配置列表查询（分页）

**入参（RequestParam）：** `CouponListAdminIn`

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 优惠券名称 |
| status | Enum | 否 | 状态 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "满减券" } ], "total": 20 } }
```

---

### POST /api-operation-web/coupon/config/goods/list

**说明：** 优惠券关联商品列表查询

**入参（RequestBody）：** `CouponConfigGoodsCourseAdminIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| couponId | Long | 是 | 优惠券配置ID |
| storeIds | List&lt;Long&gt; | 否 | 校区ID列表 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "数学精品班", "price": 9800.00 } ], "total": 10 } }
```

---

## PromotionController

> 类路径：`/v1/promotion`

### POST /api-operation-web/v1/promotion/updateStatus

**说明：** 更新促销状态

**入参（RequestBody）：** `UpdatePromotionStatusIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 促销ID |
| status | Enum | 是 | 状态：ENABLE / DISABLE |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-operation-web/v1/promotion/goods/query

**说明：** 查询促销商品列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 促销ID |

**响应体：**
```json
{ "code": 0, "data": [ { "goodsId": 1, "goodsName": "数学精品班" } ] }
```

---

### GET /api-operation-web/v1/promotion/goods/welfare/query

**说明：** 查询促销福利商品列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 促销ID |

**响应体：**
```json
{ "code": 0, "data": [ { "goodsId": 2, "goodsName": "赠品课程" } ] }
```

---

## ResignClassController

> 无类级 RequestMapping

### GET /api-operation-web/queryResignClassByResignClassId

**说明：** 查询已配置原班

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resignClassId | Long | 是 | 原班配置ID |

**响应体：**
```json
{ "code": 0, "data": [ { "classId": 101, "className": "三年级数学A班" } ] }
```

---

### POST /api-operation-web/exportResignClassTemplate

**说明：** 下载批量上传原班模版（异步）

**入参（RequestBody）：** `ExportResignClassTemplateIn`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classIds | List&lt;Long&gt; | 否 | 班级ID列表 |

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

---

### POST /api-operation-web/importResignClass

**说明：** 批量上传原班模版（Excel 导入）

**入参（multipart/form-data）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件（含 classId、newOriginalClassIds 列） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## FinanceReturnController

> 类路径：`/finance/return`

### POST /api-operation-web/finance/return/export

**说明：** 导出退费记录（异步，返回固定任务ID）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": 60560 }
```

---

---

## 其他 Controller 快速索引

以下 Controller 接口较多或为配置类，列出路径前缀和主要接口供参考：

### BannerAreaController / BannerOrgController / BannerResourceController / PopupController

> 类路径：`/banner/...`（Banner 管理相关）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/banner/area/... | 区域 Banner 管理 |
| POST | /api-operation-web/banner/org/... | 机构 Banner 管理 |
| POST | /api-operation-web/banner/resource/... | Banner 资源管理 |
| POST | /api-operation-web/banner/popup/... | 弹窗管理 |

---

### AnnouncementController

> 类路径：`/announcement`（公告管理）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/announcement/... | 公告增删改查 |

---

### AccountRecordController / PayCheckController

> 类路径：`/finance/...`（财务相关）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/finance/accountRecord/... | 账户流水查询 |
| POST | /api-operation-web/finance/payCheck/... | 支付对账 |

---

### ContractController / ContractInfoController / ContractSetUpController

> 类路径：`/electronicSignature/...`（电子签名/合同）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/contract/... | 合同管理 |
| POST | /api-operation-web/contractInfo/... | 合同信息查询 |
| POST | /api-operation-web/contractSetUp/... | 合同配置 |

---

### SchoolAreaController / SchoolDecorateController / SchoolExtendsController

> 类路径：`/schoolDocument/...`（校区文档/装修/扩展信息）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/schoolDocument/area/... | 校区区域管理 |
| POST | /api-operation-web/schoolDocument/decorate/... | 校区装修信息 |
| POST | /api-operation-web/schoolDocument/extends/... | 校区扩展信息 |

---

### RemindController

> 类路径：`/remind`（提醒管理）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/remind/... | 提醒配置和查询 |

---

### RewardController / ClassRewardV3Controller / ClassRewardV5Controller / ClassRewardV6Controller

> 类路径：`/reward/...`（奖励管理，多版本）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/reward/... | 奖励查询和结算 |
| POST | /api-operation-web/reward/v3/... | V3版奖励 |
| POST | /api-operation-web/reward/v5/... | V5版奖励 |
| POST | /api-operation-web/reward/v6/... | V6版奖励 |

---

### LittleClassRewardController / LittleClassRewardV6Controller

> 类路径：`/little/...`（小班课奖励）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/little/reward/... | 小班课奖励查询和结算 |

---

### LowClassRewardController

> 类路径：`/low/...`（低价班奖励）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/low/reward/... | 低价班奖励查询 |

---

### PrincipalController / OperationPrincipalRewardController / SchoolAreaPrincipalRewardController

> 类路径：`/principal/...`（校长/运营负责人奖励）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/principal/... | 校长信息查询 |
| POST | /api-operation-web/principal/reward/... | 校长奖励查询 |

---

### ValueSplit 系列 Controller

> 类路径：`/value/split/...`（业绩拆分相关，含多个子模块）

| Controller | 路径前缀 | 说明 |
|-----------|---------|------|
| ConfigLessonController | /api-operation-web/configLesson | 课时配置 |
| ConfigPercentageController | /api-operation-web/configPercentage | 比例配置 |
| LessonFeeController | /api-operation-web/lessonFee | 课时费查询 |
| LittleLessonFeeController | /api-operation-web/littleLessonFee | 小班课时费 |
| LowPriceFeeController | /api-operation-web/lowPriceFee | 低价班课时费 |
| BoutiqueCompleteRateController | /api-operation-web/boutique/completeRate | 精品完课率 |
| BoutiqueConsumerDetailController | /api-operation-web/boutique/consumerDetail | 精品消费明细 |
| BoutiqueConsumeTargetController | /api-operation-web/boutique/consumeTarget | 精品消费目标 |
| BoutiqueSaleController | /api-operation-web/boutique/sale | 精品销售数据 |
| SalaryConfigController | /api-operation-web/salary/config | 薪资配置 |
| DashboardController | /api-operation-web/dashboard | 数据看板 |
| SignCommissionQueryController | /api-operation-web/sign/commission | 签单提成查询 |
| TeacherLessonFeeRuleController | /api-operation-web/teacherLessonFeeRule | 教师课时费规则 |

---

### WithdrawController

> 类路径：`/v1/withdraw`（提现管理）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/v1/withdraw/... | 提现申请和查询 |

---

### AllinWithdrawController

> 类路径：`/allinWithdraw`（通联提现）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/allinWithdraw/... | 通联提现操作 |

---

### MarketingActivityController / CheckInActivityController / TeamInstanceController

> 类路径：`/marketing/...`（营销活动）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/marketing/activity/... | 营销活动管理 |
| POST | /api-operation-web/marketing/checkIn/... | 打卡活动管理 |
| POST | /api-operation-web/marketing/team/... | 组队活动管理 |

---

### BoardGameAdminController

> 类路径：`/marketing/boardgame`（棋盘游戏活动）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/marketing/boardgame/... | 棋盘游戏活动管理 |

---

### MarketingAccountController

> 类路径：`/v1/marketingAccount`（营销账户）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/v1/marketingAccount/... | 营销账户流水查询 |

---

### PackageController

> 类路径：`/package`（套餐管理）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/package/... | 套餐查询和状态管理 |

---

### GoodsCombinationController

> 类路径：`/goodsCombination`（商品组合）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/goodsCombination/... | 商品组合查询 |

---

### ShareController

> 类路径：`/share`（分享）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/share/... | 分享配置管理 |

---

### SteadyController

> 类路径：`/steady`（稳定服务）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/steady/... | 稳定服务查询 |

---

### RiskController

> 类路径：`/v1/risk`（风控）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/v1/risk/... | 风控规则管理 |

---

### GlobalController

> 类路径：`/v1/global`（全局配置）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api-operation-web/v1/global/... | 全局配置查询 |

---

### OnlineArticleController / OnlineCategoryController / OnlineFormController / OnlineMaterialUseController

> 类路径：`/intelligentMaterial/...`（智能素材）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/intelligentMaterial/article/... | 文章管理 |
| POST | /api-operation-web/intelligentMaterial/category/... | 分类管理 |
| POST | /api-operation-web/intelligentMaterial/form/... | 表单管理 |
| POST | /api-operation-web/intelligentMaterial/materialUse/... | 素材使用记录 |

---

### WxMiniMessageController

> 类路径：`/wx/mini`（微信小程序消息）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/wx/mini/... | 微信小程序消息推送 |

---

### CustomerCouponController / CustomerOfferConfigController

> 类路径：`/customer/coupon/...`（客户优惠）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/customer/coupon/... | 客户优惠券管理 |
| POST | /api-operation-web/customer/offer/... | 客户优惠配置 |

---

### IntroduceRuleOperationController

> 类路径：`/introduce`（介绍规则）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/introduce/rule/... | 介绍规则管理 |

---

### ManagementStudentTeacherController

> 类路径：`/employee/management`（学管师查询）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/employee/management/... | 学管师员工查询 |

---

### CouponAutoIssueController

> 类路径：`/coupon/autoIssue`（优惠券自动发放）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/coupon/autoIssue/... | 自动发放规则配置 |

---

### ValueRefundController（valuerefund 模块）

> 类路径：`/valuerefund`（业绩退费）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/valuerefund/... | 业绩退费查询 |

---

### OrderCompensateController

> 类路径：`/order/compensate`（订单补偿）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/order/compensate/... | 订单补偿操作 |

---

### SeatsController

> 类路径：`/seats`（座位管理）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/seats/... | 座位查询和分配 |

---

### TlPayConfigController

> 类路径：`/tlPayConfig`（通联支付配置）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/tlPayConfig/... | 通联支付配置管理 |

---

### PromotionCustomizeController

> 类路径：`/promotionCustomize`（自定义促销）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/promotionCustomize/... | 自定义促销管理 |

---

### RatioConfigController / CounselorLevelRatioConfigController / ServiceNumberController

> 类路径：`/rank/...`（比例配置/顾问等级/服务号）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/ratioConfig/... | 比例配置管理 |
| POST | /api-operation-web/counselorLevelRatioConfig/... | 顾问等级比例配置 |
| POST | /api-operation-web/serviceNumber/... | 服务号管理 |

---

### IntroduceController / BeisenDepartmentController

> 类路径：`/user/...`（用户相关）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/introduce/... | 介绍人查询 |
| POST | /api-operation-web/beisenDepartment/... | 北森部门同步 |

---

### RewardDayController

> 类路径：`/idea/reward`（日奖励）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/idea/reward/... | 日奖励查询 |

---

### CarryoverOrderRelationController

> 类路径：`/reward/carryoverOrderRelation`（结转订单关联）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api-operation-web/reward/carryoverOrderRelation/... | 结转订单关联查询 |

---

*文档生成时间：基于源码扫描，共覆盖约 60+ 个 Controller 类，200+ 个接口。*
*详细字段说明请参考对应 pojo 类或 Swagger 文档（/swagger-ui.html）。*
