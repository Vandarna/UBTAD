# Plovdiv city transport virtual board (EuroGPS)

- Status: Partial

## What it is

Plovdiv municipality's original "virtual board" for city buses, titled "Масов Градски Транспорт - Община Пловдив". EuroGPS built and hosts it. Its scripts date from 2014, and it runs on the ZK Java web framework, so the browser and server exchange widget updates rather than calling a data API.

You can get two things from it:

- The full stop list, embedded as JSON in the main page.
- Live arrivals at a stop, which the server sends through ZK's own update protocol after a stop is picked.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`transport.plovdiv.bg`](transport.plovdiv.bg/) | The web app, over plain HTTP | Partial |

## Apps

- Web: `http://transport.plovdiv.bg/`

## License

Not stated. Plovdiv municipality runs the service.
