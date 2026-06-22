# Lunatic Starter

This is a starter project for Lunatic, a WebAssembly runtime for Rust. It includes a simple example of how to use Lunatic to run a WebAssembly module.


## Getting Started
To get started, you will need to have Rust and Cargo installed on your machine. You can install Rust and Cargo by following the instructions on the [Rust website](https://www.rust-lang.org/tools/install).

```bash
# Run these once to install the Lunatic runtime
cargo install lunatic-runtime
rustup target add wasm32-wasip1
```

```bash
# Build the project
cargo build --release
# Run the project
cargo run --release
```

## See ./cargo/config.toml for more details on the configuration of the project.
