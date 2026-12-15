# Metadata reference

This page lists every front matter metadata key used across F5 documentation, its purpose, and whether it's required. It's a consolidated reference. The `guide-<type>.md` file for each content type explains which of these keys are relevant to that type and how to fill them in.

Each repository has its own set of required metadata fields. Check the documentation for the specific product repository to confirm which fields are required there and which are optional. The table below reflects the general schema used across F5 doc repositories.

Keys prefixed with `f5-` are defined in-house to provide metadata or features not covered by Hugo. Keys without the prefix are Hugo's own front matter keys.

## Front matter formatting

Metadata must be valid YAML. Quote a value with single (`'`) or double (`"`) quotes when:

- The string contains special characters, such as `:`, `#`, `{}`, `[]`, `,`, `&`, `*`, `!`, `%`, `@`, `|`, `>`. Example: `title: "Coffee: The beautiful drink"`
- The string starts with a reserved YAML character, such as `-`, `?`, `:`, `#`, or `@`. Example: `title: "- My title starts with a dash"`
- A numeric- or boolean-looking value must be treated as text. Examples: `version: "123"`, `enabled: "true"`
- The value is an empty string. Example: `title: ""`
- The value has leading or trailing spaces. Example: `title: " My spacious title "`

## General metadata keys

| Key | Value(s) | Purpose | Required | Notes |
|---|---|---|---|---|
| `title` | string | Descriptive | Required | The document's main heading (H1); is used to generate the meta-title for the doc. |
| `linkTitle` | string | Descriptive | Optional | Substitutes a shorter form of the title in sidebar navigation and breadcrumbs. Recommended if your title is over 45 characters. Do not shorten titles of landing pages or release notes. |
| `description` | string | Descriptive | Required | Two to three sentences, used for search, SEO, content indexing, and by AI assistants generating answers that cite the page. Cover what the reader will do or learn, why it matters, and any scope limits. Doesn't appear in the rendered document. |
| `f5-keywords` | comma-separated strings | Descriptive | Required | Terms a reader might type to find this page: product names, feature names, CLI commands, file paths, common misspellings or alternative phrasings. |
| `f5-product` | string | Descriptive | Required | Identifies the related product. Can take more than one value as a YAML list. Use an approved product name (first-mention form, see [F5 product names](../terminology/f5-product-names.md)).  Use `Miscellaneous` only for documents that don't relate to any F5 product (for example, OSS attributions or website backend docs). |
| `f5-content-type` | string: `concept`, `tech-specs`, `how-to`, `reference`, `tutorial`, `release-notes`, `installation-guide`, `landing-page`, `redoc`, `redirect` | Descriptive | Required | Defines the content archetype. Use the value that matches the template: getting-started and installation guides use `tutorial`. `landing-page` pages also require `f5-landing-page: true`. `redirect` pages have no content: they exist only to create a navigation entry that redirects elsewhere. |
| `weight` | integer | Structural | Required | Determines ordering in site navigation. |
| `toc` | `true`/`false` | Structural | Optional (default `false`) | Controls visibility of the in-doc table of contents. Only set this for long documents that cannot be split and complex multi-step processes. |
| `f5-review-priority` | string: `high`, `medium`, `low` | Administrative | Optional (default `medium`) | Sets the review cadence: `high` = 12 weeks, `medium` = 24 weeks, `low` = 48 weeks. The catalog stores this as weeks. |
| `f5-docs` | `DOCS-nnn` | Administrative | Automatic | Internal documentation ID (`DOCS-1`, `DOCS-2`, and so on, no zero padding) assigned by the Watchdocs catalog script in a pull request. Don't add, edit, or invent it, and leave it out of new files. |
| `f5-files` | array of paths | Administrative | Required (include-only key) | Used only in include files, to list every location where the include is reused. The Watchdocs catalog script keeps it up to date from the `include` shortcodes. An include should be used in at least two places. If it's used in only one, inline the content instead. |
| `f5-resource` | string (URL) | Administrative | Optional | Link to the source of an artifact used in the doc (for example, a diagramming tool file), so others can update it later. |
| `url` | string (URL path) | Structural | Required for index pages | Defines a custom URL path for the page. Leaf pages derive their URL path implicitly from their file path and don't need this key; index pages (`_index.md`) do. Example: `url: /nginx-app-protect-waf/v5/admin-guide/` |
| `canonical` | string (URL path) | Structural | Optional | The URL path of the authoritative version of this content. Only set this if the page is substantively similar to another page that should be the authoritative version. If you are unsure, set `canonical: TODO` rather than guessing: resolving it is expected to happen during PR review.  |
| `cascade` | array | Structural | Optional | Hugo feature for applying metadata to child pages, for example EOL banners. |
| `draft` | `true`/`false` | Administrative | Optional | Controls whether the page is published. |
| `headless` | `true`/`false` | Structural | Optional | Indicates the page shouldn't appear in site navigation. |
| `sidebar` | `true`/`false` | Structural | Optional | Hides the side navigation on this page. Only set for high-visibility marketing-centric pages like the ADSP category pages. |
| `hidden` | `true`/`false` | Structural | Optional | Removes the page from sidebar navigation. Only set for client specific content that is not confidential. Confidential content also needs to be password protected. |
| `noindex` | `true`/`false` | Structural | Optional | Prevents search engines from indexing the page. Only set for client specific content that is not confidential or for embedded files that should not show up as standalone pages (e.g. API embeds or code snippets). |
| `layout` / `type` | string | Structural | Optional | Defines which Hugo template/layout to use, for example for EOL banners (`nms-eos-list`, `acm-eos`). |
| `f5-personas` | array of strings | Descriptive | Required | User personas the content is for. Accepted values: `devops`, `netops`, `secops`, `support`. List every persona that applies. |


