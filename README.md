# RMoose's Forge of Empires Assortment

Dashboards and small tools for two Forge of Empires guilds. Live site: https://bigfatpig89-jpg.github.io/forge-of-empires/

| Dashboard | Guild |
|---|---|
| `en19` | Team Targets (en19, Uceria) |
| `en5` | Freyja's Warriors (en5, East-Nagach) |

The site opens on a main menu. Each dashboard has a sidebar with its sections (a section appears once it has data): Guild Treasury, Quantum Incursions (QI), Guild Battlegrounds (GBG), Guild Expeditions (GE), Great Buildings, Guild Buildings and Members (password protected). The menu also links to three tools that run in the browser (nothing is saved): the Guild Expeditions Report Generator (`#/report`), the Guild Contributions Processor (`#/contributions`) and the Event League Reports page (`#/events`), plus the Significant Game Changes page (`#/updates`), a dated list of important game updates.

This is an unofficial fan site and is not affiliated with InnoGames. A fuller description of the project is in `RMoose_FoE_Assortment_Project_Overview.md`.

## How it works

CSV exports go into `data/`. `python3 build.py` turns them into JSON files in `docs/data/`. `docs/index.html` (one file, no server) reads the JSON and draws the pages with Plotly (`docs/plotly.min.js`, version 2.35.2, hosted locally). The fonts are hosted locally too (`docs/fonts/`), so the site loads nothing from other websites. GitHub Pages serves the `docs/` folder.

Note the two different `data` folders: `data/` holds the CSV inputs, `docs/data/` holds the generated JSON.

## Weekly update

**Order of pulling the data (from Monday 23 Nov 2026).** Collect the exports in this order, using FoE Helper / Forge Hammer, as soon after Monday 8am server time as possible:

1. Visit the completed GE and GBG / QI season rankings first. This updates the participation values in the Member export, and gives the GE, GBG and QI exports.
2. Visit each member's city. This updates the data in the Great Buildings, Guild Buildings and Guild Treasury exports.
3. Download the remaining exports: Member and Eras.

Before 23 Nov 2026 the member cities were not visited, and the Member export was sometimes taken before the completed rankings (so its participation numbers could be out of date).

Then, with the exports saved:

1. Save each new export in the matching folder, named with the snapshot date (use the Monday):

   | Section | Folder | File name |
   |---|---|---|
   | Guild Treasury | `data/<dashboard>/treasury/` | `GuildGoods-YYYY-MM-DD.csv` |
   | Quantum Incursions | `data/<dashboard>/qi/` | `QI-YYYY-MM-DD.csv` |
   | Guild Battlegrounds | `data/<dashboard>/gbg/` | `GBG-YYYY-MM-DD.csv` or `GBG-PlayerList-YYYY-MM-DD.csv` |
   | Guild Expeditions | `data/<dashboard>/ge/` | `GE-YYYY-MM-DD.csv` |
   | Great Buildings | `data/<dashboard>/greatbuildings/` | `GreatBuildings-YYYY-MM-DD.csv` |
   | Guild Buildings | `data/<dashboard>/guildbuildings/` | `GuildBuildings-YYYY-MM-DD.csv` |
   | Eras (for the Num Members row) | `data/<dashboard>/eras/` | `Eras-YYYY-MM-DD.csv` |
   | Members | `data/<dashboard>/members/` | `Member-YYYY-MM-DD.csv` |
   | Event leagues (shared) | `data/events/` | any name (`.csv`) |
   | Significant game changes (shared) | `data/updates/` | any name (`.csv`, for example `updates.csv`) |

   `<dashboard>` is `en19` or `en5`. QI comes every two weeks and GBG once per season; the rest weekly. Missed weeks are fine, and charts break the line where data is missing.

2. Rebuild the data files (run from the project folder, the one containing `build.py`):

   ```
   python3 build.py
   ```

   It prints the number of rows per section (and asks for the Members password, see below). If a section prints 0 rows, check the folder and file name. Any file the build does not read (wrong prefix, `.CSV`, `.xlsx`, a typo) is reported as `WARNING: <file> is ignored`, so read the output before you publish. A file name without a date, or a GE week it cannot read, stops the build with a plain message.

