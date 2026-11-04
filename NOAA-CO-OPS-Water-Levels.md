# NOAA CO-OPS Water Levels

**Folder:** `CHESS_Library/External_API/NOAA_COOPS/` (on the MATLAB path)

One tool for NOAA CO-OPS (Tides & Currents) data: the station inventory, measured water levels and harmonic tide predictions. It replaces the 2019 `NOAA_Water_Level_Downloader` (retired, not distributed). `create_tide_file.m`, which writes the CHESS tide file, lives in the same folder.

## Contents
- [Purpose and data flow](#purpose-and-data-flow)
- [Endpoints](#endpoints)
- [Functions](#functions)
- [StationList and Sdata](#stationlist-and-sdata)
- [Products and request limits](#products-and-request-limits)
- [Datum rules](#datum-rules)
- [Predictions and record length](#predictions-and-record-length)
- [Tide file](#tide-file)
- [Errors and warnings](#errors-and-warnings)

## Purpose and data flow

```
noaa_station_catalog -> select_noaa_stations -> noaa_station_list -> noaa_water_level_downloader -> Sdata
   (bulk lists)           (ids, states,           (catalog row +        (WL and TP per station
                           polygon)                details per station)   and product)

create_tide_file -> download_noaa_tide_predictions -> tide csv
```

Nothing is cached. Every call requests the data it needs from NOAA at that moment, for the requested stations only. A network failure stops the call with a clear message (`noaa:noConnection` or `noaa:requestFailed`). To pull every station, loop `noaa_station_list` over all catalog ids.

## Endpoints

All requests go through `noaa_web_request.m`; the base URLs are in `noaa_endpoints.m`, an internal helper in `External_API/NOAA_COOPS/private/`.

| Service | Used for |
|---|---|
| Metadata API (`mdapi`) | Station lists (`stations.json?type=historicwl`, `waterlevels`, `tidepredictions`), station record (Great Lakes flag), station datums in meters |
| XML data inventory service | First and last time stamp of every product of a station |
| Data API (`datagetter`) | Water levels and tide predictions, as csv in GMT, metric units |

## Functions

| Function | Purpose |
|---|---|
| `noaa_station_catalog` | Station table, one row per station |
| `select_noaa_stations` | Filters a catalog by id, state, polygon or activity |
| `noaa_station_details` | Datums, inventory segments and prediction intervals of one station |
| `noaa_station_list` | `StationList` struct array (catalog row plus details) for a list of ids |
| `download_noaa_water_levels` | Measured water levels of one station and product |
| `download_noaa_tide_predictions` | Harmonic tide predictions of one station |
| `noaa_water_level_downloader` | Water levels and predictions for several stations: `Sdata` |
| `noaa_datum_code` | Data API code of a datum name: `NAVD88` to `NAVD`, `GL_LWD` to `LWD`; used by `create_tide_file`, `noaa_station_details` and `noaa_water_level_downloader` |
| `create_tide_file` | One year of hourly predictions written as a CHESS tide file |
| `plot_noaa_stations` | Map of catalog rows (active, historical and predictions-only stations, selection polygon) |
| `noaa_endpoints`, `noaa_web_request`, `noaa_request_chunks`, `parse_noaa_csv`, `parse_noaa_data_inventory` | Web layer and parsers used by the functions above. `noaa_endpoints` is internal (in `private/`, used only by the functions in `NOAA_COOPS/`) |

### noaa_station_catalog

```matlab
catalog = noaa_station_catalog(options)
```

`options.lists` selects the bulk lists to fetch, any of `'historicwl'`, `'waterlevels'`, `'tidepredictions'` (default: all three). The lists are joined by station id and sorted by id. Subordinate (`S`) prediction stations are never flagged for predictions, and a station listed only as `S` is not added.

| Column | Meaning |
|---|---|
| `id`, `name`, `state` | Station id, name, state (may be empty) |
| `lat`, `lon` | Location [deg] |
| `greatlakes`, `tidal` | Great Lakes and tidal station flags |
| `has_water_levels` | In `historicwl` or `waterlevels` |
| `active` | In `waterlevels` |
| `harmonic_predictions` | Harmonic (`R`) tide prediction station |

A flag whose list was not requested is `false`. For example `options.lists = {'tidepredictions'}` returns the harmonic stations with `has_water_levels` and `active` false. The Tides window of the app uses this call.

### select_noaa_stations

```matlab
[selected, selected_rows] = select_noaa_stations(catalog, selection)
```

Every filter given in `selection` is applied (logical AND): `ids`, `states`, `polygon_csv` (longitude in column 1, latitude in column 2), `polygon_lon` with `polygon_lat`, `active_only`. An empty selection keeps every station.

```matlab
catalog = noaa_station_catalog();
ny      = select_noaa_stations(catalog, struct('states', {{'NY', 'NJ'}}, 'active_only', true));
```

### noaa_station_details

```matlab
details = noaa_station_details(station_id, options)
```

| Field | Content |
|---|---|
| `id`, `greatlakes` | Station id and Great Lakes flag |
| `datums` | Table `name`, `description`, `api_code`, `value` [m]. Only datums the data API accepts are kept (`CRD`, `IGLD`, `LWD`, `MHHW`, `MHW`, `MTL`, `MSL`, `MLLW`, `MLW`, `NAVD`, `STND`; NAVD88 is read as `NAVD`, GL_LWD as `LWD`) |
| `water_level_segments` | Inventory table (`api_product`, `quality`, `first`, `last`); empty for predictions-only stations |
| `prediction_intervals` | Intervals `1`, `6`, `15`, `30`, `h`, `hilo` for harmonic stations; empty otherwise |

Options: `greatlakes` (skips the station record request), `harmonic_predictions` (from the catalog), `water_level_inventory` (default `true`; `false` skips the inventory request, as the Tides window does, which needs datums only), `web_options`. The request count is 2 (datums, inventory), plus 1 without `options.greatlakes`.

### noaa_station_list

```matlab
[StationList, not_found] = noaa_station_list(ids, options)
```

Options: `catalog` (default: the full catalog, fetched once), `progress_fcn(station_index, station_count, id)`, `web_options`. Ids missing from the catalog are returned in `not_found`. A station whose details request NOAA rejects keeps its catalog fields without datums or products and raises the warning `noaa:stationDetailsFailed`.

### download_noaa_water_levels

```matlab
[water_levels, windows] = download_noaa_water_levels(station_id, api_product, datum, first, last, options)
```

1. The range is intersected with the inventory segments of the product and quality (`options.segments`, or the inventory fetched live). Overlapping windows are merged, so no time is requested twice.
2. Each window is split into requests within the product's limit.
3. Replies are concatenated, sorted and de-duplicated on `DateTime`.
4. Regular products are put on a regular grid; gaps are NaN. `high_low` is never filled.

`options.quality` is `'verified'` (default) or `'preliminary'` (6-minute only). Output: table `DateTime` (UTC), `WaterLevel` [m on the datum] (plus `Type` for `high_low`). A product with no inventory in the range gives an empty table and no request.

### download_noaa_tide_predictions

```matlab
predictions = download_noaa_tide_predictions(station_id, datum, first, last, interval, options)
```

`interval` is `'1'`, `'6'`, `'15'`, `'30'`, `'h'` (default) or `'hilo'`. NOAA rejects `hi` and `lo`, so they are not offered. `options.harmonic_predictions = true` is required (from the catalog). Output: table `DateTime` (UTC), `Prediction` [m on the datum] (plus `Type` for `hilo`).

### noaa_water_level_downloader

```matlab
[Sdata, notFound] = noaa_water_level_downloader(idList, StationList, requested_datum, products, opMode, dBeg, dEnd)
```

| Input | Meaning |
|---|---|
| `idList` | Station ids |
| `StationList` | From `noaa_station_list` |
| `requested_datum` | Data API datum (`'MSL'`, `'NAVD'`, ...); stations that do not offer it are skipped ([Datum rules](#datum-rules)) |
| `products` | Product names ([below](#products-and-request-limits)) |
| `opMode` | `1` = whole inventory of the product; `2` = `[dBeg, dEnd]`, the same window for every station |
| `dBeg`, `dEnd` | Window (UTC) for `opMode = 2`: datetime, datenum or date text |

```matlab
catalog = noaa_station_catalog();
ids     = {'8518750', '8423898'};
SL      = noaa_station_list(ids, struct('catalog', catalog));
Sdata   = noaa_water_level_downloader(ids, SL, 'NAVD', 'Verified Hourly Height Water Level',...
              2, datetime(2020,1,1), datetime(2020,12,31));
```

The result has one `Sdata` element per station and product, in `idList` order. NOAA rejections are written to `status` and the loop continues; `noaa:noConnection` stops it.

### create_tide_file

```matlab
data_table = create_tide_file(station, datum, start_date, outName, progress_fcn, options)
```

See [Tide file](#tide-file).

## StationList and Sdata

### StationList (struct array, one element per station)

| Field | Content |
|---|---|
| `id`, `name`, `state` | Station id, name, state |
| `lon`, `lat` | Location [deg] |
| `greatlakes` | Great Lakes station |
| `active_indx` | Active water level station |
| `datums` | Struct array `name`, `description`, `api_code`, `value` [m] |
| `WL_products` | NOAA product name of each inventory segment (e.g. `Verified Hourly Height Water Level`) |
| `WL_api_product` | Data API product of each segment |
| `WL_quality` | `verified` or `preliminary` per segment |
| `startDate`, `endDate` | First and last time stamp of each segment (UTC) |
| `record_length` | Span of each segment (`calendarDuration`) |
| `predictions_products` | Struct array `value`, `description` of the prediction intervals (harmonic stations only) |
| `has_water_levels` | Measured water level station |
| `harmonic_predictions` | Harmonic (`R`) prediction station |

### Sdata (struct array, one element per station and product)

| Field | Content |
|---|---|
| `id`, `name`, `state`, `lon`, `lat` | Station identity and location |
| `WL_datum`, `TP_datum` | Data API datum used (`TP_datum = WL_datum`) |
| `WL_downloaded_product` | Product name |
| `TP_downloaded_product` | Prediction interval (`6`, `h`, `hilo`) or `''` |
| `record_length` | Inventory span of the product [years] |
| `WL` | Table `DateTime` (UTC), `WaterLevel` [m] (plus `Type` for `high_low`) |
| `TP` | Table `DateTime` (UTC), `Prediction` [m] (plus `Type` for `hilo`) |
| `Beg`, `End` | First and last `WL` time stamp (`NaT` when empty) |
| `status` | `ok`, `product not offered`, `no inventory in the requested window`, `datum not offered (offers: ...)`, `no data returned`, or `download failed: <NOAA message>`. `; tide predictions failed: <message>` is appended when only the predictions failed |

For 6-minute and hourly data, `WL` and `TP` are outer-joined on `DateTime`: both tables have the same time column, with NaN where one has no value. For `high_low`, observed and predicted highs and lows occur at different times, so `WL` and `TP` keep their own time stamps.

## Products and request limits

| Product name (`products`) | Data API product | Request limit | Notes |
|---|---|---|---|
| Verified 6-Minute Water Level | `water_level` | 31 days | |
| Preliminary 6-Minute Water Level | `water_level` | 31 days | `WL_quality = 'preliminary'` |
| Verified Hourly Height Water Level | `hourly_height` | 365 days | |
| Verified High/Low Water Level | `high_low` | 365 days | Never gap-filled |
| Verified Daily Mean Water Level | `daily_mean` | 3655 days | Great Lakes stations only |
| Verified Monthly Mean Water Level | `monthly_mean` | no limit (one request) | |
| Tide predictions (any interval) | `predictions` | 3655 days | |

The limits are NOAA's request-size limits as found by testing (NOAA does not document them). `noaa_request_chunks.m` splits a window into non-overlapping requests, each ending 1 minute before the next starts. Preliminary 6-minute data is offered, flagged by `WL_quality`.

## Datum rules

- All values are in meters.
- One rule for every station, Great Lakes included: `WL_datum` is the requested datum when the station offers it (NAVD88 is read as NAVD, GL_LWD as LWD).
- A station that does not offer the requested datum is skipped before any download. Its `Sdata` element has the status `datum not offered (offers: A, B, ...)` (`offers: none` for a station without datums). There is no fallback datum.
- `download_noaa_water_levels`, `download_noaa_tide_predictions` and `create_tide_file` also map datum names with `noaa_datum_code`.
- NOAA lists Great Lakes datum values relative to IGLD, so `noaa_station_details` adds an `IGLD` row (value 0) when NOAA does not list one.

## Predictions and record length

- Predictions come from harmonic (`R`) stations only. Subordinate stations are never used. Without the harmonic flag, `download_noaa_tide_predictions` stops with `noaa:notHarmonic` and sends no request.
- `noaa_water_level_downloader` downloads predictions only next to 6-minute, hourly and high/low data, over the downloaded windows. Daily and monthly means get none (`TP` empty, `TP_downloaded_product = ''`).
- `Sdata.record_length` is the inventory span of the product in years (365.2425 days per year): the sum of the segment durations, limited to the window when `opMode = 2`. It is not the count of valid data.
- Preliminary 6-minute data is flagged by `WL_quality = 'preliminary'` in the StationList.

## Tide file

`create_tide_file` writes the file read when `apply_random_tides = 1` ([[Model Inputs]], [[config_reference]] `tide_file`).

```matlab
data = create_tide_file('8423898', 'MSL', '20260101', 'chess_tidal_file.csv');
```

- **Layout.** A csv with columns `Date`, `Prediction` [m on the datum]. One row per hour from `start_date` 00:00 through `start_date` + 1 year - 1 day, 23:00 (UTC): 8760 rows, 8784 over a leap day.
- **Request.** One hourly request through `download_noaa_tide_predictions`. The hourly values are the on-the-hour points of the 6-minute series.
- **Stations.** Harmonic (`R`) stations only.
- **Harmonic check.** The optional `options.harmonic_predictions` tells the function the station is harmonic (the app passes `true`, because it lists harmonic stations only). When it is absent or empty, the station is looked up in the `tidepredictions` list of `noaa_station_catalog` (one extra request; a station not in the list counts as not harmonic). A station that is not harmonic raises `noaa:notHarmonic` before any predictions request.
- **Datum.** `'NAVD88'` is accepted for `'NAVD'` and `'GL_LWD'` for `'LWD'` (`noaa_datum_code`). The tide is added directly to the storm water levels, so use the datum of the storm (CHS) data.
- **Errors.** NOAA rejections and connection problems stop the function with NOAA's message. A reply that misses any hour of the year raises `create_tide_file:missingHours` and no file is written, because a short file would shorten the tide record CHESS samples from.
- **Progress.** The optional `progress_fcn(fraction, message)` is called with a fraction from 0 to 1 and a status text.

The app's Tides window ([[GUI Walkthrough]]) calls this function. It lists harmonic stations, filters them by name, state or id, reads the datums of the selected station from NOAA (meters, `MSL` by default) and takes a start date with a one-year range.

## Errors and warnings

| Identifier | Type | Raised when |
|---|---|---|
| `noaa:noConnection` | error | NOAA cannot be reached |
| `noaa:requestFailed` | error | NOAA rejects a request or returns an error reply; the message carries NOAA's text |
| `noaa:notHarmonic` | error | Tide predictions requested for a station without the harmonic-station flag; `create_tide_file` raises it before any predictions request |
| `noaa:noDataInChunk` | warning | A request is answered with "no data"; regular grids keep NaN there |
| `noaa:stationDetailsFailed` | warning | NOAA rejects the details request of one station in `noaa_station_list` |
| `noaa:unknownList`, `noaa:unknownProduct`, `noaa:unknownInterval`, `noaa:invalidMode` | error | Invalid list, product, interval or `opMode` input |
| `create_tide_file:missingHours` | error | The predictions reply misses any hour of the year; no file is written |
