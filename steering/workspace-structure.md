# GEEKworkspace 工作区结构规范

## 组织概述

极客未来教育科技集团技术中心测试工作目录。本工作区采用「公共模块 + 项目隔离」的双层结构：
- `common/` 存放跨项目复用的 API 模块和共享数据
- `projects/` 下每个子目录对应一个独立的业务项目版本

## 目录职责

```
GEEKworkspace/
├── config.py              # 全局配置入口（BASE_URL、HEADERS、run_mode、RECORDS_DIR）
├── common/
│   ├── api/               # 原子 API 脚本库（每个子目录对应一类业务操作）
│   │   ├── class_change/      # 转班
│   │   ├── classroom_search/  # 教室查询
│   │   ├── data_create/       # 数据创建（学生、班级、课程、线索等）
│   │   ├── enroll/            # 报名（普通班、精品班、多班）
│   │   ├── refund/            # 退款（银行卡退款）
│   │   ├── intelligence_center/ # 情报中心
│   │   ├── jst/               # 极师通（消课等）
│   │   ├── xxl_job/           # XXL-JOB 触发器封装
│   │   └── zentao/            # 禅道集成
│   │       ├── xmind_to_can_dao_plus.py  # XMind → 禅道（原有）
│   │       └── md_to_zentao.py           # Markdown → 禅道（绕过 XMind）
│   │   ├── run_auto_script.py # 用例驱动器：子进程执行 common/api 下的原子脚本
│   └── verify_utils.py    # 验证脚本通用工具（load_manifest_step、assert_xlsx_export）
│   └── data/              # 共享数据文件（manual_mode 默认写入此处）
│       ├── last_input/    # 上次弹窗输入的持久化（供下次默认值回填）
│       ├── classes.json       # 班级列表
│       ├── class_stu_info.json # 班级-学员关联记录
│       ├── students.json      # 学员信息
│       └── ...（其他业务数据 JSON）
├── frontend/              # 仪表板前端（Vue.js + Vite）
│   └── src/App.vue        # 主组件
├── common/dashboard_server.py # 仪表板后端服务
├── projects/
│   ├── 01_6.7_performance_rules_202602/ # 性能规则专项
│   ├── 02_scrmV3.4/          # CRM 系统 v3.4
│   ├── 03_intelligenceV1.9/  # 情报系统 v1.9
│   └── 04_student_lessonV1.1/ # 学生课次 v1.1
└── lanhu-mcp/             # 蓝湖 MCP 服务（独立子仓库）
```

## 项目目录标准结构

每个 `projects/{项目名版本号}/` 下的标准布局：

```
projects/{project}/
├── start.py               # 项目入口（可直接运行或指定 data_scripts/ 下的脚本）
├── build_class_index.py   # 【可选】班级索引生成工具，见下方「巨量测试数据追溯规范」
├── data_scripts/          # 【数据生成脚本目录】见下方「data_scripts 目录纯洁性规则」
│   └── example.py         # 脚本模板（展示标准写法）
├── verify_scripts/        # 【接口功能验证脚本目录】见下方「verify_scripts 目录规则」
│   ├── __init__.py        # 使 Python 将此目录识别为包（空文件）
│   ├── query.py           # 查询接口封装层（只管发请求，不做断言）
│   └── {用例号}.py        # 验证脚本（只写断言，参考 script-coding-rules 中的规范）
├── testcase_lab/          # 实验性用例文档目录（.md / .xmind 等非脚本文件放这里）
│   └── {版本}_testcase.md # 功能测试用例文档（实验性，探索自动生成→禅道工作流）
├── data/                  # 项目私有数据（auto_mode 写入此处）
│   ├── last_input/        # 上次输入持久化
│   └── case_manifest.json # 用例级数据追踪（由 append_manifest 自动写入，勿手动编辑）
├── docs/                  # 项目文档（业务笔记、API 说明等）
│   ├── README.md          # 项目说明
│   ├── api_inventory.md   # 【接口清单】本项目涉及的所有后端接口，verify_scripts/ 的编写依据
│   └── notes              # 业务笔记
├── xxl-job-trigger/       # 项目级 XXL-JOB 触发器
│   ├── run_trigger.py     # 触发器入口（manual/auto 双模式）
│   └── xxl_jobs.py        # 本项目的触发器定义（TRIGGERS 列表）
└── .kiro/specs/           # Kiro Spec 文档目录
    └── {feature-name}/    # 每个功能/迭代的 spec
        ├── requirements.md
        ├── design.md
        └── tasks.md
```

## data_scripts 目录纯洁性规则

**CRITICAL：`data_scripts/` 目录只允许存放 `.py` 脚本文件，严禁放入任何其他格式文件。**

### data_scripts/ 只放什么

