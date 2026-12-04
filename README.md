# SchoolDates: school year dates 2026–27 of 1,345 U.S. public school districts

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24798516.svg)](https://doi.org/10.5281/zenodo.24798516)

Key dates of the 2026–27 school year for 1,345 U.S. public school districts in 48 states and the District of Columbia, one row per district: first and last day for students and the first and last day of Thanksgiving, winter and spring break. Each row gives the day we read the district's calendar and the calendar we read.

- **File:** [`data/schooldates-2026-27-districts.csv`](data/schooldates-2026-27-districts.csv) — UTF-8, comma-separated, CRLF line ends, one header row, ISO 8601 dates. Version 2026-27.4 (file changed 2026-12-04).
- **Live version and documentation:** https://schooldates.org/data/ — the file there is rebuilt when districts change their calendars; this repository holds tagged snapshots.
- **Methodology:** https://schooldates.org/methodology/ · **Corrections:** https://schooldates.org/corrections/

## Columns

| column | type | description |
|---|---|---|
| `state` | string | U.S. state name, or "District of Columbia". |
| `district` | string | The district's full name as the district publishes it. |
| `first_day` | date | First day of school for students. Where the calendar gives it only for some grades, the date it gives; empty if the calendar has no first day. |
| `last_day` | date | Last day of school for students; empty if not given. |
| `thanksgiving_break_start` | date | First day of the Thanksgiving break as the district's calendar gives it. |
| `thanksgiving_break_end` | date | Last day of the Thanksgiving break; equals the start for a one-day break. |
| `winter_break_start` | date | First day of winter break as the calendar gives it (weekends included where the district lists them). |
| `winter_break_end` | date | Last day of winter break. |
| `spring_break_start` | date | First day of the break the district calls spring break; the longest one if it names more than one. |
| `spring_break_end` | date | Last day of that spring break. |
| `district_page_url` | url | The district's page on SchoolDates with every date of the year we read and the district's own wording. |
| `source_url` | url | The calendar we read: the district's calendar page where we know it, the state's published summary of district calendars where we read it from there, otherwise the district's website. |
| `read_date` | date | The day we last read that calendar (YYYY-MM-DD). A date already past by then, such as the first day, is kept from an earlier reading. |
| `unnamed_breaks` | string | Breaks in this row that are days the district closes school in that break's usual window without calling them a break (for example "Student & Staff Holiday"), separated by ";" (thanksgiving, winter, spring); empty when every break in the row is named by the district. |

Filled cells: first day 1239, last day 1139, Thanksgiving break 1311, winter break 1304, spring break 1266 of 1,345 rows (of these, 112, 86 and 76 are unnamed closures, see `unnamed_breaks`). Calendars read 2026-11-06 to 2026-11-13.

## Coverage and caveats

The file covers the districts whose own calendars we could read, not every district in the country (there are about 13,000). It is not a random sample, so treat counts by state as coverage, not as a representative share. An empty cell means the calendar we read gives no such date; we never estimate one. Districts revise calendars during the year: the district's own calendar, linked in `source_url`, is the one that counts.

## Copies

- Zenodo (DOI for all versions): https://doi.org/10.5281/zenodo.24798516
- Kaggle: https://www.kaggle.com/datasets/bilingoplus/us-school-district-calendars-2026-27

## License and citation

The compilation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, including commercially, with credit to SchoolDates. The dates themselves are facts published by the districts. Please cite:

> SchoolDates (BiLingoPlus LLC). *School Year Dates 2026–27 of 1,345 U.S. Public School Districts*, version 2026-27.4. https://schooldates.org/data/ · https://doi.org/10.5281/zenodo.24798516

Found a wrong date? Open an issue with the district's calendar link, or write to info@bilingoplus.com.
