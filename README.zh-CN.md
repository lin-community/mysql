# mysql

[English](README.md) | 简体中文

纯 Lin（`[pure]`）MySQL 线协议客户端（v10 / 4.1+ / 8.0 / 8.4），内置统一 `Plain | Tls` 传输层（`CLIENT_SSL` TLS 1.3）、`mysql_native_password`、`caching_sha2_password`（快速认证与纯 Lin RSA-OAEP-SHA1 完整认证）、二进制预处理语句、事务、连接池与 `lin-community/db` 驱动适配，适用于 [Lin](https://github.com/linlang-dev/lin) 语言。

## 特性

- **100% `[pure]`、纯 Lin TLS 1.3、`smart-socket` 与 `lin-community/db` 适配**：无 C 绑定、无 `std.ffi`、无 `@Extern`/`@Link`，仅依赖纯 Lin 包 `lin-community/db`（`>=0.2.0`）、`lin-community/tls`（`>=0.5.0`）与 `lin-community/smart-socket`（`^0.2.3`）。协议编解码、认证加密与 `db` 值转换（`src/protocol.lin`、`src/auth.lin`、`src/db_adapter.lin`）与目标平台解耦，网络客户端、连接池与 `smart-socket` 传输适配器由 `@file:When(BuildTarget.HAS_NET)` 守护。
- **`smart-socket` 传输适配器（`src/smart_transport.lin`）**：提供 `MySqlPacketProtocol`（基于 `smart_socket.ReadBuffer` 的 3 字节小端长度 + 1 字节序号零拷贝分帧）、`DecodeMySqlPacketsZeroCopy`、有界 `MySqlPacketBufferPool`、`SharedBytes` 单条/批量查询写入（`EncodeMySqlComQueryShared`、`EncodeMySqlBatchShared`）以及可选 `lin-community/tls` `CustomTransport` 钩子（`WrapMySqlTlsTransport`、`BuildMySqlTlsServerAdapter`、`DialMySqlTlsCustomTransport`）。
- **统一 `Plain | Tls` 传输层（`CLIENT_SSL`）**：设置 `MysqlConfig.tlsEnabled = true` 即可在 `std.net` v2 零拷贝套接字（IPv4/IPv6）上协商 `CLIENT_SSL`（SSLRequest + TLS 1.3 握手）。默认校验证书链与主机名；支持 `rootCaPem` 注入私有 CA 与 `serverName` 覆盖 SNI/主机名校验。TLS 失败绝不降级回明文。
- **原生 MySQL 8.0 / 8.4 认证支持**：
  - `caching_sha2_password`：完整支持 SHA-256 快速认证（`0x03`）与完整认证（`0x04`）。在 TLS 1.3 下直接通过加密通道发送 NUL 结尾密码；明文 TCP 下仅当显式开启 `allowPublicKeyRetrieval=true`（默认 `false`）时请求服务端 RSA 公钥（`0x02`），并使用纯 Lin ASN.1 DER SPKI/PKCS#1 PEM 解析器、`BigUint` 模幂与 RFC 8017 RSAES-OAEP-SHA1 加密密码，可直连官方 MySQL 8.4。
  - `mysql_native_password`：纯 Lin FIPS 180-4 SHA-1 扰码认证。
  - 完整处理 `AuthSwitchRequest`（`0xFE`）并拒收不安全的 `mysql_clear_password`。
- **完整线协议编解码器**：
  - 4 字节包头分帧，自动支持 >16 MiB 多包拆分与重组。
  - `lenenc_int` / `lenenc_str`、`InitialHandshakeV10`、`HandshakeResponse41`、`OK_Packet`、`ERR_Packet`（含错误码与 SQLSTATE）、`EOF_Packet`、`ColumnDefinition41`。
  - 同时支持**文本协议**（`COM_QUERY`）与**二进制协议**（`COM_STMT_PREPARE` / `COM_STMT_EXECUTE` / `COM_STMT_CLOSE`，含 2-bit 偏移 NULL 位图及整数、浮点、时间、字符串、BLOB 类型）。
- **结构化错误（`MysqlError` / `MysqlErrorKind`）**：全部公开可失败 API 统一返回 `! MysqlError`（实现 `Eq, ToString`），区分 `InvalidInput`、`InvalidConfig`、`Protocol`、`Auth`、`Crypto`、`Server`、`LimitExceeded`、`Timeout`、`Io`、`Closed`、`Unsupported`、`Internal`，完整保留服务端 `code` 与 `sqlState`。
- **高层客户端与连接池**：
  - `ParseDsn("mysql://user:pass@host:3306/db?charset=utf8mb4&timeout=5000&allowPublicKeyRetrieval=false")`（支持 `mysql://[::1]:3306/db` IPv6 字面量）。
  - `MysqlConn`：`Connect`、`ConnectDsn`、`Ping`、`Exec`、`Query`、`Prepare`、`ExecuteStmt`、`QueryStmt`、`CloseStmt`、`ExecParams`、`QueryParams`、`Begin`、`Commit`、`Rollback`、`Close`。
  - 类型化 `MysqlValue`（`Null`、`Bool`、`Int`、`Uint`、`Float`、`Text`、`Bytes`）与 `MysqlRow` 读取器（`GetString`、`GetI64`、`GetU64`、`GetF64`、`GetBool`、`GetBytes`、`IsNull` 及 `*ByName` 变体）。
  - `MysqlPool`：带借出健康检查（`Ping`）与未提交事务自动回滚的可复用连接池。

## 近期变更（`0.3.7`）

- 将 `MysqlPoolConn` 内部二进制信号量（`src/db_pool_adapter.lin`）由 `Channel[Bool].New(1)` 迁移至 `Channel[Unit].New(1)`（`TrySend(.())`），公开 API 保持 `0 breaking`（`lin semver-check --rev 0.3.6`）。
- 新增永久安全、边界与故障注入测试集（`src/security_fault_test.lin`），覆盖截断/畸形包分帧、序号回绕失配、超限包长度拒绝（`MySqlPacketProtocol` 与 `MysqlConn.ConnectWithMaxPayload`）、`ERR_Packet` SQLSTATE 解析与回环透传、截断握手 / 不支持认证插件 / 畸形 `lenenc_int` 拒收，以及回环断连重连与连接池自愈。
- 刷新依赖锁文件（`smart-socket 0.2.10`、`sql-builder 0.1.6`），并更新 CI 至 Lin `0.22.0`（`--include-tests`、`--opt speed`、`--race`、`--ubsan`）。

## 基准测试（`Lin 0.22.0`，`aarch64-macos`）

在 `Lin 0.22.0` 下使用 `lin bench --opt speed --time 100ms --samples 3 .` 实测：

| 基准项 | 中位数（`0.3.7`） | 吞吐 | 分配/次 |
|---|---:|---:|---:|
| `BenchPacketEncodeDecodeInto` | **142.1 ns** | **26.85 GB/s** | **0 B / 0** |
| `BenchDecodeTextRowSpansInto` | **43.5 ns** | **745.2 MB/s** | **0 B / 0** |
| `BenchLenEncSpanRoundTrip` | **9.4 us** | **733.1 MB/s** | **0 B / 0** |
| `BenchEncodeComStmtExecuteInto` | **304.5 ns** | **169.1 MB/s** | **0 B / 0** |
| `BenchMySqlPacketProtocolZeroCopyDecode` | **192.5 ns** | **455.8 MB/s** | 16 B / 1 |
| `BenchPlainTransportWrite1KB` | **1.2 us** | **834.8 MB/s** | **0 B / 0** |
| `BenchCachingSha2AuthScramble` | **1.0 us** | **18.9 MB/s** | 80 B / 2 |
| `BenchDecodeTextRow` | **540.8 ns** | **60.0 MB/s** | 160 B / 3 |
| `BenchPacketEncodeDecode` | **2.1 us** | **1.85 GB/s** | 8.1 KB / 4 |
| `BenchLenEncRoundTrip` | **39.0 us** | **176.5 MB/s** | 8.0 KB / 256 |

### 并发压力与故障注入验证

- 已在 `aarch64-macos`（`Lin 0.22.0`，`--opt speed`）执行 63 秒 8 并发（6 个协议编解码+故障注入协程 + 2 个回环 `MysqlPool` 协程）持续压力与故障注入测试：完成 **59,359,771** 次有效操作（**942,215 ops/s**，**105.17 MB/s**）、**58,591,182** 次故障注入并 100% 干净恢复（截断包头、序号失配、超大 `lenenc_str` 分配炸弹、`ERR_Packet` SQLSTATE、非法握手、查询中/空闲 TCP 断连）、**26,469** 次回环连接重建，峰值 RSS **47.3 MiB**，**0** 非预期错误/崩溃/泄漏。
- 说明：24 小时 `x86_64-linux` 长稳浸泡测试尚未执行。

## 安装

```toml
[dependencies]
"lin-community/mysql" = "0.3.7"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。依赖：`lin-community/db >=0.2.0`、`lin-community/tls >=0.5.0`、`lin-community/smart-socket ^0.2.3`。

## 使用示例

### 连接、查询、预处理语句与事务

```lin
import mysql

pub fun Main() -> I64 {
	var conn = match mysql.MysqlConn.ConnectDsn("mysql://root:secret@127.0.0.1:3306/appdb") {
		.Ok(c) => c
		.Err(err) => {
			Println("connect error: " + err.ToString())
			return 1
		}
	}

	_ = conn.Exec("CREATE TABLE IF NOT EXISTS users (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(64), age INT)")

	// 使用 ? 占位符的二进制预处理语句
	if let .Ok(res) = conn.ExecParams(
		"INSERT INTO users (name, age) VALUES (?, ?)",
		[mysql.MysqlValue.Text("Alice"), mysql.MysqlValue.Int(30)],
	) {
		Println("inserted id=" + (res.lastInsertId as I64).ToString())
	}

	if let .Ok(qr) = conn.QueryParams(
		"SELECT id, name, age FROM users WHERE age >= ?",
		[mysql.MysqlValue.Int(18)],
	) {
		for row in qr.rows {
			if let .Ok(name) = row.GetStringByName("name") {
				Println("user: " + name)
			}
		}
	}

	// 事务
	if let .Ok(_) = conn.Begin() {
		_ = conn.Exec("UPDATE users SET age = age + 1 WHERE name = 'Alice'")
		_ = conn.Commit()
	}

	conn.Close()
	0
}
```

### TLS 1.3 连接

```lin
import mysql

pub fun ConnectOverTls(caPem: String) -> I64 {
	var cfg = mysql.MysqlConfig.New("db.example.com", 3306, "app", "secret", "appdb")
	cfg.tlsEnabled = true
	cfg.rootCaPem = caPem      // 为空时使用系统根证书
	cfg.serverName = ""        // 为空时默认使用 cfg.host
	var conn = match mysql.MysqlConn.Connect(cfg) {
		.Ok(c) => c
		.Err(err) => {
			Println("TLS connect error: " + err.ToString())
			return 1
		}
	}
	_ = conn.Ping()
	conn.Close()
	0
}
```

### 统一 `lin-community/db` 句柄（`OpenDatabase` / `WrapPool`）

```lin
import db
import mysql

pub fun OpenUnified() -> db.Database ! db.DbError {
	mysql.OpenDatabase("mysql://root:secret@127.0.0.1:3306/appdb", 8, 4)
}
```

### 连接池

```lin
import mysql

pub fun QueryWithPool() {
	if let .Ok(p) = mysql.MysqlPool.FromDsn("mysql://root:secret@127.0.0.1:3306/appdb", 4) {
		var pool = p
		if let .Ok(qr) = pool.Query("SELECT VERSION()") {
			if qr.rows.Len() > 0 {
				if let .Ok(ver) = qr.rows[0].GetString(0) {
					Println("MySQL version: " + ver)
				}
			}
		}
		pool.Close()
	}
}
```

## 测试与验证

```bash
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .

# 可选：针对 MySQL 8.4（Docker）运行集成测试
docker run --rm -d --name mysql-it -p 13306:3306 -e MYSQL_ROOT_PASSWORD=pass -e MYSQL_DATABASE=testdb mysql:8.4
LIN_MYSQL_TEST_URL="mysql://root:pass@127.0.0.1:13306/testdb" lin test --no-cache -v
docker stop mysql-it
```

## 安全说明与已知限制

- **TLS 与明文**：明文 TCP（默认 `tlsEnabled = false` 以保持向后兼容）不加密传输凭据；生产或不可信网络请启用 `tlsEnabled = true`。TLS 使用 `lin-community/tls`（TLS 1.3），始终开启证书链与主机名校验，校验失败或服务端未提供 `CLIENT_SSL` 时直接拒绝且不降级。
- **`mysql_clear_password`**：客户端拒收该明文认证插件，请使用 `caching_sha2_password` 或 `mysql_native_password`；启用 `tlsEnabled = true` 时 `caching_sha2_password` 完整认证仅在 TLS 1.3 加密通道内传输密码。
- **RSA 公钥信任（明文下的 `caching_sha2_password` 完整认证）**：默认拒绝拉取服务端 RSA 公钥（`allowPublicKeyRetrieval = false`，可通过配置或 DSN `?allowPublicKeyRetrieval=true|false` 开启）。明文下开启时客户端无法校验服务端公钥身份，仍存在主动中间人替换风险，推荐始终启用 TLS。
- **连接池上限**：`MysqlPool.New(cfg, maxIdle)` 保持兼容签名（`maxOpen = maxIdle`，`maxIdle <= 0` 时取 `4`）；需要显式设置 `maxOpen` 请使用 `MysqlPool.NewWithLimits(cfg, maxOpen, maxIdle)` 或 `MysqlPool.FromDsnWithLimits(dsn, maxOpen, maxIdle)`。连接池线程安全，重复 `Release` 会被忽略，归还时自动回滚未提交事务。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
