# 04 · Hacker News AI Story Tracker

Collects AI-related stories from Hacker News and appends them to a Google Sheet. A simple starting point for trend tracking or content research.

## Flow

```
Schedule Trigger (or manual run)
   → HTTP Request: HN Algolia search API (query "ai", tag "story", 1000 per page)
   → Split Out: one item per story
   → Google Sheets: append a row
```

**Columns written:** `objectID`, `title`, `url`, `author`, `points`, `num_comments`, `created_at`, `fetched_at`

## Credentials

- **Google Sheets OAuth2** (the Hacker News API needs no key)

## Placeholders to replace

| Node | Placeholder |
|------|-------------|
| Append row in sheet | `[YOUR_GOOGLE_SHEET_ID]`: create a sheet with the column headers above |

## Notes

- Change the `query` parameter to track any other topic.
- Every run appends rows, so the same story can show up more than once. To avoid that, switch the Sheets node to **Append or Update** and match on `objectID`.
- Set the schedule interval in the **Schedule Trigger** node before you activate the workflow.
