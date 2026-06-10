---
inclusion: manual
---

# 情报中心（intelligence-center）API 接口参考

> 服务模块：`service-intelligence-center`
> 基础路径前缀由网关统一注入，Controller 层路径如下所示。

---

## AddressController

> 类路径：`/address`

### POST /address/confirm

**说明：** 确认选址

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lng | Double | 是 | 经度 |
| lat | Double | 是 | 纬度 |
| adcode | String | 是 | 行政区划代码 |

> `employeeId` 由服务端从登录上下文自动注入，无需前端传入。

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "lng": 104.06, "lat": 30.67, "adcode": "510104", "status": 1, ... } }
```

---

### POST /address/collect

**说明：** 收藏选址

**入参（RequestBody）：** `Address` 实体（直接传选址对象）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 选址ID（收藏已有记录时传） |
| （其他 Address 字段） | - | - | 视业务需要传入 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /address/point/score

**说明：** 点位得分刷新（重新计算选址综合评分）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 选址ID |
| adcode | String | 是 | 行政区划代码 |
| curBalance | Integer | 否 | 当前余额（万元） |
| recycleAll | Integer | 否 | 全部回收期（月） |
| sceneScore | Double | 否 | 场景得分 |
| useRatio | Double | 否 | 使用率（%） |
| rent | Double | 否 | 租金（元/㎡/月） |
| fitment | Double | 否 | 装修费（元/㎡） |
| areaScore | Integer | 是 | 区域得分 |
| bazaarScore | Integer | 是 | 市场得分 |

**响应体：**
```json
{ "code": 0, "data": { "pointScore": 85, "score": 88, "financeScore": 70, "siteScore": 90, ... } }
```

---

### POST /address/query

**说明：** 查询选址列表（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码（继承 PageIn） |
| pageSize | Integer | 否 | 每页条数（继承 PageIn） |
| adcodes | List\<String\> | 否 | 行政区划代码列表筛选 |
| schoolIds | List\<Long\> | 是 | 权限校区ID列表 |
| keyword | String | 否 | 关键词搜索 |
| status | Integer | 否 | 状态筛选 |

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [ { "id": 1, "lng": 104.06, "lat": 30.67, ... } ] } }
```

---

### GET /address/compare

**说明：** 选址对比（查询单条详情用于对比）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "lng": 104.06, "lat": 30.67, ... } }
```

---

### GET /address/un-collect

**说明：** 取消收藏

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ids | String | 是 | 选址ID列表，逗号分隔 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /address/getadcode

**说明：** 根据极客校ID获取市区 adcode

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| schoolId | Long | 是 | 极客校ID |

**响应体：**
```json
{ "code": 0, "data": { "adcode": "510104", "name": "锦江区", "level": "district", ... } }
```

---

### GET /address/flash

**说明：** 选址刷新（重新拉取最新数据）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "lng": 104.06, ... } }
```

---

### POST /address/export

**说明：** 导出选址（异步，返回任务ID）

**入参（RequestBody）：** 同 `/address/query` 的 `QueryAddressIn`

**响应体：**
```json
{ "code": 0, "data": 123456 }
```
> `data` 为导出任务ID，可轮询下载状态。

---

### GET /address/download-market-report

**说明：** 下载市场分析报告

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": "https://oss.example.com/report/xxx.pdf" }
```

---

### POST /address/bind

**说明：** 绑定选址和校区

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| addressId | Long | 是 | 选址ID |
| schoolId | Long | 是 | 学校ID |
| schoolName | String | 是 | 学校名称 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /address/query-by-id

**说明：** 根据ID查询选址详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "lng": 104.06, "lat": 30.67, ... } }
```

---

### POST /address/edit

**说明：** 编辑选址

**入参（RequestBody）：** `Address` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 选址ID |
| （其他 Address 字段） | - | - | 需要修改的字段 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## AreaRankController

> 类路径：`/area/rank`

### POST /area/rank/query

**说明：** 区域排名查询（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码（继承 PageIn） |
| pageSize | Integer | 否 | 每页条数（继承 PageIn） |
| areaIds | List\<Long\> | 是 | 区域ID列表 |
| type | String | 否 | 排名类型 |

**响应体：**
```json
{ "code": 0, "data": { "total": 50, "list": [ { ... } ] } }
```

---