## Catalog

The Watchdocs catalog script syncs these keys with the documentation catalog: `title`, `description`, `f5-product`, `f5-content-type`, `f5-review-priority`, `f5-keywords`, `f5-personas`, `f5-docs`, and `f5-files`. It also records each page's code URL, public URL, and last content change from the repository. The script opens a pull request with the metadata it adds or changes, such as `f5-docs` IDs and approved product names in place of aliases.

## Why canonical matters

A canonical URL is the version of a page that search engines choose to index and rank. When duplicate or near-duplicate content exists at more than one URL, search engines pick one canonical version. The `canonical` front matter key tells search engines which URL is authoritative for a given piece of content.

Canonical values matter because they:

- Keep duplicate pages out of search results and avoid keyword cannibalization, where multiple pages compete for the same search terms.
- Consolidate link equity on the authoritative page, even when external links point to a different version.
- Simplify analytics: attribute traffic and conversions to one URL instead of several duplicate URLs.
- Reduce wasted crawl budget on large sites.

Set a self-referencing `canonical` value on every page, even when no duplicate exists. This practice removes ambiguity and makes search engine indexing more predictable.

For deeper background, see Semrush's [Canonical URLs guide](https://www.semrush.com/blog/canonical-url-guide/).

## Example

```yaml
---
title: Technical Specifications
description: >
  This page covers the technical specifications for the F5 NGINX Instance Manager.
  Use this page to verify hardware requirements, confirm platform compatibility, and look up
  performance limits and networking requirements before deployment.
  These specifications apply to NGINX Instance Manager 3.x running on supported platforms.
canonical: /nginx-instance-manager/tech-specs/
f5-content-type: tech-specs
f5-keywords: "NIM, technical specifications, system requirements, performance limits, compatibility, networking, ports, protocols, supported platforms"
f5-personas: ["devops", "netops"]
f5-product: F5 NGINX Instance Manager
f5-review-priority: high
toc: true
weight: 100
---
```
