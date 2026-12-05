# 03 · Booking to CRM & Client Onboarding

Two small automations that keep your ClickUp CRM in sync with your sales pipeline.

## Flow A: New booking → CRM + Slack alert

```
Webhook (POST): booking created, e.g. from Cal.com
   → ClickUp: look for an existing task with the attendee's email
   → If: no task found
   → ClickUp: create a task (name, email, meeting URL; status "meeting booked")
   → Slack: post "<title> booked a moment ago" with a link to the CRM task
```

## Flow B: Deal status change → welcome email

```
ClickUp Trigger: task status updated in your CRM folder
   → ClickUp: get the full task
   → Gmail: send a "welcome aboard" email with next steps
```

## Credentials

- **ClickUp OAuth2**
- **Slack OAuth2**
- **Gmail OAuth2**

## Placeholders to replace

| Placeholder | Where to find it |
|-------------|------------------|
| `[YOUR_CLICKUP_TEAM_ID]`, `[YOUR_CLICKUP_SPACE_ID]`, `[YOUR_CLICKUP_FOLDER_ID]`, `[YOUR_CLICKUP_LIST_ID]` | ClickUp URLs, or pick them from the node dropdowns |
| `[YOUR_CLICKUP_EMAIL_FIELD_ID]`, `[YOUR_CLICKUP_MEETING_URL_FIELD_ID]` | Custom field IDs on your CRM list |
| `[YOUR_CLICKUP_USER_ID]` | The assignee for new tasks |
| `[YOUR_SLACK_CHANNEL_ID]` | Slack channel details |
| `[YOUR_NAME]`, `[COLLEAGUE_NAME]` | Welcome email copy |

## Notes

- The webhook expects a **Cal.com-style payload** (`body.payload.attendees[0].email`, `body.payload.metadata.videoCallUrl`). If you use another booking tool, change the expressions to match.
- Copy the webhook's **Production URL** into your booking tool's webhook settings, then activate the workflow.
- Flow B reads the client's email from `custom_fields[4]`. Change the index if your custom fields are in a different order.
- Flow B runs on *any* status change. Add an **If** node after the trigger to send the email only for a specific status (for example "closed won").
