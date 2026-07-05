# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

An Anchor (v1.1.2) Solana program. Currently a counter/"hello world" scaffold being extended feature-by-feature as a learning exercise (2026 Solana bootcamp). Program ID: `7EwXJVk2aFk6cx6RMUdFDenpqAtkZrMfBzZW5uqebo8X`.

## Commands

```bash
anchor build                 # compile the program to target/deploy/solana_private_pool.so
cargo test                   # run the Rust integration tests (also the `anchor test` script)
cargo test test_initialize   # run a single test by name
cargo fmt                    # format (rustfmt, pinned via rust-toolchain.toml)
cargo clippy                 # lint
```

Toolchain is pinned to Rust `1.89.0` (see `rust-toolchain.toml`). `Anchor.toml` sets `skip_local_validator = true` and `cluster = "localnet"`.

## Testing model

Tests are **Rust integration tests using `litesvm`**, not the older TypeScript/Mocha `anchor test` flow. Each test in `programs/solana-private-pool/tests/` builds a `LiteSVM` instance in memory, loads the compiled `.so` via `include_bytes!(concat!(env!("CARGO_TARGET_TMPDIR"), "/../deploy/solana_private_pool.so"))`, airdrops to a payer, and sends real `VersionedTransaction`s. Account state is read back with `Account::try_deserialize`.

Consequence: **`anchor build` must run before `cargo test`** so the `.so` exists at the `include_bytes!` path.

## Architecture

`lib.rs` is a thin dispatcher. The `#[program]` module's functions do nothing but delegate to a `handle_*` function in the matching instruction file:

- `src/lib.rs` — `declare_id!`, module wiring, `#[program]` with one fn per instruction delegating to `instructions::<name>::handle_<name>`.
- `src/instructions/<name>.rs` — one file per instruction. Each holds both the `#[derive(Accounts)]` context struct AND its `handle_<name>` logic function. This colocation is the core pattern — when adding an instruction, create a new file here and register it in both `src/instructions.rs` (mod + re-export) and the `#[program]` block in `lib.rs`.
- `src/state.rs` — `#[account]` account structs. Use `#[derive(InitSpace)]` and size accounts as `8 + T::INIT_SPACE` (8 = discriminator).
- `src/constants.rs` — `#[constant]` values, notably PDA seeds (e.g. `COUNTER_SEED`).
- `src/error.rs` — the `#[error_code]` enum. Enforce invariants in handlers with `require!` / `require_keys_eq!`.

PDAs are derived from the seeds in `constants.rs`; tests re-derive them with `Pubkey::find_program_address`.
