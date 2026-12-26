# Goals and open questions

## Background

HeliBoard's Finnish dictionaries (`main_fi`, AOSP-format) are kirjakieli only —
derived from written-Finnish frequency corpora. Finnish IM and social writing
is puhekieli (`mä`, `oon`, `tää`, `niinku`, `sun`) and fast-moving internet
slang. These forms are absent from any loaded dictionary, so word suggestion
and — more importantly — glide typing fail for them. HeliBoard supports
multiple dictionaries per locale, so the fix is additive: ship a separate
puhekieli dictionary alongside the kirjakieli one.

Slang evolves quickly, so the dictionary must be regenerated on a cadence
rather than authored once.

## Goals

- An automated, iterable pipeline that produces a HeliBoard-compatible
  `.dict` file for colloquial Finnish from one or more sources.
- Iteration without re-engineering: adding a source or tuning the filter
  should be a small, local change.
- A HeliBoard path (feature request, fork as fallback) to load dictionaries
  from a URL, cache them, and optionally auto-update.

## Non-goals

- Replacing the kirjakieli dictionary. The output supplements it.
- Shipping on F-Droid as part of HeliBoard proper (separate concern; not
  blocking).
- Perfect coverage. A curated, well-ranked subset beats an exhaustive noisy
  one.

## MVP

Prove the pipeline end to end before breadth:

1. One corpus (OpenSubtitles Finnish) + Urbaani Sanakirja headwords.
2. Voikko-rejection filter + manual `denylist.txt`.
3. `.combined` → `.dict` compile.
4. Monthly cron → PR → Release artifact.
5. Manual import into HeliBoard to validate suggestions and glide typing.

Then: add Mastodon, the new-vs-removed diff in the PR, bigram data, and begin
Workstream B.

## Open questions

- Exact `.combined` header and dictionary-type prefix for an additional
  Finnish dictionary loaded alongside `main_fi` — verify against the
  HeliBoard wiki.
- Suomi24 / Kielipankki access terms and what specifically may be
  redistributed.
- Mastodon Finnish-language detection: rely on the post `language` field, or
  run detection locally.
- Whether puhekieli and internet slang should be one dictionary or two (lets
  the user enable them independently).
- Update cadence — monthly is a starting assumption; slang half-life may
  argue for shorter.
