# GEEKworkspace 工作规范指南

> 极客未来教育科技集团技术中心测试工作目录。
> 本文件供 Claude Code 命令行工具自动加载，内容与 `.kiro/steering/` 规范保持同步。

---

## 一、工作区组织概述

「公共模块 + 项目隔离」双层结构：
- `common/` — 跨项目复用的原子 API 脚本和共享数据
- `projects/` — 每个子目录对应一个独立业务项目版本

```
GEEKworkspace/
├── config.py              # 全局配置入口（BASE_URL、HEADERS、run_mode、RECORDS_DIR）
├── common/
│   ├── api/               # 原子 API 脚本库
│   │   ├── class_change/      # 转班
│   │   ├── classroom_search/  # 教室查询
│   │   ├── data_create/       # 数据创建（学生、班级、课程、线索等）
│   │   ├── enroll/            # 报名（普通班、精品班、多班）
│   │   ├── refund/            # 退款（银行卡退款）
│   │   ├── intelligence_center/ # 情报中心
│   │   ├── jst/               # 极师通（消课等）
│   │   ├── xxl_job/           # XXL-JOB 触发器封装
│   │   └── zentao/            # 禅道集成
│   ├── run_auto_script.py # 用例驱动器：子进程执行 common/api 下的原子脚本
│   └── verify_utils.py    # 验证脚本通用工具
│   └── data/              # 共享数据文件（manual_mode 默认写入此处）
├── frontend/              # 仪表板前端（Vue.js + Vite）
├── common/dashboard_server.py # 仪表板后端服务
├── projects/
│   ├── 01_6.7_performance_rules_202602/
│   ├── 02_scrmV3.4/
│   ├── 03_intelligenceV1.9/
│   └── 04_student_lessonV1.1/
└── lanhu-mcp/             # 蓝湖 MCP 服务（独立子仓库）
```

### 项目目录标准结构

```
projects/{project}/
├── start.py
├── build_class_index.py   # 【可选】班级索引生成工具
├── data_scripts/          # 数据生成脚本（只放 .py，只驱动数据生成，无断言）
├── verify_scripts/        # 接口功能验证脚本（有断言，无业务数据写入）
│   ├── __init__.py
│   ├── query.py           # 查询接口封装层（只发请求，不做断言）
│   └── {用例号}.py
├── testcase_lab/          # 实验性用例文档（.md / .xmind）
├── data/                  # 项目私有数据（auto_mode 写入此处）
│   ├── last_input/
│   └── case_manifest.json # 用例级数据追踪（勿手动编辑）
├── docs/
│   ├── README.md
│   └── api_inventory.md   # 接口清单
├── xxl-job-trigger/
└── .kiro/specs/           # Kiro Spec 文档
```

### 源码目录

