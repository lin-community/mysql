# mysql

Pure-Lin MySQL wire protocol client (v10 / 4.1+ / 8.0 / 8.4) with `mysql_native_password`, `caching_sha2_password` (both fast-auth and pure-Lin RSA-OAEP-SHA1 full-auth over plaintext TCP), binary prepared statements, transactions, and connection pooling for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero dependencies & 100% `[pure]`**: No C bindings, no `std.ffi`, no `@Extern`/`@Link`. Target-independent wire codec and cryptography (`src/protocol.lin`, `src/auth.lin`) with networked client and pool guarded by `@file:When(BuildTarget.HAS_NET)`.
- **Stock MySQL 8.0 / 8.4 Authentication**:
  - `caching_sha2_password`: SHA-256 fast-auth (`0x03`) **and** full-auth (`0x04`) requesting the server RSA public key (`0x02`) + pure-Lin ASN.1 DER SPKI/PKCS#1 PEM parser + arbitrary-precision `BigUint` modular exponentiation + RFC 8017 RSAES-OAEP-SHA1 encryption. Connects directly to stock MySQL 8.4 without disabling auth or requiring TLS.
  - `mysql_native_password`: Pure-Lin FIPS 180-4 SHA-1 scramble (`SHA1(pw) XOR SHA1(nonce || SHA1(SHA1(pw)))`).
  - `AuthSwitchRequest` (`0xFE`) and `mysql_clear_password` handling.
- **Complete Wire Protocol Codec**:
  - 4-byte packet framing with automatic multi-packet (>16 MiB) splitting and reassembly.
  - Length-encoded integers (`lenenc_int`) and strings (`lenenc_str`), `InitialHandshakeV10`, `HandshakeResponse41`, `OK_Packet`, `ERR_Packet` (code + SQLSTATE), `EOF_Packet`, `ColumnDefinition41`.
  - Both **Text Protocol** (`COM_QUERY`) and **Binary Protocol** (`COM_STMT_PREPARE` / `COM_STMT_EXECUTE` / `COM_STMT_CLOSE`, 2-bit-offset NULL bitmap, typed integers, floats, temporals, strings, and raw binary BLOBs).
- **High-Level Client & Pool**:
  - `ParseDsn("mysql://user:pass@host:3306/db?charset=utf8mb4&timeout=5000")`.
  - `MysqlConn`: `Connect`, `ConnectDsn`, `Ping`, `Exec`, `Query`, `Prepare`, `ExecuteStmt`, `QueryStmt`, `CloseStmt`, `ExecParams`, `QueryParams`, `Begin`, `Commit`, `Rollback`, `Close`.
  - Typed `MysqlValue` (`Null`, `Bool`, `Int`, `Uint`, `Float`, `Text`, `Bytes`) and `MysqlRow` getters (`GetString`, `GetI64`, `GetU64`, `GetF64`, `GetBool`, `GetBytes`, `IsNull`, plus `*ByName` variants).
  - `MysqlPool`: reusable connection pool with automatic health check (`Ping`) on checkout.

## Installation

```toml
[dependencies]
"lin-community/mysql" = "0.1.0"
```

```bash
lin fetch
```

## Usage

### Connect, Query, Prepared Statements, and Transactions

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

	// Binary prepared statement with ? placeholders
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

	// Transactions
	if let .Ok(_) = conn.Begin() {
		_ = conn.Exec("UPDATE users SET age = age + 1 WHERE name = 'Alice'")
		_ = conn.Commit()
	}

	conn.Close()
	0
}
```

### Connection Pooling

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

## Testing

```bash
# Offline unit tests + loopback mock MySQL handshake & query tests
lin test --no-cache

# Optional live integration test against MySQL 8.4 (Docker)
docker run --rm -d --name mysql-it -p 13306:3306 -e MYSQL_ROOT_PASSWORD=pass -e MYSQL_DATABASE=testdb mysql:8.4
LIN_MYSQL_TEST_URL="mysql://root:pass@127.0.0.1:13306/testdb" lin test --no-cache -v
docker stop mysql-it
```

## Security Notes & Known Limitations

- **Plaintext TCP only**: `std.net.TcpStream` does not perform TLS, so `CLIENT_SSL` is not negotiated. Do not send credentials over untrusted networks without an external TLS tunnel/proxy.
- **`mysql_clear_password`**: Rejected over plaintext connections (the plugin sends the password in cleartext). Use `caching_sha2_password` or `mysql_native_password`.
- **RSA public key trust (`caching_sha2_password` full-auth)**: Over a plaintext TCP connection the client requests the server's RSA public key and encrypts the password with RSA-OAEP-SHA1. Because the public key is supplied by the server without certificate verification, an active man-in-the-middle can substitute its own key. This matches stock MySQL client behavior without TLS; use TLS termination/proxy for sensitive deployments.
- **Pool limits**: `MysqlPool.New(cfg, maxIdle)` keeps its existing signature (using `maxOpen = maxIdle`, or `4` when `maxIdle <= 0`). Use `MysqlPool.NewWithLimits(cfg, maxOpen, maxIdle)` or `MysqlPool.FromDsnWithLimits(dsn, maxOpen, maxIdle)` for explicit `maxOpen` caps. Pooled connections are thread-safe, duplicate `Release` calls are ignored, and uncommitted transactions are automatically rolled back before a connection is cached.

## License

Apache-2.0
