---
inclusion: manual
---

# 新建项目模板与 Checklist

> 手动引用此文件：在 chat 中输入 `#project-template` 获取新建项目的完整指导。

## 命名约定

项目目录名格式：`{系统名}{版本号}` 或 `{功能}_{日期}`

示例：`03_intelligenceV1.9`、`02_scrmV3.4`、`04_student_lessonV1.1`、`01_6.7_performance_rules_202602`

## 新建项目 Checklist

### 第一步：创建目录结构

```
projects/{project}/
├── start.py
├── data_scripts/
│   └── example.py             # 脚本模板（从现有项目复制后修改）
├── data/
│   └── last_input/            # 空目录，运行时自动写入
├── docs/
│   └── README.md              # 项目说明
├── xxl-job-trigger/
│   ├── run_trigger.py         # 从现有项目复制，无需修改
│   └── xxl_jobs.py            # 本项目触发器定义（初始为空列表）
└── .kiro/specs/               # Spec 文档（按需创建）
```

### 第二步：创建 `start.py`

```python
"""
{项目名} 项目入口。

用法：
  python start.py                        # 运行默认脚本（cases/example.py）
  python start.py cases/你的脚本.py      # 运行指定脚本
  python start.py cases/你的脚本.py auto # auto_mode
"""
import subprocess
import sys
from pathlib import Path

PROJECT_ROOT = Path(__file__).resolve().parent
DEFAULT_CASE = PROJECT_ROOT / "cases" / "example.py"


def main():
    if len(sys.argv) > 1:
        script = PROJECT_ROOT / sys.argv[1]
        extra_args = sys.argv[2:]
    else:
        script = DEFAULT_CASE
        extra_args = []

    if not script.exists():
        print(f"❌ 脚本不存在：{script}")
        sys.exit(1)

    env = {
        **__import__("os").environ,
        "QA_PROJECT_ROOT": str(PROJECT_ROOT),
    }
    result = subprocess.run(
        [sys.executable, str(script), *extra_args],
        env=env,
    )
    sys.exit(result.returncode)


if __name__ == "__main__":
    main()
```

### 第三步：创建 `xxl-job-trigger/xxl_jobs.py`

```python
"""
{项目名} XXL-JOB 触发器定义。
在此登记本项目需要触发的定时任务，供 run_trigger.py 使用。
"""
from __future__ import annotations
from dataclasses import dataclass


@dataclass
class TriggerDef:
    bean: str          # Spring Bean 名称（与 XXL-JOB Admin 一致）
    job_id: int        # 任务 ID
    job_desc: str      # 任务描述（弹窗展示用）
    executor_param: str = ""  # executorParam（默认空串）
    note: str = ""     # 备注说明


def trigger_by_bean(bean: str) -> TriggerDef | None:
    """按 bean 名查找触发器定义。"""
    return next((t for t in TRIGGERS if t.bean == bean), None)


# ── 本项目触发器列表 ──────────────────────────────────
TRIGGERS: list[TriggerDef] = [
    # 示例（取消注释并填写真实值）：
    # TriggerDef(
    #     bean="xxxJobHandler",
    #     job_id=100,
    #     job_desc="XXX 定时任务",
    #     executor_param="",
    #     note="每天凌晨执行，用于...",
    # ),
]
```

### 第四步：创建 `cases/example.py`

参考 `script-coding-rules.md` 中的用例脚本模板，填写项目实际的 TEST_DATA 和 TRIGGER。

### 第五步：创建 `docs/README.md`

```markdown
# {项目名} 项目文档

## 项目概述

{简要描述本项目测试的业务系统和版本}

## 快速开始

```bash
# 运行默认脚本
python start.py

# 运行指定用例
python start.py cases/你的脚本.py

# auto_mode（数据写入 projects/{project}/data/）
python start.py cases/你的脚本.py auto
```

## 环境变量

- `QA_PROJECT_ROOT`：由 start.py 自动设置，无需手动配置
- `QA_STU_ID`：临时覆盖学号

## 用例说明

| 文件 | 说明 |
|------|------|
| cases/example.py | 用例模板 |

## XXL-JOB 触发器

见 `xxl-job-trigger/xxl_jobs.py`
```

### 第六步：创建 Spec（可选）

如需为本项目的功能迭代创建 Spec：

```
projects/{project}/.kiro/specs/{feature-name}/
├── requirements.md
├── design.md
└── tasks.md
```

feature-name 使用 kebab-case，例如：`public-school-grade-system`、`map-checkbox-fix`

## 常见问题

**Q：auto_mode 数据写到哪里？**
A：`start.py` 会自动设置 `QA_PROJECT_ROOT`，`config.py` 据此将 `RECORDS_DIR` 解析到 `projects/{project}/data/`。

**Q：如何复用 common/api 下的脚本？**
A：在用例脚本中通过 `run_auto("module/script.py", params)` 调用，无需直接 import。

**Q：xxl-job-trigger/run_trigger.py 需要修改吗？**
A：不需要，直接从其他项目复制即可。只需修改同目录的 `xxl_jobs.py`，填写本项目的触发器列表。

**Q：data/ 目录下需要预置哪些文件？**
A：初始为空，运行脚本后会自动生成。如需预置测试数据，参考 `common/data/` 下同名文件的格式。