- `*.py` 数据生成脚本：通过 `run_auto()` 调用 `common/api/` 原子脚本，填写 `TEST_DATA` 生成测试数据

### data_scripts/ 不放什么

- `.md` 用例文档 → 放 `testcase_lab/` 目录
- `.xmind` 用例文件 → 放项目根目录或 `testcase_lab/` 目录
- `.json` 数据文件 → 放 `data/` 目录
- `.txt` 说明文件 → 放 `docs/` 目录

### data_scripts/ 脚本的唯一职责

```
data_scripts/{script}.py 的职责：
  填写 TEST_DATA
    → 调用 run_auto("common/api/模块/脚本.py", TEST_DATA[...])
      → 原子脚本执行 auto_mode
        → 数据写入 projects/{project}/data/
```

data_scripts/ 脚本不负责断言、不负责报告、不负责文档，只负责「用数据驱动原子脚本生成测试数据」。

### testcase_lab/ 目录

实验性目录，探索「自动生成测试用例 → 上传禅道」工作流，存放：
- `{版本}_testcase.md`：功能测试用例文档（手写或 AI 辅助生成）
- `.xmind` 用例文件
- 其他用例相关文档

## verify_scripts 目录规则

**职责**：调用后端接口，对响应结果做轻量断言，验证功能是否符合预期。

### verify_scripts/ 与 data_scripts/ 的区别

| 目录 | 职责 | 有无断言 | 写入数据 |
|------|------|---------|---------|
| `data_scripts/` | 生成测试数据 | ❌ 无 | ✅ 写入 data/ |
| `verify_scripts/` | 验证接口功能 | ✅ 有轻量断言 | ❌ 不写业务数据 |

### verify_scripts/ 只放什么

- `*.py` 验证脚本：直接调用接口，断言响应结果，打印验证报告
- 可依赖 `data_scripts/` 已生成的测试数据（从 `data/case_manifest.json` 读取 ID）

### verify_scripts/ 断言原则

1. **接口不报错**：`code == 0`，HTTP 状态码 200
2. **关键字段存在**：响应 `data` 不为 null，必要字段不缺失
3. **计算结果正确**：已知预期值时，断言实际值 == 预期值
4. **导出文件验证**：表头完整性 + 关键列计算值（使用 `openpyxl`/`pandas` 解析）

### verify_scripts/ 脚本的运行方式

- 直接运行：`python verify_scripts/xxx.py`
- 无 manual/auto 模式区分，始终直接执行
- `parents[3]` 层级与 `data_scripts/` 相同

### 导出接口验证的特殊处理

导出接口返回文件流（非 JSON），需用以下方式处理：

```python
resp = requests.post(url, json=body, headers=HEADERS, timeout=120)
resp.raise_for_status()
# 保存为临时文件再解析
tmp_path = Path("tmp_export.xlsx")
tmp_path.write_bytes(resp.content)
import openpyxl
wb = openpyxl.load_workbook(tmp_path)
ws = wb.active
# 断言表头
actual_headers = [ws.cell(1, c).value for c in range(1, ws.max_column + 1)]
assert actual_headers == EXPECTED_HEADERS, f"表头不符：{actual_headers}"
```

## api_inventory.md — 接口清单

**位置**：`projects/{project}/docs/api_inventory.md`（每个项目独立一份）

**用途**：记录本项目涉及的所有后端接口，是编写 `verify_scripts/` 的依据，也是接口文档缺失时的补充说明。

**维护规则**：
- 每次新增或调整接口后同步更新
- 接口信息来源：浏览器调试工具抓包 / 后端源码（`D:\GEEKprojects\`）
- 导出接口单独在「导出接口专项」表格中记录，需额外填写「表头预期」列
- 验证脚本写好后，在「验证脚本」列填写脚本文件名（如 `verify_lesson_export.py`）

**标准格式**：

```markdown
| # | 接口名称 | 方法 | 路径 | 核心入参 | 核心出参 | 验证脚本 | 备注 |
|---|---------|------|------|---------|---------|---------|------|
| 1 | 接口名 | GET/POST/PATCH | /service-xxx/path | 参数说明 | 返回字段说明 | verify_xxx.py 或 — | 备注 |
```

## 巨量测试数据追溯规范

当项目通过批量脚本创建大量测试数据（如全维度班级笛卡尔积）时，需遵循以下规范确保数据可追溯。

### 命名即索引原则（必须遵守）

**所有批量创建脚本生成的 className 必须遵循结构化命名规则**，将关键维度编码进名称：

```
[year][term][grade][subject][classType][teachForm]{teacherName}-{suffix}
例：[2026][暑][七年级][数学][极趣班][offline]cs孟小科0-1
```

禁止使用无意义的随机名、纯数字名或不含维度信息的名称。

### 索引文件规范

**位置**：`projects/{project}/data/class_index.json`

**生成方式**：每次批量创建完成后，运行项目根目录下的 `build_class_index.py` 重建索引。

**索引结构**（五级嵌套：year → term → grade → subject → classType）：

```json
{
  "2026": {
    "暑": {
      "七年级": {
        "数学": {
          "极趣班": [
            {"class_id": 100650001, "course_id": 10239001,
             "teacher": "cs孟小科0", "suffix": "1", "source": "classes"}
          ]
        }
      }
    }
  }
}
```

### build_class_index.py 工具脚本

**位置**：`projects/{project}/build_class_index.py`（项目根目录，与 `start.py` 并列）

**职责**：读取 `data/classes.json` + `data/boutique_classes.json`，解析 className，生成 `data/class_index.json`。

**运行方式**：
```bash
# 重建索引
python projects/{project}/build_class_index.py

