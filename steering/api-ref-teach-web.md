---
inclusion: manual
---

# api-teach-web 接口参考文档

> 网关路径前缀：`/api-teach-web`
> 所有接口完整路径 = `/api-teach-web` + 下方各节路径
> 统一响应结构：`{ "code": 0, "msg": "success", "data": { ... } }`

---

## ClassGroupController

> 标签：极师通/课程分组
> 类级 `@RequestMapping`：`/api/class-group`

### POST /api-teach-web/api/class-group/save

**说明：** 保存课程分组

**入参（RequestBody）：** `ClassGroupSaveCmd`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在外部依赖包 ClassGroupSaveCmd 中，需查阅 profile 模块） | - | - |

**响应体：**
```json
{ "code": 0, "data": { /* ClassGroupDetailDTO */ } }
```

---

### POST /api-teach-web/api/class-group/get

**说明：** 查询课程分组

**入参（RequestBody）：** `ClassGroupDetailQuery`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在外部依赖包 ClassGroupDetailQuery 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": { /* ClassGroupDetailDTO */ } }
```

---

### POST /api-teach-web/api/class-group/settle

**说明：** 结算课程分组

**入参（RequestBody）：** `ClassGroupSettleCmd`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在外部依赖包 ClassGroupSettleCmd 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## HomeworkStudentController

> 标签：学生在线作业--API
> 类级 `@RequestMapping`：`/homework`
> 注意：部分接口已废弃（注释掉了 `@PostMapping`），仅列出当前生效的接口。

### POST /api-teach-web/homework/query

**说明：** 极师通/学生题目列表

**入参（RequestBody）：** `QueryStudentHomeworkIn`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在 contract.edu.research 模块 QueryStudentHomeworkIn 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": { /* 学生题目列表数据 */ } }
```

---

### POST /api-teach-web/homework/batchQuery

**说明：** 极师通web/学习报告/学生宝典结果

**入参（RequestBody）：** JSON 对象

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| classId | Long | 是 | 班级ID |
| reveredBookLectureId | Long | 是 | 宝典讲次ID |

**响应体：**
```json
{ "code": 0, "data": { /* 学生宝典结果数据 */ } }
```

---

## SeatLayoutController

> 标签：极师通/座位布局
> 类级 `@RequestMapping`：`/api/seat-layout`

### POST /api-teach-web/api/seat-layout/save

**说明：** 保存座位布局

**入参（RequestBody）：** `SeatLayoutSaveCmd`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在外部依赖包 SeatLayoutSaveCmd 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/api/seat-layout/get

**说明：** 查询座位布局

