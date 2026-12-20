# Kildwick Level Crossing

A small phone-friendly web page that shows whether the level crossing at Kildwick (Skipton Road, Crosshills, on the Leeds to Skipton line) is likely to be **up** or **down**, with a countdown to the next change, the next closures, and the trains behind them.

It is a single static file with no build step, designed to be saved to an iPhone Home Screen.

> **This is a forecast, not a barrier sensor.** Times are estimates and can be early or late. Always follow the lights, barriers and signals at the crossing. Never use this page to decide whether it is safe to cross.

## What it shows

- **UP, CLOSING or DOWN**, with a `~` countdown (in seconds or minutes) to the expected change. Within 3 minutes of a forecast closure, or when a closure may already be starting, the card turns amber and says CLOSING instead of showing a green UP.
- A short "Forecast only. Always obey the lights and barriers." line directly under the status card.
- **Coming up:** forecast open and closed periods, including "May open" gaps between closures, with the train behind each closure.
- **Trains:** the next few trains as origin → destination, with headcode, direction, delay, and a plain-English description of the type of train (for example "Stopping passenger train" or "Freight train"), taken from the headcode's first digit.
- Cancelled trains are dimmed and struck through, and the page refreshes straight away when you reopen it.
- A **Live / Not live** line. If the data is more than 2 minutes old, or the forecast does not cover the current time, the page shows **?** and says to treat the crossing as closed. It never shows UP on stale data.

## Where the data comes from

Forecasts come from the free [Mind the Gates](https://mindthegates.uk/crossing/kildwick) API, which is built from Network Rail open data (timetable, live train movements and signalling). It includes freight and engineering trains and live delays.

```
GET https://mindthegates.uk/api/v1/crossing/kildwick?horizon=60
```

- No API key. CORS is enabled, so the page calls it directly from the browser.
- The page refreshes every 30 seconds (the API caches for 20 seconds). Please do not poll faster.
- API docs: <https://mindthegates.uk/api/docs>
- Free for personal and non-commercial use, with credit to Mind the Gates and a link. Their terms ask for the link to go to the crossing's page; this page credits them in small text at the bottom and links to their homepage instead. Commercial use needs their permission.
- There is no uptime guarantee. It is an independent project, not affiliated with Network Rail.

This page is not affiliated with Mind the Gates, Network Rail or Northern.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `apple-touch-icon.png` | 180×180 Home Screen icon (a level crossing barrier) |
| `LICENSE` | MIT licence for the code |
| `README.md` | This file |

## Hosting on GitHub Pages

1. Put `index.html` and `apple-touch-icon.png` in the root of the repository.
2. In the repo, go to **Settings → Pages**. Set the source to **Deploy from a branch**, choose **main** and **/ (root)**, then save.
3. After a minute or two the page is live at `https://<username>.github.io/<repository>/`.

No secrets are involved, so a public repository is fine.

### Updating

Upload the changed file again (**Add file → Upload files**, same filename) and commit. Pages redeploys in 1 to 2 minutes. If the Home Screen app still shows the old version, close it fully and reopen it, or load the address in Safari with `?v=2` on the end.

## Add to iPhone Home Screen

1. Open the page address in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. If you previously added it with an older icon, delete the old shortcut first. iOS caches the icon.

## Testing without the live API

Add `?mock=1` to the address, for example `https://<username>.github.io/<repository>/?mock=1`. The page then uses made-up data with a closure a few minutes ahead, so you can check the layout and countdown.

## Configuration

Settings are at the top of the `<script>` in `index.html`:

| Setting | Default | Meaning |
|---|---|---|
| `SLUG` | `kildwick` | Crossing identifier in the Mind the Gates API. Any listed crossing works. |
| `REFRESH_SEC` | `30` | How often to fetch fresh data. |
| `STALE_SEC` | `120` | How old data can be before the page shows **?**. |
| `FETCH_TIMEOUT_MS` | `10000` | Request timeout. |

The `horizon=60` in the `API` address sets how many minutes of forecast to request (up to 90).

## How it works

- The API returns a `timeline` of open and closed periods. The page finds the period containing "now" and counts down to its end, ticking every second between fetches.
- Closures are matched to trains by time, ignoring cancelled trains.
- On a rate limit (`429`) the page waits for the `Retry-After` period, and on any failure it keeps the last forecast until it goes stale.
- All times are shown as received from the API, in UK local time.

## Known limitations

- **Forecast only.** Barrier positions are not published anywhere, so the closure times are estimates built from train times. Kildwick is a signaller-operated (CCTV-monitored manual barrier) crossing, so closures vary and can be long.
- **Open page only.** There are no alerts. A web page cannot notify you in the background or when the phone is locked, and iPhones do not support vibration from web pages. Proper alerts would need push notifications and a small server.
- **Not tested against every case.** The logic was checked against sample data and mock mode. If the API changes its response format, the page will show an error and **?** rather than a wrong answer.
- Depends on a third-party service that can change or go offline.

## Licence

The code is released under the [MIT licence](LICENSE).

The licence covers this repository's code only. The forecast data comes from [Mind the Gates](https://mindthegates.uk/api/docs) and is subject to its own terms: free for personal and non-commercial use, with credit and a link, and Network Rail's open data licence behind it. If you reuse this code commercially, you need to agree terms with Mind the Gates for the data.