# 直接查询（无需先重建，自动检测）
python projects/{project}/build_class_index.py 2026 暑 七年级 数学 极趣班
```

**代码内查询**：
```python
from build_class_index import lookup
results = lookup("2026", "暑", "七年级", "数学", "极趣班")
class_id = results[0]["class_id"]  # 取第一个匹配的班
```

### 重建时机

- 每次执行完批量创建脚本后运行一次
- 数据文件被手动修改后运行一次
- 不需要每次查询前都重建（索引文件持久化存储）

## 数据流向规则

- **manual_mode**：数据读写 `common/data/`（默认）
- **auto_mode**：数据读写 `projects/{project}/data/`（通过 `QA_PROJECT_ROOT` 或 `QA_RECORDS_DIR` 环境变量指定）
- `config.py` 的 `RECORDS_DIR` 会根据运行模式自动解析到正确目录

### case_manifest.json — 用例级数据追踪文件

**位置**：`projects/{project}/data/case_manifest.json`（每个项目独立一份）

**写入时机**：`data_scripts/` 用例脚本通过 `_SUBPROC_ENV` 传入 `QA_CASE_ID`，原子脚本的 `_run_auto_mode` 成功后自动调用 `config.append_manifest()` 写入。`manual_mode` 不写入此文件。

**文件结构**：

```json
{
  "63377": {
    "created_at": "2026-05-22 17:30:00",
    "steps": [
      {"script": "add_clue",       "clue_id": 9001, "studentName": "scrmV34男三孩创新（六年级）"},
      {"script": "student_create", "stu_id": 10086, "stu_name": "scrm9001"},
      {"script": "stu_enroll_class","stu_id": 10086, "class_id": 100650675}
    ]
  },
  "63378": { ... }
}
```

- key 为禅道用例号（纯数字字符串）
- `steps` 按执行顺序追加，同一用例多次调用同一脚本会产生多条 step
- 每条 step 必须含 `"script"` 字段（脚本名，不含路径和 `.py`），其余字段为该脚本最核心的产出 ID
- 文件不存在时自动创建，已存在时追加（不覆盖其他用例的记录）

## 引用路径约定

所有脚本通过以下方式将仓库根加入 `sys.path`，然后从 `config` 导入：

```python
from pathlib import Path
import sys
ROOT = Path(__file__).resolve().parents[N]  # N 取决于脚本层级
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))
from config import BASE_URL, HEADERS, RECORDS_DIR, run_mode_entry
```

层级对应关系：
- `common/api/{module}/script.py` → `parents[3]`
- `projects/{project}/data_scripts/script.py` → `parents[3]`
- `projects/{project}/verify_scripts/script.py` → `parents[3]`
- `projects/{project}/xxl-job-trigger/run_trigger.py` → `parents[3]`

## Spec 文档位置

- 项目级 spec 放在 `projects/{project}/.kiro/specs/{feature-name}/`
- 工作区级 spec 放在根目录 `.kiro/specs/{feature-name}/`


## Spec 文档内容约定

### design.md 双层结构

`design.md` 同时承载两种内容，用分隔线隔开，顺序固定：

1. **产品需求设计**（上半部分，篇幅较大）：被测系统的架构、接口、数据模型、错误处理等，来源于 PRD 或蓝湖设计稿
2. **测试脚本设计**（下半部分，篇幅较小）：针对上述产品功能的自动化测试脚本实现方案

分隔方式：在产品设计内容末尾加 `---`，然后追加 `## Script Design（测试脚本设计）` 区块。

### Script Design 区块标准格式

