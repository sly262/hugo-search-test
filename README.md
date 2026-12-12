# Feedback on Hugo's built-in client search (v0.172.0)

Migrating a bilingual theme from FlexSearch to `site.SearchClient` · December 11, 2026

## Summary

We replaced a FlexSearch setup (a `home.json` output format, a vendored library and a web worker) with Hugo's built-in search on a bilingual (English and Swahili) site that has blog posts, multipage documents and a long constitution split into chapters. It works, and it removes a lot of code. Stemming, phrase queries, prefix matching, field weights on arbitrary params and heading-level records all behave well.

A handful of behaviours needed workarounds or were surprising. Each is described below with how we saw it, a reproduction where we have one, and a suggestion. We tried to be exact about what we verified and what we only inferred. Update: v0.172.1 fixed several of these, and the last section of this document records what we re-tested.

## How this was tested

- **Real site:** Hugo v0.172.0 on a live theme, driven through the dev server. Search counts and rankings quoted as *site* come from here.
- **Standalone reproduction:** the same Hugo version building the example from the forum thread (hugo-forum-topic-58308), modified with extra pages. We read `_search/meta.json` and drove the generated client from Node and a simulated browser (jsdom). Items marked *sandbox* were reproduced this way.
- **Not covered:** a real browser outside the dev server, large sites, and Swahili stemming.

## What works well

- **Stemming:** `commission` and `commissions` both returned 200 results on our site; `commissioner` returned 15 (a different stem, as expected).
- **Phrase queries:** `"revenue collection"` returned 74 results against 88 unquoted.
- **Prefix matching:** `commis` returned 282 results.
- **Speed:** a repeat query took about 8 ms. The first query took about 219 ms on localhost, which includes fetching index chunks.
- **Field weights on any param:** a custom front matter param (`subTitle`) can be weighted, which let us rank multipage children that have no `title`.
- **Scoping:** `kind` and `path` with brace globs work well, for example `kind = '{page,section}'` and `path = '{/blog,/blog/**,/constitution,/constitution/**}'`.
- **Fragments:** heading-level records with anchors and breadcrumbs are useful for long documents.
- **API:** `createSearch()`, `init()` and `search()` are small and easy to wrap, and per-language clients mean the stemmer follows the site language.

## Issues and gaps

### 1. The snippet source changes with `fragments`, and we couldn't find this documented

The `snippet` in each record is fixed at build time. Which text it comes from depends on whether `fragments` is on (*sandbox*). Records in `meta.json` have the form `[anchor, localCrumbs, title, snippet]`.

| Page | `fragments = true` | `fragments = false` |
| --- | --- | --- |
| Body text and a `description` | start of body | `description` |
| Body text and a `summary` | start of body | `summary` |
| Body text, `description` and `summary` | start of body | `description` |
| Body text only | start of body | start of body |
| No body, `description` and `summary` | `description` | `description` |
| No body, `summary` only | `summary` | `summary` |
| Nothing | empty | empty |

With fragments on, the page's own record only holds the text before its first heading. A theme author who sets `summary` and finds it ignored has no way to tell why. **Suggestion:** document the rules, and ideally make the source configurable.

### 2. `groupByPage` counts and pages by index records, not by page

With fragments on, one page can produce many records. Grouping by page collapses them, but the counts and paging do not follow (*sandbox*). Setup: one page with an intro and six headings that all contain a word, plus one other page that contains it.

- Plain search returns `total = 8` and 8 results.
- With `groupByPage: true` and `limit: 10`, it returns 2 results, but `total` is still 8.
- With `limit: 3`, `offset: 0` the results are page A (2 hits) and page B. With `offset: 3` page A appears again (3 hits).

The result is an inflated "N results" count and duplicated pages across batches. Our workaround requests up to 500 records once, groups them, and pages in the browser. **Suggestion:** make `total`, `limit` and `offset` count pages when `groupByPage` is set.

### 3. Heading fragments compete on the `title` weight

With fragments on, a heading's text acts as its record's title and earns the `title` weight (*sandbox*). Our multipage children have no `title`, only `subTitle = "Financial Year 2013/2014"`. For the query `financial year 2013/2014`:

