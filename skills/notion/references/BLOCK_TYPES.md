# Notion Block Types Reference

Complete catalog of Notion block types returned by the `GET /v1/blocks/{id}/children` endpoint, with their key fields and Markdown equivalents.

## Text blocks

### paragraph

```json
{
  "type": "paragraph",
  "paragraph": {
    "rich_text": [...],
    "color": "default"
  },
  "has_children": false
}
```

Markdown: Plain text paragraph. Render `rich_text` array inline.

---

### heading_1 / heading_2 / heading_3

```json
{
  "type": "heading_1",
  "heading_1": {
    "rich_text": [...],
    "color": "default",
    "is_toggleable": false
  },
  "has_children": false
}
```

Markdown: `# `, `## `, `### ` prefix followed by rendered `rich_text`.

---

### quote

```json
{
  "type": "quote",
  "quote": {
    "rich_text": [...],
    "color": "default"
  },
  "has_children": true
}
```

Markdown: `> ` prefix. Fetch children and indent each line with `> `.

---

### callout

```json
{
  "type": "callout",
  "callout": {
    "rich_text": [...],
    "icon": { "type": "emoji", "emoji": "💡" },
    "color": "yellow_background"
  },
  "has_children": true
}
```

Markdown (Obsidian callout):
```markdown
> [!tip]
> Content text here.
```

Icon → callout type mapping:

| Emoji | Obsidian type  |
|-------|----------------|
| ℹ️    | `[!info]`      |
| 💡    | `[!tip]`       |
| ⚠️    | `[!warning]`   |
| ❗    | `[!important]` |
| ✅    | `[!success]`   |
| ❌    | `[!failure]`   |
| 🔥    | `[!danger]`    |
| 📝    | `[!note]`      |
| ❓    | `[!question]`  |

---

## List blocks

### bulleted_list_item

```json
{
  "type": "bulleted_list_item",
  "bulleted_list_item": {
    "rich_text": [...],
    "color": "default"
  },
  "has_children": true
}
```

Markdown: `- item`. Children are indented with 2 or 4 spaces.

---

### numbered_list_item

```json
{
  "type": "numbered_list_item",
  "numbered_list_item": {
    "rich_text": [...],
    "color": "default"
  },
  "has_children": true
}
```

Markdown: `1. item` (use sequential numbers when rendering multiple items).

---

### to_do

```json
{
  "type": "to_do",
  "to_do": {
    "rich_text": [...],
    "checked": false,
    "color": "default"
  },
  "has_children": false
}
```

Markdown: `- [ ] item` or `- [x] item` when `checked: true`.

---

### toggle

```json
{
  "type": "toggle",
  "toggle": {
    "rich_text": [...]
  },
  "has_children": true
}
```

Markdown: Render as a details/summary block or Obsidian callout. Children must be fetched separately.

```markdown
> [!note]- Toggle title
> Hidden content here.
```

---

## Code and media blocks

### code

```json
{
  "type": "code",
  "code": {
    "rich_text": [...],
    "language": "python",
    "caption": [...]
  },
  "has_children": false
}
```

Markdown:
````markdown
```python
# code content
```
````

Supported languages include: `abap`, `arduino`, `bash`, `basic`, `c`, `clojure`, `coffeescript`, `c++`, `c#`, `css`, `dart`, `diff`, `docker`, `elixir`, `elm`, `erlang`, `flow`, `fortran`, `f#`, `gherkin`, `glsl`, `go`, `graphql`, `groovy`, `haskell`, `html`, `java`, `javascript`, `json`, `julia`, `kotlin`, `latex`, `less`, `lisp`, `livescript`, `lua`, `makefile`, `markdown`, `markup`, `matlab`, `mermaid`, `nix`, `objective-c`, `ocaml`, `pascal`, `perl`, `php`, `plain text`, `powershell`, `prolog`, `protobuf`, `python`, `r`, `reason`, `ruby`, `rust`, `scala`, `scss`, `shell`, `sql`, `swift`, `typescript`, `vb.net`, `verilog`, `vhdl`, `visual basic`, `webassembly`, `xml`, `yaml`, `java/c/c++/c#`.