```markdown
---

## Script Design（测试脚本设计）

> 本节描述针对上述产品功能的测试脚本实现方案，与产品设计独立维护。

### 覆盖范围

| 需求 | 是否有自动化脚本 | 说明 |
|------|----------------|------|
| Requirement N: 标题 | ✅ 可自动化 / ⬜ 待定 / ❌ 不自动化 | 原因说明 |

### 脚本调用链

> 描述用例脚本编排哪些 common/api 模块、执行顺序、关键断言点。

**用例：{流程名称}**
\`\`\`
cases/{script_name}.py
  └── run_auto("module/script.py", TEST_DATA["..."])   # 步骤说明
  └── run_auto("module/script.py", TEST_DATA["..."])   # 步骤说明
  └── 断言：{验证什么，例如：记录写入 xxx.json / 接口返回 code=0}
\`\`\`

### 测试数据说明

- 前置数据文件：`projects/{project}/data/xxx.json`（需提前准备的数据）
- 运行后产生：`projects/{project}/data/yyy.json`（脚本执行后写入的记录）
- 特殊参数：{如有特殊的 stu_id、class_id 等需要说明}
```

### 使用规则

- 创建新 spec 时，**先写产品设计，再补脚本设计**，两者可以不同时完成
- 脚本设计区块为空或缺失时，表示该功能暂无自动化脚本计划
- 我（AI）在帮助编写测试脚本时，**优先读取 Script Design 区块**作为实现依据；如果该区块不存在，则从产品设计中推断可自动化的部分并询问确认
- `requirements.md` 保持纯产品需求，不混入脚本相关内容


## 源码目录规范

### 位置

`D:\GEEKprojects\` 是存放公司前后端源码的固定位置，只读参考，不在此处开发。
（源码已从 `C:\GEEKworkspace\source\` 迁移至此，避免 Kiro 启动时对大量 Java 文件做索引导致卡顿）

### 当前仓库结构

```
D:\GEEKprojects\
├── api-operation-web/         # 运营端 API 服务（Java 后端）
├── api-teach-web/             # 教学端 API 服务（Java 后端）
├── crm/                       # CRM 模块（Java 后端）
├── finance/                   # 财务模块（Java 后端）
├── intelligence-center/       # 情报中心模块（Java 后端）
├── jky-admin/                 # 【前端代码】管理后台（Vue2 + Element UI）
├── profile/                   # 用户档案模块（Java 后端）
├── public/                    # 公共模块（Java 后端）
├── report-form/               # 报表模块（Java 后端）
├── user/                      # 用户账号模块（Java 后端）
└── value-split/               # 业绩拆分模块（Java 后端）
```

> **重要**：`D:\GEEKprojects\jky-admin\` 是**唯一的前端代码仓库**（Vue2），所有页面组件、API 调用、路由配置均在此目录下。其余目录均为 Java 后端微服务。

### 模块与业务的对应关系

| 模块目录 | 类型 | 业务含义 | 常用关键词 |
|---------|------|---------|-----------|
| `api-operation-web` | Java 后端 | 运营端对外 API 网关 | 运营、operation |
| `api-teach-web` | Java 后端 | 教学端对外 API 网关 | 教学、teach |
| `crm` | Java 后端 | 客户关系管理（线索、转化） | crm、线索、clue |
| `finance` | Java 后端 | 财务（退款、支付） | 财务、退款、finance |
| `intelligence-center` | Java 后端 | 情报系统（公立校、地图） | 情报、公立校、intelligence |
| `jky-admin` | **Vue2 前端** | 管理后台所有页面 | 前端、页面、组件、vue、管理后台 |
| `profile` | Java 后端 | 学员档案、班级、课程 | 学员、班级、profile |
| `public` | Java 后端 | 公共基础服务 | 公共、public |
| `report-form` | Java 后端 | 报表统计 | 报表、统计、report |
| `user` | Java 后端 | 用户账号 | 用户、user |
| `value-split` | Java 后端 | 业绩拆分 | 业绩、绩效、value |

### 使用规则

- 当用户说"查看后端代码"、"帮我找这个接口"、"这个接口调了什么"、"涉及哪些数据库表"等表述时，**直接在 `D:\GEEKprojects\` 下搜索**，无需询问路径
- 当用户说"查看前端代码"、"页面怎么调用的"、"前端组件"、"Vue 文件"等表述时，**直接在 `D:\GEEKprojects\jky-admin\` 下搜索**
- 根据接口路径或业务关键词，优先定位到对应模块目录再搜索，提高效率
- 后端接口路径搜索优先用 `grep_search` 搜 `@GetMapping`、`@PostMapping`、`@RequestMapping` 注解
- 前端 API 调用搜索优先用 `grep_search` 搜 `.vue`、`.js` 文件中的接口路径字符串
- 数据库表搜索优先用 `grep_search` 搜 Mapper XML 文件或 `@Select`/`@Insert`/`@Update` 注解
