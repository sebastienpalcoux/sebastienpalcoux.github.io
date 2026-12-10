# Sébastien Palcoux — academic website

Published at https://sebastienpalcoux.github.io/ using GitHub Pages from the root of `main`.

This repository contains the deployable static website. Edit its readable HTML directly; shared styles and interactions live in `assets/style.css` and `assets/site.js`. No build step or runtime dependencies are required. Keep `.nojekyll` in place.

The main pages are Research, Publications, Teaching, Talks, and CV; the name in the header links home. Historical fusion-ring material is preserved at `/research/archive/`, and the detailed academic profile at `/cv/full/`.

Publications contains all 37 records: 25 journal articles and arXiv preprints, followed by the twelve Hexagon manuscripts in the open AI-assisted publications subsection at `/works/#ai-assisted`. Links at the top of Publications and the homepage open this subsection. The twelve Hexagon entries include the rank-seven noncommutative classification, the fixed-field Robin paper, the permutation-algebras paper, the ranks 2–6 classification series, the Hamburger-moments paper, the kissing-number bound, the eight-page WGT overview, and the classification overview. The homepage connects the WGT overview's rank bounds 45 / 217 / 219 to the guiding question. The overview also covers dimension bounds, perfect-category classification, character arithmetic and decomposition, with links to the detailed results in the WGT repository.

Within the regular bibliography, entries are ordered by displayed publication year (newest first), then by the original arXiv identifier. Hexagon works are ordered by their original identifiers, newest first; later revisions do not change this order. Lean-verified works use their registration dates. Citation downloads, metadata and the text CV follow the corresponding publication order.

Search, citation data in `assets/publications.json`, and the `publications.bib` download cover all 37 publications. `assets/ai-assisted.json` and `ai-assisted.bib` retain the twelve-entry subset. Individual citations and existing `q`, `area`, and `status` links remain supported.

The former `/ai-assisted/` page redirects to the Publications subsection, preserving manuscript fragments. Existing `/works/#paper-hexagon-2611-00233` links now open the manuscript directly on Publications.

The independent classification website under `/grothendieck-ring-classification/` retains its own repository and publishing configuration. All course materials, historical resources, and regular publication records are retained.

Use permanent Hexagon record URLs without version suffixes in links and citations. The publication year and main-branch manuscript and verification links keep the entries independent of individual releases.

