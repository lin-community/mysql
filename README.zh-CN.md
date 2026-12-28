# mysql

纯 Lin（`[pure]`）MySQL v4.1 协议客户端（`mysql_native_password` / `caching_sha2_password` / TLS / 连接池 / 预处理语句）。

## 特性

- **结构化错误（`MysqlError` / `MysqlErrorKind`）**：全部公开可失败 API 统一返回 `! MysqlError`（`Eq, ToString`），区分 `InvalidInput` / `InvalidConfig` / `Protocol` / `Auth` / `Crypto` / `Server` / `LimitExceeded` / `Timeout` / `Io` / `Closed` / `Unsupported` / `Internal`，完整保留服务端 `code` 与 `sqlState`。
- **零 FFI、全文件 `<= 540L`**（按语义拆分为 `error` / `wire` / `format` / `auth` / `auth_rsa` / `protocol` / `query_codec` / `config` / `client` / `conn_ops` / `pool_ops`）。
- **统一 `lin-community/db` 驱动适配（`0.3.0`）**：实现 `db.DbConn`，提供 `mysql.OpenDatabase` / `mysql.OpenDatabaseWithLimits` / `mysql.WrapPool` 一行接入 `db.Database` 与 `orm`。
- **适配 `lin-community/tls` `0.3.6`**：传输层与 TLS 握手改用 `*Typed` 结构化错误接口。
- **安全注释完备**：`src/wire.lin` 2 处 IEEE-754 位重解释附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/mysql
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
