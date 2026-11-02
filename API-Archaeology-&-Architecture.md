# API Archaeology & Architecture

Through network traffic analysis and payload inspection of ESPN's web clients, we mapped a three-tier API structure for college football data retrieval.

### Tier 1: Standings & League Structure
* **Endpoint:** `https://site.web.api.espn.com/apis/v2/sports/football/college-football/standings?group=80`
* **Discovery:** The `group=80` parameter isolates the NCAA Football Bowl Subdivision (FBS).
* **Recovered Output:** `espn_fbs_teams.csv` (138 teams, team IDs, conference names, and conference IDs).

### Tier 2: Scoreboard & Event Scheduling
* **Endpoint:** `https://site.web.api.espn.com/apis/site/v2/sports/football/college-football/scoreboard`
* **Discovery:** Supports date chunking (`dates=YYYYMMDD`) and result expansion (`limit=500`) to avoid pagination truncation during high-volume Saturday game slates.
* **Recovered Output:** `espn_2026_fbs_season_games.csv` (950 games with event IDs, timestamps, teams, scores, venues, and neutral-site flags).

### Tier 3: Summary Payload (Deep Game Metadata)
* **Endpoint:** `https://site.web.api.espn.com/apis/site/v2/sports/football/college-football/summary?event={event_id}`
* **Discovery:** Houses the complete game payload including drive history, play-by-play sequences, win probabilities, and box score statistics.