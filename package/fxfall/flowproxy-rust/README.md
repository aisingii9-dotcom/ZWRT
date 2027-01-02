# flowproxy-rust（预编译二进制包）

**本包不含源码，两个二进制为预编译产物**（std-only Rust，aarch64 musl 静态链接）：

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `files/bin/flowproxy-guard-rs` | 418864 B | `d6e7e2e58a974f24d027d14549a0d3052efa6c6ae8d68b13ea7e36bf99702e92` |
| `files/bin/flowproxy-health-rs` | 357672 B | `f06901ba0a1bfa428272e598feb472d1d125411c5483577c5bdfe0f7270f6974` |

- `flowproxy-guard-rs`：进程内 SOCKS5 探活、500 ms 节拍、零 fork，替代
  guard.sh 的 5 秒 shell 轮询；VM 实测故障检测延迟约 1.05 s（shell 版 10–15 s）。
  状态切换时 exec hook 调原降级逻辑。
- `flowproxy-health-rs`：`flowproxy-health.c` 逐行为重写，同 CLI/退出码，
  11 项一致性用例与 C 版对齐；单次启动比 C 版慢约 0.3 ms，价值在内存安全。

服务默认禁用（`/etc/config/flowproxy-rust` 中 `enabled=0`）。启用前先在设备上
确认二进制的 CLI/配置预期，再 `uci set flowproxy-rust.main.enabled=1` 并启动
`/etc/init.d/flowproxy-guard-rs`。源码整合进 buildroot（Rust host 工具链）是后续工程。
