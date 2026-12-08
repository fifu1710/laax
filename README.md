# LAAX Briefing

Single-page briefing for LAAX (Flims Laax Falera): 5-day forecast with hourly details and new snow, snow depths, avalanche bulletin, lifts, open slope kilometres, snowparks and webcams (with last-hour animation). German or English, desktop and phone.

No server, no build, no dependencies. `index.html` is the whole app; `apple-touch-icon.png` is only the iPhone home-screen icon.

## Use

- **Hosted:** upload `index.html` and `apple-touch-icon.png` to any static host (GitHub Pages: Settings, Pages, branch `main`, folder `/ (root)`). Open the URL on the phone and add it to the home screen.
- **Local:** open `index.html` by double-click.

Options in the URL: `?lang=de` or `?lang=en` (default: browser language), `?demo=1` (made-up snowfall to see all highlight levels and the falling snow).

## Data sources (all called by the browser)

- **Forecast and snow forecast:** Open-Meteo, MeteoSwiss ICON-CH2 model (free for non-commercial use, CC BY 4.0, credited on the page).
- **Snow report, avalanche bulletin, lifts, slopes, snowparks:** `https://www.xplores.ch/api/public/resorts/laax/` (`weather`, `lifts?season=winter`), the API behind laax.com. Public and sends `Access-Control-Allow-Origin: *`, but undocumented. If a block breaks, check the payload shape first.
- **Webcams:** Roundshot, `https://laax.roundshot.com/<slug>/structure.json`.

## Where to change things

The script in `index.html` has these parts, top to bottom: translations (`I18N`), page rendering, a "data layer" (one block per data source), and `load()`.

- Webcams: the `CAMERAS` list in the `webcams` block of the data layer (key = Roundshot slug). The first camera is also the page background.
- Location and elevations: the `RESORT` object in the `resort` block (`elevations` = valley and mountain: the two snow columns and the two temperatures on the day chips; the hourly table is valley only).
- Update interval: the last line (`setInterval`, every 10 minutes), plus the Reload button.

Not available without a server: caches that survive a reload, and the "download" of the full 360° image as a file (the link opens it at Roundshot instead).
