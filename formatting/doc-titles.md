---
title: Doc titles
category: formatting
aliases: [title, page title, doc title, SEO title, meta title]
applies-to: [all F5 docs]
source-authority: Screaming Frog Page Title Guide, F5 NGINX Style Guide
supersedes:
last-reviewed: 2026-04-16
---

# Doc titles

## Guidance

Write doc titles that are descriptive, unique, and concise. Target 30-60 characters. Never exceed 70 characters. Titles longer than 60 characters may be truncated in search results. In general, don't include product names in titles. The product name belongs in the doc description and is already visible in the breadcrumb path. Getting started guides are an exception. See [Product names](#product-names) for details.

## Examples

**Do:**
> Install on bare metal

> Configure rate limiting

> Set up a health monitor

**Don't:**
> Install NGINX Instance Manager on bare metal

> Configure rate limiting in NGINX Plus

> How to set up a health monitor for BIG-IP

## Notes

### Length
Target 30-60 characters. Google truncates titles at around 580 pixels, which is approximately 60 characters. Titles up to 70 characters are acceptable when necessary, but anything beyond 70 risks truncation in search results. Front-load the most important words. If truncation occurs, the most relevant part of the title still appears.

If your title is over 45 characters, create a short version of the title for the sidebar and breadcrumbs using `linkTitle` front matter.

### Product names
Don't include product names in titles, with the exception of "Get started with {product or feature name}". The product name appears in the breadcrumb path, keywords and should be covered in the doc description. Including the product name in the title uses up valuable characters and pushes the descriptive content further right where it may be truncated.

### Uniqueness
Every doc title must be unique. Duplicate titles make it harder for users and search engines to distinguish between pages.

### Duplicate content
A unique title doesn't prevent duplicate-content problems on its own. Every page has a canonical URL that tells search engines which page should rank, and the site points each page at itself by default. Set the `canonical` front matter key only when another doc set has a page that should rank instead. See the [metadata reference](../templates/metadata-reference.md) for how to fill in `canonical` and other front matter keys.

### Format
Use sentence case. Start with the most important word: typically an imperative verb for tasks, or a noun for concepts and reference topics.

- Tasks: "Install on bare metal," "Configure rate limiting"
- Concepts: "Rate limiting overview," "Health monitor types"
- Reference: "API endpoints," "Configuration parameters"

## Related

- [Capitalization](../formatting/capitalization.md)
- [F5 product names](../terminology/f5-product-names.md)
- [Headings](headings.md)
- [Metadata reference](../templates/metadata-reference.md)

## See also

[Browse all guidelines](../TOC.md)
