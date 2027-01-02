# Sébastien Palcoux — academic website

Published at https://sebastienpalcoux.github.io/ using GitHub Pages from the root of `main`.

This repository contains the deployable static website. Edit its readable HTML directly; shared styles and interactions live in `assets/style.css` and `assets/site.js`. No build step or runtime dependencies are required. Keep `.nojekyll` in place.

The main pages are Research, Publications, Teaching, Talks, and CV; the name in the header links home. Historical fusion-ring material is preserved at `/research/archive/`, and the detailed academic profile at `/cv/full/`.

Publications lists 47 works. The three sections are Published (15 journal articles at `/works/#published`), Preprints (10 arXiv preprints at `/works/#preprints`), and AI-assisted (22 Hexagon papers at `/works/#ai-assisted`). These include the 21 works submitted by Sébastien Palcoux and the joint paper submitted by Teo Banica. The Grothendieck-ring classification series covers ranks 2–8, with complete classifications through rank eight and a separate paper on noncommutative rings of rank seven. The links at the top of Publications provide direct access to all three sections and Errata. The homepage links the guiding question to [the WGT overview, v6](https://hexagonmath.org/2611.00233v6). A non-pointed simple integral modular fusion category would have rank at least 100 and dimension at least 108,909,360,000, or 352,800² if the dimension is a square. The rank bounds in odd dimension are 217 for squares and 219 for nonsquares. The overview also covers perfect categories, character arithmetic and decomposition, with detailed results in the [WGT repository](https://github.com/sebastienpalcoux/WGT-fusion-categories).

Within each of the first two sections, entries are ordered by displayed publication year (newest first), then by the original arXiv identifier. Hexagon papers follow the public submission list, newest first. Include coauthored papers submitted by others by original publication date. Lean-verified works use their registration dates. Citation downloads, metadata and the text CV follow the corresponding publication order.

Search, citation data in `assets/publications.json`, and the `publications.bib` download cover all 47 publications. `assets/ai-assisted.json` and `ai-assisted.bib` retain the 22-entry subset. The files `published.bib` and `preprints.bib` correspond to the other two sections. Published papers link to journal PDFs separately from their arXiv records. Store local journal PDFs in `papers/` using the arXiv identifier as the filename, for example `papers/1911.04516.pdf`. Keep the PDF in `pdf_url` synchronized with the links in Publications. Individual citations and existing `q`, `area`, and `status` links remain supported.

The former `/ai-assisted/` page redirects to the Publications subsection, preserving manuscript fragments. Existing `/works/#paper-hexagon-2611-00233` links now open the manuscript directly on Publications.

The independent classification website under `/grothendieck-ring-classification/` retains its own repository and publishing configuration. All course materials, historical resources, and regular publication records are retained.

The WGT overview, the seven rank classifications and the subfactor paper link to the cited Hexagon versions in Publications, the text CV and BibTeX. Their PDF and source links use the same identifiers. Other entries retain permanent record URLs. The date shown for each version follows the Hexagon version history or the UTC submission date for a reserved version. Refresh the version, date, page count, PDF and source links on revision. Use the main branch of the classification repository for the catalogues and verification packages.

