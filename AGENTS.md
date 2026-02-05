# Warp Agent Rules

本仓库采用 **Specification-Driven Development (SDD)** 规范驱动开发。
Agent 必须基于规范文件执行任务，结果必须回填到规范文件中。

## 项目信息
- **项目名称**: EchoTask Test Project
- **项目描述**: 用于测试 EchoTask AI DevOps 模板生成功能 - SDD 规范驱动开发示例
- **技术栈**: Go, TypeScript, React

## 语言
- 默认用中文沟通。

---

## 一、任务来源（优先级从高到低）

### 1. SDD 任务文件（优先）
如果用户指定了任务文件路径（如 `docs/tasks/TASK-xxxx.yaml`），**必须**：
1. 读取任务文件，获取 `context`、`scope`、`acceptance`、`testing_contract`、`execution_plan`
2. 按 `execution_plan` 逐步执行
3. 每步完成后，将结果回填到任务文件的 `results` 数组
4. 更新 `execution_plan` 中对应步骤的 `status`
5. 所有步骤完成后，更新任务 `status: done`

**结果回填格式（强制）：**
```yaml
results:
  - when: "2026-02-03T10:30:00Z"  # ISO 8601
    step_index: 0                  # execution_plan 索引
    cmd: "make test"
    output: |
      PASS  src/test.js
    conclusion: pass               # pass | fail | skip
    note: ""
```

### 2. BACKLOG 任务
如果任务在 `docs/BACKLOG.md` 中定义，按现有格式执行并回填 `results`。

### 3. 即时任务
用户直接提需求但未指定任务文件时，采用 Brainstorm → Plan → Execute 流程。

---

## 二、SDD 任务文件规范

任务文件存放在 `docs/tasks/` 目录，文件名格式：`TASK-YYYY-NNNN.yaml`

### 必填字段
```yaml
id: TASK-2026-0001           # 任务唯一标识
title: 任务标题               # 简短描述
status: todo                  # todo | in_progress | done | blocked
priority: P1                  # P0(紧急) | P1(高) | P2(中) | P3(低)
owner: agent                  # 执行者

time:
  estimated_hours: 4          # 预估工时
  due_date: 2026-02-15        # 截止日期

context:
  background: |               # 任务背景说明
    描述任务的来龙去脉...
  related_files:              # 相关代码文件
    - src/main.go
    - src/service/xxx.go
  related_docs:               # 相关文档
    - docs/design.md

scope:
  in_scope:                   # 允许修改的范围
    - src/service/xxx.go
    - src/api/xxx.go
  out_of_scope:               # 不允许修改的范围
    - src/core/
    - config/

acceptance:                   # 验收标准
  - criterion: "API 返回正确的数据格式"
    verified: false
  - criterion: "单元测试覆盖率 >= 80%"
    verified: false

testing_contract:
  goals:
    - 验证核心逻辑正确
  types: [unit, integration]
  verify_commands:
    - cmd: "make test"
      expect: "PASS"
      critical: true

execution_plan:               # 执行计划
  - step: "实现核心逻辑"
    verify: "make test"
    status: pending           # pending | done | failed
  - step: "编写单元测试"
    verify: "make test"
    status: pending

results: []                   # 执行结果（Agent 回填）

refs:                         # 关联引用
  requirement: REQ-001        # 关联需求
  design: DES-001             # 关联设计
  blocks: []                  # 阻塞的任务
  blocked_by: []              # 被阻塞的任务

metadata:
  created_by: Agent
  created_at: 2026-02-03T08:00:00Z
  tags: [backend, api]
```

---

## 三、SDD 任务执行流程（强制）

### Step 1: 读取任务
```
读取 docs/tasks/TASK-xxxx.yaml
```

