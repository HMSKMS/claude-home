# GEEKworkspace 脚本编写规范

## 脚本分类

两类脚本，职责严格分离：

- **原子 API 脚本**（`common/api/{module}/`）：单一业务操作，同时支持 manual_mode（tkinter 弹窗）和 auto_mode（命令行 JSON 参数）。参考现有脚本的结构。
- **数据生成脚本**（`projects/{project}/data_scripts/`）：通过 `run_auto` 编排多个原子脚本，只放 `.py` 文件，只负责驱动数据生成，不做断言和报告。

## 原子脚本关键约定

- `_run_manual_mode()` 负责弹窗交互，不接收参数
- `_run_auto_mode(argv)` 从 `argv[2]` 解析 JSON，支持单对象或对象列表；使用 `parse_auto_argv(argv)` 解析（自动兼容 `@文件路径` 格式，避免 Windows 命令行长度限制）
- API 函数与 UI 代码严格分离，API 函数可被其他脚本直接 import
- 数据文件路径统一用 `RECORDS_DIR / "文件名.json"`，不硬编码绝对路径
- HTTP 请求超时统一 `timeout=120`，检查 `code == 0` 而非仅检查 HTTP 状态码，错误信息带完整响应体
- JSON 文件写入统一用 `ensure_ascii=False`，写入前 `path.parent.mkdir(parents=True, exist_ok=True)`

## JSON 数据文件写入规范（多进程安全）

**CRITICAL：原子脚本写入 JSON 数据文件时，必须使用 JSONL 追加写，禁止"读全文 → 追加 → 整体写回"模式。**

### 禁止的写法（并发不安全）

```python
# ❌ 错误：读全文 → 追加 → 整体写回，多进程并发时会产生竞态，导致 JSON 损坏
def _append_record(record):
    records = json.loads(path.read_text(encoding="utf-8"))
    records.append(record)
    path.write_text(json.dumps(records, ensure_ascii=False, indent=2), encoding="utf-8")
```

### 正确的写法（JSONL 追加写）

```python
# ✅ 正确：每行一条 JSON，open("a") 追加写是原子操作，多进程安全
def _append_record(record):
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")
```

### 读取时兼容两种格式

存量文件可能是旧版 JSON 数组格式，读取时需兼容：

```python
def _load_records():
    if not path.exists():
        return []
    raw = path.read_text(encoding="utf-8").strip()
    if not raw:
        return []
    if raw.startswith("["):
        # 旧版 JSON 数组格式
        return json.loads(raw)
    # 新版 JSONL 格式：每行一条
    return [json.loads(line) for line in raw.splitlines() if line.strip()]
```

### 背景说明

`data_scripts/` 并发执行时（`ThreadPoolExecutor`），多个子进程会同时写同一个数据文件。"读全文 → 追加 → 整体写回"在进程间没有锁保护，会导致后写的覆盖先写的，或写入时机交错使文件内容损坏（`json.JSONDecodeError: Extra data`）。JSONL 追加写利用操作系统的追加原子性，彻底规避竞态。

### run_auto 路径约定

`run_auto(script_rel_path, ...)` 的 `script_rel_path` 是**相对于 `common/api/`** 的路径：

```python
# ✅ 正确
run_auto("data_create/create_course_and_class.py", batch, env=_SUBPROC_ENV)

# ❌ 错误：多写了 common/api/ 前缀，会导致路径拼接两次
run_auto("common/api/data_create/create_course_and_class.py", batch, env=_SUBPROC_ENV)
```

## config.py 导入

按需取用：`BASE_URL`、`HEADERS`、`RECORDS_DIR`、`RECORDS_LAST_INPUT_DIR`、`run_mode_entry`、`get_stu_id`、`require_api_data`、`append_manifest`

- `require_api_data(res, "步骤名")` — 断言响应含 data 字段，失败自动抛 RuntimeError
- `get_stu_id(SCRIPT_STU_ID)` — 解析学号，优先环境变量 > 脚本参数 > 默认值
- `append_manifest(step)` — 向项目级 `case_manifest.json` 追加一条 step 记录；仅 auto_mode 且 `QA_CASE_ID` 存在时生效，否则静默跳过

> 多步骤用例的运行时 ID 回读工具（`lookup_class_id` / `lookup_stu_id` 等）位于 `common/api/run_auto_script.py`，不在 config，详见「多步骤用例的运行时 ID 联通（回读规范）」。

## 用例数据追踪规范（case_manifest.json）

原子脚本的 `_run_auto_mode` 在**业务逻辑成功后**调用 `append_manifest`，记录本次操作产生的关键 ID。

