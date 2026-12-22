# Hong Kong General Holidays

Hong Kong general holidays, mirrored from the government's official calendar.

Data source: [1823.gov.hk general holidays iCal feed](https://www.1823.gov.hk/common/ical/en.json)

---

## Endpoint
https://opendata.myexample.work/hksar/holidays/index.json

---

## Schema

Machine-readable [JSON Schema](https://json-schema.org/) (draft 2020-12) files are published beside the data. They define the required fields, types and allowed values, and do not allow extra fields.

| Schema | Describes |
|---|---|
| [`hksar/holidays/schema.json`](https://opendata.myexample.work/hksar/holidays/schema.json) | `index.json` |

---

## `hksar/holidays/index.json`

```json
{
  "holidays": [
    { "name": "The first day of January", "year": 2026, "month": 0, "date": 1 },
    { "name": "Lunar New Year's Day", "year": 2026, "month": 1, "date": 17 }
  ]
}
```

| Property | Type | Description |
|---|---|---|
| `holidays` | `Holiday[]` | Holidays by year, oldest first (currently 2023–2027). At least one entry |

### `Holiday`

| Property | Type | Description |
|---|---|---|
| `name` | `string` | Holiday name, as published by the source. Not empty |
| `year` | `integer` | Calendar year (2000–2100) |
| `month` | `integer` | Month, **0-indexed** (`0` = January … `11` = December), matching JavaScript `Date` conventions |
| `date` | `integer` | Day of the month (1–31) |

---

## Notes

- Each entry is a re-shaping of one `vevent` in the source iCal feed. The feed only carries recent years, so past years are kept here after it drops them; a sync only adds years that are missing.
- `month` is 0-indexed to match `Date.getMonth()`/`new Date(year, month, date)` in JavaScript. Add 1 when formatting for display or other date libraries.

---

## Usage Example

```js
const BASE = 'https://opendata.myexample.work';
const { holidays } = await fetch(`${BASE}/hksar/holidays/index.json`).then(r => r.json());

const isHoliday = (d) => holidays.some(h =>
  h.year === d.getFullYear() && h.month === d.getMonth() && h.date === d.getDate()
);

console.log(isHoliday(new Date()) ? 'Public holiday today' : 'Not a public holiday');
```
