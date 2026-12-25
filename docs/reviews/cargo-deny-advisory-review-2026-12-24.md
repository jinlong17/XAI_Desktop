# cargo deny 报错分析（2026-12-24）

范围：`apps/desktop/src-tauri/Cargo.lock`。只读分析，没有改依赖、`deny.toml` 或 CI。
标了「推断」的是读代码或公告得出的，没有实际运行 XAI 验证。

> **后续（同日）：** 负责人同意后，已从 `dev` 建分支 `codex/desktop/cargo-lock-advisories-20261224`，在上面做了 A 类锁文件更新。
> 只改了 `Cargo.lock`，错误 31 → 14；Rust 测试 167 个通过，1 个跳过（会动真实钥匙串）。
> 同一分支也修好了 `cargo-deny` 任务重复传 `--manifest-path` 的问题，写法与 `web` 相同。`main` 还没有修。
> RFC 向量任务缺 Linux 系统库、OSV 任务无法启动，这两项也按 `web` 的写法修了，并带来了 `scripts/ci/osv-scanner.toml`。
> 下文是更新前的分析，其余建议都还没做。

## 结论

1. **没有发现能从网络直接打进 macOS 版的漏洞。** 31 个错误里，18 个涉及 macOS 版会编译的包，13 个不涉及。
2. **最该先修的是 `serde_json`（RUSTSEC-2026-0650）。** 一个约 9 KB 的恶意备份文件就可能让程序崩溃。它不泄露数据，也不能执行代码。
3. **只更新锁文件就能去掉 17 个错误（31 → 14）**，不用改 `Cargo.toml`，也不用升 Tauri。
4. **Tauri 升到 2.12.7 本身一个错误也不减。** 同时把更新插件升到 2.14.1、通知插件升到 2.4.0，才能再去掉 8 个。
5. 全部做完剩 5 个，需要写豁免。
6. **`main` 和 `dev` 的 CI 失败不是漏洞造成的。** 工作流把 `--manifest-path` 传了两次，`cargo deny` 一启动就报参数错误，从未真正检查过。`web` 已修好这一点，`main` 和 `dev` 没有。

## 实际跑出的数量

命令与 CI 相同，另加 `--locked` 防止改动锁文件：

```bash
cargo deny --locked --manifest-path apps/desktop/src-tauri/Cargo.toml --all-features check advisories bans licenses sources
```

本机 cargo-deny 0.19.6（CI 用 0.19.5），公告库为 2026-12-24 版本。

| 分支 | 错误 | 漏洞 | 无人维护 | 已撤回 | 与 `dev` 的差别 |
|---|---|---|---|---|---|
| `dev`（343cc5f） | **31** | 26 | 3 | 2 | 基准 |
| `codex/plugin/desktop-organizer`（4a9f3d7） | 31 | 26 | 3 | 2 | 相同 |
| `main`（9a61669） | 22 | 17 | 3 | 2 | 没有更新、通知插件，少 9 个 |
| `web`（9257be4） | 20 | 15 | 3 | 2 | 再少 2 个：`quick-xml` 已是 0.41.0 |

许可证、来源、禁用包三项都通过。下文以 `dev` 的 31 个为准。

## CI 历史

`cargo-deny` 任务只在 PR 和推送到 `main` 时运行。

| 分支 | 最近一次 | 从什么时候开始失败 | 原因 |
|---|---|---|---|
| `main` | 2026-06-06 失败 | 2026-05-21 第一次运行起，124 次全部失败 | `--manifest-path` 重复 |
| `dev` | 2026-06-11 失败 | 2026-06-07 第一次运行起，2 次全部失败 | 同上 |
| `web` | 2026-09-08 失败 | 2026-07-09 的 5 次成功，2026-09-08 的 3 次失败 | 推断：`h2` 公告（2026-08-17 发布） |

