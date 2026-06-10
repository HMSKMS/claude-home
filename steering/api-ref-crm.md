---
inclusion: manual
---

# CRM Service API 接口参考文档

> 自动扫描生成，源码路径：`D:\GEEKprojects\crm\service-crm\src\main\java`
> 响应体统一格式：`{ "code": 0, "data": <具体类型>, "msg": "success" }`

---

## LostBackClueController（流失返报线索）

### POST /back-clue/distribute-clues
**入参（RequestBody）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| belong | String | 归属类型：PERSON/PUBLIC |
| clueIds | List\<Long\> | 线索ID列表 |
| employeeId | Long | 员工ID（分配到个人时必填） |
| employeeName | String | 员工姓名 |
| schoolAreaId | Long | 校区ID |

**响应体：** `{ "code": 0, "data": null }`

### POST /back-clue/get-clues
**入参（RequestBody）：** `LostBackClueQueryIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0, "pageNum": 1, "pageSize": 10 } }`

### POST /back-clue/top-count
**入参（RequestBody）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| startTime | String | 开始时间 |
| endTime | String | 结束时间 |
| schoolAreaIds | List\<Long\> | 校区ID列表 |

**响应体：** `{ "code": 0, "data": { /* ClueCountViewTotalViewOut 饼图统计数据 */ } }`

### POST /back-clue/clue-statistics
**入参（RequestBody）：** `BackClueStatisticsIn`（统计查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* BackClueStatistics */ ], "total": 0 } }`

### POST /back-clue/export/clue-school-following
**入参（RequestBody）：** `LostBackClueQueryIn`（查询条件）

**响应体：** `{ "code": 0, "data": 123456 }` （导出任务ID/文件URL）

### POST /back-clue/export/clue-school-unassigned
**入参（RequestBody）：** `LostBackClueQueryIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /back-clue/export/clue-school-has-transformed
**入参（RequestBody）：** `LostBackClueQueryIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /back-clue/export/clue-personal-following
**入参（RequestBody）：** `LostBackClueQueryIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /back-clue/export/clue-personal-has-transformed
**入参（RequestBody）：** `LostBackClueQueryIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### GET /back-clue/create-clues
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份 |
| term | Integer | 学期 |

**响应体：** `{ "code": 0, "data": null }`

---

## LostCommunicateRecordController（流失沟通记录）

### POST /lost-communicate-record/save
**入参（RequestBody）：** `LostCommunicateRecordSaveIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| content | String | 沟通内容 |
| communicateType | String | 沟通类型 |
| （其他字段由系统自动填充：operatorId/operator/operatorPhone） | - | - |

**响应体：** `{ "code": 0, "data": null }`

### POST /lost-communicate-record/get-records
**入参（RequestBody）：** `LostCommunicateRecordQueryIn`（分页查询条件，studentId 必填）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

---

## QueryParamsController（查询条件辅助）

### POST /back-clue/params/query-last-clue-employees
**入参（RequestBody）：** `LostBackClueQueryIn`（查询条件）

**响应体：** `{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }`

### POST /back-clue/params/query-has-transformed-employees
**入参（RequestBody）：** `LostBackClueQueryIn`

**响应体：** `{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }`

---

## BenchmarkAwardController（运营标杆奖）

### POST /benchmarkAward/create
**入参（RequestBody）：** `BenchmarkAward`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| score | Integer | 评分 |
| （其他评分记录字段） | - | - |

**响应体：** `{ "code": 0, "data": "新增成功" }`

### GET /benchmarkAward/list
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID（必填） |

**响应体：** `{ "code": 0, "data": [ /* BenchmarkAward列表 */ ] }`

---

## CommunicateRecordController（沟通记录）
> 类级路径：`/communicate/record`

### POST /communicate/record/
**说明：** 新增沟通记录（极运营端）

**入参（RequestBody）：** `CommunicateRecordIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| classId | Long | 班级ID |
| communicateTypeCode | String | 沟通类型编码 |
| content | String | 沟通内容 |
| classIds | List\<Long\> | 班级ID列表 |

**响应体：** `{ "code": 0, "data": null }`

### PUT /communicate/record/
**说明：** 极运营端编辑沟通记录

**入参（RequestBody）：** `CommunicateRecordIn`（同上，id必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /communicate/record/insertJst
**说明：** 新增沟通记录（极师通端）

**入参（RequestBody）：** `CommunicateRecordIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /communicate/record/updateJst
**说明：** 极师通端编辑沟通记录

**入参（RequestBody）：** `CommunicateRecordIn`

**响应体：** `{ "code": 0, "data": null }`

### GET /communicate/record/records/{studentId}
**说明：** 根据学生ID查找记录列表（已废弃，建议用下方接口）

**入参（PathVariable）：** `studentId` Long

**响应体：** `{ "code": 0, "data": [ /* CommunicateRecord列表 */ ] }`

### GET /communicate/record/records/studentId
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID（必填） |

**响应体：** `{ "code": 0, "data": [ /* CommunicateRecord列表 */ ] }`

### GET /communicate/record/getByStudentIdAndClassIdJst
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| classId | Long | 班级ID |

**响应体：** `{ "code": 0, "data": [ /* CommunicateRecord列表 */ ] }`

### GET /communicate/record/record/{recordId}
**说明：** 根据记录ID查找详情（已废弃）

**入参（PathVariable）：** `recordId` Long

**响应体：** `{ "code": 0, "data": { /* CommunicateRecord */ } }`

### GET /communicate/record/record/recordId
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| recordId | Long | 记录ID（必填） |

**响应体：** `{ "code": 0, "data": { /* CommunicateRecord */ } }`

### POST /communicate/record/downModel
**说明：** 下载模板

**入参（RequestBody）：** `CommunicateRecordIn`（classIds 必填，communicateTypeCode）

**响应体：** 文件流（void）

### POST /communicate/record/batchCreateCommunicateRecords
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | Excel文件 |

**响应体：** `{ "code": 0, "data": { /* 导入结果 */ } }`

