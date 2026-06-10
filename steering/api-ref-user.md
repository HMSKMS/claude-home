---
inclusion: manual
---

# service-user API 接口参考文档

> 源码路径：`D:\GEEKprojects\user\service-user\src`
> 统一响应格式：`{ "code": 0, "data": ..., "msg": "success" }`

---

## AuthenticateController

> 用户登录接口，无类级 `@RequestMapping`

### POST /auth/employee

**说明：** 员工账号密码登录

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| account | String | 是 | 登录账号 |
| password | String | 是 | 密码 |
| identityType | Integer | 是 | 登录类型（1=账号密码） |
| terminal | String | 否 | 终端类型，默认 PC |
| assistant | Boolean | 否 | 是否助教登录 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ..." } }
```

---

### POST /auth/dingQR

**说明：** 钉钉扫码登录

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 钉钉扫码授权码 |
| appKey | String | 否 | 钉钉应用 Key |
| terminal | String | 否 | 终端类型，默认 PC |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ..." } }
```

---

## AuthorizeController

> 权限管理接口，无类级 `@RequestMapping`

### GET /users/permissions/get-by-uid

**说明：** 根据用户 UID 查询权限列表

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| uid | String | 是 | 用户 UID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "权限名", "code": "perm_code" } ] }
```

---

### POST /roles

**说明：** 新增角色

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 角色名称 |
| permissionGroupId | Long[] | 是 | 权限组 ID 数组 |
| roleTypeId | Long | 是 | 角色类型 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /roles

**说明：** 查询所有角色列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "角色名", "roleTypeId": 1 } ] }
```

---

### GET /role/types

**说明：** 查询角色类型列表

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "类型名" } ] }
```

---

### DELETE /roles/delete

**说明：** 删除角色

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| roleId | Long | 是 | 角色 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PATCH /roles/modify

**说明：** 修改角色

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 角色 ID |
| name | String | 是 | 角色名称 |
| permissionGroupId | Long[] | 是 | 权限组 ID 数组 |
| roleTypeId | Long | 是 | 角色类型 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /permission-groups/get-details

**说明：** 查看权限组下的详细权限

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupId | Long | 是 | 权限组 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "权限名", "code": "perm_code" } ] }
```

---

### DELETE /roles/delete-user-by-role

**说明：** 从角色中移除某用户

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| roleId | Long | 是 | 角色 ID |
| userId | Long | 是 | 用户 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /roles/users/get-list-in-role

**说明：** 查看角色下的用户列表（分页）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| roleId | Long | 是 | 角色 ID |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "pageNum": 1, "pageSize": 20 } }
```

---

### POST /roles/assign-role-to-employees

**说明：** 为员工批量分配角色

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| roleId | Long | 是 | 角色 ID |
| employeeIds | List\<Long\> | 是 | 员工 ID 列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /roles/get-permission-groups

**说明：** 查看角色下的权限组

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| roleId | Long | 是 | 角色 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "权限组名" } ] }
```

---

## BatchCreateEmpController

> 批量导入员工，类级 `@RequestMapping("/batchEmp")`

### POST /batchEmp/downModel/emp

**说明：** 下载批量导入员工模板

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": "https://xxx.cos.ap-xxx.myqcloud.com/BatchEmpModel.xls" }
```

---

### POST /batchEmp/createEmp

**说明：** 批量导入员工（上传 Excel 解析后的 JSON 数据）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （JSONObject） | Object | 是 | Excel 解析后的员工数据 JSON |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## ChannelController

> 渠道控制器，当前无任何接口方法（空实现）

---

## ChuangkitController

> 创客贴相关接口，类级 `@RequestMapping("/chuangkit")`

### GET /chuangkit/account/get

**说明：** 获取当前登录员工的创客贴账号信息

**入参：** 无（从 Token 中获取 employeeId）

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "employeeId": 100, "chuangkitAccount": "xxx@xxx.com" } }
```

---

### GET /chuangkit/sign/templateCenter

**说明：** 模板中心加签

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| settingCode | String | 是 | 模板中心设置码 |

**响应体：**
```json
{ "code": 0, "data": { "setting_code": "xxx", "timestamp": "1234567890", "sign": "abc123" } }
```

---

### POST /chuangkit/sign/templateEditor

**说明：** 模版编辑器加签

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （Map\<String,String\>） | Object | 是 | 编辑器参数，自动追加 user_flag 和 expire_time |

