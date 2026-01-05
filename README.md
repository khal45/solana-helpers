<!-- # Solana Helpers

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
You are fully responsible for reviewing, testing, and validating the code before using it in any production or security-sensitive environment. -->

# Solana Helpers

A small collection of reusable helper functions for Solana programs built with **Anchor**.

This crate reduces boilerplate around common CPI patterns such as:

- SPL token transfers (user & PDA authorities)
- SOL (lamport) transfers
- SPL / Token-2022 minting
- Reusable, explicit CPI helpers for Anchor programs

This crate is **Anchor-specific** and assumes familiarity with Anchor account types and CPI patterns.

---

## Installation

### Local (recommended during development)

```toml
[dependencies]
solana-helpers = { path = "../path/to/solana-helpers" }
```

### From Git

```toml
[dependencies]
solana-helpers = { git = "https://github.com/khal45/solana-helpers.git" }
```

## Usage

Import only what you need:

```rust
use solana_helpers::{
    transfer_spl_from_user_token_account,
    transfer_sol_from_user,
    mint_spl_tokens,
};
```

## Available Helpers

### SPL Token Transfers

**User-owned token account → token account**

```rust
transfer_spl_from_user_token_account(
    &ctx.accounts.user_token_account,
    &ctx.accounts.vault_token_account,
    amount,
    &ctx.accounts.mint,
    &ctx.accounts.user,
    &ctx.accounts.token_program,
)?;
```

**PDA-owned token account → token account**

```rust
transfer_spl_from_pda_token_account(
    &ctx.accounts.vault_token_account,
    &ctx.accounts.user_token_account,
    amount,
    &ctx.accounts.mint,
    &ctx.accounts.vault_authority,
    &ctx.accounts.token_program,
    signer_seeds,
)?;
```

### SOL (Lamport) Transfers

**From user signer**

```rust
transfer_sol_from_user(
    &ctx.accounts.user,
    &ctx.accounts.recipient,
    amount,
    &ctx.accounts.system_program,
)?;
```

**From PDA**

```rust
transfer_sol_from_pda(
    &ctx.accounts.vault,
    &ctx.accounts.recipient,
    amount,
    &ctx.accounts.system_program,
    signer_seeds,
)?;
```

### SPL / Token-2022 Minting

⚠️ These helpers are unchecked:

- `amount` is raw units
- mint decimals are not verified

**Mint with PDA authority**

```rust
mint_spl_tokens(
    &ctx.accounts.mint,
    &ctx.accounts.user_token_account,
    &ctx.accounts.mint_authority,
    amount,
    &ctx.accounts.token_program,
    signer_seeds,
)?;
```

**Mint with user signer authority**

```rust
mint_tokens_with_user_authority(
    &ctx.accounts.mint,
    &ctx.accounts.user_token_account,
    &ctx.accounts.user,
    amount,
    &ctx.accounts.token_program,
)?;
```

## Version Compatibility

This crate is tightly coupled to specific versions of:

- Anchor
- anchor-spl
- solana-program

No guarantees are made regarding backward or forward compatibility. Always verify dependency alignment before use.

## ⚠️ Disclaimer

This project is provided as-is.

- Not audited
- No security guarantees
- No correctness guarantees

You are fully responsible for reviewing, testing, and validating this code before using it in production or security-sensitive environments.
