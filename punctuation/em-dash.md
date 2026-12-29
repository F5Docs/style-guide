---
title: Em dash
category: punctuation
aliases: [—, em-dash, dash]
applies-to: [all F5 docs]
source-authority: F5 NGINX Style Guide
supersedes:
enforcement:
  vale:
    status: implemented
    rule: F5/NoEmDash.yml
    notes: "Flags em dashes (—) in prose. Does not enforce in code blocks."
last-reviewed: 2026-12-29
---

# Em dash

## Guidance

Avoid em dashes in technical documentation. They don't translate well for global audiences and machine translation engines. Use a comma, period, colon, or parentheses instead. Em dashes are permitted in brand and marketing content where a conversational tone is the goal.

## Examples

**Do:**
> The system restarts automatically — this takes about 30 seconds.
> → The system restarts automatically. This takes about 30 seconds.

> Use the reload command — not restart — to apply configuration changes.
> → Use the reload command (not restart) to apply configuration changes.

**Don't:**
> The process completes — then the system logs the result.

## Notes

Don't use two hyphens (`--`) as a stand-in for an em dash. Some publishing systems render `--` as an em dash, which produces the exact character this guideline avoids; it doesn't solve the translation or readability problem, it just hides it in the source file. Use a comma, period, colon, parentheses, or semicolon instead, the same as you would for an em dash.

## Related

- [Global audience](../voice-and-tone/global-audience.md)
- [Hyphens](../formatting/hyphens.md)
- [Numbers](../formatting/numbers.md)

## See also

[Browse all guidelines](../TOC.md)
