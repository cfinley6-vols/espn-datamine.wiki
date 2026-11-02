# Schema Traversal & Data Dictionary

By executing recursive JSON parsing on the `summary` endpoint payload, we mapped the taxonomy of statistics logged by ESPN's data recorders.

### Discovered Taxonomy Summary
* **15 Team-Level Statistical Metrics** (`boxscore.teams[].statistics`): First downs, efficiency rates, yardage splits, penalty counts, possession time, and turnovers.
* **50 Player-Level Statistical Categories** (`boxscore.players[].statistics`): Categorized by passing, rushing, receiving, fumbles, defense, interceptions, kick/punt returns, kicking, and punting.

The complete list of mapped keys and user-facing labels is preserved in **`logged_statistics.txt`** in the root directory.