**响应体：**
```json
{ "code": 0, "data": { "sign": "abc123", "expire_time": "1234567890" } }
```

---

### GET /chuangkit/sign/ai-design-sign

**说明：** AI 智能设计加签

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| unionId | String | 是 | 联合 ID |

**响应体：**
```json
{ "code": 0, "data": { "union_id": "xxx", "timestamp": "1234567890", "sign": "abc123" } }
```

---

### GET /chuangkit/list-all-template-kind

**说明：** 查询团队模板分类

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": { "list": [...] } }
```

---

### POST /chuangkit/page-team-template

**说明：** 分页查询团队模板列表

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （Map\<String,Object\>） | Object | 是 | 查询参数（pageNum、pageSize、kindId 等） |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## ClassLocationController

> 行课点管理，实现 `ClassLocationApi` 接口（路径由接口定义）

### POST /class-locations（新增行课点）

**说明：** 添加行课点

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 行课点名称 |
| schoolIdMap | Map\<Long,String\> | 是 | 校区 ID → 校区名称映射 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PUT /class-locations（修改行课点）

**说明：** 修改行课点

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 行课点 ID |
| name | String | 是 | 行课点名称 |
| schoolIdMap | Map\<Long,String\> | 是 | 校区 ID → 校区名称映射 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /class-locations/list（行课点列表）

**说明：** 分页查询行课点列表

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |
| name | String | 否 | 行课点名称（模糊查询） |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100, "pageNum": 1, "pageSize": 20 } }
```

---

### POST /class-locations/by-ids（按 ID 查询行课点）

**说明：** 根据 ID 列表查询行课点

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<Long\>） | Array | 是 | 行课点 ID 列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "行课点名", "schoolIdMap": {} } ] }
```

---

## CompanyController

> 公司相关信息，类级 `@RequestMapping("/company")`

### GET /company/column/list

**说明：** 查看所有公司相关信息

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "字段名", "enable": true } ] }
```

---

### POST /company/column/update

**说明：** 更新公司相关信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录 ID |
| name | String | 否 | 字段名称 |
| enable | Boolean | 否 | 是否启用 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### GET /company/column/switch

**说明：** 启用或停用公司相关信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录 ID |
| enable | Boolean | 是 | true=启用，false=停用 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

## EmployeeController

> 员工接口，类级 `@RequestMapping("employees")`

### GET /employees/get-details

**说明：** 根据员工 ID 查询员工详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": { "employeeId": 1, "employeeName": "张三", "phoneNumber": "138xxx", "departmentId": [1], "roleId": [1] } }
```

---

### GET /employees/info

**说明：** 根据 Token 或 token 参数查询员工基本信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| token | String | 否 | 员工 Token，不传则从请求头获取 |

**响应体：**
```json
{ "code": 0, "data": { "employeeId": 1, "employeeName": "张三" } }
```

---

### POST /employees

**说明：** 添加员工

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeName | String | 否 | 员工姓名 |
| employeeSex | String | 否 | 性别 |
| employeeNumber | String | 否 | 工号 |
| phoneNumber | String | 否 | 手机号 |
| teachSubject | String | 否 | 教学科目 |
| teachDegree | String | 否 | 教学程度 |
| departmentId | Long[] | 否 | 部门 ID 数组 |
| schoolAreaId | Long[] | 否 | 校区 ID 数组 |
| roleId | Long[] | 否 | 角色 ID 数组 |
| type | String | 否 | 员工类型 |
| email | String | 否 | 邮箱 |
| uploadHeadPic | String | 否 | 头像 URL |
| employmentDate | String | 否 | 入职日期（yyyy-MM-dd） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### DELETE /employees/delete

**说明：** 删除员工（离职）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /employees/queries

**说明：** 查询老师信息（关联表）

**入参（RequestParam，ModelAttribute）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 否 | 员工 ID |
| employeeName | String | 否 | 员工姓名 |
| departmentId | Long | 否 | 部门 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### POST /employees/queries1

**说明：** 单表查询老师（不关联表）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 否 | 员工 ID |
| employeeName | String | 否 | 员工姓名 |
| departmentId | Long | 否 | 部门 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### POST /employees/queriesV2

**说明：** 单表查询老师，结果分页

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeName | String | 否 | 员工姓名 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### GET /employees/queries/allEmployee

**说明：** 查询所有老师

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| atWork | Boolean | 否 | true=只返回在职员工 |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三", "status": 1 } ] }
```

