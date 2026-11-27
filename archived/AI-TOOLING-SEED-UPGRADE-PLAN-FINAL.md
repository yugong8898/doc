> **【已归档 · 2026年11月】**
> 本方案（2026年9月17日）已由 ai-tooling-seed v2 的实现取代：v2 改走「Python CLI 探测 → 合并 `.cursor/` 权威源 → 生成多端兼容文件 → verify 校验」路线，未采用本文的文档型指南与手工 `cp` 步骤。
> 本文第四节时间估算按项目规则不再适用（规则禁止文档写入估时），仅作历史记录保留。
> 2026年11月的增量对照与新缺口，见会话结论及 seed 仓库 `docs/DESIGN-DECISIONS.md`。
> 以下内容原样保留，未做删改。

---

# ai-tooling-seed 升级方案（最终版）

> **核心思路**: 抽象通用性内容 + 提供项目适配指南  
> **目标**: 使 ai-tooling-seed 成为高效的项目快速启动工具  
> **生成时间**: 2026年9月17日

---

## 一、核心抽象维度

### 1.1 两类内容的划分

| 类别 | 定义 | ai-tooling-seed 中的处理方式 |
|------|------|---------------------------|
| **通用性内容** | 跨项目通用，可直接复用 | **完整包含实现** |
| **项目适配内容** | 项目特定，需根据实际情况填充 | **提供模板 + 填充指南** |

### 1.2 通用性内容清单

这些从 wlyd 提炼后，**完整放入 ai-tooling-seed**：

#### 📦 工具维护机制（通用）
- ✅ symlink 三端统一机制
- ✅ 规则同步验证脚本 `verify-rules-sync.sh`
- ✅ 三端目录结构组织方式
- ✅ 规则命名规范（core-/tech-/ref-）
- ✅ frontmatter 格式规范

#### 📦 通用 Skills（通用）
从 wlyd 的 14 个 Skills 中筛选：
- ✅ `bugfix-helper` - 问题排查
- ✅ `commit-helper` - 提交辅助
- ✅ `code-analyzer` - 代码分析
- ✅ `memory-update` - 记忆整理
- ✅ `Humanizer-zh` - 中文优化
- ✅ `module-doc-curator` - 文档梳理
- ✅ `overtime-tracker` - 工时统计（可选）
- ✅ `mastergo-playwright` - 设计稿工具（可选）

#### 📦 通用规则框架（通用）
- ✅ `core-general-standards.mdc` - 通用开发规范
- ✅ `core-ai-collaboration.mdc` - AI 协作规则
- ✅ `core-development-workflow.mdc` - 开发流程
- ✅ `core-execution-visibility.mdc` - 执行可见性
- ✅ `core-comment-standards.mdc` - 注释规范
- ✅ `core-project-rules.mdc` - 项目规则索引

#### 📦 通用文档框架（通用）
- ✅ AGENTS.md 的索引结构模板
- ✅ repoWiki 的目录设计框架
- ✅ 维护手册的结构

### 1.3 项目适配内容清单

这些在 ai-tooling-seed 中**只提供模板和填充指南**：

#### 🎯 技术栈（项目适配）
- 📝 `stack-<type>.md` 模板（示例）
- 📝 填充指南：如何根据 package.json 总结技术栈
- 📝 示例：wlyd 的 Vue2/Vue3/uni-app 作为参考

#### 🎯 项目特定规则（项目适配）
- 📝 `tech-*.mdc` 模板和创建指南
- 📝 示例：wlyd 的 `tech-uniapp-standards.mdc`、`tech-vue-standards.mdc`
- 📝 `ref-*.mdc` 模板（项目概览、已知坑点等）

#### 🎯 项目特定 Skills（项目适配）
- 📝 项目特定 Skill 模板
- 📝 示例：wlyd 的 `wlyd-workflow`、`yunxiao-bug-fix` 作为参考
- 📝 创建指南：如何设计项目特定 Skill

