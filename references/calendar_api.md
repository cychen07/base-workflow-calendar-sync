# 日历 API 操作参考

> 全部命令基于 [`lark-cli`](https://github.com/larksuite/cli)，跨平台可执行。

## 查询日历列表

```bash
lark-cli calendar calendars list --as user
```

返回示例：
```json
{
  "data": {
    "calendar_list": [
      {
        "calendar_id": "feishu.cn_vI3XJuVIBLjYaTxFmYuvhd@group.calendar.feishu.cn",
        "summary": "Base 部门日历",
        "type": "shared",
        "role": "owner"
      }
    ]
  }
}
```

按名称筛选：
```bash
lark-cli calendar calendars list --as user \
  -q '.data.calendar_list[] | select(.summary == "Base 部门日历")'
```

常用日历：
| 日历名称 | 典型 ID 特征 |
|----------|-------------|
| 个人日历 | `primary` 或邮箱格式 |
| Base 部门日历 | `feishu.cn_xxx@group.calendar.feishu.cn` |
| 共享日历 | `feishu.cn_xxx@group.calendar.feishu.cn` |

## 创建日历事件

```bash
lark-cli calendar +create --as user \
  --calendar-id "<calendar_id>" \
  --summary "事件标题" \
  --start "2026-05-18T18:00:00+08:00" \
  --end "2026-05-18T18:30:00+08:00" \
  --description "事件描述"
```

参数说明：
| 参数 | 说明 | 格式 |
|------|------|------|
| `--summary` | 事件标题 | 字符串 |
| `--start` | 开始时间 | ISO 8601 带时区 |
| `--end` | 结束时间 | ISO 8601 带时区 |
| `--calendar-id` | 日历 ID（默认 primary） | 从列表查询获取 |
| `--description` | 事件描述（可选） | 字符串 |
| `--attendee-ids` | 邀请的与会人，逗号分隔 | 支持 `ou_*` / `oc_*` / `omm_*` |
| `--rrule` | 重复规则（可选） | RFC 5545 |

返回示例：
```json
{
  "code": 0,
  "data": {
    "event": {
      "event_id": "4e868ef0-d49a-438d-a676-fbec9203ff70_0",
      "summary": "灰度 A1A2A3 【 Feed Inbox 】",
      "start_time": {"timestamp": "1779098400"},
      "end_time":   {"timestamp": "1779100200"}
    }
  }
}
```

提取 `event_id`：
```bash
EVENT_ID=$(lark-cli calendar +create --as user \
  --calendar-id "..." --summary "..." \
  --start "2026-05-18T18:00:00+08:00" \
  --end   "2026-05-18T18:30:00+08:00" \
  -q '.data.event.event_id' | tr -d '"')
```

## 删除日历事件

```bash
# 推荐：原生子命令
lark-cli calendar events delete --as user \
  --params '{"calendar_id":"<calendar_id>","event_id":"<event_id>","need_notification":false}'

# 等价：通用 API 调用
lark-cli api DELETE \
  /open-apis/calendar/v4/calendars/<calendar_id>/events/<event_id> \
  --as user \
  --params '{"need_notification":"false"}'
```

## 查询日历事件

```bash
lark-cli calendar events list --as user \
  --params '{"calendar_id":"<calendar_id>","start_time":"<unix_seconds>","end_time":"<unix_seconds>"}'
```

或使用更明确的视图查询：
```bash
lark-cli calendar events instance_view --as user \
  --params '{"calendar_id":"<calendar_id>","start_time":"1779062400","end_time":"1779148800"}'
```

## 查看今日 / 近期日程

```bash
lark-cli calendar +agenda --as user
```

## 智能时段推荐（lark-cli 内建）

```bash
lark-cli calendar +suggestion --as user \
  --calendar-id "<calendar_id>" \
  --date "2026-05-18" \
  --duration 30
```

## 查询忙闲

```bash
lark-cli calendar +freebusy --as user \
  --user-ids "ou_xxx,ou_yyy" \
  --time-min "2026-05-18T00:00:00+08:00" \
  --time-max "2026-05-18T23:59:59+08:00"
```

## 时间格式转换（跨平台）

```bash
# GNU date（Linux）
date -d "2026-05-18 18:00:00" +%s        # → 1779098400
date -Iseconds -d @1779098400            # → 2026-05-18T18:00:00+08:00

# BSD date（macOS 默认）
date -j -f "%Y-%m-%d %H:%M:%S" "2026-05-18 18:00:00" "+%s"
date -j -r 1779098400 "+%Y-%m-%dT%H:%M:%S%z"

# 跨平台兼容写法
ts() { date -j -f "%Y-%m-%d %H:%M:%S" "$1" "+%s" 2>/dev/null || date -d "$1" +%s; }
ts "2026-05-18 18:00:00"
```

也可以直接用 Python（最稳）：
```bash
python3 -c "import datetime; print(int(datetime.datetime.fromisoformat('2026-05-18T18:00:00+08:00').timestamp()))"
```

## 常见问题

### 1. 权限不足

```
{"code": 99991663, "msg": "access denied"}
```
解决：检查对日历的 role 是否为 `owner` 或 `writer`；首次使用执行 `lark-cli auth login`，并确认应用已授权对应 scope（`calendar:calendar`、`calendar:event` 等）。

### 2. 时间格式错误

确保 `--start/--end` 为 ISO 8601 且带时区：
- `2026-05-18T18:00:00+08:00`
- 不能是 `2026-05-18 18:00:00` 或 `2026/05/18 18:00`

### 3. 日历 ID 格式

- 个人日历：`primary`
- 共享日历：`feishu.cn_xxx@group.calendar.feishu.cn`
- Google 日历：`xxx@group.calendar.google.com`

### 4. 想看完整 OpenAPI 参数

```bash
lark-cli schema calendar.events.create --format pretty
```
