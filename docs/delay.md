# 正晚点数据

*Delay data: per-stop actual / predicted arrival and departure delays of China State Railway passenger trains, published daily as CSV (`actuals_<date>.csv.gz`) and planned as a GTFS-Realtime TripUpdate feed. Keys match the static feed (`trip_id`, `start_date`, `stop_sequence`).*

正晚点数据有两种形式：

| 形式 | 内容 | 状态 |
|---|---|---|
| 逐站实际到发 CSV `actuals_<日期>.csv.gz` | 某一天所有有观测的列车在各停站的到发晚点，当天结束后封存 | 每个 Release 附一份 |
| GTFS-Realtime TripUpdate | 当前在途列车的到发晚点，每 5 分钟换一版 | 计划中，上线后公布地址 |

两者用的是同一套数据，键和[静态包](timetable.md)一致：`trip_id` + `start_date` + `stop_sequence`。

## 数据怎么来

1. **采集**：从全国客运站到发信息屏的公开信息里，取各车次在该站的预计到发、实际到发和检票状态。车多的大站采得勤，小站按需采：已知有晚点车快到时才去看。夜间信息屏数据少，用 12306 的公开查询逐车补。
2. **融合**：每分钟把新采到的数据融合一遍。
   - 同一趟车在不同车站的观测，按停站表对齐；明显异常的值用滤波剔除。
   - 两个有观测的站之间，没观测的小站按前后两站内插。
   - 最后一个观测之后的站，按列车赶点、缩短停站的规律往后推。
   - 这样每一趟有观测的车，**每个停站**都有一个晚点值，并标明来源（见下表）。
3. **封存**：北京时间每天 23:59:59，把当天的结果定格成一份快照。逐站实际到发 CSV 就是从这份快照导出的。

### 来源标记

| `source` / GTFS-RT 误差标注 | 含义 |
|---|---|
| `大屏实测` / `uncertainty = 0` | 信息屏给出的实际到达或发车，最可靠 |
| `大屏预计` / `uncertainty = 60` | 信息屏给出的预计时刻（车还没到） |
| `正在检票`、`停止检票` / `uncertainty = 60` | 信息屏上的检票状态，晚点是当时的预计值 |
| `推算` / 不标 `uncertainty` | 这一站没有直接观测，由前后观测内插或外推得出 |

晚点的精度是 1 分钟。

## 逐站实际到发 CSV

每个 Release 附一份 `actuals_<日期>.csv.gz`，一般是前一天的数据（gzip 压缩的 UTF-8 CSV，约 1.5 MB，8000 多趟车、8 万个停站事件）。

### 怎么按天切分

- 一个文件只收**图定时刻落在这一天**（北京时间 0:00–24:00）的停站事件。以图定到达为准；始发站没有到达，就看图定发车。
- 跨夜车分在相邻两天的文件里，每个停站事件只出现一次。
- 封存时这一天已经过完，所以文件里是这一天的最终值。
- 当天没有任何观测的车不在文件里。这表示**没有数据**，不表示正点。
- 文件里出现了的车，每个停站都有一行。

### 字段

| 字段 | 说明 |
|---|---|
| `service_date` | 文件所属日期 |
| `trip_id` | 全车次编码，和静态包的 `trip_id` 相同 |
| `start_date` | 始发日（`YYYY-MM-DD`）。跨夜车可能早于 `service_date` |
| `train_code` | 车次号，途中改号的用 `/` 连接 |
| `stop_sequence` | 停站序号，和静态包 `stop_times.txt` 的 `stop_sequence` 相同 |
| `stop_name` | 站名 |
| `sched_arr`、`sched_dep` | 图定到达、发车，北京时间 `YYYY-MM-DD HH:MM`。始发站没有到达，终到站没有发车 |
| `arr_delay_min`、`dep_delay_min` | 到达、发车晚点（分钟）。负数为早点，空表示没有这一项 |
| `est_arr`、`est_dep` | 图定加晚点，即实际（或预计、推算）的到发时刻 |
| `source` | 来源标记，见上表 |
| `observed_at` | 这一站观测的采集时间。推算的站为空 |
| `canceled` | `1` 表示这趟车停运；停运车没有晚点值 |

### 怎么用

