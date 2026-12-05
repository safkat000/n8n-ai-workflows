# 02 · AI Proposal Generator (Google Slides & PandaDoc)

Log a sales call in a form and get a fully written, client-ready proposal emailed to the prospect within seconds. The workflow has **two independent versions** on one canvas, so you can pick the one that fits your stack.

## Flow A: Google Slides (free)

```
Form: "Sales Call Logging Form"
   → OpenAI (gpt-4o): write proposal copy as structured JSON
   → Google Drive: copy your Slides template
   → Google Slides: replace {{placeholders}} with the generated copy
   → Gmail: send the proposal link to the client
```

## Flow B: PandaDoc (paid)

```
Form: "Sales Call Logging Form"
   → OpenAI (gpt-5): write proposal copy as structured JSON
   → HTTP Request: create the document in PandaDoc from a template
   → Gmail: send the PandaDoc link to the client
```

**Form fields:** First Name, Last Name, Company Name, Email, Website, Problem, Solution, Scope, Cost, How soon?

## Credentials

- **OpenAI API**
- **Google Drive OAuth2** and **Google Slides OAuth2** (Flow A)
- **Gmail OAuth2**
- **PandaDoc API key** (Flow B)

## Placeholders to replace

| Node | Placeholder |
|------|-------------|
| Google Drive | `[YOUR_GOOGLE_SLIDES_TEMPLATE_ID]`: a Slides deck that contains tokens such as `{{proposalTitle}}`, `{{oneParagraphProblemSummary}}` and `{{solutionHeadingOne}}` |
| Send to PandaDoc | `[YOUR_PANDADOC_API_KEY]`, `[YOUR_EMAIL]` and `[YOUR_PANDADOC_TEMPLATE_ID]` in the JSON body |
| Gmail / Write Email | `[YOUR_NAME]` in the email sign-off |

## Notes

- Each flow has its own form trigger and URL. Activate the workflow and share the URL of whichever form you want to use.
- For better security, move the PandaDoc key out of the header field and into an n8n **Header Auth** credential.
- The AI prompt assumes an automation / no-code agency. Change the *Context* line to describe your business.
