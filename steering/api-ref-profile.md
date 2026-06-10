---
inclusion: manual
---

# service-profile API 接口参考

> 自动扫描生成，来源：`D:\GEEKprojects\profile\service-profile\src`
> 统一响应格式：`{ "code": 0, "data": {...}, "message": "success" }`

---

## StudentController

基础路径：`/students`

### GET /students/studentInfo
**说明：** 模糊查询学生信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentName | String | 是 | 学生姓名关键词 |
| usePosition | String | 否 | 使用场景（signUp=报名场景） |
| phoneNum | String | 否 | 手机号 |
| schoolAreaId | Long | 否 | 校区ID |
| type | Integer | 否 | 类型 |
| newBoutique | Boolean | 否 | 是否新精品 |
| pageNum | int | 是 | 当前页 |
| pageSize | int | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [{ "studentId": 1, "studentName": "张三", "studentNo": 10001 }] } }
```

### POST /students/searchStudent
**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| searchKey | String | 是 | 搜索关键词 |
| schoolAreaIds | List&lt;Long&gt; | 否 | 校区ID列表 |
| allStatus | Boolean | 否 | 是否查询所有状态 |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "studentNo": 10001 }] }
```

### POST /students/manySchoolStudentInfo
**说明：** 查询多校区学生信息

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentName | String | 否 | 学生姓名 |
| schoolAreaIds | List&lt;Long&gt; | 否 | 校区ID列表 |
| pageNum | int | 是 | 当前页 |
| pageSize | int | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [...] } }
```

### POST /students/student/queryByCondition
**入参（RequestBody）：** StudentDetail（学生详情对象，含 studentId、studentName、attendGrade 等字段）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### POST /students/add
**说明：** 新增学生

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentPrimPhoneNo | String | 是 | 主手机号 |
| studentName | String | 是 | 学生姓名 |
| schoolAreaId | Long | 否 | 校区ID |
| ...其他学生信息字段 | - | - | - |

**响应体：**
```json
{ "code": 0, "data": { "studentId": 1001, "studentNo": 20001 } }
```

### GET /students/queryByUser
**说明：** 根据当前登录用户查询关联学生

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三" }] }
```

### GET /students/queryByUserId
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | Long | 是 | 用户ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三" }] }
```

### PUT /students/updateStudentPic
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentPic | String | 是 | 头像URL |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /students/queryById
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "studentId": 1, "studentName": "张三", "studentNo": 10001, "introducer": "李四", "showIntroducer": true } }
```

### POST /students/valideSameStudentInfo
**说明：** 验证是否存在相同学生信息

**入参（RequestBody）：** Map（含 studentPrimPhoneNo、studentName 等字段）

**响应体：**
```json
{ "code": 0, "data": { "exist": false } }
```

### GET /students/querySimpleInfoByNo
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentNo | Long | 是 | 学号 |

**响应体：**
```json
{ "code": 0, "data": { "studentId": 1, "studentName": "张三", "studentNo": 10001 } }
```

### POST /students/update
**说明：** 修改学生基本信息

**入参（RequestBody）：** StudentDetail（含 studentId 必填，其余字段按需传入）

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /students/grade/isModifiable
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

### POST /students/grade/modify
**说明：** 修改学生年级

**入参（RequestBody）：** `{ "studentId": 1, "attendGrade": "三年级" }`

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /students/check/message
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "phone": true, "address": false } }
```

---

## StudentClassController

基础路径：`/student/class`

### GET /student/class/detail
**说明：** 查询学生班级明细

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班", "status": 1 }] }
```

### POST /student/class/getAllClass
**说明：** 查询学生所有班级

**入参（RequestBody）：**
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolAreaId | Long | 否 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班", "remainNum": 10.0 }] }
```

---

## StudentAdministrationController

基础路径：`/student/administration`

### POST /student/administration/classes
**说明：** 根据班级ID查询学员明细

**入参（RequestBody）：** ClassesQueryVo
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentName | String | 否 | 学生姓名 |
| pageNum | int | 否 | 当前页 |
| pageSize | int | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "total": 30, "list": [{ "studentId": 1, "studentName": "张三", "remainNum": 10.0 }] } }
```

### POST /student/administration/classes/export
**说明：** 导出班级学员明细

**入参（RequestBody）：** ClassesQueryVo（同上）

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

### POST /student/administration/classes/student
**说明：** 根据班级ID和学生姓名查询

**入参（RequestBody）：** ClassesQueryVo（含 classId、studentName）

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三" }] }
```

### GET /student/administration/exam/student/id
**说明：** 根据学生ID查询考试轨迹信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "examId": 1, "examName": "期末考试", "score": 95 }] }
```

### GET /student/administration/labels/student/id
**说明：** 根据学生ID查询学生标签信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "wechatGroups": [...], "labels": [...] } }
```

---

## StudentInputController

基础路径：`/students/input`

### POST /students/input/save
**说明：** 新增学生录入信息

**入参（RequestBody）：** Map（含学生录入相关字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /students/input/get
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| phone | String | 是 | 手机号 |

**响应体：**
```json
{ "code": 0, "data": "{...}" }
```

---

## ChangeClassController（批量转班）

基础路径：`/classChange`

### GET /classChange/student
**说明：** 查询转班学生列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "expenseDetails": [...] }] }
```

### POST /classChange/detail
**说明：** 查询转班费用课时详情

**入参（RequestBody）：** ChangeClassDetail
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classOutId | Long | 是 | 转出班级ID |
| studentIdList | List&lt;Long&gt; | 是 | 学生ID列表 |

**响应体：**
```json
{ "code": 0, "data": { "1001": [{ "expenseDetailId": 1, "remainNum": 10.0 }] } }
```

### POST /classChange/change
**说明：** 批量转班

