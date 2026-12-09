# Info section image

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: serves an image embedded in an info or FAQ section.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/info-sections/images/{sectionId}/{file}` |
| Method | `GET` |
| Auth | None |
| CORS | Not needed for `<img>` tags |
| Content-Type | The image type, for example `image/gif` |

## Request

### Headers

None are required.

### Query parameters

None. The section ID and file name go in the path.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The image |

### Example

`/info-sections/images/f9bb2722-8263-443a-b7a0-992c21eb1160/737522bb-411c-442d-b3e0-79e6ba5f88cf.gif` returned a 1080 × 800 animated GIF of about 1.3 MB.

### Fields that matter

- `sectionId`: the `id` of the section from [GetInfoSections](GetInfoSections.md).
- The `content` HTML in [GetInfoSections](GetInfoSections.md) refers to images with a relative path starting `/administration-service/api/info-sections/images/`. The website prefixes it with `https://transport-apim-main.azure-api.net`. Do the same.

## Notes

- The images are large GIFs. Load them only when the section is shown.
- The English and Bulgarian FAQ sections use different image files.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
