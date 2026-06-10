---
inclusion: manual
---

# API 参考文档 — service-public

> 自动扫描 `D:\GEEKprojects\public\service-public\src` 下所有 Controller 生成。
> 路径 = 类级 `@RequestMapping` + 方法级路径拼合；契约接口路径来自 `contract-public`。

---

## ConvertController

> 类路径：`/amap/h5`

### POST /amap/h5/convert
**说明：** GPS 转高德经纬度

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| location | String | 是 | GPS 坐标（经纬度字符串） |

**响应体：**
```json
{ "code": 0, "data": { "lng": "...", "lat": "..." } }
```

### POST /amap/h5/location/address
**说明：** 逆地理编码（坐标转地址）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| location | String | 是 | 高德坐标 |

**响应体：**
```json
{ "code": 0, "data": { "address": "...", ... } }
```

### POST /amap/h5/location/driving
**说明：** 路径规划 - 驾车

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| origin | String | 是 | 出发地坐标 |
| destination | String | 是 | 目的地坐标 |

**响应体：**
```json
{ "code": 0, "data": { "route": { ... } } }
```

### POST /amap/h5/location/transit
**说明：** 路径规划 - 公交

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| origin | String | 是 | 出发地坐标 |
| destination | String | 是 | 目的地坐标 |

**响应体：**
```json
{ "code": 0, "data": { "route": { ... } } }
```

### POST /amap/h5/location/bicycling
**说明：** 路径规划 - 骑行

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| origin | String | 是 | 出发地坐标 |
| destination | String | 是 | 目的地坐标 |

**响应体：**
```json
{ "code": 0, "data": { "route": { ... } } }
```

---

## GisController

> 类路径：`/amap/gis`

### POST /amap/gis/search
**说明：** 位置搜索（GIS 地理信息搜索）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keywords | String | 是 | 搜索关键词 |
| city | String | 否 | 城市限制 |
| location | String | 否 | 中心点坐标 |
| radius | Integer | 否 | 搜索半径（米） |

**响应体：**
```json
{ "code": 0, "data": [ { "name": "...", "location": "...", "address": "..." } ] }
```

---

## AppNoticeController

> 类路径：`/app`（使用 `@ResultWrapperRestController`）

### GET /app/notice/belong/student
**说明：** 家长 APP - 查询接收者某类消息（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| belongId | String | 是 | 消息归属 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /app/notice/countUnread
**说明：** 未读消息条数

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 否 | 学生 ID |
| belongId | String | 否 | 消息归属 ID |
| noticeTypeId | String | 否 | 消息类型 ID |

**响应体：**
```json
{ "code": 0, "data": 5 }
```

### POST /app/notice/readNotice
**说明：** 消息设置为已读

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 否 | 学生 ID |
| belongId | String | 否 | 消息归属 ID |
| noticeTypeId | String | 否 | 消息类型 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /app/notice/belong/student/type
**说明：** 家长 APP - 查询接收者消息类别（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "belongId": "...", "name": "..." } ] }
```

### POST /app/file/avatar
**说明：** 家长 APP - 头像上传（Base64）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64str | String | 是 | 图片 Base64 字符串 |
| studentId | String | 否 | 学生 ID（用于文件命名） |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/avatar/xxx.png" }
```

---

## BannerController

> 类路径：`/banner`

### POST /banner/addBanner
**说明：** 新增 Banner

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | String | 否 | Banner 类型 |
| position | String | 否 | 展示位置 |
| imgUrl | String | 否 | 图片地址 |
| linkUrl | String | 否 | 跳转链接 |

**响应体：**
```json
{ "code": 0, "msg": "新增Banner成功" }
```

### GET /banner/getBanner
**说明：** 获取 Banner 列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | String | 否 | Banner 类型 |
| position | String | 否 | 展示位置 |

**响应体：**
```json
{ "code": 0, "data": [ { "type": "...", "imgUrl": "...", "linkUrl": "..." } ] }
```

---

## BaseParamController

> 类路径：`/baseParam`

