---
# yaml-language-server: $schema=../../language.schema.json
name: Unilingua
tagline: Write it once in English-like syntax; run it in seven languages and get the same answer — including the same error.
description: >-
  Unilingua is an English-like language with a Python reference interpreter
  and translators to Python, JavaScript, TypeScript, Java, Rust, C and C++.
  Every target must agree: same output, and when a program is wrong, an error
  everywhere instead of a plausible wrong answer somewhere. So `true == 1`
  is false and `true + 1` is an error even in the Python output, `10 / 4` is
  2.5 even in the C output, and the JavaScript target refuses integers past
  2^53-1 instead of rounding them. 102 conformance programs and 692
  cross-target checks enforce the agreement. Source-available under SDUC
  (not OSI open source).
tags: [transpiled, beginner-friendly, experimental]
by:
  name: Jesse
  github: unaveragetech
links:
  website: https://pypi.org/project/unilingua/
  github: https://github.com/unaveragetech/unilingua
highlight: python
sample: |
  for each s in scores
---

## Install

```bash
pip install unilingua
```

## A taste

```text
name = "Ada"
scores: array[int] = [90, 75, 100]
total = 0
for each s in scores
    total += s
print name + " total=" + total + " avg=" + (total / LENGTH OF scores)
```

The same program translates to Python, JavaScript, TypeScript, Java, Rust,
C and C++, and every version prints the same thing — including when the
program is wrong, in which case every version errors.

## Honest limits

No inheritance, a small builtin set (no sort/round/string methods, no input
builtin), no BigInt route yet, and the license is SDUC source-available,
not OSI open source. Version 0.6.1 is on PyPI.
