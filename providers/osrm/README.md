# OSRM public routing servers

- Status: Documented

## What it is

OSRM (Open Source Routing Machine) is open source routing software that works on OpenStreetMap data. Two public demo servers run it:

- `router.project-osrm.org`, the OSRM project's demo server. Clients use it for driving.
- `routing.openstreetmap.de`, which has separate car, bike, and foot servers.

These aren't Bulgarian transport APIs, but transit apps use them for walking legs, bike routes, and road geometry, so they're documented here.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`router.project-osrm.org`](router.project-osrm.org/) | Car routing | Documented |
| [`routing.openstreetmap.de`](routing.openstreetmap.de/) | Foot and bike routing | Documented |

## Apps

- Web: `https://map.project-osrm.org/` and `https://routing.openstreetmap.de/`

## License

Route data comes from OpenStreetMap, © OpenStreetMap contributors, under ODbL. Both servers are free demo services with usage policies. They aren't meant for heavy production traffic, so read each host's policy before relying on it.
