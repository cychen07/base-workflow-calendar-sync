---
name: base-workflow-calendar-sync
label: Base需求日历联动
description: 在 Base 多维表格中自动化创建需求-任务-日历的完整联动流程。适用于需要在 Base 中管理需求、关联任务并同步到飞书日历的场景。触发场景包括："给 XX 需求创建日历"、"帮 XX 排期"、"创建需求并同步到日历"、"在 Base 里建需求并创建日程"、"为 XX 需求安排 XX 任务"、"XX 需求排期到 XX 日期"等。自动完成需求创建、任务关联、日历事件创建及 ID 回写，支持需求存在性检查、智能时段分配。基于通用的 lark-cli，可在任意终端 / 平台运行。
---

# Base 需求日历联动

## 概述

本 Skill 实现 Base 多维表格与飞书日历的自动化联动，支持以下完整流程：

1. **创建需求记录** → 在「套件需求 list」表中创建需求
2. **创建任务记录** → 在「关键任务日历」表中创建任务并双向关联需求
3. **创建日历事件** → 在指定日历（如 Base 部门日历）上创建日程
4. **回写日历 ID** → 将日历事件 ID 自动回写到任务记录的【日程ID】字段

> 本 Skill 全部基于通用的 `lark-cli`（飞书开放平台官方 CLI），不依赖任何平台内置工具，可在 macOS / Linux / Windows 任意终端中运行。

## 前置条件

> 本 Skill 面向飞书用户，**默认假设用户已登录飞书**。所以**优先做环境探测，不要无脑弹出 init/login**——只有探测失败时才回退到引导初始化。

### Step 0：环境探测（必做，无感知）

执行任何业务命令前，按下面顺序检查；只要前一步通过就立刻进入正式流程，不要打扰用户。

```bash
# 0.1 检查 CLI 是否已安装
command -v lark-cli >/dev/null 2>&1 || {
  echo "未安装 lark-cli，请先执行：brew install larksuite/tap/lark-cli  或  npm i -g @larksuite/lark-cli"
  exit 1
}

# 0.2 检查应用配置是否已就绪（appId 存在即可）
APP_ID=$(lark-cli config show --format json 2>/dev/null | jq -r '.appId // empty')
if [ -z "$APP_ID" ]; then
  echo "首次使用，需要绑定飞书应用：lark-cli config init"
  # 仅此时引导用户执行 config init
  exit 1
fi

# 0.3 检查用户登录状态
STATUS=$(lark-cli auth status --format json 2>/dev/null)
TOKEN_STATUS=$(echo "$STATUS" | jq -r '.tokenStatus // "missing"')
USER_OPENID=$(echo "$STATUS" | jq -r '.userOpenId // empty')
USER_NAME=$(echo "$STATUS"   | jq -r '.userName   // empty')

case "$TOKEN_STATUS" in
  valid|needs_refresh)
    # ✅ 已登录（needs_refresh 时 CLI 下次调用会自动续期，无需打扰用户）
    echo "已登录飞书：$USER_NAME ($USER_OPENID)，直接进入流程"
    ;;
  *)
    # ❌ 未登录 / token 失效不可续期，才提示登录
    echo "需要登录飞书：lark-cli auth login"
    exit 1
    ;;
esac
```

可能的 `tokenStatus` 取值：
| 取值 | 含义 | 处理 |
|------|------|------|
| `valid` | 仍在有效期内 | 直接用 |
| `needs_refresh` | access_token 过期，但 refresh_token 还有效 | **直接用**（CLI 调下一条命令时自动续期） |
| `expired` / `missing` / `revoked` | 必须重新登录 | 提示用户 `lark-cli auth login` |

> 关键点：**`needs_refresh` 不要拦截**，否则会出现"用户明明刚才还在用飞书，却被你强制再登录一次"的尴尬体验。

### Step 0.5：选择身份（可选）

```bash
# 默认 defaultAs 通常是 user，本 skill 也优先用 user 身份
# 如果有多账号，可指定具体的 user
lark-cli auth list --format json | jq '.[].userName'
```

### 安装与首次初始化（仅给"完全没用过 lark-cli"的用户）

```bash
# 1. 安装（任选其一）
brew install larksuite/tap/lark-cli            # macOS
npm install -g @larksuite/lark-cli             # Node.js

# 2. 首次绑定应用 + 登录（只需一次）
lark-cli config init      # 输入 App ID / Secret，选择 brand=feishu
lark-cli auth login       # 浏览器扫码登录，复用本机已登录的飞书会话

# 3. （可选）给 AI Agent 安装相关 Skill
npx skills add larksuite/cli -s lark-base -y
npx skills add larksuite/cli -s lark-calendar -y
```

