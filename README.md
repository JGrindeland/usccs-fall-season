# USCCS 2026 Fall Regular Season page

Live at https://2026-usccs-fall-season.netlify.app/ (embedded on collegeclubsoccer.com).

- `scripts/pull.py` pulls schedules, results, standings and player stats from SportsEngine's public season-microsite feed.
- `scripts/build.py` builds `site/index.html` (fonts, crest and team logos are embedded).
- `.github/workflows/refresh.yml` runs both twice a day, ~7 AM and 7 PM Central (GitHub may run scheduled jobs late) and commits only when the page itself changed (SportsEngine name switches are held steady via `data/se_names.json`, and a game whose stats come back blank keeps its last good stats); Netlify deploys each commit.

On-demand refresh: Actions tab → "Refresh season data" → Run workflow.

Stats from USCCS reports:
- Goals, assists and clean sheets come from the live stat Google sheet (RAWresponses tab, link-viewable); each refresh downloads it to `data/sheet_stats.csv`.
- Yellow/red cards come from the misconduct export in `data/cards.csv` (replace the file to update; National Championship dates Nov 11–15 are left out). Card type comes from the reason (cautions = yellow; 2nd caution, violent conduct, abusive language, DOGSO, serious foul play, spitting = red).
- Cards come only from the CSV (self-reported cards in the sheet are ignored). SportsEngine's score is the record: reported goals above a team's score are dropped. Repeat submissions for a team-game aren't added together (per player, the highest count in any one submission). SportsEngine's per-game player stats (`data/se_game_stats.json`) are merged game by game with the raw responses: the same player in the same game is one entry (higher goals/assists kept), anything in only one source is filled in, and when the sources credit different scorers the raw response wins. Season totals are the sum of the games. Goalkeeper clean sheets also come from SportsEngine's goalkeeper lines: a goalkeeper listed in a game where the team conceded 0 gets the clean sheet (shared if more than one played), unless a raw response already credits that team-game.
- `data/review.md` lists anything that couldn't be matched.

Conferences: `data/conferences.json` maps each division to West, Central or East (from the stat sheet's Conference column; Northwest, Utah, Oregon II and Women's SoCal II had no reports and default to West). Edit that file to move a division.

Display rules:
- Standings are computed from game results, not copied from SportsEngine's table (which can be stale): only games marked Final with both scores count; games between teams from different standings tables (e.g. Rocky Mountain vs Southwest) don't count; 3/1/0 points, GD capped at 5 per game; order = points, head-to-head points, GD, GF. Left-out games are listed in `data/review.md`. games marked "In progress" in SportsEngine show as Final on the schedule but are not counted in standings (SportsEngine's own standings already exclude them). "TBD" placeholder rows are removed from standings. CSU San Marcos uses the logo in `assets/csusm_logo.webp`.

Netlify site: 2026-usccs-fall-season (publishes `site/` from `main`).
