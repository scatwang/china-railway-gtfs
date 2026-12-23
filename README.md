# 中国铁路客运时刻 GTFS | China Railway GTFS

中国国家铁路客运列车的开放时刻数据，GTFS 格式，计划每日更新。覆盖全部旅客列车的停站时刻、开行日，以及**沿实际铁路线选路得到的走行线**。由 [railmap / yupiao.info](https://yupiao.info) 生成。

Open timetable data for China State Railway passenger trains in GTFS format, planned to update daily: stop times, operating days, and **shapes routed along the actual railway network**. Produced by [railmap / yupiao.info](https://yupiao.info).

> 状态：每日发布静态包与前一天的正晚点 CSV；GTFS-Realtime 已上线。| Status: static feed and previous-day delay CSV released daily; GTFS-Realtime is live.

## 文档 | Docs

- [每日时刻数据（GTFS 静态包）](docs/timetable.md)：数据怎么来、包括哪些、怎么用
- [正晚点数据（逐站实际到发 CSV、GTFS-Realtime）](docs/delay.md)：数据怎么来、包括哪些、怎么用

## 下载 | Download

固定地址（始终指向最新一版）| Stable URL (always the latest release):

```
https://github.com/scatwang/china-railway-gtfs/releases/latest/download/railmap-gtfs.zip
```

每个 Release 包含：| Each release contains:

| 文件 File | 内容 Contents |
|---|---|
| `railmap-gtfs.zip` | GTFS Schedule 静态包 |
| `actuals_<日期>.csv.gz` | 前一天的逐站实际/预计到发（正晚点），见下文 |

历史版本保留在 Releases 中。| Older versions are kept as Releases.

## GTFS 静态包 | Static feed

| 文件 | 说明 |
|---|---|
| `agency.txt` | 中国国家铁路集团有限公司（单一运营方） |
| `stops.txt` | 车站。`stop_id` / `stop_code` 为电报码；无电报码的车站用 `N-` 开头的稳定 ID；同名而相距较远的站加 `-2` 后缀 |
| `routes.txt` | 每个车次一条 route（途中改车次号的车如 `K1/K4` 合为一条）；`route_type = 2`（铁路），车种（高速、动车、快速……）写在 `route_desc` |
| `trips.txt` | `trip_id` 为 12306 的全车次编码（`train_no`）；同一车次在不同日期走行线不同时，后一个版本加 `_2` 等后缀 |
| `stop_times.txt` | 仅 12306 公布的停站；次日到站的时刻超过 `24:00:00`；`shape_dist_traveled` 单位为**公里** |
| `calendar_dates.txt` | 逐日列出开行日（不使用 `calendar.txt`） |
| `shapes.txt` | 沿 OpenStreetMap 铁路网选路得到的走行线，抽稀容差 100 m；`shape_dist_traveled` 单位为公里 |
| `translations.txt` | 站名拼音（`zh-Latn-pinyin`） |
| `feed_info.txt` / `attributions.txt` | 版本、有效期、数据来源署名 |

**时间窗口**：北京时间当天往前 2 天（包含仍在途的跨夜车）至往后 7 天，共 10 天。每版都是完整数据集，使用时整份替换上一版。

## 逐站实际到发 | Actual arrivals & departures

`actuals_<日期>.csv.gz`：当天 23:59（北京时间）封存时，每趟有正晚点观测的列车在各停站的到发晚点。用 `trip_id`、`start_date`、`stop_sequence` 与静态包关联。

| 字段 | 说明 |
|---|---|
| `service_date` | 文件所属日期。只收**图定时刻落在该日**的停站事件，跨夜车分在相邻两天的文件里，每个事件只出现一次 |
| `trip_id` / `start_date` / `train_code` | 全车次编码、始发日、车次 |
| `stop_sequence` / `stop_name` | 停站序号（与 `stop_times.txt` 一致）、站名 |
| `sched_arr` / `sched_dep` | 图定到发（北京时间 `YYYY-MM-DD HH:MM`） |
| `arr_delay_min` / `dep_delay_min` | 到发晚点（分钟，负数为早点） |
| `est_arr` / `est_dep` | 图定 + 晚点 |
| `source` | `大屏实测` / `大屏预计` / `正在检票` / `停止检票` / `推算`（据前后观测推算） |
| `observed_at` | 该站观测的采集时间 |
| `canceled` | 1 = 停运 |

当天没有任何正晚点观测的列车不出现在文件里，这表示**没有数据**，不表示正点。

## 实时数据 | Realtime

GTFS-Realtime TripUpdate（当前在途列车的逐站到发晚点）：| GTFS-Realtime TripUpdate feed (per-stop delays of trains in service):

```
https://yupiao.info/gtfs-rt/trip-updates.pb
```

- 每 5 分钟换一版，每分钟拉一次即可；同一 IP 超过每分钟 6 次会收到 HTTP 429。| Updated every 5 minutes; polling once a minute is enough (more than 6 requests/min per IP get HTTP 429).
- 支持 gzip（`Accept-Encoding: gzip`，约 160 KB；不压缩约 1 MB）。| gzip supported (~160 KB; ~1 MB uncompressed).
- `trip_id` / `start_date` / `stop_sequence` 与静态包一致，字段说明见 [正晚点数据](docs/delay.md#gtfs-realtime-tripupdate)。| Keys match the static feed; see [docs/delay.md](docs/delay.md#gtfs-realtime-tripupdate).

## 口径与局限 | Caveats

- 静态包只有图定时刻，不含推定的通过站时刻。
- 走行线和正晚点推算由算法得出，个别车次可能与实际不符，欢迎在 [Issues](https://github.com/scatwang/china-railway-gtfs/issues) 指正。
- 坐标为 WGS84。
- 不含票价、无障碍、站台信息。

## 许可 | License

本数据以 [Open Database License (ODbL) 1.0](LICENSE) 发布。车站坐标与走行线衍生自 © [OpenStreetMap](https://www.openstreetmap.org/copyright) 贡献者的数据。使用时请注明：

> 数据来源：railmap (yupiao.info)，含 © OpenStreetMap 贡献者数据，ODbL 1.0

This data is released under the ODbL 1.0. Station coordinates and shapes are derived from © OpenStreetMap contributors.

本项目与中国国家铁路集团有限公司、12306 无关。数据仅供参考，出行请以 12306 为准。
This project is not affiliated with China State Railway Group or 12306. For travel, always check 12306.
