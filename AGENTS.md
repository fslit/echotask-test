# Warp Agent Rules

本仓库采用 **Specification-Driven Development (SDD)** 规范驱动开发。
Agent 必须基于规范文件执行任务，结果必须回填到规范文件中。

## 项目信息
- **项目名称**: EchoTask Test Project
- **项目描述**: 用于测试 EchoTask AI DevOps 模板生成功能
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

### 2. GOALS.yaml 目标
项目目标定义在 `docs/GOALS.yaml`，AI DevOps 系统会自动分解为可执行任务。

### 3. 即时任务
用户直接提需求但未指定任务文件时，采用 Brainstorm → Plan → Execute 流程。

---

## 二、验证命令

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

## 三、Git 提交规范

### 提交信息格式
```
[TASK-xxxx] 任务标题

- 改动摘要
- 验证结果: 全部通过

Co-Authored-By: Warp <agent@warp.dev>
```

### 提交时机
- **提交**：任务 `status: done` 且所有测试通过
- **不提交**：任务 `status: blocked` 或验证失败
- **不自动 push**：除非用户明确要求

---

## 四、AI DevOps 自动化
### 自动任务创建 ✅
系统会根据 GOALS.yaml 自动生成 SDD 任务文件。
### 自动测试 ✅
代码变更后自动运行测试，结果回填到任务文件。
### 自动代码审查 ✅
提交前自动进行代码质量检查。

---

## 五、技能文档
在进行 UI/UX、组件设计或代码质量相关任务时，参考以下技能文档：
- `skills/task-dispatcher/docs/refine-shadcn-skill.md`
- `skills/task-dispatcher/docs/frontend-design-skill.md`
- `skills/task-dispatcher/docs/web-design-guidelines-skill.md`

---

## 六、输出规范
- 给出命令时写清楚：命令 + 目的 + 预期结果
- 改动完成后提供简短总结：改了什么、如何验证、还剩什么风险
