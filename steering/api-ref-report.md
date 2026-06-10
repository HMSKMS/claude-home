---
inclusion: manual
---

# report-form 接口参考文档

> 源码路径：`D:\GEEKprojects\report-form\service-report-form\src`
> 统一响应格式：`{ "code": 0, "data": { ... } }`，导出类接口返回 `{ "code": 0, "data": <taskId: Long> }`

---

## BoutiqueAttendanceController

> 路径前缀：无（方法级绝对路径）

### POST /boutique/attendance/selectAttendance
**入参（RequestBody）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| QueryBoutiqueAttendanceIn | Object | 精品班出勤查询条件 |

**响应体：**
```json
{ "code": 0, "data": { "records": [...], "total": 0, "size": 10, "current": 1 } }
```

### POST /boutique/attendance/exportList
**入参（RequestBody）：** `QueryBoutiqueAttendanceIn`（同上）

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /boutique/attendance/exportDetail
**入参（RequestBody）：** `QueryBoutiqueAttendanceIn`（同上）

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ClassAttendanceController

> 路径前缀：无

### POST /class/class-attendance
**入参（RequestBody）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| ClassAttendanceIn | Object | 班级出勤查询条件 |

**响应体：** `{ "code": 0, "data": { "records": [...], "total": 0 } }`

### POST /class/class-attendance/export
**入参（RequestBody）：** `ClassAttendanceIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ClassRegisterController

> 路径前缀：无

### POST /class/queryClassRegister
**入参（RequestBody）：** `ClassRegisterIn`

**响应体：** `{ "code": 0, "data": { "records": [...], "total": 0 } }`

### POST /class/exportClassRegister
**入参（RequestBody）：** `ClassRegisterIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


### POST /class/real-time/class-register
**入参（RequestBody）：** `RealTimeClassRegisterIn`

**响应体：** `{ "code": 0, "data": { "records": [...], "total": 0 } }`

### POST /class/real-time/class-register/export
**入参（RequestBody）：** `RealTimeClassRegisterIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /class/real-time/class-register/contain-phone-no/export
**入参（RequestBody）：** `RealTimeClassRegisterIn`（含手机号版本导出）

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ExcludeStudentByYearTermController

> 路径前缀：无

### GET /excludeStudentByYearTerm/template
**入参：** 无

**响应体：** 文件下载（模板 Excel）

### POST /excludeStudentByYearTerm/import
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | 导入文件 |

**响应体：** `{ "code": 0, "data": null }`

### POST /excludeStudentByYearTerm/query
**入参（RequestBody）：** `QueryExcludeStudentByYearTermVo`

**响应体：** `{ "code": 0, "data": { "records": [...], "total": 0 } }`

### POST /excludeStudentByYearTerm/export
**入参（RequestBody）：** `QueryExcludeStudentByYearTermVo`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /excludeStudentByYearTerm/delete
**入参（RequestBody）：** `DeleteExcludeStudentByYearTermVo`

**响应体：** `{ "code": 0, "data": null }`

---

## StatisticsDingTalkGeekDataController

> 路径前缀：无

### GET /geekData/allTarget
**入参：** 无

**响应体：** `{ "code": 0, "data": [ { ...TargetPlan } ] }`

### GET /data/statistics/areaRelation
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| empNo | String | 员工工号 |

**响应体：** `{ "code": 0, "data": { ...GeekDataAreaRelation } }`

### POST /data/statistics/treeSchools
**入参（RequestBody）：** `GeekDataCommonIn`

**响应体：** `{ "code": 0, "data": [ { ...DepartmentVo } ] }`

---

## TestController

### GET /test
**入参：** 无

**响应体：** 测试用，无业务意义


---

## BoutiqueContinueController

> 路径前缀：`/boutique/continue`

### POST /boutique/continue/selectContinue
**入参（RequestBody）：** `QueryBoutiqueContinueIn`

**响应体：** `{ "code": 0, "data": { "records": [...], "total": 0 } }`

### POST /boutique/continue/exportList
**入参（RequestBody）：** `QueryBoutiqueContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /boutique/continue/exportDetail
**入参（RequestBody）：** `QueryBoutiqueContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BoutiqueContinueRateDingDingController

> 路径前缀：无

### POST /ding-ding/data/boutique/query/continue/rate/sum
**入参（RequestBody）：** `BoutiqueContinueRateSumIn`

**响应体：** `{ "code": 0, "data": { ...BoutiqueContinueRateSumOut } }`

### POST /ding-ding/data/boutique/query/continue/rate/range
**入参（RequestBody）：** `BoutiqueContinueRateRangeIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiqueContinueRateRangeOut } ] }`

### POST /ding-ding/data/boutique/query/continue/rate/area
**入参（RequestBody）：** `BoutiqueContinueRateAreaIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiqueContinueRateAreaOut } ] }`

---

## ClassSubjectGradesController

> 路径前缀：无

### GET /statistics/setting/querySubjectGrades
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份 |
| term | String | 学期 |

**响应体：** `{ "code": 0, "data": { "records": [...ClassSubjectGrades], "total": 0 } }`

---

## ContinueRateBigScreenController

> 路径前缀：无

### POST /big-screen/query/continue/rate/area
**入参（RequestBody）：** `ContinueRateAreaBigScreenIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateAreaBigScreenOut } ] }`

### POST /big-screen/query/continue/rate/teacher
**入参（RequestBody）：** `ContinueRateTeacherBigScreenIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateTeacherBigScreenOut } ] }`

### POST /big-screen/query/continue/rate/grade
**入参（RequestBody）：** `ContinueRateGradeBigScreenIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateGradeBigScreenOut } ] }`

### POST /big-screen/query/continue/rate/sum
**入参（RequestBody）：** `ContinueRateSumBigScreenIn`

**响应体：** `{ "code": 0, "data": { ...ContinueRateSumBigScreenOut } }`

### POST /big-screen/query/continue/rate/range
**入参（RequestBody）：** `ContinueRateRangeBigScreenIn`

**响应体：** `{ "code": 0, "data": { "<key>": [ { ...ContinueRateRangeBigScreenOut } ] } }`


---

## ContinueRateDingDingController

> 路径前缀：无

### POST /data/query/continue/rate/sum
**入参（RequestBody）：** `ContinueRateSumDataIn`

**响应体：** `{ "code": 0, "data": { ...ContinueRateSumDataOut } }`

### POST /data/query/continue/rate/range
**入参（RequestBody）：** `ContinueRateRangeDataIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateRangeDataOut } ] }`

### POST /data/query/continue/rate/area
**入参（RequestBody）：** `ContinueRateAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateAreaDataOut } ] }`

---

## ContinueRateOperationController

> 路径前缀：无

### POST /operation/query/continue/rate
**入参（RequestBody）：** `ContinueRateOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...ContinueRateOperationOut], "total": 0 } }`

---

## ContinueRateOperationExportController

> 路径前缀：无

### POST /operation/export/continue/rate
**入参（RequestBody）：** `ContinueRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/continue/rate/detail
**入参（RequestBody）：** `ContinueRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/continue/rate/grade/subject
**入参（RequestBody）：** `ContinueRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ContinueRateOperationExportV2Controller

> 路径前缀：无（V2 版本）

