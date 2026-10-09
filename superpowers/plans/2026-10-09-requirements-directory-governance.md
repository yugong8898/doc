# 需求目录治理 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 `.md/需求` 整理为可检索、可追溯的分类目录，且不删除任何业务资料。

**Architecture:** 顶层仅保留入口文件和业务分类目录。历史版本、副本和压缩包被隔离在 `归档/`，README 记录分类规则和需求入口，避免依赖文件名猜测资料位置。

**Tech Stack:** Markdown、Git ignore 规则、macOS `find`/`unzip` 命令。

## Global Constraints

- 不删除业务文档或 ZIP；仅删除 `.DS_Store` 系统文件。
- 副本资料移入 `归档/待确认副本/`，历史 TMS 目录移入 `归档/历史版本/`。
- 不创建 Git 提交，除非用户明确要求。
- 移动后 Markdown、JSON 和 DrawIO 等业务资料总数不得减少；ZIP 必须保持可读取。

---

### Task 1: 创建分类目录并归集顶层需求文档

**Files:**
- Create: `.md/需求/已完成/C103.3/`、`.md/需求/已完成/C111.1/`、`.md/需求/已完成/C146.9/`、`.md/需求/已完成/C147.9/`、`.md/需求/已完成/C149.5/`、`.md/需求/已完成/C161/`、`.md/需求/已完成/C169.6/`、`.md/需求/已完成/C169.6-C187.8/`、`.md/需求/已完成/C187.8/`、`.md/需求/已完成/历史版本号/`
- Modify: `.md/需求/` 顶层文件布局
- Test: `find .md/需求 -mindepth 1 -maxdepth 1 -type f`

- [ ] **Step 1: 记录移动前业务文件清单与数量**

Run: `find .md/需求 -type f ! -name '.DS_Store' | sort > /tmp/wlyd-requirements-before.txt`

Expected: 清单包含所有待整理的业务文件和归档 ZIP。

- [ ] **Step 2: 创建已完成需求目录**

Run: `mkdir -p .md/需求/已完成/{C103.3,C111.1,C146.9,C147.9,C149.5,C161,C169.6,C169.6-C187.8,C187.8,历史版本号}`

Expected: 各需求编号目录存在。

- [ ] **Step 3: 按需求编号移动顶层 Markdown**

Run: 使用显式 `mv` 将同编号文件移入对应 `已完成/<编号>/`；`84.5.md`、`96.6.md`、`105.5-carrier-waybill-select-all.md`、`169.6需求-结算相关.md` 和 `【161】问题` 移至 `已完成/历史版本号/`。

Expected: 顶层不再存在上述业务资料，文件内容与名称不变。

- [ ] **Step 4: 验证顶层只保留入口文件与分类目录**

Run: `find .md/需求 -mindepth 1 -maxdepth 1 -type f -print | sort`

Expected: 仅显示 `README.md`、`TODO.md` 与待创建前可能存在的系统文件。

### Task 2: 隔离副本和历史版本

**Files:**
- Create: `.md/需求/归档/待确认副本/`、`.md/需求/归档/历史版本/`
- Modify: `.md/需求/TMS结算业务梳理和迁移方案 2/`、副本文档的路径
- Test: `find .md/需求/归档 -type f | sort`

- [ ] **Step 1: 创建归档隔离目录**

Run: `mkdir -p .md/需求/归档/待确认副本 .md/需求/归档/历史版本`

Expected: 两个隔离目录存在。

- [ ] **Step 2: 移动 5 个 copy 文档与 C147.9 副本**

Run: 以显式源路径逐个执行 `mv`，将文件名中含 `copy` 的 5 个 Markdown 移至 `归档/待确认副本/`。

Expected: 原需求目录不再保留 `copy` 文件，归档目录保留其原始文件名。

- [ ] **Step 3: 移动 TMS 历史版本目录**

Run: `mv '.md/需求/TMS结算业务梳理和迁移方案 2' '.md/需求/归档/历史版本/'`

Expected: 正式 TMS 目录不受影响，带 `2` 的目录在历史版本中可追溯。

- [ ] **Step 4: 验证隔离结果**

Run: `find .md/需求 -type f -iname '*copy*' -print`

Expected: 仅显示 `归档/待确认副本/` 下的文件。

### Task 3: 整理公共资料并建立索引

**Files:**
- Create: `.md/需求/公共资料/`、`.md/需求/README.md`
- Modify: `85.8/`、`PRD-二级频道页/`、`REQ-170*/`、`TMS结算业务梳理和迁移方案/`、`前端撮合运单接口-梳理/`、`费用明细重构方案/` 的路径
- Test: `sed -n '1,240p' .md/需求/README.md`

- [ ] **Step 1: 创建公共资料目录并移动非单一需求资料**

Run: `mkdir -p .md/需求/公共资料`，随后以显式路径移动 `85.8`、`PRD-二级频道页`、两个 `REQ-170` 目录、正式 TMS 目录、`前端撮合运单接口-梳理` 与 `费用明细重构方案`。

Expected: 顶层仅保留分类入口与 `TODO.md`。

- [ ] **Step 2: 写入需求索引 README**

Implement: README 写明四个分类目录的用途、已完成需求编号、公共资料目录名称、归档规则与维护规则；包含目录、版本、最后更新和整理人。

Expected: 新成员无需遍历文件即可定位资料。

- [ ] **Step 3: 检查目录结构**

Run: `find .md/需求 -mindepth 1 -maxdepth 2 -type d -print | sort`

Expected: 目录结构符合设计文档。

### Task 4: 清理系统文件、补充忽略规则并做完整性验证

**Files:**
- Modify: `.gitignore`
- Delete: `.md/需求/.DS_Store`、`.md/需求/【REQ-171】指定标签服务商支持服务商T+1日收到款项/.DS_Store`
- Test: 文件数量、ZIP 完整性、Git 状态

- [ ] **Step 1: 通过补丁在 `.gitignore` 末尾加入 `.DS_Store`**

Expected: macOS 系统文件不会再出现在未跟踪变更中。

- [ ] **Step 2: 删除两个 `.DS_Store`**

Run: 对已确认的两个精确路径执行 `rm -f`。

Expected: `find .md/需求 -name '.DS_Store'` 无输出。

- [ ] **Step 3: 验证业务文件没有减少**

Run: `find .md/需求 -type f ! -name '.DS_Store' | sort > /tmp/wlyd-requirements-after.txt && diff -u <(sed 's#^.md/需求/[^/]*/#<moved>/#' /tmp/wlyd-requirements-before.txt) <(sed 's#^.md/需求/[^/]*/#<moved>/#' /tmp/wlyd-requirements-after.txt)`

Expected: 仅路径变化；按扩展名统计的业务文件总数一致。

- [ ] **Step 4: 验证归档 ZIP 可读取**

Run: `find .md/需求/归档/zip -type f -name '*.zip' -print0 | xargs -0 -n1 unzip -tqq`

Expected: 命令退出码为 0。

- [ ] **Step 5: 检查最终变更**

Run: `git status --short -- .md/需求 .gitignore docs/superpowers`

Expected: 仅显示目录整理、索引、规则和本次设计/计划文档的变更；不创建提交。
