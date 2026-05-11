# Base 多维表格操作参考

> 全部命令基于 [`lark-cli`](https://github.com/larksuite/cli)，跨平台可执行（macOS / Linux / Windows）。

## URL 解析

Base URL 形如：
```
https://bytedance.larkoffice.com/base/<base_token>?table=<table_id>
```

例如：
```
https://bytedance.larkoffice.com/base/K5AvbM8Oca8KlCsYAjVcTrnbnKg?table=tble1mb6kGdisQSh
                                       └────── base_token ──────┘       └── table_id ──┘
```

后续命令中：
- `--base-token` = `K5AvbM8Oca8KlCsYAjVcTrnbnKg`
- `--table-id` 可填上面的 `tble1mb6kGdisQSh`，也可以直接填表的中文名称（如 `"套件需求 list"`）。

## 数据表结构说明

### 套件需求 list（数据表1）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 需求名称 | text | 需求的标题 |
| Owner_PM | user | 需求负责人 |
| 日历 ID | text | 关联的日历 ID（自动填充） |
| 日程 ID | text | 关联的日程 ID（自动填充） |
| 需求关键任务排期 | duplex_link | 双向关联到关键任务日历 |

### 关键任务日历（数据表2）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 【需求】 | duplex_link | 双向关联到套件需求 list |
| 【任务】 | text | 任务标题 |
| 日程预计开始时间 | datetime | 日程开始时间 |
| 日程预计完成时间 | datetime | 日程结束时间 |
| 日程ID | text | 日历事件 ID（需要回写） |
| 负责人 | user | 任务负责人 |

## 常用操作流程

### 0. 关键字搜索（替代 `aily-base export + grep`）

```bash
lark-cli base +record-search --as user \
  --base-token "K5AvbM8Oca8KlCsYAjVcTrnbnKg" \
  --table-id "套件需求 list" \
  --json '{"keyword":"Feed Inbox","search_fields":["需求名称"],"limit":20}' \
  --format json
```

JSON 入参约束：
- `keyword`：关键词，长度 ≥ 1
- `search_fields`：搜索范围字段名（或 ID），1~20 个
- `select_fields`：返回字段（可选，≤ 50）
- `view_id`：可选，限定到某个视图
- `offset` / `limit`：分页（默认 0 / 10，最大 200）

### 1. 创建需求记录

```bash
lark-cli base +record-batch-create --as user \
  --base-token "K5AvbM8Oca8KlCsYAjVcTrnbnKg" \
  --table-id "套件需求 list" \
  --json '{
    "fields": ["需求名称", "Owner_PM"],
    "rows": [
      ["【 Feed Inbox 】", [{"id":"ou_xxxxxxxxxxxxxxxxxxxxx"}]]
    ]
  }'
```

返回示例：
```json
{
  "code": 0,
  "data": {
    "records": [
      {"record_id": "recXXXXXXXXXX", "fields": {...}}
    ]
  }
}
```

提取 `record_id` 用于后续关联：

```bash
REQ_RECORD_ID=$(lark-cli base +record-batch-create --as user \
  --base-token "..." --table-id "套件需求 list" \
  --json '...' \
  -q '.data.records[0].record_id' | tr -d '"')
```

### 2. 创建任务记录（带双向关联）

```bash
lark-cli base +record-batch-create --as user \
  --base-token "K5AvbM8Oca8KlCsYAjVcTrnbnKg" \
  --table-id "关键任务日历" \
  --json '{
    "fields": ["【需求】", "【任务】", "日程预计开始时间", "日程预计完成时间"],
    "rows": [
      [
        ["recXXXXXXXXXX"],
        "灰度 A1A2A3",
        "2026-05-18T18:00:00+08:00",
        "2026-05-18T18:30:00+08:00"
      ]
    ]
  }'
```

### 3. 更新记录的日程 ID

```bash
lark-cli base +record-batch-update --as user \
  --base-token "K5AvbM8Oca8KlCsYAjVcTrnbnKg" \
  --table-id "关键任务日历" \
  --json '{
    "record_id_list": ["recYYYYYYYYYY"],
    "patch": {
      "日程ID": "4e868ef0-d49a-438d-a676-fbec9203ff70_0"
    }
  }'
```

> `--json` 也支持 `@/path/to/file.json` 的方式从文件读入（避免大 JSON 在命令行里转义）。

## 字段类型 Cell Value 速查

| 类型 | JSON 写法示例 | 说明 |
|------|--------------|------|
| text | `"普通文本"` | 字符串 |
| number | `123` 或 `123.45` | 数字 |
| user (单/多人) | `[{"id":"ou_xxx"}]` | open_id 数组；用 `lark-cli contact +search-user` 取 |
| datetime | `"2026-05-18T18:00:00+08:00"` 或毫秒时间戳 | ISO 8601 或 Unix ms |
| duplex_link / single_link | `["recXXX","recYYY"]` | 关联 record_id 数组 |
| singleSelect | `"选项A"` | 选项名称 |
| multiSelect | `["选项A","选项B"]` | 选项名称数组 |
| checkbox | `true` / `false` | 布尔 |
| url | `{"link":"https://...","text":"显示文本"}` | 对象 |
| lookup / formula | 自动填充 | 不可写入 |

详细见 lark-base skill 内的 `lark-base-cell-value.md`。

## 列出 / 浏览记录

```bash
# 全表分页拉取
lark-cli base +record-list --as user \
  --base-token "..." --table-id "套件需求 list" \
  --page-all
```

## 单条 record 操作

```bash
# 取记录
lark-cli base +record-get --as user --base-token "..." \
  --table-id "套件需求 list" --record-id recXXX

# 删除
lark-cli base +record-delete --as user --base-token "..." \
  --table-id "套件需求 list" --record-id recXXX
```

## 通过 jq 解析返回结果

`lark-cli` 内置 `-q/--jq` 参数，可直接对返回 JSON 做 jq 过滤：

```bash
# 提取所有 record_id
lark-cli base +record-search --as user --base-token "..." \
  --table-id "套件需求 list" \
  --json '{"keyword":"Feed Inbox","search_fields":["需求名称"]}' \
  -q '.data.items[].record_id'
```
