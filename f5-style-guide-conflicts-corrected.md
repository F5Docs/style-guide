# F5 Technical Writing Style Guide: rules that conflict

Source: `F5Docs/style-guide` working tree as of 2026-11-30. Items were verified line by line against the current files. Item 4 is a correction: the conflict described in the previous version of this file no longer exists in the current working tree.

## Summary

| # | Topic | Files | Type |
|---|---|---|---|
| 1 | Range punctuation | `formatting/hyphens.md`, `formatting/numbers.md` | Two files disagree |
| 2 | Acronyms in both tables | `terminology/acronyms.md` | One file disagrees with itself |
| 3 | Sign in vs log in | `terminology/login-vs-log-in.md`, `error-messages/writing-error-messages.md` | Example breaks a rule |
| 4 | Possessive with a product name | `terminology/f5-product-names.md` | No longer valid — see correction note |
| 5 | Colon after a verb | `punctuation/colons.md`, `formatting/lists.md` | Example breaks a rule |
| 6 | Placeholder format | `templates/installation-guide/guide-installation-guide.md` | One file disagrees with itself |
| 7 | Period on the last list item | `formatting/lists.md` | One file disagrees with itself |
| 8 | Inline cross-references | `procedures/cross-references.md` | Scope not defined (already raised) |

Items 1 to 3 and 5 to 8 are rules that a writer can't follow at the same time. Item 4 was a confirmed conflict at an earlier commit; it no longer applies. Item 8 has already been raised with F5.
The "Unclear scope" section lists weaker items where a narrow reading could resolve the conflict.

## Confirmed conflicts

### 1. Range punctuation: en dash or hyphen

- `formatting/hyphens.md:57`: "Use an en dash (–) not a hyphen for ranges in titles and tables when available."
- `formatting/numbers.md:58`: "Use a hyphen for ranges in titles and tables: 10-15."

Both rules cover the same context (ranges in titles and tables). "When available" could make the hyphen a
fallback, but `numbers.md` gives the hyphen with no condition.

**Ask:** Which mark is correct for ranges in titles and tables?

### 2. UI, VPN, and VLAN are in both acronym tables

- `terminology/acronyms.md:111`, `:115`, `:116`: UI, VLAN, and VPN are in "Common acronyms you don't need to spell out".
- `terminology/acronyms.md:213`, `:216`, `:219`: the same three are in "Common acronyms you do need to spell out".

`acronyms.md:15` and `:50` require a spell-out on first use, with no exception for the first table.

**Ask:** Remove these three acronyms from one of the two tables.

### 3. "Sign in" in an error-message example

- `terminology/login-vs-log-in.md:15`: "F5 uses "log in/log out" not "sign in/sign out.""
- `error-messages/writing-error-messages.md:34` (also `:86`): "Sign in again and reapply your changes."

`login-vs-log-in.md:31` lists "Sign in to…" as a Don't. The error-message topic uses it as a Do.

**Ask:** Change the example to "Log in again", or add an exception for error messages.

### 4. Possessive with a product name

**Correction: this conflict no longer exists in the current file.**

The previous version of this document cited `terminology/f5-product-names.md:66` as a Do example reading
"The BIG-IP system's configuration is backed up automatically." That example is not in the current file.
The possessives section shows only Don't examples. The rule at `f5-product-names.md:31` ("Never use
possessive constructions with product names") is consistent with `punctuation/possessives.md:15` ("Don't
use possessive constructions with F5 product names or trademarks"). There is no contradiction in the
current files.

The previous version also contained two additional errors:

- The possessives rule was cited as being at line 22 of `f5-product-names.md`. It is at line 31.
- The possessives guideline was cited as `grammar/possessives.md`. That file does not exist. The correct
  path is `punctuation/possessives.md`.

**No action needed.**

### 5. Colon after a verb in a list intro

- `punctuation/colons.md:36`: "Don't use a colon after a verb or preposition."
- `formatting/lists.md:25` (a Do example): "Before you begin, verify that you have:". `lists.md:45` says to end every list intro with a colon.

`grammar/parallel-structure.md:20` repeats the same pattern as a Do example. `colons.md:23` shows a form
that follows both rules: "have the following:".

**Ask:** Change the examples in `lists.md` and `parallel-structure.md` to end with a noun ("the following:"), or
add an exception for list intros to `colons.md`.

### 6. Installation-guide placeholder format

