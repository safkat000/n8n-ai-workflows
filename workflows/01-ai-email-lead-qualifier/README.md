# 01 · AI Email Lead Qualifier & Auto-Responder

Watches your inbox, uses AI to sort serious service inquiries from spam, and sends qualified leads a short personalized reply with a booking link.

## Flow

```
Gmail Trigger (every minute)
   → OpenAI: classify the email and draft a reply (or return "DISQUALIFIED")
   → If: reply ≠ "DISQUALIFIED"
   → Gmail: reply to the sender ("Re: <original subject>")
```

## Credentials

- **Gmail OAuth2**: used by the trigger and the send node
- **OpenAI API**

## Placeholders to replace

| Node | Placeholder |
|------|-------------|
| Message a model | `[YOUR_BOOKING_LINK]` and the sign-off name in the reply template |

## Notes

- The prompt keeps replies under 120 words and uses a fixed template. Edit it to match your voice and offer.
- Polling every minute runs often. Lower the frequency if you don't need near-instant replies.
