# 智能时段分配算法

> 全部命令基于 [`lark-cli`](https://github.com/larksuite/cli)，跨平台可执行（macOS / Linux / Windows）。

## 算法目标

当用户只提供日期、未提供具体时间时，自动分配可用时段，避免日程冲突。

## 核心规则

| 规则 | 说明 |
|------|------|
| **默认起始时间** | 18:00 |
| **时段长度** | 30 分钟 |
| **时段间隔** | 30 分钟（18:00, 18:30, 19:00...） |
| **时段容量** | 每个时段最多 2 个日程 |
| **分配策略** | 先到先得，满员顺延 |

## 时段分配流程

### 步骤 1：获取当天所有日程

```bash
DATE="2026-05-18"

# 跨平台时间戳函数
ts() { date -j -f "%Y-%m-%d %H:%M:%S" "$1" "+%s" 2>/dev/null || date -d "$1" +%s; }

START_TS=$(ts "$DATE 00:00:00")   # 1778764800
END_TS=$(ts "$DATE 23:59:59")     # 1778851199

# 查询日历事件
lark-cli calendar events list --as user \
  --params "{\"calendar_id\":\"$CALENDAR_ID\",\"start_time\":\"$START_TS\",\"end_time\":\"$END_TS\"}" \
  -o /tmp/day_events.json
```

返回结构形如：
```json
{
  "data": {
    "items": [
      {
        "event_id": "...",
        "summary": "...",
        "start_time": {"timestamp": "1779098400"},
        "end_time":   {"timestamp": "1779100200"}
      }
    ]
  }
}
```

### 步骤 2：统计各时段占用

```bash
# 生成时段列表（18:00 - 21:00，共 6 个时段，每段 30 分钟）
SLOTS=("18:00" "18:30" "19:00" "19:30" "20:00" "20:30")

for START in "${SLOTS[@]}"; do
  # 计算时段的起止时间戳
  H=${START%:*}; M=${START#*:}
  END_M=$((10#$M + 30))
  if [ $END_M -ge 60 ]; then
    END="$(printf "%02d:%02d" $((10#$H + 1)) $((END_M - 60)))"
  else
    END="$(printf "%02d:%02d" $((10#$H)) $END_M)"
  fi

  SLOT_START_TS=$(ts "$DATE $START:00")
  SLOT_END_TS=$(ts "$DATE $END:00")

  # 用 jq 统计与该时段有重叠的日程数
  COUNT=$(jq --arg s "$SLOT_START_TS" --arg e "$SLOT_END_TS" '
    [ .data.items[] | select(
        (.start_time.timestamp | tonumber) < ($e | tonumber) and
        (.end_time.timestamp   | tonumber) > ($s | tonumber)
      ) ] | length
  ' /tmp/day_events.json)

  echo "时段 $START-$END: 占用 $COUNT"
done
```

### 步骤 3：找到第一个可用时段

```bash
find_available_slot() {
  local date=$1
  local calendar_id=$2
  local max_per_slot=2

  ts() { date -j -f "%Y-%m-%d %H:%M:%S" "$1" "+%s" 2>/dev/null || date -d "$1" +%s; }

  local day_start=$(ts "$date 00:00:00")
  local day_end=$(ts   "$date 23:59:59")

  lark-cli calendar events list --as user \
    --params "{\"calendar_id\":\"$calendar_id\",\"start_time\":\"$day_start\",\"end_time\":\"$day_end\"}" \
    -o /tmp/day_events.json

  for offset in 0 30 60 90 120 150; do
    total=$((18 * 60 + offset))
    h=$((total / 60));   m=$((total % 60))
    end=$((total + 30))
    eh=$((end / 60));    em=$((end % 60))

    start_str=$(printf "%02d:%02d:00" $h $m)
    end_str=$(printf   "%02d:%02d:00" $eh $em)

    s=$(ts "$date $start_str")
    e=$(ts "$date $end_str")

    count=$(jq --arg s "$s" --arg e "$e" '
      [ .data.items[] | select(
          (.start_time.timestamp | tonumber) < ($e | tonumber) and
          (.end_time.timestamp   | tonumber) > ($s | tonumber)
        ) ] | length
    ' /tmp/day_events.json)

    if [ "$count" -lt "$max_per_slot" ]; then
      echo "$start_str $end_str"
      return 0
    fi
  done

  # 21:00 前都满了，回退到 21:00-21:30
  echo "21:00:00 21:30:00"
}
```

### 步骤 4（可选）：使用 lark-cli 内建建议

如果不想自己算时段占用，也可以让 lark-cli 直接给出空闲时段建议：

```bash
lark-cli calendar +suggestion --as user \
  --calendar-id "<calendar_id>" \
  --date "2026-05-18" \
  --duration 30
```

或基于忙闲查询：

```bash
lark-cli calendar +freebusy --as user \
  --user-ids "ou_xxx" \
  --time-min "2026-05-18T00:00:00+08:00" \
  --time-max "2026-05-18T23:59:59+08:00"
```

注意：内建建议只能识别"有/无冲突"，不支持"同一时段最多 2 个"这种自定义容量规则；想保留 2/slot 的语义，仍需走步骤 1~3。

## 分配示例

### 场景 1：正常分配

**用户 A**：5月18日 → 系统：18:00-18:30 可用 → 分配

| 时段 | 占用 | 状态 |
|------|------|------|
| 18:00-18:30 | 1/2 | 分配给 A |
| 18:30-19:00 | 0/2 | 空闲 |

**用户 B**：5月18日 → 系统：18:00-18:30 还有 1 个空位 → 分配

| 时段 | 占用 | 状态 |
|------|------|------|
| 18:00-18:30 | 2/2 | 分配给 B（已满） |
| 18:30-19:00 | 0/2 | 空闲 |

**用户 C**：5月18日 → 系统：18:00-18:30 已满 → 顺延至 18:30-19:00

| 时段 | 占用 | 状态 |
|------|------|------|
| 18:00-18:30 | 2/2 | 已满 |
| 18:30-19:00 | 1/2 | 分配给 C |

### 场景 2：大量排期

假设 5月18日已有 4 个日程：
- 18:00-18:30 × 2（已满）
- 18:30-19:00 × 2（已满）

**用户 D**：5月18日 → 顺延至 19:00-19:30
**用户 E**：5月18日 → 19:00-19:30 还有空位 → 分配
**用户 F**：5月18日 → 顺延至 19:30-20:00

## 用户通知

分配完成后，向用户说明时段：

| 场景 | 通知文案 |
|------|----------|
| 首时段可用 | "已为您安排在 5月18日 18:00-18:30" |
| 首时段已满，已顺延 | "5月18日 18:00-18:30 时段已满，已为您自动顺延至 18:30-19:00" |
| 顺延多个时段 | "5月18日 18:00-19:00 时段已满，已为您自动顺延至 19:00-19:30" |

## 边界情况处理

| 情况 | 处理方案 |
|------|----------|
| 18:00-21:00 全满 | 询问用户是否接受 21:00 后的时段，或改期 |
| 用户指定具体时间 | 跳过自动分配，直接使用用户时间 |
| 用户指定时段已满 | 询问顺延或改期 |
| 跨天排期 | 不支持，提示用户分开创建 |

## 实现要点

1. **时区处理**：始终使用 UTC+8（北京时间）
2. **时间戳转换**：使用上面的 `ts()` 跨平台函数，或直接用 Python `datetime`
3. **冲突判断**：判断两个时间段是否有重叠（`A.start < B.end && A.end > B.start`）
4. **原子性**：先查询再分配，避免并发冲突；如有强一致需求可在写日历后再次拉取做校验
