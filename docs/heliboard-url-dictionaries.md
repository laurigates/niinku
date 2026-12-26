# Workstream B — HeliBoard URL dictionaries

Today a user-added dictionary is a one-off file import; HeliBoard does not
refresh it. With a monthly-regenerated dictionary this means a manual
re-import every cycle.

## Step 1 — feature request upstream

Open an issue on HeliBoard proposing: load a dictionary from a URL, cache it
locally, and optionally auto-update — either on a cadence or when a version
change is detected. Frame it generically (any locale benefits), with this
project as the motivating use case. Cheapest path if accepted.

## Step 2 — fork as fallback

If upstream declines, fork. Scope:

- Settings entry: add a dictionary by URL per locale.
- Cache the fetched `.dict` in app storage.
- Update trigger: cadence (configurable) or version detection — compare a
  version field (HTTP `ETag`/`Last-Modified`, or a version in the `.combined`
  header) before downloading.
- Offline-safe: keep the last good cached copy on fetch failure.

Keep the fork minimal and rebaseable on upstream to ease an eventual merge.

The Release artifact URL from Workstream A is the input here, so the two
workstreams meet at a stable, versioned URL.
