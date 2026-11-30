---
title: Noun clusters
category: grammar
aliases: [noun clusters, noun strings, compound nouns, stacked nouns]
applies-to: [all F5 docs]
source-authority: F5 Modern Voice, F5 Technical Style Guide
supersedes:
last-reviewed: 2026-04-03
---

# Noun clusters

## Guidance

Limit noun clusters to three words maximum. Longer strings of nouns used as modifiers are hard to read, hard to translate, and often ambiguous.

## Examples

**Do:**
> The location of the configuration file

> The setting for the data area of the field

**Don't:**
> The configuration file location setting

> The field data area setting

## Notes

A noun cluster is a string of nouns where all but the last act as modifiers. They're common in technical writing but quickly become hard to parse:

> BIG-IP system configuration file location setting

The reader has to work backwards to understand what's being modified. Break them up with prepositions:

> The location setting for the BIG-IP configuration file

Three words is the limit:
- Two words: "configuration file" (fine)
- Three words: "system configuration file" (acceptable)
- Four or more words: "system configuration file location" (rewrite)

This limit doesn't apply to product names. A product name like "F5 BIG-IP Container Ingress Services" is a fixed proper noun, not a string of independent nouns modifying each other, so there's nothing to break up with a preposition. Use the exact name from [F5 product names](../terminology/f5-product-names.md) regardless of its word count.

## Related

- [Sentence length](../voice-and-tone/sentence-length.md)
- [Global audience](../voice-and-tone/global-audience.md)
- [Reading level](../voice-and-tone/reading-level.md)

## See also

[Browse all guidelines](../TOC.md)