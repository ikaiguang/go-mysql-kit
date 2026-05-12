# go-mysql-kit

`go-mysql-kit` 是一个面向 Go 服务的 MySQL/GORM 初始化工具包。它基于 `gorm.io/gorm`、`gorm.io/driver/mysql` 和 `github.com/ikaiguang/go-gorm-kit`，把 MySQL DSN、日志配置、慢查询阈值和连接池参数收敛到 protobuf 配置结构中，方便业务服务按统一方式创建 `*gorm.DB`。

## 功能特性

- 通过 `mysql.Config` 配置 MySQL DSN、GORM 日志、慢查询阈值和连接池参数。
- 提供 `mysqlpkg.NewDB` 和 `mysqlpkg.NewMysqlDB` 创建 `*gorm.DB`。
- 支持传入 `github.com/ikaiguang/go-gorm-kit/gorm.Option` 定制日志 writer 等连接选项。
- 提供 `mysqlpkg.IsErrDuplicatedKey` 判断 GORM 或 MySQL 驱动返回的唯一键冲突错误。
- 使用 `config.proto` 维护配置结构，并提交已生成的 protobuf Go 文件。

## 安装

```bash
go get github.com/ikaiguang/go-mysql-kit
```

```go
import mysqlpkg "github.com/ikaiguang/go-mysql-kit/mysql"
```

## 快速开始

```go
package main

import (
	"time"

	mysqlpkg "github.com/ikaiguang/go-mysql-kit/mysql"
	"google.golang.org/protobuf/types/known/durationpb"
)

func main() {
	db, err := mysqlpkg.NewMysqlDB(&mysqlpkg.Config{
		Dsn:             "user:password@tcp(127.0.0.1:3306)/app?charset=utf8mb4&parseTime=True&loc=Local",
		SlowThreshold:   durationpb.New(200 * time.Millisecond),
		LoggerEnable:    true,
		LoggerLevel:     "INFO",
		LoggerColorful:  false,
		ConnMaxActive:   100,
		ConnMaxLifetime: durationpb.New(30 * time.Minute),
		ConnMaxIdle:     10,
		ConnMaxIdleTime: durationpb.New(time.Hour),
	})
	if err != nil {
		panic(err)
	}

	sqlDB, err := db.DB()
	if err != nil {
		panic(err)
	}
	defer sqlDB.Close()
}
```

判断唯一键冲突：

```go
if mysqlpkg.IsErrDuplicatedKey(err) {
	// handle duplicate key
}
```

## 目录结构

```text
.
├── docs/      # 项目文档索引和历史环境说明
├── mysql/     # MySQL/GORM 初始化包、配置 proto 和测试
├── Makefile   # 生成、初始化和辅助命令
├── go.mod     # Go module 定义
└── LICENSE    # Apache License 2.0
```

## 包说明

| 包 | 导入路径 | 说明 |
| --- | --- | --- |
| `mysql` | `github.com/ikaiguang/go-mysql-kit/mysql` | 根据 protobuf 配置创建 GORM MySQL 连接，并提供 MySQL 重复键错误判断。 |

更多包级说明见 [mysql/README.md](mysql/README.md)。

## 常用命令

```bash
go test ./...
go vet ./...
make init
make generate
make protoc-config-protobuf
make format-protobuf
```

说明：

- `make init` 会安装 protobuf、Wire、mock、lint 等开发工具；只在需要准备开发机时执行。
- `make protoc-config-protobuf` 根据 `mysql/config.proto` 重新生成 protobuf 相关文件。
- `make generate` 当前只保留 `go generate ./...` 的占位注释，不会实际执行生成。

## 文档

- [docs/README.md](docs/README.md)：文档索引和阅读建议。
- [mysql/README.md](mysql/README.md)：`mysql` 包 API、用法、测试和注意事项。
- [AGENTS.md](AGENTS.md)：仓库协作规则、分层约束和生成文件注意事项。

## 安全注意事项

- DSN 通常包含账号、密码、主机和库名；不要提交真实生产 DSN，也不要在日志中输出未脱敏连接串。
- `NewDB` 会使用传入的 DSN 建立真实数据库连接；测试或本地调试前请确认目标 MySQL 环境。
- `mysql/mysql.kit_test.go` 使用本地 MySQL 示例 DSN，运行全量测试前需要准备对应数据库或按本地环境调整测试配置。
- 公开发布前应检查 `docs/` 中历史内部环境说明，避免暴露私有域名、账号、Token、密码或公司专属流程。

## 贡献

提交前建议执行：

```bash
go test ./...
go vet ./...
git diff --check
```

修改 proto 后不要手改生成文件，应按 `Makefile` 目标重新生成。项目协作和编码约束以 [AGENTS.md](AGENTS.md) 及 `.agents/skills/` 中的 repo-local 指引为准。

## License

本项目包含 [Apache License 2.0](LICENSE)。