### POST /area/rank/export

**说明：** 区域排名导出（异步，返回任务ID）

**入参（RequestBody）：** 同 `/area/rank/query` 的 `QueryAreaRankIn`

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

---

## FocusController

> 类路径：`/focus`

### POST /focus/add

**说明：** 收藏外部信息

**入参（RequestBody）：** `Focus` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （Focus 实体字段） | - | - | 外部信息收藏对象 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /focus/update

**说明：** 取消收藏（更新收藏状态）

**入参（RequestBody）：** `Focus` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 收藏记录ID |
| （其他 Focus 字段） | - | - | 需要更新的字段 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## GuideController

> 类路径：`/guide`

### GET /guide/need-guide

**说明：** 查询是否需要引导（功能新手引导）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| featureKey | String | 是 | 功能标识 key |

**响应体：**
```json
{ "code": 0, "data": true }
```
> `data` 为 `true` 表示需要展示引导，`false` 表示已引导过。

---

### GET /guide/save

**说明：** 保存引导记录（标记已完成引导）

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| featureKey | String | 是 | 功能标识 key |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## RelationController

> 类路径：`/relation`

### POST /relation/line

**说明：** 连线（建立外部信息与其他对象的关联）

**入参（RequestBody）：** `AddRelationIn`（继承 `Relation`）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| externalId | Long | 否 | 外部信息ID |
| externalType | String | 否 | 外部信息类型 |
| relationId | Long | 否 | 关联对象ID |
| relationType | String | 否 | 关联对象类型 |
| externalLongitude | Double | 否 | 外部信息经度 |
| externalLatitude | Double | 否 | 外部信息纬度 |
| relationLongitude | Double | 否 | 关联对象经度 |
| relationLatitude | Double | 否 | 关联对象纬度 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /relation/cancel

**说明：** 取消连线

**入参（RequestBody）：** `Relation` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 否 | 关联记录ID |
| externalId | Long | 否 | 外部信息ID |
| relationId | Long | 否 | 关联对象ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

## FitProgressController

> 类路径：`/fit-progress`

### GET /fit-progress/optional/address

**说明：** 获取可选选址列表（用于装建进度关联选址）