- `main`、`dev` 的旧日志已过期（HTTP 410）。原因的依据是：该版本 Action 自己会加 `--manifest-path`，工作流又写了一次；在本机照样传两次，得到 `cannot be used multiple times`。
- 最近一次有日志的运行是 [2026-10-11 的 PR](https://github.com/jinlong17/XAI_Desktop/actions/runs/38136193342)，当时只报 `h2` 和 `rustls` 两个。其余大多是之后发布的公告。
- `main` 没有分支保护，所以失败不会挡住合并。

## 分类和最小改法

### A. 要尽快处理：15 个

都会编进 macOS 版，更新锁文件即可。真正有触发路径的只有 `serde_json`；其余改动小，一起做。

```bash
cd apps/desktop/src-tauri && cargo update -p serde_json -p rustls -p rustls-webpki -p webpki-roots -p webpki-root-certs -p h2 -p url -p form_urlencoded -p cookie -p plist -p pin-project-lite -p async-executor
```

已在临时副本验证：31 → 14。这条命令也顺带解决 D 类的 2 个。
`rustls` 和根证书这几项，必须在启用自动更新或云同步之前修好。

### B. 随 Tauri 升级一起解决：8 个

`zip` 6 个，`quick-xml 0.37.5` 2 个，都只在 Windows 版编译。

- `zip` 要靠更新插件 2.14.1，它要求 Tauri 2.12 以上。
- 直接升更新插件会把 Tauri 带到 2.13.1，而那需要 Rust 1.92。本机是 1.91.1，所以要先固定 `tauri-plugin` 为 2.7.4。

先做 A 类，再把 Tauri 升到 2.12.7，然后在同一目录依次执行：

```bash
cargo update -p tauri-plugin-notification -p notify-rust -p tauri-winrt-notification
```

```bash
cargo update -p tauri-plugin --precise 2.7.4
```

```bash
cargo update -p tauri-plugin-updater --precise 2.14.1
```

### C. 可以加豁免并写理由：6 个

| 公告 | 建议理由 | 复查条件 |
|---|---|---|
| 0387 `crypto-bigint` | **优先不豁免。** 给 `hpke` 加 `default-features = false, features = ["alloc", "x25519"]`，这个包就会消失。我们只用 X25519，不用 P-256 | 改完即可，无需豁免 |
| 0620 `curve25519-dalek` | 只影响 x86_64、nightly 编译器加 AVX-512；我们用 stable | 改用 nightly，或升级 dalek 3.x 时 |
| 0459 `libsqlite3-sys` | 需要攻击者能替换本机的数据库和 `-wal` 文件；我们只打开自己目录里的加密库 | 建议 2027-03-31 前复查；若增加「打开外部数据库」功能，立即复查 |
| 0370、0371、0372 `zvariant` 等 | 无人维护，不是漏洞；只在 Linux 编译；没有修复版本 | 上游改用 zbus 6 后删除 |

关于 0459：**只看版本号会误判。** `libsqlite3-sys` 0.39.x 会让 `cargo deny` 变绿，但它的 SQLCipher 版仍带有问题的 SQLite。要升到 0.40 以上，即 `rusqlite` 0.42 以上。这会从 SQLCipher 4.5.7 跳到 4.20 以上，需要单独立项，并测试旧数据库能否打开。

### D. 不影响：2 个

`webpki-root-certs` 和 `async-executor` 不会编进 macOS 版。A 类命令会顺带更新它们。

## 预计效果

| 步骤（累计） | 剩余错误 |
|---|---|
| 现在 | 31 |
| A 类锁文件更新 | 14 |
| 再精简 `hpke` 功能 | 13 |
| 再升 Tauri 2.12.7 和两个插件 | 5 |
| 再为这 5 个写豁免 | 0，检查全部通过 |

以上每一步都在仓库外的临时副本里，按本报告的命令依次跑过，数字是实测。编译情况（本机 Rust 1.91.1，`--features crypto`）：

- A 类加 `hpke` 精简：编译通过，CI 用的 5 个加密向量测试通过。
- 再加 Tauri 2.12.7 和两个插件：`cargo check` 通过。
- 没有运行 XAI，没有跑其余测试，也没有编译 Windows 或 Linux 版。

## 完整表格

编号省略前缀 `RUSTSEC-`。「macOS」指按 `aarch64-apple-darwin` 加 `--features crypto` 是否会编译，这是 `dev` 上打包脚本的配置。「公告评分」是按公告的 CVSS 3.1 向量算出的分数，「—」表示公告没给。「对我们」是本报告的判断。

| # | 公告 | 包和版本 | 由谁引入 | 修复版本 | macOS | 我们是否用到 | 公告评分 | 对我们 | 类 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-0650 | serde_json 1.0.149 | 直接依赖；Tauri 打开了 `raw_value` | 1.0.157 | 是 | **是**。备份校验会解析用户选的文件；深层嵌套会爆栈 | — | **中** | A |
| 2 | 2026-0649 | serde_json 1.0.149 | 同上 | 1.0.157 | 是 | 否。没有从 `Map` 读 `RawValue`（推断） | — | 低 | A |
| 3 | 2026-0659 | serde_json 1.0.149 | 同上 | 1.0.156 | 是 | 否。没有以 `bool` 作键的映射 | — | 低 | A |
| 4 | 2026-0285 | rustls 0.23.40 | 更新插件；reqwest 0.12 | 0.23.45 | 是 | 暂未。更新地址还是占位符，不会联网；攻击者也不能借此改握手 | 5.3 | 低 | A |
| 5 | 2026-0346 | rustls 0.23.40 | 同上 | 0.23.46 | 是 | 否。没有自定义会话存储 | 4.0 | 低 | A |
| 6 | 2026-0348 | rustls 0.23.40 | 同上 | 0.23.46 | 是 | 否。没开 `brotli` | 3.7 | 无 | A |
| 7 | 2026-0349 | rustls 0.23.40 | 同上 | 0.23.46 | 是 | 否。用的是 `ring`，没有后量子密钥交换（推断） | 3.7 | 无 | A |
| 8 | 2026-0382 | rustls-webpki 0.103.13 | rustls | 0.103.16 | 是 | 暂未。更新插件在 macOS 用系统证书校验（推断） | — | 低，启用同步前必须修 | A |
| 9 | 2026-0381 | webpki-roots 1.0.7 | reqwest 0.12（`rustls-tls`） | 1.0.10 | 是 | 暂未。源码里还没有调用 reqwest | — | 低，启用同步前必须修 | A |
| 10 | 2026-0258 | h2 0.4.14 | reqwest 0.12（经 hyper） | 0.4.16 | 是 | 暂未，同上 | — | 低 | A |
| 11 | 2026-0592 | url 2.5.8 | Tauri、更新插件、reqwest | 2.5.9 | 是 | 否。编进来的包都没有调用 `Url::origin()` | — | 低 | A |
| 12 | 2026-0594 | cookie 0.18.1 | Tauri | 0.18.3 | 是 | 否。没开私密 cookie 功能 | 6.5 | 无 | A |
| 13 | 2026-0194 | quick-xml 0.39.4 | plist ← Tauri | 0.41.0 | 是 | 否。plist 不遍历标签属性（推断） | 7.5 | 低 | A |
| 14 | 2026-0195 | quick-xml 0.39.4 | 同上 | 0.41.0 | 是 | 否。plist 用普通 `Reader`，不是 `NsReader` | 7.5 | 低 | A |
| 15 | 已撤回 | pin-project-lite 0.2.17 | futures、tokio、hyper 等 | 0.2.19 | 是 | 是，但撤回没有写原因，也没有安全公告 | — | 低 | A |
| 16 | 2026-0367 | zip 4.6.1 | 更新插件（仅 Windows） | 9.0.0 | 否 | 否 | 7.3 | 无 | B |
| 17 | 2026-0368 | zip 4.6.1 | 同上 | 9.0.0 | 否 | 否 | — | 无 | B |
| 18 | 2026-0369 | zip 4.6.1 | 同上 | 9.0.0 | 否 | 否 | 9.1 | 无 | B |
| 19 | 2026-0429 | zip 4.6.1 | 同上 | 9.0.0 | 否 | 否 | 7.5 | 无 | B |
| 20 | 2026-0545 | zip 4.6.1 | 同上 | 9.0.0 | 否 | 否 | 6.5 | 无 | B |
| 21 | 2026-0548 | zip 4.6.1 | 同上 | 9.0.5 | 否 | 否 | — | 无 | B |
| 22 | 2026-0194 | quick-xml 0.37.5 | tauri-winrt-notification ← 通知插件（仅 Windows） | 0.41.0 | 否 | 否 | 7.5 | 无 | B |
| 23 | 2026-0195 | quick-xml 0.37.5 | 同上 | 0.41.0 | 否 | 否 | 7.5 | 无 | B |
| 24 | 2026-0387 | crypto-bigint 0.5.5 | p256 ← hpke（默认功能） | 0.7.6（建议 0.7.9） | 是 | 否。我们的 HPKE 只用 X25519 | — | 低 | C |
| 25 | 2026-0620 | curve25519-dalek 4.1.3 | ed25519-dalek、x25519-dalek、hpke | 5.1.0 | 是 | 否。有问题的代码需要 nightly 加 AVX-512 | — | 无 | C |
| 26 | 2026-0459 | libsqlite3-sys 0.30.1（SQLite 3.45.3） | rusqlite（SQLCipher） | 公告写 0.39.0；SQLCipher 版实际要 0.40 | 是 | 是，但只打开自己目录里的加密库 | CVSS 4.0，未换算 | 低 | C |
| 27 | 2026-0370 | zvariant 5.11.0（无人维护） | zbus ← 通知、打开器插件（仅 Linux） | 无 | 否 | 否 | — | 无 | C |
| 28 | 2026-0371 | zbus_names 4.3.2（无人维护） | 同上 | 无 | 否 | 否 | — | 无 | C |
| 29 | 2026-0372 | zvariant_derive 5.11.0（无人维护） | 同上 | 无 | 否 | 否 | — | 无 | C |
| 30 | 2026-0383 | webpki-root-certs 1.0.7 | rustls-platform-verifier（macOS 不用） | 1.0.10 | 否 | 否 | — | 无 | D |
| 31 | 已撤回 | async-executor 1.14.0 | zbus（仅 Linux） | 1.14.1 | 否 | 否 | — | 无 | D |

### 第 1 项的依据

- `db_backup_verify_bundle` 会读取指定路径的文件，再用 `serde_json::from_str::<Value>` 解析（`dev` 的 `src/commands/database.rs:602`）。
- 我用公告里的构造方法，配合同版本 `serde_json` 和 2 MB 线程栈，写了独立小程序测试：调试构建约 9 KB 就崩溃，发布构建约 85 KB 崩溃。
- `dev` 的打包脚本用的是 `--debug`，所以更接近 9 KB 的情况（推断）。没有在 XAI 里实际触发。

## 要负责人决定

1. 是否在 `dev` 上做 A 类锁文件更新，并精简 `hpke` 功能。建议做。
2. 是否把 `web` 的 CI 修法搬到 `main` 和 `dev`：改用 `manifest-path:` 输入，`arguments` 只留 `--all-features`。建议做，否则修完依赖，CI 照样失败。
3. 是否接受 C 类豁免。

不建议在 `deny.toml` 里限定只查 macOS。实测会从 31 降到 18，但以后 Windows、Linux 的问题也看不到了。

## 顺带发现

- **`web` 的 `scripts/ci/osv-scanner.toml` 有 17 条豁免，全部在 2026-12-31 到期。** 到期后 OSV 检查可能重新报这些项。新增豁免时，两个文件都要写。
- `deny.toml` 里 10 条 GTK 豁免已经没有作用，可以删。这 10 条公告都已于 2026-08-14 撤回。
- `main` 和 `dev` 的 OSV 任务也在失败。`dev` 的原因已查到：固定的 Action 版本缺少 `runs:`，无法启动。`main` 没有单独查。
