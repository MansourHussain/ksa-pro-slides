# ksa-pro-slides

A Claude skill for clear, story-driven presentations made for work and university audiences in Saudi Arabia.

## What it does

- Builds slides around one clear message, told as a story.
- Asks for the language (Arabic, English or both) and the identity (brand, colors, fonts) before designing, unless you already gave them.
- Uses simple, common words, while keeping correct technical and academic terms.
- Shows what the numbers mean, with clear and honest charts.
- Checks Arabic slides for direction, alignment, overlap and correct letters in every export format (PDF, PPTX and others).
- Uses the official Saudi riyal symbol from the Saudi Central Bank (SAMA), following SAMA's usage rules. The symbol files are included.
- Keeps a clean layout: page title, period, logo space and page number, mirrored for Arabic.
- Reviews the plan as the audience, the presenter and a neutral watcher before building.

## How to install

**Claude apps (claude.ai, desktop, mobile)**

1. On this page, click **Code**, then **Download ZIP**.
2. Upload the ZIP file where you manage your skills in Claude.

**Claude Code**

```bash
git clone https://github.com/MansourHussain/ksa-pro-slides ~/.claude/skills/ksa-pro-slides
```

## How to use

Ask Claude for any presentation, slide deck or speaker notes. The skill works on its own. You can also call it by name: `/ksa-pro-slides`.

## Files

| Path | What it is |
|---|---|
| `SKILL.md` | The rules Claude follows |
| `references/saudi-riyal-symbol.md` | SAMA usage rules for the riyal symbol and how to place it |
| `assets/` | Saudi riyal symbol in SVG (black, white and text color) |

## License

The skill text is released under the MIT License (see `LICENSE`).

The SVG files in `assets/` are a derivative of the open source Saudi Riyal Font by Emran Alhaddad (the glyph converted to SVG). Saudi Riyal Font © Emran Alhaddad - Used under SIL Open Font License 1.1 (see `assets/OFL-LICENSE.txt`). These SVG files stay under the OFL 1.1, not the MIT License. The symbol design is by the Saudi Central Bank (SAMA). Official guidelines: https://www.sama.gov.sa/en-US/Currency/SRS/Pages/Guideline.aspx
