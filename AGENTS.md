# ErisPulse-OpenAI 开发事项

你必须遵守以下规则：

## 协议与兼容
- 1. 模块经入口点组 `erispulse.module` 注册：`OpenAI = ErisPulse_OpenAI:Main`；注册名即 `sdk.module.get()` 参数
- 2. OpenAI 兼容接口通用封装：对外服务 `chat`（异步一次性返回）与 `chat_stream`（AsyncGenerator 流式）；已发布的服务签名、参数名与返回语义不得破坏，变更走新参数
- 3. 模块间调用走 `sdk.module.call` 与服务白名单；API 基址/模型/密钥全部来自框架配置，不硬编码端点与凭据
- 4. `openai` 为显式运行依赖；框架为软依赖，不声明 ErisPulse 硬依赖；类属性须声明 `min_sdk_version`，地板按实际使用的 SDK API 推断

## 代码与测试
- 5. 公共方法完整 docstring（:param/:return/:raises）与类型标注；注释只写客观事实，不写设计缘由与历史叙事
- 6. 修 bug 先有红测试；测试离线运行（openai 客户端打桩），禁止真实网络请求与读取用户 config；异常路径与正常路径同等对待
- 7. 密钥不得写入日志与异常消息；超时/重试等行为参数集中定义，不散落硬编码
- 8. 流式接口的中断与异常必须可被消费方感知，不得静默吞掉后返回空流

## 文档与发布
- 9. 用户可感知变更更新 CHANGELOG（净差异，不记过程）；版本号三处一致：pyproject.toml、包内 `__version__`、CHANGELOG
- 10. README 简洁事实式；发布走 GitHub Release 触发 PyPI；用法示例只走 sdk 门面，不展示绕过抽象的直接 import

## 提交信息
- 11. 一行主题：Conventional Commits 类型前缀 + 中文概述；禁括号副标题、禁过程状态注记；细节归 CHANGELOG