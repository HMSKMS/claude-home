---
inclusion: manual
---

# common/api 模块速查索引

> 手动引用：在 chat 中输入 `#api-index` 获取此索引。
> 帮我写用例脚本时，优先查此文件确认模块路径、入参结构和数据文件依赖。

---

## 模块总览

| 模块路径 | 功能 | auto_mode 支持 |
|---------|------|---------------|
| `data_create/student_create.py` | 创建学生 | ✅ |
| `data_create/add_clue.py` | 创建线索 | ✅ |
| `data_create/edit_clue.py` | 编辑线索 | ✅ |
| `data_create/update_phone.py` | 更新学生手机号 | ✅ |
| `data_create/create_course_and_class.py` | 创建课程+班级 | ❌ 仅 manual |
| `data_create/create_class.py` | 仅创建班级（已有课程） | ❌ 仅 manual |
| `data_create/schedule_create.py` | 班级排课 | ❌ 仅 manual |
| `data_create/create_bouti_course_and_class.py` | 创建精品课程+班级 | ❌ 仅 manual |
| `enroll/stu_enroll_class.py` | 学员报普通班 | ✅ |
| `enroll/stu_enroll_boutique.py` | 学员报精品班 | ✅ |
| `enroll/stu_enroll_multi.py` | 学员批量报多班 | ✅ |
| `class_change/class_change.py` | 学员转班 | ✅ |
| `refund/bank_card_refund.py` | 银行卡退款全流程 | ❌ 仅 manual |
| `refund/bouti_bank_card_refund.py` | 精品班银行卡退款 | ❌ 仅 manual |
| `classroom_search/search_classroom.py` | 查询并缓存教室列表 | ❌ 仅 manual |
| `intelligence_center/public_school_search.py` | 公立校列表基准测试 | ❌ 仅 manual |
| `xxl_job/trigger.py` | XXL-JOB 触发器底层封装 | — 被 run_trigger.py 调用 |
| `zentao/xmind_to_can_dao_plus.py` | XMind 用例导入禅道 | — GUI 工具 |
| `zentao/md_to_zentao.py` | Markdown 用例导入禅道 | — GUI 工具 |
| `run_auto_script.py` | 用例驱动器（子进程执行原子脚本） | — 被用例脚本调用 |

---

## 详细说明

### `data_create/student_create.py`
**功能**：创建学生，写入 `students.json` 记忆文件（studentName → studentId 映射）。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "stu_name": "薪酬价值链",
    "phone": "17508881234",
    "child_type": "一孩",
    "attend_grade": "零年级",
    "attend_class": "1"
  }
]
```
字段说明：
- `stu_name` / `student_name` / `name`：学生姓名（必填）
- `phone`：手机号（默认 `17508881234`）
- `child_type`：一孩/二孩/三孩/四孩/五孩（默认一孩）
- `attend_grade`：零年级～高三（默认零年级）
- `attend_class`：班级编号字符串（默认 `"1"`）

**读写数据文件**：
- 写：`{RECORDS_DIR}/students.json`（追加 studentName→studentId 映射）
- 写：`{RECORDS_DIR}/last_input/create_stu_last_inputs.json`（上次输入缓存）

---

### `data_create/add_clue.py`
**功能**：手动创建线索（clue/manualInputAdd），成功后反查线索 ID 写入 `clue.json`。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "studentName": "scrmV34-男-一孩-数学-小程序",
    "contactType": "PHONE",
    "contactInfo": "17508880000",
    "belong": "PERSON",
    "childType": "一孩",
    "demandSubject": "数学",
    "sourceId": 143,
    "collectPerson": "孟科",
    "createSchoolAreaId": 2371
  }
]
```
字段说明：
- `contactType`：PHONE / WECHAT
- `belong`：PERSON / PUBLIC
- `childType`：一孩/二孩/三孩/四孩/五孩
- `demandSubject`：数学/物理/英语/化学/语文/创新/书法
- 未填字段使用 `DEFAULT_FORM_DATA` 默认值

