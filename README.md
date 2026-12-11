# Vandarna's Unofficial Bulgarian Transport API Docs

**English** | [Български](README.bg.md) | [Русский](README.ru.md)

Community notes on the public and reverse-engineered APIs behind Bulgarian bus, rail, and ticketing services.

## Read this first

This project is unofficial. We don't work for any operator, city, or app vendor, and nothing here is endorsed by them. Each API belongs to the company or municipality that runs it.

The notes exist so developers can understand how transport data is served, build tools on top of it, and make the case for proper open data. They describe what we saw on a given date. Endpoints change or disappear without warning, so check the "Observed" dates at the bottom of every page.

There is no warranty. If you use these notes:

- Follow the operator's terms of service.
- Cache responses and keep your request rate low.
- Never use undocumented calls to buy, forge, or alter tickets.
- Credit official open data the way its license asks. Sofia's GTFS feeds, for example, are published under CC BY 4.0.

This repository never contains real tokens, API keys, passwords, cookies, session IDs, or personal data. We document header names and use placeholders for values.

If you run one of these services and want a page changed or removed, open an issue.

## Providers

| Provider | Hosts | Scope | Status |
|---|---|---|---|
| [T-Tickets Varna](providers/t-tickets-varna/) | `tticketsvarna.bg`, `transport-apim-main.azure-api.net` | Varna buses and trolleybuses: tickets, timetables, live departures, trip planning, accounts and payments | Documented |
| [VarnaTraffic](providers/varna-traffic/) | `www.varnatraffic.com` | Varna stops, live arrivals, vehicles, trip planner, timetables | Documented |
| [Sofia Traffic GTFS](providers/sofia-traffic-gtfs/) | `gtfs.sofiatraffic.bg` | Sofia official open data: static GTFS, vehicle positions, trip updates, alerts. Published by the Sofia Urban Mobility Center. | Documented |
| [LiveTransport](providers/livetransport/) | `api.livetransport.eu`, `routing.livetransport.eu` | Bulgarian and other cities: stops, routes, live vehicles and departures, timetables, dispatches, statistics, trip planner | Documented |
| [BDZ live map (TrueNorth)](providers/bdz-map-live-truenorth/) | `bdz-map-live.truenorth.bg` | National rail: stations, live trains, disruptions | Documented |
| [BDZmap](providers/bdzmap/) | `www.bdzmap.com` | National rail: live trains, stations | Documented |
| [Trinmo](providers/trinmo/) | `map.trinmo.org` | City bus and trolleybus shapes in 12 cities; national rail stations, trains, boards, timetable, track shapes | Documented |
| [OSRM public routing](providers/osrm/) | `router.project-osrm.org`, `routing.openstreetmap.de` | Driving, walking, and cycling routes from OpenStreetMap data | Documented |
| [BusVarna](providers/busvarna/) | `busvarna.com` | Varna stops, routes, live arrivals, vehicles, timetables (OneBusAway, SIRI and REST) | Documented |
| [BurgasBus (Telelink)](providers/burgasbus/) | `transport.burgasbus.info`, `www.telelink.city` | Burgas stops, routes, departure boards, live vehicles, trip planner | Documented |
| [Plovdiv bus timetable (TrueNorth)](providers/bus-plovdiv-truenorth/) | `www.bus.plovdiv.truenorth.bg` | Plovdiv stops, timetables, route shapes (no live data) | Documented |
| [Plovdiv virtual board (EuroGPS)](providers/transport-plovdiv-eurogps/) | `transport.plovdiv.bg` | Plovdiv stops and live arrivals through a ZK web app | Partial |
| [TransInfo Stara Zagora (EuroGPS)](providers/transinfo-stara-zagora/) | `transinfo.starazagora.bg`, `gtsz.asti.eurogps.eu` | Stara Zagora stops, lines, routes, live arrivals, timetables | Documented |
| [TransInfo Dobrich (EuroGPS)](providers/transinfo-dobrich/) | `traffic.dobrich.bg`, `asti.dobrich.bg` | Dobrich stops, lines, routes, live arrivals, timetables | Documented |
| [Blagoevgrad Traffic (Telelink)](providers/blagoevgrad-traffic/) | `blgtraffic.bg`, `www.telelink.city` | Blagoevgrad stops, routes, live vehicles, departure boards, trip planner | Documented |
| [Sliven Traffic (OneBusAway)](providers/sliven-traffic/) | `www.sliventraffic.eu` | Sliven stops, routes, live arrivals, vehicles | Documented |
| [Ruse municipal transport site](providers/transport-ruse/) | `transport.obshtinaruse.bg` | Ruse stops near a point, routes, HTML timetables (no live data) | Documented |
| [Sources checked, no live API](providers/checked-without-api/) | various | Sites in Pleven, Shumen, Kazanlak, Asenovgrad, Samokov and others with no API | Stub |