**入参（RequestBody）：** `SeatLayoutDetailQuery`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在外部依赖包 SeatLayoutDetailQuery 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": { /* SeatLayoutDetailDTO */ } }
```

---

## StudentGroupController

> 标签：授课-学生分组-API
> 类级 `@RequestMapping`：`/student/group`

### POST /api-teach-web/student/group/updateGroup

**说明：** 极师通Web/修改学生分组信息

**入参（RequestBody）：** `List<StudentGroupDto>`

| 字段 | 类型 | 说明 |
|------|------|------|
| （StudentGroupDto 数组，字段定义在 contract.edu.profile 模块中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-teach-web/student/group/queryGroupCoinByScheduleId

**说明：** 极师通Web/查询学生所获极客币数量

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| classScheduleId | Long | 是 | 排课ID |

**响应体：**
```json
{ "code": 0, "data": [ /* List<StudentGroupDto> */ ] }
```

---

### GET /api-teach-web/student/group/queryAttendanceStudentsByScheduleId

**说明：** 极师通Web/根据排课ID查询正常点名的学生

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| classScheduleId | Long | 是 | 排课ID |

**响应体：**
```json
{ "code": 0, "data": { /* AttendanceStudentDTO */ } }
```

---

### POST /api-teach-web/student/group/updateDetails

**说明：** 极师通Web/修改分组学生明细

**入参（RequestBody）：** `List<StudentGroupDto>`

| 字段 | 类型 | 说明 |
|------|------|------|
| （StudentGroupDto 数组） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/student/group/addCoin

**说明：** 极师通Web/分组获取极客币

**入参（RequestBody）：** `List<ClassGroupPerformIn>`

| 字段 | 类型 | 说明 |
|------|------|------|
| （ClassGroupPerformIn 数组，字段定义在 contract.edu.research 模块中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## ValueSplitController

> 标签：价值链--API
> 类级 `@RequestMapping`：`/value-split`

### GET /api-teach-web/value-split/taskRemind

**说明：** 老师面板（价值链任务提醒）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| teacherId | Long | 是 | 教师ID |

**响应体：**
```json
{ "code": 0, "data": { /* 教师任务提醒数据 */ } }
```

---

## WisdomClassroomController

> 标签：课堂工具相关接口
> 类级 `@RequestMapping`：`/wisdom_classroom`

### GET /api-teach-web/wisdom_classroom/pre_class_reward_summary_currency

**说明：** 获取课前表彰数据汇总信息（分币）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| wisdomClassroomId | Long | 是 | 课堂工具ID |

**响应体：**
```json
{ "code": 0, "data": { /* PreClassRewardSummaryCurrencyDTO，包含 List<PreClassRewardCurrencyDTO> */ } }
```

---

### GET /api-teach-web/wisdom_classroom/student_report_summary_currency

**说明：** 获取学生课堂报告

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| wisdomClassroomId | Long | 是 | 课堂工具ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": { /* WisdomClassroomStudentReportExtraDTO */ } }
```

---

### GET /api-teach-web/wisdom_classroom/class_report

**说明：** 获取班级报告

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [ /* List<WisdomClassroomReportDTO> */ ] }
```

---

### GET /api-teach-web/wisdom_classroom/get_wisdom_class_id

**说明：** 根据课次ID获取智慧课堂ID

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| classScheduleId | Long | 是 | 课程排期ID |

**响应体：**
```json
{ "code": 0, "data": { /* WisdomClassroomDTO */ } }
```

---

## MasterPlanController

> 标签：极师通/规划中心/规划管理
> 无类级 `@RequestMapping`（方法直接挂根路径）

### POST /api-teach-web/plan-center/master-plan/department/create

**说明：** 创建学科规划

**入参（RequestBody）：** `MasterPlanCreateCmd`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在 learning.activity.masterplan.center 模块 MasterPlanCreateCmd 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan/mid-platform/create

**说明：** 创建中台规划

**入参（RequestBody）：** `MasterPlanCreateCmd`（同上）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan/update

**说明：** 更新规划

**入参（RequestBody）：** `MasterPlanUpdateCmd`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在 MasterPlanUpdateCmd 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan/list

**说明：** 规划列表

**入参（RequestBody）：** `MasterPlanListQuery`

| 字段 | 类型 | 说明 |
|------|------|------|
| （字段定义在 MasterPlanListQuery 中） | - | - |

**响应体：**
```json
{ "code": 0, "data": { /* MasterPlanGroupDetailDto */ } }
```

---

### GET /api-teach-web/plan-center/master-plan/teacher/list

**说明：** 教师规划列表（无入参，从登录上下文取当前教师）

**响应体：**
```json
{ "code": 0, "data": [ /* List<MasterPlanBriefDto> */ ] }
```

---

### POST /api-teach-web/plan-center/master-plan-group/submit

**说明：** 提交审核规划组

**入参（RequestBody）：** `MasterPlanSubmitCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan-group/approve

**说明：** 审核通过规划组

**入参（RequestBody）：** `MasterPlanApproveCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan-group/reject

**说明：** 审核驳回规划组

**入参（RequestBody）：** `MasterPlanRejectCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-teach-web/plan-center/master-plan/detail

**说明：** 规划详情查询

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| masterPlanId | Long | 是 | 规划ID |

**响应体：**
```json
{ "code": 0, "data": { /* MasterPlanDetailDto */ } }
```

---

### POST /api-teach-web/plan-center/master-plan/operation-log/list

**说明：** 规划操作日志列表

