# TransInfo Dobrich (EuroGPS)

- Status: Documented

## What it is

Dobrich's public transport website at `traffic.dobrich.bg`, titled "Trans Info". It's the same EuroGPS TransInfo app as Stara Zagora's (version `0.7.7.964`), pointed at Dobrich's own EuroGPS server. It shows stops, lines, live minutes-until-arrival, and timetables.

On 2026-12-11: 382 stops, 14 lines, 28 routes, all buses. Carriers: "Градски транспорт Добрич" ЕООД, Пътнически Превози ЕООД.

The municipality also publishes per-line timetables as XLSX files on its "Общинска транспортна схема" page.

## Hosts

| Host | Role | Status |
|---|---|---|
| `traffic.dobrich.bg` | Website (`/bundle-79cf000.js`), same layout as [Stara Zagora's](../transinfo-stara-zagora/transinfo.starazagora.bg/) | Documented |
| [`asti.dobrich.bg`](asti.dobrich.bg/) | EuroGPS API on port 8443 | Documented |

## Apps

- Web: `https://traffic.dobrich.bg/`

## License

Not stated. Proprietary EuroGPS system.
