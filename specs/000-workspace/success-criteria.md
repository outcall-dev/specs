# S000 Success Criteria

| ID | Criterion |
|----|-----------|
| S000-SC-001 | `cargo build --workspace` produces the 3 binaries `outcalld`, `outcall` and `outcall-agent` with zero errors; `outcall-ui` is a library served by `outcalld`. |
| S000-SC-002 | `cargo check --workspace --target x86_64-unknown-linux-gnu` passes, confirming the Linux-only bridge and API modules compile for the target platform. |
