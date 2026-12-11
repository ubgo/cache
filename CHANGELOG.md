# Changelog

All notable changes to `github.com/ubgo/cache` are documented here. Format
follows Keep a Changelog; the project follows SemVer (pre-GA in `v0.x`, where
minor bumps may break — see PLAN §13).

## [Unreleased]

## [v0.1.2] - 2026-12-11

### Changed

- `cachetest`: the conformance case `RememberSingleFlight` no longer races for the overlap. It started 30 callers against a loader that slept 30 ms and hoped they met inside the load; on a slow backend some arrived after the load had ended, which is how cache-pg's CI saw two loads with cache v0.1.0. The case now holds the first load open, starts the other callers while it runs, waits until every one of them has read the key (a miss), then releases the load and asserts one load and a stored value. A cache whose `Remember` lets a second caller load fails every run instead of sometimes.
- `cachetest`: new conformance case `RememberLateMissLoadsOnce` fixes the order of the race v0.1.1 fixed: caller B's read misses, caller A loads and stores in a flight that ends, then B reaches the flight. B must get A's value, so an adapter must serve a write to the next read. It fails every run on v0.1.0's `Remember`. Every adapter picks both cases up when it moves to this version; cache-mem, cache-tiered, cache-redis (miniredis) and cache-pg (Postgres and SQLite) pass them.

## [v0.1.1] - 2026-12-10

### Fixed

- `Remember` loaded twice for one key when a caller's read missed just before another caller's load stored the value and that caller reached the single flight only after the first flight had ended: it started a second flight and called the loader again. On a slow backend (cache-pg on Postgres under the race detector, 4 of 10 runs) the shared conformance case `RememberSingleFlight` saw two loads. The flight now reads the key once more before loading and returns a value (or a negative entry) that is still fresh. One extra read per load; no change for a hit.

### Changed

- Licensed under Apache-2.0. The previous LICENSE file was a source-available text copied from another project by mistake.
- A private-names guard for contributors: `scripts/check-names.sh` and its `.githooks` (pre-commit, commit-msg, pre-push).

## [v0.1.0] - 2026-05-19

### Added

- Core `Cache` interface (bytes-level): Get/GetMulti/Has/TTL, Set/SetMulti/
  SetNX/Expire/Touch, Incr/Decr, Del/DeleteByPrefix/Flush, Iterate, Ping,
  Close, Stats.
- Sentinel errors (`ErrNotFound`, `ErrUnsupported`, `ErrSerialization`, …).
- Codecs: JSON (default), Gob, Raw passthrough.
- `Namespaced` view with prefix-scoped `Flush`.
- Single-flight `Remember[T]` with `WithRefreshAhead`, `WithStaleWhileRevalidate`,
  `WithStaleIfError`, `WithNegativeTTL`, `WithJitter`, `WithCodec`.
- `GetT` / `SetT` / `Typed[T]` generics layer.
- `Locker` (`NewLock`) — portable distributed lock on `SetNX`, token-checked
  release, owner-checked refresh.
- Zero-dependency observability: `Instrument` + `ObsHooks` + privacy-safe
  `KeyHash`.
- `cachetest.Run` conformance suite, `cachetest.Bench`, and `cachetest.Mock`
  (correct reference impl with failure injection).
- `cachetest` hit-rate harness: `NewZipfian`, `ScanGen`, `HitRate` for
  comparable eviction-policy quality benchmarks across adapters.
- `cache/admin`: dependency-free HTTP surface (stats, single-key inspect,
  auth-gated evict).
- `contrib/cache-prom`: Prometheus exporter (separate module).
- `contrib/cache-otel`: OpenTelemetry metrics exporter (separate module).
- `EncryptedCodec`: AES-GCM authenticated encryption wrapper over any codec
  (stdlib only; tamper + wrong-key detection).
- `contrib/codec-msgpack`: MessagePack codec (separate module).
- `contrib/codec-zstd`: size-thresholded zstd compression wrapper (separate
  module).
- `Invalidation` interface + `NewInProcInvalidation` in-process bus +
  `InvalidateAll` sentinel for cross-process L1 invalidation.
- Helpers: `Memoize[K,V]` (cache-backed memoation), `QueryKey`
  (collision-resistant key builder), `Once`/`ErrInFlight` (idempotency-key
  guard for dedup of side-effecting ops).
- `RememberMulti[T]` / `MultiLoadFn`: batch load-through that collapses the
  per-key N+1 into one GetMulti + one loader call + one SetMulti.
- `HotKeyTracker`: Space-Saving decorator surfacing approximate top-N hottest
  read keys with bounded memory.
- `NamespaceStats`: per-namespace hit/miss/set/delete breakdown decorator
  (`DefaultNamespaceFn` = prefix-before-colon; pluggable).
- Resilience decorators: `NewCircuitBreaker` (threshold/cooldown/half-open)
  and `NewRetry` (attempts + exponential backoff). ErrNotFound/ErrUnsupported
  are not treated as failures; context cancellation aborts retries.
- `NewAuditLog`: emits an `AuditEvent` (op/keys/err/time) for every
  state-changing operation; reads are not audited.
- `NewBulkhead`: semaphore-bounded max in-flight ops with context-aware
  acquire (saturation surfaces as ctx error, not goroutine growth).
- `Warm[T]`: bounded-concurrency startup preload with per-key error
  reporting and context cancellation.

[Unreleased]: https://github.com/ubgo/cache/commits/main
