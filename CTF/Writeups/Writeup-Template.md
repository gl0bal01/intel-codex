---
title: "CTF Writeup Template"
description: "Copy-paste template for CTF writeups: header block, section order with per-section guidance, rating table, build appendix and a pre-publish checklist. The sample writeups in this folder follow it."
tags:
  - ctf-writeup
  - template
updated: 2026-12-01
---

# 📝 CTF Writeup: [Challenge Name]

> **How to use this template:** copy the file, replace every `[bracketed placeholder]`, delete the guidance blockquotes, keep the section order. Your own front matter needs `title`, `description`, `tags` (start with `ctf-writeup`, then the category and the technique) and `updated:`. H1 emoji by category: 🔐 crypto · 🌐 web · 💻 pwn · 🔧 reverse engineering · 🕵️ forensics. The samples in this folder follow the same structure, so any of them also works as a starting point.

**Challenge**: [Name]
**Category**: [Cryptography | Web Exploitation | Binary Exploitation | Reverse Engineering | Forensics | Misc]
**Points**: [N]
**Event**: [Event name, year]
**Team**: [Team name, or Solo]
**Author**: [Your handle]
**Date**: [YYYY-MM-DD you solved it]

## Table of Contents

1. [Challenge Summary](#-challenge-summary)
2. [Analysis](#-analysis)
3. [Solution Approach](#-solution-approach)
4. [Technical Details](#-technical-details)
5. [The Solution](#-the-solution)
6. [Flag](#-flag)
7. [Reflection](#-reflection)
8. [References](#-references)
9. [Alternative Approaches](#-alternative-approaches)
10. [Challenge Rating](#-challenge-rating)
11. [Appendix](#-appendix)
12. [Before You Publish](#-before-you-publish)

---

## 🎯 Challenge Summary

> **What goes here:** the two-line version a reader can act on, then the challenge text as the organizer wrote it, then an inventory of what you were given.

**TL;DR**: [The weakness and how you used it, in one or two sentences.]

### Challenge Description

```text
[Paste the challenge description verbatim, hints included.]
```

### Files & Services

- `[filename]` - [what it is: format, size if relevant]
- `[host:port or URL]` - [what the service does, how it's reached]

---

## 🔍 Analysis

> **What goes here:** the first commands you ran and what they told you. Paste real output (abridge long output and say so); mark anything from a GUI tool or a remote host as illustrative.

### Initial Reconnaissance

```bash
# [First-look commands, e.g. file + strings + checksec on a binary, exiftool on an image]
```

```text
[Real output.]
```

### Key Observations

1. **[Observation]**: [what the output showed and what it implies for the approach]
2. **[Observation]**: [as above]

---

## 💡 Solution Approach

> **What goes here:** the path from hypothesis to confirmation, step by step. Each step is what you assumed, the command you ran, what came back, and what you concluded. Keep the dead ends: they are the part readers learn most from.

**Step 1 - [Name the check or the hypothesis].**

```bash
# [Command]
```

```text
[Real output.]
```

[What it told you, and the next step it suggests.]

**Step 2 - [Next hypothesis].**

[As above. Continue until the approach is confirmed.]

---

## 🛠️ Technical Details

### Tools Used

- **Primary tools**: [the tools the solution depends on]
- **Secondary tools**: [confirmation or convenience tools]

### Key Technical Concepts

- **[Concept]**: [one-line definition, in the context of this challenge]
- **[Concept]**: [as above]

### [Algorithm, Vulnerability or Format]

[Explain the mechanism the solution relies on: the cipher's rule, the vulnerable query, the validation routine, the file-format detail.]

---

## 🎯 The Solution

> **What goes here:** the complete, runnable solver; its real output; and a manual check that the result is right.

### Final Exploit

`solve.py`:

```python
#!/usr/bin/env python3
"""[Challenge Name] solver: [one line on the approach]."""
import re
import sys


def solve(data):
    # [Step 1: what is done to the input and why]
    # [Step 2: ...]
    return ...  # [what is returned]


if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit(f"usage: {sys.argv[0]} [challenge file]")
    result = solve(open(sys.argv[1], "rb").read())
    print(result)
    flag = re.search(r"flag\{[^}]+\}", str(result))
    print(f"Flag: {flag.group() if flag else 'not found'}")
```

### Execution Output

```bash
python3 solve.py challenge.bin  # [your challenge file]
```

```text
[Real output of the run.]
```

### Manual Verification

```text
[The independent check: a second tool, the untouched original, a submission accepted.]
```

---

## 🏁 Flag

```text
flag{...}
```

---

## 💭 Reflection

> **What goes here:** what to try first next time, and what cost time. Name the turning point explicitly.

### What Went Well

- [Approach or tool that paid off immediately]

### Challenges Faced

- [What looked like a dead end, and why it was not]

### Learning Outcomes

- **[Transferable lesson]**: [how to recognise the same situation in another challenge]

---

## 🔗 References

### Documentation

- [Specification, manual or paper that explains the mechanism] - [what it clarified]

### Similar Challenges

- [Platform: challenge series that exercises the same technique]

### Further Reading

- [Deeper treatment: article, course, book]

### Related

- [[CTF_Challenge_Methodology|CTF Challenge Methodology]] - [The section that covers this category]
- [[CTF_Cheat_Sheets|CTF Cheat Sheets]] - [The snippet you used]
- [[Writeups-Index|Writeups Index]] - All sample writeups
- [[sop-legal-ethics|Legal & Ethics]] - Scope: challenge infrastructure only, within the event rules

---

## 🧠 Alternative Approaches

> **What goes here (optional):** other ways to the same flag, and why the one above was chosen.

### Method 2: [Name]

```text
[Command or approach, with its real result.]
```

[Why it also works, and when you would prefer it.]

---

## 📋 Challenge Rating

| Aspect | Rating (1-5) | Notes |
|--------|--------------|-------|
| Difficulty | ⭐ | [What a solver needs to know beforehand] |
| Fun Factor | ⭐ | [What made it satisfying or tedious] |
| Learning Value | ⭐ | [The skill it builds] |
| Realism | ⭐ | [How close it is to a real-world finding] |

**Overall**: ⭐ ([n]/5) - [One sentence for someone deciding whether to try it]

---

## 📚 Appendix

### How the Challenge Was Built

> **What goes here:** if you built or rebuilt the challenge, give the complete source and the exact build command so a reader can reproduce it (see the appendix of [[Sample_Crypto_Caesar_Writeup|the Caesar cipher writeup]]). If it was an organizer's challenge you cannot redistribute, say what you could reproduce locally and what stayed illustrative.

```python
# [Complete challenge source, or the rebuild script. Change the fence tag to the
# language it is written in (c, php, ...).]
```

```bash
# [Exact build or run command.]
```

### [Other Payloads / Detection Tools / Variants]

```text
[Material that supports the writeup without belonging in the main path.]
```

---

## ✅ Before You Publish

- [ ] Every output block is real; anything abridged or illustrative is marked
- [ ] The reasoning is explained, including the dead ends
- [ ] `solve.py` runs as pasted against the rebuilt challenge
- [ ] The flag is copied from the output, not retyped
- [ ] Screenshots, if any, sit next to the writeup and are embedded with relative paths
- [ ] The event's writeup policy and embargo are checked
- [ ] Front matter `updated:` and the footer `**Last Updated:**` carry today's date
- [ ] The writeup is listed in [[Writeups-Index|Writeups Index]] under its category
- [ ] `./tools/check-vault.sh` passes from the repository root

---

**Completion Time**: `[h hours m minutes]`
**Team Size**: `[n member(s)]`
**First Blood**: `[YES | NO]`
**Published**: `[YYYY-MM-DD]`

---

**Last Updated:** 2026-12-01
