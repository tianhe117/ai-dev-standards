# AI-Dev-Standards

面向个人开发者和小团队的通用 AI 辅助软件开发规范。项目可根据协作方式、技术栈和改动规模选用相应章节。首批实践场景是使用 Python 开发、通过 Docker 部署的 Web 工具。

**当前阶段为框架规划，尚未发布正式规范。** 已有的 [AI 辅助软件开发规范 V0.1 草案](standards/l1-general/ai-assisted-development.md) 是首轮评审的起点。

准备在项目中试用时，先阅读[规范选用与项目接入指南](guides/project-integration.md)，再用[项目规范声明模板](templates/standards.md)记录选用范围和版本。

## 规范目录

| 层级 | 适用场景 | 当前状态 |
| --- | --- | --- |
| [L1 通用软件工程](standards/l1-general/README.md) | 各类软件项目，按改动规模选用 | 已有流程草案，待分章评审 |
| [L2 Python Web 开发](standards/l2-python-web/README.md) | 独立运行的 Python Web 工具 | 待编写 |

L1 可独立使用，L2 在 L1 基础上补充技术约定。项目专属规则由各项目自行维护。

## 编写顺序

1. 评审 L1 流程草案，明确个人开发和小团队协作中的职责分工、AI 交付物及确认节点。
2. 编写 L2，用独立运行的 Python Web 工具验证规范。首版发布范围为 L1 和 L2。

## 配套资源

[模板](templates/README.md)用于统一交付格式。[Skills](skills/README.md)、[示例](examples/README.md)和[工具](tools/README.md)仍在规划中。
