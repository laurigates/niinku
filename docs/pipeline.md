# Workstream A — Dictionary generation pipeline (Rust)

Core implementation in Rust: fast, single static binary, TDD-friendly, matches
the maintainer's stack. `dicttool_aosp.jar` (Java) is invoked as a subprocess
for the final compile step only.

## Architecture — two stages

Heavy corpus crunching is separated from light scheduled regeneration so CI
runs stay cheap.

**Stage A — ingest (heavy, cached or manual).** Each source is processed by
an adapter into a normalized per-source frequency table (`token`, `count`).
Large corpora (Suomi24, OpenSubtitles) are crunched rarely; their tables are
cached via `actions/cache` keyed on corpus version, or committed compressed.
Not re-run per build.

**Stage B — assemble (light, scheduled).** Live sources are fetched fresh,
merged with cached tables, filtered, scored, and emitted. This is the
cron-driven job.

## Sources (ranked by CI-friendliness)

- **Curated seed list** (`data/curated-fi.txt`) — hand-vetted puhekieli
  forms committed to the repo: pronoun/verb contractions (`mä`, `oon`),
  reduced `-ks` question forms (`oliks`, `saaks`), and clitic chains
  (`miksköhän`, `saakohan`). Unlike the fetched corpora it is always
  present, so these forms are guaranteed in the output; assemble folds
  every curated token into the allowlist so they survive the Voikko
  filter even when libvoikko accepts the form. Grow it via PR.
- **Urbaani Sanakirja** — curated slang headwords. Extract headwords only,
  not definitions.
- **Mastodon public timeline** — Finnish-language posts via API, no auth.
  Freshest slang signal.
- **OpenSubtitles Finnish frequency** — conversational register, openly
  available.
- **Suomi24 corpus (Kielipankki)** — strongest puhekieli mass; access has
  academic licensing. A *derived frequency table* is redistributable even
  where the source text is not — consume it, publish only counts.

Each source is an adapter behind a common trait, so sources can be added or
dropped independently.

## Filter — the core logic

The discriminator is **frequency × morphological rejection**:

- A token that is **frequent in a colloquial corpus** but **rejected by
  libvoikko** is almost certainly puhekieli or slang — keep it.
- A token Voikko **accepts** is kirjakieli, already covered by `main_fi` —
  drop it.
- Use `voikko-rs` to keep the whole pipeline in one language.

The frequency floor removes typos and one-off noise. A repo-managed
`denylist.txt` / `allowlist.txt` handles the residual, applied at assembly
and evolved via PR.

## Scoring

Map log-frequency to HeliBoard's `f` value (0–255). Tier the output:

- puhekieli function words (pronouns, verb contractions) — high, `f ≈ 200+`
- slang content words — lower, `f ≈ 100–170`, so they surface without
  drowning real words

`bigram=` next-word data is a later quality improvement; the format supports
it.

## Output

- Emit a `.combined` wordlist (plain text, one ` word=X,f=N` line per entry).
- Compile to `.dict` via `dicttool_aosp.jar makedict`.
- Verify the exact `.combined` header fields and the dictionary-type prefix
  expected for an additional (non-`main`) dictionary against the HeliBoard
  wiki before finalizing — this is an open detail (see [Open questions](goals.md#open-questions)).

## CI/CD — GitHub Actions

- Scheduled `cron` (monthly suggested) runs Stage B.
- The job does **not** auto-publish. It opens a PR containing the regenerated
  wordlist plus a diff of new-vs-removed entries. A human merges.
- Releases are cut by [Release Please](https://github.com/googleapis/release-please)
  (`release.yml`): it maintains a release PR from Conventional Commits on
  `main`; merging it tags the commit and creates a GitHub Release.
- On release, `release.yml` compiles the `.dict` and attaches it (plus the
  `.combined` source) to the release as a stable, versioned download
  (consumed by Workstream B). Version bumps are driven by commit type
  (`feat:` → minor, `fix:` → patch) — see [Conventional Commits](https://www.conventionalcommits.org).

## Repo layout

```
/crates
  /pipeline      # merge, filter, score, emit — core, fully tested
  /sources       # one adapter module per source
/data
  /cached        # committed/cached frequency tables (Stage A output)
  curated-fi.txt # hand-vetted puhekieli seed list (always-on source)
  allowlist.txt
  denylist.txt
/.github/workflows
  ingest.yml     # Stage A, manual / version-triggered
  assemble.yml   # Stage B, cron + PR
  release.yml    # Release Please + compile/publish .dict on release
  ci.yml         # fmt, clippy, test
/tools
  dicttool_aosp.jar   # not yet vendored
```

TDD throughout: the filter and scoring logic are pure functions over
frequency tables and must be unit-tested.
