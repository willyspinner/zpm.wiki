**tap table**

| `timestamp`  | `lat` | `long` | `zpm_id` |
| ------------ | ----- | ------ | -------- |
| 124012412499 | 102   | 90     | 101      |
| 125125192512 | 102   | 90.1   | 101      |

`zpm_id` is a foreign key reference to `zpm_id` in zpm table.

**zpm table**

measure zpm in time intervals

| `zpm_id` | `timestamp_start` (when we start recording this zpm) | `avg_lat` | `avg_long` | `zpm` | `interval` (interval of measurement in seconds) |
| -------- | ---------------------------------------------------- | --------- | ---------- | ----- | ----------------------------------------------- |
| 101      | 12401240124                                          | 102       | 90.1       | 2     | 15                                              |
| 2        | 124012409124                                         | 102       | 90.1       | 8     | 30                                              |

Each zpm table entry (one) has one or more tap entries (many).

`avg_lat`, `avg_long` may not make sense to put in `zpm` table because this can be calculated from the taps.