### Step 2: 执行前检查
- [ ] 已读取 `context.related_files` 中的相关代码
- [ ] 已读取 `context.related_docs` 中的相关文档
- [ ] 已理解 `scope.in_scope` 的改动范围
- [ ] 已确认 `scope.out_of_scope` 的边界（不能改）
- [ ] 已理解所有 `acceptance` 标准

### Step 3: 分步执行
按 `execution_plan` 顺序执行，每步完成后：
1. 执行该步的 `verify` 命令
2. 将结果追加到 `results`
3. 更新该步 `status: done`

### Step 4: 任务完成
- 所有 `execution_plan` 步骤完成
- 所有 `testing_contract.verify_commands`（critical=true）通过
- 更新任务 `status: done`
- 更新 `time.completed_at`

---

## 四、异常处理

### 验证失败
```yaml
results:
  - when: "..."
    cmd: "make test"
    output: "FAIL: TestXxx"
    conclusion: fail
    note: "xxx 逻辑错误，需要修复"
```
→ 分析原因 → 修复 → 重新验证 → 追加新 result

### 超出范围
如果需要改动 `scope.out_of_scope` 中的内容：
1. 停止执行
2. 在 `results` 中记录发现
3. 更新 `status: blocked`
4. 等待人工决策

### 任务阻塞
```yaml
status: blocked
refs:
  blocked_by: [TASK-xxxx]
```

---

## 五、即时任务流程（无任务文件时）

### 1) Brainstorm（写代码前）
- 先快速了解现状：优先读相关代码与 `docs/`
- 用"**一次只问一个问题**"的方式澄清需求
- 给出 2–3 种可行方案 + 取舍，并明确推荐方案
- 在需求不清或存在明显风险时：**先问清楚再改代码**

### 2) Plan（中等以上改动必须）
适用：步骤 ≥ 3、影响面较大、或需要跨多个文件/模块。
- 计划必须包含：需要改/新建的关键文件路径、验证方式、风险点
- **生成 SDD 任务文件**：`docs/tasks/TASK-YYYY-NNNN.yaml`

### 3) Execute（按计划分步执行）
- 每完成一个小步骤就自检：编译/测试/关键路径验证
- 发现计划不对：先更新计划，再继续实现

---

## 六、验证命令

### 构建
```bash
make build
```

### 测试
```bash
make test
```

### Lint
```bash
make lint
```

---

## 七、Git 提交与版本追溯

### 任务完成后自动提交（强制）
当 SDD 任务通过所有测试验收后，**必须**：
1. 执行 `git add` 添加相关改动
2. 执行 `git commit`，提交信息格式：
   ```
   [TASK-xxxx] 任务标题
   
   - 改动摘要
   - 验证结果: 全部通过
   
   Co-Authored-By: Warp <agent@warp.dev>
   ```
3. 获取 commit SHA：`git rev-parse HEAD`
4. **回填到任务文件**：
   ```yaml
   refs:
     commits:
       - "abc1234def5678"
   ```

### 提交时机
- **提交**：任务 `status: done` 且所有测试通过
- **不提交**：任务 `status: blocked` 或验证失败

### 分支策略
- 可以创建/切换分支来隔离改动
- **不自动执行 `git push`**（除非用户明确要求）

---

## 八、AI DevOps 自动化
### 自动任务创建 ✅
系统会根据 GOALS.yaml 自动生成 SDD 任务文件到 `docs/tasks/`。
### 自动测试 ✅
代码变更后自动运行测试，结果回填到任务文件。
### 自动代码审查 ✅
提交前自动进行代码质量检查。

---

## 九、技能文档
在进行 UI/UX、组件设计或代码质量相关任务时，参考以下技能文档：
- `docs/skills/refine-shadcn-skill.md`
- `docs/skills/frontend-design-skill.md`
- `docs/skills/web-design-guidelines-skill.md`

---

## 十、输出规范
- 给出命令时写清楚：命令 + 目的 + 预期结果
- 改动完成后提供简短总结：改了什么、如何验证、还剩什么风险
