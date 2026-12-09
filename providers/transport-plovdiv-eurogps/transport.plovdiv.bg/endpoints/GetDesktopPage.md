# GetDesktopPage

- Provider: `transport-plovdiv-eurogps`
- Host: `transport.plovdiv.bg`
- What it does: returns the app's main page, which carries the full stop list as JSON and the IDs needed for ZK requests.
- Status: Documented

| | |
|---|---|
| URL | `http://transport.plovdiv.bg/desktop` (reached through the redirect from `/`) |
| Method | `GET` |
| Auth | Cookie / session |
| CORS | Not applicable (an HTML page) |
| Content-Type | `text/html;charset=UTF-8` |

## Request

### Headers

None are required. Keep the `JSESSIONID` cookie for later ZK requests.

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 302 | From `/`, to `desktop;jsessionid=<session>` |
| 200 | The page, about 200 KB |

### Example

The page builds its widgets in one script call. The parts that matter, shortened:

```js
zkmx([0,'sZ9P_',{dt:'<desktop-id>',cu:'',uu:'/zkau',ru:'/desktop/index.zul'},[
  ...
  ['zul.inp.Textbox','sZ9P51',{id:'stops',visible:false,_value:'[{"id":191,"number":1,"name":"срещу ТЕЦ \"Север\"","lat":42.18241,"lng":24.7384}, ...]'},[]],
  ...
]])
```

Three of 533 stops, parsed from the `stops` value:

```json
[
  { "id": 191, "number": 1, "name": "срещу ТЕЦ \"Север\"", "lat": 42.18241, "lng": 24.7384 },
  { "id": 190, "number": 2, "name": "Петрол", "lat": 42.17848, "lng": 24.74055 },
  { "id": 189, "number": 3, "name": "\"Мототехника\"", "lat": 42.17496, "lng": 24.74158 }
]
```

### Fields that matter

- The hidden textbox with `id:'stops'` holds the stop list as a JSON string in `_value`. Unescape `\'` and `\\` before parsing it.
- Stop `id`: the internal ID the ZK requests use. `number`: the stop number shown to riders. `lat`, `lng`: coordinates.
- `dt:'z_...'` in the first `zkmx` call: the desktop ID for [ZkAuVirtualBoard](ZkAuVirtualBoard.md). `uu:'/zkau'` is where ZK requests go.
- Widget UUIDs, such as the hidden textboxes `clear_search` and `marker` and the listbox `stops_list_list`, appear as `['zul.inp.Textbox','sZ9Pr',{id:'clear_search',...}]`. Read them from the page each time.
- The page also renders a stop list table with each stop's number, name, and lines (for example `1, 15, 25, 9`).

## Notes

- The stop list includes depot and test entries at the end, such as `гараж автотранс 1` and `VEM_test`. Filter them out.
- Names are Bulgarian only.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
