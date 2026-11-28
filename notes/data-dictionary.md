# Data dictionary

Clean dataset: `data/clean/parks-visits.csv` — yearly recreation visits to US national parks.

## Grain

One row per park per year. A park-year appears once, with the year's total recreation visits.

## Columns

| column | type | meaning |
| --- | --- | --- |
| park_code | string | NPS unit code, e.g. `YELL` (from the raw `UnitCode` column) |
| park_name | string | Full unit name, e.g. `Yellowstone National Park` (from the NPS Unit REST API `FullName` field; not in the raw CSV) |
| year | integer | Calendar year, 1979–2025 |
| recreation_visits | integer | Total recreation visits for the year: the sum of the 12 monthly `TRV` (Recreation Visits) values for that park and year |

## Source and aggregation

- Source: NPS Visitor Use Statistics Data Package, 2025 (DOI 10.57830/2317666), `Main_Data.csv` (https://irma.nps.gov/DataStore/DownloadFile/756959), 2,905,440 rows, columns `UnitCode`, `Year`, `Month`, `Statistic`, `Value`, covering 1979–2025, 15 statistics.
- Only the `TRV` statistic is used. The other 14 statistics (`TV`, `TRVH`, `TNRV`, `TNRVH`, `TH`, `TOS`, `NROS`, `BC`, `CCG`, `CL`, `TT`, `TRVS`, `TTRV`, `MISC`) are not in the clean schema; they can be added later if needed.
- Monthly values are summed to a yearly total. A park-year with zero visits is kept as a row with `recreation_visits = 0`, not dropped.
- Parks with no reported data for a year are absent from the file (no zero-fill).

## Decisions

- **No state column.** Multi-state units exist (e.g. `YELL` spans ID/MT/WY), so a single state column would be lossy or wrong. The state-level split in `Main_State_Data.csv` covers only 2016–2025, so it cannot fill a consistent column across the full 1979–2025 range. A state column can be added later as a separate, clearly-scoped extension.
- **No other statistics in the clean schema.** The project goal is yearly recreation visits. Adding `TV` (total visits) or other statistics later is a schema change, not a silent addition.
- **`park_name` comes from the NPS Unit REST API** (https://irmaservices.nps.gov/Unit/v2/api/), not from the raw CSV, which carries only `UnitCode`. The bulk endpoint (`GET /`) returns all unit profiles (~477 KB XML).
- **File name**: `data/clean/parks-visits.csv`.

## Raw schema (for reference)

| column | type | meaning |
| --- | --- | --- |
| UnitCode | string | NPS unit code |
| Year | integer | Calendar year, 1979–2025 |
| Month | integer | Calendar month, 1–12 |
| Statistic | string | One of 15 statistic codes (see below) |
| Value | integer | Monthly value for that statistic |

Statistic codes in the package: `TRV` Recreation Visits; `TNRV` Non-Recreation Visits; `TV` Total Visits (Recreation plus Non-Recreation); `TRVH` Recreation Visitor Hours; `TNRVH` Non-Recreation Visitor Hours; `TH` Visitor Hours (Recreation plus Non-Recreation); `TOS` Total Overnight Stays; `NROS` Non-Recreation Overnight Stays; `BC` Backcountry Overnight Stays; `CCG` Concessionaire Operated Campground Overnight Stays; `CL` Concessionaire Operated Lodging Overnight Stays; `TT` NPS Operated Campground Tent Overnight Stays; `TRVS` NPS Operated Campground RV Overnight Stays; `TTRV` NPS Operated Campground Overnight Stays (Tent plus RV); `MISC` Miscellaneous Overnight Stays.