3. Publish:

   ```
   git add .
   git commit -m "Add data for YYYY-MM-DD"
   git push
   ```

4. Wait a minute or two, then hard-refresh the site (Cmd+Shift+R).

## Preview locally (optional)

```
cd docs
python3 -m http.server
```

Open http://localhost:8000. Stop the server with Ctrl+C, then `cd ..` to return to the project folder.

## File formats

Dashboard CSVs are `;`-separated. They are read with a BOM-safe encoding, so the game's exports can be used as they are. The event league CSVs may use commas or semicolons.

| Section | Columns |
|---|---|
| Treasury | eraID, era, good, produceable (not used, see below), instock |
| QI | Player_ID, Player, Actions, Progress (Progress is the per-season score) |
| GBG | player_id, player, negotiations, battles, total, or the newer Player_ID, Player, Negotiations, Fights, Total, Attrition. Total = 2 x negotiations + battles. Cells like `1388 ↑ 15` are read as 1388. |
| GE | gexWeek, player ID, player, expeditionPoints, solvedEncounters, rank, trial. The week comes from the `gexWeek` column, not the file name. |
| Great Buildings | gbname, city_entity_id, member, level, max_level, ... (only `level` is shown) |
| Guild Buildings | building, level, eraId, era, member, guildPower, guildGoods (only `guildGoods` is used) |
| Eras | eraId, era, numberOfMembers, ... (only `numberOfMembers` is used) |
| Members | rank, member_id, member, points, eraID, eraName, guildgoods, activity_warnings, messages, gex_participation, gbg_participation, qi_participation (these three are not used, see Members section), won_battles, guildmember |
| Event leagues | Year, Event, Type, Server, ServerName, then one column per league level |
| Significant game changes | Date (YYYY-MM-DD), Time (optional, 24-hour server time such as 13:00), Description, Link (optional, must start with `https://` or `http://`). `;`-separated. |

**The Treasury `produceable` column is not used.** The game only updates that value after every guild member's city has been visited. That was not done before 23 Nov 2026, so the values in the older files are out of date. From 23 Nov 2026 the weekly order of pulling the data includes visiting each member's city, so the value is accurate in files from that date on. `build.py` still copies it into `treasury.json`, but the site never shows it; only `instock` is used. If it is ever used, ignore the files dated before 2026-11-23.

## Files in the project

- `build.py`: reads every CSV and writes `docs/data/<dashboard>/*.json`, `docs/data/dashboards.json` (the sections that have data for each dashboard), `docs/data/events.json` and `docs/data/updates.json`.
- `eras.py`: maps era names to eraIDs (used only when a treasury file has no `eraID` column).
- `gb_short_forms.csv`: Great Building short forms (`Great Building;Short form`). A new Great Building prints a warning and shows its full name until a row is added.
- `docs/index.html`: the whole site (menu, sidebar, all sections and tools). A Content-Security-Policy `<meta>` tag near the top limits what the page may load or send (see "Security notes").
- `make_zip.sh`: builds `~/Downloads/RMoose_FoE.zip` for uploading to Claude, without `.git`, the raw member CSVs and other unneeded files (see "Sharing the project with Claude" below).
- `RMoose_FoE_Assortment_Project_Overview.md`: the longer project description (how everything fits together, conventions, data cleaning history, gotchas). Useful for anyone, or any Claude chat, picking the project up.
- `docs/fonts/`: the site fonts as `.woff2` files (IBM Plex Sans 400 and 600, Fraunces 600) with their licence files (SIL Open Font License). `index.html` loads them through `@font-face`; the file names there must match the files in this folder.

## Sharing the project with Claude (`make_zip.sh`)

`make_zip.sh` (in the project folder, committed to the repo like the other files) creates `~/Downloads/RMoose_FoE.zip` for uploading to a Claude chat. It zips only the files git tracks plus new files that `.gitignore` does not exclude, so anything ignored (raw member CSVs, `.DS_Store`, `__pycache__`, other zips) and the whole `.git` folder (its config can hold a GitHub token) are left out automatically. It also skips `docs/plotly.min.js` (4.5 MB; copy it into the zip by hand only if page tests in a browser are wanted) and any `member*.csv`, and prints a safety check at the end that should show nothing. It deletes any old zip first.