### POST /communicate/record/getRecordByClass
**入参（RequestBody）：** `CommunicateQueryIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| classIds | List\<Long\> | 班级ID列表 |
| communicateType | String | 沟通类型 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页数量 |

**响应体：** `{ "code": 0, "data": { "list": [ /* ClassStudentCommunicateOut */ ], "total": 0 } }`

### POST /communicate/record/exportRecordByClass
**入参（RequestBody）：** `CommunicateQueryIn`（communicateType 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### GET /communicate/record/getStudentRecordByType
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| classId | Long | 班级ID |
| type | String | 记录类型 |

**响应体：** `{ "code": 0, "data": { /* 恳谈记录 */ } }`

### GET /communicate/record/get-student-record-by-return-id
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| returnId | Long | 退费记录ID |

**响应体：** `{ "code": 0, "data": { /* CommunicateRecord */ } }`

---

## StagingCollectionController（工作台聚合）
> 类级路径：`/staging`

### GET /staging/get/target-plans
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份（可选） |

**响应体：** `{ "code": 0, "data": [ /* TargetPlanDTO列表 */ ] }`

### POST /staging/geek/data/schoolsCommissionPersonTime
**入参（RequestBody）：** `PersonTimeCountByAreaParams`（pageNum、pageSize、区域条件）

**响应体：** `{ "code": 0, "data": null }`

### GET /staging/geek/get-areas
**响应体：** `{ "code": 0, "data": [ { "areaId": "1", "areaName": "区域名", "schoolAreaIds": [1,2] } ] }`

### POST /staging/queryDirectorReportForStageRead
**入参（RequestBody）：** `DirectorReportStageIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* DirectorReportStageOut */ ], "total": 0 } }`

### POST /staging/queryDirectorReportForStageRefund
**入参（RequestBody）：** `DirectorReportStageIn`

**响应体：** `{ "code": 0, "data": { /* 退费报告数据 */ } }`

---

## StudentTypeController（学生类型）

### GET /crm/student/type/update
**说明：** 触发更新所有学生类型（无入参）

**响应体：** `{ "code": 0, "data": null }`

### GET /crm/get-student-type
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| classId | Long | 班级ID |
| studentId | Long | 学生ID |

**响应体：** `{ "code": 0, "data": { /* 学生类型信息 */ } }`

### POST /crm/get-student-type-by-year-term
**入参（RequestBody）：** `StudentTypeIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学生ID |
| year | Integer | 年份 |
| term | Integer | 学期 |

**响应体：** `{ "code": 0, "data": { /* 学生类型 */ } }`

### GET /crm/update-students-types
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份 |
| term | Integer | 学期 |

**响应体：** `{ "code": 0, "data": { /* 更新结果 */ } }`

---

## ClueController（线索管理）
> 类级路径：`/clue`

### POST /clue/manualInputAdd
**说明：** 手动新增线索

**入参（RequestBody）：** `ClueIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentName | String | 学生姓名 |
| contactType | String | 联系方式类型（不能为TEL） |
| phone | String | 手机号 |
| schoolAreaId | Long | 校区ID |
| belong | String | 归属 |
| publicClass | String | 班级（纯数字，≤50） |
| （其他线索字段） | - | - |

**响应体：** `{ "code": 0, "data": { "id": 1, "studentName": "..." } }`

### POST /clue/uploadClues
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | Excel文件 |
| belong | ClueEnums.ClueBelongEnum | 归属类型 |
| inChargeEmployeeId | Long | 负责人ID（可选） |
| createSchoolAreaId | Long | 创建校区ID |
| city | Long | 城市（可选） |

**响应体：** `{ "code": 0, "data": { /* 导入结果 */ } }`

### POST /clue/upload-online-clues
**说明：** 线上线索导入

**入参（RequestParam）：** 同 uploadClues（createSchoolAreaId 可选）

**响应体：** `{ "code": 0, "data": { /* 导入结果 */ } }`

### POST /clue/manualInputEdit
**说明：** 编辑线索

**入参（RequestBody）：** `ClueIn`（id 必填）

**响应体：** `{ "code": 0, "data": { /* 更新后的线索详情 */ } }`

### POST /clue/queryAll
**入参（RequestBody）：** `QueryClueIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### POST /clue/getAll
**说明：** 校区新线索-全部页签

**入参（RequestBody）：** `GetClueIn`

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryClueOut */ ], "total": 0 } }`

### GET /clue/query-source-list
**说明：** 查询扁平化来源渠道（无入参）

**响应体：** `{ "code": 0, "data": [ /* StudentSourceDictOut列表 */ ] }`

### POST /clue/query-tag-info
**入参（RequestBody）：** `QueryTagIn`（clueId等）

**响应体：** `{ "code": 0, "data": { "tagKey": [ /* TagInfo列表 */ ] } }`

### DELETE /clue/delete
**入参（RequestBody）：** `List<Long>` 线索ID列表

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/remove
**入参（RequestBody）：** `RemoveClueIn`（clueId、schoolAreaId等）

**响应体：** `{ "code": 0, "data": null }`

### GET /clue/query/id
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| clueId | Long | 线索ID |
| schoolAreaId | Long | 校区ID（可选） |

**响应体：** `{ "code": 0, "data": { /* 线索详情 */ } }`

### GET /clue/transformCheck
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| clueId | Long | 线索ID |

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/distribute
**入参（RequestBody）：** `ClueDistributeIn`（clueIds、belong、employeeId等）

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/downModel
**入参（RequestBody）：** `ClueModelDownLoadIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### GET /clue/exportUploadData
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| queryKey | String | 查询Key |

**响应体：** 文件流（void）

### POST /clue/exportByStatus
**入参（RequestBody）：** `QueryClueIn`

**响应体：** `{ "code": 0, "data": "exportUrl" }`

### POST /clue/export/clue-record-model
**说明：** 导出跟进记录模板数据

**入参（RequestBody）：** `QueryClueIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /clue/exportAll
**说明：** 校区新线索-全部页签导出

**入参（RequestBody）：** `GetClueIn`

**响应体：** `{ "code": 0, "data": "exportUrl" }`

### POST /clue/person/batch/remove
**入参（RequestBody）：** `BatchRemoveClueIn`（clueIds、schoolAreaId等）

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/public/batch/remove
**入参（RequestBody）：** `BatchRemoveClueIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/online/batch/remove
**入参（RequestBody）：** `BatchRemoveClueIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/online/mine/batch/remove
**入参（RequestBody）：** `BatchRemoveClueIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/online/distribute
**入参（RequestBody）：** `OnlineClueDistributeIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/online/queryAll
**入参（RequestBody）：** `QueryOnlineClueIn`

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### POST /clue/online/exportByStatus
**入参（RequestBody）：** `QueryOnlineClueIn`

**响应体：** `{ "code": 0, "data": "exportUrl" }`

### GET /clue/execute/historical
**说明：** 历史数据处理（无入参）

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/creator/queryAll
**入参（RequestBody）：** `QueryPersonClueIn`（schoolAreas 必填）

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### POST /clue/owner/queryAll
**入参（RequestBody）：** `QueryPersonClueIn`

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### POST /clue/operator/queryAll
**入参（RequestBody）：** `QueryPersonClueIn`

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### POST /clue/online/creator/queryAll
**入参（RequestBody）：** `QueryPersonOnlineClueIn`

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### POST /clue/online/owner/queryAll
**入参（RequestBody）：** `QueryPersonOnlineClueIn`

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### POST /clue/online/operator/queryAll
**入参（RequestBody）：** `QueryPersonOnlineClueIn`

**响应体：** `{ "code": 0, "data": [ /* CluePersonDTO列表 */ ] }`

### PUT /clue/receive
**入参（RequestBody）：** `ReceiveClueIn`（clueId、schoolAreaId）

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/query-multi
**入参（RequestBody）：** `ClueQueryIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* ClueQueryOut */ ], "total": 0 } }`

### POST /clue/query-page-signup
**入参（RequestBody）：** `QueryClueIn`

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryClueOut */ ], "total": 0 } }`