**入参（RequestBody）：** ClassChangeParam
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classOutId | Long | 是 | 转出班级ID |
| classInId | Long | 是 | 转入班级ID |
| expenseDetailInfo | Map&lt;Long, List&gt; | 是 | 学生费用课时信息 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /classChange/query
**说明：** 查询转班记录

**入参（RequestBody）：** QueryClassChange（含 classId、pageNum、pageSize 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 10, "list": [...] } }
```

### POST /classChange/export
**说明：** 导出转班记录

**入参（RequestBody）：** QueryClassChange

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

### POST /classChange/query/class
**说明：** 转出班级查询

**入参（RequestBody）：** QueryClassChange

**响应体：**
```json
{ "code": 0, "data": [...] }
```

---

## ReturnController（退费/结转）

基础路径：`/finance`

### GET /finance/refund/query
**说明：** 查询可退费信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolArea | Long | 是 | 校区ID |
| studentStatus | Integer | 是 | 学生状态 |
| type | String | 否 | 类型 |

**响应体：**
```json
{ "code": 0, "data": [{ "orderId": "ORD001", "remainNum": 10.0, "originalRouteFlag": false }] }
```

### GET /finance/carryover/query
**说明：** 查询可结转信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolArea | Long | 是 | 校区ID |
| studentStatus | Integer | 是 | 学生状态 |

**响应体：**
```json
{ "code": 0, "data": [{ "orderId": "ORD001", "remainNum": 10.0 }] }
```

### POST /finance/return/refund
**说明：** 新增退费

**入参（RequestBody）：** ReturnResultVo
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| returnQueryResultList | List | 是 | 退费明细列表 |
| remark | String | 否 | 备注 |

**响应体：** 无返回体（void）

### POST /finance/apply/refund
**说明：** 申请退费

**入参（RequestBody）：** ReturnResultVo（同上）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/apply/carryover
**说明：** 班课发起结转申请

**入参（RequestBody）：** ReturnResultVo（含 handleType 字段区分结转方式）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/apply/carryover1
**说明：** 精品发起结转申请

**入参（RequestBody）：** ReturnResultVo（含 returnQueryResultList2、handleType）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/resubmit
**说明：** 重新提交退费/结转申请

**入参（RequestBody）：** ReturnResultVo（含 returnId）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/approve/refund
**说明：** 审批退费/结转

**入参（RequestBody）：** ReturnResultVo（含 approveStatus、approverId、type）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/callbackPayStatusToKingdee
**说明：** 金蝶回写银行付款状态

**入参（RequestBody）：** FinanceToKingdeeDTO

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /finance/return/carryover
**说明：** 新增结转

**入参（RequestBody）：** ReturnResultVo（含 handleType、returnId）

**响应体：** 无返回体（void）

---

## AttendanceController（点名）

基础路径：`/attendances`

### POST /attendances/schedules/updateBindLectureId
**说明：** 更新课次绑定讲次ID

**入参（RequestBody）：** ClassScheduleLectureDto（含 classScheduleId、lectureId）

**响应体：** 无返回体（void）

### GET /attendances/indexs/max
**说明：** 获取最大课次序号

**响应体：**
```json
{ "code": 0, "data": 25 }
```

### POST /attendances/schedules/scheduleId
**说明：** 插入点名数据（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |
| lectureId | Long | 否 | 讲次ID |
| push | Boolean | 否 | 是否推送（默认false） |

**入参（RequestBody）：** List&lt;Map&gt;（每条含 studentId、attendanceType 等）

**响应体：** 无返回体（void）

### POST /attendances/yingXun/schedules/att
**说明：** 营训课点名/计费

**入参（RequestBody）：** YingXunAttendanceIn（含 classScheduleId、attendance 列表）

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /attendances/yingXun/queries
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "chargeNum": 1.0 }] }
```

### GET /attendances/reports
**说明：** 查询考勤数据

**入参（RequestParam）：** Map（含 teacherId、startTime、endTime、pageNum、pageSize 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [...] } }
```

### POST /attendances/batch/update
**说明：** 批量补课/补点名

**入参（RequestBody）：** List&lt;Map&gt;（含 studentId、scheduleId、attendanceType 等）

**响应体：** 无返回体（void）

### GET /attendances/queries
**说明：** 查询某次课课消详情

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "chargeNum": 1.0, "attendanceType": "出勤" }] }
```

### GET /attendances/attendances-records/queries
**说明：** 查询某次课出勤详情

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### PATCH /attendances/charge/scheduleId
**说明：** 课消计费（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |

**入参（RequestBody）：** List&lt;Long&gt;（学生ID列表）

**响应体：** 无返回体（void）

### GET /attendances/type
**说明：** 根据班级类型查询点名类型

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "type": "出勤", "code": 1 }] }
```

### POST /attendances/manualRollCall
**说明：** 手动补点名

**入参（RequestBody）：** List&lt;ManualRollCallDto&gt;（含 studentId、scheduleId、attendanceType）

**响应体：** 无返回体（void）

---

## MembershipController（花名册）

基础路径：`/memberships`

### POST /memberships/classes/queryClassStudentInfo
**说明：** 查询班级花名册

**入参（RequestBody）：** QueryStudentInfoIn2
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentName | String | 否 | 学生姓名 |
| pageNum | int | 否 | 当前页 |
| pageSize | int | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "remainNum": 10.0 }] }
```

### GET /memberships/classes/classId
**说明：** 查询班级学生名单（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| pageNum | int | 否 | 当前页 |
| pageSize | int | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "total": 30, "list": [...] } }
```

### POST /memberships/classes/exportClassStudentInfo
**说明：** 导出班级学员信息

**入参（RequestBody）：** QueryStudentInfoIn2

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

### GET /memberships/schedules/classScheduleId
**说明：** 查询某节课上课学生名单（含调入/调出）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "transferIn": false }] }
```