---

### equation

```json
{
  "type": "equation",
  "equation": {
    "expression": "E = mc^2"
  },
  "has_children": false
}
```

Markdown: `$$E = mc^2$$` (block equation).

---

### image

```json
{
  "type": "image",
  "image": {
    "type": "external",
    "external": { "url": "https://example.com/image.png" },
    "caption": [...]
  },
  "has_children": false
}
```

For `type: "file"`, use `image.file.url` (expires after 1 hour — download and embed locally).

Markdown: `![caption](url)` or `![[filename.png]]` if downloaded locally.

---

### video

```json
{
  "type": "video",
  "video": {
    "type": "external",
    "external": { "url": "https://youtube.com/..." }
  },
  "has_children": false
}
```

Markdown: `[Video](url)` or embed with iframe in HTML-capable renderers.

---

### file / pdf

```json
{
  "type": "file",
  "file": {
    "type": "external",
    "external": { "url": "https://example.com/doc.pdf" },
    "caption": [...]
  },
  "has_children": false
}
```

Markdown: `[caption](url)`.

---

### bookmark

```json
{
  "type": "bookmark",
  "bookmark": {
    "url": "https://example.com",
    "caption": [...]
  },
  "has_children": false
}
```

Markdown: `[caption or url](url)`.

---

### embed

```json
{
  "type": "embed",
  "embed": {
    "url": "https://example.com/embed"
  },
  "has_children": false
}
```

Markdown: `[Embedded content](url)`.

---

## Layout blocks

### divider

```json
{
  "type": "divider",
  "divider": {},
  "has_children": false
}
```

Markdown: `---`

---

### column_list / column

```json
{
  "type": "column_list",
  "column_list": {},
  "has_children": true
}
```

Columns have children of type `column`, which each have their own children (the actual content). Render columns sequentially in Markdown (columns are not natively supported).

---

### table

```json
{
  "type": "table",
  "table": {
    "table_width": 3,
    "has_column_header": true,
    "has_row_header": false
  },
  "has_children": true
}
```

Children are `table_row` blocks:

```json
{
  "type": "table_row",
  "table_row": {
    "cells": [[...rich_text...], [...], [...]]
  }
}
```

Markdown:
```markdown
| Col A | Col B | Col C |
|-------|-------|-------|
| val 1 | val 2 | val 3 |
```

---

### table_of_contents

```json
{
  "type": "table_of_contents",
  "table_of_contents": { "color": "default" },
  "has_children": false
}
```

Markdown: Omit (Obsidian generates TOC automatically) or use `[[_TOC_]]`.

---

## Database blocks

### child_database

```json
{
  "type": "child_database",
  "child_database": { "title": "My Database" },
  "has_children": false
}
```

Use the block's `id` as the `DATABASE_ID` to query with `POST /v1/databases/{id}/query`.

---

### child_page

```json
{
  "type": "child_page",
  "child_page": { "title": "Sub Page" },
  "has_children": false
}
```

Markdown: `[[Sub Page]]` (wikilink). Recurse into this page to import its content.

---

## Inline rich_text object

All text blocks use `rich_text` arrays. Each element:

```json
{
  "type": "text",
  "text": {
    "content": "Hello world",
    "link": null
  },
  "annotations": {
    "bold": false,
    "italic": false,
    "strikethrough": false,
    "underline": false,
    "code": false,
    "color": "default"
  },
  "plain_text": "Hello world",
  "href": null
}
```

Apply annotations as inline Markdown:

| Annotation      | Wrap with        |
|-----------------|------------------|
| `bold`          | `**` ... `**`    |
| `italic`        | `*` ... `*`      |
| `strikethrough` | `~~` ... `~~`    |
| `code`          | `` ` `` ... `` ` `` |
| `underline`     | `<u>` ... `</u>` |
| link (`href`)   | `[text](href)`   |

Multiple annotations can be combined: bold + italic → `***text***`.