### POST /operation/export/continue/rate/v2
**入参（RequestBody）：** `ContinueRateOperationInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/continue/rate/detail/v2
**入参（RequestBody）：** `ContinueRateOperationInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/continue/rate/grade/subject/v2
**入参（RequestBody）：** `ContinueRateOperationInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ContinueRateOperationV2Controller

> 路径前缀：`/operation`

### POST /operation/job
**入参：** 无（手动触发数据刷新任务）

**响应体：** `{ "code": 0, "data": null }`

### POST /operation/query/continue/rate/v2
**入参（RequestBody）：** `ContinueRateOperationInV2`

**响应体：** `{ "code": 0, "data": { "records": [...ContinueRateOperationOutV2], "total": 0 } }`


---

## LowContinueController

> 路径前缀：无

### POST /lowContinue/select
**入参（RequestBody）：** `QueryLowContinueIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryLowContinueOut], "total": 0 } }`

### POST /lowContinue/exportList
**入参（RequestBody）：** `QueryLowContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /lowContinue/exportDetail
**入参（RequestBody）：** `QueryLowContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowContinueNormalController

> 路径前缀：无

### POST /lowContinueNormal/select
**入参（RequestBody）：** `QueryLowContinueNormalIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryLowContinueNormalOut], "total": 0 } }`

### POST /lowContinueNormal/exportList
**入参（RequestBody）：** `QueryLowContinueNormalIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /lowContinueNormal/exportDetail
**入参（RequestBody）：** `QueryLowContinueNormalIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowContinueRateDingDingController

> 路径前缀：无

### POST /ding-ding/data/low/query/continue/rate/sum
**入参（RequestBody）：** `LowContinueRateSumIn`

**响应体：** `{ "code": 0, "data": { ...LowContinueRateSumOut } }`

### POST /ding-ding/data/low/query/continue/rate/range
**入参（RequestBody）：** `LowContinueRateRangeIn`

**响应体：** `{ "code": 0, "data": [ { ...LowContinueRateRangeOut } ] }`

### POST /ding-ding/data/low/query/continue/rate/area
**入参（RequestBody）：** `LowContinueRateAreaIn`

**响应体：** `{ "code": 0, "data": [ { ...LowContinueRateAreaOut } ] }`

---

## LowContinueV2Controller

> 路径前缀：`/lowContinue`

### POST /lowContinue/job
**入参：** 无（手动触发数据刷新）

**响应体：** `{ "code": 0, "data": null }`

### POST /lowContinue/select/v2
**入参（RequestBody）：** `QueryLowContinueInV2`

**响应体：** `{ "code": 0, "data": { "records": [...QueryLowContinueV2Out], "total": 0 } }`

### POST /lowContinue/exportList/v2
**入参（RequestBody）：** `QueryLowContinueInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /lowContinue/exportDetail/v2
**入参（RequestBody）：** `QueryLowContinueInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowConversionContinueController

> 路径前缀：`/low-conversion-continue`

### POST /low-conversion-continue/job
**入参：** 无（手动触发数据刷新）

**响应体：** `{ "code": 0, "data": null }`

### POST /low-conversion-continue/select
**入参（RequestBody）：** `QueryLowConversionContinueIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryLowConversionContinueOut], "total": 0 } }`

### POST /low-conversion-continue/export-list
**入参（RequestBody）：** `QueryLowConversionContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /low-conversion-continue/export-detail
**入参（RequestBody）：** `QueryLowConversionContinueIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## SuccessionRateOperationController

> 路径前缀：无

### POST /succession-rate/jyy/query
**入参（RequestBody）：** `QuerySuccessionRateOfJyyIn`

**响应体：** `{ "code": 0, "data": { "records": [...QuerySuccessionRateOfJyyOut], "total": 0 } }`

### POST /succession-rate/jyy/export
**入参（RequestBody）：** `QuerySuccessionRateOfJyyIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /succession-rate/detail/jyy/export
**入参（RequestBody）：** `QuerySuccessionRateOfJyyIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ClassConsumeController

> 路径前缀：无

### POST /class/consume/collect
**入参（RequestBody）：** `QueryClassConsumeCollectIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryClassConsumeCollectOut], "total": 0 } }`

### POST /class/consume/student/collect
**入参（RequestBody）：** `QueryClassConsumeStudentIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryClassConsumeStudentCollectOut], "total": 0 } }`

### POST /class/consume/student/detail
**入参（RequestBody）：** `QueryClassConsumeStudentIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryClassConsumeStudentDetailOut], "total": 0 } }`

---

## ClassConsumeExportController

> 路径前缀：无

### POST /class/consume/collect/export
**入参（RequestBody）：** `QueryClassConsumeCollectIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /class/consume/student/collect/export
**入参（RequestBody）：** `QueryClassConsumeStudentIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /class/consume/student/detail/export
**入参（RequestBody）：** `QueryClassConsumeStudentIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ClassScheduleController

> 路径前缀：无

### POST /education/class-schedule/export
**入参（RequestBody）：** `QueryClassScheduleIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ExpandSubjectOperationController

> 路径前缀：无

### POST /operation/queryExpandSubjectRate
**入参（RequestBody）：** `ExpandSubjectOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...ExpandSubjectOperationOut], "total": 0 } }`

---

## ExpandSubjectOperationExportController

> 路径前缀：无

### POST /operation/exportExpandSubjectRate
**入参（RequestBody）：** `ExpandSubjectOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowExpandSubjectOperationController

> 路径前缀：无

### POST /operation/queryLowExpandSubjectRate
**入参（RequestBody）：** `LowExpandSubjectOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...LowExpandSubjectOperationOut], "total": 0 } }`

---

## LowExpandSubjectOperationExportController

> 路径前缀：无

### POST /operation/exportLowExpandSubjectRate
**入参（RequestBody）：** `LowExpandSubjectOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## BackendYearFinanceController

> 路径前缀：`/budget/year/backend/finance`

### POST /budget/year/backend/finance/downloadModel
**入参（RequestBody）：** `List<String>` deptNames（部门名称列表）

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/backend/finance/recordImport
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | 导入文件 |
| year | Integer | 年份 |

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/backend/finance/queryRecords
**入参（RequestBody）：** `QueryBackendFinanceBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...BackendFinanceBudgetTargetOut], "total": 0 } }`

### POST /budget/year/backend/finance/exportRecords
**入参（RequestBody）：** `QueryBackendFinanceBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BackendYearHrController

> 路径前缀：`/budget/year/backend/hr`

### POST /budget/year/backend/hr/downloadModel
**入参（RequestBody）：** `List<String>` deptNames

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/backend/hr/recordImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/backend/hr/queryRecords
**入参（RequestBody）：** `QueryBackendHrBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...BackendHrBudgetTargetOut], "total": 0 } }`

### POST /budget/year/backend/hr/exportRecords
**入参（RequestBody）：** `QueryBackendHrBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BackendYearSpecialController

> 路径前缀：`/budget/year/backend/special`

### POST /budget/year/backend/special/downloadModel
**入参（RequestBody）：** `List<String>` deptNames

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/backend/special/recordImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/backend/special/queryRecords
**入参（RequestBody）：** `QueryBackendSpecialBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...BackendSpecialBudgetTargetOut], "total": 0 } }`

### POST /budget/year/backend/special/exportRecords
**入参（RequestBody）：** `QueryBackendSpecialBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BackendYearControlController

