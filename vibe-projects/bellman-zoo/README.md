# Bellman Zoo

A catalogue of Bellman functions, one page per entry.

- `index.html`: the introduction and the numbered list of entries, each a title and a one-line description.
- `<slug>/index.html`: one page per entry. Its sections, in this order: Bellman function (the formula or definition, and its representation as a supremum or infimum when there is one), Main inequality, Domain, Boundary condition (or Obstacle), Theorem, Source. A section the entry has nothing for is left out. The Theorem section says either "The existence of B implies the inequality" or, only when a cited source proves it, "The inequality is equivalent to the existence of such a B". The pages give no proofs. Every formula is checked against the cited source.
  - Every section heading is numbered: `<h2 class="zoo-h">1. Bellman function</h2>`, `<h2 class="zoo-h">2. Main inequality</h2>` and so on, that is, the number, a full stop, a space and the section name. The numbers count the sections the page actually has, 1, 2, 3, … with no gaps: an entry without a Domain section has 1. Bellman function, 2. Main inequality, 3. Boundary condition, 4. Theorem, 5. Source. Any further section with its own heading, such as Remarks, is numbered in the same sequence, in its place on the page. A note inside a section (`<p class="zoo-note">`) is not a heading and has no number.
- `zoo.css`: the styles of these pages, loaded after `css/site.css`.
- `mathjax-config.js`: the MathJax settings. The entry pages load MathJax 4 from jsDelivr. Formulas are TeX between `\(` and `\)` (inline) or `\[` and `\]` (displayed); inside them, write `<`, `>` and `&` as `&lt;`, `&gt;` and `&amp;`. On narrow screens a long displayed formula breaks into several lines; keep side conditions such as "for 0 ≤ λ ≤ 1" in the text rather than in the formula.

## Adding an entry

1. Copy an entry folder to `vibe-projects/bellman-zoo/<slug>/`. Replace the title in `<title>` and `<h1>`, the `Entry N` line, and the text between them and the footer, and number the section headings as described above. Leave the header and the footer as they are.
2. Add one line to the list in `index.html`: the title, linked to the new page, and a short description.
3. From the repository root, run `python3 tools/site.py nav`.