If the file is ever missing (for example after a fresh clone, which may also lose the executable permission), restore it from the repo with `git checkout make_zip.sh`, then run `chmod +x make_zip.sh` if needed.

To use it, run from the project folder:

```
./make_zip.sh
```

`docs/data/en5/members.json` and `docs/data/en19/members.json` do appear in the zip. They are the encrypted files that are already public on the site, so that is expected. For small tasks, upload only the files involved instead of the whole zip.

## Where to change things

| To change | Edit |
|---|---|
| Add a dashboard | `DASHBOARDS` in `build.py` and `DASH` in `docs/index.html` |
| A new era appears in the game | `ERAS` in `eras.py`, and `ERA_SHORT` (and `GB_ERAS` if needed) in `build.py` |
| Low stock limit (100,000) | `LOW_STOCK` in `docs/index.html` |
| Members red-name minimums (en5: GE 64, GBG 750, QI 1000; en19: 1 each, so only 0 is red) | `MINS` in `docs/index.html` (one entry per dashboard; a value is red when it is below the minimum) |
| Date Trials were introduced | `TRIALS_START` in `build.py` |
| Date from which missing GE / GBG / QI file warnings are printed for member files (2026-08-01) | `WARN_FROM` in `build.py` (older member files never warn; delete the `if date < WARN_FROM: continue` line to warn for every file, or the whole check to remove the warnings) |
| Treasury Before / From toggle (en19 only) | `TREASURY_SPLIT` in `build.py` (re-run `python3 build.py`; add a dashboard to the dictionary to give it the toggle too) |

## Members section (password protected)