### POST /clue/bind-student
**入参（RequestBody）：** `ClueBindStudentIn`（clueId、studentId等）

**响应体：** `{ "code": 0, "data": "绑定成功" }`

---

## ClueCountController（线索统计）

### POST /clue/count/person
**说明：** 统计顾问工作台内容

**入参（RequestBody）：** `ClueCountIn`（startTime、endTime、schoolAreaIds等）

**响应体：** `{ "code": 0, "data": { /* ClueCountReportTotal */ } }`

### POST /clue/count/area
**说明：** 统计中心校长/区域校长数据

**入参（RequestBody）：** `ClueCountIn`

**响应体：** `{ "code": 0, "data": { /* BackClueReportTotalOut */ } }`

---

## ClueDistributeRuleController（线索分配规则）
> 类级路径：`/clue-distribute-rule`

### POST /clue-distribute-rule/query
**入参（RequestBody）：** `ClueDistributeRuleQueryIn`（schoolAreaId、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* ClueDistributeRuleOut */ ], "total": 0 } }`

### POST /clue-distribute-rule/update
**入参（RequestBody）：** `ClueDistributeRuleUpdateIn`（规则列表）

**响应体：** `{ "code": 0, "data": null }`

---

## ClueProtectController（线索保护）
> 类级路径：`/clue/protect`

### PUT /clue/protect/school/follow-frequency/update
**入参（RequestBody）：** `ClueFollowFrequencyVo`（schoolAreaId、frequency等）

**响应体：** `{ "code": 0, "data": null }`

### PUT /clue/protect/school/protect-frequency/update
**入参（RequestBody）：** `ClueProtectionFrequencyVo`（schoolAreaId、protectionDays等）

**响应体：** `{ "code": 0, "data": null }`

### GET /clue/protect/school/follow-frequency
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| schoolAreaId | Long | 校区ID |

**响应体：** `{ "code": 0, "data": { /* SchoolAreaClueProtection */ } }`

### PUT /clue/protect/school/follow-protection/update
**入参（RequestBody）：** `ClueFollowProtectionVo`（schoolAreaId、frequency、protectionDays）

**响应体：** `{ "code": 0, "data": null }`

---

## ClueRecordController（线索操作记录）
> 类级路径：`/clue/record`

### POST /clue/record/add
**入参（RequestBody）：** `ClueOperateRecordAddIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| clueId | Long | 线索ID |
| content | String | 操作内容 |
| type | String | 操作类型 |

**响应体：** `{ "code": 0, "data": null }`

### POST /clue/record/query
**入参（RequestBody）：** `ClueOperateRecordQueryIn`（clueId、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### POST /clue/record/upload
**入参（RequestBody）：** `JSONObject`（图片等资源）

**响应体：** `{ "code": 0, "data": [ "url1", "url2" ] }`

### POST /clue/record/upload-record
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | Excel文件 |

**响应体：** `{ "code": 0, "data": { /* ValidClueRecordVo 校验结果 */ } }`

---

## DataDictController（数据字典-来源渠道）
> 类级路径：`/dict`

### POST /dict/studentSource/query
**入参（RequestBody）：** `StudentSourceDictIn`（parentId、type等）

**响应体：** `{ "code": 0, "data": [ /* 来源渠道列表 */ ] }`

### POST /dict/studentSource/queryNoAuth
**入参（RequestBody）：** `StudentSourceDictIn`

**响应体：** `{ "code": 0, "data": [ /* 来源渠道列表 */ ] }`

### POST /dict/studentSource/add
**入参（RequestBody）：** `StudentSourceDictIn`（name、type、parentId等，必填校验）

**响应体：** `{ "code": 0, "data": null }`

### POST /dict/studentSource/edit
**入参（RequestBody）：** `StudentSourceDictIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /dict/studentSource/updateStatus
**入参（RequestBody）：** `StudentSourceDictIn`（id、status）

**响应体：** `{ "code": 0, "data": null }`

### POST /dict/student-source/exchange-order
**入参（RequestBody）：** `StudentSourceExchangeOrderIn`（id1、id2）

**响应体：** `{ "code": 0, "data": "交换成功" }`

---

## RegistrationController（新生报名登记）
> 类级路径：`/registration`

### POST /registration/manualInput
**入参（RequestBody）：** `RegistrationVO`
| 字段 | 类型 | 说明 |
|------|------|------|
| studentName | String | 学生姓名 |
| phone | String | 手机号 |
| schoolAreaId | Long | 校区ID |
| （其他报名字段） | - | - |

**响应体：** `{ "code": 0, "data": null }`

---

## CustomerController（客户管理）
> 类级路径：`/customer`

### GET /customer/query-detail
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| customerId | Long | 客户ID（必填） |

**响应体：** `{ "code": 0, "data": { /* CustomerDetailOut */ } }`

### GET /customer/query-students
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| customerId | Long | 客户ID（必填） |

**响应体：** `{ "code": 0, "data": [ /* CustomerStudentRelationOut列表 */ ] }`

### POST /customer/query-clue
**入参（RequestBody）：** `CustomerClueRelationIn`（customerId）

**响应体：** `{ "code": 0, "data": [ /* CustomerClueRelationOut列表 */ ] }`

### POST /customer/query-record
**入参（RequestBody）：** `CustomerRecordIn`（customerId、type等）

**响应体：** `{ "code": 0, "data": [ /* CustomerRecordOut列表 */ ] }`

### POST /customer/query
**入参（RequestBody）：** `CustomerQueryIn`（schoolAreaId、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [ /* CustomerQueryOut */ ], "total": 0 } }`

### GET /customer/relation-graph
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| customerId | Long | 客户ID |

**响应体：** `{ "code": 0, "data": { /* CustomerRelationGraphOut */ } }`

### GET /customer/get-guide-info
**说明：** 查询客户画像是否需要引导（无入参）

**响应体：** `{ "code": 0, "data": { "needGuide": true } }`

### GET /customer/save-guide
**说明：** 完成引导（无入参）

**响应体：** `{ "code": 0, "data": "引导记录保存成功" }`

---

## DocumentController（学生档案）
> 类级路径：`/document`

### POST /document/uploadFile
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | 文件（可选） |

**响应体：** `{ "code": 0, "data": "https://cdn.xxx.com/document/file/xxx.jpg" }`

---

## AgencyController（教培机构）
> 类级路径：`/agency`

### POST /agency/pageList
**入参（RequestBody）：** `AgencyPageListReq`（name、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### GET /agency/detail/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": { /* 机构详情 */ } }`

### POST /agency/add
**入参（RequestBody）：** `AgencyIn`（name、type等，必填校验）