**入参（RequestBody）：** `MasterPlanOperationLogQuery`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* MasterPlanOperationLogDto */ ] } }
```

---

### POST /api-teach-web/plan-center/master-plan/delete

**说明：** 删除规划

**入参（RequestBody）：** `MasterPlanDeleteCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan/revoke

**说明：** 撤销规划

**入参（RequestBody）：** `MasterPlanRevokeCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/master-plan/batch/revoke/preview

**说明：** 批量撤销规划预览

**入参（RequestBody）：** `MasterPlanBatchRevokePreviewQuery`

**响应体：**
```json
{ "code": 0, "data": { /* MasterPlanBatchRevokePreviewDto */ } }
```

---

### POST /api-teach-web/plan-center/master-plan/batch/revoke

**说明：** 批量撤销规划

**入参（RequestBody）：** `MasterPlanBatchRevokeCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-teach-web/plan-center/year-period/list

**说明：** 查询年份期段列表（无入参）

**响应体：**
```json
{ "code": 0, "data": [ /* List<YearTermDto> */ ] }
```

---

### GET /api-teach-web/plan-center/year-period/current/get

**说明：** 查询当前年份期段（无入参）

**响应体：**
```json
{ "code": 0, "data": { /* YearTermDto */ } }
```

---

## PlanController

> 标签：极师通/规划中心/计划管理
> 无类级 `@RequestMapping`

### GET /api-teach-web/plan-center/plan/teacher-created/detail

**说明：** 教师创建的计划详情查询（无入参，从登录上下文取当前教师）

**响应体：**
```json
{ "code": 0, "data": [ /* List<PlanDto> */ ] }
```

---

### GET /api-teach-web/plan-center/plan/master-plan/detail

**说明：** 根据规划ID查询计划详情

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| masterPlanId | Long | 是 | 规划ID |

**响应体：**
```json
{ "code": 0, "data": [ /* List<PlanDto> */ ] }
```

---

### POST /api-teach-web/plan-center/plan/save

**说明：** 保存计划

**入参（RequestBody）：** `PlanSaveCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/plan/delete

**说明：** 删除计划

**入参（RequestBody）：** `PlanDeleteCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/plan/publish

**说明：** 发布计划

**入参（RequestBody）：** `PlanPublishCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/plan/revoke

**说明：** 撤销计划

**入参（RequestBody）：** `PlanRevokeCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/student/list

**说明：** 查询学生列表

**入参（RequestBody）：** `StudentListQuery`

**响应体：**
```json
{ "code": 0, "data": [ /* List<StudentDto> */ ] }
```

---

## PlanStatisticsController

> 标签：极师通/学情管理/学习计划
> 无类级 `@RequestMapping`

### GET /api-teach-web/plan-center/plan/teacher-created/basic

**说明：** 教师创建的计划列表查询（无入参，从登录上下文取当前教师）

**响应体：**
```json
{ "code": 0, "data": [ /* List<PlanBasicDto> */ ] }
```

---

### GET /api-teach-web/plan-center/plan/statistics

**说明：** 学习计划统计信息

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| planId | Long | 是 | 计划ID（必须为正数） |

**响应体：**
```json
{ "code": 0, "data": { /* PlanStatisticsDto */ } }
```

---

## TaskController

> 标签：极师通/规划中心/任务管理
> 无类级 `@RequestMapping`

### POST /api-teach-web/plan-center/task/save

**说明：** 保存任务

**入参（RequestBody）：** `TaskSaveCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/task/delete

**说明：** 删除任务

**入参（RequestBody）：** `TaskDeleteCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/task/statistics

**说明：** 任务统计查询（分页）

