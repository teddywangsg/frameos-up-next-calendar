# FrameOS Up Next · 6-Color E-Ink Calendar Panel

[简体中文](README.zh-CN.md) | **English**

A calendar scene for FrameOS ESP32-S3 frames (e.g. Seeed reTerminal E1002, 800×480 6-color e-ink). All iCal merging happens locally on the device — no third-party merge service required.

## Features

- **Local iCal merge**: `mergeIcal` app fetches multiple iCal feeds on-device, deduplicates by `UID + DTSTART`, merges into one VCALENDAR for the `parse` node (RRULE expansion); 900 s cache.
- **Chinese glyphs**: SD card `fonts/NotoSansCJKsc-Regular.ttf` (Noto Sans CJK SC subset, all 6,763 GB2312 Hanzi + punctuation, 7,546 glyphs).
- **Status bar**: full English date centered; left: thermometer + droplet (onboard SHT4x, firmware 2026.12.9+); right: signal-tier WiFi + color battery pill; all vertically center-aligned.
- **No truncation**: all text wraps and shrinks adaptively to fit — no `truncate` / `line-clamp`.
- **Vivid wallpaper**: FrameOS official AI gallery rotates 5 high-saturation categories hourly, random image per render.
- **Two-day UP NEXT horizon**: only today's and tomorrow's upcoming events; ended events and later days are excluded.
- **Scheduled wakeups**: wakes on event start/end or midnight, capped at the scene's 3600 s interval (no per-minute polling).
- **Day paging**: view today and future days only; never goes before today.

## Physical Buttons (short press only; long press disabled)

| Button | Short press |
|---|---|
| REFRESH | Back to today, refresh data and wallpaper |
| LEFT | Next day |
| RIGHT | Previous day, stops at today |

Cloud `event_map: []` and `voice_chat: false` disable all long-press actions.

## Deploy with the official FrameOS MCP (recommended)

Your AI agent (Alma, Claude Desktop, Cursor, or any MCP client) can install this scene on your own FrameOS frame through FrameOS's official MCP server — no manual JSON editing required.

### 1. Get your FrameOS API token

Sign in to FrameOS Cloud, open your account/API settings, and copy your personal API token. Treat it as a private secret: **never commit it to a repo or paste it into a public chat.**

### 2. Configure the official MCP server

Add the official Streamable HTTP endpoint to your MCP client config (for Alma, `~/.config/alma/mcp.json`; other clients use their equivalent `mcpServers` block):

```json
{
  "mcpServers": {
    "FrameOS": {
      "url": "https://cloud.frameos.net/api/mcp",
      "headers": {
        "Authorization": "<YOUR_FRAMEOS_API_TOKEN>"
      }
    }
  }
}
```

Standard MCP clients negotiate the protocol (`2025-03-26`) automatically. If you write a raw HTTP client, include `MCP-Protocol-Version: 2025-03-26` and a `User-Agent` header, otherwise the endpoint returns 403.

### 3. Give your agent a one-line prompt

> Use the official FrameOS MCP to deploy this repo's `scene.json` as a private scene on my FrameOS frame, install it on my frame, then configure the `iCal URLs` field from the calendar addresses I give you.

### 4. What the agent does

| Step | MCP tool | Purpose |
|---|---|---|
| 1 | `frameos__frames_list` | Find your `frame_id` (keep it private) |
| 2 | `frameos__scene_create` with `name` and `scenes` = contents of `scene.json` | Create a private scene from the redacted JSON |
| 3 | `frameos__frame_scene_install(frame_id, scene_id, confirm: true)` | Install the scene on your frame |
| 4 | `frameos__frame_scene_activate(frame_id, scene_id, confirm: true, state: {"icalUrls": "<your URLs, one per line>", "clock": "12h"})` | Seed the public fields on first install |
| 5 | `frameos__frame_get(frame_id)` | Verify `deploy_progress.status == "done"` and `assigned_checksum == scenes_checksum` |

`state` in `frame_scene_activate` is **seed-only**: it fills missing fields on the device and never overwrites existing values. To change settings later, edit them in the scene's **Scene control** in the FrameOS web UI.

### 5. Configure your calendars

Open the scene's **Scene control** and edit the `iCal URLs` multiline box, **one URL per line**:

- Public holiday example: `https://calendar.google.com/calendar/ical/en.singapore%23holiday%40group.v.calendar.google.com/public/basic.ics`
- Private Google Calendar: Google Calendar → Settings → Integrate with external apps → "Secret address in iCal format". **Never share this URL publicly.**

### 6. Optional: Chinese font and long-press lock

- Copy `fonts/NotoSansCJKsc-Regular.ttf` into `fonts/` on the frame's microSD card (ESP32 reads TrueType `.ttf` in `{assets}/fonts/` in place, not OTF), then **fully reboot** the frame to rescan fonts. First cold render is slow (~2 min, paged reads of the 2 MB TTF); subsequent renders are faster with the page cache.
- To disable long press: `frameos__frame_settings_update` with `{"event_map": [], "voice_chat": false}`.

### Notes for agents

- Deploy as a **single scene** first; ESP32-S3 frames can reject pushing two full scene payloads at once.
- Changing a scene's runtime `id` isolates its `last_state` under a new key — always re-seed `icalUrls`, `clock`, `refreshInterval` when changing runtime id.
- `scene_image_add` / `scene_image_remove` / `scene_rename` each publish a new version; follow with `frame_scene_update` so the device stays in sync.

## Files

- `scene.json` — full FrameOS scenes JSON, ready to deploy (redacted; iCal URLs are placeholders)
- `fonts/NotoSansCJKsc-Regular.ttf` — Chinese TrueType subset, verified with FrameOS `font_for_card.py --check` for in-place paged reading

## Font License

Noto Sans CJK SC is licensed under the SIL Open Font License 1.1 — https://scripts.sil.org/OFL . This repo includes a fontTools-subsetted TrueType conversion.