Status values:

- Documented: every call we captured has a page with a verified example.
- Partial: some calls have pages; the rest are listed as known but unwritten.
- Stub: the folder exists so someone can start on it. Nothing is verified yet.

Individual pages can also say:

- Documented from code: written from the website's JavaScript because calling it would need an account, spend money, or send a real message. Signed-out checks are listed on the page.
- Legacy: still answers, but the operator's own website no longer uses it.

## Layout

```
README.md
CONTRIBUTING.md
templates/
  provider-README.md      copy to providers/<provider>/README.md
  host-README.md          copy to providers/<provider>/<host>/README.md
  Endpoint.md             copy to providers/<provider>/<host>/endpoints/<Name>.md
providers/
  <provider>/             one folder per service or app, kebab-case
    README.md             what the service is, which hosts it uses
    <host>/               one folder per hostname the service talks to
      README.md           base URL, auth, quirks, endpoint index
      endpoints/
        <Name>.md         one page per endpoint
```

Naming:

- Provider folders are kebab-case: `t-tickets-varna`.
- Host folders use the exact hostname: `tticketsvarna.bg`, `transport-apim-main.azure-api.net`.
- Endpoint pages use PascalCase. For GraphQL, use the operation name the app sends (`GetRoutes.md`). For REST, use the verb and the resource (`GetTicketTariffs.md`, `PostFeedback.md`).
- Related endpoints can share a subfolder with its own README, like `endpoints/otp-graphql/`.

Server IP addresses are optional. When a page includes one, it goes in a collapsed block so readers have to click to see it:

```html
<details><summary>Server IP</summary>

`203.0.113.10`

</details>
```

Client IP addresses never go in this repository.

## Auth labels

Every page uses one of these labels in its Auth row, or a combination of them.

| Label | Meaning |
|---|---|
| None | A plain request works. |
| API key | A fixed key in a header or query parameter. Write down the parameter name only. |
| Cookie / session | Needs a cookie set by an earlier call or a login. |
| Bearer token | `Authorization: Bearer <token>`, usually from a login or refresh call. |
| Signed payload | The client must compute a signature, HMAC, or nonce for each request. |
| Browser-like headers required | The server rejects requests that lack a realistic `User-Agent`, `Origin`, `Referer`, or `sec-ch-*` headers. |
| CORS blocked, proxy required | Works from curl or a server, but browsers on other sites are blocked. Call it from your own backend. |
| App impersonation | The server expects headers that identify the official app, such as a client ID or app version. Document names and placeholder values. |

When an app sends headers the server doesn't check, write it like this: `None (client headers sent, not enforced)`.

The CORS row on each page says `Browser OK`, `Blocked, proxy required`, or `Unknown`.

## Endpoint template

Copy [templates/Endpoint.md](templates/Endpoint.md). Its headings, in order:

1. Title, provider, host, one-line purpose, status
2. Summary table: URL, method, auth, CORS, content type
3. Request: headers, query parameters, body
4. Response: status codes, a shortened example, the fields that matter
5. Notes: caching, pagination, links to other endpoints, how likely it is to break
6. Observed: date first documented, date last verified

## Example page

Here is a shortened version of a real page. The full one is [GetTicketTariffs.md](providers/t-tickets-varna/transport-apim-main.azure-api.net/endpoints/GetTicketTariffs.md).

> ### Ticket tariffs
>
> Provider: `t-tickets-varna`. Host: `transport-apim-main.azure-api.net`.
> Lists the tickets the Varna portal currently sells, with price and validity.
>
> | | |
> |---|---|
> | URL | `https://transport-apim-main.azure-api.net/pricing-service/api/ticket/tariffs` |
> | Method | `GET` |
> | Auth | None (client headers sent, not enforced) |
> | CORS | Blocked, proxy required |
> | Content-Type | `application/json; charset=utf-8` |
>
> Query: `channel=online`.
>
> ```json
> {
>   "data": [
>     {
>       "id": 94,
>       "code": 95,
>       "name": "Билет Ttickets 60 мин.",
>       "price": 0.51,
>       "currency": "EUR",
>       "validityInMinutes": 60,
>       "productCode": "TTICKETS-60MIN"
>     }
>   ],
>   "success": true,
>   "error": null,
>   "isFailure": false
> }
> ```
>
> Use `productCode` as the product key. `id` and `code` are two different internal numbers.
>
> Observed: first documented 2026-12-09, last verified 2026-12-09.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: copy the templates, add one page per endpoint, scrub every secret and personal detail from your capture, add the provider to the table above, and open a pull request.

## License

Contributors wrote the text in this repository. Response examples are shortened excerpts that belong to their operators and appear here for reference. Official open data keeps its own license, which the provider's README names.