### POST /baseParam/queryAdministrativeArea
**说明：** 查询行政区域

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| parentId | Long | 否 | 父级区域 ID |
| parentIds | List\<Long\> | 否 | 批量父级区域 ID（优先） |
| level | Integer | 否 | 区域层级 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "北京市", "parentId": 0 } ] }
```

### GET /baseParam/queryAreaTree
**说明：** 查询区域树

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | Short | 是 | 区域类型 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "...", "children": [...] } ] }
```

---

## CustomHeaderController

> 类路径：`/customHeader`

### POST /customHeader/save
**说明：** 保存自定义表头配置（从登录上下文取 employeeId）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| usePosition | String | 是 | 使用位置枚举值 |
| headers | List\<String\> | 否 | 表头字段列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /customHeader/query
**说明：** 查询自定义表头配置

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| usePosition | UsePositionEnum | 是 | 使用位置枚举 |

**响应体：**
```json
{ "code": 0, "data": { "usePosition": "...", "headers": [...] } }
```

---

## EnumController

> 类路径：`/enum`（来自 `IEnumApi`）

### GET /enum/section-grade-tree
**说明：** 获取学段年级树

**入参：** 无

**响应体：**
```json
{
  "code": 0,
  "data": [
    {
      "key": "PRIMARY",
      "title": "小学",
      "children": [
        { "key": "GRADE_1", "title": "一年级" }
      ]
    }
  ]
}
```

---

## ExportController

> 类路径：`/export`（来自 `IPublicExportUrlApi`）

### GET /export/queryUrl
**说明：** 查询导出文件下载 URL

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 导出记录 ID |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/export/xxx.xlsx" }
```

---

## FinanceTargetPlanController

> 类路径：`/finance/targets`

### POST /finance/targets/add
**说明：** 新增财务目标方案

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 方案名称 |
| year | Integer | 是 | 年份 |
| remark | String | 否 | 备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/targets/update
**说明：** 更新财务目标方案

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 方案 ID |
| name | String | 是 | 方案名称 |
| year | Integer | 是 | 年份 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /finance/targets/del
**说明：** 删除财务目标方案

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| financeTargetPlanId | Long | 是 | 方案 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /finance/targets/queryAll
**说明：** 查询所有财务目标方案列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### GET /finance/targets/setDefault
**说明：** 设置默认财务目标方案

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 方案 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/targets/updateOrderNums
**说明：** 编辑目标方案排序

**入参（RequestBody）：** `List<FinanceTargetPlan>`
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 方案 ID |
| orderNum | Integer | 是 | 排序号 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/targets/add/detail
**说明：** 新增目标方案明细

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| financeTargetPlanId | Long | 是 | 方案 ID |
| month | Integer | 是 | 月份 |
| targetAmount | BigDecimal | 是 | 目标金额 |
| areaId | Long | 否 | 区域 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/targets/update/detail
**说明：** 更新目标方案明细

**入参（RequestBody）：** 同 `add/detail`，需含 `id`

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /finance/targets/del/detail
**说明：** 删除目标方案明细

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| financeTargetPlanDetailId | Long | 是 | 明细 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/targets/query/detail
**说明：** 分页查询目标方案明细

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| financeTargetPlanId | Long | 是 | 方案 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /finance/targets/export/detail
**说明：** 导出目标方案明细（返回导出任务 URL）

**入参（RequestBody）：** 同 `query/detail`

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/export/xxx.xlsx" }
```

### POST /finance/targets/import/downModel
**说明：** 下载目标方案明细导入模板（直接输出文件流）

**入参：** 无

**响应体：** Excel 文件流

### POST /finance/targets/import/uploadModel
**说明：** 导入目标方案明细模板

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件 |
| financeTargetPlanId | Long | 是 | 方案 ID |

**响应体：**
```json
{ "code": 0, "data": { "validList": [...], "invalidList": [...] } }
```

---

## ForbidRecommitController

> 类路径：`/check-recommit`