---

### POST /employees/queryEmployeeByName

**说明：** 通过姓名模糊查询老师

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 员工姓名（模糊） |
| departmentId | Long | 否 | 部门 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### GET /employees/exports

**说明：** 导出员工（返回文件流）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 部门 ID |
| name | String | 否 | 员工姓名 |
| status | Integer | 否 | 员工状态（1=启用，2=停用） |

**响应体：** Excel 文件流（无 JSON 响应）

---

### PATCH /employees/update-details

**说明：** 编辑员工信息

**入参（RequestBody）：** 同 `POST /employees`（EmployeeIn 结构，employeeId 必填）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PATCH /employees/change-status

**说明：** 员工账号停用/启用

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | Long | 是 | 用户 ID |
| status | Integer | 是 | 1=启用，2=停用 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /employees/access/modules/get

**说明：** 查询用户能够访问的模块

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "模块名", "code": "module_code" } ] }
```

---

### GET /employees/school_area

**说明：** 查询员工所在的区域→校区

**入参：** 无（从 Token 获取 employeeId）

**响应体：**
```json
{ "code": 0, "data": { "areaList": [...], "schoolAreaList": [...] } }
```

---

### GET /employees/search

**说明：** 查看当前年级和校区授权下的老师信息

**入参：** 无（从 Token 获取 employeeId）

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### GET /employees/role/users

**说明：** 查看当前校区下的课程顾问信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolAreaId | Long | 是 | 校区 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### POST /employees/role/users/searchBySchoolAreaIds

**说明：** 根据校区 ID 列表查找课程顾问

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<Long\>） | Array | 是 | 校区 ID 列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### POST /employees/online/clue/distribute

**说明：** 查找课程顾问和线上运营专员（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 否 | 员工姓名 |
| schoolAreaId | Long | 否 | 校区 ID |
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页条数，默认 20 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /employees/clue/distribute/course-consultant

**说明：** 查询当前用户授权校区的课程顾问、中心校长、运营校长

**入参（RequestBody）：** 同 `DistributeEmployeeIn`（name、schoolAreaId、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### GET /employees/online/clue/attache

**说明：** 查找线上运营专员

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### GET /employees/role/users/course-consultant

**说明：** 查询所有课程顾问

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "userId": 1, "name": "张三", "phone": "138xxx" } ] }
```

---

### GET /employees/getHeadMasterList

**说明：** 获取当前登录账号授权校区下的所有课程顾问（班主任）

**入参：** 无（从 Token 获取）

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三" } ] }
```

---

### POST /employees/query-teacher-by-region

**说明：** 分页查询大区下的老师信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| regionId | Long | 否 | 大区 ID |
| name | String | 否 | 员工姓名 |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /employees/query-course-consultant-by-region

**说明：** 分页查询大区下的课程顾问

**入参（RequestBody）：** 同 `RegionEmployeeIn`（regionId、name、pageNum、pageSize）

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## JstAppAuthenticateController

> 极师通 APP 接口，类级 `@RequestMapping("/jst-app")`

### POST /jst-app/auth

**说明：** 极师通 APP 老师登录

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| account | String | 是 | 登录账号 |
| password | String | 是 | 密码 |
| identityType | Integer | 是 | 登录类型 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ..." } }
```

---

### GET /jst-app/employees/info

**说明：** 获取员工信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| token | String | 否 | 员工 Token，不传则从请求头获取 |

**响应体：**
```json
{ "code": 0, "data": { "employeeId": 1, "employeeName": "张三" } }
```

---

## MasterKeyController

> 万能密码，类级 `@RequestMapping("/masterKey")`

### GET /masterKey/getKey

