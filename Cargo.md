### tests
```sh
cargo test -- --nocapture
cargo test --features "backup blob trace"
RUST_BACKTRACE=1 cargo test
```

### extensions
```sh
cargo uninstall rustfmt && cargo install rustfmt
cargo uninstall cargo-extras && cargo install cargo-extras
cargo uninstall racer && cargo install racer
```