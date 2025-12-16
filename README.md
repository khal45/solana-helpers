# Solana Helpers

A small collection of reusable helper functions for Solana programs built with Anchor.

This crate is meant to reduce boilerplate around common tasks like:

- Transferring SPL tokens
- Reusing patterns across multiple Anchor programs

## Installation

### Local (recommended during development)

```toml
[dependencies]
solana-helpers = { path = "../path/to/anchor-helpers" }
```

### From Git (optional)

```toml
[dependencies]
solana-helpers = { git = "https://github.com/khal45/solana-helpers.git" }
```

## Usage

Import the helpers you need in your Anchor program:

```rust
use solana-helpers::transfer_from_user_token_account;
```

### Example SPL token transfer:

```rust
    transfer_from_user_token_account(
        &context.accounts.user_token_account,
        &context.accounts.bank_token_account,
        amount,
        &context.accounts.mint,
        &context.accounts.signer,
        &context.accounts.token_program,
    )?;
```

## Version Compatibility

This project is developed against specific versions of Solana, Anchor, and related dependencies.

Compatibility with other versions is not guaranteed and may break without notice.
No guarantees are made regarding backward or forward compatibility. Please ensure your dependencies are compatible with the ones in the Cargo.toml.

# ⚠️ Disclaimer

This project is provided as-is, without any warranties or guarantees of any kind.

No guarantee is made regarding the correctness, safety, security, or completeness of the code.
This codebase has not been audited, formally reviewed, or stress-tested, and critical security checks may be missing.

Use this code at your own risk.
You are fully responsible for reviewing, testing, and validating the code before using it in any production or security-sensitive environment.