**响应体：** `{ "code": 0, "data": { /* 新增结果 */ } }`

### POST /agency/update
**入参（RequestBody）：** `AgencyIn`（id必填）

**响应体：** `{ "code": 0, "data": { /* 更新结果 */ } }`

### DELETE /agency/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": null }`

### POST /agency/export
**入参（RequestBody）：** `AgencyPageListReq`

**响应体：** `{ "code": 0, "data": null }`（文件流直接输出）

### POST /agency/school/pageList
**入参（RequestBody）：** `AgencySchoolPageListReq`

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### GET /agency/school/detail/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": { /* 校区详情 */ } }`

### POST /agency/school/add
**入参（RequestBody）：** `AgencySchoolIn`（必填校验）

**响应体：** `{ "code": 0, "data": null }`

### POST /agency/school/update
**入参（RequestBody）：** `AgencySchoolIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### DELETE /agency/school/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": null }`

### POST /agency/school/export
**入参（RequestBody）：** `AgencySchoolPageListReq`

**响应体：** `{ "code": 0, "data": null }`

### POST /agency/brand/pageList
**入参（RequestBody）：** `BrandPageListReq`

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### POST /agency/brand/add
**入参（RequestBody）：** `BrandIn`（name等，必填校验）

**响应体：** `{ "code": 0, "data": null }`

### POST /agency/brand/update
**入参（RequestBody）：** `BrandIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### DELETE /agency/brand/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": null }`

### GET /agency/brand/switch
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| id | Long | 品牌ID |
| enable | Boolean | 是否启用 |

**响应体：** `{ "code": 0, "data": null }`

### GET /agency/brand/dictList
**说明：** 品牌列表（无入参）

**响应体：** `{ "code": 0, "data": [ /* 品牌字典列表 */ ] }`

### POST /agency/brand/export
**入参（RequestBody）：** `BrandPageListReq`

**响应体：** `{ "code": 0, "data": null }`

---

## EnumController（枚举字典）
> 类级路径：`/enum`

### GET /enum
**说明：** 获取所有枚举常量（无入参，结果缓存）

**响应体：** `{ "code": 0, "data": { "EnumName": { "KEY": "显示名称" } } }`

---

## PerimeterController（校区周边信息）
> 类级路径：`/school/perimeter`

### POST /school/perimeter/list
**入参（RequestBody）：** `SchoolExternalInfoQueryIn`（schoolIds、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* DepartmentSchoolAdminListVO */ ], "total": 0 } }`

### POST /school/perimeter/list/export
**入参（RequestBody）：** `ExternalInfoExportIn`（schoolIds 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /school/perimeter/exportAroundBusinessDistrict
**入参（RequestBody）：** `ExternalInfoExportIn`（schoolIds 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /school/perimeter/exportAroundEstate
**入参（RequestBody）：** `ExternalInfoExportIn`（schoolIds 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### GET /school/perimeter/statistics
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页数量 |
| regionIds | List\<Long\> | 区域ID列表 |

**响应体：** `{ "code": 0, "data": { "list": [ /* DepartmentAreaStatisticsVO */ ], "total": 0 } }`

### GET /school/perimeter/statistics/export
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| regionIds | List\<Long\> | 区域ID列表 |

**响应体：** `{ "code": 0, "data": 123456 }`

### GET /school/perimeter/statistics/count
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| regionIds | List\<Long\> | 区域ID列表 |

**响应体：** `{ "code": 0, "data": { /* DepartmentStatisticsVO */ } }`

---

## SchoolAroundBusinessDistrictController（校区周边商业信息）
> 类级路径：`/school/perimeter/businessDistrict`

### POST /school/perimeter/businessDistrict
**说明：** 新增周边商圈

**入参（RequestBody）：** `SchoolAroundBusinessDistrictAddIn`（depSchoolId、amapId、name、type等）

**响应体：** `{ "code": 0, "data": 123456 }` （新增记录ID）

### PUT /school/perimeter/businessDistrict
**说明：** 更新周边商圈

**入参（RequestBody）：** `SchoolAroundBusinessDistrictUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /school/perimeter/businessDistrict/updateStatus
**入参（RequestBody）：** `SchoolAroundBusinessDistrictUpdateIn`（id、status 必填，status: 1启用/2停用）

**响应体：** `{ "code": 0, "data": null }`

### POST /school/perimeter/businessDistrict/query
**入参（RequestBody）：** `SchoolAroundBusinessDistrictQueryIn`（schoolId、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [ /* SchoolAroundBusinessDistrictDetailVO */ ], "total": 0 } }`

### POST /school/perimeter/businessDistrict/detail
**入参（RequestBody）：** `IdIn`（id）

**响应体：** `{ "code": 0, "data": { /* SchoolAroundBusinessDistrictDetailVO */ } }`

### POST /school/perimeter/businessDistrict/query/export
**入参（RequestBody）：** `SchoolAroundBusinessDistrictQueryIn`（schoolId 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

---

## SchoolAroundEstateController（校区周边小区信息）
> 类级路径：`/school/perimeter/estate`

### POST /school/perimeter/estate
**说明：** 新增周边小区

**入参（RequestBody）：** `SchoolAroundEstateAddIn`（depSchoolId、amapId、name、unitPrice、householdsNumber等）

**响应体：** `{ "code": 0, "data": 123456 }`

### PUT /school/perimeter/estate
**说明：** 更新周边小区

**入参（RequestBody）：** `SchoolAroundEstateUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /school/perimeter/estate/updateStatus
**入参（RequestBody）：** `SchoolAroundEstateUpdateIn`（id、status 必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /school/perimeter/estate/query
**入参（RequestBody）：** `SchoolAroundEstateQueryIn`（schoolId、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [ /* SchoolAroundEstateDetailVO */ ], "total": 0 } }`

### POST /school/perimeter/estate/detail
**入参（RequestBody）：** `IdIn`（id）

**响应体：** `{ "code": 0, "data": { /* SchoolAroundEstateDetailVO */ } }`

### POST /school/perimeter/estate/query/export
**入参（RequestBody）：** `SchoolAroundEstateQueryIn`（schoolId 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

---

## DictController（情报数据字典）
> 类级路径：`/intelligence/dict`

### POST /intelligence/dict/list
**入参（RequestBody）：** `List<String>` 字典类型列表

**响应体：** `{ "code": 0, "data": { "dictType": [ /* DictOut列表 */ ] } }`

---

## ExternalInfoController（外部信息）
> 类级路径：`/intelligence/external-info`

### POST /intelligence/external-info/statistics/list
**入参（RequestBody）：** `EternalInfoStatisticsSearchIn`（schoolIds、startTime、endTime、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* SchoolEternalInfoStatisticsOut */ ], "total": 0 } }`