### GET /memberships/{studentId}/history
**说明：** 查询学生历史班级信息

**入参（PathVariable）：** studentId（学生ID）

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [...] } }
```

### GET /memberships/student/currentClass
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班" }] }
```

### GET /memberships/overview
**说明：** 查询老师所有学生

**入参（RequestParam）：** TeacherStudentIn（teacherId 从 token 获取）

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [...] } }
```

### GET /memberships/students/continueStatus
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentIds | String | 是 | 学生ID列表（逗号分隔） |

**响应体：**
```json
{ "code": 0, "data": { "1001": "续报", "1002": "未续报" } }
```

### POST /memberships/classes/queryClassStudentAndContinue
**说明：** 查询班级花名册和续报信息

**入参（RequestBody）：** QueryStudentInfoIn2

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "continueStatus": "续报" }] }
```

### POST /memberships/classes/queryStudentCommunicate
**说明：** 查询学生沟通记录

**入参（RequestBody）：** StudentCommunicateQueryIn（含 studentId、classId）

**响应体：**
```json
{ "code": 0, "data": { "records": [...] } }
```

### POST /memberships/classes/exportClassStudentAndContinue
**说明：** 导出班级花名册和续报信息

**入参（RequestBody）：** QueryStudentInfoIn2

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

---

## TransferRecordController（调课）

基础路径：无（直接挂根路径）

### GET /transfer-records/students/{studentId}
**说明：** 查询学生调课记录

**入参（PathVariable）：** studentId（学生ID）
**入参（RequestParam）：** Map（含 pageNum、pageSize 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 10, "list": [...] } }
```

### GET /transfer-records/classes/{classId}/out
**说明：** 查询班级调出记录

**入参（PathVariable）：** classId（班级ID）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### POST /transfer-records
**说明：** 调课

**入参（RequestBody）：** Map（含 studentId、classOutId、classInId、scheduleId 等）

**响应体：** 无返回体（void）

### GET /classes/{classId}/schedules
**说明：** 获取调出课次

**入参（PathVariable）：** classId
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### DELETE /transfer-records/{recordId}
**说明：** 撤销调课

**入参（PathVariable）：** recordId（调课记录ID）

**响应体：** 无返回体（void）

### DELETE /transfer-records/logic/{recordId}
**说明：** 删除调课记录（逻辑删除）

**入参（PathVariable）：** recordId

**响应体：** 无返回体（void）

### GET /transfer-records/suitableclasses/{scheduleId}
**说明：** 查询满足条件的调出班级

**入参（PathVariable）：** scheduleId
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| schoolId | Long | 否 | 学校ID |
| pageNum | int | 否 | 当前页 |
| pageSize | int | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [...] } }
```

---

## TimetableController（课表）

基础路径：无（直接挂根路径）

### GET /teachers/timetables/queries
**说明：** 查询老师排课计划（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 是 | 老师ID |
| startTime | String | 否 | 开始时间 |
| endTime | String | 否 | 结束时间 |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /teachers/teacherId/classes
**说明：** 查询老师所教班级（新版）

**入参（RequestParam）：** Map（含 teacherId）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### POST /teachers/classes/contidion
**说明：** 极师通首页班级列表

**入参（RequestBody）：** TeacherClassesConIn（含 teacherId、schoolAreaId 等）

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班" }] }
```

### GET /schedules
**说明：** 查询班级排课

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "scheduleId": 1, "classDate": "2024-01-01", "startTime": "09:00" }] }
```

### GET /schedules/qw
**说明：** 企业微信专用排课查询

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### PATCH /classes/classId/seats
**说明：** 修改班级座次（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**入参（RequestBody）：** Map&lt;Long, String&gt;（学生ID → 座位号）

**响应体：** 无返回体（void）

### GET /classes/classId/seats
**说明：** 查询班级座次（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": { "seats": { "1001": "A1", "1002": "A2" } } }
```

### GET /classes
**说明：** 查询所有班级

**入参（RequestParam）：** Map（含 schoolAreaId、courseType 等过滤条件）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

---

## ClassScheduleLectureController（讲次）

基础路径：`/classSchedule/lecture`

### GET /classSchedule/lecture/query
**说明：** 查询课次讲次绑定关系

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "classScheduleId": 1, "lectureId": 10, "lectureIndex": 3 } }
```

### GET /classSchedule/lecture/list
**说明：** 查询班级所有讲次绑定关系

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "lectureId": 10, "lectureIndex": 1, "classScheduleId": 1 }] }
```

### POST /classSchedule/lecture/prepare/detail/student
**说明：** 查询讲次预习完成学生列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| lectureId | Long | 是 | 讲次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "prepareStatus": 1 }] }
```

---

## MissedCourseController（缺课补课）

基础路径：`/missed-course`

### GET /missed-course/popup
**说明：** 是否弹窗缺课补课记录

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

### GET /missed-course/query
**说明：** 查询补课记录

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "missedCourseId": 1, "classScheduleId": 100, "status": 0 }] }
```

### GET /missed-course/record/query
**说明：** 查询课次对应补课记录

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "missedCourseId": 1, "status": 0 } }
```

### POST /missed-course/confirm
**说明：** 确认补课

**入参（RequestBody）：** ConfirmMissedCourseCmd（含 studentId、missedCourseId、confirmScheduleId）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## RCourseNoteController（班帖/学习报告）

基础路径：`/course-notes`

### POST /course-notes/notSentNote
**说明：** 学习报告待发送列表