> 路径前缀：（需查看源码，结构同其他 BackendYear 系列）

> 注：该 Controller 文件名为 `BackendYearControlController.java`，接口结构与同系列一致，具体路径前缀参考源码。

---

## BudgetCategoryController

> 路径前缀：`/budget/category`

### GET /budget/category/initCategory
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| type | String | 分类类型 |

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/category/queryCategoryTree
**入参（RequestBody）：** `QueryCategoryIn`

**响应体：** `{ "code": 0, "data": [ { ...QueryCategoryTreeOut } ] }`

### POST /budget/category/addCategory
**入参（RequestBody）：** `SaveCategoryIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/category/updateCategory
**入参（RequestBody）：** `SaveCategoryIn`

**响应体：** `{ "code": 0, "data": null }`


---

## BudgetRateController

> 路径前缀：`/budget/rate`

### GET /budget/rate/downloadModel
**入参：** 无

**响应体：** 文件下载（Excel 模板）

### POST /budget/rate/rateImport
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | 导入文件 |
| year | Integer | 年份 |

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/rate/queryRates
**入参（RequestBody）：** `QueryRateIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryRateOut], "total": 0 } }`

---

## BudgetYearControlController

> 路径前缀：`/budget/year/school/control`

### POST /budget/year/school/control/queryConfirm
**入参（RequestBody）：** `QuerySchoolConfirmIn`

**响应体：** `{ "code": 0, "data": { ...QuerySchoolConfirmOut } }`

### POST /budget/year/school/control/submit
**入参（RequestBody）：** `QuerySchoolConfirmIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/rejectConfirm
**入参（RequestBody）：** `QuerySchoolConfirmIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/confirm
**入参（RequestBody）：** `QuerySchoolConfirmIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/financeSubmit
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/financeConfirm
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/hrSubmit
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/hrConfirm
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/materialSubmit
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/control/materialConfirm
**入参（RequestBody）：** `SchoolYearFlow`

**响应体：** `{ "code": 0, "data": null }`

---

## BudgetYearFinanceController

> 路径前缀：`/budget/year/school/finance`

### POST /budget/year/school/finance/downloadModel
**入参（RequestBody）：** `QuerySchoolFinanceBudgetTargetIn`

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/school/finance/recordImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/finance/queryRecords
**入参（RequestBody）：** `QuerySchoolFinanceBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...SchoolFinanceBudgetTargetOut], "total": 0 } }`

### POST /budget/year/school/finance/saveRecords
**入参（RequestBody）：** `List<SchoolFinanceBudgetTarget>`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/finance/exportRecords
**入参（RequestBody）：** `QuerySchoolFinanceBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BudgetYearHrController

> 路径前缀：`/budget/year/school/hr`

### POST /budget/year/school/hr/downloadModel
**入参（RequestBody）：** `QuerySchoolHrBudgetTargetIn`

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/school/hr/recordImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/hr/queryRecords
**入参（RequestBody）：** `QuerySchoolHrBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...SchoolHrBudgetTargetOut], "total": 0 } }`

### POST /budget/year/school/hr/saveRecords
**入参（RequestBody）：** `List<SchoolHrBudgetTarget>`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/hr/exportRecords
**入参（RequestBody）：** `QuerySchoolHrBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BudgetYearMaterialController

> 路径前缀：`/budget/year/school/material`

### POST /budget/year/school/material/downloadModel
**入参（RequestBody）：** `QuerySchoolMaterialBudgetTargetIn`

**响应体：** 文件下载（Excel 模板）

### POST /budget/year/school/material/recordImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/material/queryRecords
**入参（RequestBody）：** `QuerySchoolMaterialBudgetTargetIn`

**响应体：** `{ "code": 0, "data": { "records": [...SchoolMaterialBudgetTargetOut], "total": 0 } }`

### POST /budget/year/school/material/saveRecords
**入参（RequestBody）：** `List<SchoolMaterialBudgetTarget>`

**响应体：** `{ "code": 0, "data": null }`

### POST /budget/year/school/material/exportRecords
**入参（RequestBody）：** `QuerySchoolMaterialBudgetTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## CourseChargeController

> 路径前缀：无

### POST /report/charge/course
**入参（RequestBody）：** `ChargeReportIn`

**响应体：** `{ "code": 0, "data": { "records": [...CourseIncomeOut], "total": 0 } }`

### POST /export/report/charge/course
**入参（RequestBody）：** `ChargeReportIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## EWalletController

> 路径前缀：无

### POST /e-wallet/student/detail
**入参（RequestBody）：** `StudentDetailIn`

**响应体：** `{ "code": 0, "data": { "records": [...StudentDetailOut], "total": 0 } }`

### POST /e-wallet/student/detail/export
**入参（RequestBody）：** `StudentDetailIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /e-wallet/student/summary
**入参（RequestBody）：** `StudentSummaryIn`

**响应体：** `{ "code": 0, "data": { "records": [...StudentSummaryVo], "total": 0 } }`

### POST /e-wallet/student/summary/export
**入参（RequestBody）：** `StudentSummaryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## IntroduceRecordReceiveController

> 路径前缀：无

### POST /finance/introduce/record/receive/detail/export
**入参（RequestBody）：** `IntroduceRecordReceiveDetailIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /finance/introduce/record/receive/collection/export
**入参（RequestBody）：** `IntroduceRecordReceiveCollectionIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## PerformanceController

> 路径前缀：无

### POST /finance/performance/export
**入参（RequestBody）：** `PerformanceOrderDetailListIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ReceiptDelayController

> 路径前缀：无

### POST /receipt/queryReceiptReports
**入参（RequestBody）：** `ReceiptCommonIn`

**响应体：** `{ "code": 0, "data": { "records": [...ReceiptOut], "total": 0 } }`

### POST /receipt/exportReceiptReports
**入参（RequestBody）：** `ReceiptCommonIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ReceiptDetailBoutiqueRealTimeController

> 路径前缀：无

### POST /receipt/query/receiptDetailBoutiqueRealTime
**入参（RequestBody）：** `QueryReceiptDetailBoutiqueRealTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryReceiptDetailBoutiqueRealTimeOut], "total": 0 } }`

### POST /receipt/export/receiptDetailBoutiqueRealTime
**入参（RequestBody）：** `QueryReceiptDetailBoutiqueRealTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ReceiptDetailRealTimeController

> 路径前缀：无

### POST /receipt/query/receiptDetailRealTime
**入参（RequestBody）：** `QueryReceiptDetailRealTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryReceiptDetailRealTimeOut], "total": 0 } }`

### POST /receipt/export/receiptDetailRealTime
**入参（RequestBody）：** `QueryReceiptDetailRealTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## FullClassOperationController

> 路径前缀：无

### POST /operation/queryFullClassRate
**入参（RequestBody）：** `FullClassOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...FullClassOperationOut], "total": 0 } }`

---

## FullClassOperationExportController

> 路径前缀：无

### POST /operation/exportFullClassRate
**入参（RequestBody）：** `FullClassOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/exportFullClassRateDetail
**入参（RequestBody）：** `FullClassOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## FullClassTargetController

> 路径前缀：无