### POST /intelligence/external-info/statistics/export
**入参（RequestBody）：** `EternalInfoStatisticsSearchIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## TrainingAgencyBrandController（竞品品牌）
> 类级路径：`/intelligence/external-info/training-agency-brand`

### POST /intelligence/external-info/training-agency-brand/add
**入参（RequestBody）：** `TrainingAgencyBrandIn`（name等，必填校验）

**响应体：** `{ "code": 0, "data": null }`

### POST /intelligence/external-info/training-agency-brand/update
**入参（RequestBody）：** `TrainingAgencyBrandUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligence/external-info/training-agency-brand/list
**入参（RequestBody）：** `TrainingAgencyBrandSearchIn`（查询条件）

**响应体：** `{ "code": 0, "data": [ /* TrainingAgencyBrandOut列表 */ ] }`

### POST /intelligence/external-info/training-agency-brand/delete
**入参（RequestBody）：** `TrainingAgencyBrandUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": 123456 }`

---

## TrainingAgencyController（竞品）
> 类级路径：`/intelligence/external-info/training-agency`

### POST /intelligence/external-info/training-agency/add
**入参（RequestBody）：** `TrainingAgencyIn`（name、brandId、schoolId等）

**响应体：** `{ "code": 0, "data": null }`

### POST /intelligence/external-info/training-agency/update
**入参（RequestBody）：** `TrainingAgencyUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": null }`

### POST /intelligence/external-info/training-agency/list
**入参（RequestBody）：** `TrainingAgencySearchIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* TrainingAgencyOut */ ], "total": 0 } }`

### POST /intelligence/external-info/training-agency/detail
**入参（RequestBody）：** `IdIn`（id）

**响应体：** `{ "code": 0, "data": { /* TrainingAgencyOut */ } }`

### POST /intelligence/external-info/training-agency/delete
**入参（RequestBody）：** `TrainingAgencyUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligence/external-info/training-agency/export
**入参（RequestBody）：** `TrainingAgencySearchIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## ExportController（智能物料导出）
> 类级路径：`/intelligentMaterials/export`

### POST /intelligentMaterials/export/article/allReadingRecords
**入参（RequestBody）：** `QueryMaterialUseRecordIn`（startTime、endTime、schoolAreaIds等）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligentMaterials/export/article/myReadingRecords
**入参（RequestBody）：** `QueryMaterialUseRecordIn`（employeeId 由系统自动填充）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligentMaterials/export/article/readingShareCounts
**入参（RequestBody）：** `QueryMaterialUseRankIn`（排行查询条件）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligentMaterials/export/form/allFillRecords
**入参（RequestBody）：** `QueryMaterialUseRecordIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligentMaterials/export/form/myFillRecords
**入参（RequestBody）：** `QueryMaterialUseRecordIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /intelligentMaterials/export/form/fillCounts
**入参（RequestBody）：** `QueryMaterialUseRankIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## LostStudentsController（流失学员）
> 类级路径：`/lostStudent`

### POST /lostStudent/query
**入参（RequestBody）：** `QueryLostStudentsIn`（year、schoolAreaIds、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryLostStudentsOut */ ], "total": 0 } }`

### POST /lostStudent/export
**入参（RequestBody）：** `QueryLostStudentsIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /lostStudent/editReason
**入参（RequestBody）：** `EditLostStudentReasonIn`（id、reason等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /lostStudent/getTeachersAndDirectors
**入参（RequestBody）：** `QueryLostStudentsIn`（year、schoolAreaIds）

**响应体：** `{ "code": 0, "data": { "teachers": [...], "directors": [...] } }`

---

## LostStudentWarningController（流失学员预警）
> 类级路径：`/lostWarning`

### POST /lostWarning/execute
**说明：** 触发预流失学员计算（无入参，无响应体）

### POST /lostWarning/query
**入参（RequestBody）：** `QueryPreLostIn`（schoolAreaIds、pageNum、pageSize等）

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryPreLostOut */ ], "total": 0 } }`

### POST /lostWarning/export
**入参（RequestBody）：** `QueryPreLostIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /lostWarning/editReason
**入参（RequestBody）：** `EditPreLostReasonIn`（id、reason等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /lostWarning/getTeachersAndDirectors
**入参（RequestBody）：** `QueryPreLostIn`（schoolAreaIds）

**响应体：** `{ "code": 0, "data": { "teachers": [...], "directors": [...] } }`

### GET /lostWarning/getPreLostReason
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| classStudentId | String | 班级学生ID |

**响应体：** `{ "code": 0, "data": { /* PreLostReason */ } }`

---

## CustomMessageController（自定义消息）
> 类级路径：`/customMessage`

### POST /customMessage/add
**入参（RequestBody）：** `SaveCustomMessageIn`（title、content、type等，id自动置空）

**响应体：** `{ "code": 0, "data": 123456 }` （新增消息ID）

### POST /customMessage/edit
**入参（RequestBody）：** `SaveCustomMessageIn`（id 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /customMessage/queryAll
**入参（RequestBody）：** `QueryCustomMessageIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryCustomMessageOut */ ], "total": 0 } }`

### POST /customMessage/del
**入参（RequestBody）：** `SaveCustomMessageIn`（ids 数组，必填）

**响应体：** `{ "code": 0, "data": 1 }` （删除数量）

### GET /customMessage/queryById
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| id | Long | 消息ID |

**响应体：** `{ "code": 0, "data": { /* CustomMessage */ } }`

### POST /customMessage/send
**入参（RequestBody）：** `SaveCustomMessageIn`（id 必填）

**响应体：** `{ "code": 0, "data": 1 }`

---

## CustomMessageItemController（自定义消息条目）
> 类级路径：`/customMessageItem`

### GET /customMessageItem/get
**说明：** 获取消息条目列表（无入参）

**响应体：** `{ "code": 0, "data": [ /* QueryCustomMessageItemOut列表 */ ] }`

### POST /customMessageItem/read
**入参（RequestBody）：** `EditCustomMessageItemIn`（id等）

**响应体：** `{ "code": 0, "data": null }`

---

## SystemMessageController（系统消息）
> 类级路径：`/systemMessage`

### POST /systemMessage/edit
**入参（RequestBody）：** `SaveSystemMessageIn`（id 必填，model、modelText、updateTime）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /systemMessage/updateStatus
**入参（RequestBody）：** `SaveSystemMessageIn`（id、status 必填）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /systemMessage/queryAll
**入参（RequestBody）：** `QuerySystemMessageIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* SystemMessage */ ], "total": 0 } }`

### GET /systemMessage/queryById
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| id | Integer | 消息ID |

**响应体：** `{ "code": 0, "data": { /* SystemMessage */ } }`

---

## SystemMessageItemController（系统消息条目）
> 类级路径：`/systemMessageItem`

### POST /systemMessageItem/markRead
**入参（RequestBody）：** `EditSystemMessageItemIn`（ids等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /systemMessageItem/queryAll
**入参（RequestBody）：** `QuerySystemMessageItemIn`（分页查询条件，receiverId 由系统自动填充）

**响应体：** `{ "code": 0, "data": { "list": [ /* SystemMessageItem */ ], "total": 0 } }`

### POST /systemMessageItem/del
**入参（RequestBody）：** `EditSystemMessageItemIn`（ids等）

**响应体：** `{ "code": 0, "data": 1 }`

### GET /systemMessageItem/get
**说明：** 获取消息条目（无入参）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### GET /systemMessageItem/workbench-message
**说明：** 工作台今日消息（无入参）

**响应体：** `{ "code": 0, "data": { /* WorkbenchMessageOut */ } }`

---

## InteractiveQuizController（互动答题）
> 类级路径：`/interactive-quiz`

### POST /interactive-quiz/qrcode
**入参（RequestBody）：** `QueryQrCodeIn`（employeeId 必填）

**响应体：** `{ "code": 0, "data": "https://xxx.com/qrcode.png" }`

---

## InvitationShareController（邀请函数据统计）
> 类级路径：`/invitation/count`

### POST /invitation/count/list
**入参（RequestBody）：** `InvitationCountListIn`（schoolAreaIds、startTime、endTime、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* InvitationCountListVo */ ], "total": 0 } }`

