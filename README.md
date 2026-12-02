# Mathematical Typesetting System

A pure-CSS Obsidian theme crafted for mathematical and technical notes — warm archival paper in Light mode, calm charcoal ink in Dark mode, classic serif typography, booktabs tables, and margin-noted theorem environments.

![Mathematical Typesetting System — Light Mode](assets/preview-light.png)

![Mathematical Typesetting System — Dark Mode](assets/preview-dark.png)

## Features

- **Textbook Typography:** Serif prose (`Baskerville` / `Iowan Old Style` / `Palatino` / `Georgia`) paired with clean UI sans-serif, optically calibrated inline math, generous display-equation breathing room, and an intentional H1–H6 hierarchy.
- **Warm Light & Dark Palettes:** Archival cream paper (`Light`) and low-glare warm charcoal (`Dark`), with balanced slate accents and print-ready `@media print` paper overrides.
- **Margin-Noted Mathematical Callouts:** Write standard Obsidian callouts — no plugins or JavaScript required:
  - **Margin statements:** `definition`, `theorem`, `lemma`, `corollary`, `proposition`, `axiom`, `conjecture`, `formula`, `notation`
  - **Inline remarks:** `remark`
  - **Collapsible disclosures with flush-right QED (`□`):** `proof`, `answer`, `solution`
  - **Reading sources:** `source`
- **Booktabs Tables:** Centered tables with clean top, header, and bottom rules and tabular numerals.
- **Responsive & Mobile-Safe:** Margin callouts stack cleanly on phones, narrow split panes, and iPadOS, with generous touch targets on collapsible disclosures.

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

### From Obsidian Community Themes
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Mathematical Typesetting System** and click **Install and use**.

### Manual Installation
1. Download `theme.css` and `manifest.json` from this repository.
2. Place them in `<your-vault>/.obsidian/themes/Mathematical Typesetting System/`.
3. Select **Mathematical Typesetting System** under **Settings → Appearance → Themes**.

## Building from Source

Requires Python 3 (zero external dependencies):

```bash
python3 scripts/build.py
python3 scripts/build.py --check
```

## License

MIT © 2026 koltensaccount