`D:\GEEKprojects\` 是公司前后端源码的固定位置，只读参考。

| 模块目录 | 类型 | 业务含义 |
|---------|------|---------|
| `api-operation-web` | Java 后端 | 运营端 API 网关 |
| `api-teach-web` | Java 后端 | 教学端 API 网关 |
| `crm` | Java 后端 | 客户关系管理（线索、转化）|
| `finance` | Java 后端 | 财务（退款、支付）|
| `intelligence-center` | Java 后端 | 情报系统 |
| `jky-admin` | **Vue2 前端** | 管理后台所有页面 |
| `profile` | Java 后端 | 学员档案、班级、课程 |
| `report-form` | Java 后端 | 报表统计 |
| `user` | Java 后端 | 用户账号 |
| `value-split` | Java 后端 | 业绩拆分 |

- 查后端代码 → 直接搜 `D:\GEEKprojects\`，用 `@GetMapping` / `@PostMapping` 定位接口
- 查前端代码 → 直接搜 `D:\GEEKprojects\jky-admin\`

---

## 二、脚本分类与职责

| 目录 | 职责 | 有无断言 | 写入数据 |
|------|------|---------|---------|
| `common/api/{module}/` | 原子 API 操作，同时支持 manual/auto 双模式 | ❌ | ✅ 写入 data/ |
| `data_scripts/` | 编排多个原子脚本生成测试数据 | ❌ | ✅ 写入 data/ |
| `verify_scripts/` | 调接口做断言，验证功能正确性 | ✅ | ❌ |

**data_scripts/ 只放 `.py` 文件**，严禁放 `.md` / `.json` / `.xmind` 等其他格式。

---

## 三、脚本编写关键约定

### 原子脚本结构

- `_run_manual_mode()` — 弹窗交互，不接收参数
- `_run_auto_mode(argv)` — 从 `argv[2]` 解析 JSON，用 `parse_auto_argv(argv)` 解析（兼容 `@文件路径` 格式）
- API 函数与 UI 代码严格分离，API 函数可被其他脚本 import
- HTTP 请求超时统一 `timeout=120`，检查 `code == 0` 而非仅 HTTP 状态码

### 原子脚本顶部 Docstring（三段式，缺一不可）

```python
"""
【业务说明】一句话描述业务流程、对应接口、写入哪个 JSON。

【manual_mode】运行方式、弹窗步骤、成功后写入哪些文件。

【auto_mode】
  必传：字段（说明）
  常用：字段（默认值）
  可选：字段（默认值）
  示例：[{"字段": ...}]
"""
```

### 引用路径约定

```python
from pathlib import Path
import sys
ROOT = Path(__file__).resolve().parents[N]  # N 取决于脚本层级
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))
from config import BASE_URL, HEADERS, RECORDS_DIR, run_mode_entry
```

层级对应：
- `common/api/{module}/script.py` → `parents[3]`
- `projects/{project}/data_scripts/script.py` → `parents[3]`
- `projects/{project}/verify_scripts/script.py` → `parents[3]`

### run_auto 路径约定

`run_auto(script_rel_path, ...)` 的路径是**相对于 `common/api/`** 的：

```python
# ✅ 正确
run_auto("data_create/create_course_and_class.py", batch, env=_SUBPROC_ENV)

# ❌ 错误：多写了 common/api/ 前缀
run_auto("common/api/data_create/create_course_and_class.py", batch, env=_SUBPROC_ENV)
```

### JSON 数据文件写入（多进程安全）

**禁止"读全文 → 追加 → 整体写回"，必须用 JSONL 追加写：**

```python
# ✅ 正确：每行一条 JSON，追加写是原子操作
def _append_record(record):
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")
```

读取时兼容旧版 JSON 数组格式：

```python
def _load_records():
    if not path.exists():
        return []
    raw = path.read_text(encoding="utf-8").strip()
    if not raw:
        return []
    if raw.startswith("["):
        return json.loads(raw)
    return [json.loads(line) for line in raw.splitlines() if line.strip()]
```

---

## 四、data_scripts 用例脚本标准结构

```python
PROJECT_ROOT = Path(__file__).resolve().parents[1]
assert PROJECT_ROOT.name == "04_student_lessonV1.1", (
    f"PROJECT_ROOT 解析异常：{PROJECT_ROOT}"
)
DATA_DIR = PROJECT_ROOT / "data"
os.environ["QA_API_MODE"] = "auto"
os.environ["QA_PROJECT_ROOT"] = str(PROJECT_ROOT)

_SUBPROC_ENV = {
    "QA_API_MODE": "auto",
    "QA_PROJECT_ROOT": str(PROJECT_ROOT),
    "QA_CASE_ID": "63377",   # 从文件名前缀提取的禅道用例号
}
```

**规则：**
- `os.environ` 设置必须在 `from config import ...` 之前
- 所有 `run_auto(...)` 必须传 `env=_SUBPROC_ENV`
- `TEST_DATA` 中报名步骤参数统一用 `list[dict]`，哪怕只有一个学生

### 多步骤用例的运行时 ID 回读

禁止在 `TEST_DATA` 里硬编码运行时产出的 `class_id` / `stu_id`，通过锚点回读：

```python
from common.api.run_auto_script import run_auto, lookup_class_id, lookup_stu_id

CLASS_NAME = "[2026][暑][七年级][数学][极趣班][offline]课次=2-64337"
STU_NAME   = "slV1.1-64337"

