# 更新日志

所有版本更新遵循 [语义化版本控制](https://semver.org/lang/zh-CN/) 规范。同一版本内多次修改更新既有条目为最终形态，不追加过程记录。

## [2.1.4] - 2026-12-12

- 声明类属性 `min_sdk_version = "2.10.0"`：ErisPulse 低于该版本时加载期报错并跳过本模块。
- 审计确认所用 SDK API（sdk.env.getConfig/setConfig、logger）均为 2.10.0 基线能力，地板定稿 2.10.0。
