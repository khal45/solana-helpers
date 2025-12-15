# Solana Helpers

A small collection of reusable helper functions for Solana programs built with Anchor.

This crate is meant to reduce boilerplate around common tasks like:

- Transferring SPL tokens
- Reusing patterns across multiple Anchor programs

## Installation

### Local (recommended during development)

```toml
[dependencies]
solana-helpers = { path = "add path to the crate here" }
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

## Versioning

This crate follows Anchor and Solana version compatibility.
Always ensure dependency versions match your Anchor toolchain.
