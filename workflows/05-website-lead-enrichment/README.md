# 05 · AI Website Lead Enrichment

Takes a list of leads in Google Sheets (for example an Apollo export), scrapes each company's website, and writes back an AI summary plus a cleaned phone number and email.

## Flow

```
Manual trigger
   → Google Sheets: get rows
   → Filter: keep rows with an "organization/website_url"
   → Limit: first 100
   → Loop Over Items (one at a time):
        Firecrawl: scrape the website to markdown
        → OpenAI: return JSON {summary, sanitizedPhoneNumber, sanitizedEmailAddress}
        → Google Sheets: update the row (matched on row_number)
        → Wait: 1 second
```

## Credentials

- **Google Sheets OAuth2**
- **Firecrawl API** (community node `@mendable/n8n-nodes-firecrawl`)
- **OpenAI API**

## Expected sheet columns

`organization/website_url` (input), plus `organization/summary`, `organization/sanitized_phone` and `organization/sanitized_email` (output)

## Placeholders to replace

| Node | Placeholder |
|------|-------------|
| Get row(s) in sheet / Update row in sheet | `[YOUR_GOOGLE_SHEET_ID]` |

## Notes

- The system prompt is written for **dental websites**. Change it to fit your niche.
- Change **Limit** and **Wait** to fit your Firecrawl and OpenAI rate limits.
