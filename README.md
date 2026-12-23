# SigmaOS Snapshot Manager

BTRFS snapshot lifecycle management with Command, Factory, and Singleton patterns.

## OOPS Principles

- **Command Pattern**: Snapshot operations as commands (create, delete)
- **Factory Pattern**: Create different snapshot types (pre-update, manual)
- **Singleton Pattern**: Single snapshot manager instance

## Features

- Pre-update snapshots
- Manual snapshots
- Automatic cleanup (retention policy)
- Snapshot boot selection

## Usage

```bash
sigmaos-snapshot-manager pre-update "Before kernel update"
sigmaos-snapshot-manager manual "Manual backup"
```

## Testing

```bash
cargo test --offline
```

## What's next

- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