# 执行前序步骤后回读
class_id = lookup_class_id(CLASS_NAME, env=_SUBPROC_ENV)
stu_id   = lookup_stu_id(STU_NAME, env=_SUBPROC_ENV)
```

可用回读函数（均在 `common/api/run_auto_script.py`）：

| 函数 | 数据源 |
|------|--------|
| `lookup_class_id(class_name, env=...)` | classes.json |
| `lookup_course_id(class_name, env=...)` | classes.json |
| `lookup_boutique_class_id(class_name, env=...)` | boutique_classes.json |
| `lookup_stu_id(stu_name, env=...)` | students.json |
| `lookup_id(filename, match_field, match_value, return_field, env=...)` | 通用 |

---

## 五、case_manifest.json 追踪规范

**位置**：`projects/{project}/data/case_manifest.json`

原子脚本的 `_run_auto_mode` 业务成功后调用 `append_manifest`：

```python
from config import append_manifest

append_manifest({
    "script": "add_clue",
    "clue_id": result_clue_id,
    "studentName": item["studentName"],
})
```

每个 step 必须含 `"script"` 字段（脚本名，不含路径和 `.py`）。

---

## 六、verify_scripts 编写规范

### query.py — 查询接口封装层

只发请求，不做断言，返回接口 `data` 字段核心内容：

```python
def _post(url: str, body: dict) -> dict:
    resp = requests.post(url, json=body, headers=HEADERS, timeout=120)
    resp.raise_for_status()
    res = resp.json()
    if res.get("code") != 0:
        raise RuntimeError(f"接口报错：POST {url}\n  code={res.get('code')}，msg={res.get('msg')}")
    return res

def get_student_class_detail(stu_id: int) -> list[dict]:
    """GET /service-profile/student/class/detail"""
    res = _get(f"{BASE_URL}/service-profile/student/class/detail", params={"studentId": stu_id})
    return res["data"]
```

### 验证脚本（{用例号}.py）

从 `query.py` 拿数据，写断言，从 `case_manifest.json` 读运行时 ID：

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

---

## 七、巨量数据命名规范

批量创建脚本生成的 `className` 必须遵循结构化命名：

```
[year][term][grade][subject][classType][teachForm]{teacherName}-{suffix}
例：[2026][暑][七年级][数学][极趣班][offline]cs孟小科0-1
```

索引文件位于 `projects/{project}/data/class_index.json`，通过 `build_class_index.py` 重建。

---

## 八、环境变量速查

| 变量名 | 用途 |
|--------|------|
| `QA_API_MODE` | `manual`（默认）或 `auto` |
| `QA_PROJECT_ROOT` | auto_mode 项目根目录 |
| `QA_RECORDS_DIR` | auto_mode 数据目录（优先级高于 QA_PROJECT_ROOT）|
| `QA_CASE_ID` | 禅道用例号，触发写入 case_manifest.json |
| `QA_STU_ID` | 覆盖默认学号 |
| `QA_BEARER_TOKEN` | 覆盖 Bearer Token |
| `XXL_JOB_TRIGGER_COOKIE` | XXL-JOB 鉴权 Cookie |

---

## 九、数据流向规则

- **manual_mode**：数据读写 `common/data/`
- **auto_mode**：数据读写 `projects/{project}/data/`（由 `QA_PROJECT_ROOT` 或 `QA_RECORDS_DIR` 指定）

---

## 十、变更追踪

每次修改脚本后附 git commit message，格式：`类型(范围): 说明`

类型：`feat` / `fix` / `refactor` / `chore` / `docs`

示例：`git commit -m "feat(enroll): 精品课报班 auto_mode 补充 operatorName 默认值"`

---

## 十一、参考实现

| 场景 | 参考文件 |
|------|---------|
| 多步骤用例 + 回读 | `projects/04_student_lessonV1.1/data_scripts/64337B班课次=2.py` |
| query.py 模板 | `projects/04_student_lessonV1.1/verify_scripts/query.py` |
| 验证脚本模板 | `projects/04_student_lessonV1.1/verify_scripts/64423.py` |
| manual→auto 等效参数打印 | `common/api/jst/class_attend_deduct.py` |
