# FrameOS Up Next · 6 色墨水屏日程面板

**简体中文** | [English](README.md)

给 FrameOS ESP32-S3 设备（如 Seeed reTerminal E1002，800×480 6 色 e-ink）用的「Up next」日程场景。所有日历合并都在设备端本地完成，不依赖第三方 iCal 合并服务。

## 功能

- **本地 iCal 合并**：`mergeIcal` app 直接拉取多个 iCal 源，按 `UID + DTSTART` 去重后拼成标准 VCALENDAR，交给 `parse` 节点展开 RRULE；带 900 秒缓存。
- **中文显示**：SD 卡 `fonts/NotoSansCJKsc-Regular.ttf`（思源黑体简体子集，GB2312 全部 6763 汉字 + 标点，7546 字形）。
- **顶部状态栏**：完整英文日期居中；左上温度计 + 水滴（板载 SHT4x 温湿度，需固件 2026.12.9+）；右上信号分档 WiFi + 彩色电量胶囊，三者横向中线对齐。
- **不丢信息**：所有文本自动换行 + 按长度自适应缩小字号，无 `truncate` / `line-clamp`。
- **鲜艳背景**：FrameOS 官方 AI 图库按小时轮换 5 个高饱和分类，每次渲染随机取图。
- **翻天**：只看当天及之后的日程，最早停在今天。

## 物理按键（只保留短按，长按已禁用）

| 按键 | 短按行为 |
|---|---|
| REFRESH | 回到今天 + 刷新数据 + 换背景图 |
| RIGHT | 往后翻一天 |
| LEFT | 往前翻一天，最早停在今天 |

云端 `event_map: []`、`voice_chat: false` 已禁用所有长按映射。

## 安装

1. **中文字体**：把 `fonts/NotoSansCJKsc-Regular.ttf` 放到设备 microSD 卡的 `fonts/` 目录（ESP32 只读 `{assets}/fonts/` 下的 TrueType `.ttf`，不读 OTF），然后**完整重启设备**刷新字体列表。首次冷启动渲染会慢（约 2 分钟逐页读 2 MB 字体），之后有页缓存会快很多。
2. **导入场景**：把 `scene.json` 导入你的 FrameOS（云端场景导入或对应 API），激活为当前场景。
3. **填自己的日历**：编辑 `scene.json` 中 `merge` 节点的 `data.config.urls`（JSON 字符串数组），换成你自己的 iCal 地址：
   - 公开节假日：`https://calendar.google.com/calendar/ical/en.singapore%23holiday%40group.v.calendar.google.com/public/basic.ics`
   - 私密 Google 日历：Google 日历 → 设置 → 与设备同步 → 复制「Secret address in iCal format」，**不要公开分享这个地址**。
4. **禁用长按**（可选）：云端 `frame_settings_update` 设置 `{"event_map": [], "voice_chat": false}`。

## 文件

- `scene.json` — 完整 FrameOS scenes JSON，可直接导入（已脱敏，URL 为占位符）
- `fonts/NotoSansCJKsc-Regular.ttf` — 中文 TrueType 字体子集，已用 FrameOS 官方 `font_for_card.py --check` 校验可逐页读取

## 字体许可

Noto Sans CJK SC 基于 SIL Open Font License 1.1，详见 https://scripts.sil.org/OFL 。本仓库提供的是经 fontTools 子集化的 TrueType 转换版本。
