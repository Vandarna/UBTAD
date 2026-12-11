# Ruse municipal transport site

- Status: Documented

## What it is

Ruse municipality's public transport site, "Транспорт | Община Русе", at `transport.obshtinaruse.bg`. It has timetables per line, a map that finds stops near you with the lines serving them, and ticket information. It's an ASP.NET MVC site from 2021.

It has no live data: no vehicle positions or real-time arrivals. LiveTransport and Trinmo don't cover Ruse (both answered 404 on 2026-12-11), so this site is the only machine-readable source we found.

The operator's own site, `www.transport-ruse.com` (Общински Транспорт Русе), is a static information site with no API.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`transport.obshtinaruse.bg`](transport.obshtinaruse.bg/) | Timetable site and its stop search | Documented |

## Apps

- Web: `https://transport.obshtinaruse.bg/`

## License

Not stated. Ruse municipality runs the site.
