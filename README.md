# mysql

English | [简体中文](README.zh-CN.md)

Pure-Lin MySQL wire protocol client (v10 / 4.1+ / 8.0 / 8.4) with a unified `Plain | Tls` transport (`CLIENT_SSL` TLS 1.3), `mysql_native_password`, `caching_sha2_password` (fast-auth and pure-Lin RSA-OAEP-SHA1 full-auth), binary prepared statements, transactions, connection pooling, and a `lin-community/db` driver adapter for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **100% `[pure]` with pure-Lin TLS 1.3, `smart-socket`, & `lin-community/db` Adapter**: No C bindings, no `std.ffi`, no `@Extern`/`@Link`. Pure-Lin dependencies are `lin-community/db` (`>=0.2.0`), `lin-community/tls` (`>=0.5.0`), and `lin-community/smart-socket` (`^0.2.3`). Target-independent wire codec, cryptography, and `db` value conversions (`src/protocol.lin`, `src/auth.lin`, `src/db_adapter.lin`) with networked client, pool, and `smart-socket` framing adapter guarded by `@file:When(BuildTarget.HAS_NET)`.
- **`smart-socket` Transport Adapter (`src/smart_transport.lin`)**: Exposes `MySqlPacketProtocol` (zero-copy 3-byte LE length + 1-byte sequence ID framing directly on `smart_socket.ReadBuffer`), `DecodeMySqlPacketsZeroCopy`, bounded `MySqlPacketBufferPool`, `SharedBytes` single/batch query writers (`EncodeMySqlComQueryShared`, `EncodeMySqlBatchShared`), and optional `lin-community/tls` `CustomTransport` hooks (`WrapMySqlTlsTransport`, `BuildMySqlTlsServerAdapter`, `DialMySqlTlsCustomTransport`).
- **Unified `Plain | Tls` transport (`CLIENT_SSL`)**: `MysqlConfig.tlsEnabled = true` negotiates MySQL `CLIENT_SSL` (SSLRequest + TLS 1.3 handshake) over `std.net` v2 zero-copy sockets and IPv4/IPv6. Server certificates and hostnames are verified by default; optional `rootCaPem` enables private CAs and `serverName` overrides SNI/hostname verification. TLS failures never downgrade to plaintext.
- **Stock MySQL 8.0 / 8.4 Authentication**:
  - `caching_sha2_password`: SHA-256 fast-auth (`0x03`) **and** full-auth (`0x04`). Over TLS 1.3 the NUL-terminated password is sent on the encrypted channel; over plaintext TCP the client requests the server RSA public key (`0x02`) only when `allowPublicKeyRetrieval=true` (default `false`) and uses a pure-Lin ASN.1 DER SPKI/PKCS#1 PEM parser + arbitrary-precision `BigUint` modular exponentiation + RFC 8017 RSAES-OAEP-SHA1 encryption. Connects directly to stock MySQL 8.4.
  - `mysql_native_password`: Pure-Lin FIPS 180-4 SHA-1 scramble (`SHA1(pw) XOR SHA1(nonce || SHA1(SHA1(pw)))`).
  - `AuthSwitchRequest` (`0xFE`) and `mysql_clear_password` handling.
- **Complete Wire Protocol Codec**:
  - 4-byte packet framing with automatic multi-packet (>16 MiB) splitting and reassembly.
  - Length-encoded integers (`lenenc_int`) and strings (`lenenc_str`), `InitialHandshakeV10`, `HandshakeResponse41`, `OK_Packet`, `ERR_Packet` (code + SQLSTATE), `EOF_Packet`, `ColumnDefinition41`.
  - Both **Text Protocol** (`COM_QUERY`) and **Binary Protocol** (`COM_STMT_PREPARE` / `COM_STMT_EXECUTE` / `COM_STMT_CLOSE`, 2-bit-offset NULL bitmap, typed integers, floats, temporals, strings, and raw binary BLOBs).
- **Structured errors (`MysqlError` / `MysqlErrorKind`)**: All public fallible functions return `! MysqlError` with structured `kind` (`InvalidInput`, `InvalidConfig`, `Protocol`, `Auth`, `Crypto`, `Server`, `LimitExceeded`, `Timeout`, `Io`, `Closed`, `Unsupported`, `Internal`), preserving server `ERR_Packet` `code` and `sqlState`, implementing `Eq` and `ToString`.
- **High-Level Client & Pool**:
  - `ParseDsn("mysql://user:pass@host:3306/db?charset=utf8mb4&timeout=5000&allowPublicKeyRetrieval=false")` (IPv6 literals such as `mysql://[::1]:3306/db` supported).
  - `MysqlConn`: `Connect`, `ConnectDsn`, `Ping`, `Exec`, `Query`, `Prepare`, `ExecuteStmt`, `QueryStmt`, `CloseStmt`, `ExecParams`, `QueryParams`, `Begin`, `Commit`, `Rollback`, `Close`.
  - Typed `MysqlValue` (`Null`, `Bool`, `Int`, `Uint`, `Float`, `Text`, `Bytes`) and `MysqlRow` getters (`GetString`, `GetI64`, `GetU64`, `GetF64`, `GetBool`, `GetBytes`, `IsNull`, plus `*ByName` variants).
  - `MysqlPool`: reusable connection pool with automatic health check (`Ping`) on checkout.

## Recent Changes (`0.3.3`)