**入参（RequestBody）：** `TaskStatisticsQuery`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* TaskStatisticsDto */ ] } }
```

---

### POST /api-teach-web/plan-center/task/statistics/export

**说明：** 任务统计导出（返回 Excel 文件流，非 JSON）

**入参（RequestBody）：** `TaskStatisticsExportCmd`

**响应体：** `application/octet-stream`（Excel 文件下载）

---

### POST /api-teach-web/plan-center/task/list

**说明：** 查询时间范围内的任务列表

**入参（RequestBody）：** `TaskTimeRangeQuery`

**响应体：**
```json
{ "code": 0, "data": [ /* List<DailyTaskDto> */ ] }
```

---

### GET /api-teach-web/plan-center/task/detail

**说明：** 任务详情

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| taskId | Long | 是 | 任务ID |

**响应体：**
```json
{ "code": 0, "data": { /* TaskDetailDto */ } }
```

---

### GET /api-teach-web/plan-center/task/calculating-secret/activities

**说明：** 查询计算打卡活动列表（无入参）

**响应体：**
```json
{ "code": 0, "data": [ /* List<CalculatingSecretActivityDto> */ ] }
```

---

### POST /api-teach-web/plan-center/task/teacher-learning-task/create

**说明：** 创建学习任务

**入参（RequestBody）：** `TeacherLearningTaskCreateCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/task/complete

**说明：** 教师完成任务

**入参（RequestBody）：** `TaskCompleteConfirmCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/plan-center/task/revoke

**说明：** 撤销任务

**入参（RequestBody）：** `TaskRevokeCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/learning-activity/learning-plan/list

**说明：** 学习任务列表（分页）

**入参（RequestBody）：** `LearningPlanListQueryCmd`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* LearningPlanListDto */ ] } }
```

---

## TeacherSelectionController

> 标签：极师通/规划中心/人员选择
> 无类级 `@RequestMapping`

### POST /api-teach-web/plan-center/teacher-selection/candidate/list

**说明：** 教师候选列表（分页）

**入参（RequestBody）：** `TeacherSelectionCandidateQuery`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* TeacherSelectionCandidateDto */ ] } }
```

---

## VideoCheckController

> 标签：讲题大挑战-视频审核接口
> 无类级 `@RequestMapping`

### POST /api-teach-web/learning-activity/explain-question/video/check-list

**说明：** 待审核视频列表（分页）

**入参（RequestBody）：** `VideoCheckListCmd`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* VideoCheckListDto */ ] } }
```

---

### POST /api-teach-web/learning-activity/explain-question/video/check

**说明：** 执行视频审核（含精选功能）

**入参（RequestBody）：** `VideoCheckCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /api-teach-web/learning-activity/explain-question/video/activity-term-list

**说明：** 活动期数列表（无入参）

**响应体：**
```json
{ "code": 0, "data": [ /* List<ActivityTermListDto> */ ] }
```

---

## ReadClockCheckController

> 标签：极阅读打卡-审核接口
> 无类级 `@RequestMapping`

### POST /api-teach-web/arts/read-clock/check/list

**说明：** 审核列表查询（分页）

**入参（RequestBody）：** `CheckListQueryCmd`

**响应体：**
```json
{ "code": 0, "data": { "total": 0, "records": [ /* CheckListDto */ ] } }
```

---

### POST /api-teach-web/arts/read-clock/check/markRead

**说明：** 标记为已处理（已读）

**入参（RequestBody）：** `MarkReadCmd`

**响应体：**
```json
{ "code": 0, "data": /* 处理条数 Integer */ }
```

---

### POST /api-teach-web/arts/read-clock/ai-appraise

**说明：** AI 评价

**入参（RequestBody）：** `AiAppraiseCmd`

**响应体：**
```json
{ "code": 0, "data": { /* AiAppraiseDto */ } }
```

---

### POST /api-teach-web/arts/read-clock/check

**说明：** 执行审核

**入参（RequestBody）：** `ReadLockCheckCmd`

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /api-teach-web/arts/read-clock/book-info

**说明：** 获取书籍信息（年级-书籍-章节树，无入参）

**响应体：**
```json
{ "code": 0, "data": [ /* List<GradeDto>，含书籍和章节树结构 */ ] }
```

---

### POST /api-teach-web/arts/read-clock/learning-analyse

**说明：** 班级学情数据（班级全体学生、章节维度）

**入参（RequestBody）：** `LearningAnalyseQueryCmd`（无 `@Validated`，字段非强制校验）

