# Rust style

How the owner wants Rust written, in every project. Read it before writing or reviewing Rust.

Rules that hold in any language are in [CODE_DESIGN_RULES.md](CODE_DESIGN_RULES.md), and this file
builds on them. Running Cargo on the owner's machines is in [RUST_AGENT_RULES.md](RUST_AGENT_RULES.md).

- Each section gives one reason, then examples to copy (Yes) and to avoid (No). Cite a rule by its heading.
- Where a rule and the surrounding code disagree, match the code and say so in the pull request.
- A repository's own AGENTS.md and lint settings win there. That is where its contracts and the names of
  its own helpers belong: where a project wraps a lock, a queue or `spawn_blocking`, use the wrapper.
- A general Rust rule belongs here and not in a project's AGENTS.md, so that every project gets it and it
  is tested in one place.

## Errors

Callers can match on a typed variant and decide what to do. They can only print a string.

- Yes:
  ```rust
  #[derive(Debug, Error)]
  pub enum AssetError {
      #[error("asset exceeds the per-asset ceiling")]
      TooLarge,
      #[error("could not read the asset")]
      Io { kind: io::ErrorKind },
  }
  ```
- Yes: an exhaustive `category()` on an error enum. Callers match variants, never formatted strings.
- No: `Err(format!("asset too large: {bytes}"))`; `Io(io::Error)` across a process or trust boundary;
  `assert!(msg.contains("too large"))` in a test.
- No: `anyhow`, binaries included. A `main` prints a typed error with its whole chain of causes.

## Dispatch

A closed enum makes the compiler find every match arm when the next kind arrives.

- Yes: `enum Source { File { fd: OwnedFd, cursor: u64, len: u64 } }` and then
  `match source { Source::File { .. } => … }`.
- No: `Box<dyn AssetSource>` with one implementer, or `trait Source { fn read(&mut self, …) }` plus generics
  threaded through every caller.
- Yes: a trait with two implementers today, or one for a backend family the owner named.
- Yes: an implementation declares its capabilities once and callers consult that declaration. Code that counts
  content passes `TextUnit::Chars` or `TextUnit::Bytes` to the implementation and never branches on a
  transport's name.
- Yes: `match state { State::Open => true, State::Draining | State::Closed => false }` on an enum this crate defines.
- No: `matches!(state, State::Open)`, a wildcard arm or a `let … else` refusal on an enum this crate defines.
  Each hides the next variant instead of making the match exhaustive. Clippy sees the wildcard arm but not the
  other two.
- Yes: for permissions, an exhaustive `match (kind, shape)` with explicit `false` arms, on enums this crate owns.

## Tables

Adding a case should add a row, and a string another system reads is a contract.

- Yes: parallel cases in scope as rows with one runner, such as `const LINTS: &[Lint]` and `run`, when that cuts
  net lines and adds no crate.
- No: repeated match arms, copied check functions or a block for each case.
- Yes: a string that leaves the process (on the wire, as policy input, on a dashboard, as a name) comes from a
  hand-written exhaustive `match`. That is the literal table, and a missing arm fails to compile.