- Put the member exports in `data/<dashboard>/members/`. `build.py` asks for the password when it runs (typing is hidden), or reads the `MEMBERS_PASSWORD` environment variable. It writes only an encrypted `members.json`; the browser decrypts it after the password is entered. The password is never stored in the repo. Use a long password (12+ characters). Needs `pip install cryptography`.
- **Never commit the raw member CSVs.** `data/*/members/` and any `member*.csv` (anywhere in the project) are in `.gitignore`. Before pushing, `git status` should not list any member CSV. The data is not highly sensitive and the password is deliberately simple, so it keeps the section away from other guild members rather than from a determined attacker: the encrypted file is public and its password can be guessed offline.
- Week selector (top of the page): lists every member file date (the Monday dates) and defaults to the latest. It controls every section on the page: the chosen week is compared with the file before it. The earliest file has nothing to compare with, so it shows only the Members table.
- Members table: red name and red cell when Last GE, Last GBG or Last QI is under its minimum (a NEW value is not a number and is never red). A row with a blue background is a new member (in the chosen file but not the previous one, matched by player ID, so a renamed member is not marked). The earliest file has no previous file, so nothing is marked there.
- Reds and Status (last two columns of the Members table): Reds counts how many times Last GE, Last GBG or Last QI was below its minimum (the same red cells as above) in the 3-week window, which is the chosen member file plus any member files dated up to 14 days before it (so a skipped week shortens the window). Status follows Reds: 0 is Consistent, 1 to 2 is Watch, 3 or more is Offender. A member with no GE, GBG or QI record in the chosen file (all three are NEW or blank) is New; a member with a GE record but no GBG / QI record yet (second week) follows the number of reds. Last GBG and Last QI carry over for up to two weekly files, so one poor season can add reds in two weeks. A **Guild Status** section above the table gives the counts (Members, Consistent, Watch, Offenders, New) as coloured cards, Status is shown as a coloured pill, and **Consistent Members** and **Offenders** sections below the table list those members as name grids in green / red boxes (offenders with their reds in brackets, most first). They follow the Week selector. The code is in `showMembers` in `docs/index.html` (`win`, `reds`, `status`).
- Membership Changes (just before Copy top 10 gainers): New members (in the chosen file but not the previous one) and Members who left (in the previous file but not the chosen one), each with name and ID, and Name Changes (members whose ID is in both files but whose name differs), with ID, Previous Name and Current Name. Members are matched by player ID, so a name change is listed under Name Changes and is not counted as a new member or a member who left. If a file skips a week, the changes cover the whole gap between the two files shown.
- Data notes: some of the old en5 member files (36 files, up to 2026-08-25) were pulled on a Tuesday and keep their Tuesday date, so the week selector shows those dates; the build matches them to that week's Monday for GE, GBG and QI. Two member files use an earlier season file because none exists for their week: 2026-03-17 (Last GBG comes from the 2026-02-09 season, as no GBG file exists between then and 2026-03-23) and 2026-07-28 (Last GE comes from the 2026-07-20 week, as the 2026-07-27 GE week was excluded as partial). The build no longer prints a warning for them (see `WARN_FROM` below), but the page still notes it under the table when those weeks are chosen.
- Top 10 gainers (points, percentage, battles won) compare the chosen file with the previous one, and a button copies them as text.
- Milestones (below the Top 10 tables): members whose points crossed a milestone since the previous file, as a table of Name, Points and Milestone crossed. Milestones are every 100,000,000 below 1,000,000,000 and every 500,000,000 from 1,000,000,000 (1.5 billion, 2 billion and so on). If several were crossed in one week only the highest is shown. Sorted by milestone, lowest first (then by points). Members not in both files (new members) are left out, as in the gainers tables. The `ms` function in `showMembers` in `docs/index.html` defines the milestones.
- **Last GE, Last GBG and Last QI always come from the GE, GBG and QI files, never from the member file** (even though, with the order of pulling data from 23 Nov 2026, the Member export should now be up to date too). The member file's own `gex_participation`, `gbg_participation` and `qi_participation` columns are ignored: FoE Helper files hold running counters, and Forge Hammer files can be out of date if the completed season rankings were not visited before exporting. The GE, GBG and QI files are saved after visiting the completed rankings, so they are reliable. Last GE is the GE week of the same Monday. Last GBG and Last QI are the latest completed season dated on or before the member file, within 14 days, so mid-season the last completed season is shown. If a file is missing (for example no GE file for that Monday), the latest earlier file is used instead; the value is blank only when there is no earlier file at all. A player the file lists without a score shows 0. A player the file does not list at all shows **NEW** (for example, they joined after the season began); NEW is never marked red. `build.py` prints a `WARNING` whenever it had to use an earlier file or found none, for member files dated on or after `WARN_FROM` (2026-08-01); older files, with their known gaps, are silent, and the page states under the table which week or season each value comes from, and says when it is an earlier one. So save the GE, GBG and QI files for the same Monday before building.

## Notes on the pages