**入参（RequestBody）：** NoteQuery（含 classId、teacherId、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": [{ "courseNoteId": 1, "classId": 100, "scheduleIndex": 3 }] }
```

### POST /course-notes/hasSentNote
**说明：** 学习报告已发送列表

**入参（RequestBody）：** NoteQuery

**响应体：**
```json
{ "code": 0, "data": [{ "courseNoteId": 1, "sendTime": "2024-01-01 10:00:00" }] }
```

### POST /course-notes/detail
**说明：** 查看学习报告详情

**入参（RequestBody）：** Detail（含 courseNoteId、classType）

**响应体：**
```json
{ "code": 0, "data": { "courseNoteId": 1, "content": "..." } }
```

### POST /course-notes/{courseNoteId}/newNote
**说明：** 发布学习报告

**入参（PathVariable）：** courseNoteId
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| publish | Boolean | 是 | 是否发布 |

**入参（RequestBody）：** JSONObject（发布内容）

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /course-notes/getTaughtClassSchedule
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "classScheduleId": 1, "classDate": "2024-01-01" } }
```

### POST /course-notes/getGeekMaterial
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "materials": [...] } }
```

### POST /course-notes/publishGeekMaterial
**说明：** 发布极客资料

**入参（RequestBody）：** GeekMaterialDto（含 classScheduleId、materials 列表）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /course-notes/saveGeekMaterial
**说明：** 保存极客资料（不发布）

**入参（RequestBody）：** GeekMaterialDto

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /course-notes/geekMaterial/status/query
**说明：** 查询极客资料发布状态

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "lectureId": 1, "published": true }] }
```

### POST /course-notes/uploadPersonalMaterial
**说明：** 上传个人资料

**入参（RequestParam）：** file（MultipartFile）

**响应体：**
```json
{ "code": 0, "data": "https://cdn.xxx.com/file.pdf" }
```

### GET /course-notes/updateLectureTitle
**说明：** 修改讲次名称

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| lectureId | Long | 是 | 讲次ID |
| lectureTitle | String | 是 | 讲次名称 |

**响应体：**
```json
{ "code": 0, "data": "success" }
```

### POST /course-notes/listLectureDtos
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "lectureId": 1, "lectureTitle": "第一讲" }] }
```

### POST /course-notes/status
**说明：** 查询班帖状态

**入参（RequestBody）：** StatusIn（含 type 字段）

**响应体：**
```json
{ "code": 0, "data": { "status": 1 } }
```

### GET /course-notes/queryJKDeatil
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "geekCoin": 10 } }
```

---

## ParentController（家长）

基础路径：`/parent`

### GET /parent/baseInfo
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "userId": 1, "name": "张父", "phone": "138xxxx" }] }
```

### POST /parent/update
**入参（RequestBody）：** ParentUpdateIn（含 userId、education、job 等）

**响应体：**
```json
{ "code": 0, "data": "OK" }
```

---

## UserCheckpointController（用户检查点）

基础路径：`/userCheckpoint`

### POST /userCheckpoint/saveCheckpoint
**入参（RequestBody）：** UserCheckpointIn
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| operatorId | Long | 是 | 操作人ID |
| operatorType | String | 是 | 操作人类型 |
| businessType | String | 是 | 业务类型 |
| checkKey | String | 是 | 检查点key |
| checkValue | String | 是 | 检查点值 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

### GET /userCheckpoint/getCheckpoint
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| operatorId | Long | 是 | 操作人ID |
| operatorType | String | 是 | 操作人类型 |
| businessType | String | 是 | 业务类型 |
| checkKey | String | 是 | 检查点key |

**响应体：**
```json
{ "code": 0, "data": { "checkValue": "done" } }
```

---

## WishController（教师节祝福）

基础路径：`/wish`

### GET /wish/query
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 否 | 老师ID |

**响应体：**
```json
{ "code": 0, "data": [{ "wishId": 1, "comment": "祝老师节日快乐", "studentName": "张三" }] }
```

### GET /wish/report/query
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 是 | 老师ID |

**响应体：**
```json
{ "code": 0, "data": { "totalWish": 50, "studentCount": 30 } }
```

### GET /wish/teacher/query
**说明：** App查询待祝福老师

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| parent | boolean | 是 | 是否家长端 |

**响应体：**
```json
{ "code": 0, "data": { "teachers": [...], "hasMore": false } }
```

### GET /wish/status/query
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "studentPending": true, "parentPending": false } }
```

### POST /wish/commit
**说明：** 提交祝福

**入参（RequestBody）：** CommitWishCmd
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| teacherId | Long | 是 | 老师ID |
| comment | String | 是 | 祝福内容 |
| parent | boolean | 是 | 是否家长端 |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

## StudyTaskController（学习任务）

基础路径：`/study-task`

### GET /study-task/more
**说明：** 查询是否有更多学习任务

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

## BusinessStatisticController（课消统计）

基础路径：无

### GET /business-statistic/operation/log
**说明：** 获取学生在班级的操作日志

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "operationType": "课消", "operateTime": "2024-01-01 10:00:00", "chargeNum": 1.0 }] }
```

---

## GeekPreviewReportController（极师通-预习学情）

基础路径：`/geekPreviewReport`

### GET /geekPreviewReport/queryAttendClasses
**说明：** 课前预习班级列表

**入参（RequestParam）：** AttendClassesQueryVo（含 teacherId、startTime、endTime 等）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /geekPreviewReport/queryPreviewContent
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "materials": [...] } }
```

### POST /geekPreviewReport/queryPreviewSituation
**说明：** 查询预习情况

**入参（RequestBody）：** PreviewSituationDto（含 classScheduleId、classId）

**响应体：**
```json
{ "code": 0, "data": { "preparedCount": 20, "totalCount": 30 } }
```

### GET /geekPreviewReport/queryPreviewDetail
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "prepareStatus": 1, "score": 90 } }
```

### GET /geekPreviewReport/queryHistoryPreviewDetails
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /geekPreviewReport/queryLectureCompleteRate
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "lectureId": 1, "completeRate": 0.85 }] }
```

