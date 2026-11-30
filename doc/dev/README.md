# Development

Use stable Rust installed through [rustup](https://rustup.rs/) on Windows,
Linux, or macOS.

## Build and test

Run the following commands from each workspace directory:

| Workspace | Directory | Build output, relative to repository root |
| --- | --- | --- |
| Core library, integrations, and benchmarks | [rust/core](../../rust/core) | `target/core` |
| CLI examples | [rust/examples/cli](../../rust/examples/cli) | `target/examples/cli` |
| Web examples | [rust/examples/web](../../rust/examples/web) | `target/examples/web` |

```shell
cargo build --workspace
cargo test --workspace
```

Add `--release` to check optimized builds. Run Cargo from the corresponding
workspace directory so it loads that workspace's configuration.

The [app-bundle tool](../../rust/tools/app-bundle) is a separate package.
Run `cargo build` and `cargo test` from its directory.

For running applications, see the [CLI](../guides/examples/cli/README.md) and
[Roster](../guides/examples/roster/README.md) guides. Packaging instructions are
in [Roster deployment](../guides/examples/roster/README.md#deployment).

## Workflow

1. Establish [benchmark](./benchmark.md) and [coverage](./coverage.md) baselines.
2. Make changes and add focused tests.
3. Rerun tests and measurements; investigate performance or coverage regressions.

Use `cargo build -vv` for verbose build output and
`cargo test <filter> -- --nocapture` to see test output.

## Reference

- [Development plan](./plan.md)
- [Template compilation](./template-compilation.md)
- [Optimization](./optimization.md)
- [Rust documentation](https://doc.rust-lang.org/stable)
