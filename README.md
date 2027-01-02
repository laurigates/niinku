# niinku

A living, regenerated word dictionary for colloquial and slang Finnish, plus a
HeliBoard mechanism to consume it without manual re-imports.

> *niinku* — the puhekieli filler-and-discourse marker. Used here as a stand-in
> for everything `main_fi` doesn't cover.

## Status

MVP. The pipeline crate's pure functions (merge, denylist, min-count,
Voikko-based kirjakieli filter, log-scoring, `.combined` header + body
emit) are implemented and unit-tested. The `assemble` CLI is wired
end-to-end with the curated seed list and the OpenSubtitles, Urbaani,
and Mastodon adapters;
`ingest mastodon` pulls fresh Finnish posts from public hashtag
streams; `compile` shells out to `dicttool_aosp.jar` to produce a
HeliBoard-loadable `.dict`. Only the Suomi24 adapter remains stubbed.

## Documentation

| Page | Covers |
|---|---|
| [Workstream A — Dictionary generation pipeline (Rust)](docs/pipeline.md) | Two-stage architecture, sources, the Voikko filter, scoring, CI and repo layout |
| [Workstream B — HeliBoard URL dictionaries](docs/heliboard-url-dictionaries.md) | Loading the dictionary from a URL: upstream request, fork as fallback |
| [Goals and open questions](docs/goals.md) | Background, goals, non-goals, MVP scope and what is still open |

## Quick start

Prerequisites:

- A stable Rust toolchain (the workspace targets `edition = 2021`).
- `just`.
- `libvoikko` and the Finnish morphology dictionary:
  - macOS: `brew install libvoikko`
  - Debian/Ubuntu: `sudo apt-get install libvoikko-dev voikko-fi`
- Java (any JDK 11+) for the `.dict` compile step.

```
pre-commit install # once per clone
just test          # cargo test --workspace
just lint          # fmt --check + clippy -D warnings
just ci            # lint + test
just build         # cargo build --release --workspace
just download      # fetch OpenSubtitles Finnish frequency list into data/cached/
just download-jar  # fetch dicttool_aosp.jar into tools/
just generate      # download corpus + jar, assemble, compile → data/out/puhekieli_fi.dict
just assemble      # run Stage B with custom flags (see `niinku assemble --help`)
just compile       # run dicttool on data/out/niinku.combined
just ingest-mastodon # pull Finnish hashtag posts → data/cached/mastodon-fi.txt
just ingest        # pass through to the CLI (e.g. `just ingest mastodon --tags suomi`)
```

Pre-built `.dict` files are attached to each
[GitHub Release](https://github.com/laurigates/niinku/releases) as
`puhekieli_fi-<version>.dict` (built automatically — see [CI/CD](docs/pipeline.md#cicd--github-actions)).
You can also build one locally with `just generate`, which writes
`data/out/puhekieli_fi.dict`. To use it:

1. Transfer to an Android device that has HeliBoard installed.
2. Settings → Languages → Finnish → "Add dictionary from file" → select the `.dict`.

The `dictionary=puhekieli:fi` header field declares this as an
*additional* (non-`main`) Finnish dictionary, so HeliBoard loads it
alongside its built-in `main_fi` rather than replacing it.

## Privacy & licensing

- Discard raw post/corpus text immediately after counting. Persist only
  aggregate frequencies. This sidesteps most licensing friction and is the
  correct default.
- Headword lists and derived frequency tables are generally redistributable
  even where source text is not; definitions and full corpus text are not.
  Keep the distinction explicit per source.

## License

[MIT](LICENSE)
