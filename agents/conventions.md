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

## Available Markdown

Enabled in `mkdocs.yml`: admonitions, collapsible details, content tabs, task lists, tables, definition lists, captions, Mermaid diagrams, emoji and icons, inline code highlighting, snippets.
