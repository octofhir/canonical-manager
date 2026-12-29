# Offline canonical package management

`octofhir-canonical-manager` keeps its existing imports and features. HTTP
support is gated behind the `http` feature (enabled by default). With
`default-features = false` the manager builds without HTTP and TLS. Existing
downstream storage implementations do not need to change their trait
implementations.

For local package extraction, storage, indexing, search and canonical resolution,
use the new core package:

```toml
[dependencies]
octofhir-canonical-core = { version = "0.2.20", default-features = false }
```

The core has no HTTP or TLS dependencies in its normal/build dependency graph.
It still uses Tokio for asynchronous filesystem and storage operations. Add
`sqlite` for the bundled backend, or supply `PackageStore` and `SearchStorage`:

```rust,ignore
use octofhir_canonical_core::CanonicalManager;

let manager = CanonicalManager::new_with_storage(config, packages, search).await?;
manager.load_from_directory(path, None).await?;
let resource = manager.resolve(canonical_url).await?;
```

`new_with_storage` never constructs an HTTP client. Remote operations return an
explicit missing-adapter error. `new_with_components` accepts an `AsyncRegistry`
implementation for a custom transport; it also avoids creating a fallback HTTP
client. Metadata and downloads are both dispatched through that adapter.

Enable `http` on the core to use built-in registry clients, or keep using the
compatibility manager package. Enabling `cli` enables HTTP and SQLite. Cargo
unifies features when the same process uses both packages: a server using the
HTTP facade intentionally builds the HTTP implementation once.

The core's `FcmError::Network(reqwest::Error)` variant exists only with `http`.
The manager exposes it when its core dependency has HTTP enabled.

## Tracing

The default `tracing-spans` feature enables the instrumented operation spans.
Applications disabling defaults can enable it independently of HTTP, SQLite
and Rayon. Explicit log events are still available without span attributes.

## Worker defaults

Both crates enable `rayon-pool` by default to inherit the current Rayon
pool size. When using `default-features = false`, include `rayon-pool` if
the application relies on a custom pool.

Without this feature, reading the configuration leaves Rayon uninitialized.
A positive `RAYON_NUM_THREADS` sets the worker count. Zero
selects automatic sizing. A missing or malformed value falls back to a
positive `RAYON_RS_NUM_CPUS` if present. Automatic sizing uses
`std::thread::available_parallelism()` with a fallback of one worker.

The feature only controls the default worker count.
Explicit `optimization.parallel_workers` values
still take precedence and are validated in the inclusive range 1 to 128.
Package integrity checks and validation are independent of this feature.
CPU recommendations and automatic tuning use the standard library's
available parallelism estimate, which can vary with container limits.
