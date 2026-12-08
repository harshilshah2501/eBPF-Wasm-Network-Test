# eBPF + WebAssembly Network Test PoC

This repository is an early proof of concept exploring Rust/WebAssembly and eBPF. It is **not a working network-testing application**: the components are not integrated, and the project does not currently run ping, traceroute, or iperf or report network metrics.

## Current status

The repository currently contains:

- `src/main.rs`: a Rust program that prints `Hello from WebAssembly!`. It does not run network tests or communicate with the eBPF script.
- `scripts/monitor_network.py`: a small BCC script that attempts to attach a kprobe to `tcp_sendmsg` and print trace messages with `bpf_trace_printk()`, read by BCC's `trace_print()`. This is a basic tracing experiment, not a production event transport.
- `Dockerfile`: an initial container setup that is not currently buildable as written; see limitations below.

There is no implemented event pipeline using a perf buffer, BPF ring buffer, or maps; no dropped-event detection or accounting; and no collection of RTT, packet loss, hop count, or bandwidth. The eBPF script has not been validated against a supported Linux kernel and BCC environment.

The Rust crate can be built and tested natively with:

```bash
cargo test
cargo run
```

These commands only verify/run the Rust greeting; they do not build or run a WebAssembly application. The Python script has only been checked for Python syntax, not validated at runtime with BCC.

## Known limitations

- The README previously described functionality that is not implemented. References to selectable network tests, a UI, and their metrics should be treated as future goals, not available features.
- The Dockerfile copies `target/wasm32-wasi/release/hello_wasm.wasm`, but it does not build that artifact. Its Python `COPY` source expects a root-level `monitor_network.py`, while the tracked script is at `scripts/monitor_network.py`.
- The Dockerfile downloads an ARM64-specific Wasmtime binary regardless of the target architecture and attempts to install kernel headers based on the build host's kernel version. These choices make the image non-portable and may prevent it from building.
- BCC/eBPF requires a suitable Linux kernel and privileges. Docker Desktop on macOS does not provide direct access to the macOS host kernel for this use case.
- The documented `wasm32-wasi` target and Wasm artifact path have not been verified for the current toolchain.

## Future action items

1. Define the intended architecture and a clear interface between the network-test runner, eBPF collector, and any Wasm component.
2. Decide whether Wasm is necessary for the use case and implement actual network-test request handling if it is.
3. Implement and validate a suitable eBPF program and user-space event transport on supported Linux kernels.
4. Add explicit event-loss detection and reporting, along with tests for overload and expected event coverage.
5. Implement real network-test execution and metrics, or narrow the project scope and documentation to tracing only.
6. Make the container build reproducibly across supported architectures, documenting required host kernel capabilities and privileges.
7. Add automated tests and CI for the Rust code, Python/BCC integration, and supported end-to-end environments.
8. Update the setup and usage instructions after those behaviors are implemented and tested.

## Project structure

```text
.
├── Dockerfile
├── README.md
├── Cargo.toml
├── src/
│   └── main.rs
└── scripts/
    └── monitor_network.py
```

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE).