### GET /check-recommit/getTicket
**说明：** 获取防重复提交 Ticket

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": "temp-ticket" }
```

---

## JstAppPublicController

> 类路径：`/jst-app`

### POST /jst-app/file/base64
**说明：** Base64 上传文件

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64str | String | 是 | 文件 Base64 字符串 |
| fileName | String | 否 | 文件名 |
| fileType | String | 否 | 文件类型 |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/xxx.png" }
```

### POST /jst-app/file/avatar
**说明：** 上传员工头像（Base64）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64str | String | 是 | 图片 Base64 字符串 |
| studentId | String | 否 | 员工/学生 ID（用于文件命名） |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/avatar/xxx.png" }
```

### POST /jst-app/upload/attendance/img
**说明：** 上传补点名凭证图片

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| img | MultipartFile | 是 | 图片文件 |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/attendance/xxx.png" }
```

---

## MessageController

> 类路径：`/message`

### GET/POST /message/queryIsRead
**说明：** 查询版本消息是否已读（`@RequestMapping` 不限方法）

**入参（Query/Form）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| version | String | 是 | 版本号 |

**响应体：**
```json
{ "code": 0, "data": true }
```

### GET/POST /message/writeAlready
**说明：** 写入版本消息已读状态

**入参（Query/Form）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| version | String | 是 | 版本号 |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

## SchoolAddressFeedbackController

> 类路径：无类级前缀（来自 `IPublicSchoolAddressApi`）

### POST /school/address/feedback/add
**说明：** 提交学校地址反馈

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| schoolId | Long | 是 | 公立校 ID |
| address | String | 否 | 反馈地址 |
| remark | String | 否 | 备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /school/address/feedback/reminder
**说明：** 查询员工待提醒的地址反馈列表

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| reminderStatus | Integer | 是 | 提醒状态 |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /school/address/feedback/show
**说明：** 查看某员工对某学校的地址反馈详情

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| schoolId | Long | 是 | 公立校 ID |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "schoolId": 1, "address": "...", "status": 1 } }
```

### POST /school/address/feedback/update
**说明：** 修改学校地址反馈信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| schoolId | Long | 是 | 公立校 ID |
| address | String | 否 | 新地址 |
| remark | String | 否 | 备注 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /school/address/feedback/bulk-update
**说明：** 批量修改反馈状态

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolIds | List\<Long\> | 是 | 公立校 ID 列表 |
| reminderStatuses | List\<Integer\> | 是 | 目标状态列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /school/address/feedback/count
**说明：** 查询反馈条数

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolIds | List\<Long\> | 是 | 公立校 ID 列表 |
| reminderStatuses | List\<Integer\> | 是 | 状态列表 |

**响应体：**
```json
{ "code": 0, "data": 10 }
```

### POST /school/address/feedback/query-status
**说明：** 根据状态分页查询反馈信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| reminderStatuses | List\<Integer\> | 是 | 状态列表 |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

---

## SchoolsController

> 类路径：`/schools`（来自 `IPublicSchoolApi`）

### POST /schools/add
**说明：** 新增学校信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 学校名称 |
| areaId | Long | 是 | 区域 ID |
| address | String | 否 | 学校地址 |
| lng | String | 否 | 经度 |
| lat | String | 否 | 纬度 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /schools/edit
**说明：** 编辑学校信息

**入参（RequestBody）：** 同 `add`，需含 `id`

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /schools/queryAll
**说明：** 分页查询学校列表（含极客就读学生统计）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 学校名称（模糊） |
| areaId | Long | 否 | 区域 ID |
| status | Short | 否 | 状态 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /schools/queryGrade
**说明：** 根据公立校 ID 列表查询年级信息

**入参（RequestBody）：** `List<Long>`（公立校 ID 列表）

**响应体：**
```json
{ "code": 0, "data": { "12345": [ { "gradeId": 1, "gradeName": "一年级" } ] } }
```

### POST /schools/querySchoolsBySchoolAreas
**说明：** 根据区域查询学校信息

**入参（RequestBody）：** `Long[]`（区域 ID 数组）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /schools/querySchools
**说明：** 查询学校信息 v1（支持分页、名称、目标等级筛选）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreas | Long[] | 是 | 区域 ID 数组 |
| schoolName | String | 否 | 学校名称（模糊） |
| targetSchoolLevels | Integer[] | 否 | 目标学校等级 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /schools/export
**说明：** 导出学校信息（返回导出任务 ID）

**入参（RequestBody）：** 同 `queryAll`

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

### GET /schools/detail/id
**说明：** 获取学校详情

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学校 ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "...", "address": "...", "grades": [...] } }
```

