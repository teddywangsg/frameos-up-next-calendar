# FrameOS Up Next · 6 色墨水屏日程面板

**简体中文** | [English](README.md)

给 FrameOS ESP32-S3 设备（如 Seeed reTerminal E1002，800×480 6 色 e-ink）用的「Up next」日程场景。所有日历合并都在设备端本地完成，不依赖第三方 iCal 合并服务。

## 功能

- **本地 iCal 合并**：`mergeIcal` app 直接拉取多个 iCal 源，按 `UID + DTSTART` 去重后拼成标准 VCALENDAR，交给 `parse` 节点展开 RRULE；带 900 秒缓存。
- **中文显示**：SD 卡 `fonts/NotoSansCJKsc-Regular.ttf`（思源黑体简体子集，GB2312 全部 6763 汉字 + 标点，7546 字形）。
- **顶部状态栏**：完整英文日期居中；左上温度计 + 水滴（板载 SHT4x 温湿度，需固件 2026.12.9+）；右上信号分档 WiFi + 彩色电量胶囊，三者横向中线对齐。
- **不丢信息**：所有文本自动换行 + 按长度自适应缩小字号，无 `truncate` / `line-clamp`。
- **鲜艳背景**：FrameOS 官方 AI 图库按小时轮换 5 个高饱和分类，每次渲染随机取图。
- **UP NEXT 只看今明两天**：已结束的安排与后天及以后的日程不进入左侧主卡。
- **按计划唤醒**：只在事件开始/结束或跨午夜时唤醒刷新，上限 3600 秒，绝不每分钟轮询。
- **翻天**：只看当天及之后的日程，最早停在今天。

## 物理按键（只保留短按，长按已禁用）

| 按键 | 短按行为 |
|---|---|
| REFRESH | 回到今天 + 刷新数据 + 换背景图 |
| LEFT | 往后翻一天 |
| RIGHT | 往前翻一天，最早停在今天 |

云端 `event_map: []`、`voice_chat: false` 已禁用所有长按映射。

## 用官方 FrameOS MCP 部署（推荐）

你的 AI agent（Alma、Claude Desktop、Cursor 或任何 MCP 客户端）可以通过 **FrameOS 官方 MCP** 直接把本场景部署到自己的 FrameOS 设备，无需手改 JSON。

### 1. 获取 FrameOS API token

登录 FrameOS Cloud，在账户/API 设置里复制个人 API token。请当作私密凭据保管：**不要提交到仓库，也不要粘贴到公开聊天。**

### 2. 在 agent 里配置官方 MCP

把官方 Streamable HTTP 端点加进 MCP 客户端配置（Alma 是 `~/.config/alma/mcp.json`，其他客户端用对应的 `mcpServers` 配置块）：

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

标准 MCP 客户端会自动协商协议（`2025-03-26`）。如果手写 HTTP 客户端，需要带 `MCP-Protocol-Version: 2025-03-26` 和 `User-Agent` 请求头，否则返回 403。

### 3. 给 agent 一句话指令

> 用官方 FrameOS MCP 把本仓库的 `scene.json` 部署成我的私有场景，安装到我的 FrameOS 设备上，然后按我提供的 iCal 地址配置 `iCal URLs`。

### 4. agent 会执行的操作

| 步骤 | MCP 工具 | 作用 |
|---|---|---|
| 1 | `frameos__frames_list` | 找到你的 `frame_id`（不要公开） |
| 2 | `frameos__scene_create`，`name` 自定、`scenes` 填 `scene.json` 内容 | 从脱敏 JSON 创建私有场景 |
| 3 | `frameos__frame_scene_install(frame_id, scene_id, confirm: true)` | 安装到设备 |
| 4 | `frameos__frame_scene_activate(frame_id, scene_id, confirm: true, state: {"icalUrls": "<你的地址，一行一个>", "clock": "12h"})` | 首次安装时播种公开字段 |
| 5 | `frameos__frame_get(frame_id)` | 确认 `deploy_progress.status == "done"` 且 `assigned_checksum == scenes_checksum` |

`frame_scene_activate` 的 `state` 是**播种（seed）语义**：只填补设备上缺失的字段，不会覆盖已有值。后续改配置请在 FrameOS 网页的 **Scene control** 里改。

### 5. 填自己的日历

打开场景的 **Scene control**，在 `iCal URLs` 多行输入框里填入自己的 iCal 地址，**一行一个**：

- 公开节假日示例：`https://calendar.google.com/calendar/ical/en.singapore%23holiday%40group.v.calendar.google.com/public/basic.ics`
- 私密 Google 日历：Google 日历 → 设置 → 与设备同步 → 复制「Secret address in iCal format」，**不要公开分享这个地址**。

### 6. 可选：中文字体与禁用长按

- 把 `fonts/NotoSansCJKsc-Regular.ttf` 放到设备 microSD 卡的 `fonts/` 目录（ESP32 只读 `{assets}/fonts/` 下的 TrueType `.ttf`，不读 OTF），然后**完整重启设备**刷新字体列表。首次冷启动渲染会慢（约 2 分钟逐页读 2 MB 字体），之后有页缓存会快很多。
- 禁用长按：`frameos__frame_settings_update` 设置 `{"event_map": [], "voice_chat": false}`。

### 给 agent 的注意事项

- 先**单场景**部署；ESP32-S3 设备一次推送两个完整场景可能触发 payload 超限。
- 修改场景的 runtime `id` 会让 `last_state` 落到新 key，改动时务必重新播种 `icalUrls`、`clock`、`refreshInterval`。
- `scene_image_add` / `scene_image_remove` / `scene_rename` 都会生成新版本，之后要补一次 `frame_scene_update` 保持设备同步。

## 文件

- `scene.json` — 完整 FrameOS scenes JSON，可直接部署（已脱敏，iCal URLs 为占位符）
- `fonts/NotoSansCJKsc-Regular.ttf` — 中文 TrueType 字体子集，已用 FrameOS 官方 `font_for_card.py --check` 校验可逐页读取

## 字体许可

Noto Sans CJK SC 基于 SIL Open Font License 1.1，详见 https://scripts.sil.org/OFL 。本仓库提供的是经 fontTools 子集化的 TrueType 转换版本。
