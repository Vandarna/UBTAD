# Contributing

Read the [notes at the top of the README](README.md#read-this-first) before you start.

## What to remove from captures

Before you commit anything, take out or replace:

- `Authorization`, `Cookie`, and `Set-Cookie` values
- API keys, subscription keys, JWTs, and refresh tokens
- session IDs, device IDs, install IDs, and push tokens
- names, emails, phone numbers, ticket or order numbers, and card details
- your own IP address
- staff or admin user IDs that show up in responses
- API keys embedded in a site's JavaScript, even public map keys

Use placeholders such as `<bearer-token>`, `<random-uuid-v4>`, and `<admin-user-uuid>`.

Server IPs are optional. If you include one, put it in a `<details>` block as shown in the [README](README.md#layout). GitHub doesn't support `||spoiler||` syntax, so don't use it.

## How to write a page

- Shorten responses. Keep one or two items from each array and note how many you removed.
- If you aren't sure about something, say so. Mark the page `Partial` and list what's unknown under Notes.
- Verify with a handful of requests. Don't run loops against someone else's server.
- Write down any rate-limit headers you see: `Retry-After`, `X-RateLimit-*`, `RateLimit-*`.
- Don't document ways to forge tickets, skip payment, take over accounts, or get around rate limits.
- Official open data still gets a folder. Put its license and the required attribution in the provider README.

## Adding a provider

1. Create `providers/<provider>/` with a kebab-case name, and copy `templates/provider-README.md` into it as `README.md`.
2. For each hostname the service calls, create `providers/<provider>/<hostname>/` and copy `templates/host-README.md` into it.
3. Add one page per endpoint in `<hostname>/endpoints/`, using `templates/Endpoint.md`. Name it in PascalCase after the operation: `GetRoutes.md`, `GetTicketTariffs.md`.
4. Use the auth labels from the [README](README.md#auth-labels) exactly as written.
5. Add a row to the Providers table in the README.

A site that uses two APIs gets one provider folder with two host folders. T-Tickets Varna is the reference: [providers/t-tickets-varna](providers/t-tickets-varna/).

## Updating a provider

- Change only that provider's folder, plus its row in the README if the status changes.
- Update "Last verified" on every page you re-checked.
- When something changed (a new field, a new auth requirement, a removed endpoint), add a dated line to the Changelog in that host's README.

## From capture to page

1. Export the request and response from your proxy or the browser's developer tools.
2. Remove everything listed under "What to remove from captures".
3. Fill in the template.
4. If your capture has headers but no bodies, either fetch the public call once yourself to get a body, or write `Unknown` for the example.

## Commits

- One provider per commit when you can.
- Start the message with the provider folder: `t-tickets-varna: add GetTicketTariffs`.
- Never commit `.env` files, `.har` files, raw proxy exports, or screenshots with personal data. `.gitignore` blocks the common ones. Don't force-add them.
