# S000 Edge Cases

| ID | Scenario | Expected Behavior |
|----|----------|-------------------|
| S000-EC-001 | `cargo build --workspace` on macOS | All crates compile. Linux-only modules (`bridge`, `api`) are gated with `#[cfg(target_os = "linux")]` and skipped. Binaries are produced; on non-Linux `outcalld` exits with an error directing the operator to `outcall daemon start`. |