- Replaced per-integer `fixed` GC-pinning in little-endian wire primitives (`WriteU{16,24,32,64}Le`, `ReadU{16,24,32,64}Le`, `WriteLenEncInt`) with zero-pin `@NoGC` helpers and added `@NoGC` 64-bit SWAR NUL scanning (`HasNulByte`, `ReadNulString`).
- Added additive zero-allocation wire APIs (`0 breaking`): `MysqlFieldSpan`, `DecodeTextRowSpansInto`, `DecodeTextRowInto`, `ReadLenEncIntSlice`, `ReadLenEncSpan`, `EncodePacketInto`, `EncodePacketWithMaxChunkInto`, `DecodePacketSpan`, `EncodeComQueryInto`, and `EncodeComStmtExecuteInto`.
- Added reusable `MysqlConn.writeBuf`, zero-alloc 4-byte packet-header parsing, in-place receive-buffer compaction, and zero-`box` `MysqlPool` mutex paths.

## Benchmarks (`Lin 0.22.0-rc.1`, Apple M6 `aarch64-macos`)

Measured with `lin bench . --samples 5 --time 200ms`:

| Benchmark | `0.3.2` Baseline | `0.3.3` | Throughput (`0.3.3`) | Allocs (`0.3.3`) | Speedup |
|---|---:|---:|---:|---:|---:|
| `BenchDecodeTextRowSpansInto` vs `BenchDecodeTextRow` | 597.3 ns (3 allocs) | **41.8 ns** | **774.8 MB/s** | **0 B / 0** | **14.29×** |
| `BenchPacketEncodeDecodeInto` vs `BenchPacketEncodeDecode` | 1.4 us (4 allocs) | **169.3 ns** | **22.53 GB/s** | **0 B / 0** | **8.27×** |
| `BenchLenEncSpanRoundTrip` vs `BenchLenEncRoundTrip` | 48.0 us (255 allocs) | **7.6 us** | **901.9 MB/s** | **0 B / 0** | **6.32×** |
| `BenchEncodeComStmtExecuteInto` | — | **410.7 ns** | **125.4 MB/s** | **0 B / 0** | zero-alloc |
| `BenchDecodeTextRow` | 597.3 ns | **497.1 ns** | **65.2 MB/s** | 160 B / 3 | **1.20×** |
| `BenchLenEncRoundTrip` | 48.0 us | **43.2 us** | **159.6 MB/s** | 8.0 KB / 257 | **1.11×** |
| `BenchPlainTransportWrite1KB` | 766.1 ns | **735.3 ns** | **1.30 GB/s** | **0 B / 0** | **1.04×** |
| `BenchMySqlPacketProtocolZeroCopyDecode` | 198.4 ns | **195.3 ns** | **449.3 MB/s** | 16 B / 1 | **1.02×** |

## Installation

```toml
[dependencies]
"lin-community/mysql" = "0.3.3"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. Dependencies: `lin-community/db >=0.2.0`, `lin-community/tls >=0.5.0`, `lin-community/smart-socket ^0.2.3`.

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

### TLS 1.3 Connection

```lin
import mysql

pub fun ConnectOverTls(caPem: String) -> I64 {
	var cfg = mysql.MysqlConfig.New("db.example.com", 3306, "app", "secret", "appdb")
	cfg.tlsEnabled = true
	cfg.rootCaPem = caPem      // empty uses the system trust store
	cfg.serverName = ""        // empty defaults to cfg.host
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

### Unified `lin-community/db` Handle (`OpenDatabase` / `WrapPool`)

```lin
import db
import mysql

pub fun OpenUnified() -> db.Database ! db.DbError {
	mysql.OpenDatabase("mysql://root:secret@127.0.0.1:3306/appdb", 8, 4)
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

- **TLS vs plaintext**: Plaintext TCP (`tlsEnabled = false`, the default for backward compatibility) sends credentials without transport encryption. Enable `tlsEnabled = true` for production or untrusted networks. TLS uses `lin-community/tls` (TLS 1.3) with certificate and hostname verification always on; invalid certificates, hostname mismatches, or servers that omit `CLIENT_SSL` are rejected with no plaintext fallback.
- **`mysql_clear_password`**: Rejected by this client (the plugin sends the password in cleartext). Use `caching_sha2_password` or `mysql_native_password`; with `tlsEnabled = true`, `caching_sha2_password` full-auth sends the password only inside the encrypted TLS 1.3 channel.
- **RSA public key trust (`caching_sha2_password` full-auth over plaintext)**: Defaults to refusing server RSA public-key retrieval (`allowPublicKeyRetrieval = false`, configurable via config or `?allowPublicKeyRetrieval=true|false` in the DSN). Over plaintext TCP, enabling retrieval encrypts the password with RSA-OAEP-SHA1 using a key supplied by the server without certificate verification, so an active man-in-the-middle can substitute its own key; prefer TLS.
- **Pool limits**: `MysqlPool.New(cfg, maxIdle)` keeps its existing signature (using `maxOpen = maxIdle`, or `4` when `maxIdle <= 0`). Use `MysqlPool.NewWithLimits(cfg, maxOpen, maxIdle)` or `MysqlPool.FromDsnWithLimits(dsn, maxOpen, maxIdle)` for explicit `maxOpen` caps. Pooled connections are thread-safe, duplicate `Release` calls are ignored, and uncommitted transactions are automatically rolled back before a connection is cached.

## License

Apache-2.0 — see [LICENSE](LICENSE).