#### 🎯 业务知识库（项目适配）
- 📝 repoWiki 模板结构
- 📝 维护手册模板
- 📝 示例：wlyd 的知识库组织方式

---

## 二、差距分析

### 2.1 通用性内容差距

| 通用内容 | wlyd 现状 | ai-tooling-seed 现状 | 差距 |
|---------|-----------|---------------------|------|
| **通用 Skills** | 8个 | 7个 | 🟡 需补充 1个（Humanizer-zh） |
| **通用规则** | 6个 core-* | 4个 | 🔴 缺 2个（workflow、execution-visibility） |
| **验证脚本** | 有 | 有 | ✅ 无差距 |
| **symlink 机制** | 使用中 | 文档说明 | 🟡 需强化文档 |

### 2.2 项目适配内容差距

| 适配内容 | wlyd 现状 | ai-tooling-seed 需要 | 差距 |
|---------|-----------|---------------------|------|
| **技术栈模板** | 4个实例 | 示例模板 | 🔴 需提供填充指南 |
| **tech-* 规则创建** | 2个实例 | 创建指南 | 🔴 缺创建指南 |
| **项目 Skill 模板** | 6个实例 | 模板 | 🔴 缺模板和指南 |
| **repoWiki 指南** | 完整实现 | 框架指南 | 🔴 缺框架和指南 |
| **快速启动流程** | 无文档 | 需要 | 🔴 完全缺失 |

---

## 三、升级方案

### 3.1 阶段一：补充通用性内容（优先级 🔴 高）

#### 任务 1.1：补充通用规则文件（30分钟）

从 wlyd 复制通用规则到 ai-tooling-seed：

```bash
# 补充缺失的通用规则
cp /Users/limengxiao/workspace/wlyd/.cursor/rules/core-development-workflow.mdc \
   /Users/limengxiao/workspace/ai-tooling-seed/.cursor/rules/

cp /Users/limengxiao/workspace/wlyd/.cursor/rules/core-execution-visibility.mdc \
   /Users/limengxiao/workspace/ai-tooling-seed/.cursor/rules/

cp /Users/limengxiao/workspace/wlyd/.cursor/rules/core-comment-standards.mdc \
   /Users/limengxiao/workspace/ai-tooling-seed/.cursor/rules/

# 同时同步到 .codebuddy 和 .qoder
# （如果这些规则也需要在 rules/ 中）
```

**改造要点**：
- 将 `wlyd` 项目名替换为 `<proj>` 占位符
- 保留通用的开发规范，不删除核心内容

#### 任务 1.2：补充通用 Skills（20分钟）

```bash
# 补充 Humanizer-zh（如果 ai-tooling-seed 没有）
cp -r /Users/limengxiao/workspace/wlyd/.cursor/skills/Humanizer-zh \
      /Users/limengxiao/workspace/ai-tooling-seed/.cursor/skills/

# 同时同步到 .codebuddy 和 .qoder
cp -r /Users/limengxiao/workspace/wlyd/.cursor/skills/Humanizer-zh \
      /Users/limengxiao/workspace/ai-tooling-seed/.codebuddy/skills/

cp -r /Users/limengxiao/workspace/wlyd/.cursor/skills/Humanizer-zh \
      /Users/limengxiao/workspace/ai-tooling-seed/.qoder/skills/
```

#### 任务 1.3：验证通用内容（10分钟）

```bash
cd /Users/limengxiao/workspace/ai-tooling-seed

# 验证规则文件
ls -la .cursor/rules/core-*.mdc | wc -l  # 应该是 6 个

# 验证通用 Skills
ls -la .cursor/skills/ | grep -v "_archived" | wc -l  # 应该 >= 8 个
```

### 3.2 阶段二：创建项目适配指南（优先级 🔴 高）

#### 任务 2.1：技术栈填充指南（45分钟）

创建 `docs/指南-技术栈填充.md`：

