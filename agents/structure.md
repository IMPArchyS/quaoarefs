# Structure

## Stack

| Part | Used for |
| --- | --- |
| Python 3.14 + `uv` | Environment and dependencies (`pyproject.toml`, `uv.lock`) |
| MkDocs 1.6 | Turns Markdown into the site |
| Material for MkDocs 9.7 | Theme, search, icons, light/dark mode |
| `mkdocs-awesome-nav` | Builds the sidebar from folders |

Custom CSS is one small file, `docs/assets/stylesheets/extra.css`. `overrides/` holds only custom icons, no templates. There is no JavaScript, CI or test suite.

## Layout

```
mkdocs.yml              site config: theme, plugins, Markdown extensions
docs/                   everything published
    .nav.yml            order of the top level
    index.md            home page
    assets/             logo, favicon, stylesheets/extra.css
    mkdocs/             single page: MkDocs commands and links
    programming/        one folder per language
        index.md
        cpp/            "C++" in the sidebar, set by its .nav.yml
        csharp/         "C#" in the sidebar, set by its .nav.yml
        rust/
overrides/              theme custom_dir, not published as files
    .icons/custom/      the user's own SVG icons, see conventions.md
AGENTS.md, CLAUDE.md    agent instructions (CLAUDE.md only imports AGENTS.md)
agents/                 agent context, not published
.claude/agents/         Claude Code subagents: docs-stylist (visuals, theme dependencies, site config)
```

## Navigation

- `awesome-nav` reads the folder tree. A `.nav.yml` is only needed to change a title or an order.
- `navigation.indexes` (in `mkdocs.yml`) makes a section with an `index.md` clickable. The arrow beside it folds the section.
- A folder containing only `index.md` appears as a plain link with no arrow. `docs/mkdocs/` uses this.
- `docs/.nav.yml` fixes the top-level order. Its last entry, `glob: "*"`, appends any new top-level folder. `ignore_no_matches` stops it warning when there is nothing to append.

The link lists inside `programming/index.md` and each language's `index.md` are written by hand and are not generated.