### POST /fullClassTarget/insert
**入参（RequestBody）：** `FullClassTargetInsertIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /fullClassTarget/update
**入参（RequestBody）：** `FullClassTargetUpdateIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /fullClassTarget/batch/update
**入参（RequestBody）：** `BatchUpdateFullClassTargetVo`

**响应体：** `{ "code": 0, "data": null }`

### POST /fullClassTarget/query
**入参（RequestBody）：** `QueryFullClassTargetVo`

**响应体：** `{ "code": 0, "data": { "records": [...FullClassTarget], "total": 0 } }`

### POST /fullClassTarget/export
**入参（RequestBody）：** `QueryFullClassTargetVo`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## MarketingAccountController

> 路径前缀：无

### POST /gos/marketing-account/bonus/flow/export
**入参（RequestBody）：** `MarketingAccountBonusIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /gos/marketing-account/bonus/export
**入参（RequestBody）：** `MarketingAccountBonusIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## WithdrawController

> 路径前缀：无

### POST /gos/withdraw/export
**入参（RequestBody）：** `WithdrawQueryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## ContinuedController（情报中心）

> 路径前缀：`/intelligence/continue`

### GET /intelligence/continue/yearAndTerm
**入参：** 无

**响应体：** `{ "code": 0, "data": [ { "year": "2024", "term": "秋季" } ] }`

### POST /intelligence/continue/condition
**入参（RequestBody）：** `ContinueFilterQueryIn`

**响应体：** `{ "code": 0, "data": { ...DirectorConditionContextOut } }`

### POST /intelligence/continue/query
**入参（RequestBody）：** `ContinueQueryIn`

**响应体：** `{ "code": 0, "data": { "records": [...ContinueQueryOut], "total": 0 } }`

### GET /intelligence/continue/query/active-classes
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员 ID |

**响应体：** `{ "code": 0, "data": { ...StudentActiveClassOut } }`

### GET /intelligence/continue/query/all-feedback
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| studentId | Long | 学员 ID |
| classId | Long | 班级 ID |

**响应体：** `{ "code": 0, "data": { ...EveryCourseFeedbackOut } }`

---

## ExternalInfoController

> 路径前缀：`/intelligence/external-info`

### POST /intelligence/external-info/statistics/list
**入参（RequestBody）：** `EternalInfoStatisticsSearchIn`

**响应体：** `{ "code": 0, "data": { "records": [...SchoolEternalInfoStatisticsOut], "total": 0 } }`

### POST /intelligence/external-info/statistics/export
**入参（RequestBody）：** `EternalInfoStatisticsSearchIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## FocusController

> 路径前缀：`/focus`

### POST /focus/query
**入参（RequestBody）：** `QueryFocusIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryFocusOut], "total": 0 } }`

---

## GeekSchoolController

> 路径前缀：`/intelligence/geek-school`

### POST /intelligence/geek-school/nearby
**入参（RequestBody）：** `NearbySchoolIn`

**响应体：** `{ "code": 0, "data": [ { ...GeekSchoolOut } ] }`

### POST /intelligence/geek-school/school-classes
**入参（RequestBody）：** `SchoolClassesIn`

**响应体：** `{ "code": 0, "data": [ { ...SchoolClassesOut } ] }`

### POST /intelligence/geek-school/query-by-range
**入参（RequestBody）：** `RangeQueryGeekSchoolIn`

**响应体：** `{ "code": 0, "data": { "list": [...GeekSchoolGisOut], "center": {...} } }`

### POST /intelligence/geek-school/user-school
**入参：** 无（从 Token 获取用户信息）

**响应体：** `{ "code": 0, "data": [ { ...GeekDepartmentOut } ] }`

### POST /intelligence/geek-school/user-school-info
**入参：** 无

**响应体：** `{ "code": 0, "data": [ { ...GeekDepartmentOut } ] }`

### POST /intelligence/geek-school/nearest-user-school
**入参（RequestBody）：** `NearbySchoolIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolOut } }`

### GET /intelligence/geek-school/this-and-next-year-terms
**入参：** 无

**响应体：** `{ "code": 0, "data": [ { "year": "2024", "term": "秋季" } ] }`

---

## HouseController

> 路径前缀：`/intelligence/house`

### POST /intelligence/house/query-by-range
**入参（RequestBody）：** `RangeQueryHouseIn`

**响应体：** `{ "code": 0, "data": { "list": [...HouseOut], "center": {...} } }`

### POST /intelligence/house/query-by-geek-school
**入参（RequestBody）：** `HouseGeekSchoolRelationQuerySchoolIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<HouseRelatedGeekSchoolDetailOut> } }`

### POST /intelligence/house/detail
**入参（RequestBody）：** `IdIn`（含 id 字段）

**响应体：** `{ "code": 0, "data": { ...HouseDetailOut } }`

### POST /intelligence/house/query
**入参（RequestBody）：** `HouseQueryIn`

**响应体：** `{ "code": 0, "data": [ { ...HouseDetailOut } ] }`

### POST /intelligence/house/exportAroundEstate
**入参（RequestBody）：** `HouseExportIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /intelligence/house/query/export
**入参（RequestBody）：** `HouseExportIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## MallController

> 路径前缀：`/intelligence/mall`

### POST /intelligence/mall/query-by-range
**入参（RequestBody）：** `RangeQueryMallIn`

**响应体：** `{ "code": 0, "data": { "list": [...MallOut], "center": {...} } }`

### POST /intelligence/mall/query-by-geek-school
**入参（RequestBody）：** `MallGeekSchoolRelationQuerySchoolIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<MallRelatedGeekSchoolDetailOut> } }`

---

## PublicSchoolController

> 路径前缀：`/intelligence/public-school`

### POST /intelligence/public-school/nearby
**入参（RequestBody）：** `NearbySchoolIn`

**响应体：** `{ "code": 0, "data": [ { ...SchoolOut } ] }`

### POST /intelligence/public-school/query
**入参（RequestBody）：** `SchoolIn`

**响应体：** `{ "code": 0, "data": [ { ...SchoolOut } ] }`

### POST /intelligence/public-school/query-student
**入参（RequestBody）：** `SchoolStudentIn`

**响应体：** `{ "code": 0, "data": [ { ...SchoolStudentOut } ] }`

### POST /intelligence/public-school/detail
**入参（RequestBody）：** `SchoolIn`

**响应体：** `{ "code": 0, "data": { ...SchoolOut } }`

### POST /intelligence/public-school/rating
**入参（RequestBody）：** `SchoolRatingIn`

**响应体：** `{ "code": 0, "data": [ { ...SchoolRatingOut } ] }`

### POST /intelligence/public-school/query-by-range
**入参（RequestBody）：** `RangeQuerySchoolIn`

**响应体：** `{ "code": 0, "data": { "list": [...SchoolDetailOut], "center": {...} } }`

### POST /intelligence/public-school/query-by-geek-school
**入参（RequestBody）：** `PublicSchoolGeekSchoolRelationQuerySchoolIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<PublicSchoolRelatedGeekSchoolDetailOut> } }`

### GET /intelligence/public-school/detail/student-num
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| schoolId | Long | 公立校 ID |

**响应体：** `{ "code": 0, "data": [ { ...PublicSchoolStudentData } ] }`

---

## PublicSchoolDetailController

