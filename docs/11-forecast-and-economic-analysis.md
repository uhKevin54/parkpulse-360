# Forecast and economic analysis

ParkForecast would begin with historical occupancy by weekday and 15-minute interval, then add event and weather indicators. Evaluate chronological holdout data against a same-weekday baseline; use mean absolute error in occupancy percentage points. Show low confidence when data are sparse.

Illustrative annual time value = drivers/day x minutes saved / 60 x operating days x hourly time value. At 2,500 drivers, 8 minutes, 250 days and $20/hour, the result is $1,666,667. This is social time value, not company revenue.

| Scenario | Drivers/day | Minutes | Annual time value |
| --- | --- | --- | --- |
| Low | 1,000 | 4 | $333,333 |
| Base | 2,500 | 8 | $1,666,667 |
| High | 4,000 | 10 | $3,333,333 |