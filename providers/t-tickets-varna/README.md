# T-Tickets Varna

- Status: Documented

## What it is

Ttickets Varna is the e-ticket website and app for Varna's buses and trolleybuses, which ОП ТАСРУД Варна (the municipal transport company) runs. On the website you can buy digital tickets, see timetables and live departures, and plan trips.

The website is a static single-page app built with React. It loads all of its data from a separate API gateway on Azure, so this provider has two host folders.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`tticketsvarna.bg`](tticketsvarna.bg/) | Serves the website: the HTML page, JavaScript, CSS, and images. No data API. | Documented |
| [`transport-apim-main.azure-api.net`](transport-apim-main.azure-api.net/) | API gateway: ticket prices, settings, info pages, lookup lists, the OpenTripPlanner journey planner, accounts, tickets, and payments | Documented |

The website also loads third-party scripts: Google, Apple, and Facebook sign-in, plus Google Maps and Places. We don't document those.

## Apps

- Web: `https://tticketsvarna.bg`
- Mobile: the website's announcement says a Ttickets Varna app is in the App Store and Google Play. We haven't confirmed its package names or whether it uses the same API.
- Operator site linked from the portal: `tasrud-varna.com`

## License

Proprietary. The operator owns the API.
