# 错误处理

> 说明本项目中的错误是如何被处理的。

---

## 概览

本项目倾向于：尽早校验、底层使用标准 Python 异常、边界层负责翻译异常。

常见流程是：
1. 尽量在输入源头附近做校验
2. 契约不满足时抛出明确的 Python 异常
3. 在系统能够决定“失败、重试、降级还是转换成客户端响应”的边界层记录日志
4. 对会话级资源始终尝试执行清理

当前代码库没有复杂的自定义异常层级。大多数模块直接使用
`ValueError`、`FileNotFoundError`、`IOError`、`ValidationError`、
`RuntimeError`、`WebSocketDisconnect` 以及第三方 SDK 自带异常。

---

## 错误类型

- 对非法用户输入或非法配置输入使用 `ValueError`，例如未知引擎名、
  非法配置文件路径、损坏的音频缓冲区、路径穿越尝试等。
- 对文件与解析问题使用标准异常，例如 `FileNotFoundError`、`IOError`、
  `yaml.YAMLError`、`json.JSONDecodeError`、`UnicodeError`。
- 配置校验失败时保留 Pydantic 的 `ValidationError`。
- 当需要把底层集成错误包装成更清晰的应用层语义时，使用 `RuntimeError`，
  例如 MCP 连接失败。
- 把 `WebSocketDisconnect` 与 `asyncio.CancelledError` 当成控制流信号，
  不要一股脑当成通用错误处理。

---

## 错误处理模式

- 工厂类在发现不支持的 provider 名称时立即抛错，而不是返回 `None`
  然后把锅留给后面炸。
- 配置辅助函数会记录解析或校验失败，再向上抛出，让启动流程或配置切换
  逻辑能够明确终止。
- 路由层把预期内校验失败转换成协议响应。例如 `/asr` 对坏音频返回 `400`，
  对未知异常返回 `500`。
- WebSocket handler 会捕获单条消息处理失败，记录日志，向客户端发送错误
  payload，并尽量让会话继续运行。
- 连接生命周期代码在初始化失败或运行期失败后仍然会做断连清理。
- 非关键初始化允许降级而不是拖着整个服务一起死。是否终止必须明确决策。

示例：
- `src/open_llm_vtuber/routes.py`
- `src/open_llm_vtuber/websocket_handler.py`
- `src/open_llm_vtuber/config_manager/utils.py`
- `src/open_llm_vtuber/service_context.py`

---

## API 错误响应

- HTTP 端点返回 JSON 形态的错误对象。当前常见约定是
  `{"error": "<message>"}` 这种极简结构。
- WebSocket handler 会发送轻量错误消息，而不是一出错就粗暴断开连接。
  常见结构包括：
  - `{"type": "error", "message": "..."}`
  - `{"status": "error", "message": "..."}`
- 不要把堆栈、内部对象转储之类的信息直接泄给客户端。
- 只有当框架应该真正终止请求或连接时，才在记录日志后继续向上抛出。

---

## 常见错误

- 吃掉异常却不记录足够上下文，导致后面排查全靠通灵。
- 在多个层级重复记录同一个失败，但没有增加任何新信息。
- 对内部失败直接把原始异常明文返回给客户端，而不是返回稳定、安全的错误消息。
- WebSocket 初始化失败后忘记做断连清理。
- 把可选组件失败和启动关键路径失败混为一谈。该中止、该重试、该降级，必须说清楚。