```markdown
# 技术栈填充指南

## 第一步：读取 package.json
...如何从 package.json 提取技术栈信息...

## 第二步：创建 stack-<type>.md
...如何命名和组织 stack 文件...

## 第三步：填充技术栈内容
...必须包含的信息（框架版本、构建工具、样式方案等）...

## 参考示例
wlyd 的技术栈组织方式：
- stack-vue2-admin.md
- stack-vue2-uniapp.md
- stack-vue3-vite.md

## 常见问题
...
```

同时提供模板：

```bash
# 在 templates/ 下创建技术栈模板
cat > /Users/limengxiao/workspace/ai-tooling-seed/templates/stack-template.md << 'EOF'
# <项目名> - <技术栈类型> 技术栈

## 基础信息
- 框架：[框架名称 + 版本]
- 构建工具：[构建工具 + 版本]
- 包管理器：[npm/yarn/pnpm + 版本]

## 核心依赖
...

## 样式方案
...

## 特殊配置
...

## 版本禁区
...
EOF
```

#### 任务 2.2：规则扩展指南（45分钟）

创建 `docs/指南-扩展规则文件.md`：

```markdown
# 规则文件扩展指南

## 何时创建 tech-* 规则
当项目使用特定技术栈（如 uni-app、React、Angular）时，需要创建对应的 tech-* 规则。

## 创建步骤

### 1. 命名规范
`tech-<framework>-standards.mdc`
- tech-react-standards.mdc
- tech-angular-standards.mdc
- tech-nextjs-standards.mdc

### 2. frontmatter 格式
```yaml
---
description: [框架名称] 开发规范
globs:
  - "**/*.tsx"
  - "**/*.jsx"
---
```

### 3. 内容结构
- 框架特定的最佳实践
- 组件设计规范
- 状态管理约定
- 路由约定
- 等等

## 参考示例
wlyd 的 tech-* 规则：
- tech-uniapp-standards.mdc
- tech-vue-standards.mdc

[详细示例和说明...]
```

#### 任务 2.3：项目 Skill 创建指南（45分钟）

创建 `docs/指南-创建项目Skill.md`：

```markdown
# 项目特定 Skill 创建指南

## 通用 vs 项目特定

### 通用 Skill
适用于所有项目，如 bugfix-helper、commit-helper
→ 已包含在 ai-tooling-seed 中

### 项目特定 Skill
与项目业务/流程强相关，如：
- 项目工作流编排器
- 项目特定的 bug 追踪集成
- 项目特定的代码审查流程

## 创建步骤

### 1. 命名规范
`<proj>-<功能>`
- wlyd-workflow
- projectA-jira-integration

### 2. 目录结构
```
.cursor/skills/<skill-name>/
├── SKILL.md          # 主文档
└── scripts/          # 可选：辅助脚本
```

### 3. SKILL.md 结构
[frontmatter + 说明 + 使用方法 + 示例]

## 参考示例
wlyd 的项目特定 Skills：
- wlyd-workflow（全链路流程编排）
- yunxiao-bug-fix（云效集成）
- wlyd-deai-style（项目代码风格检测）

[详细示例...]
```

#### 任务 2.4：repoWiki 框架指南（60分钟）

创建 `docs/指南-知识库搭建.md`：

```markdown
# 知识库（repoWiki）搭建指南

## 为什么需要知识库
[说明 wlyd 的经验]

## 目录结构设计
```
.repoWiki/
├── README.md           # 知识库导航
├── 维护手册.md         # 维护指南
├── 快速开始.md         # 快速上手
├── kb/                 # 知识内容
├── maps/               # 架构图谱
├── overview/           # 项目概览
├── projects/           # 项目文档
├── dev-guide/          # 开发指南
├── handoff/            # 交接文档
└── templates/          # 文档模板
```

## 搭建步骤
1. 创建目录结构
2. 初始化维护手册
3. 编写快速开始文档
4. 逐步填充 kb 内容

## 维护约定
[先查库再读码、同步机制等]

## 与 AI 工具集成
[如何在 .cursor/rules/ 中引用知识库]
```

同时创建模板：