```python
import pandas as pd

a = pd.read_csv("actuals_2026-12-18.csv.gz", dtype={"trip_id": str})

# 终到站准点率（到达晚点 ≤ 5 分钟），按车次字母分组
term = (a[a.canceled == 0]
        .sort_values("stop_sequence")
        .groupby(["trip_id", "start_date"]).tail(1)
        .dropna(subset=["arr_delay_min"]))
term = term.assign(kind=term.train_code.str.extract(r"^([A-Z]?)", expand=False))
print(term.groupby("kind").arr_delay_min
      .agg(trains="count", on_time=lambda s: (s <= 5).mean(), mean_delay="mean").round(3))

# 只看大屏实测的到站：平均到达晚点最大的 10 个车站
obs = a[(a.source == "大屏实测") & a.arr_delay_min.notna()]
print(obs.groupby("stop_name").arr_delay_min.agg(["count", "mean"])
      .query("count >= 50").sort_values("mean", ascending=False).head(10).round(1))
```

- **按观测质量取舍**：研究实际运行时，可以只用 `source == "大屏实测"` 的行；研究整条线的晚点传播时，再带上 `推算`。
- **和静态包关联**：CSV 已经带了图定时刻，一般不需要静态包。要用车站坐标或走行线时，按 `trip_id` + `stop_sequence` 关联**同一时期**的静态包，即在这一天前后发布的 Release 里的 `railmap-gtfs.zip`。静态包只覆盖发布日前后约 10 天。
- **多天合并**：把多份 CSV 直接拼起来即可。按 `(trip_id, start_date, stop_sequence)` 去重是安全的，正常情况下不会有重复。

## GTFS-Realtime TripUpdate（计划中）

上线后会在 README 公布地址。格式说明先写在这里，方便提前适配。

- **格式**：标准 [GTFS-Realtime](https://gtfs.org/realtime/) protobuf，`FeedMessage` 里只有 `TripUpdate`，`incrementality = FULL_DATASET`。
- **更新**：融合每分钟一次，对外每 **5 分钟**换一版。`header.timestamp` 是这一版的数据时刻；HTTP 响应的 `Cache-Control: max-age` 是离下一版还有几秒，不必拉得比这更勤。
- **行程**：
  - `trip.trip_id` 和静态包的 `trip_id` 相同，`trip.start_date` 是始发日（`YYYYMMDD`），实体 `id` 是 `trip_id|始发日`；
  - 只包含当天有观测的车；
  - 停运的车标 `schedule_relationship = CANCELED`；
  - `TripUpdate.delay` 是这趟车当前的代表性晚点（秒），`TripUpdate.timestamp` 是最近一次观测的时间。
- **逐站**：
  - 每趟车的**每个停站**都有 `StopTimeUpdate`，按 `stop_sequence` 对应，不给 `stop_id`；
  - `arrival.delay`、`departure.delay` 的单位是秒；
  - 始发站只有发车，终到站只有到达；
  - `uncertainty` 的含义见上面的来源标记表。

  因为每站都给了值，消费方不需要、也不应该再把上一站的晚点往后顺延：一趟车在中途赶回正点时，后面的站会明确写 `delay = 0`。

用官方的 Python 绑定读取（`pip install gtfs-realtime-bindings`）：

```python
from google.transit import gtfs_realtime_pb2

feed = gtfs_realtime_pb2.FeedMessage()
feed.ParseFromString(open("trip-updates.pb", "rb").read())   # 或从实时地址下载
for e in feed.entity:
    tu = e.trip_update
    if tu.trip.schedule_relationship == gtfs_realtime_pb2.TripDescriptor.CANCELED:
        print(tu.trip.trip_id, tu.trip.start_date, "停运")
        continue
    for u in tu.stop_time_update:
        ev = u.arrival if u.HasField("arrival") else u.departure
        kind = "推算" if not ev.HasField("uncertainty") else ("实测" if ev.uncertainty == 0 else "预计")
        print(tu.trip.trip_id, u.stop_sequence,
              u.arrival.delay if u.HasField("arrival") else None,
              u.departure.delay if u.HasField("departure") else None, kind)
```

## 局限

- 信息屏没覆盖到的小站、夜间时段，晚点主要靠推算，误差会大一些。
- 晚点精度为 1 分钟；信息屏本身偶尔有错，融合时会剔除明显的异常，但不能保证全部剔除。
- 这不是官方数据。按车站统计时，要考虑各站被观测的频率不同。
- 实时数据每 5 分钟换一版，比常见的 GTFS-Realtime 数据源（30～90 秒）更新得慢。

发现问题请在 [Issues](https://github.com/scatwang/china-railway-gtfs/issues) 提出，最好附上车次、日期和车站。
