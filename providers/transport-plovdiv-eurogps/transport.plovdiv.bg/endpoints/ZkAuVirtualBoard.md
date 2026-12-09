# ZkAuVirtualBoard

- Provider: `transport-plovdiv-eurogps`
- Host: `transport.plovdiv.bg`
- What it does: picks a stop the way a map click does, so the server fills in the virtual board with upcoming arrivals.
- Status: Partial. The three requests below worked, but the arrivals rows never arrived in our test.

| | |
|---|---|
| URL | `http://transport.plovdiv.bg/zkau` |
| Method | `POST` |
| Auth | Cookie / session (`JSESSIONID` from [GetDesktopPage](GetDesktopPage.md)) |
| CORS | Not tested. The page calls it from the same site. |
| Content-Type | Request `application/x-www-form-urlencoded;charset=UTF-8`, response `text/plain;charset=UTF-8` (JSON-like ZK commands) |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Cookie` | `JSESSIONID=<session>` | Yes | |
| `ZK-SID` | `1`, `2`, `3`, ... | Probably | A counter, one higher on each request |
| `Content-Type` | `application/x-www-form-urlencoded;charset=UTF-8` | Yes | |

### Query parameters

None.

### Body

Form fields for one ZK event. When a user clicks a stop on the map, the page sends these in order (`map_select_marker` in `/js/map.js`):

| Step | `cmd_0` | `uuid_0` | `data_0` |
|---|---|---|---|
| 1 | `onChange` | the `clear_search` textbox | `{"value":"191","start":0}` |
| 2 | `onChange` | the `marker` textbox | `{"value":"191","start":0}` |
| 3 | `onSelect` | the `stops_list_list` listbox | `{"items":["<item uuid>"],"reference":"<item uuid>","clearFirst":false,"which":1}` |

Every request also has `dtid=<desktop id>`. `191` is the stop's internal `id`.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | ZK command list |

### Example

Step 2's full response (about 0.5 KB). The server tells the page which list item to select and to fire step 3:

```json
{"rs":[["script",["lists_resize(null)"]],["setAttr",[{$u:'sZ9Po'},"label","ИЗБЕРЕТЕ СПИРКА"]],["setAttr",[{$u:'sZ9Pt'},"selectedItem",{$u:'sZ9P2t'}]],["script",["zk.Widget.$('$stops_list_list').fireOnSelect()"]]],"rid":2}
```

Some `setAttr` commands are left out. Step 1 returned about 140 KB: `rm` commands for all 533 stop rows, then the same rows re-added, each with stop number, name, and lines. Step 3 returned `map_select_id(191)` and reset the arrivals listbox (`resetDataLoader`).

### Fields that matter

- `rs`: the list of commands. `setAttr` changes a widget, `rm` removes one, `script` runs JavaScript on the page, and `outer` replaces a widget's HTML.
- `$u`: a widget UUID.
- `rid`: the response number. It went up by one with each request.
- The arrivals listbox's columns, from the page: line number, minutes until arrival, arrival time, and final stop ("номер на линия", "след колко време ще бъде на спирката", "час на пристигане", "крайна спирка по маршрута").

## Notes

- Unknown: the request that loads the arrivals rows. After step 3 the server reset the list's data loader, so the browser probably sends one more ZK request (likely an `onDataLoading` event) to fetch the rows. We didn't capture it. Our test ran at about 23:45 local time, when there may have been no arrivals anyway.
- To finish this page, capture the `/zkau` requests in the browser's developer tools while clicking a stop during the day.
- The ZK protocol is internal to the framework. Expect changes if the site is ever updated.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