### step 字段约定

每个脚本只记自己最核心的产出字段，不照搬完整入参：

| 脚本 | 必记字段 |
|------|---------|
| `add_clue` | `clue_id`、`studentName` |
| `student_create` | `stu_id`、`stu_name` |
| `stu_enroll_class` | `stu_id`、`class_id` |
| `stu_enroll_boutique` | `stu_id`、`course_id` |
| `stu_enroll_multi` | `stu_id`、`class_ids` |
| `class_attend_deduct` | `stu_id`、`class_id`、`deduct_num` |
| `bank_card_refund` | `stu_id`、`refund_amount` |
| 其他脚本 | 视情况记最能唯一定位该操作的字段 |

所有 step 必须包含 `"script"` 字段（脚本名，不含路径和 `.py`）。

### 调用方式

```python
# _run_auto_mode 成功后追加
from config import append_manifest

append_manifest({
    "script": "add_clue",
    "clue_id": result_clue_id,
    "studentName": item["studentName"],
})
```

### data_scripts 中传入 case_id

每个 `data_scripts/` 用例脚本**必须**包含以下标准结构，`QA_CASE_ID` 的值从文件名前缀的禅道用例号提取：

```python
# 必须先于任何加载 config 的 import 固定记录目录（子进程继承）
PROJECT_ROOT = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_ROOT / "data"
os.environ["QA_API_MODE"] = "auto"
os.environ["QA_PROJECT_ROOT"] = str(PROJECT_ROOT)

_SUBPROC_ENV = {
    "QA_API_MODE": "auto",
    "QA_PROJECT_ROOT": str(PROJECT_ROOT),
    "QA_CASE_ID": "63377",   # 禅道用例号，从文件名前缀提取，子进程继承后自动写 case_manifest.json
}
```

**规则：**
- `QA_CASE_ID` 的值 = 文件名中的禅道用例号（如 `63377转化一部分线索.py` → `"63377"`）
- 所有 `run_auto(...)` 调用**必须**传入 `env=_SUBPROC_ENV`，否则 `QA_CASE_ID` 不会传递给子进程，manifest 不会写入
- `PROJECT_ROOT` 和 `os.environ` 的设置必须在 `from config import ...` 之前，否则 `RECORDS_DIR` 会解析到错误目录

## 多步骤用例的运行时 ID 联通（回读规范）

**场景**：当一个用例需要串联多个原子脚本，且后序步骤依赖前序步骤的运行时产出 ID 时（典型：建课建班 → 建学生 → 报班），**禁止在 `TEST_DATA` 里硬编码 `class_id` / `stu_id` 等运行时 ID**——它们在脚本执行前根本不存在。

### 核心原理

原子脚本执行成功后会把产出写入 `{project}/data/*.json`。后序步骤通过「自己命名的锚点」（`className` / `studentName` 等你能提前确定的字段）从这些文件回查真实 ID，再注入下一步入参。

```
步骤1 create_course_and_class.py  → 写 classes.json（className → class_id / course_id）
步骤2 student_create.py           → 写 students.json（{studentName: studentId} 字典）
回读  lookup_class_id / lookup_stu_id 按锚点查出运行时 ID
步骤3 stu_enroll_class.py         ← 注入回读到的 stu_id / class_id
```

### 回读工具（位于 `common/api/run_auto_script.py`，与 `run_auto` 同模块）

data_scripts 只需在原有 import 行追加，不新增 import 来源：

```python
from common.api.run_auto_script import run_auto, lookup_class_id, lookup_stu_id
```

可用函数：

| 函数 | 用途 | 数据源 |
|------|------|--------|
| `lookup_class_id(class_name, env=...)` | 按 className 查 class_id | classes.json |
| `lookup_course_id(class_name, env=...)` | 按 className 查 course_id | classes.json |
| `lookup_boutique_class_id(class_name, env=...)` | 精品课 class_id | boutique_classes.json |
| `lookup_boutique_course_id(class_name, env=...)` | 精品课 course_id | boutique_classes.json |
| `lookup_stu_id(stu_name, env=...)` | 按姓名查 stu_id | students.json |
| `lookup_id(filename, match_field, match_value, return_field, env=...)` | 通用回读（列表/JSONL 结构） | 任意产出文件 |
| `lookup_id_in_map(filename, key, env=...)` | 通用回读（字典结构） | 任意 {key: value} 文件 |

### 标准写法