### POST /invitation/count/detail
**入参（RequestBody）：** `InvitationQueryIn`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* InvitationQueryOut */ ], "total": 0 } }`

### POST /invitation/count/export-total
**入参（RequestBody）：** `InvitationCountListIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /invitation/count/export-detail
**入参（RequestBody）：** `InvitationCountListIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## MaterialCategoryController（素材分类）
> 类级路径：`/material/category`

### POST /material/category/insert
**入参（RequestBody）：** `MaterialCategoryDTO`（name、parentId、orderNum等）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /material/category/update
**入参（RequestBody）：** `MaterialCategoryDTO`（id必填）

**响应体：** `{ "code": 0, "data": "修改成功" }`

### POST /material/category/list
**入参（RequestBody）：** `MaterialQueryIn`（queryKey、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* MaterialCategory */ ], "total": 0 } }`

### GET /material/category/all
**说明：** 查询素材分类目录树（无入参）

**响应体：** `{ "code": 0, "data": [ /* MaterialCategoryTreeVo树形结构 */ ] }`

### POST /material/category/delete
**入参（RequestBody）：** `DeleteMaterialCategoryDTO`（id等）

**响应体：** `{ "code": 0, "data": "删除成功" }`

### GET /material/category
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| id | Long | 分类ID |

**响应体：** `{ "code": 0, "data": { /* MaterialCategory */ } }`

### GET /material/category/max-order-num
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| parentId | Long | 父分类ID（可选） |

**响应体：** `{ "code": 0, "data": 5 }`

---

## MaterialFileController（素材文件）
> 类级路径：`/material/file`

### POST /material/file/insert
**入参（RequestBody）：** `MaterialFileDTO`（name、categoryId、fileUrl等）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /material/file/update
**入参（RequestBody）：** `MaterialFileDTO`（id必填）

**响应体：** `{ "code": 0, "data": "修改成功" }`

### POST /material/file/list
**入参（RequestBody）：** `MaterialFileQueryIn`（categoryId、queryKey、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* MaterialFile */ ], "total": 0 } }`

### POST /material/file/delete
**入参（RequestBody）：** `MaterialFileIdsDTO`（ids列表）

**响应体：** `{ "code": 0, "data": "删除成功" }`

### GET /material/file
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| id | Long | 素材ID |

**响应体：** `{ "code": 0, "data": { /* MaterialFile */ } }`

### POST /material/file/export
**说明：** 导出推广明细

**入参（RequestBody）：** `MaterialFileIdDTO`（fileId）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /material/file/upload
**说明：** 上传素材文件

**入参（ModelAttribute）：** `MaterialUploadIn`（file、name、categoryId等）

**响应体：** `{ "code": 0, "data": { "fileUrl": "...", "fileName": "..." } }`

---

## MaterialShareController（素材数据统计）
> 类级路径：`/material/count`

### POST /material/count/list
**入参（RequestBody）：** `MaterialCountIn`（startTime、endTime、schoolAreaIds、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* MaterialCountListOut */ ], "total": 0 } }`

### POST /material/count/export-total
**入参（RequestBody）：** `MaterialCountIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /material/count/export-detail
**入参（RequestBody）：** `MaterialCountIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## ParentQuestionnaireController（家长问卷调查）
> 类级路径：`/parentQuestionnaire`

### POST /parentQuestionnaire/create
**入参（RequestBody）：** `ParentQuestionnaire`（studentId、classId、answers等）

**响应体：** `{ "code": 0, "data": "新增成功" }`

---

## ClueReportController（线索报表）
> 类级路径：`/clue/report`

### POST /clue/report/schoolArea
**入参（RequestBody）：** `ClueReportIn`（startTime、endTime、schoolAreaIds、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* ClueReportOut */ ], "total": 0 } }`

### POST /clue/report/area
**入参（RequestBody）：** `ClueReportIn`（startTime、endTime 必填，时间跨度≤180天）

**响应体：** `{ "code": 0, "data": { "list": [ /* ClueReportOut */ ], "total": 0 } }`

### POST /clue/report/top-count
**说明：** 饼状图数据查询

**入参（RequestBody）：** `ClueCountIn`（startTime、endTime 必填）

**响应体：** `{ "code": 0, "data": { /* ClueCountViewTotalViewOut 饼图数据 */ } }`

### POST /clue/report/exportSchoolArea
**入参（RequestBody）：** `ClueReportIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /clue/report/exportArea
**入参（RequestBody）：** `ClueReportIn`（startTime、endTime 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /clue/report/exportAreaTransformDetail
**入参（RequestBody）：** `ClueReportIn`（startTime、endTime 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /clue/report/exportClueEffective
**入参（RequestBody）：** `ClueReportIn`（startTime、endTime 必填）

**响应体：** `{ "code": 0, "data": 123456 }`

---

## DirectorReportController（顾问/教师沟通分析）
> 类级路径：`/direct/report`

### POST /direct/report/query
**说明：** 课程顾问沟通分析

