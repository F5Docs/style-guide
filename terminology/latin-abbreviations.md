---
title: Latin abbreviations
category: terminology
aliases: [e.g., i.e., etc., Latin, abbreviations]
applies-to: [all F5 docs]
source-authority: F5 Technical Style Guide, F5 NGINX Style Guide
supersedes:
enforcement:
  vale:
    status: implemented
    rule: F5/LatinAbbreviations.yml
    notes: "Flags common Latin abbreviations (e.g., i.e., etc., vs.) and suggests plain-language replacements. Coverage depends on Vale scope configuration."
last-reviewed: 2026-12-29
---

# Latin abbreviations

## Guidance

Avoid Latin abbreviations. Spell out the English equivalent instead. Latin abbreviations are harder to translate, unfamiliar to global audiences, and easy to misuse.

## Examples

**Do:**
> For example, you can set up rate limiting, health monitors, and
> persistence profiles.

> In other words, the pool member is unavailable.

> Set up a virtual server, pool, and so on.

**Don't:**
> E.g., you can set up rate limiting, health monitors, and persistence
> profiles.

> I.e., the pool member is unavailable.

> Set up a virtual server, pool, etc.

## Required replacements

| Avoid | Use instead |
|-------|-------------|
| e.g. | for example |
| i.e. | in other words |
| etc. | and so on |
| vs.  | versus, or (recast the sentence) |
| via  | through, by way of |

## Exceptions

Security advisory articles and vulnerability release notes may retain Latin abbreviations where they appear in standards or CVE references.

## Related

- [Acronyms](acronyms.md)
- [Global audience](../voice-and-tone/global-audience.md)
- [Word list](word-list.md)

## See also

[Browse all guidelines](../TOC.md)
