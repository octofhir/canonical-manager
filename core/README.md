# OctoFHIR Canonical Core

Local FHIR package extraction, storage, indexing, search and canonical URL
resolution. The default normal/build dependency graph contains no HTTP or TLS
implementation. Tokio supports asynchronous filesystem and storage operations.

```toml
[dependencies]
octofhir-canonical-core = { version = "0.2.20", default-features = false }
```

Implement `PackageStore` and `SearchStorage`, then construct a local manager with
`CanonicalManager::new_with_storage`. This constructor never creates an HTTP
client. Use `new_with_components` to supply a custom `AsyncRegistry` transport;
metadata and downloads both use that adapter.

Optional features can be combined.

- `tracing-spans` enables operation spans by default. Explicit tracing events
  remain available without this feature.
- `sqlite`: bundled SQLite backend and `CanonicalManager::new`.
- `http`: built-in HTTP registry clients and TLS.
- `cli`: command implementation; enables `sqlite` and `http`.
- `fuzzy-search`: fuzzy canonical resolution.
- `metrics` enables metrics collection.
- `rayon-pool` inherits the active Rayon pool size for the default worker count.
  Enabled by default. Without it the core uses environment hints or OS parallelism.

Remote operations without a registry adapter return an explicit error. The
`FcmError::Network(reqwest::Error)` variant is available only with `http`.

The `octofhir-canonical-manager` package re-exports this core. Its default
features enable HTTP and the CLI. Disabling its defaults omits both.

See the repository's `docs/offline-core.md` for integration details.
