# Conventions

These describe what the existing pages do.

## Adding a language

```
docs/programming/csharp/
    index.md     # "# C#", opens when C# is clicked
    linq.md      # appears under C#
    .nav.yml     # title: "C#"
```

- Folder and file names are lowercase, without `#` or `+`: `csharp`, `cpp`.
- `.nav.yml` is needed only when the folder name does not give the right title.
- Add the language to the link list in `docs/programming/index.md`, and its pages to its own `index.md`.

## Pages

- Start with front matter that hides the footer, then one `#` heading. The heading is the page's sidebar title.

    ```
    ---
    hide:
        - footer
    ---

    # Title
    ```

- Link to other pages by relative `.md` path, so the strict build can check them.
- Describe commands as `` `command` - what it does ``, separated by blank lines or as a list.
- Give code blocks a language.
- Indent YAML with 4 spaces.

## Icons

| Where | Bundled icon | Custom icon |
| --- | --- | --- |
| Heading or line of text | `## :material-rocket-launch: Setup` | `## :custom-my-tool: Setup` |
| Page icon in the sidebar (front matter) | `icon: material/rocket-launch` | `icon: custom/my-tool` |

- Icons are optional. Add them only when the user asks.
- Find bundled names with the [icon search](https://squidfunk.github.io/mkdocs-material/reference/icons-emojis/#search). In text, `/` in a name becomes `-`.
- The page icon shows only in the sidebar. To show it beside the page title too, also put the shortcode in the `#` heading.
- For a section, set `icon:` in its `index.md`.
- Icons do not change a heading's anchor, and are left out of the table of contents, browser tab and search.
- A misspelled shortcode shows as plain text without a build warning. A misspelled `icon:` stops the build.

To add a custom icon, save it as `overrides/.icons/custom/my-tool.svg` (lowercase, hyphens), then restart `serve`. The SVG needs:

- a `viewBox`
- no fixed colors, so it follows the text color. For outline icons, `fill="none" stroke="currentColor"` on the `<svg>` tag. Fixed colors work but stay the same in light and dark mode.
- no `<style>` block or `id`s, because the SVG is copied into the page and they can affect other icons.

## Heading colors

Add a class in braces at the end of any heading: `## :material-rocket-launch: Setup { .blue }`. With a custom anchor: `## Setup { #my-id .blue }`.

- Colors: `gray`, `brown`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink`, `red`, `primary`, `secondary`. The last two follow `primary` and `accent` in `mkdocs.yml`.
- An icon in the heading takes the same color. The anchor, table of contents, browser tab and search do not change.
- Colors are optional. Add them only when the user asks.
- A misspelled color is ignored without a warning.
- The values are in `docs/assets/stylesheets/extra.css`, one set for light and one for dark.

## Available Markdown

Enabled in `mkdocs.yml`: admonitions, collapsible details, content tabs, task lists, tables, definition lists, captions, Mermaid diagrams, emoji and icons, inline code highlighting, snippets.
