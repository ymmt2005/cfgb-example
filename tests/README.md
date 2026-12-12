# Using this corpus from CFGB

Pin the example repository to a reviewed commit. CFGB's corpus tests build this
repository's content and compare the result with `expected/articles.json`,
`expected/sitemap.json` and `search/queries.yaml`. Copy the tree into a
temporary directory before changing it; never mutate the source checkout.

`expected/sitemap.json` fixes the corpus index, numbered sitemap file, canonical
HTML URL set and article alternates. Parse real `@astrojs/sitemap` output in
renderer acceptance; the index must reference every emitted file and their URL
union must equal `canonicalPaths`, excluding the listed resources. Substitute
`site.baseUrl` for origin-relative fixture paths; compare URL sets rather than
XML byte layout. Paired articles with different slugs retain their actual
alternates; unpaired articles do not gain invented alternates.
Rendering checks substitute `site.baseUrl`
for absolute canonical metadata. Preview origin must never replace canonical
origin. The fixture clock is for tests only; production validation uses real time.

CFGB's browser acceptance consumes `search/queries.yaml` against the completed
normal and prefixed static-site builds. It runs Pagefind's actual language WASM,
materializes result data, and exercises the rendered search input and filter
checkboxes. Expected canonical articles must appear within `topK`; exact ranking
is not fixed. `expected: []` requires no results, including mismatched topic/year
filters and queries found only in another language. Positive cases also cover
combined filters and articles from different publication years.

The complete article-only index and result title, summary, publication timestamp,
locale, topics and archive year are compared with source metadata. Search requests
and result navigation must retain a static host's URL prefix. Run the checks in
the CFGB checkout with `CFGB_REQUIRE_SEARCH=1` after installing its pinned browser
test dependencies and Chromium; see [CFGB's renderer test instructions](https://github.com/ymmt2005/cfgb/blob/main/docs/implementation/renderer.md).
No production validator or test harness is implemented in this content repository.

`ymmt2005/cfgb-action` requires an exact version, selects the runner asset and
verifies its immutable release and GitHub release attestation before installing
the CLI and registering it on PATH. Workflow
`run` steps execute the selected CLI release against this corpus directly.
Release-attestation/platform-selection/cache/PATH tests belong in `cfgb-action`; domain diagnostics and exit
status remain CLI expectations here. See the [setup Action documentation](https://github.com/ymmt2005/cfgb-action#readme).
The setup Action's CI exercises release verification and installation on native
runners. This repository consumes that tested Action with an exact release pin.

## Executed link checks

The repository's [Links workflow](../.github/workflows/links.yml) builds the
current positive corpus using the setup Action and an exact CFGB release, then runs checksum-pinned
lychee on the generated HTML. Internal link checks run on push/PR. Manual and
weekly runs add advisory external-link availability reports with caching and
retries. These checks do not imply that later migration/AI/Cloudflare deployment gates are implemented.
The [Pages workflow](../.github/workflows/pages.yml) additionally checks the
static build at the GitHub Pages project path before publishing it.

## Archive and reader dates

`site.timezone` controls monthly archive membership only. The September
UTC / October Tokyo boundary article shows it: its archive route stays
fixed while browser-local date text changes. Generated `datetime`, JSON-LD and
Pagefind timestamps remain UTC; RSS keeps the same UTC instant. Without JavaScript,
display the static UTC date. `new` uses UTC for creation timestamps/group names.
The renderer/browser never receives the configured archive timezone. The current
CFGB tests cover this contract through Go metadata, generated HTML/RSS and real
browser contexts.

## Large Mermaid diagrams

The translated Markdown showcases contain a wide flowchart, a tall flowchart
with review loops, and a detailed sequence diagram. They share diagram source
while keeping the surrounding instructions localized. Use the generated pages
to check label readability, scrolling in both directions, zoom, fit, actual
size, full screen, themes, and returning to the article. CFGB v0.4.0 supplies
the expanded viewer; v0.5.0 renders through Pele with live CSS theme colors.
JavaScript-disabled pages retain the diagram source.
