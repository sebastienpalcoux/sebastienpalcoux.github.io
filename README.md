# Sébastien Palcoux — academic website

Published at https://sebastienpalcoux.github.io/ using GitHub Pages from the root of `main`.

This repository contains the deployable static website. Edit its readable HTML directly; shared styles and interactions live in `assets/style.css` and `assets/site.js`. No build step or runtime dependencies are required. Keep `.nojekyll` in place.

The main pages are Research, Publications, Teaching, Talks, and CV; the name in the header links home. Historical fusion-ring material is preserved at `/research/archive/`, and the detailed academic profile at `/cv/full/`.

Publications lists 45 works. The three sections are Published (15 journal articles at `/works/#published`), Preprints (10 arXiv preprints at `/works/#preprints`), and AI-assisted (20 Hexagon papers at `/works/#ai-assisted`). These include the 19 works submitted by Sébastien Palcoux and the joint paper submitted by Teo Banica. The Grothendieck-ring classification series covers ranks 2–8, with complete classifications through rank seven, partial results in rank eight and a separate paper on noncommutative rings of rank seven. The links at the top of Publications provide direct access to all three sections and Errata. The homepage connects the WGT overview’s dimension bound of 216,000² and rank bounds of 78, 79, 217 and 219 to the guiding question. The overview also covers dimension bounds, perfect-category classification, character arithmetic and decomposition, with links to the detailed results in the WGT repository.

Within each of the first two sections, entries are ordered by displayed publication year (newest first), then by the original arXiv identifier. Hexagon papers follow the public submission list, newest first. Include coauthored papers submitted by others by original publication date. Lean-verified works use their registration dates. Citation downloads, metadata and the text CV follow the corresponding publication order.

Search, citation data in `assets/publications.json`, and the `publications.bib` download cover all 45 publications. `assets/ai-assisted.json` and `ai-assisted.bib` retain the 20-entry subset. The files `published.bib` and `preprints.bib` correspond to the other two sections. Published papers link to journal PDFs separately from their arXiv records. Store local journal PDFs in `papers/` using the arXiv identifier as the filename, for example `papers/1911.04516.pdf`. Keep the PDF in `pdf_url` synchronized with the links in Publications. Individual citations and existing `q`, `area`, and `status` links remain supported.

The former `/ai-assisted/` page redirects to the Publications subsection, preserving manuscript fragments. Existing `/works/#paper-hexagon-2611-00233` links now open the manuscript directly on Publications.

The independent classification website under `/grothendieck-ring-classification/` retains its own repository and publishing configuration. All course materials, historical resources, and regular publication records are retained.

Use permanent Hexagon record URLs without version suffixes in links and citations. Use the date marked Current in the Hexagon version history for each displayed version. Refresh the version, date, page count, PDF and source links on revision. Use the main branch of the classification repository for the catalogues and verification packages.