**说明：** 获取当前万能密码（用于测试环境）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": "123456" }
```

---

## OrganizeController

> 部门管理，无类级 `@RequestMapping`

### GET /departments/get-staffs

**说明：** 查询部门员工（分页）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 部门 ID |
| name | String | 否 | 员工姓名 |
| employeeNumber | String | 否 | 工号 |
| recursive | Boolean | 否 | 是否递归查询子部门，默认 false |
| status | Integer | 否 | 员工状态 |
| include_school | Boolean | 否 | 是否包含校区，默认 false |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /departments

**说明：** 创建部门

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 部门名称 |
| parentId | Long | 否 | 父部门 ID |
| type | Integer | 是 | 部门类型（30=校区） |
| leaderName | String | 否 | 负责人姓名 |
| leaderId | Long | 否 | 负责人 ID |
| phone | String | 否 | 联系电话 |
| address | String | 否 | 地址 |
| shortName | String | 否 | 简称 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /teacherLevel

**说明：** 老师职称职等信息上传（Excel 文件）

**入参（multipart/form-data）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件（含工号、职级、职等列） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PATCH /departments/update

**说明：** 更新部门信息

**入参（RequestBody）：** 同 `DepartmentIn`（id 必填）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### DELETE /departments/delete

**说明：** 删除部门（无子部门且无员工时才能删除）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 部门 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /departments

**说明：** 查询所有部门（已废弃，建议用 get-sub-departments）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "部门名" } ] }
```

---

### GET /departments/get-sub-departments

**说明：** 查询部门下的所有子部门

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 父部门 ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "部门名", "children": [...] } }
```

---

### GET /departments/schools

**说明：** 获取可用大区校区信息

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "校区名", "parentId": 10 } ] }
```

---

### GET /departments/all/schools

**说明：** 获取全部大区校区信息（含不可用）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "校区名", "enable": false } ] }
```

---

### GET /departments/schools/queries

**说明：** 分页查询校区

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ids | Long[] | 否 | 校区 ID 数组 |
| areaIds | Long[] | 否 | 大区 ID 数组 |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "校区名", "area_id": 10, "area_name": "大区名" } ], "total": 100 } }
```

---

### GET /departments/queries

**说明：** 查询部门（分页）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| includeArea | Boolean | 是 | 是否包含大区 |
| name | String | 否 | 部门名称 |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### GET /departments/get-details

**说明：** 部门详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 部门 ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "部门名", "type": 30 } }
```

---

### GET /departments/region/all

**说明：** 查看所有大区

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "大区名" } ] }
```

---

### GET /departments/school/list

**说明：** 管理端分页查询校区列表

**入参（RequestParam + ModelAttribute）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |
| name | String | 否 | 校区名称 |
| enable | Boolean | 否 | 是否启用 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### PUT /departments/school

**说明：** 批量编辑校区（启用/停用等）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<DepartmentEditEnableAdminIn\>） | Array | 是 | 校区编辑参数列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /departments/school/communiqueRule

**说明：** 批量更新连报设置

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolIds | List\<Long\> | 否 | 校区 ID 列表 |
| communiqueRule | Integer | 否 | 连报规则 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /departments/school

**说明：** 更新校区详细信息

**入参（RequestBody）：** `DepartmentEditAdminIn`（含 id、name、enable 等字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /departments/school/get-details

**说明：** 查询校区详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| departmentId | Long | 是 | 校区（部门）ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "name": "校区名", "financeInfo": {} } }
```

---

### POST /departments/editConvertNum

**说明：** 更新校区折算除数

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 校区 ID |
| convertNum | Integer | 是 | 折算除数 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /departments/update-school-finance-info

**说明：** 编辑校区财务信息

**入参（RequestBody）：** `DepartmentEditAdminIn`（含财务相关字段）

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /departments/updateSchoolStore

**说明：** 更新校区线上门店

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 校区 ID |
| storeId | String | 否 | 线上门店 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /departments/getDepartmentStaff

**说明：** 获取组织架构树结构

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "部门名", "children": [...], "staffs": [...] } ] }
```

---

## PermissionListExportController

> 权限导出，类级 `@RequestMapping("/permission/list")`

### GET /permission/list/export1

**说明：** 导出角色权限列表（Excel 文件）

**入参：** 无

**响应体：** Excel 文件流（或 `{ "code": 0, "data": null }`）

---

### GET /permission/list/export2

**说明：** 导出员工角色列表（Excel 文件）

**入参：** 无

**响应体：** Excel 文件流（或 `{ "code": 0, "data": null }`）

---

## PermissionManagementController

> 权限管理 API，无类级 `@RequestMapping`

### POST /v1/permissions

**说明：** 权限分页查询（pageNum/pageSize 不传则返回全量）

**入参（RequestParam + RequestBody）：**

| 参数/字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码（RequestParam） |
| pageSize | Integer | 否 | 每页条数（RequestParam） |
| （Permission RequestBody） | Object | 否 | 权限过滤条件 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