- With `title = 5` and `subTitle = 60`, a heading record outranked the children (score 2.29 against 2.09).
- Raising `subTitle` to 200 and then 1000 barely moved the children (2.12), so the score saturates.
- `title = 3` or lower put the children first. `title = 4` did not. `title = 2` with `subTitle = 5` lost again.
- `headings = 0` made no visible difference.

On the real site, with fragments off, `subTitle = 45` ranked both children first while 40 and 30 did not. The thresholds depend on the data, which makes tuning fragile. **Suggestion:** a separate weight for fragment headings, and a note on how weights combine.

### 4. A custom `[search.fields]` replaces the defaults

When we supplied `title`, `subTitle`, `tags`, `summary` and `content`, the generated `meta.json` listed only those plus `headings`. `description` and `keywords` disappeared (*sandbox*). Field names are also lowercased in the index (`subtitle`). This is easy to miss, because it silently removes `description` from ranking. **Suggestion:** state whether the map replaces or merges with the defaults, or merge by default.

### 5. Prefix matching runs against stems

On the real site, `commis` found 282 results, but `revenue collectio` found 0 while `revenue collection` found 88. Our reading is that the typed prefix is compared with stemmed terms, so a prefix longer than the stem (`collect`) matches nothing. That is an inference from the behaviour, not something we confirmed in the source. Our workaround retries with the last word trimmed (at most 3 characters) when there are no results. **Suggestion:** match the last term as an unstemmed prefix as well, which suits search-as-you-type.

### 6. Results carry no page metadata, and untitled pages have no title

A result looks like `{ id, pageId, url, pageUrl, anchor, hierarchy, pageCrumbs, localCrumbs, title, snippet, score }`. There is no date, image or other param. For a page with no `title`, `title` is `""` and `hierarchy` has no entry for the page itself (*site*). We build a small JSON side file in a template (title, date, image, explicit summary keyed by `RelPermalink`) and look results up in it. That recreates much of the old `home.json`. **Suggestion:** let config name extra fields or params to carry into results.

### 7. Snippets are fixed excerpts

The snippet is the first part of the text, cut with an ellipsis. It does not show where the query matched, and there is no highlight information. FlexSearch gave us a snippet around the match with the terms marked. **Suggestion:** match-aware snippets, or match offsets in the result so a theme can highlight.

### 8. Scoping cannot use front matter, and templates cannot see it

The `includes` and `excludes` matchers cover kind, path, environment and sites, not front matter params, so a per-page opt-out flag (we had `exclude_search`) has no equivalent. Templates also cannot read the search config: `site.Config` exposes only Privacy and Services (*sandbox*). A theme that builds its own side file therefore cannot mirror the configured scope. **Suggestion:** a param-based matcher, or expose the search config to templates.

### 9. No sort or recency option

In the client code we found only `limit`, `offset`, `groupByPage` and `filters`. We had a `bydate` option before and now have no equivalent.

## Feature requests

1. Carry configurable fields or params (date, image) into results.
2. Match-aware snippets or highlight offsets.
3. Page-level `total` and `offset` when using `groupByPage`.
4. Document the snippet source, and make it consistent or configurable across `fragments`.
5. A separate weight for fragment headings, and clearer rules on how field weights combine.
6. State or change the `fields` replace-versus-merge behaviour.
7. Param-based include and exclude, or a front matter opt-out.
8. A sort option or recency boost.
9. Unstemmed prefix matching on the final term.
10. Make the search config readable from templates.

## Not tested

- **Swahili:** we don't know whether a stemmer exists for it, so non-English behaviour on our second language is unverified.
- **Typo tolerance**, and repeated digits such as `88` against `8`.
- **Large sites:** index size, build time and first-query latency compared with building an index in the browser.
- **Running the client in a web worker.**

## Appendix: configuration used

