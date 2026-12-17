# Apolonio Ordaz Engineering Portfolio: design notes

The site is a sheet of tan engineering paper. Every project reads like a solved homework problem.

## Files
- `style.css`: base styles. All colors live in `:root` at the top.
- `case-study.css`: shared project page pieces (`.cs-*`).
- `paper.css`: the paper, ink boxes, hand lettering and sheet layout. Loads last, so it wins.
- `fonts/`: Barlow (body), Barlow Semi Condensed (headlines), Patrick Hand (labels). Self-hosted.

## Colors
| Token | Value | Use |
|---|---|---|
| `--bg` | #e8ecd7 | paper |
| `--panel` | #f3f5e8 | cards, menus |
| `--fg` | #23261f | ink, text |
| `--rule` | #1f7a4d | margin lines, main button, active filter |
| `--cat-design` | #a8430f | Design & build |
| `--cat-analysis` | #5b3fb5 | Analysis |
| `--cat-fluids` | #0a6780 | Fluids & heat |

## Rules
- Hand lettering is for short labels only. Headlines and paragraphs stay in Barlow so they are easy to skim.
- The hand-drawn ink box (`--ink-box`) marks three things: the Figure, the Answer, and the profile strip. Do not box everything.
- Text sits on plain paper or a solid card, never on a photo.
- Charts use a white background with dark text.
- Team projects list the team size, not names.

## Adding a project
1. Copy `Projects/two-stage-gearbox.html`. Keep the `.cs-sheet` order: Figure, Problem statement, Knowns, Solution, Answer.
2. Add a card to `.feature-list` in `index.html` with `data-category="design"`, `"analysis"` or `"fluids"` so the filters pick it up.
3. Add the link to the Work menu, mobile menu and footer on every page.
4. After changing CSS or JS, raise the `?v=` number on every page that links it.

On the homepage, card 1 is the large tile and card 4 is the wide tile.
