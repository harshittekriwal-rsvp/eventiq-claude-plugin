# EventIQ

Connect Claude to your EventIQ workspace to work on an event in plain language. Start with a guest list, a room allocation sheet, a pickup list or a question about RSVPs.

## Connect

Add the EventIQ connector, sign in on the EventIQ page and select the workspaces you want to use. Choose **Read only** for reports and previews. **Read and draft** also allows changes within your existing EventIQ permissions. If AI connections are disabled for your workspace, contact EventIQ support.

## Try these requests

- **Set up an event** — “Check my guest sheet for duplicate families and unfamiliar categories before I import it.”
- **Prepare invitations** — “Show who gets the family invite and who gets the standard invite. Flag overlaps.”
- **Follow up on RSVPs** — “Which guests haven’t replied to the reception? Prepare a reminder draft.”
- **Manage logistics** — “Compare these pickup notes with saved arrivals. Show conflicts before updating anything.”
- **Manage rooming** — “Find missing rooms in this hotel list and show me who would move.”

Most edits take effect immediately and may trigger event automations. For changes that require your approval, review the details on the signed-in EventIQ page. Broadcasts stay as drafts until a person sends them from the Dashboard.

EventIQ can remember your guest list format across chats if you ask and confirm. That choice belongs to your account in the selected workspace. You can change or forget the choice.

## Install in Claude Code

```
/plugin install eventiq --marketplace harshittekriwal-rsvp/eventiq-claude-plugin
```

[Setup and support](https://mcp.event-iq.in/oauth/ai-connector.html#support) · [Manage connections](https://mcp.event-iq.in/oauth/connections.html) · [Privacy](https://www.event-iq.in/privacy-policy) · [Terms](https://www.event-iq.in/terms-and-condition)
