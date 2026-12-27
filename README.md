# FrameOS Up Next · 6 色墨水屏日程面板 / 6-Color E-Ink Calendar Panel

给 FrameOS ESP32-S3 设备（如 Seeed reTerminal E1002，800×480 6 色 e-ink）用的「Up next」日程场景。所有日历合并都在设备端本地完成，不依赖第三方 iCal 合并服务。

A calendar scene for FrameOS ESP32-S3 frames (e.g. Seeed reTerminal E1002, 800×480 6-color e-ink). All iCal merging happens locally on the device — no third-party merge service required.

---

## 功能 / Features

- **本地 iCal 合并 / Local iCal merge**：`mergeIcal` app 直接拉取多个 iCal 源，按 `UID + DTSTART` 去重后拼成标准 VCALENDAR，交给 `parse` 节点展开 RRULE；带 900 秒缓存。 / Fetches multiple iCal feeds on-device, deduplicates by `UID + DTSTART`, merges into one VCALENDAR for the `parse` node (RRULE expansion); 900 s cache.
- **中文显示 / Chinese glyphs**：SD 卡 `fonts/NotoSansCJKsc-Regular.ttf`（思源黑体简体子集，GB2312 全部 6763 汉字 + 标点，7546 字形）。 / Noto Sans CJK SC subset on microSD (all 6,763 GB2312 Hanzi + punctuation, 7,546 glyphs).
- **顶部状态栏 / Status bar**：完整英文日期居中；左上温度计 + 水滴（板载 SHT4x 温湿度，需固件 2026.12.9+）；右上信号分档 WiFi + 彩色电量胶囊，三者横向中线对齐。 / Full English date centered; left: thermometer + droplet (onboard SHT4x, firmware 2026.12.9+); right: signal-tier WiFi + color battery pill; all vertically center-aligned.
- **不丢信息 / No truncation**：所有文本自动换行 + 按长度自适应缩小字号，无 `truncate` / `line-clamp`。 / All text wraps and shrinks adaptively to fit — no `truncate` / `line-clamp`.
- **鲜艳背景 / Vivid wallpaper**：FrameOS 官方 AI 图库按小时轮换 5 个高饱和分类，每次渲染随机取图。 / FrameOS official AI gallery rotates 5 high-saturation categories hourly, random image per render.
- **翻天 / Day paging**：只看当天及之后的日程，最早停在今天。 / View today and future days only; never goes before today.

## 物理按键 / Physical Buttons（只保留短按 / short press only，长按已禁用 / long press disabled）

| 按键 / Button | 短按行为 / Short press |
|---|---|
| REFRESH | 回到今天 + 刷新数据 + 换背景图 / Back to today, refresh data and wallpaper |
| RIGHT | 往后翻一天 / Next day |
| LEFT | 往前翻一天，最早停在今天 / Previous day, stops at today |

云端 `event_map: []`、`voice_chat: false` 已禁用所有长按映射。 / Cloud `event_map: []` and `voice_chat: false` disable all long-press actions.

## 安装 / Installation

1. **中文字体 / Chinese font**：把 `fonts/NotoSansCJKsc-Regular.ttf` 放到设备 microSD 卡的 `fonts/` 目录（ESP32 只读 `{assets}/fonts/` 下的 TrueType `.ttf`，不读 OTF），然后**完整重启设备**刷新字体列表。首次冷启动渲染会慢（约 2 分钟逐页读 2 MB 字体），之后有页缓存会快很多。 / Copy the TTF into `fonts/` on the microSD card (ESP32 reads TrueType `.ttf` in `{assets}/fonts/` in place, not OTF), then **fully reboot** the frame to rescan fonts. First cold render is slow (~2 min, paged reads of the 2 MB TTF); subsequent renders are faster with the page cache.
2. **导入场景 / Import scene**：把 `scene.json` 导入你的 FrameOS（云端场景导入或对应 API），激活为当前场景。 / Import `scene.json` into your FrameOS cloud and activate it as the current scene.
3. **填自己的日历 / Configure calendars**：编辑 `scene.json` 中 `merge` 节点的 `data.config.urls`（JSON 字符串数组），换成你自己的 iCal 地址： / Replace `data.config.urls` (a JSON string array) on the `merge` node with your own iCal URLs:
   - 公开节假日 / Public holiday: `https://calendar.google.com/calendar/ical/en.singapore%23holiday%40group.v.calendar.google.com/public/basic.ics`
   - 私密 Google 日历 / Private Google Calendar: Google 日历 → 设置 → 与设备同步 → 复制「Secret address in iCal format」，**不要公开分享这个地址**。 / Google Calendar → Settings → Integrate with external apps → "Secret address in iCal format". **Never share this URL publicly.**
4. **禁用长按（可选）/ Disable long press (optional)**：云端 `frame_settings_update` 设置 `{"event_map": [], "voice_chat": false}`。 / Set `{"event_map": [], "voice_chat": false}` via cloud `frame_settings_update`.

## 文件 / Files

- `scene.json` — 完整 FrameOS scenes JSON，可直接导入（已脱敏，URL 为占位符） / Full FrameOS scenes JSON, ready to import (redacted; URLs are placeholders)
- `fonts/NotoSansCJKsc-Regular.ttf` — 中文 TrueType 字体子集，已用 FrameOS 官方 `font_for_card.py --check` 校验可逐页读取 / Chinese TrueType subset, verified with FrameOS `font_for_card.py --check` for in-place paged reading

## 字体许可 / Font License

Noto Sans CJK SC 基于 SIL Open Font License 1.1 / licensed under SIL OFL 1.1 — https://scripts.sil.org/OFL 。本仓库提供的是经 fontTools 子集化的 TrueType 转换版本 / This repo includes a fontTools-subsetted TrueType conversion.