> 所有命令都支持 `--as user`（用户身份）或 `--as bot`（应用身份），按场景选择。本 Skill 默认 `--as user`。

## 触发词

以下用户表达会触发本 Skill：

| 触发模式 | 示例 |
|----------|------|
| **给 XX 需求创建 XX 日历** | "给 Feed Inbox 需求创建灰度日历" |
| **帮 XX 排期** | "帮 Feed Inbox 排期到 5月18日" |
| **创建需求并同步到日历** | "创建 Feed Inbox 需求并同步到日历" |
| **在 Base 里建需求并创建日程** | "在 Base 里建 Feed Inbox 需求，创建日程" |
| **为 XX 需求安排 XX 任务** | "为 Feed Inbox 安排灰度 A1A2A3" |
| **XX 需求排期到 XX 日期** | "Feed Inbox 排期到 5月18日" |
| **创建 XX 需求的日程** | "创建 Feed Inbox 的评审日程" |

## 核心流程

### 输入参数

执行本 Skill 需要提供以下信息：

| 参数 | 说明 | 示例 |
|------|------|------|
| **需求名称** | 需求的标题 | 【 Feed Inbox 】 |
| **Owner_PM** | 需求负责人（默认从上下文获取） | 杨倩倩 |
| **任务名称** | 任务的标题（可选，默认"灰度 A1A2A3"） | 灰度 A1A2A3 |
| **日期** | 日程日期（必需） | 2026-05-18 |
| **时间** | 日程时间（可选） | 18:00 |
| **目标日历** | 创建日程的日历名称（默认"Base 部门日历"） | Base 部门日历 |
| **Base URL** | 多维表格的 URL | https://bytedance.larkoffice.com/base/xxx?table=tblxxx |

> Base URL 中的 `base/<base_token>?table=<table_id>` 即为 `--base-token` 与 `--table-id` 参数。

### 智能逻辑

#### 逻辑 1：需求存在性检查

**在执行任何操作前，先检查需求是否已存在（用关键字搜索，无需全表导出）：**

```bash
lark-cli base +record-search --as user \
  --base-token "<base_token>" \
  --table-id "套件需求 list" \
  --json '{"keyword":"<需求名称>","search_fields":["需求名称"],"select_fields":["需求名称","Owner_PM"],"limit":20}' \
  --format json
```

**如果需求已存在：**
- 向用户展示已存在的需求信息（含 `record_id`）
- **询问用户**："发现已有【XX】需求，是复用已有需求创建新任务，还是创建新需求？"
- 选项：
  - **复用已有需求**：使用现有需求的 `record_id` 进行关联
  - **创建新需求**：生成新的需求记录（自动在名称后加序号或时间戳区分）

#### 逻辑 2：智能时段分配

**当用户只提供日期，未提供具体时间时：**

1. **默认起始时间**：18:00
2. **时段间隔**：30 分钟（如 18:00-18:30, 18:30-19:00）
3. **时段容量**：同一时段最多 2 个日程
4. **自动顺延**：第 3 个及以后的日程向后顺延

**时段分配算法：**

```bash
# 1. 查询指定日期已存在的日程
lark-cli calendar events list --as user \
  --params '{"calendar_id":"<calendar_id>","start_time":"<日期开始时间戳>","end_time":"<日期结束时间戳>"}'

# 2. 统计各时段占用情况
# 时段格式：18:00, 18:30, 19:00, 19:30...

# 3. 找到第一个可用时段（占用 < 2）
# 如果 18:00 已有 2 个日程 → 尝试 18:30
# 如果 18:30 已有 2 个日程 → 尝试 19:00
# 以此类推
```

或者直接使用 lark-cli 内建的智能时段建议：

```bash
lark-cli calendar +suggestion --as user \
  --calendar-id "<calendar_id>" \
  --date "2026-05-18" \
  --duration 30
```

**时段分配示例：**

| 用户 | 请求日期 | 分配结果 |
|------|----------|----------|
| 用户 A | 5月18日 | 18:00-18:30 |
| 用户 B | 5月18日 | 18:00-18:30 |
| 用户 C | 5月18日 | 18:30-19:00（顺延） |
| 用户 D | 5月18日 | 18:30-19:00 |
| 用户 E | 5月18日 | 19:00-19:30（顺延） |

**通知用户分配的时段：**
> "5月18日 18:00-18:30 时段已满，已为您自动顺延至 18:30-19:00"

### 执行步骤

#### Step 1: 检查需求存在性

```bash
lark-cli base +record-search --as user \
  --base-token "<base_token>" \
  --table-id "套件需求 list" \
  --json '{"keyword":"<需求名称>","search_fields":["需求名称"],"limit":20}' \
  --format json \
  -q '.data.items'
```

**如果存在**：询问用户复用还是新建
**如果不存在**：继续创建

