# UE5 高级运动系统规格

本仓库提供高级运动系统的纯文本复现规范。
目标引擎为 `UE 5.4+`。
核心模块覆盖地面移动和空中移动。
武器和关卡功能按需安装。

## 复现入口

把整个仓库交给执行代理。
请先读取[执行协议](ai/00_execution_protocol.md)。
请按[模块清单](ai/manifest.json)执行所选预设。
单文件入口见[完整规格](ai/FULL_SPEC.md)。
资源替换条件见[资产清单](ai/assets.json)。
跨系统接入规则见[接口契约](ai/contracts.json)。

## 选择预设

- `core_locomotion` 安装十个核心模块。
- `core_with_shooter` 加装武器和相关表现模块。
- `full_course` 继续安装角色数值和场景扩展。

先用 `PROFILE_DEFAULT` 验证核心动作。
按[资产准备清单](human/ASSET_REPLACEMENT.md)准备课程资产。
每个模块末尾列出编辑器和运行验证步骤。