**入参（RequestBody）：** `DirectorReportIn`（schoolAreaIds、startTime、endTime、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryDirectorClassOut */ ], "total": 0 } }`

### POST /direct/report/queryByTeacher
**说明：** 教师沟通分析

**入参（RequestBody）：** `DirectorReportIn`

**响应体：** `{ "code": 0, "data": { "list": [ /* QueryDirectorClassOut */ ], "total": 0 } }`

### POST /direct/report/export
**入参（RequestBody）：** `DirectorReportIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /direct/report/exportByTeacher
**入参（RequestBody）：** `DirectorReportIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /direct/report/exportDetail
**入参（RequestBody）：** `DirectorReportIn`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /direct/report/exportDetailByTeacher
**入参（RequestBody）：** `DirectorReportIn`

**响应体：** `{ "code": 0, "data": 123456 }`

---

## FeedBackCommentController（一课一反馈评价）
> 类级路径：`/feedbackComment`

### POST /feedbackComment/commonQuery
**说明：** 中台管理-常规查询

**入参（RequestBody）：** `FeedBackCommentCommonQuery`
| 字段 | 类型 | 说明 |
|------|------|------|
| areaIds | List\<Long\> | 区域ID列表（必填） |
| kxStartTime | String | 课消开始时间（yyyy-MM-dd） |
| kxEndTime | String | 课消结束时间 |
| communicateContent | String | 沟通内容（逗号分隔） |
| teacherIds | List\<Long\> | 教师ID列表 |
| pageNum | Integer | 页码 |
| pageSize | Integer | 每页数量 |

**响应体：** `{ "code": 0, "data": { "list": [ /* FeedBackCommentCommonResult */ ], "total": 0 } }`

### POST /feedbackComment/averageQuery
**说明：** 中台管理-均量查询

**入参（RequestBody）：** `FeedBackCommentAverageQuery`（kxStartTime、kxEndTime等）

**响应体：** `{ "code": 0, "data": { /* FeedBackCommentCommonResult 均量数据 */ } }`

### POST /feedbackComment/frontSchoolMasterQuery
**说明：** 前台管理-学科校长

**入参（RequestBody）：** `FeedBackCommentCommonQuery`（areaIds 必填）

**响应体：** `{ "code": 0, "data": { "list": [...], "total": 0 } }`

### POST /feedbackComment/teacherReachRate
**说明：** 消息触达率

**入参（RequestBody）：** `FeedBackCommentCommonQuery`（teacherIds 必须只有1个，areaIds 必填）

**响应体：** `{ "code": 0, "data": { /* TeacherReachRateOut */ } }`

### POST /feedbackComment/exportCommonQuery
**说明：** 中台常规查询导出

**入参（RequestBody）：** `FeedBackCommentCommonQuery`

**响应体：** `{ "code": 0, "data": 123456 }` （导出任务ID）

### POST /feedbackComment/exportFrontSchoolMaster
**说明：** 前台学科校长导出

**入参（RequestBody）：** `FeedBackCommentCommonQuery`

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /feedbackComment/comment
**说明：** 评价操作

**入参（RequestBody）：** `CommentEdit`（feedBackId、commentStatus、remark等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /feedbackComment/recomendFavourableComment
**说明：** 区域推荐好评查询

**入参（RequestBody）：** `RecomendFavourableCommentQuery`（分页查询条件）

**响应体：** `{ "code": 0, "data": { "list": [ /* RecomendFavourableCommentOut */ ], "total": 0 } }`

### POST /feedbackComment/suggestEnsureOrPassEdit
**说明：** 确认好评/否定

**入参（RequestBody）：** `EnsureOrPassEdit`（id、type等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /feedbackComment/suggestFavourableComment
**说明：** 推荐好评

**入参（RequestBody）：** `SuggestFavourableCommentEdit`（feedBackId等）

**响应体：** `{ "code": 0, "data": 1 }`

### GET /feedbackComment/remind
**说明：** 红点提醒（无入参）

**响应体：** `{ "code": 0, "data": { "remindFlag": true } }`

### GET /feedbackComment/detailContext
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| feedBackId | Long | 反馈ID |

**响应体：** `{ "code": 0, "data": [ /* DetailContextOut列表 */ ] }`

### POST /feedbackComment/feedBackCollect
**说明：** 反馈汇总-按区域

**入参（RequestBody）：** `FeedBackCollectQuery`（areaIds、kxStartTime、kxEndTime等）

**响应体：** `{ "code": 0, "data": { "list": [ /* FeedBackCollectOut */ ], "extend": { /* 汇总行 */ } } }`

### POST /feedbackComment/feedBackCollectExport
**说明：** 反馈汇总-按区域导出（直接输出文件流）

**入参（RequestBody）：** `FeedBackCollectQuery`

**响应体：** Excel文件流（void）

### POST /feedbackComment/feedBackByTeacherCollect
**说明：** 反馈汇总-按老师

**入参（RequestBody）：** `FeedBackCollectQuery`

**响应体：** `{ "code": 0, "data": { "list": [...], "extend": {...} } }`

### POST /feedbackComment/feedBackByTeacherCollectExport
**说明：** 反馈汇总-按老师导出

**入参（RequestBody）：** `FeedBackCollectQuery`

**响应体：** Excel文件流（void）

### POST /feedbackComment/feedBackByReasearchDeptCollect
**说明：** 反馈汇总-按研训部

**入参（RequestBody）：** `FeedBackCollectQuery`

**响应体：** `{ "code": 0, "data": { "list": [...], "extend": {...} } }`

---

## FeedbackConfigController（一课一反馈配置）
> 类级路径：`/feedback/config`

### GET /feedback/config/get
**说明：** 获取配置（无入参）

**响应体：** `{ "code": 0, "data": { /* FeedbackConfigVO */ } }`

### POST /feedback/config/save
**入参（RequestBody）：** `FeedbackConfigVO`（配置字段）

**响应体：** `{ "code": 0, "data": null }`

---

## FeedBackMigrateController（会话数据迁移）
> 类级路径：`/feedbackMigrate`

### GET /feedbackMigrate/start
**说明：** 一课一反馈评价数据迁移（无入参）

**响应体：** `{ "code": 0, "data": 100 }` （迁移数量）

### GET /feedbackMigrate/lowPrice-start
**说明：** 低价班课数据迁移（无入参）

**响应体：** `{ "code": 0, "data": 50 }`

---

## FeedBackRankingController（一课一反馈质量榜）
> 类级路径：`/feedbackRanking`

### GET /feedbackRanking/rankParam
**说明：** 质量排行可选年月（无入参）

**响应体：** `{ "code": 0, "data": [ { "year": 2024, "month": 12 } ] }`

### GET /feedbackRanking/list
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份 |
| month | Integer | 月份 |

**响应体：** `{ "code": 0, "data": [ /* FeedBackRankingOut列表（最多4条：前3+本区域） */ ] }`

### GET /feedbackRanking/detail
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份（可选） |
| month | Integer | 月份（可选） |
| areaId | Long | 区域ID（可选） |

**响应体：** `{ "code": 0, "data": [ /* FeedBackRankDetailOut列表 */ ] }`

---

## IntelligentRecognitionController（企微一课一反馈沟通记录）
> 类级路径：`/recognition`

### POST /recognition/deleteLogsByUid
**入参（RequestBody）：** `List<String>` uid列表

**响应体：** `{ "code": 0, "data": null }`

### POST /recognition/feedbackRecognition
**说明：** 处理明略推送消息（一课一反馈/课前关注/宝典反馈）

**入参（RequestBody）：** `List<IntelligentRecognitionDTO>`
| 字段 | 类型 | 说明 |
|------|------|------|
| msgUid | String | 消息唯一ID |
| externalUserId | String | 外部用户ID |
| wechatWorkPhone | String | 企微手机号 |
| events | List | 事件列表（group: 课后反馈质量/课前关注质量/宝典反馈） |

**响应体：** `{ "code": 0, "data": null }`

---

## ManagementController（品控管理）
> 类级路径：`/management`

### POST /management/lowPrice
**说明：** 新生关注（低价）列表

**入参（RequestBody）：** `LowPriceCommonQuery`（areaIds 必填，pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* AttentionOut */ ], "total": 0 } }`

