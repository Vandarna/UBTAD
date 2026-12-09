# BusVarna

- Status: Partial

## What it is

busVarna (`busvarna.com`) is a live bus map and stop board for Varna, built on OneBusAway, the open source transit information system. It shows stops on a map, live arrivals for each stop, and the lines serving it. Its data comes from Varna's city transport operator (`„Градски транспорт” ЕАД - гр. Варна`, feed prefix `TASRUD_`).

Older app configs list a separate API at `api.busvarna.com` with `/stations` and `/live/` paths and a Bearer token. On 2026-12-09 that hostname didn't resolve in DNS. The real API lives on `busvarna.com` itself.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`busvarna.com`](busvarna.com/) | Website, its JSON API, and a OneBusAway SIRI endpoint | Partial |

## Apps

- Web: `https://busvarna.com/`

## License

Proprietary. The operator owns the API.
