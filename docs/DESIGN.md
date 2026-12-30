# Design principles: Painpoint Atlas

`opportunity_radar/dashboard.py` generates the page as a single HTML file.

## Character

A research brief, not a dashboard. Readers understand the story before they see a score.

## Reading order

1. Conclusion: who has what problem.
2. Evidence: users' own words and the source.
3. Judgment: why it is or is not worth validating.
4. Scores and statistics, last, for checking.

The score is never the largest element.

The current page does not fully follow this. Totals and the score ranking come before the details, and scores inside cards come before the quote.

## Visual

| Token | Value | Use |
|---|---|---|
| `--ink` / `--text` | `#102a43` / `#0f172a` | Headings / body |
| `--muted` | `#475569` | Secondary text |
| `--surface` / `--line` | `#f8fafc` / `#dbeafe` | Background / dividers |
| `--primary` / `--blue` | `#1e40af` / `#3b82f6` | Links, current selection |
| `--amber` | `#d97706` | Needs attention |

- Body text is 17px / 1.75, for long reading in Chinese.
- Content is at most 1240px wide. Light theme only.
- Use the local font stack. The CSP blocks external fonts, images and scripts; do not loosen it for styling.

## Standards

1. Decision labels use words, not color alone.
2. Users' quotes and our analysis are visibly different at a glance.
3. A chart must help a comparison. Otherwise write a sentence.
4. Controls are at least 44px high with a 3px focus ring. Keep the skip link.
5. Support `prefers-reduced-motion`.
6. Check around the 820px and 560px breakpoints. Long titles and quotes must not break the layout.
7. When there is no data, explain why and what comes next.

## Avoid

Gradients (the ranking bars are an existing exception), glass effects, walls of large numbers, decorative icons, and green check marks that suggest guaranteed profit.
