# Spotify Playlist Metadata Extractor

**Archiving playlist metadata before it disappears.**

Python · Jupyter · Spotify Web API · openpyxl

---

## The problem

Streaming libraries are not permanent. Tracks get removed from Spotify without warning when licensing deals expire, when a label pulls a catalogue, or when regional rights change — and Spotify keeps no user-facing record of what left.

A playlist that quietly drops from 1,200 songs to 1,190 tells you nothing about *which* ten disappeared. Once a track is gone, the title, artist, and album that would let you find it elsewhere are gone with it.

This tool treats playlist metadata as something worth archiving in its own right. It extracts full metadata for every track in your playlists and writes it to a local spreadsheet — a permanent, offline snapshot you can regenerate later and compare, making silent removals visible.

---

## What it does

Reads a spreadsheet of Spotify track URLs → fetches full metadata from the Spotify Web API → writes a formatted Excel workbook, one sheet per input tab.

```
Spotify.xlsx  ──►  Extract IDs  ──►  Spotify Web API  ──►  Spotify_Details.xlsx
(track URLs)       (regex)          GET /tracks/{id}       (full metadata)
                                          ▲   │
                                   skip if │   │ write
                                   cached  │   ▼
                                     track_cache.json
                                  (checkpoint every 25)
```

**Output columns:** Title · Artist(s) · Album · Duration · Release Date · Explicit · Spotify URL

**Key features**

- **Resumable** — every fetched track is cached to disk and checkpointed every 25 tracks. Interrupted runs pick up exactly where they stopped.
- **Quota-aware** — distinguishes a short rate-limit throttle from a 24-hour daily quota reset, and exits cleanly on the latter instead of freezing for a day.
- **Fault-tolerant** — auto-refreshes expired tokens, retries transient server errors with backoff, and caches negative results so dead tracks aren't retried forever.
- **Partial output** — writes a usable workbook even when a run stops early, with unfetched rows clearly marked.

---

## Results

Completed run across a two-tab collection:

| Metric | Hindi | English | Total |
|---|---|---|---|
| Track links in source file | 725 | 502 | 1,227 |
| Unique tracks after de-duplication | 725 | 484 | 1,208 |
| Metadata retrieved | 725 | 502 | 1,227 |
| Failed / unresolved | 0 | 0 | 0 |
| Returned blank (market-restricted) | 5 | 0 | 5 |