### POST /schools/updateStatus
**说明：** 更新学校状态

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学校 ID |
| status | Short | 是 | 状态（1启用/0禁用） |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /schools/queryCanUse
**说明：** 就读学校名查询（可用学校分页）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 学校名称（模糊） |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /schools/grades/update
**说明：** 批量更新学校年级信息

**入参（RequestBody）：** `List<SchoolsGradeIn>`
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 学校 ID |
| gradeId | Long | 是 | 年级 ID |
| count | Integer | 否 | 班级数量 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /schools/grades
**说明：** 查询学校年级信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 学校 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "gradeId": 1, "gradeName": "一年级", "count": 5 } ] }
```

### GET /schools/grades/export
**说明：** 导出学校年级信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 学校 ID |

**响应体：**
```json
{ "code": 0, "data": 12345 }
```

### POST /schools/query/point/radius
**说明：** 查询指定地点指定范围内的公立校

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lng | String | 是 | 中心点经度 |
| lat | String | 是 | 中心点纬度 |
| radius | Integer | 是 | 半径（米） |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

---

## SystemSettingController

> 类路径：`/systemSetting`

### GET/POST /systemSetting/getByType
**说明：** 根据类型获取系统设置（`@RequestMapping` 不限方法）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| types | String[] | 否 | 设置类型数组 |

**响应体：**
```json
{ "code": 0, "data": [ { "type": "...", "value": "..." } ] }
```

### POST /systemSetting/page-types
**说明：** 根据类型分页获取系统设置

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| types | List\<String\> | 否 | 设置类型列表 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

---

## TargetPlanController

> 类路径：`/targets`

### GET /targets
**说明：** 查询招生目标方案列表

**入参（Query）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| year | Integer | 否 | 年份 |
| status | Integer | 否 | 状态 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "...", "isDefault": true } ] }
```

### GET /targets/getTerm
**说明：** 获取目标期段列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "termId": 1, "termName": "2024春季" } ] }
```

### GET /targets/{targetId}
**说明：** 查询目标方案详情（分页）

**入参（PathVariable + Query）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| targetId | Long | 是 | 方案 ID（路径参数） |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### PATCH /targets/{targetId}
**说明：** 修改目标方案

**入参（PathVariable + RequestBody）：**
| 参数/字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| targetId | Long | 是 | 方案 ID（路径参数） |
| name | String | 否 | 方案名称 |
| year | Integer | 否 | 年份 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### PATCH /targets/setDef/{targetId}
**说明：** 设置默认目标方案

**入参（PathVariable）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| targetId | Long | 是 | 方案 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /targets
**说明：** 新增目标方案

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 方案名称 |
| year | Integer | 是 | 年份 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### DELETE /targets/{targetId}
**说明：** 删除目标方案

**入参（PathVariable）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| targetId | Long | 是 | 方案 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /targets/updateOrderNums
**说明：** 编辑目标方案排序

**入参（RequestBody）：** `List<TargetPlanIn>`
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 方案 ID |
| orderNum | Integer | 是 | 排序号 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /targets/allTarget
**说明：** 获取全部目标方案（来自 `IPublicTargetPlanApi`）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "...", "year": 2024 } ] }
```

### GET /targets/defTarget
**说明：** 获取默认目标方案（来自 `IPublicTargetPlanApi`）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "...", "isDefault": true } }
```

---

## WindowPeriodController

> 类路径：`/window/period`

### POST /window/period/query
**说明：** 查询窗口期计划列表

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| year | Integer | 否 | 年份 |
| status | Integer | 否 | 状态 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "startDate": "...", "endDate": "..." } ] }
```

