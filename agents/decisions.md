# Decisions

## Why this project exists

Source: the user, December 2026.

- Notion updates kept changing features the user relied on, which made the workflow harder, more error-prone and less enjoyable.
- Most of the user's work does not need content in a database.
- MkDocs was already familiar and a good alternative.

So stability and plain files matter more here than features. Avoid changes that add upkeep or alter how writing works.

## Choices made

| Choice | Reason |
| --- | --- |
| Sidebar generated from folders | New languages appear without editing config |
| Sections open a page when clicked, and can still fold | Requested by the user |
| MkDocs section is one `index.md` | It is a single page, so folding only added a click |
| Icons use Material's shortcodes and `icon:` front matter, with custom SVGs in `overrides/.icons/custom/` | Requested by the user, like Notion's icons. One folder serves both uses, without a plugin |
| Code uses Tokyo Night (Light and Storm) through Material's CSS variables, with blocks 2px smaller than the default | Requested by the user. Storm, because the darker Night background almost matches the page. The `program` line in `rust/vscode.md` must fit without scrolling on desktop |
| `agents/` sits outside `docs/` | Keeps it off the published site |

## Future of the stack

Checked 27 December 2026.

- Material for MkDocs is in maintenance mode and reaches end of life on 5 May 2027. Built sites keep working. ([changelog](https://squidfunk.github.io/mkdocs-material/changelog/))
- MkDocs 2.0 removes plugins. Material requires `mkdocs<2`, so this project stays on 1.x.
- Zensical is the successor from the same team. It reads `mkdocs.yml` and [supports `awesome-nav`](https://zensical.org/compatibility/plugins/).
- A copy of this project built with Zensical 0.1.8 (beta) with no changes, and the sidebar links were all present. Its appearance was not checked.

## Recommendation, not yet decided by the user

Stay on Markdown files and MkDocs now, and move to Zensical before May 2027. Do not build a custom shadcn site unless the notes need interactive features a static site generator cannot provide.
