# 目录结构

> 说明本项目后端代码的组织方式。

---

## 概览

后端是一个以 `src/open_llm_vtuber/` 为根的 Python 包，仓库根目录使用
`run_server.py` 作为轻量入口脚本。

当前主导模式如下：
- 仓库根目录负责入口与进程启动
- HTTP 与 WebSocket 路由贴近 FastAPI
- 依赖组合集中在 `ServiceContext`
- 各能力按类别拆分为独立实现目录，例如 `asr/`、`tts/`、`vad/`
- 配置模型放在 `config_manager/`
- 文件持久化与升级辅助逻辑放在主包之外

---

## 目录布局

```
run_server.py
src/open_llm_vtuber/
├── server.py               # FastAPI 应用组装与静态资源挂载
├── routes.py               # HTTP 和 WebSocket 路由注册
├── websocket_handler.py    # 客户端消息路由与会话生命周期
├── proxy_handler.py        # Proxy WebSocket 桥接
├── service_context.py      # 运行时依赖组合与重载逻辑
├── config_manager/         # Pydantic 配置模型与 YAML 工具
├── conversations/          # 对话编排与任务控制
├── agent/                  # Agent 实现与无状态 LLM 适配
├── asr/                    # ASR 接口、工厂与各提供方实现
├── tts/                    # TTS 接口、工厂与各提供方实现
├── vad/                    # VAD 接口、工厂与各提供方实现
├── translate/              # 翻译接口、工厂与各提供方实现
├── mcpp/                   # MCP 集成与工具执行
├── utils/                  # 可复用的文本与音频工具
├── live/                   # 直播平台集成
└── chat_history_manager.py # 基于文件的聊天历史持久化

upgrade_codes/
├── config_sync.py          # 配置合并与备份流程
├── version_manager.py      # 版本升级流程
└── from_version/           # 分版本升级脚本
```

---

## 模块组织

- 保持 `run_server.py` 足够轻。日志初始化、配置加载、前端子模块检查、
  uvicorn 启动这类进程入口逻辑放在这里。
- 跨模块运行时依赖在 `ServiceContext` 中组装，不要散落在 route handler
  里。`ServiceContext` 负责引擎创建、配置切换和共享 MCP 组件接线。
- 传输层逻辑放在 `routes.py`、`websocket_handler.py` 和 `proxy_handler.py`。
  这些模块负责输入校验、协议层错误转换和清理流程触发。
- 每种能力使用一个包承载可插拔实现。典型结构包括：
  - 接口文件，例如 `tts_interface.py`
  - 工厂文件，例如 `tts_factory.py`
  - 提供方实现，例如 `openai_tts.py`
- 配置结构统一放在 `config_manager/`。新增可配置行为时，先扩展这里的
  Pydantic 模型，再在其他模块中消费。
- 升级、迁移式文件变换放在 `upgrade_codes/`，不要塞进请求处理代码。

---

## 命名约定

- 包、模块、函数、配置键统一使用 `snake_case`。
- 提供方实现文件遵循 `<provider>_<capability>.py`，例如 `azure_asr.py`、
  `openai_tts.py`、`deeplx.py`。
- 工厂模块命名为 `<capability>_factory.py`，接口模块命名为
  `<capability>_interface.py`。
- 路由注册辅助函数使用 `init_*_route` 命名，例如 `init_client_ws_route`
  和 `init_proxy_route`。
- WebSocket handler 内部消息处理函数使用 `_handle_*` 命名。
- 配置入口文件保持显式命名：`conf.yaml`、
  `config_templates/conf.default.yaml`、
  `config_templates/conf.ZH.default.yaml`。

---

## 示例

- `run_server.py` 与 `src/open_llm_vtuber/server.py` 展示了启动入口与
  FastAPI 应用组装的推荐拆分方式。
- `src/open_llm_vtuber/service_context.py`、
  `src/open_llm_vtuber/asr/asr_factory.py`、
  `src/open_llm_vtuber/tts/tts_factory.py` 展示了工厂驱动的引擎组合模式。
- `src/open_llm_vtuber/config_manager/main.py` 与
  `src/open_llm_vtuber/config_manager/utils.py` 展示了配置模型与文件 IO
  工具的分离方式。
- `src/open_llm_vtuber/routes.py` 与
  `src/open_llm_vtuber/websocket_handler.py` 展示了边界层模式：route 本身
  保持轻量，把生命周期逻辑委托给 handler。