### POST /v1/permission

**说明：** 新增或更新权限（id 为空则新增，否则更新）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 权限 ID（有则更新） |
| name | String | 否 | 权限名称 |
| code | String | 否 | 权限编码 |
| type | Integer | 否 | 权限类型 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### DELETE /v1/permission

**说明：** 删除权限

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 权限 ID |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### GET /v1/permissionGroups

**说明：** 权限组分页查询

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页条数，默认 10 |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "id": 1, "name": "权限组名", "type": 1 } ], "total": 100 } }
```

---

### POST /v1/permissionGroup

**说明：** 新增或更新权限组（id 为空则新增，否则更新）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 权限组 ID（有则更新） |
| name | String | 是 | 权限组名称 |
| permissionId | Long[] | 是 | 权限 ID 数组 |
| type | Integer | 是 | 权限组类型 |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### DELETE /v1/permissionGroup

**说明：** 删除权限组

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 权限组 ID |

**响应体：**
```json
{ "code": 0, "data": 1 }
```

---

### POST /v2/menuTree/get

**说明：** 根据员工 ID 查询菜单树

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "菜单名", "code": "menu_code", "children": [...] } ] }
```

---

## PlasoAuthController

> 伯索相关接口，类级 `@RequestMapping("/plaso")`

### POST /plaso/auth/employee

**说明：** 伯索用户登录（账号密码）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| account | String | 是 | 登录账号 |
| password | String | 是 | 密码 |
| identityType | Integer | 是 | 登录类型 |
| type | String | 否 | 用户类型（employee/customer） |
| assistant | Boolean | 否 | 是否助教 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ..." } }
```

---

### POST /plaso/auth/dingQR

**说明：** 钉钉扫码登录伯索

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 钉钉扫码授权码 |
| appKey | String | 否 | 钉钉应用 Key |
| terminal | String | 否 | 终端类型 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ..." } }
```

---

## TeacherController

> 老师相关接口，类级 `@RequestMapping("teachers")`

### GET /teachers/queries

**说明：** 查询老师信息

**入参（RequestParam，ModelAttribute）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 否 | 老师 ID |
| teachDegree | String | 否 | 教学程度 |
| schoolAreaId | Long | 否 | 校区 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "employeeName": "张三", "teachDegree": "高中" } ] }
```

---

### POST /teachers/modify

**说明：** 修改老师信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| teacherId | Long | 是 | 老师 ID |
| schools | List\<Number\> | 否 | 授权校区 ID 列表 |
| teachDegree | String | 否 | 教学程度 |
| operatorId | Long | 否 | 操作人 ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### PATCH /teachers/setPwForAssistant

**说明：** 修改自己助教的密码

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| password | String | 是 | 新密码 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## WorkbenchMenuController

> 工作台自定义菜单，类级 `@RequestMapping("/workbench/menu")`

### POST /workbench/menu/get

**说明：** 根据员工 ID 查询自定义控制台菜单

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "name": "菜单名", "url": "/xxx", "sort": 1 } ] }
```

---

### POST /workbench/menu/update/batch

**说明：** 批量修改员工控制台菜单信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<WorkbenchMenu\>） | Array | 是 | 菜单列表（含 id、name、url、sort 等） |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /workbench/menu/update/batch/by-employee-id

**说明：** 根据员工 ID 批量修改控制台菜单

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | Long | 是 | 员工 ID |
| workbenchMenus | List\<WorkbenchMenu\> | 否 | 菜单列表 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

---

## DingAuthController

> 钉钉登录，类级 `@RequestMapping("/dingAuth")`

### GET /dingAuth/h5/common-auth-no-bind

**说明：** 钉钉 H5 微应用免密登录（不需要绑定自研系统）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 钉钉授权码 |
| client | String | 是 | 应用标识（对应配置中的 appSecret） |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ...", "employeeId": 1, "employeeName": "张三" } }
```

---

### GET /dingAuth/h5/common-auth

**说明：** 钉钉 H5 微应用免密登录（需要绑定自研系统）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 钉钉授权码 |
| client | String | 是 | 应用标识 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ...", "employeeId": 1, "employeeName": "张三" } }
```

---

## IDingTalkController

> 自研钉钉账号关系对接，无类级 `@RequestMapping`（路径由接口定义）

### GET /ding/token（getToken by appKey+appSecret）

