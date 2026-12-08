# ✏️ Text Tools

Convert text between cases and get live character, word, and line counts as you type.

## What it does

Text Tools is two everyday utilities in one page. The first is a counter:
as you type or paste, it continuously shows how many characters (with and
without spaces), words, and lines your text contains — the numbers you
need for length limits, word counts, and quick sanity checks. The second
is a case converter: one click rewrites your text as UPPERCASE, lowercase,
Title Case, Sentence case, camelCase, or snake_case.

The camelCase and snake_case converters are built for code — they split
words intelligently, including breaking apart existing camelCase humps,
so converting a phrase like `MountFundDefense` to snake_case gives
`mount_fund_defense`, not a mangled string.

## Features

- **Live counts** that update on every keystroke:
  - Characters
  - Characters with spaces removed
  - Words
  - Lines
- **Six case conversions**, each one click:
  - `UPPERCASE`
  - `lowercase`
  - `Title Case` — capitalizes each word
  - `Sentence case` — capitalizes the first letter of each sentence,
    including after `.`, `!`, and `?`
  - `camelCase` — for variables and function names
  - `snake_case` — for constants, file names, and database columns
- **Smart word splitting** — camelCase and snake_case understand spaces,
  punctuation, underscores, and existing camelCase boundaries.
- **Separate output box** — your original text is never overwritten.
- **Use output as input** — chains conversions (for example, Title Case
  first, then snake_case) without copy-pasting.
- **Copy output** and **Clear** buttons.

## How to use

1. Type or paste your text into the **Your text** box. The four counters
   at the top update live as you type.
2. Click the case you want — **UPPERCASE**, **lowercase**, **Title Case**,
   **Sentence case**, **camelCase**, or **snake_case**.
3. Read the result in the **Converted output** box.
4. Click **Copy output** to take it with you, or **Use output as input**
   to run another conversion on the result.

## Example

Input:

```
mount fund defense
```

- **Title Case** → `Mount Fund Defense`
- **camelCase** → `mountFundDefense`
- **snake_case** → `mount_fund_defense`

And in the other direction, the input `MountFundDefense` converts to
snake_case as `mount_fund_defense`, because the converter recognizes the
capital-letter boundaries as word breaks.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/text-tools/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Counts and conversions are
plain string operations done locally; the case converters share a single
word-splitting routine that handles camel humps and non-alphanumeric
separators.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