```python
# 锚点：由你自己命名，既是建班/建生入参，也是回读依据
CLASS_NAME = "[2026][暑][七年级][数学][极趣班][offline]课次=2-64337"
STU_NAME = "slV1.1-64337"

TEST_DATA = {
    "create_course_and_class.py": [{"className": CLASS_NAME, ...}],
    "student_create.py": [{"stu_name": STU_NAME, ...}],
    # 运行时 ID 不写死，只写固定业务参数
    "stu_enroll_class.py": {"courseSubject": "MATH", "totalPrice": 200, ...},
}

def test_full_flow():
    run_auto("data_create/create_course_and_class.py", TEST_DATA["create_course_and_class.py"], env=_SUBPROC_ENV)
    run_auto("data_create/student_create.py", TEST_DATA["student_create.py"], env=_SUBPROC_ENV)

    # 回读运行时 ID
    class_id = lookup_class_id(CLASS_NAME, env=_SUBPROC_ENV)
    stu_id = lookup_stu_id(STU_NAME, env=_SUBPROC_ENV)

    # 注入后执行第三步
    enroll = {**TEST_DATA["stu_enroll_class.py"], "stu_id": stu_id, "class_id": class_id}
    run_auto("enroll/stu_enroll_class.py", [enroll], env=_SUBPROC_ENV)
```

### 规则

- **必须把 `env=_SUBPROC_ENV` 传给所有 `lookup_*` 调用**，否则回读会定位到错误的数据目录（与 `run_auto` 同理）
- 锚点（`className` / `stu_name`）必须能唯一定位本次产出；同名重复时 `lookup_*` 取**最后一条**（最新创建）
- 回读失败会抛 `RuntimeError` 并提示「前序步骤可能未成功」，不要吞掉异常
- data_scripts 只调用 `lookup_*`，**不要在用例脚本里重复实现回读逻辑**（保持 data_scripts 简洁性）
- 新增产出文件类型时，优先在 `run_auto_script.py` 补一个语义化封装（如 `lookup_xxx_id`），而非在用例里直接用底层 `lookup_id`
- 参考实现：`projects/04_student_lessonV1.1/data_scripts/64337B班课次=2.py`

## 环境变量

| 变量名 | 用途 |
|--------|------|
| `QA_API_MODE` | 运行模式：`manual`（默认）或 `auto` |
| `QA_PROJECT_ROOT` | auto_mode 项目根目录 |
| `QA_RECORDS_DIR` | auto_mode 数据目录（优先级高于 QA_PROJECT_ROOT） |
| `QA_CASE_ID` | 禅道用例号（如 `63377`），auto_mode 下触发写入 `case_manifest.json` |
| `QA_STU_ID` | 覆盖默认学号 |
| `QA_BEARER_TOKEN` | 覆盖 Bearer Token |
| `XXL_JOB_TRIGGER_COOKIE` | XXL-JOB 鉴权 Cookie |

## manual_mode 与 auto_mode 联动规则

**每当为原子脚本补足 `_run_auto_mode` 实现后，必须同步检查 `_run_manual_mode` 末尾是否已有"打印 auto_mode 等效入参"的逻辑。若没有，必须一并补上。**

### 标准写法

在 `_run_manual_mode` 业务成功的分支末尾（api 调用成功、弹窗确认后），紧接着打印等效入参：

```python
# ── 📋 auto_mode 等效参数（可直接粘贴到 data_scripts）──────────────
hint = {
    "schedule_id": schedule_id,
    "student_ids": charged_ids,
    # ... 其他 auto_mode 必传字段
}
print("\n📋 auto_mode 等效参数（可直接粘贴到 data_scripts）：")
print(json.dumps([hint], ensure_ascii=False, indent=2))
```

### 规则

- hint 的字段与 `_run_auto_mode` 的必传入参保持一致，不多不少
- 每次修改 auto_mode 入参时，同步更新 hint 的字段
- 参考实现：`common/api/jst/class_attend_deduct.py` 和 `common/api/teaching_affairs/lesson_consumption_modify.py`

## 原子脚本顶部 Docstring 规范

每个原子脚本**必须**在文件第一行写三段式 docstring，三段缺一不可：

```
【业务说明】一句话描述业务流程、对应接口、写入哪个 JSON。

【manual_mode】运行方式、弹窗步骤、成功后写入哪些文件。

【auto_mode】
  必传：字段（说明）
  常用：字段（默认值）
  可选：字段（默认值）
  示例：[{"字段": ...}]
  （未实现时写：⚠️ 未实现（仅保留入口，业务逻辑待补充））
```

