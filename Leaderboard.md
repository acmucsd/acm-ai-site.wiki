# Leaderboard

Every competition has a leaderboard at `/competitions/:name/leaderboard`, and the portal shows the same table in its Leaderboard tab. Both read the same API route `GET /v1/competitions/:competitionName/leaderboard`, which needs no login. The columns are defined in [`leaderboardColumns.tsx`](https://github.com/acmucsd/acm-ai-site/blob/main/src/pages/Competitions/CompetitionPortalPage/leaderboardColumns.tsx).

```mermaid
flowchart LR
    eval[Eval server scores a submission] --> scores
    upload[Results upload] --> scores
    hand[Admin sets a score by hand] --> scores
    scores[(Each team's score lists)] --> route[Leaderboard API route ranks teams by latest score]
    route --> page[Leaderboard page]
    route --> tab[Portal Leaderboard tab]
```

## Where scores come from

Each team has an array of scores, where the latest score appended is used on the leaderboard.

| Field | Used by competition leaderboard type |
|---|---|
| `scoreHistory` | `wld`, `basic_score`, `mse` |
| `publicScoreHistory`, `privateScoreHistory` | `public_private` |
| `winHistory`, `lossHistory`, `drawHistory` | `wld` |

Scores come from an eval server when a team submits, from a results upload in the admin portal, or from an admin setting one by hand. Some older competitions may have more hardcoded setups.

## Ranking

The API drops disqualified teams and sorts the rest by their latest score, highest first, or lowest first for `mse`.

For `public_private`, teams are ranked by public score until Show Private Scores is on. Private scores aren't sent at all until the setting is on, so teams can't tune their models to the scores that decide the final ranking.

## Leaderboard types

`leaderboardType` is set when the competition is created and can be changed in the admin portal. Each repo has its own `LEADERBOARD_TYPES` list (`src/actions/competition.ts` on the site, `src/models/modelingCompetition.ts` in the API), so adding a new type means changing both and adding its columns!

Every leaderboard has Rank and Team columns, plus Division if the competition has divisions.

| Type | Other columns | Notes |
|---|---|---|
| `wld` | Score, W, L, D | Latest wins, losses and draws |
| `public_private` | Score, Public Score, Private Score | Private shows `—` until Show Private Scores is on |
| `basic_score` | Score | |
| `mse` | MSE | Lower is better |

## Hiding it

Leaderboard Enabled hides the leaderboard on the landing page and in the portal tab. The API doesn't check this, so the data is still public at the endpoint and on `/competitions/:name/leaderboard`.