---

## PlasoController（伯索）

基础路径：`/plaso`

### GET /plaso/student/token
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": "eyJhbGciOiJIUzI1NiJ9..." }
```

### GET /plaso/student/exist
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

### GET /plaso/teacher/token
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 老师ID |

**响应体：**
```json
{ "code": 0, "data": "eyJhbGciOiJIUzI1NiJ9..." }
```

### GET /plaso/teacher/exist
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 老师ID |

**响应体：**
```json
{ "code": 0, "data": true }
```

---

## PlasoCallBackController（伯索回调）

基础路径：`/api/plaso`

### POST /api/plaso/callback
**说明：** 伯索事件回调（作业提交、布置、提醒、提问、批改等）

**入参（RequestBody）：** HandlePlasoCallBackIn
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| signature | String | 是 | 签名 |
| eventType | String | 是 | 事件类型 |
| appId | String | 是 | 应用ID |
| validTime | int | 是 | 有效时长（秒） |
| validBegin | Long | 是 | 有效开始时间戳 |
| content | Map | 是 | 事件内容 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## PurchaseController（班级推送）

基础路径：无

### GET /classes/{classId}/purchases/{anotherClassId}
**说明：** 查看班级推送情况

**入参（PathVariable）：** classId、anotherClassId
**入参（RequestParam）：** Map（可选过滤参数）

**响应体：**
```json
{ "code": 0, "data": { "pushCount": 10, "details": [...] } }
```

### POST /classes/{classId}/purchases
**说明：** 向学生推送班级

**入参（PathVariable）：** classId
**入参（RequestBody）：** List&lt;Long&gt;（学生ID列表）

**响应体：** 无返回体（void）

### GET /class/{classId}/purchasesDetail
**说明：** 班级推送详情

**入参（PathVariable）：** classId

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "pushTime": "2024-01-01" }] }
```

---

## UserManagementController（用户管理）

基础路径：无

### PUT /student/{studentId}/attribute
**说明：** 修改学生基础属性（家庭住址/就读学校/就读班级/文理分科）

**入参（PathVariable）：** studentId
**入参（RequestBody）：** Map&lt;String, String&gt;（属性键值对）

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /student/{studentId}/basicInfo
**说明：** 获取学生基本信息

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": { "studentId": 1, "studentName": "张三" } }
```

### GET /student/{studentId}/electronicAccount
**说明：** 获取学生电子账户

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": { "balance": 100.0 } }
```

### GET /external/{phoneNumber}/receiveVerificationCode
**说明：** 获取手机验证码

**入参（PathVariable）：** phoneNumber

**响应体：**
```json
{ "code": 0, "data": null }
```

### GET /external/{phoneNumber}/validity/verificationCode
**说明：** 校验手机验证码

**入参（PathVariable）：** phoneNumber
**入参（RequestParam）：** Map（含 code）

**响应体：**
```json
{ "code": 0, "data": true }
```

### GET /students/{phoneNumber}/mobilePhoneNumberBounding
**说明：** 获取手机号绑定的所有学生

**入参（PathVariable）：** phoneNumber

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三" }] }
```

### POST /pushRelationship
**说明：** 新增用户设备绑定关系

**入参（RequestBody）：** Map（含 phone、deviceToken、platform 等）

**响应体：** 无返回体（void）

### DELETE /pushRelationship
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| phone | String | 是 | 手机号 |

**响应体：** 无返回体（void）

---

## TeacherRelationInfoController（老师班级信息）

基础路径：无

### GET /teachers/classes
**说明：** 查询老师班级列表（从 token 获取 teacherId）

**入参（RequestParam）：** TeacherClassIn（含 pageNum、pageSize、schoolAreaId 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 10, "list": [{ "classId": 1, "className": "数学A班" }] } }
```

---

## ClassificationOfStudentController（学生分类）

基础路径：无

### POST /student/all/items
**说明：** 查询学生信息列表（分类）

**入参（RequestBody）：** QueryStudentInfoIn（含 schoolAreaId、courseType、pageNum、pageSize 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [...] } }
```

---

## ClassesAttendController（用户行课）

基础路径：无

### GET /classes/progress/{studentId}/student
**说明：** 获取学生未完成课程的班级行课进度

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "progress": 0.6 }] }
```

### GET /classes/{studentId}/student/unfinished
**说明：** 获取学生未完成课程详细列表

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /performances/details/{studentId}/student/classes
**说明：** 获取学生所有班级出席情况

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": [...] }
```

---

## ManuelScheduleController（手动调用定时任务，仅测试环境）

基础路径：`/manualSchedule`

### POST /manualSchedule/sendBeforeClassGeekMaterial
**说明：** 手动发送开课前极客资料（仅 local/test/dev/stage 环境）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /manualSchedule/addPreviewData
**说明：** 手动处理预习数据（仅 local/test/dev/stage 环境）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## CustomerServiceCenterController（客服中心）

基础路径：无

### GET/POST /customerServiceCenter/evaluateUserFeedback
**说明：** 评估用户反馈（当前为空实现）

**入参（RequestParam）：** Map&lt;String, String&gt;

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## AppLearningController（家长APP-首页）

基础路径：`/app/geek-learn`

### GET /app/geek-learn/class-schedule-info/query
**说明：** 查询讲次信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 否 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classScheduleId": 1, "lectureIndex": 3, "status": 1 }] }
```

### GET /app/geek-learn/list-class-schedule-info/query
**说明：** 查询全部讲次信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### POST /app/geek-learn/remind/query
**说明：** 查询讲次提醒

**入参（RequestBody）：** HomeworkStatusDto（含 classId、studentId、courseInfo）

**响应体：**
```json
{ "code": 0, "data": [{ "type": "预习", "status": 0 }] }
```

