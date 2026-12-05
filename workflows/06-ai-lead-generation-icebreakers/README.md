# 06 · AI Lead Generation & Icebreaker Writer

A complete cold-outreach research pipeline: find businesses through Google Search, scrape their websites, extract contact details, and write a short personalized icebreaker for each one. The results go into Google Sheets.

## Flow

```
Manual trigger
   → Apify: Google Search Results Scraper (default query "calgary dentist", 5 pages)
   → Split Out: organic results
   → Limit: 10
   → Loop Over Items (one at a time):
        Firecrawl: scrape the result URL
        → OpenAI: extract contact info + write a ≤15-word icebreaker (JSON)
        → Google Sheets: append a row
        → Wait: 1 second
```

**Columns written:** `title`, `url`, `description`, `position`, `fetched_at`, `summary`, `contact_email`, `contact_phone`, `contact_address`, `contact_firstName`, `contact_lastName`, `icebreaker`

## Credentials

- **Apify OAuth2** (community node `@apify/n8n-nodes-apify`)
- **Firecrawl API** (community node `@mendable/n8n-nodes-firecrawl`)
- **OpenAI API**
- **Google Sheets OAuth2**

## Placeholders to replace

| Node | Placeholder |
|------|-------------|
| Append row in sheet | `[YOUR_GOOGLE_SHEET_ID]` |
| Run an Actor and get dataset | `queries`, `countryCode` and `languageCode` in the actor input |

## Notes

- The prompt is tuned for **dental clinics**. Change the system prompt and the icebreaker examples to target other industries.
- Raise **Limit** once you've checked the output quality. Apify, Firecrawl and OpenAI usage all grow with the number of leads.
- Make sure your outreach follows anti-spam and privacy laws (CAN-SPAM, GDPR, CASL).