规则：
- auto_mode 已实现时必须提供最小入参示例
- 每次修改 auto_mode 入参时同步更新 docstring
- `_run_auto_mode` 内的注释块可保留作为代码内提示，内容与 docstring 保持一致

## data_scripts 用例脚本的报名参数格式约定

**CRITICAL：`TEST_DATA` 中所有报名步骤的参数必须统一为 `list[dict]`，即使只有一个学生也要包成列表。**

### 禁止的写法（格式不一致，易引入 bug）

```python
# ❌ 错误：单学生时用 dict 而非 list
"stu_enroll_class.py": {
    "courseSubject": "MATH", "totalPrice": 300, ...
},
```

### 正确的写法（统一 list）

```python
# ✅ 正确：始终用列表，哪怕只有一个学生
"stu_enroll_class.py": [
    {
        "courseSubject": "MATH", "totalPrice": 300, ...
    },
],
```

这样 `zip(TEST_DATA["student_create.py"], TEST_DATA["stu_enroll_class.py"])` 的迭代逻辑在单学生和多学生场景下完全一致，不需要特殊分支。

## PROJECT_ROOT 断言保护

data_scripts 脚本设置 `PROJECT_ROOT` 后，**必须**立即加一行断言，防止路径层级写错导致数据写入错误目录：

```python
PROJECT_ROOT = Path(__file__).resolve().parents[1]
assert PROJECT_ROOT.name == "{项目目录名}", (
    f"PROJECT_ROOT 解析异常：{PROJECT_ROOT}，请确认脚本从正确路径运行"
)
```

用实际项目目录名替换 `{项目目录名}`，例如 `04_student_lessonV1.1`。
这一行在开发阶段几乎零成本，但能在路径解析出错时第一时间暴露问题，而不是静默把数据写入错误目录。

## BUG 复现脚本规范

发现 BUG 时，在 `data_scripts/` 下单独建一个 BUG 复现脚本，命名格式：

```
{用例号}BUG复现.py
```

该脚本：
- 专门构造触发 BUG 的最小数据场景
- `QA_CASE_ID` 填原用例号
- 保留在 `data_scripts/` 中作为该 BUG 的回归用例
- **不要删除**，验收通过后也保留，作为未来防回归的自动化用例

## 批量数据创建的失败容错规范

全维度批量创建脚本（如建 32,000 个班）容易因网络抖动或服务端限流中断。建议批量脚本加入以下防护：

```python
# 记录失败批次，不中断整体流程
failed_batches = []

for batch_start in range(0, total, batch_size):
    batch = all_combos[batch_start: batch_start + batch_size]
    try:
        run_auto("data_create/create_course_and_class.py", batch, env=_SUBPROC_ENV)
    except RuntimeError as e:
        print(f"⚠️ 批次 {batch_start}~{batch_start+len(batch)} 失败：{e}")
        failed_batches.append((batch_start, batch))

if failed_batches:
    print(f"\n⚠️ 共 {len(failed_batches)} 个批次失败，可手动重试以下起始索引：")
    for start, _ in failed_batches:
        print(f"  batch_start={start}")
```

如果需要去重（防止重复创建），在 `generate_all_combos()` 前先加载已有的 `classes.json`，过滤掉 `className` 已存在的条目。

## 变更追踪规则

每次修改脚本文件后，在回复末尾附上一行建议的 git commit message，格式：

```
git commit -m "类型(范围): 说明"
```

类型参考：`feat`（新功能）、`fix`（修复）、`refactor`（重构）、`chore`（配置/工具）、`docs`（文档/注释）

范围填脚本所在模块目录名，例如 `enroll`、`data_create`、`run_auto`。

示例：
- `git commit -m "feat(enroll): 精品课报班 auto_mode 补充 operatorName 默认值"`
- `git commit -m "fix(run_auto): 修复子进程 returncode 非零时日志未写入的问题"`
- `git commit -m "refactor(config): 提取 require_api_data 到公共工具"`

## verify_scripts 编写规范

### 目录结构

每个项目的 `verify_scripts/` 下包含三类文件：

```
verify_scripts/
├── __init__.py       # 空文件，使 Python 将此目录识别为包（新建项目时必须创建）
├── query.py          # 查询接口封装层（只管发请求，不做断言）
└── {用例号}.py       # 验证脚本（只写断言）
```

参考实现：`projects/04_student_lessonV1.1/verify_scripts/`（含 `query.py` + `64423.py`）

### query.py — 查询接口封装层

**职责**：封装「发请求 → 检查 code==0 → 返回 data」，不做任何业务断言。

