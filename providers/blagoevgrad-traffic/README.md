# Blagoevgrad Traffic (Telelink)

- Status: Documented

## What it is

"Градски транспорт Благоевград" at `blgtraffic.bg`, the website behind the Blagoevgrad Traffic app. Like BurgasBus, it runs on Telelink City: a WordPress site with Telelink's planner plugin, backed by the Telelink City API with Blagoevgrad's own tenant ID. The municipality's website links to it as "Интегриран градски транспорт".

It has stops, routes with shapes, live vehicles, departure boards, and a trip planner. On 2026-12-11 it had 171 stops, 7 lines, and 5 vehicles in service in the evening.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`blgtraffic.bg`](blgtraffic.bg/) | Website and planner settings | Documented |
| [`www.telelink.city`](www.telelink.city/) | Telelink City API, Blagoevgrad tenant | Documented |

## Apps

- Web: `https://blgtraffic.bg/bg`
- iOS: App Store ID `6462849683` ("Blagoevgrad Traffic")

## License

Proprietary. The operator owns the API.