### GET /app/geek-learn/preview-material-info/query
**说明：** 查询预习资料信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| classScheduleId | Long | 是 | 课次ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "prepareStatus": 1, "materials": [...] } }
```

### GET /app/geek-learn/learn-report-info/query
**说明：** 查询学习报告信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| classScheduleId | Long | 是 | 课次ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "reportStatus": 1, "sendTime": "2024-01-01" } }
```

### GET /app/geek-learn/consolidation-info/query
**说明：** 查询巩固练习信息

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| classScheduleId | Long | 是 | 课次ID |
| lectureId | Long | 是 | 讲次ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "status": 1, "score": 90 } }
```

---

## AppCourseController（家长APP-课程）

基础路径：`/app/course`

### POST /app/course/courseNoticeMessage
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { "learnReport": {...}, "tutorialMaterial": {...}, "prepareMaterial": {...} } }
```

### POST /app/course/listStudentClasses
**说明：** 班级列表

**入参（RequestBody）：** StudentClassCondition（含 studentId、status 等）

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班", "remainNum": 10.0 }] }
```

### POST /app/course/newListStudentClasses
**说明：** 班级列表（新版，含分组）

**入参（RequestBody）：** StudentClassCondition

**响应体：**
```json
{ "code": 0, "data": { "inClass": [...], "finishedClass": [...] } }
```

### GET /app/course/getStudentClassDetail
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": { "classId": 1, "remainNum": 10.0, "totalNum": 20.0 } }
```

### POST /app/course/getCourseDateTable
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "date": "2024-01-01", "hasClass": true }] }
```

### POST /app/course/listCourseTableSchedules
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| date | String | 是 | 日期（yyyyMMdd） |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classScheduleId": 1, "startTime": "09:00", "className": "数学A班" }] }
```

---

## AppLearnReportController（家长APP-学习报告）

基础路径：`/app/learnReport`

### GET /app/learnReport/getClassExpression
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "expressionType": "优秀", "count": 5 }] }
```

### GET /app/learnReport/previousLearnReportList
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classId | Long | 是 | 班级ID |
| classScheduleIndex | Integer | 是 | 课次序号 |

**响应体：**
```json
{ "code": 0, "data": [{ "courseNoteId": 1, "sendTime": "2024-01-01" }] }
```

### GET /app/learnReport/learnPowerTrend
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "scheduleIndex": 1, "learnPower": 85 }] }
```

---

## AppGeekMaterialController（家长APP-极客资料）

基础路径：`/app/geekMaterial`

### POST /app/geekMaterial/sendBeforeClassGeekMaterial
**说明：** 发送第一课课前预习

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| nextLectureIndex | Integer | 是 | 下一讲次序号 |

**响应体：**
```json
{ "code": 0, "data": "success" }
```

### POST /app/geekMaterial/listTutorialMaterials
**说明：** 辅导资料列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classScheduleId": 1, "materials": [...] }] }
```

### POST /app/geekMaterial/getTutorialMaterial
**说明：** 辅导资料详情

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "materials": [...] } }
```

### POST /app/geekMaterial/readTutorialMaterial
**说明：** 查看辅导资料详情（触发极客币）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "geekCoin": 5 } }
```

### POST /app/geekMaterial/listPrepareMaterialsByClassId
**说明：** 预习资料列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "lectureIndex": 1, "prepareStatus": 1 }] }
```

### GET /app/geekMaterial/queryStatusOfPrepareByLecture
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| lectureIndex | Integer | 是 | 讲次序号 |

**响应体：**
```json
{ "code": 0, "data": { "prepareStatus": 1, "completeRate": 0.8 } }
```

### GET /app/geekMaterial/queryStatusOfPrepareBySchedule
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classScheduleId | Long | 是 | 课次ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": { "prepareStatus": 1 } }
```

### POST /app/geekMaterial/getPrepareMaterial
**说明：** 预习资料详情

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classScheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": { "materials": [...] } }
```

### GET /app/geekMaterial/getPreviewQuestionById
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| questionId | Long | 是 | 题目ID |
| model | String | 是 | 题目模型 |

**响应体：**
```json
{ "code": 0, "data": { "question": "...", "options": [...] } }
```

### POST /app/geekMaterial/addPrepareVideoStudyLog
**说明：** 添加视频学习记录

**入参（RequestBody）：** PrepareVideoStudyDto（含 studentId、classScheduleId、videoId、duration）

**响应体：**
```json
{ "code": 0, "data": { "logId": 1 } }
```

### POST /app/geekMaterial/addPrepareQuestionStudyLog
**说明：** 添加预习题目答题记录

**入参（RequestBody）：** PrepareQuestionStudyDto（含 studentId、classScheduleId、questionId、answer）

**响应体：**
```json
{ "code": 0, "data": { "correct": true } }
```

### POST /app/geekMaterial/addPrepareQuestionStudyLogV2
**说明：** 添加预习题目答题记录V2

**入参（RequestBody）：** PrepareQuestionStudyDto

**响应体：**
```json
{ "code": 0, "data": 1 }
```

### POST /app/geekMaterial/completePrepareQuestion
**说明：** 完成预习题目模块

**入参（RequestBody）：** CompletePrepareQuestionCmd（含 studentId、classScheduleId、lectureId）

**响应体：**
```json
{ "code": 0, "data": { "geekCoin": 10 } }
```

### POST /app/geekMaterial/getTaughtClassInfo
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": { "classId": 1, "className": "数学A班" } }
```

### POST /app/geekMaterial/listDownloadMaterials
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [{ "fileName": "资料.pdf", "url": "https://..." }] }
```

### POST /app/geekMaterial/getTimestampSign
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| timestamp | Long | 是 | 时间戳 |