- No: a label derived from a variant's name; strum, a derive or a label crate.
- No: an undocumented seam with one plug, such as a hook no production code calls or a generic with one
  instantiation. A documented setting that nobody sets yet is fine
  ([rule 39](CODE_DESIGN_RULES.md#39-new-public-surface-needs-a-real-consumer-now)).

## Newtypes

Two `u64`s that mean different things must not be swappable.

- Yes: `struct AssetId(u64); struct DescriptorIndex(u32);`
- No: `fn admit(id: u64, descriptor: u64, bytes: u64)`
- Yes: a size limit is private to the type whose constructor enforces it.
- No: a bare `pub const` limit that another module compares against different content.
- Yes: a limit comes from the implementation's declared capability and is stored on the type that enforces it.
  Callers don't repeat it as a constant.
- Yes: text or bytes from across a trust boundary sit in a newtype that only their producer can construct.
- Yes: each implementation receives only its own platform's ID type, not a generic `Target` that it refuses at
  run time.

## Panics

One bad input must not take a long-running process down.

- Yes: `let file = guard.as_mut().ok_or(BlobError::Reclaimed)?;`
- No: `guard.as_mut().expect("owner holds a file")`, `frame[0..4]` on a peer's bytes, `.unwrap()` on a socket.
- No: `#[expect]` for `unwrap_used` or `expect_used` in production. Handle absence or put the invariant in a type.

## Bytes

Bytes stream through bounded readers and writers. A whole payload in a `Vec` raises peak memory.

- Yes: `io::copy(&mut DecoderReader::new(&mut spool, &STANDARD).take(CHUNK), &mut sink)`;
  `reqwest::Body::wrap(body)` with an exact `size_hint`; `Vec::with_capacity(MAX_CHUNK_BYTES)`, reused.
- No: `let all = std::fs::read(path)?; let b64 = STANDARD.encode(&all);`; `wrap_stream`; a `Vec` that grows until
  the payload ends.

## Ownership

Own only what you store. A clone made just to satisfy the borrow checker signals a design problem.

- Yes: `fn register(&mut self, content_type: &str, blob: DiskBlob)`; `Arc<Mutex<Table>>`.
- No: `fn register(&mut self, content_type: String, blob: &DiskBlob) { … blob.clone() … }`; `Rc`.
- Yes: `Arc::clone(&x)`, which shows a new reference and not a deep copy.
- Yes: the fixed steps of a lifecycle are types or tickets that the next step consumes, not a `finished: bool`
  checked at run time.

## Async

tokio is the runtime, and traits take `async fn` directly.

- Yes: `async fn` in a trait that [Dispatch](#dispatch) admits, spelled `-> impl Future<Output = …> + Send` where a
  spawn needs it; blocking work awaited, as in `spawn_blocking(move || blob.read()).await`.
- No: `#[async_trait]`; `Pin<Box<dyn Future<Output = …>>>` in a signature; `std::fs::read` inside an `async fn`.

## Concurrency

Every task, thread, queue and lock has an owner, a bound and a shutdown path. Before adding one, check whether an
existing owner already makes the hazard impossible: a session gate, `&mut self`, or a lock that already covers the
effect. If one does, remove the redundant primitive.

- Yes: tasks in a `JoinSet` that the owner joins at shutdown.
- Yes: a bounded queue whose behaviour when full is chosen where it is made.
- Yes: `Semaphore::try_acquire` **before** spawning, with the permit moved into the task.
- Yes: a blocking mutex for bookkeeping: locked, copied out and dropped.
- Yes: `watch` for the latest state, `oneshot` for one reply.
- Yes: an awaited blocking job that carries its permit into the closure when the job can outlive its caller.
- Yes: `Handle::block_on` only on a blocking thread.
- Yes: locks by key taken in sorted order, with a deadline. A file lock has a deadline too.
- Yes: one owner of the compare-and-swap that settles a terminal race, returning a `#[must_use]` result.
- Yes: deadlines and exit observers on spawned threads, connections and network reads
  ([rule 37](CODE_DESIGN_RULES.md#37-bound-everything-that-grows-or-blocks-give-it-an-owner)).
- No: `tokio::spawn` with a dropped `JoinHandle`; `unbounded_channel`; a `Condvar` drain; an async mutex for plain
  bookkeeping; `std::thread::spawn`.
- No: a lock held across `block_on`, network I/O or a channel wait.
- No: cancellation machinery for native work that is correct to let finish, such as a token rotation.

## Dependencies

Use the mature crate the workspace already has. Wrapping it takes one function. Writing it again adds a second
security boundary.

- Yes: `base64::write::EncoderWriter`, `http_body::Body`, `rustix::net::recvmsg`, `tokio::net::UnixStream::pair()`.
- No: a hand-written base64 table; a length-prefix framer beside `http_body`; a new crate without a sentence in the
  pull request that says why.

## Tests

The name states the invariant and the primitives are real. Write one test per behaviour, not one per boundary.

- Yes: `fn a_rejected_frame_leaves_no_open_descriptors()` over `UnixStream::pair()`;
  `fn an_oversized_asset_is_refused()` asserting `matches!(err, AssetError::TooLarge)`.
- Yes: assert order and structure, and drive time with tokio's paused clock.
- No: `fn test_frame_2()`; `mockall::mock! { Broker }`; `assert!(err.to_string().contains("too large"))`; a test at
  exactly the ceiling beside its twin one over; a timeout test one nanosecond over its cap;
  `assert!(elapsed < Duration::from_millis(50))`.
- No: production bytes canonicalized so that a golden fixture is stable. Compare parsed `Value`s instead.
- Yes: a test named for a real artifact loads the built one and reads its path with `expect`: no fallback file, early
  return or skip.
- Yes: one consumer test against a fake capability matrix, and a shared conformance contract run for every
  implementation.
- Yes: certificates and other assets that expire are generated by the test suite, never committed.
- An example's `#[cfg(test)]` module runs under `cargo test --lib --bins --tests` only when its `[[example]]` sets
  `test = true`.

## Wire formats

A provider we don't own adds events, item types and fields without notice. A client that refuses them breaks when the
provider deploys. Formats we own on both sides are the opposite case
([rule 61](CODE_DESIGN_RULES.md#61-parse-strictly-at-every-boundary-we-own-refuse-what-the-type-does-not-name) and
[Strict parsing](#strict-parsing)).

- Yes: an unknown SSE event or response item is skipped with a trace; a known event with a malformed body is
  `ProtocolFailure`.
- No: `_ => return Err(ProtocolFailure::UnknownEvent(..))`; a test asserting that an unknown event is fatal; state
  pinned to provider behaviour that no other client of the same API relies on.

## Size

Adding less code leaves fewer places for mistakes.

- Yes: the tight type (`NonZeroU32`) at the parse boundary.
- No: `Option<i64>` in place of the tight type, so that an invalid count can "join the semantic errors" later.
- Yes: redaction as a substitution: strip controls, replace exact secrets longest-first, truncate, and drop a trailing
  partial secret when the read was cut.
- No: redaction that blanks the whole body; a byte budget on an error excerpt.
- No: a linear scan for each item, or a buffer rescanned on every chunk.

## Comments

The owner reads the code, and every comment is text to read past. Write none by default. Add one only to state a
constraint the code cannot show: an ordering requirement, an invariant other code relies on that the types do not
enforce, the security reason behind a restriction that looks arbitrary, an upstream workaround with its link, or why the
obvious simpler alternative is wrong here. One sentence, at the site.

Write no `///` or `//!`: prose docs drift from the code beside them. The exceptions are text a binary or a model reads,
and tests: clap `///` (it is the `--help` text), `///` on `JsonSchema` input fields (it is the schema description a model
sees), `///` on poem-openapi types and endpoints (it is the published API's description), doctests, and `// SAFETY:`. A default that stays keeps the one line that
[rule 61](CODE_DESIGN_RULES.md#61-parse-strictly-at-every-boundary-we-own-refuse-what-the-type-does-not-name) asks for.

- Yes: `// The descriptor closes before accounting is released; unlink alone is not disk reclamation.`
- No: a `///` that restates the item's name or signature; a module overview; `// step 1: open the file`;
  `// handle error`; `// TODO: clean this up`; a comment narrating what a test asserts; three lines where one sentence
  carries the constraint.
- No: history (`// previously…`, `// now uses…`, `// replaces the old…`), or plan, finding or PR IDs (`// D18`,
  `// W2-E`, `// see #187`).

## Signs of Python in Rust

- `Option<String>` where an enum belongs, or `HashMap<String, serde_json::Value>` as a struct.
- A `bool` parameter, or behaviour selected by comparing strings.
- `Result<(), String>`.
- `.clone()` to end a borrow.
- `Vec<u8>` handed whole between layers.
- A `&'static str` naming an outcome, reason or primitive that is later compared.
- `#[allow(clippy::too_many_arguments)]`, or a tuple return of three or more items.

## Lints

The compiler enforces these. A repo that owns Rust carries them, or its shared CI workflow does:

```toml
# Cargo.toml: [lints.*], or [workspace.lints.*] with `lints.workspace = true` in each crate
[lints.rust]
unsafe_code = "deny"
[lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
map_err_ignore = "deny"
let_underscore_must_use = "deny"
let_underscore_future = "deny"
await_holding_lock = "deny"
await_holding_refcell_ref = "deny"
await_holding_invalid_type = "deny"
undocumented_unsafe_blocks = "deny"
allow_attributes = "deny"
wildcard_enum_match_arm = "deny" # also fires on other crates' enums: add a site #[expect] there
match_wildcard_for_single_variants = "deny"
clone_on_ref_ptr = "deny"
dbg_macro = "deny"
todo = "deny"
unimplemented = "deny"
[lints.cargo]
unused_dependencies = "deny" # Cargo 1.100; 1.98 only warns that it does not know the key
```

```toml
# clippy.toml. Without the last line, await_holding_invalid_type checks nothing.
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true
await-holding-invalid-types = ["tracing::span::Entered", "tracing::span::EnteredSpan"]
```

CI runs `cargo clippy --workspace --all-targets --locked -- -D warnings`.

- An exception is `#[expect(…, reason = "…")]` at the site, never for a module or a crate. rustc fails an expectation
  that stops firing. Tests may lift a ban for a whole test crate.
- Where a project wraps a raw form, its clippy.toml bans the raw one with `disallowed-methods` or `disallowed-types` and a
  `reason`. A raw form that has to stay, such as `std::thread::spawn`, says at the site who owns it and what bounds it.
- `.ok()` and `unwrap_or_default()` drop a cause as surely as `map_err(|_| …)`, and no lint above sees them.

## Strict parsing

These carry [rule 61](CODE_DESIGN_RULES.md#61-parse-strictly-at-every-boundary-we-own-refuse-what-the-type-does-not-name)
and [rule 36](CODE_DESIGN_RULES.md#36-report-all-validation-conflicts-together), and no lint checks them.

- `#[serde(deny_unknown_fields)]` (poem-openapi: `#[oai(deny_unknown_fields)]`) on every type parsed at a
  boundary we own, and no `flatten` in one. Three shapes need more: write an internally tagged unit
  variant as `Unit {}`, or it ignores extra keys; put the attribute on a newtype variant's inner type; and take
  the tag off before a poem-openapi union's variant parses, because with a `discriminator_name` the variant
  refuses its own tag.
- No `default` on a field that carries authority. A missing `Option` reads as `None`: make it required with
  `#[serde(deserialize_with = "Option::deserialize")]`, which still takes `null` for none.
- A map target takes the last of two duplicate keys silently. Parse authored maps through a type that refuses.
