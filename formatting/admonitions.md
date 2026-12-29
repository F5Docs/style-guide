---
title: Admonitions
category: formatting
aliases: [admonitions, notes, warnings, cautions, tips, important]
applies-to: [all F5 docs]
source-authority: F5 Technical Style Guide, F5 NGINX Style Guide, ASD-STE100
supersedes:
last-reviewed: 2026-12-15
---

# Admonitions

## Guidance

Use admonitions sparingly. Every note or warning you add trains readers to skip them. Reserve each type for its specific purpose and don't use them as a catch-all for extra information.

## Admonition types

The table below lists each type from least to most severe.

| Type | When to use |
|------|-------------|
| Note | Supplementary information the user might find helpful but could skip |
| Tip | An optional shortcut or best practice |
| Important | Information the user must know to avoid an unexpected result, such as a feature deprecation notice |
| Caution | Risk of downtime or service interruption (less severe than Warning) |
| Warning | Risk of data loss or sustained service outage |

## Warning and Caution structure

Start Warning and Caution text with the command or the triggering condition, not with the risk. State what to do, or what to watch for, first, then explain the consequence. A reader who only reads the first sentence should still know what action to take.

- Do: Use reload, not restart, to apply configuration changes. Restarting the service drops all active connections.
- Don't: Restarting the service drops all active connections. Use reload instead to apply configuration changes without downtime.

If a Warning or Caution uses a vertical list, put "Do not" in each item that needs it instead of stating it once before the list. See [Lists](lists.md).

## Examples

**Do:**
> **Note:** BIG-IP Next Central Manager manages BIG-IP Next instances
> only. It does not manage classic BIG-IP devices.

> **Important:** <FEATURE_NAME> is deprecated. F5 will remove it in a
> future release. Migrate to `<REPLACEMENT_FEATURE>` before you
> upgrade.

> **Warning:** Use reload, not restart, to apply configuration
> changes. Restarting the service drops all active connections.

**Don't:**
> **Note:** This is a very important step that you should not skip
> because it is required for the configuration to work correctly.

> **Warning:** This feature is deprecated. F5 will remove it in a
> future release. (Overstates the risk. A deprecation notice belongs
> in an Important call-out, not a Warning; see Notes below.)

> **Warning:** Restarting the service drops all active connections.
> Use reload instead to apply configuration changes without downtime.
> (Leads with the risk instead of the command; see Warning and
> Caution structure above.)

## Notes

Use only these five types: Note, Tip, Important, Caution, Warning. Do not use Notice or Attention except in hardware documentation.

Caution is less severe than Warning:
- Caution: risk of damage, downtime, or service interruption
- Warning: risk of data loss or sustained outage, or hazard to personnel

Use Important, not Warning, for feature deprecation notices. A deprecation notice tells the user what to expect; it isn't a risk of data loss or outage.

If you find yourself adding a Note to every procedure, consider whether that information belongs in the main content instead.

Do not use admonitions as a substitute for clear writing. If the information is important enough to call out, consider whether it should be part of the main text.

## Related

- [Bold](bold.md)
- [Lists](lists.md)
- [Step formatting](../procedures/step-formatting.md)

## See also

[Browse all guidelines](../TOC.md)
