# 工作区索引

> 记录所有开发者在 AI Agent 协作下的工作记录

---

## 概览

本目录用于跟踪项目中所有开发者与 AI Agent 的协作记录。

### 文件结构

```
workspace/
|-- index.md              # 本文件，主索引
+-- {developer}/          # 每位开发者的目录
    |-- index.md          # 带会话历史的个人索引
    |-- tasks/            # 任务文件
    |   |-- *.json        # 活跃任务
    |   +-- archive/      # 按月份归档的任务
    +-- journal-N.md      # Journal 文件（顺序：1、2、3...）
```

---

## 活跃开发者

| 开发者 | 最近活跃 | 会话数 | 当前活跃文件 |
|-----------|-------------|----------|-------------|
| （暂无） | - | - | - |

---

## 快速开始

### 新开发者

运行初始化脚本：

```bash
python3 ./.trellis/scripts/init_developer.py <your-name>
```

这会：
1. 创建你的身份文件（gitignored）
2. 创建你的进度目录
3. 创建你的个人索引
4. 创建初始 journal 文件

### 返回的开发者

1. 获取你的开发者名称：
   ```bash
   python3 ./.trellis/scripts/get_developer.py
   ```

2. 阅读你的个人索引：
   ```bash
   cat .trellis/workspace/$(python3 ./.trellis/scripts/get_developer.py)/index.md
   ```

---

## 规范

### Journal 文件规则

- 每个 journal 文件**最多 2000 行**
- 达到上限后，创建 `journal-{N+1}.md`
- 创建新文件时同步更新你的个人 `index.md`

### 会话记录格式

每次会话应至少包含：
- Summary：一句话描述
- Main Changes：改了什么
- Git Commits：提交哈希与提交信息
- Next Steps：下一步做什么

---

## 会话模板

记录会话时使用以下模板：

```markdown
## Session {N}: {Title}

**Date**: YYYY-MM-DD
**Task**: {task-name}

### Summary

{One-line summary}

### Main Changes

- {Change 1}
- {Change 2}

### Git Commits

| Hash | Message |
|------|---------|
| `abc1234` | {commit message} |

### Testing

- [OK] {Test result}

### Status

[OK] **Completed** / # **In Progress** / [P] **Blocked**

### Next Steps

- {Next step 1}
- {Next step 2}
```

---

**语言**：本目录文档统一使用**中文**。
