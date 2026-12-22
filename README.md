# UCSD Free Room Finder

**Find a free room, or find where your class is, at UCSD.**

Live at <https://campus-map.ucsd-cssa.com/>

![Campus map with the time picker open, showing how many rooms are free in each building](docs/screenshot.jpg)

## What it's for

- **Find a free room for self-study or a group meeting.** Pick a date and time
  range, and each building shows how many of its classrooms are free for that
  whole time. For example, in the screenshot (Mon 11/16, 1:00–3:30 PM), Center
  Hall (CENTR) shows `2/25`: 2 of its 25 classrooms are free the entire time
  from 1:00 to 3:30 PM.
- **Find where your class is.** Search for a course, like `CSE 11`, and you'll
  see its classroom. In fall 2026, its lectures are in GH 242 and CENTR 115.
  The map shows you the building, and the 3D view shows you the room inside
  it, so you won't get lost on campus. (TSS doesn't show where classes are,
  which is one reason we built this.)

## Architecture

```mermaid
flowchart LR
    scraper["<b>scraper_tss/</b><br/>requires TSS_COOKIE<br/>scrapes quarter schedules"]

    subgraph static["static/"]
        direction TB
        data["data/<br/>quarter schedules"]
        indoor["indoor/<br/>3D indoor models"]
        campus["campus/<br/>3D buildings"]
    end

    src["<b>src/</b><br/>requires all static data<br/>renders the app"]

    scraper --> data
    data --> src
    indoor --> src
    campus --> src
```

1. **`scraper_tss/`**
   - Input: `TSS_COOKIE` in `.env` (a UCSD login cookie).
   - Output: the quarter schedules,
     `static/data/classrooms-<TERM>.txt` and `classrooms-<TERM>-full.txt`.
2. **`static/`**
   - `data/`: quarter schedules, from our scraper. This is the only part that
     needs updating, about once a quarter.
   - `indoor/`: 3D indoor models, from
     [wenhaoquestion/ucsd-classrooms](https://github.com/wenhaoquestion/ucsd-classrooms).
   - `campus/`: 3D buildings, from the UC San Diego Campus Map's 3D building
     data (the source is recorded in `static/campus/buildings.json`).

   `indoor/` and `campus/` are stable, so in most cases they don't need
   changes.
3. **`src/`**
   - Input: all of `static/`.
   - Output: the map (a React front end with no back end).

### How the scraper works

1. **Get the section list (public, fast).** A public Class Planner API lists
   every course in the quarter and its sections. It needs no login.
2. **Get rooms and times (needs login, slow).** Rooms and meeting times can
   only be looked up by section number, so the scraper sends the section
   numbers from step 1 to Class Planner's `/schedules` API, which needs the
   login cookie. It sends one request at a time, 15 seconds apart.
3. **Cache.** Every response is saved in `scraper_tss/.cache/<TERM>/`. If a run
   stops partway, run the same command again and it continues from where it
   stopped.
4. **Write the output.** Once every section is cached, it writes the two
   files in `static/data/`.

## Development

### 1. Install Node.js

Install [Node.js](https://nodejs.org/) **version 24.2 or later** (the scraper
needs it). Then, in the repository root:

```sh
npm install
```

### 2. Get your login cookie

You need a UCSD account that can sign in to Class Planner.

1. Sign in at <https://classplanner.apps.ucsd.edu/>.
2. Open DevTools (right click → **Inspect**) and go to the **Network** tab.
3. Type something in the Class Planner search bar (for example `CSE 11`).
4. Click one of the requests to `/api/v1/...`, open **Headers**, and under
   **Request Headers** copy the whole value of `Cookie`.

   ![Chrome DevTools Network tab after searching CSE 11 in Class Planner: a courses request is selected, and the Cookie value under Request headers is blurred](docs/cookie-devtools.jpg)

5. Create a `.env` file in the repository root and paste it between the
   single quotes:

   ```sh
   TSS_COOKIE='...'
   ```

`.env` is git-ignored. **Never commit or share your cookie**: it is your
login. Cookies expire, so get a fresh one right before each run.

### 3. Run the scraper

The term code is the quarter plus the last two digits of the year: `FA`
(fall), `WI` (winter), `SP` (spring). Spring 2027 is `SP27`.

```sh
npm run scrape -- SP27
```

> [!IMPORTANT]
> **A full quarter takes about 40 to 50 minutes. This is on purpose.** Slow,
> one-at-a-time requests lower the risk of the account being banned and are
> gentler on UCSD's servers. Run it **about once a quarter**: schedules don't
> change much, and running it every day raises the risk.

If it stops partway (for example, the cookie expired), fix the cause and run
the same command again. It continues from the cache. To scrape a quarter from
scratch, delete `scraper_tss/.cache/<TERM>/` first.

When it finishes, you have the new quarter's files in `static/data/`.

### 4. Run the app

```sh
npm run dev      # serves the app at http://localhost:8000/
```

Pick a date in the new quarter to check the map. Then commit the two new files
in `static/data/` and push. Pushing to the `backup-calendar-changes` branch
redeploys the live site.

## Maintenance

> [!WARNING]
> **TSS changes often.** In the last five months it changed about three times:
> UCSD moved from the old system to the new TSS, the new TSS first needed no
> login, and now it requires authentication. It may change again. **Before each
> quarter, check that the scraper still runs.**

To check without waiting for a full run, `npm run scrape -- SP27 --dry-run`
shows whether the quarter is listed and how long the run will take, without
using your cookie. Class Planner only lists a few current quarters, so scrape
a quarter while it is listed.

> [!CAUTION]
> **Not every detail is verified.** The scraper was written quickly and confirmed
> to work for the current quarters, but some assumptions in the code may not be
> fully accurate and need more research. If the map shows something that looks
> wrong, the scraper is a good first place to look.

## Project structure

### Front end: pages, components, lib

Each page has its own folder in `src/pages/`:

```text
src/pages/MapPage/
├── MapPage.tsx     the page
├── components/     components the page uses
└── lib/            helper functions
```

A page only uses the components in its own `components/` and the helpers in
its own `lib/`. It never imports code from another page or from a shared
folder. Images and data (`src/assets/`, `static/`) are fine.

This keeps the app as simple as possible for now. If the app grows to many
pages, it will need a shared place for common code, but one folder per page is
enough today.

### Scraper: self-contained, clear input and output

- `scraper_tss/` is self-contained. It must not import code from outside its
  folder (for example from `src/`). npm dependencies are fine.
- It needs a clear input (the term code and `TSS_COOKIE`) and produces a
  clear output (the two quarter schedule files in `static/data/`).

## Map image

The map image was made with
[this tool](https://sheeptester.github.io/words-go-here/misc/ucsd-map.html)
(zoom 17, x: -6 to 5, y: -6 to 5), then compressed to WebP with
[Squoosh](https://squoosh.app/) at quality 60.

## Thanks

Thanks to [SheepTester](https://github.com/SheepTester/uxdy/tree/main/classrooms),
who first built the classrooms website and the scraper this one is adapted
from, and to [wenhaoquestion](https://github.com/wenhaoquestion/ucsd-classrooms),
whose work the 3D features build on. Licensed under MIT (see `LICENSE`).