- `templates/installation-guide/guide-installation-guide.md:189`: "Use a consistent placeholder format: `YOUR_DATA_PLANE_KEY_HERE`, not `<KEY>` or `$KEY`."
- `templates/installation-guide/guide-installation-guide.md:270`: "Use `<ALL_CAPS_PLACEHOLDERS>`… for example `<YOUR_API_KEY_HERE>`."

The same guide gives two formats. `formatting/placeholders.md:15` and `:63` agree with line 270 (angle brackets).

**Ask:** Change line 189 (and line 66, which uses bare `ALL_CAPS_PLACEHOLDERS`) to match `placeholders.md`.

### 7. Period on the last list item

- `formatting/lists.md:47`: "Put a period at the end of an item only when the item is a complete sentence. Don't add a period to a sentence fragment."
- `formatting/lists.md:49`: "Put a period at the end of the last item in the list."

When the last item is a fragment, the two rules give different answers. The Do example at `lists.md:26-28`
ends on the fragment "Network access to the management interface" with no period, so it follows line 47 and
breaks line 49.

**Ask:** Say which rule wins when the last item is a fragment.

### 8. Inline cross-references (already raised with F5)

- `procedures/cross-references.md:20` (a Do example): "For installation steps, see [Install NGINX Plus](link)".
- `procedures/cross-references.md:44`: "Do not include individual cross-references within topics in TechComm content."

The guide doesn't define "TechComm". The term appears only in `cross-references.md:44`, `ui-terms.md:30`,
and `videos.md:37`. A writer can't tell if line 44 applies to their content.

**Ask:** Define "TechComm content", or say which content types line 44 covers.

## Unclear scope (weaker)

For these items the text does exist, but a narrow reading or an exception in a different file can resolve the conflict.
Each one would still be easier to follow with a fix.

| Topic | Side A | Side B | Why it's weak |
|---|---|---|---|
| Bold links | `formatting/italics.md:31`: "Hyperlinks should be bold, not italicized." | `accessibility/link-text.md:37`: "Do not bold hyperlinks." | `link-text.md:7` says it supersedes the bold rule. `italics.md` was not updated. |
| "failed" in error strings | `error-messages/writing-error-messages.md:103`: "failed (use "could not" instead)" | `error-messages/error-message-strings.md:28`: `"connection to \"%s\" failed"` | The strings file can cover source-code strings and not user-facing text, but neither file states its scope. `:34` also uses "invalid", which `:101` bans. |
| Conditional steps | `grammar/conditional-sentences.md:15`: "state the condition first…" | `procedures/step-formatting.md:15`: "Start each step with an imperative verb." | `conditional-sentences.md:39` extends the condition-first rule to procedures but does not resolve the tension with the imperative-verb rule. `step-formatting.md` doesn't mention the exception at all. |
| File names | `formatting/code-blocks.md:80`: "File names: bold when the user interacts with them in a procedure" | `formatting/bold.md:42`: file paths and literal strings "use inline code, not bold." | "File name" and "file path" can be read as different things, but `code-blocks.md:79` puts the bold rule under "File path conventions". |
| "Configure" in headings | `formatting/headings.md:35`: task-heading examples include "Configure" | `terminology/word-list.md:26`: "configure \| set up" | `configure-vs-set-up.md:15` and `:31` allow "configure" for multi-step procedures. |
| `showAsCards` | `templates/landing-page/guide-landing-page.md:125`: "Include on every card-section…" | `guide-landing-page.md:188`: "Do not set `showAsCards`… on these sections" | Line 188 is a specific exception, but "every" in line 125 is wrong as written. |
| Getting-started part headings | `templates/getting-started/template-getting-started.md:89`: "use a noun phrase… for example: "Configure {product}"" | `guide-getting-started.md:297`: "Use bare infinitive verb phrases for task headings" | The template calls its example a noun phrase, but the example is a verb phrase. |
| Concept template headings | `grammar/parallel-structure.md:45`: "Headings in a series — all should follow the same pattern" | `templates/concept/template-concept.md:21` `## What is {concept name}` next to `:55` "Use cases" and `:81` "References" | The guide doesn't define "a series". Fixed template section names may not count as one. |

## Not included

- **Acronym spell-out vs the noun-cluster cap** (`terminology/acronyms.md:15` vs `voice-and-tone/noun-clusters.md:15`).
  A writer can follow both rules by recasting the phrase with a preposition. The Help Center overlay
  already records this resolution, and we have already raised it with F5.