**说明：** 获取钉钉 Token（传 appKey + appSecret）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appKey | String | 是 | 钉钉应用 Key |
| appSecret | String | 是 | 钉钉应用 Secret |

**响应体：**
```json
{ "code": 0, "data": "access_token_xxx" }
```

---

### GET /ding/token（getToken by appKey only）

**说明：** 获取钉钉 Token（仅传 appKey，Secret 从配置读取）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appKey | String | 是 | 钉钉应用 Key |

**响应体：**
```json
{ "code": 0, "data": "access_token_xxx" }
```

---

### POST /ding/info（getDingInfo by employeeIds）

**说明：** 根据员工 ID 列表批量查询钉钉绑定信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<Long\>） | Array | 是 | 员工 ID 列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "dingUserId": "xxx", "phone": "138xxx" } ] }
```

---

### POST /ding/info/by-job-number（getDingInfoByJobNumber）

**说明：** 根据工号列表批量查询钉钉绑定信息

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<String\>） | Array | 是 | 工号列表 |

**响应体：**
```json
{ "code": 0, "data": [ { "jobNumber": "E001", "dingUserId": "xxx" } ] }
```

---

---

## QywxController

> 企业微信账号关系对接，无类级 `@RequestMapping`

### GET /get-token

**说明：** 获取企业微信 Access Token

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| app | String | 是 | 应用标识（对应配置中的 appSecret） |

**响应体：**
```json
{ "code": 0, "data": "access_token_xxx" }
```

---

### POST /update-manually

**说明：** 手动触发企业微信企业信息同步

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /auth/workWechat

**说明：** 企微扫码登录

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | String | 是 | 企微授权码 |
| app | String | 是 | 应用标识 |

**响应体：**
```json
{ "code": 0, "data": { "token": "eyJ...", "employeeId": 1, "employeeName": "张三" } }
```

---

### GET /auth/by-user-id

**说明：** 根据企微 userId 查询绑定信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | String | 是 | 企微 userId |

**响应体：**
```json
{ "code": 0, "data": { "userId": "xxx", "employeeId": 1, "phone": "138xxx" } }
```

---

### POST /enterprise

**说明：** 根据 userId 或 phone 批量查询企微绑定信息（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userIds | List\<Long\> | 否 | 用户 ID 列表（与 phones 至少传一个） |
| phones | List\<String\> | 否 | 手机号列表（与 userIds 至少传一个） |
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数（最大 100） |

**响应体：**
```json
{ "code": 0, "data": { "list": [ { "userId": 1, "qywxUserId": "xxx", "phone": "138xxx" } ], "total": 100 } }
```

---

## BeisenController

> 北森数据同步（内部测试接口），无类级 `@RequestMapping`

### GET /beisen/employee/subset/result

**说明：** 手动触发同步北森员工职级职等分数信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| param | String | 否 | 日期范围，格式 `startDate,stopDate`（yyyy-MM-dd） |

**响应体：** `"success"`（纯文本）

---

### GET /beisen/employee/job

**说明：** 手动触发同步北森员工职级职等信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| param | String | 否 | 日期范围，格式 `startDate,stopDate` |

**响应体：** `"success"`（纯文本）

---

### GET /beisen/employee/employeeInfo

**说明：** 手动触发同步北森员工任职记录数据

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| param | String | 否 | 日期范围，格式 `startDate,stopDate` |

**响应体：** `"success"`（纯文本）

---

### GET /beisen/employee/pulltest

**说明：** 手动触发拉取北森报表数据

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| param | String | 否 | 报表 ID 列表（逗号分隔），不传则使用默认 8 个报表 |

**响应体：** `"success"`（纯文本）

---

### GET /beisen/attendance/test

**说明：** 手动触发同步北森考勤数据

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| param | String | 否 | 月份范围，格式 `yyyy-M,yyyy-M`，不传则默认上月 |

**响应体：** `"success"`（纯文本）

---

---

## BeisenEmployeeRecordInfoController

> 北森员工职级信息（新），无类级 `@RequestMapping`

### GET /beisen/employee/queryJobPositionByJobNumber

**说明：** 根据工号查询职位信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| jobNumber | String | 是 | 员工工号 |

**响应体：**
```json
{ "code": 0, "data": { "jobNumber": "E001", "jobPosition": "高级教师", "jobLevel": "P6" } }
```

---

### POST /beisen/employee/record/info/enum/query

**说明：** 查询北森员工职级信息枚举

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （EmployeeSalaryInfoLatestEnumQuery） | Object | 是 | 枚举查询条件 |

**响应体：**
```json
{ "code": 0, "data": { "jobLevelList": [...], "jobPositionList": [...] } }
```

---

### POST /beisen/employee/record/info/query（接口定义路径）

**说明：** 分页查询北森员工职级信息（实现 BeisenEmployeeRecordInfoApi 接口）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |
| serviceTypes | List\<Integer\> | 是 | 服务类型列表（0=主职，1=兼职） |
| jobNumber | String | 否 | 工号 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## BeisenEmployeeSalaryInfoLatestController

> 北森员工职级信息（老），无类级 `@RequestMapping`

### POST /beisen/employee/salary/info/latest/enum/query

**说明：** 查询北森员工职级信息枚举

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （EmployeeSalaryInfoLatestEnumQuery） | Object | 是 | 枚举查询条件 |

**响应体：**
```json
{ "code": 0, "data": { "jobLevelList": [...], "jobPositionList": [...] } }
```

---

### POST /beisen/employee/salary/info/latest/query（接口定义路径）

**说明：** 分页查询北森员工薪资职级信息（实现 BeisenEmployeeSalaryInfoLatestApi 接口）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页条数 |
| serviceTypes | List\<Integer\> | 是 | 服务类型列表 |
| jobNumber | String | 否 | 工号 |

**响应体：**
```json
{ "code": 0, "data": { "list": [...], "total": 100 } }
```

---

## SchoolFinanceController

> 校区财务，类级 `@RequestMapping("/schoolFinance")`

### POST /schoolFinance/create

**说明：** 新建校区财务记录

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 否 | 校区 ID |
| （其他 SchoolFinance 字段） | - | - | 财务相关字段 |

**响应体：**
```json
{ "code": 0, "data": "新增成功" }
```

---

### POST /schoolFinance/getById

**说明：** 根据 ID 查询校区财务

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录 ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "schoolId": 100 } }
```

