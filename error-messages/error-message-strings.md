---
title: Error message strings
category: error-messages
aliases: [error message variables, placeholders, concatenation, string formatting, %V, localization]
applies-to: [all F5 docs]
source-authority: F5 Technical Writing Style Guide
supersedes:
last-reviewed: 2026-05-12
---

# Error message strings

## Guidance

Write error messages as complete strings with placeholders, not as concatenated fragments. A placeholder sits inside a single string literal, so a translator sees the whole sentence at once and can reorder it as the target language requires. Concatenating a variable between separate string literals breaks the sentence into fragments that a translator sees in isolation, with no way to reorder them relative to each other. When a placeholder is the subject of the sentence, use a colon instead of a linking verb ("is," "are," "was"). The noun substituted for the placeholder may require different verb agreement in the target language, and neither human translators nor AI translation models can determine the correct form without knowing the substituted value. Enclose placeholder values in quotes when they represent a name or identifier.

## Examples

### Placeholder as subject
**Do:**
> `"zone_sync \"%V\": too small"`

**Don't:**
> `"zone_sync \"%V\" is too small"`

### Placeholder as object
**Do:**
> `"could not connect to \"%s\""`

> `"could not write to \"%s\""`

### Placeholder as attribute
**Do:**
> `"\"%s\": must be an integer"`

> `"limit_req zone \"%V\": no space left"`

### Multiple placeholders
**Do:**
> `"could not connect to \"%s\": %s"`

### Concatenation
**Don't:**
> `"could not connect to \"" + server_name + "\": " + error_message`

> `"upstream " + name + " not found"`

## Notes

### Use placeholders, not concatenation
Build error strings as a single complete string with placeholders, not by joining fragments at runtime. Both `%s` and a concatenated variable represent a value that's filled in later, but they aren't equivalent. `%s` lives inside one string literal, so the whole sentence stays together as a single translatable unit. Concatenation splits the sentence into separate string literals glued together at runtime, so each fragment gets translated in isolation with no visibility into the others.

- Don't: `"connection to \"" + server_name + "\" timed out"`
- Do: `"connection to \"%s\" timed out"`

In the Don't example, `"connection to \""` and `"\" timed out"` are two separate strings in the source code. A translator extracting strings for localization sees only those two fragments, not the complete sentence, and can't move `server_name`'s position or reorder the fragments around it. In the Do example, `"connection to \"%s\" timed out"` is one string; a translator sees the full sentence and can restructure it as needed, including moving the placeholder elsewhere in the sentence.

Once concatenation is in the codebase it is difficult to remove. Translators cannot reorder fragments to match target language word order.

### Placeholder position and sentence structure
The position of a placeholder in the sentence determines how to write the string.

**Placeholder as subject: use a colon, avoid linking verbs**

Don't use "is," "are," "was," or other linking verbs when a placeholder is the subject. The variable's grammatical gender, number, or case may differ across languages, making verb agreement impossible to guarantee. Use a colon after the placeholder instead:

- Don't: `"zone_sync \"%V\" is too small"`
- Do: `"zone_sync \"%V\": too small"`

The colon is language-neutral and sidesteps agreement entirely.

**Placeholder as object**

When the placeholder is the object of a verb or preposition, normal sentence structure works:

> `"could not connect to \"%s\""`

> `"could not write to \"%s\""`

**Placeholder as attribute or value**

When the placeholder identifies what has a problem, use a colon to separate the identifier from the description:

> `"\"%s\": must be an integer"`

> `"limit_req zone \"%V\": no space left"`

**Multiple placeholders**

When a string contains more than one placeholder, the first typically identifies the subject or context and the second provides detail:

> `"could not connect to \"%s\": %s"`

### Common placeholder formats

| Format | Represents |
|--------|------------|
| `%s` | String |
| `%d` | Integer |
| `%f` | Float |
| `%V` | NGINX variable-length string |
| `%i` | Integer (NGINX) |

Always document what each placeholder represents in the code comment or error catalog entry so translators and technical writers know what value will be substituted.

### Punctuation around placeholders
Enclose placeholder values in quotes when they represent a name or identifier:

> `"zone_sync \"%V\": too small"`

> `"could not connect to \"%s\": %s"`

## Related

- [Published error messages](published-error-messages.md)
- [Writing error messages](writing-error-messages.md)

## See also

[Browse all guidelines](../TOC.md)