> 路径前缀：`@RequestMapping`（无前缀，方法级绝对路径）

### POST /intelligence/public-school/mask-detail
**入参（RequestBody）：** `IdIn`

**响应体：** `{ "code": 0, "data": { ...SchoolDetailMaskedOut } }`（脱敏版详情）

### POST /intelligence/public-school/full-detail
**入参（RequestBody）：** `IdIn`

**响应体：** `{ "code": 0, "data": { ...SchoolDetailFullOut } }`（完整版详情）

### POST /intelligence/public-school/geek-students-last-term
**入参（RequestBody）：** `LastTermStudentQueryIn`

**响应体：** `{ "code": 0, "data": { "records": [...GeekStudentLastTermOut], "total": 0 } }`

### POST /intelligence/public-school/geek-students-last-term/export
**入参（RequestBody）：** `LastTermStudentQueryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /intelligence/public-school/geek-students-last-term/export-detail
**入参（RequestBody）：** `LastTermStudentQueryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## TrainingAgencyController

> 路径前缀：`/intelligence/training-agency`

### POST /intelligence/training-agency/query-by-range
**入参（RequestBody）：** `RangeQueryTrainingAgencyIn`

**响应体：** `{ "code": 0, "data": { "list": [...TrainingAgencyOut], "center": {...} } }`

### POST /intelligence/training-agency/query-by-geek-school
**入参（RequestBody）：** `PublicSchoolGeekSchoolRelationQuerySchoolIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<TrainingAgencyRelatedGeekSchoolDetailOut> } }`


---

## OperatorBusinessController

> 路径前缀：`/intelligence/operator/mall`

### POST /intelligence/operator/mall/query-by-geek-school
**入参（RequestBody）：** `MallOperatorQueryIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<MallRelatedGeekSchoolDetailOut> } }`

### POST /intelligence/operator/mall/analysis-present/people-flow
**入参（RequestBody）：** `MallDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...MallPeopleFlowOut } ] }`

---

## OperatorHouseController

> 路径前缀：`/intelligence/operator/house`

### POST /intelligence/operator/house/query-by-geek-school
**入参（RequestBody）：** `HouseOperatorQueryIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<HouseRelatedGeekSchoolDetailOut> } }`

### POST /intelligence/operator/house/analysis-present/student-source
**入参（RequestBody）：** `HouseDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...StudentSourceOut } ] }`

### POST /intelligence/operator/house/analysis-present/continue-rate
**入参（RequestBody）：** `HouseDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateOut } ] }`

### POST /intelligence/operator/house/analysis-present/eugenics-rate
**入参（RequestBody）：** `HouseDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...EugenicsRateOut } ] }`

---

## OperatorPublicSchoolController

> 路径前缀：`/intelligence/operator/public-school`

### POST /intelligence/operator/public-school/query-by-geek-school
**入参（RequestBody）：** `PublicSchoolOperatorQueryIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<PublicSchoolRelatedGeekSchoolDetailOut> } }`

### POST /intelligence/operator/public-school/analysis-present/student-source
**入参（RequestBody）：** `PublicSchoolDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...StudentSourceOut } ] }`

### POST /intelligence/operator/public-school/analysis-present/continue-rate
**入参（RequestBody）：** `PublicSchoolDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...ContinueRateOut } ] }`

### POST /intelligence/operator/public-school/analysis-present/eugenics-rate
**入参（RequestBody）：** `PublicSchoolDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...EugenicsRateOut } ] }`

### POST /intelligence/operator/public-school/analysis-present/geek-read-rate
**入参（RequestBody）：** `PublicSchoolDetailParamIn`

**响应体：** `{ "code": 0, "data": [ { ...PublicSchoolGeekReadRateOut } ] }`

---

## OperatorTrainingAgencyController

> 路径前缀：`/intelligence/operator/training-agency`

### POST /intelligence/operator/training-agency/query-by-geek-school
**入参（RequestBody）：** `TrainingAgencyOperatorQueryIn`

**响应体：** `{ "code": 0, "data": { ...GeekSchoolRelationData<TrainingAgencyRelatedGeekSchoolDetailOut> } }`

### POST /intelligence/operator/training-agency/analysis-present/agency-rate
**入参（RequestBody）：** `TrainingAgencyDetailRateParamIn`

**响应体：** `{ "code": 0, "data": [ { ...TrainingAgencyRateOut } ] }`

### POST /intelligence/operator/training-agency/analysis-present/agency-overview
**入参（RequestBody）：** `TrainingAgencyDetailRateParamIn`

**响应体：** `{ "code": 0, "data": [ { ...TrainingAgencyOverviewOut } ] }`


---

## JobLevelOperationController

> 路径前缀：无

### GET /operation/job-level/employee/get
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| employeeId | Long | 员工 ID |

**响应体：** `{ "code": 0, "data": { ...GetEmployeeJobLevelOut } }`

### POST /operation/job-level/rank/query
**入参（RequestBody）：** `QueryJobLevelRankIn`

**响应体：** `{ "code": 0, "data": { ...QueryJobLevelRankOut } }`

---

## JobLevelOperationExportController

> 路径前缀：无

