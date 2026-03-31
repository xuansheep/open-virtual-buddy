# 数据持久化规范

> 本项目的数据持久化与存储约定。

---

## 概览

当前仓库并没有使用关系型数据库、ORM 或迁移框架。

现有后端持久化状态主要依赖文件系统：
- YAML 配置：`conf.yaml` 与 `config_templates/`
- JSON 聊天记录：`chat_history/<conf_uid>/<history_uid>.json`
- 生成缓存：`cache/`
- 配置升级逻辑：`upgrade_codes/`

不要在新代码里凭空引入 SQLAlchemy、Alembic 或仓储层抽象。这里的现实
就是文件持久化，不要自己给自己演一套数据库大戏。

---

## 读写模式

- 在触碰文件系统之前先校验路径片段。复用已有的辅助函数，对 `conf_uid`
  和 `history_uid` 做清洗后再读写文件。
- YAML 和 JSON 当前都是“整份读取到内存、修改、整份写回”的一致性模型。
- 写 JSON 时保留 Unicode 内容，使用 `ensure_ascii=False, indent=2`。
- 配置升级路径中使用 `ruamel.yaml` 保留 YAML 注释与引号。
- 持久化边界优先放进专门辅助函数里，不要在 handler 里到处塞临时文件 IO。

示例：
- `src/open_llm_vtuber/chat_history_manager.py`
- `src/open_llm_vtuber/config_manager/utils.py`
- `upgrade_codes/config_sync.py`

---

## 迁移与升级

当前没有独立的 schema migration 工具。

配置演进通过升级流程完成：
- `upgrade.py` 负责运行升级流程
- `upgrade_codes/config_sync.py` 负责备份用户配置、合并新键、同步注释
- `upgrade_codes/version_manager.py` 与 `upgrade_codes/from_version/` 负责
  按版本应用升级逻辑

当变更新增或重命名了持久化字段时：
1. 更新 `config_manager/` 下对应的 Pydantic 配置模型
2. 更新默认配置模板
3. 更新升级逻辑，保证已有用户文件可继续工作
4. 能兼容就兼容，别把用户配置直接干碎

---

## 命名约定

- YAML 与 JSON 的键使用 `snake_case`，与 Pydantic 字段和 alias 保持一致。
- 配置文件保持显式命名，例如 `conf.yaml` 与 `conf.default.yaml`。
- 聊天记录文件名使用“时间戳 + UUID 后缀”，例如
  `2026-03-31_12-00-00_<uuid>.json`。
- 所有会参与路径拼装的目录名都必须先清洗。`conf_uid`、`history_uid`、
  上传文件名一律视为不可信输入。

---

## 常见错误

- 直接把未经清洗的路径片段拼到文件系统路径里。请遵循
  `chat_history_manager.py` 的辅助函数，不要重复造风险轮子。
- 修改 `conf.yaml` 一类文件时，只改运行时代码，不同步默认模板和升级逻辑。
- 想当然地假设这里有事务语义。没有，当前只是普通的读改写文件。
- 为了调试配置问题，把原始密钥或敏感字段写进日志或持久化文件。
- 引入新的持久化机制，却不在 `.trellis/spec/` 中记录契约，也不接入现有升级流程。