```toml
[search]
  enable    = true
  fragments = true
  [search.fields]
    title = 3
    subTitle = 60
    tags = 3
    description = 2
    summary = 2
    content = 1
  [[search.includes]]
    kind = '{page,section}'
    path = '{/blog,/blog/**,/constitution,/constitution/**}'
```

To reproduce issue 1, create pages with the front matter combinations in the table, build with `fragments` on and then off, and read the fourth element of each record in `public/_search/meta.json`. To reproduce issue 2, create one page with six headings that each contain a word, one other page with the word, and call `search(word, { limit: 3, offset: 0, groupByPage: true })` followed by `offset: 3`.

## Update: re-tested on v0.172.1

Thank you for the quick fixes. We re-ran each reproduction above against v0.172.1 (standalone reproduction). The sections above describe v0.172.0.

**Fixed (verified)**

- **Issue 2, `groupByPage`:** `total` and paging now count pages. In the issue 2 setup (one page with six matching headings, four other pages), `total` is 5 pages, where v0.172.0 reported 11 records. `limit: 2` pages return the sets a and b, then c0 and c1, then c2, with no repeated page.
- **Issue 5, prefix matching:** `revenue collectio` and `collectio` each return 9 results (0 on v0.172.0), so our client-side retry is no longer needed.
- **Issue 1, snippet source in fragment mode:** a page with body text and a `description` now shows the description with fragments on, matching fragments off.
- **Issue 4, `headings`:** it is now an explicit default field. With a custom `[search.fields]` map it is no longer added implicitly (it was weight 3 on v0.172.0), so it has to be listed to stay indexed. This also explains why headings = 0 had no effect in issue 3 on v0.172.0: it was ignored. On v0.172.1 it is respected (omitted or 0 folds heading text into content at body weight), but it did not change the ranking in our reproduction.

**Still open**

- **Snippet and `summary`:** with body text and a `summary` but no `description`, fragments on still shows the start of the body, while fragments off shows the summary.
- **Issue 3, heading fragments:** with `title = 5` and `subTitle = 60` a heading record still outranked the `subTitle`-only pages (score 4.74 against 4.28), and `title = 3` was still needed. Moving `subTitle` from 10 to 200 changed the pages' score from 3.93 to 4.33, so the effect is small. The release notes mention field weight scaling and missing title handling. We saw no difference in this reproduction, and may not be exercising the case that fix targets.
- **Issue 6, untitled pages:** `title` is still `""`, and `hierarchy` still has no entry for the page itself.
- **Issue 4, replace versus merge:** a custom `[search.fields]` map still replaces the defaults (`keywords` is dropped).
- **Issues 6 to 9:** page metadata in results, match-aware snippets, front matter scoping and config visibility, and sorting are unchanged as far as we can tell.

## Follow-up: snippet order and a configurable source

Related to gohugoio/hugo#15744, where the planned documentation lists the snippet fallback for page records as description, then intro body, then summary.

### Snippet order differs from the planned order when `fragments` is off

On v0.172.1, a page with body text and a `summary` but no `description` shows the summary when `fragments = false`, and the start of the body when `fragments = true`. The planned order would give the body start in both modes, unless "intro body" means something narrower than we are reading.

Reproduction, one page:

```toml
+++
title = "Body and summary"
summary = "SUMMARY text"
+++
Real body text about giraffes.
```

With `[search] enable = true` and `fragments = false`, the fourth element of the record in `public/_search/meta.json` is `SUMMARY text`. With `fragments = true` it is `Real body text about giraffes.` The other combinations we tried (description with body, description or summary on a page with no body, body only) were consistent between the two modes.

### Proposal: make the snippet source configurable

Authors who write `summary` for list pages, or whose `description` exists only for SEO, cannot choose what a search result shows, and the outcome depends on `fragments`. A small setting would remove both problems:

```toml
[search]
  # The first non-empty source wins. The default keeps today's behaviour.
  snippet = ["description", "summary", "content"]
  snippetLength = 150
```

This is separate from match-aware snippets, which would still be useful on top of it. If the page metadata change (`SearchOptions.SetMeta`) lands, themes could also carry their own excerpt in `meta`, but a configurable default would still serve themes that don't.