### GET /operation/job-level/employee/low/new/person-time/export
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| employeeId | Long | 员工 ID |

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### GET /operation/job-level/employee/low/new/person-time/month/export
**入参（RequestParam）：** `employeeId`（Long）

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### GET /operation/job-level/employee/normal/new/person-time/export
**入参（RequestParam）：** `employeeId`（Long）

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/job-level/rank/export
**入参（RequestBody）：** `ExportJobLevelRankIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## ManageBroadController

> 路径前缀：`/manage/broad`

### POST /manage/broad/schoolTargetTrace
**入参（RequestBody）：** `TraceTargetIn`

**响应体：** `{ "code": 0, "data": { ...TraceTargetOut } }`

### POST /manage/broad/queryBusinessIndicatorRevenue
**入参（RequestBody）：** `QueryBusinessIndicatorIn`

**响应体：** `{ "code": 0, "data": [ { ...BusinessIndicator } ] }`

### POST /manage/broad/queryBusinessIndicatorCharge
**入参（RequestBody）：** `QueryBusinessIndicatorIn`

**响应体：** `{ "code": 0, "data": [ { ...BusinessIndicator } ] }`

### POST /manage/broad/queryBoutiqueUnattendance
**入参（RequestBody）：** `BoutiqueUnattendanceIn`

**响应体：** `{ "code": 0, "data": { ...BoutiqueUnattendanceOut } }`

### POST /manage/broad/queryPersonTimeCountBroad
**入参（RequestBody）：** `PersonTimeCountBroadIn`

**响应体：** `{ "code": 0, "data": { ...PersonTimeCountBroadOut } }`

### POST /manage/broad/newPeopleRank
**入参（RequestBody）：** `NewPeopleRankIn`

**响应体：** `{ "code": 0, "data": [ { ...NewPeopleRankOut } ] }`

### POST /manage/broad/exportNewPeopleRank
**入参（RequestBody）：** `NewPeopleRankIn`

**响应体：** 文件下载（直接流式输出）

### POST /manage/broad/normalStructure
**入参（RequestBody）：** `StructureIn`

**响应体：** `{ "code": 0, "data": [ { ...StructureOut } ] }`

### POST /manage/broad/consultantClassValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** `{ "code": 0, "data": [ { ...ConsultantValueOut } ] }`

### POST /manage/broad/exportConsultantClassValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** 文件下载（直接流式输出）

### POST /manage/broad/consultantBoutiqueValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** `{ "code": 0, "data": [ { ...ConsultantValueOut } ] }`

### POST /manage/broad/exportConsultantBoutiqueValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** 文件下载（直接流式输出）

### POST /manage/broad/consultantVValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** `{ "code": 0, "data": [ { ...ConsultantVValueOut } ] }`

### POST /manage/broad/exportConsultantVValueRank
**入参（RequestBody）：** `ConsultantQuery`

**响应体：** 文件下载（直接流式输出）

### POST /manage/broad/qualityQuotaContinue
**入参（RequestBody）：** `QualityQuotaContinueIn`

**响应体：** `{ "code": 0, "data": { ...QualityQuotaOut } }`

### POST /manage/broad/qualityQuotaNps
**入参（RequestBody）：** `QualityQuotaNpsIn`

**响应体：** `{ "code": 0, "data": { ...QualityQuotaNpsOut } }`

### POST /manage/broad/entrance
**入参（RequestBody）：** `EntranceIn`

**响应体：** `{ "code": 0, "data": { ...EntranceOut } }`


---

## BoutiquePersonTimeController

> 路径前缀：无

### POST /persontime/boutique
**入参（RequestBody）：** `BoutiquePersonTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...BoutiquePersonTimeOut], "total": 0 } }`

### POST /persontime/boutique/dayDiff
**入参（RequestBody）：** `BoutiquePersonTimeDayDiffIn`

**响应体：** `{ "code": 0, "data": { "records": [...BoutiquePersonTime], "total": 0 } }`

---

## BoutiquePersonTimeDingDingController

> 路径前缀：无

### POST /person-time/boutique/ding-ding/count
**入参（RequestBody）：** `BoutiquePersonTimeCountIn`

**响应体：** `{ "code": 0, "data": { ...BoutiquePersonTimeCountOut } }`

### POST /person-time/boutique/ding-ding/trend
**入参（RequestBody）：** `BoutiquePersonTimeTrendIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiquePersonTimeTrendOut } ] }`

### POST /person-time/boutique/ding-ding/detail
**入参（RequestBody）：** `BoutiquePersonTimeDetailIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiquePersonTimeDetailOut } ] }`

---

## BoutiquePersonTimeExportController

> 路径前缀：无

### POST /export/persontime/boutique
**入参（RequestBody）：** `BoutiquePersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/boutique/detail
**入参（RequestBody）：** `BoutiquePersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/boutique/dayDiff
**入参（RequestBody）：** `BoutiquePersonTimeDayDiffIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowPersonTimeCollectBySchoolAreaController

> 路径前缀：无

### POST /person-time/low/collect-by-school-area/query
**入参（RequestBody）：** `QueryLowPersonTimeCollectBySchoolAreaIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryLowPersonTimeCollectBySchoolAreaOut], "total": 0 } }`

### POST /person-time/low/collect-by-school-area/export
**入参（RequestBody）：** `QueryLowPersonTimeCollectBySchoolAreaIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### GET /person-time/low/collect-by-school-area/target-template
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| year | Integer | 年份 |

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /person-time/low/collect-by-school-area/import-target
**入参（RequestParam）：** `file`（MultipartFile）

**响应体：** `{ "code": 0, "data": null }`

---

## LowPersonTimeController

> 路径前缀：`/persontime/low`

### POST /persontime/low/jyy
**入参（RequestBody）：** `LowPersonTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...LowPersonTimeOut], "total": 0 } }`

### POST /persontime/low/jyy/v2
**入参（RequestBody）：** `LowPersonTimeInV2`

**响应体：** `{ "code": 0, "data": { "records": [...LowPersonTimeOutV2], "total": 0 } }`

### POST /persontime/low/enrollment-rate
**入参（RequestBody）：** `LowEnrollmentRateIn`

**响应体：** `{ "code": 0, "data": { "records": [...LowEnrollmentRateOut], "total": 0 } }`

---

## LowPersonTimeDingDingController

> 路径前缀：无

### POST /person-time/low/ding-ding/count
**入参（RequestBody）：** `LowPersonTimeCountIn`

**响应体：** `{ "code": 0, "data": { ...LowPersonTimeCountOut } }`

### POST /person-time/low/ding-ding/trend
**入参（RequestBody）：** `LowPersonTimeTrendIn`

**响应体：** `{ "code": 0, "data": [ { ...LowPersonTimeTrendOut } ] }`

### POST /person-time/low/ding-ding/detail
**入参（RequestBody）：** `LowPersonTimeDetailIn`

**响应体：** `{ "code": 0, "data": [ { ...LowPersonTimeDetailOut } ] }`

---

## LowPersonTimeExportController

> 路径前缀：`/export/persontime/low`

### POST /export/persontime/low/count
**入参（RequestBody）：** `LowPersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/low/detail
**入参（RequestBody）：** `LowPersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/low/count/v2
**入参（RequestBody）：** `LowPersonTimeInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/low/detail/v2
**入参（RequestBody）：** `LowPersonTimeInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/low/enrollment-rate
**入参（RequestBody）：** `LowEnrollmentRateIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/low/enrollment-rate/detail
**入参（RequestBody）：** `LowEnrollmentRateIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## NormalAndBoutiquePersonTimeCollectBySchoolAreaController

> 路径前缀：无

### POST /person-time/normal-and-boutique/collect-by-school-area/query
**入参（RequestBody）：** `QueryNormalAndBoutiquePersonTimeCollectBySchoolAreaIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryNormalAndBoutiquePersonTimeCollectBySchoolAreaOut], "total": 0 } }`

### POST /person-time/normal-and-boutique/collect-by-school-area/export
**入参（RequestBody）：** `QueryNormalAndBoutiquePersonTimeCollectBySchoolAreaIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### GET /person-time/normal-and-boutique/collect-by-school-area/config-query
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| schoolType | String | 校区类型 |

**响应体：** `{ "code": 0, "data": [ { ...QueryNormalAndBoutiquePersonTimeCollectBySchoolAreaConfigOut } ] }`

### POST /person-time/normal-and-boutique/collect-by-school-area/config-save
**入参（RequestBody）：** `SaveNormalAndBoutiquePersonTimeCollectBySchoolAreaConfigIn`

**响应体：** `{ "code": 0, "data": null }`

---

## PersonTimeBigScreenController

> 路径前缀：`/persontime`

### POST /persontime/bigScreen
**入参（RequestBody）：** `PersonTimeOfBigScreenIn`

**响应体：** `{ "code": 0, "data": { ...BigScreenPersonTimeOut } }`

---

## PersonTimeDingDingController

> 路径前缀：`/persontime`

### POST /persontime/ding-ding/all
**入参（RequestBody）：** `PersonTimeOfDingDingAllIn`

**响应体：** `{ "code": 0, "data": { ...DingDingAllPersonTimeOut } }`

### POST /persontime/dingdingCount
**入参（RequestBody）：** `PersonTimeOfDingDingCountIn`

**响应体：** `{ "code": 0, "data": { ...DingDingCountPersonTimeOut } }`

