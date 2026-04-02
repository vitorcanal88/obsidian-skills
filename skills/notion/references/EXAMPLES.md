# Notion → Obsidian Examples

End-to-end examples of fetching Notion content and converting it to Obsidian Markdown files.

---

## Example 1: Import a Notion page

### 1. Search for pages

```bash
curl -s -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{"query": "Project Notes", "filter": {"value": "page", "property": "object"}}'
```

**Sample response (truncated):**

```json
{
  "results": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "object": "page",
      "properties": {
        "title": {
          "title": [{ "plain_text": "Project Notes" }]
        }
      },
      "url": "https://notion.so/Project-Notes-a1b2c3d4e5f67890abcdef1234567890"
    }
  ]
}
```

---

### 2. Read page properties

```bash
curl -s "https://api.notion.com/v1/pages/a1b2c3d4-e5f6-7890-abcd-ef1234567890" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

**Sample response (truncated):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "created_time": "2024-03-15T10:00:00.000Z",
  "last_edited_time": "2024-03-20T14:30:00.000Z",
  "properties": {
    "title": {
      "title": [{ "plain_text": "Project Notes" }]
    },
    "Tags": {
      "multi_select": [
        { "name": "work" },
        { "name": "q1-2024" }
      ]
    },
    "Status": {
      "select": { "name": "In Progress" }
    }
  },
  "url": "https://notion.so/Project-Notes-a1b2c3..."
}
```

**Generated frontmatter:**

```yaml
---
title: Project Notes
created: 2024-03-15
updated: 2024-03-20
tags: [work, q1-2024]
status: In Progress
notion_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
notion_url: "https://notion.so/Project-Notes-a1b2c3..."
---
```

---

### 3. Fetch page blocks

```bash
curl -s "https://api.notion.com/v1/blocks/a1b2c3d4-e5f6-7890-abcd-ef1234567890/children?page_size=100" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

**Sample response:**

```json
{
  "results": [
    {
      "type": "heading_1",
      "heading_1": { "rich_text": [{ "plain_text": "Overview" }] }
    },
    {
      "type": "paragraph",
      "paragraph": {
        "rich_text": [
          { "plain_text": "This project aims to ", "annotations": { "bold": false } },
          { "plain_text": "improve performance", "annotations": { "bold": true } },
          { "plain_text": " by 40%.", "annotations": { "bold": false } }
        ]
      }
    },
    {
      "type": "callout",
      "callout": {
        "icon": { "emoji": "⚠️" },
        "rich_text": [{ "plain_text": "Deadline is April 30." }]
      }
    },
    {
      "type": "bulleted_list_item",
      "bulleted_list_item": { "rich_text": [{ "plain_text": "Refactor the API layer" }] }
    },
    {
      "type": "bulleted_list_item",
      "bulleted_list_item": { "rich_text": [{ "plain_text": "Add integration tests" }] }
    },
    {
      "type": "code",
      "code": {
        "language": "python",
        "rich_text": [{ "plain_text": "def run():\n    pass" }]
      }
    }
  ],
  "has_more": false
}
```

**Generated Obsidian Markdown (`Project Notes.md`):**

```markdown
---
title: Project Notes
created: 2024-03-15
updated: 2024-03-20
tags: [work, q1-2024]
status: In Progress
notion_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
notion_url: "https://notion.so/Project-Notes-a1b2c3..."
---

# Overview

This project aims to **improve performance** by 40%.

> [!warning]
> Deadline is April 30.

- Refactor the API layer
- Add integration tests

```python
def run():
    pass
```
```

---

## Example 2: Import a Notion database as an index note

### 1. Query the database

```bash
curl -s -X POST "https://api.notion.com/v1/databases/db123456-7890-abcd-ef12-345678901234/query" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{
    "sorts": [{ "property": "Name", "direction": "ascending" }],
    "page_size": 50
  }'
```

**Sample response (2 pages):**

```json
{
  "results": [
    {
      "id": "page-id-001",
      "properties": {
        "Name": { "title": [{ "plain_text": "Alpha Feature" }] },
        "Status": { "select": { "name": "Done" } },
        "Priority": { "select": { "name": "High" } },
        "Due": { "date": { "start": "2024-04-01" } }
      }
    },
    {
      "id": "page-id-002",
      "properties": {
        "Name": { "title": [{ "plain_text": "Beta Feature" }] },
        "Status": { "select": { "name": "In Progress" } },
        "Priority": { "select": { "name": "Medium" } },
        "Due": { "date": { "start": "2024-04-15" } }
      }
    }
  ],
  "has_more": false
}
```

**Generated Obsidian index note (`Feature Tracker.md`):**

```markdown
---
title: Feature Tracker
source: notion-database
notion_id: db123456-7890-abcd-ef12-345678901234
imported: 2024-03-20
---

# Feature Tracker

| Name | Status | Priority | Due |
|------|--------|----------|-----|
| [[Alpha Feature]] | Done | High | 2024-04-01 |
| [[Beta Feature]] | In Progress | Medium | 2024-04-15 |
```

---

## Example 3: Handle pagination

When `has_more: true`, loop through pages using `start_cursor`:

```bash
# First request
RESPONSE=$(curl -s "https://api.notion.com/v1/blocks/$PAGE_ID/children?page_size=100" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28")

# Check if more pages exist
HAS_MORE=$(echo $RESPONSE | jq -r '.has_more')
CURSOR=$(echo $RESPONSE | jq -r '.next_cursor')

# Fetch next page
if [ "$HAS_MORE" = "true" ]; then
  curl -s "https://api.notion.com/v1/blocks/$PAGE_ID/children?page_size=100&start_cursor=$CURSOR" \
    -H "Authorization: Bearer $NOTION_TOKEN" \
    -H "Notion-Version: 2022-06-28"
fi
```

---

## Example 4: Fetch nested blocks (toggles, callouts with children)

For any block where `has_children: true`, fetch its children using the block's own `id`:

```bash
# Parent block id from the page's children response
BLOCK_ID="toggle-block-id-here"

curl -s "https://api.notion.com/v1/blocks/$BLOCK_ID/children" \
  -H "Authorization: Bearer $NOTION_TOKEN" \
  -H "Notion-Version: 2022-06-28"
```

**Nested toggle converted to Obsidian collapsible callout:**

```markdown
> [!note]- FAQ: How does it work?
> Click the toggle to expand.
> 
> The system processes requests asynchronously.
```

---

## Example 5: Download and embed Notion-hosted images

Notion file URLs expire after 1 hour. Download images before saving the Markdown:

```bash
# Extract image URL from block response
IMAGE_URL="https://prod-files-secure.s3.us-west-2.amazonaws.com/..."
FILENAME="screenshot.png"
VAULT_ATTACHMENTS="./attachments"

# Download the image
curl -s -o "$VAULT_ATTACHMENTS/$FILENAME" "$IMAGE_URL"
```

**Generated Markdown using local embed:**

```markdown
![[screenshot.png]]
```

If using an external URL (non-expiring), use standard Markdown:

```markdown
![Screenshot](https://example.com/image.png)
```