**读写数据文件**：
- 读：`common/data/employee_info.json`（collectPerson 下拉数据源）
- 写：`{RECORDS_DIR}/clue.json`（追加线索快照：id/studentName/schoolArea 等）
- 写：`common/data/last_input/clue_last_input.json`（上次输入缓存）

---

### `data_create/edit_clue.py`
**功能**：编辑已有线索（clue/manualInputEdit），需提供 `clueId`。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "clueId": 12345678,
    "studentName": "scrmV34-女-二孩-数学-小程序",
    "contactType": "PHONE",
    "contactInfo": "17508880003",
    "childType": "二孩",
    "demandSubject": "数学",
    "clueStatus": "FOLLOWING",
    "publicGrade": "中班"
  }
]
```
字段说明：
- `clueId`（必填）：要编辑的线索 ID
- `clueStatus`：FOLLOWING / NEW / INVALID / CONVERTED / CLOSED / PUBLIC_SEA
- 未填字段使用 `DEFAULT_EDIT_BODY` 默认值

**读写数据文件**：
- 读：`common/data/employee_info.json`（collectPerson 下拉数据源）
- 不写数据文件（纯接口调用）

---

### `data_create/update_phone.py`
**功能**：更新学生联系人手机号（student/updateContactInfo）。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "studentName": "薪酬价值链",
    "studentId": 10886676,
    "schoolArea": 2371,
    "phone": "17508881235",
    "identity": "爷爷",
    "primary": "true"
  }
]
```
字段说明：
- `identity`：爷爷/爸爸/外婆/妈妈/奶奶/外公/其他
- `primary`：`"true"` / `"false"`

**读写数据文件**：
- 读：`{RECORDS_DIR}/students.json`（验证 studentName 与 studentId 是否匹配）
- 不写数据文件

---

### `data_create/create_course_and_class.py`
**功能**：创建课程（api1）+ 查询课程（api2）+ 创建班级（api3）+ 查询班级取 classId（api4）+ 绑定教材（api5），写入 `classes.json` 和 `courses.json`。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗。

**读写数据文件**：
- 读：`{RECORDS_DIR}/employee_info.json`（班主任下拉）
- 读：`{RECORDS_DIR}/classrooms.json`（教室下拉，按 schoolAreaId 分块）
- 写：`{RECORDS_DIR}/classes.json`（追加 class_id/course_id/className/courseName）
- 写：`{RECORDS_DIR}/courses.json`（追加课程记录）
- 写：`{RECORDS_DIR}/last_input/create_course_and_class_course_dialog.json`（上次课程弹窗缓存）

---

### `data_create/create_class.py`
**功能**：仅创建班级（已有课程 ID），调用 api2 courses/query → api3 classes/add → api4 classes/query → api5 bindTextbook，写入 `classes.json`。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗。

**读写数据文件**：
- 读：`{RECORDS_DIR}/employee_info.json`
- 读：`{RECORDS_DIR}/classrooms.json`
- 写：`{RECORDS_DIR}/classes.json`

---

### `data_create/schedule_create.py`
**功能**：为已有班级排课，弹窗选班级/教室/教师/课次数，调用冲突检测接口后更新课表，写入 `class_schedule.json`。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗。

**读写数据文件**：
- 读：`{RECORDS_DIR}/classes.json`（班级列表）
- 读：`{RECORDS_DIR}/boutique_classes.json`（精品班列表）
- 读：`{RECORDS_DIR}/classrooms.json`（教室列表）
- 读：`{RECORDS_DIR}/employee_info.json`（教师列表）
- 写：`{RECORDS_DIR}/class_schedule.json`（排课记录）
- 写：`{RECORDS_DIR}/last_input/schedule_create_last_ui.json`（上次弹窗缓存）

---

