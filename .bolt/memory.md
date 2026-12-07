# Project memory

## Product intent & audience

- Showcase app for "Mebel Ilham Jati", a furniture workshop (Mebel) in Surakarta, Indonesia; likely installable PWA.
- Core feature: photo gallery of work results; audience is local customers; content in Bahasa Indonesia.

## Brand personality & voice

- Friendly, service-oriented tone; all copy in Bahasa Indonesia.

## Visual design & UX direction

- Gallery uses locally-bundled photos, now 14 total (earlier batches plus 4 most recently added).
- Gallery filenames and location text are user-specified and must be preserved exactly.
- Social share preview uses a local work photo (no default/Bolt placeholder imagery).

## Decisions, constraints & rationale

- Photos bundled in the build; adding photos requires build regeneration.
- Cache version bumped on each content update so PWA clients fetch fresh gallery/share assets.
- Share/link metadata (preview image, title, description) customized to business content; all `bolt.new` default image references removed.
- Exact location text: **Lokasi : Jalan Agung Timur no.8 Surakarta**.

## Open questions & assumptions

- Assumed: PWA with service worker/cache (inferred from cache versioning pattern).
- Unknown: full business details (services beyond gallery), whether more photos/sections will follow.