**响应体：**
```json
{ "code": 0, "data": { /* LearningAnalyseDto */ } }
```

---

### GET /api-teach-web/arts/read-clock/class-book-learning-analyse

**说明：** 班级-书籍学情数据（班级全体学生、书籍维度）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| bookId | Long | 是 | 书籍ID |
| classId | Long | 是 | 班级ID |

**响应体：**
```json
{ "code": 0, "data": [ /* List<ClassBookLearningAnalyse> */ ] }
```

---

### POST /api-teach-web/arts/read-clock/class-book-learning-analyse/download

**说明：** 班级-书籍学情数据下载（Excel 文件流）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| bookId | Long | 是 | 书籍ID |
| classId | Long | 是 | 班级ID |

**响应体：** `application/octet-stream`（Excel 文件，文件名含时间戳）

---

### GET /api-teach-web/arts/read-clock/student-stage-learning-analyse

**说明：** 学生-章节学情数据（单个学生、章节维度）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| bookId | Long | 是 | 书籍ID |
| studentId | Long | 是 | 学生ID |

**响应体：**
```json
{ "code": 0, "data": [ /* List<StudentStageLearningAnalyse> */ ] }
```

---

### POST /api-teach-web/arts/read-clock/student-stage-learning-analyse/download

**说明：** 学生-章节学情数据下载（Excel 文件流）

**入参（RequestParam）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| bookId | Long | 是 | 书籍ID |
| studentId | Long | 是 | 学生ID |

**响应体：** `application/octet-stream`（Excel 文件，文件名含时间戳）

---

### POST /api-teach-web/arts/read-clock/audio-text

**说明：** 语音转文本

**入参（RequestBody）：** `AudioToTextCmd`（无 `@Validated`）

**响应体：**
```json
{ "code": 0, "data": "转换后的文本字符串" }
```

---

## 接口汇总索引