### `enroll/stu_enroll_class.py`
**功能**：学员报普通班全流程（goods 查询 → 优惠匹配 → 算价 → 下单 → 合并支付），写入 `class_stu_info.json`。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "stu_id": 10886676,
    "class_id": 100650616,
    "storeId": 2371,
    "creator_store_id": 2371,
    "group_key_suffix": "SUBJECT",
    "courseType": "CLASS",
    "courseTeachWay": "FACE",
    "courseSubType": "LOW",
    "courseGrade": "0",
    "courseSubject": "MATH",
    "courseTerm": "SUMMER",
    "courseYear": 2026,
    "buyNum": 18,
    "coursePeriod": 18,
    "totalPrice": 1800,
    "operatorId": 14703
  }
]
```

**读写数据文件**：
- 读：`{RECORDS_DIR}/classes.json`（班级信息）
- 读：`{RECORDS_DIR}/students.json`（学员姓名反查）
- 读：`{RECORDS_DIR}/employee_info.json`（操作人列表）
- 写：`{RECORDS_DIR}/class_stu_info.json`（追加报班记录）
- 写：`{RECORDS_DIR}/last_input/stu_enroll_class_last_stu_id.json`
- 写：`{RECORDS_DIR}/last_input/stu_enroll_class_last_success.json`

---

### `enroll/stu_enroll_boutique.py`
**功能**：学员报精品班全流程，写入 `boutique_class_stu_info.json`。

**auto_mode 入参**：结构与 `stu_enroll_class.py` 类似，班级来源为 `boutique_classes.json`。

**读写数据文件**：
- 读：`{RECORDS_DIR}/boutique_classes.json`
- 读：`{RECORDS_DIR}/students.json`
- 读：`{RECORDS_DIR}/employee_info.json`
- 写：`{RECORDS_DIR}/boutique_class_stu_info.json`

---

### `enroll/stu_enroll_multi.py`
**功能**：学员批量报多个班（循环调用报班流程）。

**auto_mode 入参**：列表，每项为一次报班参数（同 `stu_enroll_class.py`）。

**读写数据文件**：同 `stu_enroll_class.py`，多次追加写入 `class_stu_info.json`。

---

### `class_change/class_change.py`
**功能**：学员转班（查询转出班列表 → 选转出班 → 提交转班），写入 `class_change_records.json`。

**auto_mode 入参**（支持单对象或列表）：
```json
[
  {
    "classIdOut": 100650628,
    "classIdIn": 100650616,
    "studentIds": [10891358, 10888696],
    "reason": "转班原因说明"
  }
]
```

**读写数据文件**：
- 读：`{RECORDS_DIR}/class_stu_info.json`（学员列表）
- 读：`{RECORDS_DIR}/classes.json`（转入班列表）
- 写：`{RECORDS_DIR}/class_change_records.json`（追加转班记录）
- 写：`{RECORDS_DIR}/class_change_last_student.json`（上次选中学员缓存）

---

### `refund/bank_card_refund.py`
**功能**：银行卡退款全流程（可退查询 → 原单校验 → 退款申请 → 退款记录查询 → 审批通过），支持批量多学员。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗。

**读写数据文件**：
- 读：`{RECORDS_DIR}/class_stu_info.json`（学员列表）
- 读/写：`{RECORDS_DIR}/bank_card_refund_prefs.json`（弹窗偏好缓存）

---

### `refund/bouti_bank_card_refund.py`
**功能**：精品班银行卡退款全流程，逻辑与 `bank_card_refund.py` 相同，数据源为精品班。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗。

**读写数据文件**：
- 读：`{RECORDS_DIR}/boutique_class_stu_info.json`
- 读/写：`{RECORDS_DIR}/bouti_bank_card_refund_prefs.json`

---

### `classroom_search/search_classroom.py`
**功能**：按 schoolAreaId 查询教室列表（过滤 status=1），追加写入 `classrooms.json`（多块缩进 JSON 格式）。

**auto_mode**：❌ 未实现，仅支持 manual 弹窗输入 schoolAreaId。

**读写数据文件**：
- 写：`{RECORDS_DIR}/classrooms.json`（追加一块 `{schoolAreaId, classrooms:[...]}` JSON）

---

### `intelligence_center/public_school_search.py`
**功能**：对 `DEP_SCHOOL_IDS` 列表中每个 ID 单独请求公立校列表接口，比较各校区返回的学校总数，输出最大值及对应 depSchoolId。

**auto_mode**：❌ 门面已接入但无具体实现，直接运行即执行基准测试。

**读写数据文件**：不读写数据文件（纯接口调用，结果打印到控制台）。

---

### `xxl_job/trigger.py`
**功能**：XXL-JOB Admin「执行一次」底层封装，POST `jobinfo/trigger`，供项目级 `run_trigger.py` 调用。

**直接使用方式**（在 `run_trigger.py` 中）：
```python
from common.api.xxl_job.trigger import trigger_job
trigger_job(job_id=727, executor_param="")
```

**鉴权优先级**：环境变量 `XXL_JOB_TRIGGER_COOKIE` > `config.XXL_JOB_LOGIN_IDENTITY`。

**读写数据文件**：不读写数据文件。

---

### `zentao/xmind_to_can_dao_plus.py`
**功能**：解析 XMind 用例文件（`flag-red` 标记模块），批量导入禅道，支持创建任务、完成并关闭任务。

**使用方式**：直接运行，弹窗选择功能（导入用例 / 创建任务 / 完成并关闭任务）。

**XMind 格式约定**：
- 根节点标题：`{product_id}||{项目名称}`
- 模块节点：打上 `flag-red` 标记
- 用例节点：模块节点的子节点
- 步骤节点：用例节点的子节点
- 预期节点：步骤节点的子节点

**读写数据文件**：不读写工作区数据文件（直接与禅道 API 交互）。

---

### `zentao/md_to_zentao.py`
**功能**：解析 `*_testcase.md` 格式的 Markdown 用例文档，直接导入禅道，绕过 XMind 中间格式。

**Markdown 格式约定**：
```markdown
### S01 模块名称
#### **测试用例N：标题（TC-SXX-XXX）**
- **前置条件**：（可写"优先级：P1"覆盖默认 P3）
  - 条件描述
