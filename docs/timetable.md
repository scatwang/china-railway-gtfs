# 每日时刻数据（GTFS 静态包）

*Daily timetable: a GTFS Schedule feed of all China State Railway passenger trains, rebuilt every day, covering today − 2 to today + 7 days (Beijing time), with shapes routed along the OpenStreetMap railway network.*

每个 Release 里的 `railmap-gtfs.zip`。固定下载地址（始终是最新一版）：

```
https://github.com/scatwang/china-railway-gtfs/releases/latest/download/railmap-gtfs.zip
```

## 数据怎么来

每天在数据机上按下面的流程重算一遍，再导出成 GTFS。

1. **车次和停站**：每天从 12306 的公开查询，抓取预售期内（约 15 天）每天开行的车次列表和每个车次的停站表。哪天开、哪天不开，再用 12306 的开行日历核对，把车次列表里实际不开的车过滤掉。列车的主键是 12306 的全车次编码（`train_no`，如 `24000000G10L`）。途中改车次号的车（如 K1/K4），所有车次号都挂在同一个编码下。
2. **走行线（选路）**：停站表只列出办客的站，相邻两站之间往往有好几条线可走。我们在 OpenStreetMap 的中国铁路网上，按列车等级对应的速度上限，为每一段找出最可能的走法，再用铁路客里表（各线站序与里程）和人工规则校正，例如普速车不上高铁、枢纽的引入线怎么走。每段走法都是推定的。
3. **车站坐标**：取每站在选路几何上的端点，所以车站点落在轨道上（WGS84）。电报码来自 12306 站名表，表里没有的小站从客里表补。
4. **导出**：只导出北京时间今天往前 2 天到往后 7 天的车。往前带 2 天，是为了让前一两天始发、今天仍在途的跨夜车也在包里。同一个 `train_no`、时刻和走行线都相同的车，跨日期合并成一个行程（trip），开行日写进 `calendar_dates.txt`。走行线用 Douglas–Peucker 算法抽稀，容差 100 m。
5. **校验**：用 MobilityData 官方的 [gtfs-validator](https://github.com/MobilityData/gtfs-validator) 检查，没有错误（ERROR）。已知警告见文末。

每个 Release 都是一个**完整**的数据集，不是增量；使用时整份替换上一版即可。

## 数据包括哪些

| 文件 | 内容 |
|---|---|
| `agency.txt` | 一个运营方：中国国家铁路集团有限公司，时区 `Asia/Shanghai` |
| `stops.txt` | 车站 |
| `routes.txt` | 每个车次一条线路（route） |
| `trips.txt` | 行程：某车次某个版本跑一趟 |
| `stop_times.txt` | 每个行程的逐站到发时刻 |
| `calendar_dates.txt` | 每个行程哪些日子开行 |
| `shapes.txt` | 走行线 |
| `translations.txt` | 站名拼音 |
| `feed_info.txt` | 版本号、起止日期、联系方式 |
| `attributions.txt` | 数据署名（OpenStreetMap 贡献者） |

规模大致是：约 1.2 万个行程、1.2 万条线路、3300 个车站、1 万条走行线，zip 约 30 MB。

### 各字段的约定

**stops.txt**
- `stop_id` 和 `stop_code` 都是电报码，如 `VNP`（北京南）。
- 没有电报码的车站（主要是境外站）用 `N-` 加 8 位十六进制的 ID，按站名生成，每天都一样。
- 同名但相距超过 3 km 的车站拆成两个，第二个加后缀 `-2`。

**routes.txt**
- `route_id` 和 `route_short_name` 都是车次号。途中改号的车用 `/` 连接，如 `K1/K4`。
- `route_long_name` 是“始发站—终到站”。
- `route_desc` 是 12306 的列车等级：高速、动车、城际、快速、普快、普客、市郊等。
- `route_type` 一律是 `2`（铁路）。没有用 GTFS 扩展类型（101 高速等），因为 Google 的规范和官方校验器都不认。

**trips.txt**
- `trip_id` 是 `train_no`。少数车次在窗口内不同日期的走行线不同，后面的版本加 `_2` 等后缀。
- `trip_short_name` 是车次号，`trip_headsign` 是终到站，`shape_id` 关联 `shapes.txt`。
- 车次只要不调图、不改时刻，`trip_id` 每天都一样，可以拿来跨 Release 关联。
- 调图（如 2026-12-28）后，12306 会给车次换新的 `train_no`，`trip_id` 随之改变。

**stop_times.txt**
- 只有 12306 公布的办客停站，不含通过站，也不含不办客的技术停车。
- 时刻是北京时间，从始发日 0 点算起。次日到站会超过 `24:00:00`，如 `31:25:00` 是次日 07:25。
- 始发站的到达时刻等于发车时刻；终到站的发车时刻等于到达时刻。
- `shape_dist_traveled` 是沿走行线的里程，单位**公里**。它和 `shapes.txt` 是同一口径，但不等于客里表的营业里程。

**calendar_dates.txt**
- 只用 `exception_type = 1` 逐日列出开行日，不提供 `calendar.txt`。

**shapes.txt**
- 坐标是 WGS84，精确到小数点后 5 位。
- `shape_dist_traveled` 的单位是公里，严格递增。

**translations.txt**
- 站名的拼音，语言标记为 `zh-Latn-pinyin`，全小写、不带声调，如 `beijingnan`。

## 怎么用

### 用 pandas 读

```python
import zipfile
import pandas as pd

z = zipfile.ZipFile("railmap-gtfs.zip")
read = lambda name: pd.read_csv(z.open(name), dtype=str)
trips, stop_times = read("trips.txt"), read("stop_times.txt")
stops, cal = read("stops.txt"), read("calendar_dates.txt")

# G1 在 2026-12-20 的停站
day = cal.loc[cal.date == "20261220", "service_id"]
g1 = trips[(trips.trip_short_name == "G1") & trips.service_id.isin(day)]
st = (stop_times[stop_times.trip_id.isin(g1.trip_id)]
      .merge(stops[["stop_id", "stop_name"]], on="stop_id")
      .assign(stop_sequence=lambda x: x.stop_sequence.astype(int))
      .sort_values("stop_sequence"))
print(st[["stop_sequence", "stop_name", "arrival_time", "departure_time", "shape_dist_traveled"]])
```

```
   stop_sequence stop_name arrival_time departure_time shape_dist_traveled
0              1       北京南     06:30:00       06:30:00               0.000
1              2       沧州西     07:18:00       07:20:00             209.953
...
6              7      上海虹桥     11:24:00       11:24:00            1308.600
```

### 把走行线导成 GeoJSON

```python
import json, zipfile
import pandas as pd

z = zipfile.ZipFile("railmap-gtfs.zip")
trips = pd.read_csv(z.open("trips.txt"), dtype=str)
shapes = pd.read_csv(z.open("shapes.txt"), dtype={"shape_id": str})

sid = trips.loc[trips.trip_short_name == "G1", "shape_id"].iloc[0]
pts = shapes[shapes.shape_id == sid].sort_values("shape_pt_sequence")
geo = {"type": "Feature", "properties": {"train": "G1"},
       "geometry": {"type": "LineString",
                    "coordinates": pts[["shape_pt_lon", "shape_pt_lat"]].values.tolist()}}
json.dump(geo, open("G1.geojson", "w"))
```

### 其他工具

- **分析**：[gtfs-kit](https://github.com/mrcagney/gtfs_kit)、[partridge](https://github.com/remix/partridge)（Python），[tidytransit](https://github.com/r-transit/tidytransit)（R）。
- **路径规划**：[OpenTripPlanner](https://www.opentripplanner.org/)、[MOTIS](https://github.com/motis-project/motis) 可以直接加载这个 zip。注意它们一般需要配套的路网数据。
- **画运行图**：[Paiagram](https://paiagram.com) 可以直接打开 GTFS zip。
- **地图**：QGIS 可以导入 `stops.txt` 和 `shapes.txt` 的经纬度。

## 局限和已知问题

- 时刻是图定时刻，不含正晚点。正晚点见 [delay.md](delay.md)。
- 走行线是推定的，个别车次可能和实际走法不一致。
- 大站往往有好几个车场，而每个车站只给一个点位。所以有约 2～3% 的停站，离走行线略超过 100 m，校验器会报 `stop_too_far_from_shape` 警告。
- 有折返的车（如经大兴机场的部分车次），走行线会绕回来，校验器会报 `stops_match_shape_out_of_order` 警告。
- 时间窗口只有往后 7 天，校验器会报 `feed_expiration_date30_days` 警告。
- 不含票价、无障碍、站台和换乘信息。

发现问题请在 [Issues](https://github.com/scatwang/china-railway-gtfs/issues) 提出，最好附上车次和日期。
