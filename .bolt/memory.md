# Project memory

## Product intent & audience

- App is a workshop/business showcase (likely PWA) featuring a photo gallery of work results.
- Audience: customers of the workshop in Surakarta, Indonesia; content is in Bahasa Indonesia.

## Brand personality & voice

- Friendly, service-oriented tone; copy presented in Bahasa Indonesia.

## Visual design & UX direction

- Gallery section displays locally-stored photos (10 total: 5 older + 5 user-provided) rather than remote images.
- Gallery photo filenames/location text are explicitly user-specified and must be preserved exactly.

## Decisions, constraints & rationale

- Photos are bundled locally in the build; adding photos requires build regeneration.
- Cache version is bumped on content updates so PWA clients refresh stale gallery assets.
- Exact location text: **Lokasi : Jalan Agung Timur no.8 Surakarta**.

## Open questions & assumptions

- Assumed: app is an installable PWA with a service worker/cache (inferred from cache versioning).
- Unknown: full business details (name, services beyond gallery), whether more sections or photos will follow.