# Saudi riyal symbol: how to use it

Source: Saudi Central Bank (SAMA), Saudi Riyal Symbol Guidelines.
https://www.sama.gov.sa/en-US/Currency/SRS/Pages/Guideline.aspx

## Files in this skill

| File | Use it for |
|---|---|
| assets/saudi-riyal-symbol-black.svg | Light backgrounds (HTML, PowerPoint, PDF) |
| assets/saudi-riyal-symbol-white.svg | Dark backgrounds |
| assets/saudi-riyal-symbol-currentcolor.svg | HTML slides: inline it so it takes the color of the text around it |
| PNG | Tools that cannot take SVG (for example python-pptx): convert the SVG to PNG at the size you need, for example with cairosvg |

The glyph comes from the open source Saudi Riyal Font by Emran Alhaddad, released under the SIL Open Font License 1.1 (see assets/OFL-LICENSE.txt). It follows the official SAMA design. The symbol's aspect ratio is about 0.895 wide for 1 high.

Do not use the letters SAR, the old ر.س mark, a font glyph that may not render, or a look-alike icon in place of the symbol. Always use these files.

## SAMA usage rules

1. Position: put the symbol to the left of the number, in every language.
2. Height: the symbol is as tall as the text next to it (the height of the numbers).
3. Spacing: leave a space between the symbol and the number.
4. Direction: the symbol follows the direction of the text.
5. Clear space: inside a shape (badge, card, button), keep empty space around the symbol equal to one third of its height.
6. Contrast: the symbol must stand out clearly from the background.
7. Written values: with words like "million" or "billion", the symbol still goes to the left. Example: [symbol] 1.2 billion.
8. Negative values: the symbol goes to the left of the minus sign. Example: [symbol] -500.
9. Proportions: never stretch or squash the symbol.
10. Geometry: never redraw, rotate, slant or change the shape.

## How to place it

HTML slides (inline, sized to the numbers):

```html
<span class="sar">
  <svg viewBox="50 6 1124 1256" aria-label="Saudi riyal"><path fill="currentColor" d="...path from assets/saudi-riyal-symbol-currentcolor.svg..."/></svg>
</span>&nbsp;1,000
```

```css
.sar svg { height: 0.72em; width: auto; vertical-align: baseline; }
```

Set the height to match the cap height of the font in use (about 0.7em for most fonts). Check it visually against the numbers and adjust.

PowerPoint (python-pptx or manual): insert the SVG or PNG as a picture, set its height to the cap height of the number text (font size in points x about 0.7), lock the aspect ratio, place it left of the number with a gap of about one third of its height, and align its bottom with the text baseline. For many amounts, a small group (symbol picture + number text box) keeps them together.

Charts and tables: put the symbol in the axis title or column header ("Amount ([symbol] millions)") instead of repeating it on every value, unless each value stands alone.
