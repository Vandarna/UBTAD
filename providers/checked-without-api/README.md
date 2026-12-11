# Sources checked, no live API found

- Status: Stub

## What this is

Websites we checked on 2026-12-11 that have no API worth documenting: static pages, PDF or spreadsheet timetables, or a portal behind a sign-in. They're listed so nobody repeats the search. If one of them gains an API, move it to its own provider folder.

| City | Site | What we found |
|---|---|---|
| Pleven | `transport.pleven.bg` | Redirects to a sign-in page (`/vhod`) in Bulgarian, English, and Hungarian. Probably a dispatch system for staff. No public data. |
| Pleven | `eltransportpleven.com` | The trolleybus operator's WordPress site. Timetables and routes as pages and PDFs. No API. |
| Shumen | `www.shumen.bg/bg/razpisaniya-na-avtobusni-linii` | Timetables as PDFs (2025). No API. LiveTransport and Trinmo don't cover Shumen. |
| Dobrich | `www.dobrich.bg` transport scheme page | 40 per-line XLSX timetables (weekday and holiday). The city's live data is on [TransInfo Dobrich](../transinfo-dobrich/). |
| Ruse | `www.transport-ruse.com` | The operator's static information site. The municipal site [transport.obshtinaruse.bg](../transport-ruse/) has the data. |
| Sliven | `www.pprevozi-sliven.com` | The operator's news site. It links to [Sliven Traffic](../sliven-traffic/). |
| Stara Zagora | `www.starazagora.bg/bg/gradski-transport` | Links to [TransInfo Stara Zagora](../transinfo-stara-zagora/). Nothing else. |
| Kazanlak | `www.kazanlak.bg/transport` | Municipal pages only. The city's Modeshift app has no web portal we could find. |
| Asenovgrad | `www.asenovgrad.bg/bg/transport` | Municipal pages only. |
| Samokov | `www.samokov.bg` | No transport section found. |
| Burgas | `burgasbus.info` | The operator's WordPress site with line pages. Live data is on [BurgasBus (Telelink)](../burgasbus/). |

For every city in this table except Ruse and Shumen, [LiveTransport](../livetransport/) and [Trinmo](../trinmo/) have data.

## Hosts

None documented.

## Apps

Several cities have apps with no matching website: Modeshift's "Градски транспорт Стара Загора" and "Градски транспорт Казанлък", and BusYambol. Documenting those would mean reverse-engineering the apps, which this repository doesn't do.

## License

Not applicable.
