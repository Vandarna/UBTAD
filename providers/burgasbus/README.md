# BurgasBus (Telelink)

- Status: Documented

## What it is

BurgasBus is the public transport website and app for Burgas. The journey planner and live map on `transport.burgasbus.info` run on Telelink City, a platform that serves many cities from one API. Each city is a tenant with its own ID, and that ID goes in every API path.

The website loads a settings file first, then calls the Telelink API for stops, routes, live vehicles, and trip plans.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`transport.burgasbus.info`](transport.burgasbus.info/) | BurgasBus website (WordPress) and its planner settings file | Documented |
| [`www.telelink.city`](www.telelink.city/) | Telelink City API: stops, routes, vehicles, trip planner | Documented |

## Apps

- Web: `https://transport.burgasbus.info/`
- Android: `com.modeshift.burgas`
- iOS: App Store ID `1527094752`

## License

Proprietary. The operator owns the API.
