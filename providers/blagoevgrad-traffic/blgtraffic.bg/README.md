# blgtraffic.bg

- Provider: [Blagoevgrad Traffic (Telelink)](../)
- Status: Documented

## What this host does

Serves the WordPress website and the planner plugin's settings file, which names the Telelink tenant.

Base URL: `https://blgtraffic.bg/`

## Auth

None.

## Rate limits and quirks

- Same theme and plugin as BurgasBus's `transport.burgasbus.info`.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetPlannerSettings](endpoints/GetPlannerSettings.md) | GET | `/wp-content/plugins/planner/data/settings.json` | None | Documented |

## Changelog

- 2026-12-11: folder created.
