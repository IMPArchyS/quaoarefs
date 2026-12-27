# QuaoaRefs

Personal reference notes, published as a static site. Replaces Notion. Built with MkDocs + Material for MkDocs, managed with `uv`.

## Commands

```
uv sync                             # install dependencies
uv run mkdocs serve --livereload    # local preview
uv run mkdocs build --strict        # check: must finish with no warnings
uv run mkdocs gh-deploy             # publish to GitHub Pages, only when the user asks
```

`build` writes to `site/`, which is not in `.gitignore`. Pass `-d <temp dir>` when only checking, and never commit `site/`.

Restart a running `serve` after changing dependencies.

## Rules

- The sidebar is generated from folders. Do not add a `nav:` block to `mkdocs.yml`.
- Every section folder has an `index.md`, so clicking the section opens a page.
- Do not invent note content. Empty pages are waiting for the user to port them from Notion.
- Prefer plain Markdown and existing Material features over new plugins, custom CSS or JavaScript.
- For visual, theme or theme dependency work, and for `mkdocs.yml` or `.nav.yml` upkeep, use the `docs-stylist` agent (`.claude/agents/docs-stylist.md`). It does not change pages or folders, only recommends it.
- Run the strict build after changing pages, links, navigation or config.

## More context

Read the file that matches the task:

- [agents/structure.md](agents/structure.md): folders, stack, how navigation works
- [agents/conventions.md](agents/conventions.md): adding and writing pages
- [agents/decisions.md](agents/decisions.md): why the project exists, choices made, future of the stack

If a change makes one of these files wrong, update it in the same change.
