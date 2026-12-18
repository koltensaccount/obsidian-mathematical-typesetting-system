# Mathematical Typesetting System

Mathematical Typesetting System is a pure-CSS Obsidian theme for mathematical and technical notes. It uses cream paper in Light mode, warm charcoal in Dark mode, serif body typography, booktabs tables, and margin-noted theorem callouts.

![Mathematical Typesetting System in Light mode](assets/preview-light.png)

![Mathematical Typesetting System in Dark mode](assets/preview-dark.png)

## What the theme includes

- **Textbook typography.** Body text uses `Baskerville`, `Iowan Old Style`, `Palatino`, or `Georgia`, paired with a sans-serif interface font, scaled inline math, padded display equations, and distinct styles for headings H1 through H6.
- **Light, Dark, and print palettes.** Light mode uses cream paper, Dark mode uses low-glare warm charcoal, both modes use slate accents, and `@media print` overrides prepare notes for paper printing.
- **Margin-noted mathematical callouts.** Write standard Obsidian callouts without plugins or JavaScript:
  - Use `definition`, `theorem`, `lemma`, `corollary`, `proposition`, `axiom`, `conjecture`, `formula`, and `notation` for margin-labeled statements.
  - Use `remark` for inline remarks.
  - Use `proof`, `answer`, and `solution` for collapsible disclosures with a flush-right `□` QED symbol.
  - Use `source` for reading sources.
- **Booktabs tables.** Tables center on the page with top, header, and bottom rules and tabular numerals.
- **Mobile and split-pane layout.** Margin callouts stack vertically on phones, narrow split panes, and iPadOS, and collapsible disclosures use large touch targets.

## Example Markdown

```markdown
# Groups and Subgroups

## Basic Definitions

> [!definition] Group
> A **group** is a set $G$ equipped with a binary operation $\cdot : G \times G \to G$ such that:
> 1. $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ for all $a, b, c \in G$,
> 2. there exists $e \in G$ with $e \cdot a = a \cdot e = a$,
> 3. for each $a \in G$ there exists $a^{-1} \in G$ with $a \cdot a^{-1} = a^{-1} \cdot a = e$.

> [!theorem] Lagrange's Theorem
> If $G$ is a finite group and $H \le G$, then $|H|$ divides $|G|$.

> [!proof]- Proof
> The left cosets $gH$ ($g \in G$) partition $G$, and each coset has size $|H|$. Hence $|G| = [G : H] \cdot |H|$, so $|H|$ divides $|G|$.

> [!remark] Remark
> The converse of Lagrange's Theorem is false in general: $A_4$ has order $12$ but no subgroup of order $6$.
```

## Installation

### From Obsidian Community themes

1. Open Settings, go to Appearance, then Themes, and select Manage.
2. Search for Mathematical Typesetting System and click Install and use.

### Manual installation

1. Download `theme.css` and `manifest.json` from this repository.
2. Place both files in `<your-vault>/.obsidian/themes/Mathematical Typesetting System/`.
3. Open Settings, go to Appearance, then Themes, and select Mathematical Typesetting System.

## Building from source

Building requires Python 3 with no external dependencies:

```bash
python3 scripts/build.py
python3 scripts/build.py --check
```

## License

MIT © 2026 koltensaccount