**响应体：**
```json
{ "code": 0, "data": "abc123sign" }
```

### POST /app/geekMaterial/listSharedMaterials
**说明：** 分享资料下载列表

**入参（RequestBody）：** SharedMaterialParam（含 classId、timestamp、sign）

**响应体：**
```json
{ "code": 0, "data": { "classId": 1, "materials": [...] } }
```

---

## AppExcellentNoteController（精品班帖-家长端）

基础路径：`/app`

### GET /app/v1/queryClassList
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "精品数学班" }] }
```

### GET /app/excellentNote/stickerList
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [{ "stickerId": 1, "content": "..." }] }
```

### POST /app/excellentNote/detail
**入参（RequestBody）：** Detail（含 courseNoteId、classType）

**响应体：**
```json
{ "code": 0, "data": { "courseNoteId": 1, "content": "..." } }
```

---

## AppClassesFeedBackController（家长APP-班帖）

基础路径：`/app`

### POST /app/course-notes/detail
**入参（RequestBody）：** Detail（含 courseNoteId）

**响应体：**
```json
{ "code": 0, "data": { "courseNoteId": 1, "content": "..." } }
```

---

## AppSelectCoursesController（家长APP-用户行课）

基础路径：`/app`

### GET /app/class/{schoolAreaId}/getSameLevelSchoolArea
**说明：** 获取同大区下所有校区

**入参（PathVariable）：** schoolAreaId

**响应体：**
```json
{ "code": 0, "data": [{ "schoolAreaId": 1, "schoolAreaName": "北京校区" }] }
```

### GET /app/class/{studentId}/student/allowable
**说明：** 获取学生可报名的班级列表

**入参（PathVariable）：** studentId
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreaId | Long | 是 | 校区ID |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /app/classes/classId/seats
**说明：** 查询班级座次（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": { "seats": { "1001": "A1" } } }
```

### POST /app/student/{studentId}/queryIsPayingOrder
**说明：** 查询学生是否有待支付订单

**入参（PathVariable）：** studentId
**入参（RequestBody）：** List&lt;Long&gt;（班级ID列表，可选）

**响应体：**
```json
{ "code": 0, "data": { "hasPaying": true, "classIds": [1, 2] } }
```

---

## AppClassesAttendController（家长APP-课程操作）

基础路径：`/app`

### GET /app/classes/progress/{studentId}/student
**说明：** 获取学生未完成课程的班级行课进度

**入参（PathVariable）：** studentId

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "progress": 0.6 }] }
```

---

## AppUserManagementController（家长APP-用户管理）

基础路径：`/app`

### GET /app/students/{phoneNumber}/mobilePhoneNumberBounding
**说明：** 获取手机号绑定的所有学生

**入参（PathVariable）：** phoneNumber

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三" }] }
```

### POST /app/pushRelationship
**说明：** 新增用户设备绑定关系

**入参（RequestBody）：** Map（含 phone、deviceToken、platform）

**响应体：** 无返回体（void）

### DELETE /app/pushRelationship
**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| phone | String | 是 | 手机号 |

**响应体：** 无返回体（void）

---

## AppletPickGoodsController（小程序选购商品）

基础路径：`/applet`

### GET /applet/classes/{classId}/seats
**说明：** 查询班级座次

**入参（PathVariable）：** classId

**响应体：**
```json
{ "code": 0, "data": { "seats": { "1001": "A1" } } }
```

---

## JstAppController（极师通APP-班帖）

基础路径：`/jst-app`

### POST /jst-app/status
**说明：** 查询精品班帖状态

**入参（RequestBody）：** StatusIn（含 type 字段，自动设为"精品定制课"）

**响应体：**
```json
{ "code": 0, "data": { "status": 1 } }
```

---

## JstAppHomePageController（极师通APP-排课）

基础路径：`/jst-app`

### GET /jst-app/teachers/{teacherId}/classes
**说明：** 查询老师所教班级

**入参（PathVariable）：** teacherId
**入参（RequestParam）：** Map（过滤参数）

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### POST /jst-app/teachers/classes/contidion
**说明：** 极师通首页班级列表

**入参（RequestBody）：** TeacherClassesConIn

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班" }] }
```

### GET /jst-app/teachers/timetables/queries
**说明：** 查询老师排课计划（新版）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 是 | 老师ID |
| startTime | String | 否 | 开始时间 |
| endTime | String | 否 | 结束时间 |

**响应体：**
```json
{ "code": 0, "data": [...] }
```

### GET /jst-app/external/{phoneNumber}/receiveVerificationCode
**说明：** 获取手机验证码

**入参（PathVariable）：** phoneNumber

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## JstAppScheduleController（极师通APP-排课接口）

基础路径：`/jst-app`

### GET /jst-app/schedules
**说明：** 查询老师排课列表（从 token 获取 teacherId）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start | String | 否 | 开始时间 |
| end | String | 否 | 结束时间 |

**响应体：**
```json
{ "code": 0, "data": [{ "scheduleId": 1, "classDate": "2024-01-01", "className": "数学A班" }] }
```

---

## JstAppAttendanceController（极师通APP-点名）

基础路径：`/jst-app`

### GET /jst-app/attendances/members
**说明：** 极师通待点名学生列表

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "attendanceType": null }] }
```

### POST /jst-app/attendances
**说明：** 极师通APP点名/补课

**入参（RequestBody）：** AttendanceSumbitData
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scheduleId | Long | 是 | 课次ID |
| lectureId | Long | 否 | 讲次ID |
| push | boolean | 否 | 是否推送 |
| attendance | List | 是 | 点名数据列表 |

**响应体：** 无返回体（void）

### POST /jst-app/attendances/supply
**说明：** 补课/补点名

**入参（RequestBody）：** List&lt;Map&gt;（含 studentId、scheduleId、attendanceType 等）

**响应体：** 无返回体（void）

### GET /jst-app/attendances/report
**说明：** 查询考勤数据（老师视角）

**入参（RequestParam）：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start | String | 否 | 开始时间 |
| end | String | 否 | 结束时间 |
| pageSize | Integer | 否 | 每页条数 |
| pageNum | Integer | 否 | 当前页 |
| studentName | String | 否 | 学生姓名 |

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [...] } }
```

