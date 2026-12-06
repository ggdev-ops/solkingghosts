# Project Rules

## Repository workflow

- `core` is the protected default branch. Make all changes on a topic branch and merge them through a pull request; do not push changes directly to `core`.
- Keep `core` free of application code until feature work begins.
- Keep pull requests focused and describe their behavior changes and validation.

## Rust workspace

- Use stable Rust and keep the repository as a Cargo workspace.
- The planned workspace members are `confenv` (library), `sol_ops` (library), and `tui/solking` (binary package).
- Keep user-interface and command-line concerns in `tui/solking`; put reusable configuration and Solana operations in their respective libraries.
- Preserve the `solking` command contract: top-level subcommands are `confenv` and `solops`, and `solking confenv` provides `get`, `set`, `list`, `path`, and `programs`.
- `confenv get` accepts `--wallet <pubkey>` and supports a summary by default, full JSON with `--json`, or a single value with `--field`. `confenv set` accepts repeated `KEY VALUE` or `KEY=VALUE` pairs.
- Keep configuration and keypair paths under `~/.welovesol`; commands may report keypair paths but must never print private-key contents.

## Quality checks

- Format Rust changes with `cargo fmt --all` and run relevant tests before opening a pull request.
- Keep tests with the package they cover and include tests for new behavior and error cases.