**入参：** 无

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "lng": 104.06, "lat": 30.67, ... } ] }
```

---

### POST /fit-progress/add

**说明：** 新增装建进度

**入参（RequestBody）：** `FitProgress` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （FitProgress 实体字段） | - | - | 装建进度信息 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /fit-progress/query

**说明：** 查询装建进度列表（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码（继承 PageIn） |
| pageSize | Integer | 否 | 每页条数（继承 PageIn） |
| keyword | String | 否 | 关键词搜索 |
| areaIds | List\<Long\> | 是 | 权限区域ID列表 |

> `employeeId` 由服务端从登录上下文自动注入。

**响应体：**
```json
{ "code": 0, "data": { "total": 20, "list": [ { ... } ] } }
```

---

### GET /fit-progress/query/log

**说明：** 查询装建进度编辑记录

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 装建进度ID |

**响应体：**
```json
{ "code": 0, "data": [ { "id": 1, "content": "...", "createTime": "2024-01-01T10:00:00", ... } ] }
```

---

### POST /fit-progress/edit

**说明：** 编辑装建进度

**入参（RequestBody）：** `FitProgress` 实体

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 装建进度ID |
| （其他 FitProgress 字段） | - | - | 需要修改的字段 |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /fit-progress/notify

**说明：** 钉钉通知相关责任人

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 装建进度ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /fit-progress/close

**说明：** 完结装建进度

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 装建进度ID |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /fit-progress/query/employee

**说明：** 根据姓名查询指定角色的用户

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | 员工姓名（模糊搜索） |
| type | Integer | 是 | 角色类型 |

**响应体：**
```json
{ "code": 0, "data": [ { "employeeId": 1, "name": "张三", "number": "G001", ... } ] }
```

---

### POST /fit-progress/export

**说明：** 导出装建进度（异步，返回任务ID）

**入参（RequestBody）：** 同 `/fit-progress/query` 的 `QueryFitProgressIn`

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

---

## DistrictController

> 类路径：`/district`

### GET /district/get

**说明：** 查询行政县区筛选项（全量列表，用于前端下拉选择）

**入参：** 无

**响应体：**
```json
{
  "code": 0,
  "data": [
    { "adcode": "510104", "name": "锦江区", "level": "district", "parentAdcode": "510100" }
  ]
}
```

---

## MarketController

> 类路径：`/market`

### POST /market/check

**说明：** 检验宏观数据是否重复（新增前校验）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| year | Integer | 是 | 年份 |
| adcode | String | 是 | 县区 adcode |

**响应体：**
```json
{ "code": 0, "data": null }
```
> 若重复则返回业务异常（code ≠ 0）。

---

### POST /market/add

**说明：** 新增宏观数据记录

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| year | Integer | 是 | 年份 |
| adcode | String | 是 | 县区 adcode |
| province | String | 是 | 省份名称 |
| city | String | 是 | 城市名称 |
| district | String | 是 | 区县名称 |
| type | String | 否 | 区县类型（主城/地级市/郊区） |
| longResidents | Double | 否 | 常住人口（万人） |
| longResidentsCity | Double | 否 | 常住城镇人口（万人） |
| cityRate | Double | 否 | 城镇化率（%） |
| pcdi | Double | 否 | 城镇人均可支配收入（元） |
| acreage | Double | 否 | 土地面积（平方公里） |
| primary | Long | 否 | 小学在校学生数 |
| middle | Long | 否 | 中学在校学生数 |
| middlePrimary | Long | 否 | 中小学在校学生数 |
| studentRate | Double | 否 | 在校生密度 |
| gdp | Double | 否 | GDP（亿元） |
| born | Long | 否 | 出生人口数 |

> `createId`、`createName`、`createTime`、`updateId`、`updateName`、`updateTime` 由服务端自动注入。

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### POST /market/edit

**说明：** 编辑宏观数据记录

**入参（RequestBody）：** 同 `/market/add` 的 `AddMarketIn`，需额外传 `id`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录ID |
| （其他字段同 add） | - | - | - |

**响应体：**
```json
{ "code": 0, "data": null }
```

---

### GET /market/detail

**说明：** 宏观数据详情

**入参（RequestParam）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 记录ID |

**响应体：**
```json
{ "code": 0, "data": { "id": 1, "year": 2024, "adcode": "510104", "province": "四川省", ... } }
```

---

### POST /market/query

**说明：** 宏观数据列表查询（分页）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | Integer | 否 | 页码（继承 PageIn） |
| pageSize | Integer | 否 | 每页条数（继承 PageIn） |
| year | Integer | 是 | 年份 |
| adcodes | List\<String\> | 是 | 末级 adcode 列表 |
| type | String | 否 | 区县类型筛选 |

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [ { "id": 1, "year": 2024, ... } ] } }
```

---

### POST /market/query/rank

**说明：** 宏观数据排名查询（分页）

**入参（RequestBody）：** 同 `/market/query` 的 `QueryMarketIn`

**响应体：**
```json
{ "code": 0, "data": { "total": 100, "list": [ { "adcode": "510104", "rank": 1, ... } ] } }
```

---

### POST /market/export/rank

**说明：** 宏观数据排名导出（异步，返回任务ID）

**入参（RequestBody）：** 同 `/market/query` 的 `QueryMarketIn`

**响应体：**
```json
{ "code": 0, "data": 123456 }
```

---

### POST /market/template

**说明：** 批量导入 - 下载 Excel 模板（直接返回文件流）

**入参（RequestBody）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| year | Integer | 否 | 模板年份 |
| adcodes | List\<Object\> | 否 | 预填区域列表，每项含 `adcode`（String）和 `name`（String，格式：省/市/区） |

**响应体：** 直接返回 `.xlsx` 文件流（`Content-Type: application/vnd.ms-excel`）

---

### POST /market/batchSave

**说明：** 批量导入 - 上传 Excel 文件保存宏观数据

**入参（multipart/form-data）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | MultipartFile | 是 | Excel 文件（.xlsx），列顺序：年份、省、市、区、类型、常住人口、常住城镇人口、城镇化率、人均可支配收入、土地面积、小学在读、中学在读、中小学在读、在校生密度、GDP、出生人口 |

**响应体：**
```json
{ "code": 0, "data": null }
```
> 若数据校验失败（省市区不存在、数值超范围、超3000条等），返回业务异常（code ≠ 0），message 中包含具体行号和错误原因。
