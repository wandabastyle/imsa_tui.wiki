# WEC SignalR Field Map

Reference for WEC live timing payloads from the Griiip/Azure SignalR stack and REST bootstrap endpoints.

## Transport and Bootstrap Flow

1. `POST https://insights.griiip.com/live-session-stream/negotiate?negotiateVersion=1`
2. Connect websocket to the returned Azure SignalR URL using `access_token` query parameter.
3. Send SignalR JSON handshake frame: `{"protocol":"json","version":1}` followed by record separator (`\u001e`).
4. Resolve active `sid` from `GET https://insights.griiip.com/meta/sessions-schedule-live`.
5. Join SignalR groups: `SID-<sid>-<channel>` for:
   - `session-info`
   - `session-clock`
   - `race-flags`
   - `participants`
   - `ranks`
   - `gaps`
   - `laps`
   - `sectors`
6. Consume `lv-*` invocation events as deltas and merge into adapter state.
7. Bootstrap state once from REST endpoints:
   - `/live/session-info/<sid>`
   - `/live/session-clock/<sid>`
   - `/live/race-flags/<sid>`
   - `/live/participants/<sid>`
   - `/live/ranks/<sid>`
   - `/live/gaps/<sid>`
   - `/live/laps/<sid>`
   - `/live/sectors/<sid>`

## Header Mapping Used by App

| Header field | Source payload field(s) | Notes |
| --- | --- | --- |
| `session_name` | `session-info.sessionName` | Used as-is. |
| `session_type_raw` | `session-info.sessionType` | Used for gap logic context in UI. |
| `event_name` | `session-info.eventName` | Used as-is. |
| `track_name` | `session-info.trackName` | Used as-is. |
| `flag` | `race-flags[].flag` (latest), fallback `session-info.connectionStatus` | Normalized to title-case status labels. |
| `day_time` | `session-clock.tsNow` | Compact ISO time string (time component only). |
| `time_to_go` | `session-clock.elapsedTimeMillisNow` | Rendered as `HH:MM:SS` or `MM:SS`. |
| `class_colors` | `session-info.sessionClasses[].classColor` | Stored as class swatches; WEC row text uses this color. |

## Entry Mapping Used by App

Rows are keyed by `pid` (preferred) or `carNumber` and updated incrementally per channel.

| `TimingEntry` field | Primary source field(s) | Notes |
| --- | --- | --- |
| `position` | `ranks.overallPosition` | Overall order. |
| `car_number` | `*.carNumber` | Preserved with leading zeros. |
| `class_name` | `participants.classId` + `session-info.sessionClasses` | Class ID is resolved to display name (`HYPER`, `LMGT3`, ...). |
| `class_rank` | `ranks.position` | Position within class. |
| `driver` | `participants.drivers[].displayName` matched by `currentDriverId` | Driver casing is normalized for readability. |
| `vehicle` | `participants.manufacturer` | Used as displayed model/manufacturer string. |
| `team` | `participants.teamName` | Feed value is kept as-is. |
| `laps` | `ranks.lapNumber` (fallback `gaps/laps.lapNumber`) | Latest seen lap count. |
| `gap_overall` | `gaps.gapToFirstMillis` / `gaps.gapToFirstLaps` | Time rendered as `+S.mmm`, laps as `+N L`, leader as `-`. |
| `gap_next_in_class` | `gaps.gapToAheadMillis` / `gaps.gapToAheadLaps` | Time rendered as `+S.mmm`, laps as `+N L`, class leader as `-`. |
| `last_lap` | `laps.lapTimeMillis` | Rendered as `M:SS.mmm`. |
| `best_lap` | Min observed `laps.lapTimeMillis` | Rendered as `M:SS.mmm`. |
| `best_lap_no` | `laps.lapNumber` at best lap | Stored as text for table display. |
| `pit` | `laps.isEndedInPit` / `laps.isStartedInPit` | Displayed as `Yes` / `No`. |
| `sector_1..sector_3` | `sectors.sectorTimeMillis` by `sectorNumber` | Latest sector times per car, rendered as `SS.mmm` or `M:SS.mmm`. |

## SignalR Event Types Observed

- Handshake ack: `{}`
- Invocation: `type = 1`, with targets such as `lv-ranks`, `lv-gaps`, `lv-laps`, `lv-sectors`, `lv-participants`, `lv-session-info`, `lv-session-clock`, `lv-race-flags`
- Completion: `type = 3` (used for `JoinGroup` responses)
- Ping: `type = 6`
- Close: `type = 7`

## Quick Validation Workflow

Resolve active session ID:

```bash
python3 -c "import requests; print(requests.get('https://insights.griiip.com/meta/sessions-schedule-live', timeout=10).json()[0]['sid'])"
```

Inspect class metadata and colors:

```bash
python3 -c "import requests; sid=requests.get('https://insights.griiip.com/meta/sessions-schedule-live', timeout=10).json()[0]['sid']; print(requests.get(f'https://insights.griiip.com/live/session-info/{sid}', timeout=10).json()['sessionClasses'])"
```

Inspect sectors payload shape:

```bash
python3 -c "import requests; sid=requests.get('https://insights.griiip.com/meta/sessions-schedule-live', timeout=10).json()[0]['sid']; data=requests.get(f'https://insights.griiip.com/live/sectors/{sid}', timeout=10).json(); print(len(data), list(data[0].keys()) if data else [])"
```

## Notes

- There are no WEC-specific runtime env toggles in this stack.
- If payload keys change, update this page and keep `README.md` links aligned.
