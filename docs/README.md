# 文档索引

本目录收集项目使用、环境配置和协作相关文档。首次使用建议先读根目录 README，再按需要进入包级 README 或专题文档。

## 快速入口

| 文档 | 用途 |
| --- | --- |
| [项目 README](../README.md) | 项目介绍、安装、快速开始、目录结构、常用命令、安全注意事项和 License 状态。 |
| [mysql 包 README](../mysql/README.md) | MySQL/GORM 初始化包的 API、配置、示例、测试命令和注意事项。 |
| [AGENTS.md](../AGENTS.md) | 仓库协作规则、分层约束、生成文件和风险确认规则。 |
| [README_GO_PRIVATE.md](README_GO_PRIVATE.md) | 历史私有 Go 包环境说明，公开发布前需要重点检查和脱敏。 |
| [README_SUBMODULE.md](README_SUBMODULE.md) | Git submodule 常用操作备忘。 |

## 阅读建议

- 只想使用项目：先读 [项目 README](../README.md)，再读 [mysql 包 README](../mysql/README.md)。
- 需要维护仓库：阅读 [AGENTS.md](../AGENTS.md)、[mysql 包 README](../mysql/README.md) 和 `Makefile`。
- 需要处理环境或发布：阅读本索引、根 README 的安全注意事项，并检查历史环境文档是否仍适合保留。

## 包级文档

| 包 | 文档 | 说明 |
| --- | --- | --- |
| `mysql` | [../mysql/README.md](../mysql/README.md) | MySQL DSN、GORM 日志、连接池配置和重复键错误判断。 |

## 发布前检查

如果要发布到公开仓库，请检查：

- `docs/README_GO_PRIVATE.md` 是否包含私有域名、账号、Token、密码、内网地址或公司专属流程。
- 示例 DSN、日志、配置文件和测试数据是否包含真实凭据。
- `LICENSE`、根 README、包级 README 和生成文件是否与即将发布的代码一致。
