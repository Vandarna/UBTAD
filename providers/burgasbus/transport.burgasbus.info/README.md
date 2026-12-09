# transport.burgasbus.info

- Provider: [BurgasBus (Telelink)](../)
- Status: Documented

## What this host does

Serves the BurgasBus website, a WordPress site with a planner plugin. The plugin's settings file tells the page which Telelink API and tenant to use.

Base URL: `https://transport.burgasbus.info/`

## Auth

None.

## Rate limits and quirks

- Served through Cloudflare. We saw no rate-limit headers.
- The settings file may be cached for 180 days (`Cache-Control: max-age=15552000`).

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetPlannerSettings](endpoints/GetPlannerSettings.md) | GET | `/wp-content/plugins/planner/data/settings.json` | None | Documented |

## Changelog

- 2026-12-09: folder created from a browser capture and a direct re-check.