### POST /window/period/add
**说明：** 新增窗口期计划

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| startDate | String | 是 | 开始日期 |
| endDate | String | 是 | 结束日期 |
| name | String | 否 | 计划名称 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /window/period/update
**说明：** 更新窗口期计划

**入参（RequestBody）：** 同 `add`，需含 `id`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## CosCompressController

> 类路径：`/cos/compress`

### POST /cos/compress/file
**说明：** 选择文件打包成压缩包（异步任务）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| fileUrls | List\<String\> | 是 | 待打包的文件 URL 列表 |
| zipName | String | 否 | 压缩包名称 |

**响应体：**
```json
{ "code": 0, "data": "task-uuid-xxx" }
```

### GET /cos/compress/query
**说明：** 查询打包任务执行状态

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taskId | String | 是 | 任务 ID |

**响应体：**
```json
{ "code": 0, "data": { "taskId": "...", "status": "DONE", "downloadUrl": "..." } }
```

---

## CosStorageUploadController

> 类路径：`/cos/path`

### POST /cos/path/query
**说明：** 分页查询 COS 存储路径配置

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appName | String | 否 | 应用名称 |
| bucketName | String | 否 | 桶名称 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /cos/path/query-bucket-info
**说明：** 前端直传 - 获取临时密钥和桶路径

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appName | String | 是 | 应用名称 |
| path | String | 否 | 上传路径前缀 |

**响应体：**
```json
{ "code": 0, "data": "{\"credentials\":{...},\"bucket\":\"...\",\"region\":\"...\"}" }
```

### GET /cos/path/generate-pre-signed-url
**说明：** 生成预签名 URL

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| url | String | 是 | 原始 COS 文件 URL |
| expirationTime | Long | 否 | 过期时间（毫秒，默认 3600000） |

**响应体：**
```json
{ "code": 0, "data": "https://xxx.cos.ap-guangzhou.myqcloud.com/xxx?sign=..." }
```

