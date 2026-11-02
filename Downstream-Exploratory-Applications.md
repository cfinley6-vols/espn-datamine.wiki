# Downstream Exploratory Applications

*Note: This section represents conceptual experimentation with the excavated data rather than the core archaeological deliverable.*

### Opponent Offensive Inversion
Because ESPN's team-level box score payload focuses heavily on offensive yards and efficiency, evaluating a team's defensive strength requires **opponent inversion**:
1. Isolate all games played by a target team (e.g., Tennessee).
2. Extract the offensive box scores of their opponents in those specific matchups.
3. Average those stats to derive the target team's defensive averages allowed (`avg_<stat>_against`).

This demonstrates how flattened JSON artifacts can be fed into future ranking algorithms or performance models.