```bash
# 创建 repoWiki 模板结构
mkdir -p /Users/limengxiao/workspace/ai-tooling-seed/templates/.repoWiki-template/{kb,maps,overview,projects,dev-guide,handoff,templates}

# 每个目录下创建 README.md 说明用途
cat > /Users/limengxiao/workspace/ai-tooling-seed/templates/.repoWiki-template/README.md << 'EOF'
# 知识库模板说明

本目录是 .repoWiki 知识库的最小化模板。

## 使用方法
1. 复制整个目录到项目根，重命名为 .repoWiki
2. 根据 docs/指南-知识库搭建.md 填充内容
3. 初始化 git（可选）

## 目录说明
- kb/ - 知识内容（按项目/模块组织）
- maps/ - 架构图、流程图、依赖图
- overview/ - 高层次系统概览
- projects/ - 项目级文档
- dev-guide/ - 开发指南
- handoff/ - 交接文档
- templates/ - 文档模板
EOF
```

### 3.3 阶段三：创建快速启动流程（优先级 🔴 高）

#### 任务 3.1：快速启动总览（45分钟）

创建 `docs/快速启动.md`：

```markdown
# 从 ai-tooling-seed 快速启动项目

## 适用场景
- 新项目创建
- 既有项目接入 AI 工具配置

## 快速启动流程（6步）

### 第一步：克隆 ai-tooling-seed
```bash
git clone <ai-tooling-seed-repo> <new-project>
cd <new-project>
rm -rf .git  # 移除 ai-tooling-seed 的 git 历史
```

### 第二步：修改项目名
```bash
# 全局替换占位符
find . -type f -name "*.md" -o -name "*.mdc" | xargs sed -i '' 's/<proj>/your-project-name/g'
```

### 第三步：填充技术栈
参考 `docs/指南-技术栈填充.md`
1. 读取项目 package.json
2. 创建 stack-<type>.md
3. 更新 stack-index.md

### 第四步：创建项目特定规则（可选）
参考 `docs/指南-扩展规则文件.md`
- 如果使用特定框架，创建 tech-* 规则

### 第五步：创建项目特定 Skill（可选）
参考 `docs/指南-创建项目Skill.md`
- 根据项目需求创建 Skill

### 第六步：初始化知识库（可选）
参考 `docs/指南-知识库搭建.md`
- 复制 .repoWiki-template
- 初始化基础文档

## 验证配置
```bash
bash scripts/verify-rules-sync.sh .
```

## 后续维护
参考 `docs/维护流程.md`
```

#### 任务 3.2：分场景启动指南（30分钟）

创建 `docs/快速启动-新项目.md` 和 `docs/快速启动-既有项目.md`，提供更详细的步骤。

### 3.4 阶段四：完善文档体系（优先级 🟡 中）

#### 任务 4.1：创建文档导航（20分钟）

```bash
cat > /Users/limengxiao/workspace/ai-tooling-seed/docs/README.md << 'EOF'
# ai-tooling-seed 文档导航

## 快速入门
- [快速启动](./快速启动.md) - 从 ai-tooling-seed 到新项目
- [快速启动-新项目](./快速启动-新项目.md)
- [快速启动-既有项目](./快速启动-既有项目.md)

## 内容填充指南
- [技术栈填充指南](./指南-技术栈填充.md)
- [扩展规则文件](./指南-扩展规则文件.md)
- [创建项目Skill](./指南-创建项目Skill.md)
- [知识库搭建](./指南-知识库搭建.md)

## 维护流程
- [维护流程](./维护流程.md)
- [规则文件维护](./维护-规则文件.md)
- [Skills 维护](./维护-Skills.md)

## 最佳实践
- [最佳实践集合](./最佳实践集合.md) - wlyd 经验总结

## 框架说明
- [通用性内容说明](./框架-通用性内容.md)
- [项目适配内容说明](./框架-项目适配.md)
EOF
```

#### 任务 4.2：更新主 README（30分钟）