- **测试步骤**：
  - 1. 步骤描述
- **预期结果**：
  - 1. 预期描述
```

**使用方式**：直接运行，弹窗选 `.md` 文件 → 填 product_id / 账号密码 → 预览确认 → 导入。

**读写数据文件**：不读写工作区数据文件。

---

### `run_auto_script.py`
**功能**：用例驱动器，以子进程方式执行 `common/api/` 下的原子脚本（`auto` 模式），供用例脚本调用。

**调用方式**：
```python
from common.api.run_auto_script import run_auto
run_auto("class_change/class_change.py", TEST_DATA["class_change.py"])
run_auto("data_create/student_create.py", [{"stu_name": "测试学生", "phone": "17508881234"}])
```

**环境变量透传**：可通过 `env` 参数覆盖 `QA_PROJECT_ROOT` 等环境变量。

---

## 数据文件依赖关系

```
students.json          ← student_create.py 写入
                       → update_phone.py 读取（验证）
                       → stu_enroll_class.py 读取（姓名反查）

classes.json           ← create_course_and_class.py / create_class.py 写入
                       → stu_enroll_class.py 读取
                       → class_change.py 读取（转入班列表）
                       → schedule_create.py 读取

class_stu_info.json    ← stu_enroll_class.py 写入
                       → class_change.py 读取（学员列表）
                       → bank_card_refund.py 读取

clue.json              ← add_clue.py 写入（反查后追加）

classrooms.json        ← classroom_search/search_classroom.py 写入
                       → create_course_and_class.py / create_class.py / schedule_create.py 读取

employee_info.json     → add_clue.py / edit_clue.py / create_course_and_class.py /
                          stu_enroll_class.py / schedule_create.py 读取
                       （需手动维护，不由脚本写入）
```
