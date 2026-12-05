# Provenance: Georgia 2025-2026 Regular Session

This repo is the archive of one finished legislative session: **Georgia 2025-2026 Regular Session**
(OpenStates session id `2025_26`, 2025-01-13 to 2026-04-02). It holds only that session's folder:

    country:us/state:ga/sessions/2025_26/

| | |
|---|---|
| Bills | 5,480 |
| Files | 12,084 |
| Bills with roll-call votes | 1,124 |
| OpenStates' count when copied | 5,480 (API 2026-12-05) |
| Source | the raw history: [`govbot-history/ga-legislation-scraper`](https://github.com/govbot-history/ga-legislation-scraper) |
| Source commit | [`9bf86ff85282f22b7a34ed324a16a18875b42177`](https://github.com/govbot-history/ga-legislation-scraper/tree/9bf86ff85282f22b7a34ed324a16a18875b42177) (2026-06-16T16:18:53+00:00) |
| Built on | 2026-12-05 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/ga/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`17d9bf26447de9fa7f2155907f894acc2323d7b5`](https://github.com/chihacknight/govbot/tree/17d9bf26447de9fa7f2155907f894acc2323d7b5)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (280 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