### POST /cos/path/delete
**说明：** 删除 COS 存储路径配置

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 配置 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /cos/path/add
**说明：** 添加 COS 存储路径配置

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appName | String | 是 | 应用名称 |
| bucketName | String | 是 | 桶名称 |
| path | String | 是 | 存储路径 |
| region | String | 否 | 地域 |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "appName": "...", "path": "..." } }
```

### POST /cos/path/update
**说明：** 编辑 COS 存储路径配置

**入参（RequestBody）：** 同 `add`，需含 `id`

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /cos/path/query-buckets-by-appname
**说明：** 查询应用下的存储桶列表

**入参（RequestBody）：** `List<String>`（应用名称列表）

**响应体：**
```json
{ "code": 0, "data": [ { "appName": "...", "bucketName": "...", "domain": "..." } ] }
```

---

## DingTalkNoticeController

> 类路径：`/ding-talk/notice`（来自 `IDingTalkNoticeApi`）

### POST /ding-talk/notice/work-notice
**说明：** 发送钉钉工作通知（asyncsend_v2）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeIdList | List\<Long\> | 是 | 本系统员工 ID 列表 |
| msgType | String | 是 | 消息类型（text/markdown/link 等） |
| content | String | 是 | 消息内容 |
| title | String | 否 | 消息标题（markdown/link 类型需要） |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /ding-talk/notice/bot-ding
**说明：** 企业机器人发送 DING 提醒

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeIdList | List\<Long\> | 是 | 员工 ID 列表 |
| robotCode | String | 是 | 机器人 Code |
| remindType | Integer | 是 | 提醒类型 |
| content | String | 是 | 内容 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /ding-talk/notice/bot-private
**说明：** 企业机器人批量发送单聊消息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeIdList | List\<Long\> | 是 | 员工 ID 列表 |
| robotCode | String | 是 | 机器人 Code |
| msgKey | String | 是 | 消息模板 key（sampleText/sampleMarkdown/sampleLink） |
| msgParam | Object | 是 | 消息参数（根据 msgKey 不同结构不同） |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /ding-talk/notice/bot-public
**说明：** 自定义机器人 Webhook 发送群消息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| webhookToken | String | 是 | 群机器人 access_token |
| msgtype | String | 是 | 消息类型（text/markdown） |
| content | String | 是 | 消息内容 |
| atUserIds | List\<String\> | 否 | @的用户 ID 列表 |
| isAtAll | Boolean | 否 | 是否 @所有人 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## TaskController（钉钉待办）

> 类路径：`/ding-talk/task`（来自 `ITaskApi`）

### POST /ding-talk/task/create
**说明：** 创建钉钉待办任务

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| subject | String | 是 | 任务标题 |
| creatorId | Long | 是 | 创建人员工 ID |
| executorIds | List\<Long\> | 是 | 执行人员工 ID 列表 |
| dueTime | Long | 否 | 截止时间（毫秒时间戳） |
| description | String | 否 | 任务描述 |

**响应体：**
```json
{ "code": 0, "data": { "taskId": "...", "dingTaskId": "..." } }
```

### POST /ding-talk/task/update
**说明：** 更新钉钉待办任务

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taskId | String | 是 | 任务 ID |
| subject | String | 否 | 任务标题 |
| dueTime | Long | 否 | 截止时间 |
| isDone | Boolean | 否 | 是否完成 |

**响应体：**
```json
{ "code": 0, "data": [12345] }
```

### POST /ding-talk/task/executor-update
**说明：** 更新待办执行者状态

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taskId | String | 是 | 任务 ID |
| executorIds | List\<Long\> | 是 | 执行人员工 ID 列表 |
| isDone | Boolean | 是 | 是否完成 |

**响应体：**
```json
{ "code": 0, "data": [12345] }
```

---

## ExportTaskController

> 类路径：`/exportTask`

### POST /exportTask/queryExportTask
**说明：** 分页查询导出任务列表

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| operatorId | Long | 否 | 操作人 ID |
| status | Integer | 否 | 任务状态 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "taskId": 1, "status": "DONE", "downloadUrl": "..." } ], "total": 0 } }
```

### GET /exportTask/download
**说明：** 下载导出文件（返回下载地址）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taskId | Long | 是 | 任务 ID |
| operatorId | Long | 否 | 操作人 ID（不传则取登录用户） |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/export/xxx.xlsx" }
```

---

## GosNoticeController

> 类路径：`/api/notice`

### GET /api/notice/noticeStat
**说明：** 线上商店 - 消息聚合统计

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "templateId": 1, "unreadCount": 5, "name": "团队消息" } ] }
```

### GET /api/notice/listNotices
**说明：** 线上商店 - 消息列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生 ID |
| templateId | Long | 是 | 消息类型模板 ID（1:团队消息, 2:订单消息） |
| pageNum | Integer | 否 | 页码（默认 1） |
| pageSize | Integer | 否 | 每页条数（默认 10） |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "title": "...", "content": "...", "createTime": "..." } ], "total": 0 } }
```

---

## LkeController

> 类路径：`/lke`

### POST /lke/get-ws-token
**说明：** 获取 WebSocket Token（大模型知识库引擎）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appId | String | 是 | 应用 ID |
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": { "token": "...", "expireTime": 1234567890 } }
```

### POST /lke/get-doc-preview
**说明：** 获取文档预览信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| docId | String | 是 | 文档 ID |
| appId | String | 是 | 应用 ID |

**响应体：**
```json
{ "code": 0, "data": { "previewUrl": "...", "docName": "..." } }
```

### POST /lke/describe-refer
**说明：** 获取引用详情列表

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| referIds | List\<String\> | 是 | 引用 ID 列表 |
| appId | String | 是 | 应用 ID |

**响应体：**
```json
{ "code": 0, "data": { "refers": [ { "referId": "...", "content": "..." } ] } }
```

### POST /lke/get-session-id
**说明：** 根据工号获取最新 sessionId

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| appId | String | 是 | 应用 ID |

