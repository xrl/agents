# Rust agent rules for the owner's machines

For the owner's own machines, where kache is the global `rustc-wrapper`. In a container, CI or a cloud
session there is no kache: run plain `cargo`, install no wrapper, and only rules 3, 7 and 8 apply.
Why it works this way: [RUST_WORKTREES.md](RUST_WORKTREES.md). Settings live in `~/.config/kache/config.toml`,
not here. Rule numbers are stable; a missing one was retired.

1. **Run ordinary `cargo …`.** Never set `RUSTC_WRAPPER`, `CARGO_BUILD_RUSTC_WRAPPER` or `CARGO_INCREMENTAL`,
   never run `kache init`, never edit `~/.cargo/config.toml` or the kache config unless the owner asks for
   exactly that.
2. **If a build fails naming kache, or a result looks wrong, stop and tell the owner** with what
   `kache doctor` and `kache explain <crate>` say. Never go around the cache. A `/kache/…` path in a
   diagnostic is the compiler's path remap, not a failure.
3. **Never share a build directory between worktrees**, by `CARGO_TARGET_DIR`, `build.target-dir` or
   `build.build-dir`. Cargo can run the other worktree's code with tests passing (cargo#12516, open).
7. Package-scoped commands while iterating; the workspace gates once, when required.
8. A landed worktree goes with `git worktree remove <path>`, then `git worktree prune`; never `rm -rf`.
   `cargo clean` is not hygiene.
10. Low disk: delete nothing outside your own worktree. Tell the owner, who has the
    `free-up-worktree-space` skill.
12. Never mount `~/.cargo/config.toml` into a container or pass `RUSTC_WRAPPER` in. Its target lives in a
    named volume, not in the worktree's `target/`.

## Until they are done

Each of these goes when its condition is met.

- **Until every machine runs kache 2.6.0 or later and `path_only_env_vars` is out of its config:** whoever
  upgrades `cedar-policy` checks that `OUT_DIR` appears in `cedar-policy-core`'s source only through
  `lalrpop_mod!` or `include!`. Read for 4.12.0 to 4.16.0. Anywhere else, stop and tell the owner.
- **Until the kache daemon runs as a service:** it keeps the priority of whatever started it. After a restart,
  `ps -o nice= -p $(pgrep -x kache-engine)` must print 0; at 15, hits took ten times as long. Restart it with
  nothing compiling.