---

### POST /schoolFinance/deleteById

**说明：** 根据 ID 删除校区财务

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录 ID |

**响应体：**
```json
{ "code": 0, "data": "删除成功" }
```

---

### POST /schoolFinance/list

**说明：** 查询校区财务列表

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 否 | 校区 ID |
| （其他 SchoolFinance 字段） | - | - | 过滤条件 |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "schoolId": 100 } ] }
```

---

### POST /schoolFinance/bacthInsert

**说明：** 批量新增校区财务

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （List\<SchoolFinance\>） | Array | 是 | 校区财务列表 |

**响应体：**
```json
{ "code": 0, "data": "批量新增成功" }
```

---

### POST /schoolFinance/finance/import

**说明：** 批量修改校区财务（Excel 导入）

**入参（multipart/form-data）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件（.xlsx 或 .xls） |

**响应体：**
```json
{ "code": 0, "data": "导入成功!" }
```

---

---

## YongHongController

> 永洪报表相关接口，无类级 `@RequestMapping`

### POST /yonghong/user/login

**说明：** 永洪用户登录（form 表单提交）

**入参（RequestParam，application/x-www-form-urlencoded）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| token | String | 是 | 自研系统 Token |

**响应体：**
```json
{ "userId": "xxx", "userName": "张三", "email": "xxx@xxx.com" }
```

> 注意：此接口直接返回 `YongHongUserInfo` 对象，不包装 `Result`

---

## PolarisController

> Polaris 服务发现相关，无类级 `@RequestMapping`

### GET /polaris/discovery

**说明：** 获取 Polaris 服务实例列表（仅返回健康实例）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "namespace": "default", "service": "service-user", "host": "172.16.x.x", "port": 8080 } ] }
```

---

### GET /polaris/service/urls

**说明：** 获取指定服务的 Swagger 接口信息

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| host | String | 是 | 服务 IP |
| port | String | 是 | 服务端口 |

**响应体：**
```json
{ "code": 0, "data": { "swagger": "2.0", "paths": { "/xxx": {} } } }
```

---

## 附录：通用响应格式

所有接口（除 YongHongController）统一返回：

```json
{
  "code": 0,
  "data": "...",
  "msg": "success"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| code | Integer | 0=成功，非 0=失败 |
| data | Any | 业务数据 |
| msg | String | 提示信息 |