### POST /persontime/dingdingTrend
**入参（RequestBody）：** `PersonTimeOfDingDingTrendIn`

**响应体：** `{ "code": 0, "data": [ { ...DingDingTrendPersonTimeOut } ] }`

### POST /persontime/dingdingDetail
**入参（RequestBody）：** `PersonTimeOfDingDingDetailIn`

**响应体：** `{ "code": 0, "data": [ { ...DingDingDetailPersonTimeOut } ] }`

---

## PersonTimeExportController

> 路径前缀：`/export/persontime`

### POST /export/persontime/count
**入参（RequestBody）：** `PersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/detail
**入参（RequestBody）：** `PersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/count/v2
**入参（RequestBody）：** `PersonTimeInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/detail/v2
**入参（RequestBody）：** `PersonTimeInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## PersonTimeJYYController

> 路径前缀：`/persontime`

### POST /persontime/jyy
**入参（RequestBody）：** `PersonTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...PersonTimeOut], "total": 0 } }`

---

## PersonTimeV2Controller

> 路径前缀：无

### POST /personTime/jyy/v2
**入参（RequestBody）：** `PersonTimeInV2`

**响应体：** `{ "code": 0, "data": { "records": [...PersonTimeOutV2], "total": 0 } }`

---

## PersonTimeV3Controller

> 路径前缀：无

### POST /person-time/jyy/v3
**入参（RequestBody）：** `QueryPersonTimeOfJyyInV3`

**响应体：** `{ "code": 0, "data": { "records": [...QueryPersonTimeOfJyyOutV3], "total": 0 } }`

### POST /person-time/jyy/export/v3
**入参（RequestBody）：** `QueryPersonTimeOfJyyInV3`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /person-time/detail/jyy/export/v3
**入参（RequestBody）：** `QueryPersonTimeOfJyyInV3`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## SpecialPersonTimeController

> 路径前缀：`/persontime/special`

### POST /persontime/special/jyy
**入参（RequestBody）：** `SpecialPersonTimeIn`

**响应体：** `{ "code": 0, "data": { "records": [...SpecialPersonTimeOut], "total": 0 } }`

---

## SpecialPersonTimeDingDingController

> 路径前缀：无

### POST /person-time/special/ding-ding/count
**入参（RequestBody）：** `SpecialPersonTimeCountIn`

**响应体：** `{ "code": 0, "data": { ...SpecialPersonTimeCountOut } }`

---

## SpecialPersonTimeExportController

> 路径前缀：`/export/persontime/special`

### POST /export/persontime/special/count
**入参（RequestBody）：** `SpecialPersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /export/persontime/special/detail
**入参（RequestBody）：** `SpecialPersonTimeIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## SpecialPersonTimeV2Controller

> 路径前缀：无

### POST /person-time/special/jyy/v2
**入参（RequestBody）：** `QuerySpecialPersonTimeOfJyyInV2`

**响应体：** `{ "code": 0, "data": { "records": [...QuerySpecialPersonTimeOfJyyOutV2], "total": 0 } }`

### POST /person-time/special/jyy/export/v2
**入参（RequestBody）：** `QuerySpecialPersonTimeOfJyyInV2`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## StudentController

> 路径前缀：无

### POST /profile/student/export
**入参（RequestBody）：** `QueryStudentInfoIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## BoutiqueRefundRateDingDingDataController

> 路径前缀：无

### POST /ding-ding/data/boutique/query/refund/rate/sum
**入参（RequestBody）：** `BoutiqueRefundRateSumDataIn`

**响应体：** `{ "code": 0, "data": { ...BoutiqueRefundRateSumDataOut } }`

### POST /ding-ding/data/boutique/query/refund/rate/big/area
**入参（RequestBody）：** `BoutiqueRefundRateBigAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiqueRefundRateBigAreaDataOut } ] }`

### POST /ding-ding/data/boutique/query/refund/rate/area
**入参（RequestBody）：** `BoutiqueRefundRateAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...BoutiqueRefundRateAreaDataOut } ] }`

---

## BoutiqueReturnedController

> 路径前缀：无

### POST /boutique/returned/selectReturned
**入参（RequestBody）：** `QueryBoutiqueReturnedIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryBoutiqueReturnedOut], "total": 0 } }`

### POST /boutique/returned/exportList
**入参（RequestBody）：** `QueryBoutiqueReturnedIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /boutique/returned/exportDetail
**入参（RequestBody）：** `QueryBoutiqueReturnedIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## LowRefundRateDingDingDataController

> 路径前缀：无

### POST /ding-ding/data/low/query/refund/rate/sum
**入参（RequestBody）：** `LowRefundRateSumDataIn`

**响应体：** `{ "code": 0, "data": { ...LowRefundRateSumDataOut } }`

### POST /ding-ding/data/low/query/refund/rate/big/area
**入参（RequestBody）：** `LowRefundRateBigAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...LowRefundRateBigAreaDataOut } ] }`

### POST /ding-ding/data/low/query/refund/rate/area
**入参（RequestBody）：** `LowRefundRateAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...LowRefundRateAreaDataOut } ] }`

---

## LowRefundRateOperationController

> 路径前缀：无

### POST /operation/query/low/refund/rate
**入参（RequestBody）：** `LowRefundRateOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...LowRefundRateOperationOut], "total": 0 } }`

---

## LowRefundRateOperationExportController

> 路径前缀：无

### POST /operation/export/low/refund/rate
**入参（RequestBody）：** `LowRefundRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/low/refund/rate/detail
**入参（RequestBody）：** `LowRefundRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## RefundRateDingDingDataController

> 路径前缀：无

### POST /data/query/refund/rate/sum
**入参（RequestBody）：** `RefundRateSumDataIn`

**响应体：** `{ "code": 0, "data": { ...RefundRateSumDataOut } }`

### POST /data/query/refund/rate/big/area
**入参（RequestBody）：** `RefundRateBigAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...RefundRateBigAreaDataOut } ] }`

### POST /data/query/refund/rate/area
**入参（RequestBody）：** `RefundRateAreaDataIn`

**响应体：** `{ "code": 0, "data": [ { ...RefundRateAreaDataOut } ] }`

---

## RefundRateOperationController

> 路径前缀：无

### POST /operation/query/refund/rate
**入参（RequestBody）：** `RefundRateOperationIn`

**响应体：** `{ "code": 0, "data": { "records": [...RefundRateOperationOut], "total": 0 } }`

---

## RefundRateOperationExportController

> 路径前缀：无

### POST /operation/export/refund/rate
**入参（RequestBody）：** `RefundRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /operation/export/refund/rate/detail
**入参（RequestBody）：** `RefundRateOperationIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## StudentLessonRefundRateController

> 路径前缀：无

### POST /lesson/query/refund/rate
**入参（RequestBody）：** `RefundRateLessonIn`

**响应体：** `{ "code": 0, "data": { "records": [...RefundRateLessonOut], "total": 0 } }`

### POST /lesson/export/refund/rate
**入参（RequestBody）：** `RefundRateLessonIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /lesson/export/refund/rate/detail
**入参（RequestBody）：** `RefundRateLessonIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`


---

## MonthTargetController

> 路径前缀：`/target/month`

### POST /target/month/uploadModel
**入参（RequestParam）：** `file`（MultipartFile）

