# mysql

纯 Lin（`[pure]`）MySQL v4.1 协议客户端（`mysql_native_password` / `caching_sha2_password` / TLS / 连接池 / 预处理语句）。

## 特性

- **零 FFI、全文件 `<= 540L`**（按语义拆分为 `wire` / `format` / `auth` / `auth_rsa` / `protocol` / `query_codec` / `config` / `client` / `conn_ops` / `pool_ops`）。
- **安全注释完备**：`src/wire.lin` 2 处 IEEE-754 位重解释附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/mysql
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
