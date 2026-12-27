# FrameOS Up Next · 6-Color E-Ink Calendar Panel

[简体中文](README.zh-CN.md) | **English**

A calendar scene for FrameOS ESP32-S3 frames (e.g. Seeed reTerminal E1002, 800×480 6-color e-ink). All iCal merging happens locally on the device — no third-party merge service required.

## Features

- **Local iCal merge**: `mergeIcal` app fetches multiple iCal feeds on-device, deduplicates by `UID + DTSTART`, merges into one VCALENDAR for the `parse` node (RRULE expansion); 900 s cache.
- **Chinese glyphs**: SD card `fonts/NotoSansCJKsc-Regular.ttf` (Noto Sans CJK SC subset, all 6,763 GB2312 Hanzi + punctuation, 7,546 glyphs).
- **Status bar**: full English date centered; left: thermometer + droplet (onboard SHT4x, firmware 2026.12.9+); right: signal-tier WiFi + color battery pill; all vertically center-aligned.
- **No truncation**: all text wraps and shrinks adaptively to fit — no `truncate` / `line-clamp`.
- **Vivid wallpaper**: FrameOS official AI gallery rotates 5 high-saturation categories hourly, random image per render.
- **Day paging**: view today and future days only; never goes before today.

## Physical Buttons (short press only; long press disabled)

| Button | Short press |
|---|---|
| REFRESH | Back to today, refresh data and wallpaper |
| RIGHT | Next day |
| LEFT | Previous day, stops at today |

Cloud `event_map: []` and `voice_chat: false` disable all long-press actions.

## Installation

1. **Chinese font**: copy `fonts/NotoSansCJKsc-Regular.ttf` into `fonts/` on the microSD card (ESP32 reads TrueType `.ttf` in `{assets}/fonts/` in place, not OTF), then **fully reboot** the frame to rescan fonts. First cold render is slow (~2 min, paged reads of the 2 MB TTF); subsequent renders are faster with the page cache.
2. **Import scene**: import `scene.json` into your FrameOS cloud (or via the corresponding API) and activate it as the current scene.
3. **Configure calendars**: open the scene's **Scene control** and edit the `iCal URLs` multiline box with your own iCal URLs, **one URL per line**:
   - Public holiday: `https://calendar.google.com/calendar/ical/en.singapore%23holiday%40group.v.calendar.google.com/public/basic.ics`
   - Private Google Calendar: Google Calendar → Settings → Integrate with external apps → "Secret address in iCal format". **Never share this URL publicly.**
4. **Disable long press (optional)**: set `{"event_map": [], "voice_chat": false}` via cloud `frame_settings_update`.

## Files

- `scene.json` — full FrameOS scenes JSON, ready to import (redacted; iCal URLs are placeholders)
- `fonts/NotoSansCJKsc-Regular.ttf` — Chinese TrueType subset, verified with FrameOS `font_for_card.py --check` for in-place paged reading

## Font License

Noto Sans CJK SC is licensed under the SIL Open Font License 1.1 — https://scripts.sil.org/OFL . This repo includes a fontTools-subsetted TrueType conversion.