**命名规则**：函数名前缀与 HTTP 方法对应：
- `get_xxx(...)` — GET 请求
- `post_xxx(...)` — POST 请求

**返回值约定**：
- 返回接口 `data` 字段的核心内容（列表返回 `list[dict]`，分页接口返回 `data.list`）
- 不返回整个响应体，不返回 `code`/`msg`
- 若 `data` 类型不符预期，抛 `RuntimeError` 并说明实际内容

**标准结构**：

```python
# query.py 内部工具
def _get(url: str, params: dict | None = None) -> dict:
    resp = requests.get(url, params=params, headers=HEADERS, timeout=120)
    resp.raise_for_status()
    res = resp.json()
    if res.get("code") != 0:
        raise RuntimeError(f"接口报错：GET {url}\n  code={res.get('code')}，msg={res.get('msg')}")
    return res

def _post(url: str, body: dict) -> dict:
    resp = requests.post(url, json=body, headers=HEADERS, timeout=120)
    resp.raise_for_status()
    res = resp.json()
    if res.get("code") != 0:
        raise RuntimeError(f"接口报错：POST {url}\n  code={res.get('code')}，msg={res.get('msg')}")
    return res

# 接口封装函数
def get_student_class_detail(stu_id: int) -> list[dict]:
    """GET /service-profile/student/class/detail — 返回该学生所有报班记录列表"""
    res = _get(f"{BASE_URL}/service-profile/student/class/detail", params={"studentId": stu_id})
    return res["data"]  # list[dict]
```

**扩展规则**：
- 新增查询接口时在 `query.py` 末尾追加函数，不要在 verify 脚本里直接写 requests 调用
- 若某接口被多个项目复用，迁移到 `common/api/query/`；否则保持在项目级 `verify_scripts/query.py`

### 验证脚本（{用例号}.py）— 只写断言

**职责**：从 `query.py` 拿数据，写业务断言，打印结果。

**命名规则**：函数名以 `assert_` 开头，对应接口序号或接口语义：
- `assert_api1_xxx(...)` 或 `assert_student_refund_state(...)`

**标准结构**：

```python
# 导入查询函数
from verify_scripts.query import get_student_class_detail, get_memberships_by_class

# 断言函数：只做断言，不写 HTTP
def assert_api1_student_class_detail(stu_id: int, class_id: int) -> None:
    records = get_student_class_detail(stu_id)

    matched = [r for r in records if r.get("classId") == class_id]
    assert matched, f"找不到 classId={class_id}，实际：{[r.get('classId') for r in records]}"

    actual_state = matched[0].get("studentState")
    assert actual_state == 1120, f"studentState 期望 1120，实际 {actual_state}"

    print(f"  ✅ 接口1：studentState=1120（退费）")
```

**从 case_manifest.json 读运行时 ID**：

verify 脚本通过读 `data/case_manifest.json` 获取 `stu_id` / `class_id` 等运行时 ID，**不硬编码**：

```python
PROJECT_ROOT = Path(__file__).resolve().parents[1]

def _load_manifest_ids(case_id: str) -> tuple[int, int]:
    manifest_path = PROJECT_ROOT / "data" / "case_manifest.json"
    data = json.loads(manifest_path.read_text(encoding="utf-8"))
    case = data[case_id]
    stu_id   = next(s["stu_id"]   for s in case["steps"] if s["script"] == "student_create")
    class_id = next(s["class_id"] for s in case["steps"] if s["script"] == "stu_enroll_class")
    return stu_id, class_id
```

**sys.path 层级**：`verify_scripts/` 与 `data_scripts/` 同级，均使用 `parents[3]` 指向仓库根：

```python
ROOT = Path(__file__).resolve().parents[3]
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))
```

### verify_scripts 与 data_scripts 的关键区别

| 维度 | data_scripts/ | verify_scripts/ |
|------|---------------|-----------------|
| 职责 | 生成测试数据 | 验证系统状态 |
| 有无断言 | ❌ 无 | ✅ 有 |
| HTTP 调用 | 通过 `run_auto` 调原子脚本 | 直接用 `query.py` 封装函数 |
| 写数据文件 | ✅ 写 data/ | ❌ 不写业务数据 |
| 运行模式 | auto_mode（需设环境变量） | 无模式区分，直接运行 |
| ID 来源 | `lookup_class_id` / `lookup_stu_id` | `_load_manifest_ids` 读 case_manifest.json |

### 参考实现

- `projects/04_student_lessonV1.1/verify_scripts/query.py` — 查询层模板
- `projects/04_student_lessonV1.1/verify_scripts/64423.py` — 验证脚本模板
