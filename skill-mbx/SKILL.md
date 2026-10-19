---
name: mbx
description: "Use when building Rust through Mr Boxington (mbx), initializing Cargo worktrees, or diagnosing cache misses, target placement, disk use, and restored artifacts."
---

# Mr Boxington

Use librarian for `https://github.com/jdx/mr-boxington`, consulting the **installed version's tag**. Behavior below was checked against **1.30.0**.

## New checkout: managed from the first compilation

1. Inspect and activate existing mise, Cargo, and `.mbx.toml` configuration **before compiling**. Use `mise x -- cargo …` where configured; absolute Cargo paths bypass the wrapper. Check `mise x -- which cargo` and `mise x -- mbx --version`.
2. Make the first required compilation an explicit Cargo command, directly or through an inspected project task. In 1.30.0, aliases introducing `--` when the caller supplied none silently bypass mbx (`xtask = "run … --"`). Spell out `cargo run … -- …`; adding another separator changes program argv. No dummy warm-up build is needed.
3. Before larger setup, check `ls -ld target`: default managed placement should produce a symlink. An unexpected real directory means investigate activation, alias fallback, or placement overrides now—not plan on adopting later. Respect intentional custom/disabled placement.

## Diagnose before changing state

```sh
mise x -- mbx doctor --json
mise x -- mbx explain --last
mise x -- mbx cache stats
```

- **Targets and cache are separate.** Each checkout gets its own target; compiler results are shared separately. Explicit `--target-dir`, `CARGO_TARGET_DIR`, or `build.target-dir` suppress placement, not necessarily caching. Never share one writable target across unrelated checkouts.
- **Settings output omits workspace policy.** Precedence: `MBX_*` → supported `.mbx.toml` keys → global settings. `settings get/ls` omit `.mbx.toml`. `settings set` and `setup` persist changes; do not use them merely to silence warnings.
- **Diagnostics need context.** The 1.30.0 doctor can warn about a missing fallback shim despite a working mise wrapper. Alias fallbacks record no session; `explain --last` may describe an older build. Diagnose the explicit Cargo command with `MBX_LOG=debug` or `mbx explain <command> …`.
- **Build-script caching restores `OUT_DIR`, not arbitrary side effects.** Inspect `build.rs` for missing external archives/generated files. Test `MBX_BUILD_SCRIPT_EXECUTION=0`; Rust/C/C++ compilation caching remains. Respect existing project exceptions.
- **Freshness is not restoration.** Compare using a disposable target with matching toolchain/features/profile/flags, not a cleared shared store. `incremental = true` favors private Cargo state over sharing; inherited `CARGO_INCREMENTAL=0` still wins.
- **Restored files need care.** They may be read-only hard links: do not edit/chmod them. Use a separate target for plain-Cargo comparisons (`MBX_DISABLE=1`); disabling mbx retains previously restored artifacts. Embedded/debug paths may name another checkout. `MBX_VERIFY=1` is an expensive targeted correctness check.

## Recovery only: a pre-existing real target

For legacy checkouts or earlier unwrapped builds, preview `mbx adopt --dry-run .`. Adoption preserves outputs but cannot copy across filesystems or move targets Cargo uses. Agree on a preservation/migration plan; do not invent managed hashes/records or delete targets to force adoption. Plain-Cargo artifacts may still recompile.

## Disk and isolation

Preview cleanup with `mbx gc --dry-run`; collection/global changes affect other workspaces. Prefer scoped, approved actions. `cargo clean` leaves mbx's private incremental state. Project-specific runtime/snapshot path variables belong in project-local setup, not global mbx configuration.
