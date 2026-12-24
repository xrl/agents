# Rust agent rules for this machine

Canonical text, the only copy. `~/.claude/CLAUDE.md` imports this file and `~/.codex/AGENTS.md` points at it. Other local-host rules: [HOST.md](HOST.md). Rationale and measurements:
[RUST_WORKTREES.md](RUST_WORKTREES.md). Updated 2026-12-23.

## Machine state

- **kache is the global `rustc-wrapper`** in `~/.cargo/config.toml` (Homebrew `kache`, 0.22.0 at
  the switch, 2.4.0 on 2026-12-03). It replaced sccache on 2026-09-17 by owner decision, with copy-on-write restores
  as the reason: outputs live once in a content-addressed store and are cloned into each
  worktree's own `target/`.
- Store `~/Library/Caches/kache`, config `~/.config/kache/config.toml`: local-only, **200 GiB**
  cap (owner, 2026-12-03, on the 2 TB Mac; 40 GiB before), `cache_executables = false`, adaptive
  incremental on. Daemon runs on demand; the launchd
  service is deliberately **not** installed.
- `path_only_env_vars = ["cedar_policy_core:OUT_DIR"]` lets every checkout share one build of Cedar
  (owner, 2026-12-23): 9 s once, then about 1 s from the store. Before, each checkout compiled its own.
  It skips kache's source check for that one crate, so **whoever upgrades `cedar-policy` re-checks it**:
  `OUT_DIR` may appear in `cedar-policy-core`'s source only through `lalrpop_mod!` or `include!`. Read
  for 4.12.0 to 4.16.0. If it appears anywhere else, stop and tell the owner. If a second checkout
  compiles Cedar again, ask `kache why-miss cedar_policy_core`.
- kache's daemon keeps the priority of whatever started it. After a restart, `ps -o nice= -p $(pgrep -x
  kache-engine)` must print 0; at 15, hits took ten times as long. Restart it with nothing compiling:
  the old one can take a minute to leave.
- Every worktree keeps its own default `target/`. No global `CARGO_TARGET_DIR`, `build.target-dir`
  or `build.build-dir`, ever.
- `kache clean --dry-run` lists every target a build has used, with its freeable (unshared) bytes
  and idle time; `--stale <duration>` selects by idle time, 14 days by default. kache also prunes
  build units unused for 30 days. Removing a target still follows rules 9 and 10.
- sccache is retired as the wrapper. Its binary may remain; its server should not be running.

## Rules

1. **Run ordinary `cargo …`.** The wrapper is infrastructure. Never set `RUSTC_WRAPPER` or
   `CARGO_BUILD_RUSTC_WRAPPER` in the environment, never run `kache init` (it would install the
   daemon as a service), never edit `~/.cargo/config.toml` or the kache config unless the owner
   asks for exactly that.
2. **If a build fails in a way that involves kache, or results look suspicious, stop and tell
   the owner.** Do not bypass the wrapper, do not set `KACHE_FALLBACK`, do not switch to sccache.
   `kache doctor`, `kache why-miss <crate>` and `kache stats` are for diagnosis; report what they
   say.
   A `/kache/...` path in a rustc diagnostic is the compiler's path remap, not a kache failure.
3. **Never share a build directory between worktrees.** A shared `CARGO_TARGET_DIR`/`build-dir`
   serializes builds and can serve another worktree's code with tests still passing
   (cargo#17312/#12516, reproduced on dekopon).
4. **A target kache has built stays with kache** (#971: restored rlib/rmeta are mode 444). A
   target built earlier by sccache is fine to continue under kache; the reverse is not.
5. Leave Cargo incremental settings alone; kache's adaptive incremental lane handles it. Do not
   set `CARGO_INCREMENTAL=0` to improve statistics.
6. Never hardlink active build outputs; never forge source mtimes to make a copied target Fresh.
7. Prefer package/test-scoped Cargo commands while iterating; run workspace-wide gates once,
   when required.
8. `cargo clean` is not routine hygiene. When work lands, `git worktree remove <path>` then
   `git worktree prune`; never `rm -rf` a registered worktree.
9. Parallel agent workers each own a worktree whose `target/` grows to tens of GB. The
   orchestrator deletes a worker's `target/` at hand-off (commits integrated, no cargo/rustc
   running there, and the owner has agreed no new commands will start until cleanup completes).
   A process snapshot is not mutual exclusion. With kache a reaped target comes back in seconds,
   so this is the cheap lever;
   the store and any target with a live build are never the lever.
10. Under disk pressure: check live `cargo`/`rustc` processes and registered worktrees first;
    remove inactive per-worktree `target/` directories before touching the store; never stop or
    purge the store while builds are active. Follow the `free-up-worktree-space` skill
    (`~/.agents/skills/free-up-worktree-space/`) rather than guessing. Obtain an ownership
    handoff or quiescence agreement before removal, preventing
    new builds until cleanup completes. Report compiler-store size and worktree-target size
    separately. Report these numbers to the coordinator's journal or the owner, never in a PR body.
    Use controlled `df` deltas for reclamation; APFS private size measures only
    exclusive bytes, not total occupancy. Shared extents can outlive store eviction; do not
    sum private sizes as total usage. `du` counts every clone at full size.
11. A cache hit is executable code. Cache-key correctness, hidden compile inputs (proc macros
    reading undeclared files need `extra_inputs`), toolchain identity and the local-only trust
    boundary are security properties, not tuning details.
12. The wrapper is a **host** setting. A Linux container (measurement harnesses, CI images) builds
    with plain `cargo` and no wrapper: never mount `~/.cargo/config.toml` into it, never pass
    `RUSTC_WRAPPER` in, never install kache inside it. Its target lives in a named volume, not
    in the worktree's `target/`.

## Known open items at the switch

- Gate 1 of the pilot (a `KACHE_VERIFY=1` full dekopon workspace build + clippy + test) had not
  been run when kache went global; package-level correctness had passed. Run it in a quiet window
  and record the result here.
- #998: on macOS, `cc`-built archives with DWARF (`ring`, `zstd-sys`, `psm`) take a path-bound
  key and miss in every checkout. Hit rate only, not correctness; `CFLAGS=-g0` works around it.
- lldb on a kache-built binary needs `settings set target.source-map /kache/workspace <checkout>`.
- `kache stats` reported `Dedup: 0.0% savings` at the switch; whether that counter reflects
  cross-target clones or only intra-store dedup is unverified.