| Controller | HTTP方法 | 路径 | 说明 |
|-----------|---------|------|------|
| ClassGroupController | POST | /api-teach-web/api/class-group/save | 保存课程分组 |
| ClassGroupController | POST | /api-teach-web/api/class-group/get | 查询课程分组 |
| ClassGroupController | POST | /api-teach-web/api/class-group/settle | 结算课程分组 |
| HomeworkStudentController | POST | /api-teach-web/homework/query | 学生题目列表 |
| HomeworkStudentController | POST | /api-teach-web/homework/batchQuery | 学生宝典结果 |
| SeatLayoutController | POST | /api-teach-web/api/seat-layout/save | 保存座位布局 |
| SeatLayoutController | POST | /api-teach-web/api/seat-layout/get | 查询座位布局 |
| StudentGroupController | POST | /api-teach-web/student/group/updateGroup | 修改学生分组信息 |
| StudentGroupController | GET | /api-teach-web/student/group/queryGroupCoinByScheduleId | 查询学生极客币数量 |
| StudentGroupController | GET | /api-teach-web/student/group/queryAttendanceStudentsByScheduleId | 查询正常点名学生 |
| StudentGroupController | POST | /api-teach-web/student/group/updateDetails | 修改分组学生明细 |
| StudentGroupController | POST | /api-teach-web/student/group/addCoin | 分组获取极客币 |
| ValueSplitController | GET | /api-teach-web/value-split/taskRemind | 老师面板任务提醒 |
| WisdomClassroomController | GET | /api-teach-web/wisdom_classroom/pre_class_reward_summary_currency | 课前表彰数据汇总 |
| WisdomClassroomController | GET | /api-teach-web/wisdom_classroom/student_report_summary_currency | 学生课堂报告 |
| WisdomClassroomController | GET | /api-teach-web/wisdom_classroom/class_report | 班级报告 |
| WisdomClassroomController | GET | /api-teach-web/wisdom_classroom/get_wisdom_class_id | 根据课次ID获取智慧课堂ID |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/department/create | 创建学科规划 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/mid-platform/create | 创建中台规划 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/update | 更新规划 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/list | 规划列表 |
| MasterPlanController | GET | /api-teach-web/plan-center/master-plan/teacher/list | 教师规划列表 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan-group/submit | 提交审核规划组 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan-group/approve | 审核通过规划组 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan-group/reject | 审核驳回规划组 |
| MasterPlanController | GET | /api-teach-web/plan-center/master-plan/detail | 规划详情查询 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/operation-log/list | 规划操作日志列表 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/delete | 删除规划 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/revoke | 撤销规划 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/batch/revoke/preview | 批量撤销规划预览 |
| MasterPlanController | POST | /api-teach-web/plan-center/master-plan/batch/revoke | 批量撤销规划 |
| MasterPlanController | GET | /api-teach-web/plan-center/year-period/list | 年份期段列表 |
| MasterPlanController | GET | /api-teach-web/plan-center/year-period/current/get | 当前年份期段 |
| PlanController | GET | /api-teach-web/plan-center/plan/teacher-created/detail | 教师创建的计划详情 |
| PlanController | GET | /api-teach-web/plan-center/plan/master-plan/detail | 根据规划ID查询计划详情 |
| PlanController | POST | /api-teach-web/plan-center/plan/save | 保存计划 |
| PlanController | POST | /api-teach-web/plan-center/plan/delete | 删除计划 |
| PlanController | POST | /api-teach-web/plan-center/plan/publish | 发布计划 |
| PlanController | POST | /api-teach-web/plan-center/plan/revoke | 撤销计划 |
| PlanController | POST | /api-teach-web/plan-center/student/list | 查询学生列表 |
| PlanStatisticsController | GET | /api-teach-web/plan-center/plan/teacher-created/basic | 教师计划列表查询 |
| PlanStatisticsController | GET | /api-teach-web/plan-center/plan/statistics | 学习计划统计信息 |
| TaskController | POST | /api-teach-web/plan-center/task/save | 保存任务 |
| TaskController | POST | /api-teach-web/plan-center/task/delete | 删除任务 |
| TaskController | POST | /api-teach-web/plan-center/task/statistics | 任务统计查询 |
| TaskController | POST | /api-teach-web/plan-center/task/statistics/export | 任务统计导出(Excel) |
| TaskController | POST | /api-teach-web/plan-center/task/list | 时间范围内任务列表 |
| TaskController | GET | /api-teach-web/plan-center/task/detail | 任务详情 |
| TaskController | GET | /api-teach-web/plan-center/task/calculating-secret/activities | 计算打卡活动列表 |
| TaskController | POST | /api-teach-web/plan-center/task/teacher-learning-task/create | 创建学习任务 |
| TaskController | POST | /api-teach-web/plan-center/task/complete | 教师完成任务 |
| TaskController | POST | /api-teach-web/plan-center/task/revoke | 撤销任务 |
| TaskController | POST | /api-teach-web/learning-activity/learning-plan/list | 学习任务列表 |
| TeacherSelectionController | POST | /api-teach-web/plan-center/teacher-selection/candidate/list | 教师候选列表 |
| VideoCheckController | POST | /api-teach-web/learning-activity/explain-question/video/check-list | 待审核视频列表 |
| VideoCheckController | POST | /api-teach-web/learning-activity/explain-question/video/check | 执行视频审核 |
| VideoCheckController | GET | /api-teach-web/learning-activity/explain-question/video/activity-term-list | 活动期数列表 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/check/list | 审核列表查询 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/check/markRead | 标记已处理 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/ai-appraise | AI评价 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/check | 执行审核 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/book-info | 获取书籍信息 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/learning-analyse | 班级学情数据 |
| ReadClockCheckController | GET | /api-teach-web/arts/read-clock/class-book-learning-analyse | 班级-书籍学情数据 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/class-book-learning-analyse/download | 班级-书籍学情下载 |
| ReadClockCheckController | GET | /api-teach-web/arts/read-clock/student-stage-learning-analyse | 学生-章节学情数据 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/student-stage-learning-analyse/download | 学生-章节学情下载 |
| ReadClockCheckController | POST | /api-teach-web/arts/read-clock/audio-text | 语音转文本 |