### POST /management/exportLowPrice
**说明：** 导出新生关注（低价）

**入参（RequestBody）：** `LowPriceCommonQuery`

**响应体：** `{ "code": 0, "data": 123456 }` （导出任务ID）

### POST /management/lowPrice/check
**说明：** 新生关注（低价）评价

**入参（RequestBody）：** `ManagementCheckCommand`（id、commentStatus等）

**响应体：** `{ "code": 0, "data": { /* 评价结果 */ } }`

### POST /management/lowPrice/appeal
**说明：** 新生关注（低价）申诉

**入参（RequestBody）：** `ManagementCheckCommand`（id、appealReason等）

**响应体：** `{ "code": 0, "data": { /* 申诉结果 */ } }`

---

## WechatCallbackController（企微回调）

### GET /callback/external-user
**说明：** 验证企微回调接口

**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| msg_signature | String | 消息签名 |
| timestamp | String | 时间戳 |
| nonce | String | 随机字符串 |
| echostr | String | 随机字符串（需原样返回） |

**响应体：** 解密后的 echostr 字符串

### POST /callback/external-user
**说明：** 企微事件回调处理

**入参（RequestBody）：** XML格式加密消息体

**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| msg_signature | String | 消息签名 |
| timestamp | String | 时间戳 |
| nonce | String | 随机字符串 |

**响应体：** `{ "code": 0, "data": "成功" }`

---

## TagCategoryController（标签分类）
> 类级路径：`/tag-category`

### POST /tag-category/add
**入参（RequestBody）：** `TagCategoryAddIn`（name、type等）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /tag-category/get
**入参（RequestBody）：** `TagCategoryPageIn`（pageNum、pageSize、name等）

**响应体：** `{ "code": 0, "data": { "list": [ /* TagCategoryVo */ ], "total": 0 } }`

### POST /tag-category/update
**入参（RequestBody）：** `TagCategoryUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag-category/update-status
**入参（RequestBody）：** `TagCategoryUpdateStatusIn`（id、status）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag-category/get-all
**入参（RequestBody）：** `TagCategoryQueryIn`（tagType，默认 ARTIFICIAL）

**响应体：** `{ "code": 0, "data": [ /* TagCategoryVo列表 */ ] }`

---

## TagController（标签管理）
> 类级路径：`/tag`

### POST /tag/get
**入参（RequestBody）：** `TagGetIn`（categoryId、name、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* TagGetVo */ ], "total": 0 } }`

### POST /tag/add
**入参（RequestBody）：** `TagAddIn`（name、categoryId、color等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag/edit
**入参（RequestBody）：** `TagEditIn`（id必填）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag/enable
**入参（RequestBody）：** `TagEnableIn`（id）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag/disable
**入参（RequestBody）：** `TagDisableIn`（id）

**响应体：** `{ "code": 0, "data": 1 }`

### GET /tag/color-get
**说明：** 查询所有颜色（无入参）

**响应体：** `{ "code": 0, "data": [ "#FF0000", "#00FF00" ] }`

### GET /tag/guide-info
**说明：** 查询是否需要标签筛选引导（无入参）

**响应体：** `{ "code": 0, "data": { /* TagGuideInfo */ } }`

### GET /tag/guide/save
**说明：** 保存引导记录（无入参）

**响应体：** `{ "code": 0, "data": "保存成功" }`

### POST /tag/all-enable
**入参（RequestBody）：** `TagConditionIn`（tagType等）

**响应体：** `{ "code": 0, "data": [ /* TagCategoryNode树形结构 */ ] }`

---

## TagDataController（标签数据）
> 类级路径：`/tag-data`

### POST /tag-data/optional-tag-get
**说明：** 标签下拉框

**入参（RequestBody）：** `TagOptionalGetIn`（categoryId、keyword等）

**响应体：** `{ "code": 0, "data": [ /* TagDataGetVo列表 */ ] }`

### POST /tag-data/tagging
**说明：** 打标签

**入参（RequestBody）：** `TaggingIn`
| 字段 | 类型 | 说明 |
|------|------|------|
| targetId | Long | 目标ID（线索/学生等） |
| targetType | String | 目标类型 |
| tagIds | List\<Long\> | 标签ID列表 |

**响应体：** `{ "code": 0, "data": null }`

---

## TagGroupController（标签组）
> 类级路径：`/tag-group`

### POST /tag-group/get
**入参（RequestBody）：** `TagGroupGetIn`（name、pageNum、pageSize）

**响应体：** `{ "code": 0, "data": { "list": [ /* TagGroupGetVo */ ], "total": 0 } }`

### POST /tag-group/get-all
**入参（RequestBody）：** `TagGroupGetIn`（查询条件）

**响应体：** `{ "code": 0, "data": [ /* TagGroupGetVo列表 */ ] }`

### POST /tag-group/add
**入参（RequestBody）：** `TagGroupAddIn`（name等）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag-group/edit
**入参（RequestBody）：** `TagGroupEditIn`（id必填）

**响应体：** `{ "code": 0, "data": 1 }`

### POST /tag-group/enable
**入参（RequestBody）：** `TagGroupEnableIn`（id）

**响应体：** `{ "code": 0, "data": null }`

### POST /tag-group/disable
**入参（RequestBody）：** `TagGroupDisableIn`（id）

**响应体：** `{ "code": 0, "data": null }`

---

## ClassThemeConfigController（沟通记录主题配置）
> 类级路径：`/class-theme-config`

### POST /class-theme-config/add
**入参（RequestBody）：** `ThemeAddIn`（name、schoolArea等）

**响应体：** `{ "code": 0, "data": 123456 }`

### POST /class-theme-config/update
**入参（RequestBody）：** `ThemeUpdateIn`（id必填）

**响应体：** `{ "code": 0, "data": 1 }`

### DELETE /class-theme-config/{id}
**入参（PathVariable）：** `id` Long

**响应体：** `{ "code": 0, "data": 1 }`

### GET /class-theme-config/query
**说明：** 查询所有主题（无入参）

**响应体：** `{ "code": 0, "data": [ /* QueryClassThemeConfig列表（含schoolQueryOuts） */ ] }`

### POST /class-theme-config/queryByCondition
**入参（RequestBody）：** `ThemeQueryConditionIn`（schoolArea）

**响应体：** `{ "code": 0, "data": [ /* ClassThemeConfig列表 */ ] }`