更新 `/Users/limengxiao/workspace/ai-tooling-seed/README.md`，突出快速启动入口和文档导航。

#### 任务 4.3：提炼最佳实践（60分钟）

创建 `docs/最佳实践集合.md`，从 wlyd 提炼经验：
- symlink 三端统一的实践
- 规则命名和组织的建议
- Skills 设计原则
- 知识库维护经验

### 3.5 阶段五：整合验证（30分钟）

```bash
cd /Users/limengxiao/workspace/ai-tooling-seed

# 检查完整性
echo "=== 通用规则 ==="
ls .cursor/rules/core-*.mdc

echo "=== 通用 Skills ==="
ls .cursor/skills/ | grep -v "_archived"

echo "=== 指南文档 ==="
ls docs/指南-*.md

echo "=== 模板 ==="
ls templates/

# 提交
git add -A
git commit -m "升级 ai-tooling-seed: 抽象通用性 + 项目适配指南

通用性内容（完整实现）：
- 补充通用规则：core-development-workflow, core-execution-visibility, core-comment-standards
- 补充通用 Skills：Humanizer-zh
- 验证脚本、symlink 机制说明

项目适配指南（模板+文档）：
- 技术栈填充指南 + 模板
- 规则扩展指南
- 项目 Skill 创建指南
- 知识库搭建指南 + 模板

快速启动流程：
- 快速启动总览
- 分场景启动指南

文档体系：
- 文档导航
- 最佳实践集合（wlyd 经验）
- 更新主 README"
```

---

## 四、时间估算

| 阶段 | 任务 | 预计时间 |
|------|------|---------|
| 一 | 补充通用性内容 | 60分钟 |
| 二 | 创建项目适配指南 | 195分钟 |
| 三 | 创建快速启动流程 | 75分钟 |
| 四 | 完善文档体系 | 110分钟 |
| 五 | 整合验证 | 30分钟 |
| **总计** | | **470分钟 (约8小时)** |

---

## 五、验收标准

### 通用性内容（完整实现）
- [ ] 6 个通用 core-* 规则已补全
- [ ] 8 个通用 Skills 已补全
- [ ] symlink 机制有清晰文档说明
- [ ] 验证脚本可正常运行

### 项目适配指南（模板+文档）
- [ ] 技术栈填充有完整指南和模板
- [ ] 规则扩展有清晰的创建步骤
- [ ] 项目 Skill 创建有示例和模板
- [ ] 知识库搭建有框架指南和模板

### 快速启动流程
- [ ] 新项目能在 15 分钟内初始化完成
- [ ] 既有项目能在 30 分钟内接入
- [ ] 每个步骤都有可执行的命令

### 文档体系
- [ ] 文档导航清晰
- [ ] 所有链接正确
- [ ] 最佳实践已总结

---

## 六、关键产出清单

### 通用性内容（从 wlyd 复制）
- [ ] `core-development-workflow.mdc`
- [ ] `core-execution-visibility.mdc`
- [ ] `core-comment-standards.mdc`
- [ ] `Humanizer-zh/` Skill

### 项目适配指南（新创建）
- [ ] `docs/指南-技术栈填充.md`
- [ ] `docs/指南-扩展规则文件.md`
- [ ] `docs/指南-创建项目Skill.md`
- [ ] `docs/指南-知识库搭建.md`
- [ ] `templates/stack-template.md`
- [ ] `templates/.repoWiki-template/`

### 快速启动流程（新创建）
- [ ] `docs/快速启动.md`
- [ ] `docs/快速启动-新项目.md`
- [ ] `docs/快速启动-既有项目.md`

### 文档整合（更新）
- [ ] `docs/README.md` - 文档导航
- [ ] `README.md` - 主文档
- [ ] `docs/最佳实践集合.md`

---

**方案已明确，需要我现在开始执行吗？**

---
**文档版本**: v1.1（归档版，正文为 v1.0 原样保留）
**最后更新**: 2026年11月
**整理人**: 王新骏