---

## education/ClassChangeController（调课相关）

基础路径：`/class-change`

### POST /class-change/class-change-out-list
**说明：** 转出班级列表

**入参（RequestBody）：** ClassQueryParam（含 schoolAreaId、courseType、pageNum、pageSize 等）

**响应体：**
```json
{ "code": 0, "data": [{ "classId": 1, "className": "数学A班" }] }
```

### POST /class-change/class-change-in-list
**说明：** 转入班级列表（分页）

**入参（RequestBody）：** ClassQueryParam

**响应体：**
```json
{ "code": 0, "data": { "total": 10, "list": [...] } }
```

### POST /class-change/submit-class-change
**说明：** 提交转班

**入参（RequestBody）：** ClassChangeIn
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classOutId | Long | 是 | 转出班级ID |
| classInId | Long | 是 | 转入班级ID |
| studentIds | List&lt;Long&gt; | 是 | 学生ID列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /class-change/batch/class-change-out-list
**说明：** 批量转班-查询转出班级（分页）

**入参（RequestBody）：** ClassQueryParam

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [...] } }
```

### POST /class-change/class-change-record
**说明：** 查询转班记录

**入参（RequestBody）：** ChangeClassRecordIn（含 classId、studentName、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": { "total": 20, "list": [...] } }
```

### POST /class-change/class-change-record-export
**说明：** 导出转班记录

**入参（RequestBody）：** ChangeClassRecordIn

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

### POST /class-change/class-student
**说明：** 批量转班-查询转出班级学生

**入参（RequestBody）：** ClassStudentIn（含 classId）

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "remainNum": 10.0 }] }
```

### POST /class-change/validate
**说明：** 批量校验转班学生

**入参（RequestBody）：** ClassChangeIn

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## education/ClassStudentController（学生班级）

基础路径：`/class-student`

### POST /class-student/in-class-student
**说明：** 查询班级在读学生

**入参（RequestBody）：** ClassStudentQueryIn（含 classId）

**响应体：**
```json
{ "code": 0, "data": [{ "studentId": 1, "studentName": "张三", "status": 1 }] }
```

---

## education/TransferLessonController（调课）

基础路径：`/transfer-lesson`

### POST /transfer-lesson/class-out-list
**说明：** 调出班级列表（分页）

**入参（RequestBody）：** ClassQueryParam

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [...] } }
```

### POST /transfer-lesson/class-out-lesson-list
**说明：** 调出班级课次列表

**入参（RequestBody）：** ClassStudentIn（含 classId、studentId）

**响应体：**
```json
{ "code": 0, "data": { "lessons": [...] } }
```

### POST /transfer-lesson/class-in-list
**说明：** 调入班级列表（分页）

**入参（RequestBody）：** TransferClassIn（含 classOutId、studentId 等）

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [...] } }
```

### POST /transfer-lesson/class-in-lesson-list
**说明：** 调入班级课次列表

**入参（RequestBody）：** ClassStudentIn

**响应体：**
```json
{ "code": 0, "data": [{ "classScheduleId": 1, "classDate": "2024-01-01" }] }
```

### POST /transfer-lesson/submit-transfer-lesson
**说明：** 提交调课

**入参（RequestBody）：** TransferLessonIn
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| studentId | Long | 是 | 学生ID |
| classOutId | Long | 是 | 调出班级ID |
| classInId | Long | 是 | 调入班级ID |
| classOutScheduleId | Long | 是 | 调出课次ID |
| classInScheduleId | Long | 是 | 调入课次ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /transfer-lesson/transfer-lesson-record
**说明：** 调课记录（分页）

**入参（RequestBody）：** LessonTransferRecordIn（含 studentId、classId、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": { "total": 10, "list": [...] } }
```

### POST /transfer-lesson/transfer-lesson-record-export
**说明：** 调课记录导出

**入参（RequestBody）：** LessonTransferRecordIn

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

### POST /transfer-lesson/cancel-transfer-lesson
**说明：** 撤销调课

**入参（RequestBody）：** CommonRequest（含 id）

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /transfer-lesson/validate-class-in
**说明：** 校验调入调出班级

**入参（RequestBody）：** TransferLessonIn

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /transfer-lesson/validate-class-lesson-in
**说明：** 校验调入调出课次

**入参（RequestBody）：** TransferLessonIn

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## education/TransferLessonLimitController（区域调课额度）

基础路径：`/transfer-lesson-limit`

### POST /transfer-lesson-limit/list
**说明：** 查询区域临调额度（分页）

**入参（RequestBody）：** TransferLessonLimitIn（含 schoolAreaId、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": { "total": 5, "list": [{ "schoolAreaId": 1, "limitNum": 10 }] } }
```

### POST /transfer-lesson-limit/add
**说明：** 添加区域临调额度

**入参（RequestBody）：** TransferLessonLimitIn
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreaId | Long | 是 | 校区ID |
| limitNum | Integer | 是 | 额度数量 |
| startDate | String | 是 | 生效开始日期 |
| endDate | String | 是 | 生效结束日期 |

**响应体：**
```json
{ "code": 0, "data": null }
```

### POST /transfer-lesson-limit/update
**说明：** 更新区域临调额度

**入参（RequestBody）：** TransferLessonLimitIn（含 id 及需更新字段）

**响应体：**
```json
{ "code": 0, "data": null }
```