- Players are matched by ID and shown with their latest name. If two IDs share a name, the player dropdown adds `(ID ...)`.
- QI and GBG show active players only (score above zero). Ranking ties share a rank (1, 2, 2, 4). The All-Time Best Performances tables show the top 20 ranks and use each player's best record (earliest date if repeated).
- GE: the team chart is the percentage of possible encounters solved (total solved / (80 x all players that week, including inactive ones)), grey before Trials and one colour after, with a dashed line at the Trials date. The leaderboard ranks by encounters solved, then trial level, then expedition points. The All-Time table ranks the highest trial completed (all 80 encounters solved).
- Guild Treasury: goods under 100,000 are listed in the order of the GuildGoods file; if there are none, the 5 lowest goods are shown instead. On **en19 only**, the Total Stock by Era and Goods in stock charts each have a "From 2026" / "Before 2026" toggle (default: From 2026; the two toggles work independently, and the Era dropdown lists only eras that have snapshots in the chosen period). No snapshots exist between 2025-09-22 and 2026-09-28 and stock grew a lot in that time, so one chart flattened the earlier years. The toggle is set up by `TREASURY_SPLIT` in `build.py` and appears only when there are snapshots on both sides of the date. It needs no weekly action: new snapshots join the "From 2026" side automatically.
- Great Buildings: latest file only. Blue = the level went up (or the building is new) since the previous file; players who were not in the previous file are not marked. Gold = the highest level of that building (all tied owners). A ranking section below ranks the owners of a chosen building.
- Guild Buildings: total guild goods per player and age (columns in the order of the eras in GuildGoods, short forms from `ERA_SHORT`), a Total row and column, a Num Members row from the Eras file, a ranking of members by total goods, and a Goods Watchlist by Age (ages with at least one member, lowest goods per member first).
- Event League Reports: one section per event (Year + Event), with servers as rows (`en5:East-Nagach`) and the point thresholds for each league level as columns. In each league column the highest value is gold and the lowest is teal (all tied servers; nothing is marked if every server is equal). To the right of each table (below it on narrow screens) a horizontal stacked bar chart shows one bar per server, in the same order as the table: each coloured segment is the extra points needed to move up from the league below, so a bar ends at the top league's threshold, and the hover shows the full threshold for each league. Thresholds are cumulative, so the raw values are not stacked.
- Significant Game Changes (`#/updates`): entries newest first, each showing the date, the server time if given (`5 Nov 2026, 13:00 Server Time`) and the description. When a Link is given the description is the clickable text and opens in a new tab. To add an entry, add a row to `data/updates/updates.csv` and run `python3 build.py`. The build stops with a plain message if a date or time cannot be read, and ignores (with a warning) a link that does not start with `https://` or `http://`.
- Guild Expeditions page, Report Generator section (below Player History, both dashboards): pick any week in the data to get the same text report as the Report Generator tool, with a Copy button. Ranking and Guild Power are not in the data, so they are typed in (they stay when the week changes). It counts every player in the guild that week, including inactive ones. It needs no extra data or weekly action.
- Guild Expeditions Report Generator (top bar: GE Report Generator): upload a GE CSV (the file name does not matter) to get a text report to copy. Guild Contributions Processor: upload a treasury contributions log to get each player's totals by contribution type.

## Security notes

- **Content-Security-Policy.** `docs/index.html` starts with a `<meta http-equiv="Content-Security-Policy">` tag. It tells the browser that the page may only load scripts, fonts and data from this site and may not send data anywhere else. It is a safety net against cross-site scripting: if a player name ever reached the page unescaped, an injected script could not send the Members password or the decrypted data to another site. The page already escapes all names, so nothing is known to be wrong. Because the whole app is one inline script, the policy has to allow `'unsafe-inline'` for scripts; moving the script into its own file (`docs/app.js`) would let that be removed. If charts or fonts ever disappear after a change, open the browser console (Cmd+Option+J in Chrome): a CSP problem is reported there as "Refused to ... because it violates the following Content Security Policy directive". Fix the directive, or remove the tag temporarily to confirm it is the cause. GitHub Pages cannot send real HTTP headers, so a meta tag is the only option.
- **Plotly.** Version 2.35.2 (the first line of `docs/plotly.min.js` shows the version). To update, replace the file with a newer plotly.js release, check the charts in the local preview and commit.
- **GitHub access.** Use a fine-grained personal access token limited to this one repository (Contents: read and write) with an expiry date, keep it in the macOS Keychain (`git config --global credential.helper osxkeychain`) rather than in a file, and keep two-factor authentication on for the account.

## Troubleshooting

- **A section is missing from the sidebar:** the sidebar comes from `docs/data/dashboards.json`, which `build.py` writes. Check the folder and file names, re-run `python3 build.py`, and make sure `build.py` is the current version (replacing only `index.html` is not enough).
- **The page shows old data:** hard-refresh (Cmd+Shift+R). The page re-checks its data files on every load, so also confirm the preview server runs from this project's `docs` folder.
- **`git push` says the branch has no upstream:** run `git push --set-upstream origin main` once.
- **The fonts look wrong (default fonts shown):** check that `docs/fonts/` holds `ibm-plex-sans-400.woff2`, `ibm-plex-sans-600.woff2` and `fraunces-600.woff2`, and that they were committed. If a font file is missing the browser falls back to system fonts; nothing else breaks.
- **The site doesn't update:** check the repository's Actions tab for the Pages deploy status.