**响应体：**
```json
{ "code": 0, "data": { "sessionId": "..." } }
```

### POST /lke/create-session-id
**说明：** 根据工号创建新 sessionId

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| appId | String | 是 | 应用 ID |

**响应体：**
```json
{ "code": 0, "data": { "sessionId": "..." } }
```

---

## NoticeController

> 类路径：无类级前缀（使用 `@ResultWrapperRestController`）

### POST /notice/noticeTypeId
**说明：** 发送通知（新版，通过 RequestParam 传 noticeTypeId）

**入参（RequestParam + RequestBody）：**
| 参数/字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| noticeTypeId | String | 是 | 消息类型 ID（RequestParam） |
| （RequestBody） | Map | 是 | 消息参数 Map（含接收者等业务字段） |

**响应体：** 无返回值（void）

### GET /notice/student/noticeType
**说明：** 通过类别获取消息（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| noticeTypeId | String | 是 | 消息类型 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### POST /notice/student
**说明：** 通过接收者 ID 获取消息（新版）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### GET /notice/change/status
**说明：** 修改消息已读状态

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 消息 ID |
| hasRead | Boolean | 否 | 是否已读（默认 true） |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /notice/unReadNum
**说明：** 获取当前登录用户未读消息数

**入参：** 无（从登录上下文取 employeeId）

**响应体：**
```json
{ "code": 0, "data": 5 }
```

### GET /notice/student/noticeType/count
**说明：** 获取某人某类消息数量（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| noticeTypeId | String | 是 | 消息类型 ID |

**响应体：**
```json
{ "total": 10, "unread": 3 }
```

### GET /notice/belong/student/type
**说明：** 查询接收者消息类别（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |

**响应体：**
```json
[ { "belongId": "...", "name": "..." } ]
```

### GET /notice/belong/student
**说明：** 查询接收者某类消息（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| belongId | String | 是 | 消息归属 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 0 } }
```

### GET /notice/student/noticeId
**说明：** 获取消息详情（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | String | 是 | 学生 ID |
| noticeId | String | 是 | 消息 ID |

**响应体：**
```json
{ "id": "...", "title": "...", "content": "...", "createTime": "..." }
```

### POST /notices/reject
**说明：** 拒收某类消息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| typeId | Long | 是 | 消息类型 ID |
| startTime | String | 否 | 拒收开始时间 |
| endTime | String | 否 | 拒收结束时间 |

**响应体：** 无返回值（void）

### GET /notices/reject
**说明：** 获取当前用户拒收规则列表

**入参：** 无（从登录上下文取 employeeId）

**响应体：**
```json
[1, 2, 3]
```

---

## CosUploadController

> 类路径：`/cos`

### GET /cos/getCredential
**说明：** 获取 COS 上传临时凭证

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 上传类型 code |
| ci | Boolean | 否 | 是否使用 CI（数据万象）凭证 |

**响应体：**
```json
{ "code": 0, "data": "{\"credentials\":{\"tmpSecretId\":\"...\",\"tmpSecretKey\":\"...\",\"sessionToken\":\"...\"},\"expiredTime\":1234567890}" }
```

---

## SrcUploadController

> 类路径：`/src`

### POST /src/recordSrcInfo
**说明：** 录入资源信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| srcName | String | 是 | 资源名称 |
| srcUrl | String | 是 | 资源 URL |
| srcType | String | 否 | 资源类型 |
| size | Long | 否 | 文件大小（字节） |

**响应体：**
```json
{ "code": 0, "data": { "srcId": 1, "srcUrl": "..." } }
```

### POST /src/updateSrcInfo
**说明：** 更新资源信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| srcId | Long | 是 | 资源 ID |
| srcName | String | 否 | 资源名称 |
| srcUrl | String | 否 | 资源 URL |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /src/getSrcInfo
**说明：** 获取资源信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| srcId | Long | 是 | 资源 ID |

**响应体：**
```json
{ "code": 0, "data": { "srcId": 1, "srcName": "...", "srcUrl": "...", "srcType": "..." } }
```

---

## UploadController

> 类路径：`/upload`

### POST /upload/file
**说明：** 一般文件上传（multipart）

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 否 | 上传文件 |
| storageName | String | 否 | 存储名称 |
| bucketName | String | 否 | 桶名称 |
| path | String | 否 | 存储路径 |
| userId | Integer | 否 | 用户 ID |
| editorName | String | 否 | 编辑器名称（传 "editor" 时返回 link 格式） |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/xxx.png" }
```
（editorName=editor 时返回 `{"link":"https://..."}` 格式）