Two incidental findings: the English tab held **18 duplicate track links** that were invisible in the Spotify interface, and **5 tracks returned empty metadata** due to market licensing restrictions (see [Known limitations](#known-limitations)).

> **Note:** the sample `Spotify.xlsx` and `Spotify_Details.xlsx` in this repo are trimmed to a handful of rows for privacy. The counts above reflect the full original run.

---

## Getting Spotify API credentials

Free, instant, no approval process. Takes about two minutes.

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and log in with a normal Spotify account.
2. Click **Create app**.
3. Fill in the form:

| Field | Value | Note |
|---|---|---|
| App name | anything | ⚠️ must **not** start with `Spot` — reserved by Spotify |
| App description | anything | not validated |
| Redirect URI | `http://127.0.0.1:8888/callback` | ⚠️ must use `127.0.0.1`, **not** `localhost` |
| API/SDKs | Web API | tick this box |

4. Click **Add** next to the redirect URI before saving — typing it alone isn't enough.
5. Open the app → **Settings** → copy the **Client ID**, then click **View client secret**.

### Two gotchas that reject the form

- **App naming:** any name beginning with `Spot` is refused. `Spotify Details Fetcher` fails; `Track Metadata Fetcher` is accepted.
- **Redirect URI:** Spotify no longer accepts the hostname `localhost` — use the literal loopback address `127.0.0.1`. This project never actually uses the URI (the Client Credentials flow doesn't redirect), but the field is mandatory.

> ⚠️ **Never commit your Client Secret.** It's a password. This repo's `.gitignore` excludes `.ipynb_checkpoints/`, since Jupyter's autosave snapshots are a common source of accidental credential leaks. If a secret has ever been committed, rotate it in the dashboard — deleting the file doesn't clear git history.

---

## Installation

```bash
git clone https://github.com/[your-username]/spotify-playlist-extract.git
cd spotify-playlist-extract
pip install -r requirements.txt
```

Requires Python 3.8+.

## Usage

1. Open `get_spotify_details.ipynb` and set your credentials in the config cell:

```python
CLIENT_ID     = "YOUR_CLIENT_ID_HERE"
CLIENT_SECRET = "YOUR_CLIENT_SECRET_HERE"
```

2. Place `Spotify.xlsx` in the same folder as the notebook.
3. Run all cells (**Kernel → Restart & Run All**).

Progress prints every 25 tracks. If the run stops on the daily quota, just run it again the next day — cached tracks are skipped automatically.

### Input format

No headers needed. One Spotify track URL per row, one column per sheet. Sheet names carry through to the output. Both of these are accepted:

```
https://open.spotify.com/track/4n1fgIJ6WtHxfBimbDav8v
https://open.spotify.com/track/4n1fgIJ6WtHxfBimbDav8v?si=abc123
```

### Configuration

| Setting | Default | Purpose |
|---|---|---|
| `BASE_DELAY` | `0.15` | seconds between requests; auto-increases after throttling |
| `MAX_RETRIES_PER_TRACK` | `5` | attempts before giving up on a track |
| `LONG_WAIT_THRESHOLD` | `120` | `Retry-After` above this (seconds) is treated as a daily quota reset |

---

## Engineering challenges

The interesting part of this project wasn't the happy path.

### The batch endpoint no longer exists

The original design used `GET /v1/tracks?ids=…` (50 tracks per call) — roughly 25 requests for the whole collection. It returned **HTTP 403 on the very first call**.

A 403 on a well-formed request with valid credentials points you at a permissions problem, which is the wrong place to look. Spotify removed the batch endpoint entirely in a February 2026 API revision, with no deprecation window. The `popularity` field was dropped in the same change.

Reworking to `GET /v1/tracks/{id}` restored functionality but multiplied request volume roughly fifty-fold, which set up the next problem.

### A 429 that meant something entirely different

Per-track requests triggered rate limiting. Ordinary 429s are easy — honour the `Retry-After` header and continue.

Then one arrived with `Retry-After: 85940`. Just under **24 hours** — a daily quota reset for Development Mode apps, not a throttle. The retry logic at the time treated all 429s identically and would have frozen the kernel for a full day.

The fix splits on magnitude:

```
429 received
   │
   └─► read Retry-After
          ├─ ≤ 120s  ──►  sleep, continue loop
          └─ > 120s  ──►  raise DailyQuotaHit
                            └─► flush cache, write partial .xlsx, exit cleanly
```

### Caching added one day too late

Caching wasn't in the original design. It went in after the first quota lockout — by which point ~600 successfully-fetched tracks had been lost, because nothing was ever written to disk. Those requests consumed quota and produced valid data that couldn't be recovered.

Against a hard daily limit, that's not an inefficiency, it's a day of budget spent for nothing. Persistence should have been designed in from the start.

### A crash after all the expensive work was done

```
ValueError: Cannot convert {'isoString': '2000-05-01T00:00:00Z'} to Excel
```

`release_date` is normally a string. For some tracks it arrives as a nested dict, and openpyxl rejects anything that isn't a string, number, date, or boolean — failing at the *write* step, after every API call had already succeeded. Without the cache this would have meant re-fetching everything against an already-spent quota.

Fixed with a defensive coercion applied to every field rather than a patch for the one that broke:

```python
def safe_str(value):
    if value is None:
        return ""
    if isinstance(value, dict):
        return value.get("isoString", "") or str(value)
    if isinstance(value, (list, tuple)):
        return ", ".join(safe_str(v) for v in value)
    return str(value)
```

A schema inferred from sample responses is a hypothesis, not a contract.

### Summary

| Problem | Symptom | Resolution |
|---|---|---|
| Batch endpoint removed | HTTP 403 on first call | Switch to single-track endpoint |
| Rate limiting | HTTP 429 intermittently | Honour `Retry-After`; adaptive delay |
| Daily quota | `Retry-After` ≈ 24 hours | Threshold detection; clean exit |
| Work lost on failure | 600 tracks re-fetched | On-disk cache, checkpointed |
| Inconsistent field type | `ValueError` at write step | `safe_str()` coercion on all fields |
| Market restrictions | Empty metadata, HTTP 200 | Documented; not resolvable |

---

## Known limitations

- **Development Mode quota** caps throughput at a few hundred tracks/day. Large collections need several sessions.
- **Market-restricted tracks** return HTTP 200 with a valid ID but empty title/artist and `restrictions: {'reason': 'market'}`. Authenticated API access does **not** resolve this — tested and confirmed — which suggests the restriction is applied at the catalogue level rather than being a function of auth state.
- **`popularity` is gone** following the February 2026 API changes.
- **Track URLs only.** Album and playlist URLs aren't expanded into constituent tracks.

## Possible extensions

- **Snapshot comparison** — run periodically and diff successive outputs into a dated log of removals. The natural completion of the original goal.
- **Playlist URL support** — accept a playlist link and enumerate its tracks automatically.
- **Market parameter** — expose the `market` query param to test whether an alternative market surfaces restricted metadata.
- **Richer export** — surface ISRC, track number, and disc number, already retained in the cache but not written to the workbook.

---

## Repository structure

```
spotify-playlist-extract/
├── get_spotify_details.ipynb   # main notebook
├── Spotify.xlsx                # input: track URLs by tab (trimmed sample)
├── Spotify_Details.xlsx        # output: full metadata (trimmed sample)
├── requirements.txt
├── .gitignore
└── README.md
```

`track_cache.json` is excluded from version control — it's large (~2.6 MB for 1,208 tracks) and fully reproducible.

---

## Key learnings

- **Third-party APIs change without notice.** Code written against a documented interface can stop working with no deprecation window, and the error rarely tells you that's what happened.
- **Design for resumption before you need it.** Any process long enough to be interrupted will be.
- **Read the whole error, not just the status code.** The difference between a 5-second pause and a 24-hour freeze was one number in a response header.
- **Validate at the boundary.** One inconsistently-typed field crashed the run after all the expensive work was complete.

---

## License

MIT