#### Step 2: 创建需求记录

```bash
lark-cli base +record-batch-create --as user \
  --base-token "<base_token>" \
  --table-id "套件需求 list" \
  --json '{
    "fields": ["需求名称", "Owner_PM"],
    "rows": [
      ["【 <需求名称> 】", [{"id":"<owner_open_id>"}]]
    ]
  }' \
  -q '.data.records[0].record_id'
# → 提取 REQ_RECORD_ID
```

> Owner_PM 为人员字段，需要 `open_id`。可先用 `lark-cli contact +search-user --query "杨倩倩"` 获取。

#### Step 3: 智能时段计算（可选）

```bash
# 如果只提供日期，计算可用时段
if [ -z "$TIME" ]; then
  START_TS=$(date -j -f "%Y-%m-%d %H:%M:%S" "<日期> 00:00:00" "+%s" 2>/dev/null \
              || date -d "<日期> 00:00:00" +%s)
  END_TS=$(date -j -f "%Y-%m-%d %H:%M:%S" "<日期> 23:59:59" "+%s" 2>/dev/null \
            || date -d "<日期> 23:59:59" +%s)

  lark-cli calendar events list --as user \
    --params "{\"calendar_id\":\"<calendar_id>\",\"start_time\":\"$START_TS\",\"end_time\":\"$END_TS\"}" \
    -o /tmp/existing_events.json

  # 分析时段占用情况，找到第一个可用时段
  # 默认从 18:00 开始，每 30 分钟检查一次
  # 返回：START_TIME, END_TIME
fi
```

#### Step 4: 创建任务记录（双向关联到需求）

```bash
lark-cli base +record-batch-create --as user \
  --base-token "<base_token>" \
  --table-id "关键任务日历" \
  --json '{
    "fields": ["【需求】", "【任务】", "日程预计开始时间", "日程预计完成时间"],
    "rows": [
      [
        ["'$REQ_RECORD_ID'"],
        "<任务名称>",
        "<开始时间ISO>",
        "<结束时间ISO>"
      ]
    ]
  }' \
  -q '.data.records[0].record_id'
# → 提取 TASK_RECORD_ID
```

#### Step 5: 创建日历事件

```bash
lark-cli calendar +create --as user \
  --calendar-id "<calendar_id>" \
  --summary "<任务> 【 <需求名称> 】" \
  --start "<开始时间ISO>" \
  --end "<结束时间ISO>" \
  -q '.data.event.event_id'
# → 提取 EVENT_ID
```

#### Step 6: 回写日历 ID 到任务记录

```bash
lark-cli base +record-batch-update --as user \
  --base-token "<base_token>" \
  --table-id "关键任务日历" \
  --json '{
    "record_id_list": ["'$TASK_RECORD_ID'"],
    "patch": {
      "日程ID": "'$EVENT_ID'"
    }
  }'
```

## 注意事项

1. **双向关联字段**：【需求】字段为双向关联类型，关联后会自动在需求表中显示关联的任务
2. **日历权限**：确保对目标日历有写入权限（owner/writer 角色）
3. **时间格式**：使用 ISO 8601 格式，如 `2026-05-18T18:00:00+08:00`
4. **时段冲突处理**：同一时段最多 2 个日程，超出自动顺延
5. **需求重复处理**：发现已有同名需求时，主动询问用户处理方式
6. **跨平台兼容**：`date -d`（GNU）与 `date -j -f`（BSD/macOS）写法不同，脚本中已做兼容
7. **身份选择**：常规个人操作用 `--as user`；自动化机器人写入用 `--as bot`，并在飞书后台为应用授权

## 相关命令速查

| 操作 | 命令 |
|------|------|
| 关键字搜索表记录 | `lark-cli base +record-search --base-token ... --table-id ... --json ...` |
| 列出表记录 | `lark-cli base +record-list --base-token ... --table-id ...` |
| 批量创建记录 | `lark-cli base +record-batch-create --base-token ... --table-id ... --json ...` |
| 批量更新记录 | `lark-cli base +record-batch-update --base-token ... --table-id ... --json ...` |
| 查询日历列表 | `lark-cli calendar calendars list --as user` |
| 创建日程 | `lark-cli calendar +create --as user ...` |
| 查询日程 | `lark-cli calendar events list --as user --params ...` |
| 删除日程 | `lark-cli api DELETE /open-apis/calendar/v4/calendars/{id}/events/{id}` |
| 查询用户 open_id | `lark-cli contact +search-user --query "<姓名>"` |

## 参考资源

- [Base 多维表格操作指南](references/base_operations.md)
- [日历 API 参考](references/calendar_api.md)
- [智能时段分配算法](references/time_slot_allocation.md)
- [lark-cli 官方仓库](https://github.com/larksuite/cli)
