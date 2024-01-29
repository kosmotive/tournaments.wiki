# Definition Examples

## Division

Suited for **3+ participants**.

```yml
stages:
- id: division
  name: Division
  mode: division

podium:
- division.placements[:3]
```

## Division with Return Matches

Suited for **3+ participants**.

```yml
stages:
- id: division
  name: Division
  mode: division
  return-matches: true

podium:
- division.placements[:3]
```

## Preliminaries + Knockout + Match for 3rd Place

Suited for **5+ participants**.

```yml
stages:
- 
  id: preliminaries
  name: Preliminaries
  mode: groups
  min-group-size: 3
  max-group-size: 4
-
  id: main_round
  name: Main Round
  mode: knockout
  played-by:
  - preliminaries.placements[0]
  - preliminaries.placements[1]
-
  id: playoffs
  name: Match for 3rd Place
  mode: division
  played-by:
  - main_round.placements[2]
  - main_round.placements[3]

podium:
- main_round.placements[0]
- main_round.placements[1]
- playoffs.placements[0]
```