---
name: notion
description: Read pages and databases from Notion and convert them to Obsidian Markdown files. Use when the user wants to import Notion content into Obsidian, analyze Notion page structure, migrate notes from Notion to Obsidian, or sync information between Notion and an Obsidian vault.
---

# Notion → Obsidian

Use the Notion API to read pages, databases, and blocks, then create Obsidian Markdown files from the content.

## Prerequisites

- A Notion integration token (from https://www.notion.so/my-integrations)
- The token must have access to the pages you want to read
- Store the token in an environment variable: `NOTION_TOKEN`

## Authentication

All requests require the `Authorization` and `Notion-Version` headers:

```bash
curl -s "https://api.notion.com/v1/pages/<PAGE_ID>" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

## Common operations

### List all accessible pages and databases

```bash
curl -s -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{"filter": {"value": "page", "property": "object"}}'
```

### Read a page's properties

```bash
curl -s "https://api.notion.com/v1/pages/<PAGE_ID>" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

### Read page content (blocks)

```bash
curl -s "https://api.notion.com/v1/blocks/<PAGE_ID>/children?page_size=100" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

### Query a database

```bash
curl -s -X POST "https://api.notion.com/v1/databases/<DATABASE_ID>/query" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Notion block → Markdown mapping

| Notion block type     | Markdown equivalent              |
|-----------------------|----------------------------------|
| `heading_1`           | `# Heading`                      |
| `heading_2`           | `## Heading`                     |
| `heading_3`           | `### Heading`                    |
| `paragraph`           | Plain text paragraph             |
| `bulleted_list_item`  | `- item`                         |
| `numbered_list_item`  | `1. item`                        |
| `to_do`               | `- [ ] task` / `- [x] task`      |
| `toggle`              | `> summary` (collapsed callout)  |
| `code`                | ` ```language\ncode\n``` `       |
| `quote`               | `> quote`                        |
| `divider`             | `---`                            |
| `callout`             | Obsidian callout `> [!type]`     |
| `image`               | `![[image.png]]` or `![](url)`   |
| `bookmark`            | `[title](url)`                   |
| `equation`            | `$$equation$$`                   |

## Rich text formatting

Notion rich text annotations map to Markdown inline formatting:

| Annotation  | Markdown    |
|-------------|-------------|
| `bold`      | `**text**`  |
| `italic`    | `*text*`    |
| `code`      | `` `text` ``|
| `strikethrough` | `~~text~~` |
| `underline` | `<u>text</u>` |
| link        | `[text](url)` |

## Workflow: import Notion page to Obsidian

1. **Discover pages** — search or list to find the page ID
2. **Fetch blocks** — retrieve all child blocks (paginate if `has_more: true`)
3. **Extract properties** — title, tags, dates from page properties
4. **Convert to Markdown** — map each block type to Markdown syntax
5. **Build frontmatter** — use page properties as YAML frontmatter
6. **Create Obsidian file** — write `.md` file to the vault using the obsidian-cli skill or directly

## Frontmatter from Notion properties

```yaml
---
title: "Page Title"
created: 2024-01-15
tags: [notion-import, topic]
notion_id: "abc123..."
notion_url: "https://notion.so/..."
---
```

## Pagination

When `has_more` is `true` in the response, fetch the next page using the `start_cursor`:

```bash
curl -s "https://api.notion.com/v1/blocks/<PAGE_ID>/children?start_cursor=<CURSOR>&page_size=100" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

## Nested blocks

Some blocks (toggles, bulleted items, numbered items, callouts) can have children. Check `has_children: true` and fetch `GET /v1/blocks/<BLOCK_ID>/children` recursively.

## Callout mapping to Obsidian

Notion callouts can map to [Obsidian callouts](https://help.obsidian.md/callouts):

| Notion icon | Obsidian callout type |
|-------------|----------------------|
| ℹ️           | `[!info]`            |
| ⚠️           | `[!warning]`         |
| ❗           | `[!important]`       |
| 💡           | `[!tip]`             |
| ✅           | `[!success]`         |

```markdown
> [!info]
> This is an informational callout imported from Notion.
```

## Error handling

| HTTP status | Meaning                              | Action                          |
|-------------|--------------------------------------|---------------------------------|
| 401         | Invalid or missing token             | Check `NOTION_TOKEN`            |
| 403         | Integration not connected to page    | Share page with integration     |
| 404         | Page not found                       | Verify page ID                  |
| 429         | Rate limited                         | Wait and retry with backoff     |

## References

- [BLOCK_TYPES.md](references/BLOCK_TYPES.md) — Complete catalog of Notion block types with API structure and Markdown mapping
- [EXAMPLES.md](references/EXAMPLES.md) — End-to-end examples: importing pages, querying databases, pagination, nested blocks, and image handling