### POST /upload/file/avatar
**说明：** 头像上传（Base64，疑似废弃）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64str | String | 是 | 图片 Base64 字符串 |
| studentId | String | 否 | 学生/员工 ID |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/avatar/xxx.png" }
```

### POST /upload/file/base64
**说明：** Base64 上传文件

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64str | String | 是 | 文件 Base64 字符串 |
| fileName | String | 否 | 文件名 |

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/xxx.png" }
```

### POST /upload/file/base64Multiple
**说明：** 多个 Base64 文件上传

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| base64List | List\<String\> | 是 | Base64 字符串列表 |

**响应体：**
```json
{ "code": 0, "data": ["https://cdn.xxx.com/1.png", "https://cdn.xxx.com/2.png"] }
```

### POST /upload/courseware/file
**说明：** 课件库文件上传

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | 课件文件 |

**响应体：**
```json
{ "code": 0, "data": { "url": "...", "fileId": "..." } }
```

### POST /upload/question/file
**说明：** 题目视频文件上传

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | 视频文件 |

**响应体：**
```json
{ "code": 0, "data": { "url": "...", "fileId": "..." } }
```

### POST /upload/richEditor/file
**说明：** 富文本编辑器图片上传

**入参（multipart/form-data）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （文件字段） | MultipartFile | 是 | 图片文件（字段名不固定） |
| responseType | String | 否 | 响应格式类型 |

**响应体：**
```json
{ "uploaded": 1, "url": "https://cdn.xxx.com/xxx.png" }
```

---

## VodUploadController

> 类路径：`/vod`

### GET /vod/signature
**说明：** 获取腾讯云点播视频上传签名

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": "签名字符串..." }
```

---

## PushMessageController

> 类路径：`/private/message/push`（来自 `PushMessageApi`）

### POST /private/message/push/push-message-async
**说明：** 异步推送消息（消息入库后立即返回，后台异步发送）

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | Long | 否 | 用户 ID（不传则从请求头取） |
| receiverIds | List\<Long\> | 是 | 接收人 ID 列表 |
| msgType | String | 是 | 消息类型 |
| content | String | 是 | 消息内容 |
| title | String | 否 | 消息标题 |
| bizId | String | 否 | 业务 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /private/message/push/push-message-sync
**说明：** 同步推送消息（调用第三方接口后返回）

**入参（RequestBody）：** 同 `push-message-async`

**响应体：**
```json
{
  "code": 0,
  "data": {
    "recordId": 1,
    "status": "SUCCESS",
    "msgType": "...",
    "receiverIds": [...]
  }
}
```

---

## WxMiniMessageController

> 类路径：`/private/message/wx-mini`（来自 `WxMiniMessageApi`）

### POST /private/message/wx-mini/receive
**说明：** 接收微信小程序消息回调并入库

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| openId | String | 是 | 微信用户 openId |
| templateId | String | 是 | 消息模板 ID |
| content | String | 否 | 消息内容 |
| bizId | String | 否 | 业务 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## 附录：通用响应结构

所有接口统一返回 `Result<T>` 包装：

```json
{
  "code": 0,        // 0 表示成功，非 0 表示失败
  "msg": "success", // 提示信息
  "data": {}        // 业务数据，类型因接口而异
}
```

分页接口的 `data` 结构：

```json
{
  "list": [],    // 数据列表
  "total": 0,   // 总条数
  "pageNum": 1, // 当前页
  "pageSize": 10 // 每页条数
}
```
