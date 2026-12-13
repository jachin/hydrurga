# Hugo-Primer upstream review

Reviewed [`qqpann/hugo-primer`](https://github.com/qqpann/hugo-primer) through [`cc0117e`](https://github.com/qqpann/hugo-primer/commit/cc0117edbb279310cfbfdda3b9e420941f73d131), against Hydrurga `6853a9b`. The [review range](https://github.com/qqpann/hugo-primer/compare/0df6b67...cc0117e) starts at the shared ancestor `0df6b67` and contains 53 commits, including merges. Decisions below cover the changes by feature rather than by individual commit. The merge records upstream as a parent while keeping Hydrurga's tree plus the approved adaptations below.

| Upstream change | Hydrurga decision |
| --- | --- |
| Configurable copyright and footer credits ([#23](https://github.com/qqpann/hugo-primer/pull/23)) | Already reads the site's `copyright`. Keep the Hydrurga footer and attribution; do not add upstream's credit toggle. |
| Ruby annotation shortcode ([#29](https://github.com/qqpann/hugo-primer/pull/29)) | Adopt the `rb`/`rt` shortcode and document it. Skip upstream's demo image. |
| Page URL deprecation ([#31](https://github.com/qqpann/hugo-primer/pull/31), [#32](https://github.com/qqpann/hugo-primer/pull/32), `a015ab2`) | Already uses `.Permalink` for pages. Retain `.URL` for paginator and menu entries, where it is the applicable field. |
| Sidebar table of contents ([#34](https://github.com/qqpann/hugo-primer/pull/34), [#45](https://github.com/qqpann/hugo-primer/pull/45)) | Skip the old HTML rewrite and sidebar option because Hydrurga removed the sidebar. A per-post, inline TOC would be a separate feature. |
| MathJax toggle and default ([#35](https://github.com/qqpann/hugo-primer/pull/35)) | Skip upstream's default-on MathJax 2 CDN script. If math rendering is needed, add it as an opt-in feature using current Hugo rendering support. |
| Demo site, screenshots, sample config, and contribution templates ([#37](https://github.com/qqpann/hugo-primer/pull/37) and follow-ups) | Skip the Primer-specific demo, screenshots, sharing settings, and GitHub templates. Keep the fork's examples and docs. |
| Favicon documentation and base-path URLs ([#41](https://github.com/qqpann/hugo-primer/pull/41), [#49](https://github.com/qqpann/hugo-primer/pull/49)) | Already documents and uses `static/favicon/` with base-path-aware `relURL` links. Keep the fork's icon names. |
| Active nav item and child menu URL ([#42](https://github.com/qqpann/hugo-primer/pull/42), [#43](https://github.com/qqpann/hugo-primer/pull/43)) | Adopt active-link highlighting for URL-based entries while preserving Hugo's matching for page-bound entries. Mark the current link with `aria-current`. The child-menu fix does not apply to Hydrurga's flat menu. |
| Custom CSS ([#44](https://github.com/qqpann/hugo-primer/pull/44)) | Adapt to an optional Hugo asset (`assets/custom_style.css`) so sites that don't customize styles make no extra request. |
| Page parameter documentation ([#45](https://github.com/qqpann/hugo-primer/pull/45)) | Document the date and keywords settings still relevant to this fork. Don't copy options for the removed sidebar or for math rendering. |
| Upstream author's homepage and upstream README links (`70e05fe`, `811aa40`, and doc follow-ups) | Keep the fork's README and metadata; the replacement homepage could not be verified during review. |