**响应体：** `{ "code": 0, "data": null }`

### GET /target/month/downloadModel
**入参：** 无

**响应体：** 文件下载（Excel 模板）

### POST /target/month/targetImport
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| file | MultipartFile | 导入文件 |
| year | Integer | 年份 |
| month | Integer | 月份 |

**响应体：** `{ "code": 0, "data": null }`

### POST /target/month/queryMonthTargets
**入参（RequestBody）：** `QueryMonthIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryMonthOut], "total": 0 } }`

### POST /target/month/exportMonthTargets
**入参（RequestBody）：** `QueryMonthIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### POST /target/month/traceSchool
**入参（RequestBody）：** `TraceMonthIn`

**响应体：** `{ "code": 0, "data": [ { ...TraceMonthOut } ] }`

### POST /target/month/traceRegion
**入参（RequestBody）：** `TraceMonthIn`

**响应体：** `{ "code": 0, "data": [ { ...TraceMonthOut } ] }`

---

## TargetDateRangeConfigController

> 路径前缀：无

### POST /target/date/range/update
**入参（RequestBody）：** `TargetDateRangeConfigVo`

**响应体：** `{ "code": 0, "data": true }`

### GET /target/date/range/query
**入参：** 无

**响应体：** `{ "code": 0, "data": { ...TargetDateRangeConfigVo } }`

---

## TargetManageController

> 路径前缀：`/target/manage`

### POST /target/manage/addNewSchool
**入参（RequestBody）：** `QuerySchoolTargetIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/queryTargetManage
**入参（RequestBody）：** `QueryTargetManageIn`

**响应体：** `{ "code": 0, "data": [ { ...QueryTargetManageOut } ] }`

### POST /target/manage/saveTargetManage
**入参（RequestBody）：** `List<SaveTargetManageIn>`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/queryTargetManageConfirm
**入参（RequestBody）：** `QueryTargetManageConfirmIn`

**响应体：** `{ "code": 0, "data": { ...QueryTargetManageConfirmOut } }`

### POST /target/manage/updateTargetManageStatus
**入参（RequestBody）：** `UpdateTargetManageStatusIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/querySchoolTarget
**入参（RequestBody）：** `QuerySchoolTargetIn`

**响应体：** `{ "code": 0, "data": [ { ...QuerySchoolTargetOut } ] }`

### POST /target/manage/saveSchoolTarget
**入参（RequestBody）：** `List<SaveSchoolTargetIn>`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/querySchoolLittleTarget
**入参（RequestBody）：** `QuerySchoolTargetIn`

**响应体：** `{ "code": 0, "data": [ { ...QuerySchoolLittleTargetOut } ] }`

### POST /target/manage/saveSchoolLittleTarget
**入参（RequestBody）：** `List<SaveSchoolLittleTargetIn>`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/querySchoolLowTarget
**入参（RequestBody）：** `QuerySchoolTargetIn`

**响应体：** `{ "code": 0, "data": { ...QueryTargetManageOut } }`

### POST /target/manage/saveSchoolLowTarget
**入参（RequestBody）：** `SaveTargetManageIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/querySchoolRevenueTarget
**入参（RequestBody）：** `QuerySchoolTargetIn`

**响应体：** `{ "code": 0, "data": { ...QueryTargetManageOut } }`

### POST /target/manage/saveSchoolRevenueTarget
**入参（RequestBody）：** `SaveTargetManageIn`

**响应体：** `{ "code": 0, "data": null }`

### POST /target/manage/exportSchoolTarget
**入参（RequestBody）：** `ExportSchoolTargetIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## TargetTraceController

> 路径前缀：`/target/trace`

### POST /target/trace/queryRegion
**入参（RequestBody）：** `TraceTargetIn`

**响应体：** `{ "code": 0, "data": [ { ...TraceTargetOut } ] }`

### POST /target/trace/querySchool
**入参（RequestBody）：** `TraceTargetIn`

**响应体：** `{ "code": 0, "data": [ { ...TraceTargetOut } ] }`

---

## YearTargetController

> 路径前缀：`/target/year`

### POST /target/year/downloadModel
**入参（RequestBody）：** `QueryYearIn`

**响应体：** 文件下载（Excel 模板）

### POST /target/year/targetImport
**入参（RequestParam）：** `file`（MultipartFile）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`

### POST /target/year/queryYearTargets
**入参（RequestBody）：** `QueryYearIn`

**响应体：** `{ "code": 0, "data": { "records": [...QueryYearOut], "total": 0 } }`

### POST /target/year/exportYearTargets
**入参（RequestBody）：** `QueryYearIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

### GET /target/year/confirmData
**入参（RequestParam）：**
| 参数 | 类型 | 说明 |
|------|------|------|
| bigAreaId | Long | 大区 ID |
| year | Integer | 年份 |

**响应体：** `{ "code": 0, "data": null }`

### GET /target/year/cancelData
**入参（RequestParam）：** `bigAreaId`（Long）、`year`（Integer）

**响应体：** `{ "code": 0, "data": null }`


---

## MonthlyTsrController

> 路径前缀：无（师生比月度报表）

### POST /teacher-student-ratio-month/query
**入参（RequestBody）：** `TsrMonthlyQueryIn`

**响应体：** `{ "code": 0, "data": { "records": [...TsrMonthlyQueryOut], "total": 0 } }`

### POST /teacher-student-ratio-month/export
**入参（RequestBody）：** `TsrMonthlyQueryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## SchemaTsrController

> 路径前缀：无（师生比方案报表）

### POST /teacher-student-ratio-schema/query
**入参（RequestBody）：** `TsrSchemaQueryIn`

**响应体：** `{ "code": 0, "data": { "records": [...TsrQueryResult], "total": 0 } }`

### POST /teacher-student-ratio-schema/export
**入参（RequestBody）：** `TsrSchemaQueryIn`

**响应体：** `{ "code": 0, "data": <exportTaskId: Long> }`

---

## TsrScheduleController

> 路径前缀：无（师生比定时任务触发）

### POST /teacher-student-ratio-schema/update
**入参：** 无（手动触发方案数据更新）

**响应体：** `{ "code": 0, "data": null }`

### POST /teacher-student-ratio-monthly/update
**入参：** 无（手动触发月度数据更新）

**响应体：** `{ "code": 0, "data": null }`

---

## WorkBenchController

> 路径前缀：无

### POST /dashboard/approve
**入参（RequestBody）：** `WorkBenchIn`

**响应体：** `{ "code": 0, "data": { "records": [...ApproveToMeOut], "total": 0 } }`

### POST /dashboard/apply
**入参（RequestBody）：** `WorkBenchIn`

**响应体：** `{ "code": 0, "data": { "records": [...MyApplyOut], "total": 0 } }`

### POST /dashboard/classScheduleOverview
**入参（RequestBody）：** `ScheduleIn`

**响应体：** `{ "code": 0, "data": { "records": [...ClassScheduleOverviewDo], "total": 0 } }`

### GET /dashboard/welcome
**入参：** 无

**响应体：** `{ "code": 0, "data": { ...WelcomeOut } }`

---

*文档生成时间：自动扫描 `D:\GEEKprojects\report-form\service-report-form\src` 下所有 Controller 文件提取*
*共覆盖约 100 个 Controller 类，250+ 个接口*
