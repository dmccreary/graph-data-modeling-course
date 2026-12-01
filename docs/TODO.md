# Zensical migration TODO

Flagged during the MkDocs -> Zensical migration (2026-12-01). Nothing below
was fabricated; these are genuine pre-existing gaps left for the author to
resolve. This file is auto-excluded from the built site via `exclude_docs`
(`**/TODO.md`).

## No `cover.png` exists

The cover page (`docs/index.md`) has no image file literally named
`cover.png` anywhere in the repo, so `bk-check-social-cover` will report an
error on the `og:image` basename check even after this migration. The page
now points `image:` frontmatter at the existing `img/banner.png` (already
displayed inline on the homepage) so social shares at least carry a real,
working image -- but to pass the house check, generate or rename a real
`img/cover.png` and update `docs/index.md`'s `image:` frontmatter to match.

## `docs/chapters-v1/` is a full orphaned legacy draft

`docs/chapters-v1/` contains an earlier, differently-structured draft of all
26 chapters (different numbering/titles than the current `docs/chapters/`).
It is not linked from anywhere and not in `nav:`, so both MkDocs and
Zensical build it to `site/chapters-v1/...` as reachable-by-direct-URL-only
orphan pages -- unchanged behavior from before this migration. Left as-is
rather than guessing whether to delete it, add it to nav, or exclude it from
the build; that's a content decision for the author.

## `docs/learning-graph/book-metrics.md` and `chapter-metrics.md`

Auto-generated authoring reports, not linked from any page and not in
`nav:`. Unlike the stale `chapter-metrics.md` found in another repo during
the fleet rollout, these are *not* stale (chapter numbers/titles match the
current `docs/chapters/` structure), so they were left exactly as found
(neither added to nav nor excluded from the build) rather than assuming they
were meant to be reader-facing.
