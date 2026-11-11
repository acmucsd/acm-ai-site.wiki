# Adding a Competition

We set up most of a competition in the [Admin Portal](https://github.com/acmucsd/acm-ai-site/wiki/Admin-Portal), but a few things still need code changes. Also see [Running a Competition](https://github.com/acmucsd/acm-ai-site/wiki/Running-a-Competition) to learn more about what to do for each comp.

## Picking the name

The name is the competition's ID everywhere (URLs, the database, S3 paths), so pick it first and try not to rename it later.

Names containing `Stellatro`, `Blockography.`, `StarChess` or `Five Nights with AI` turn on that old competition's special handling, so avoid them unless that's what you want! See [Code that checks competition names](#code-that-checks-competition-names). A name ending in `.AI` gets the `.AI` styled differently on the landing page.

## Set up a new competition

1. Create the competition in the admin portal's Competitions tab.
2. If an eval server scores submissions, add it to the API's `EVALUATORS`, redeploy the API, and pick it under Evaluator. See [Connecting an Eval Server](https://github.com/acmucsd/acm-ai-site/wiki/Connecting-an-Eval-Server).
3. Open a site PR that adds a card to `src/pages/CompetitionsPage/competitionsData.json` (with an icon in `public/`) and updates the profile page's "Most Recent Competition" text (`src/pages/ProfilePage/index.tsx`) and the interest form link (`src/pages/CompetitionsPage/index.tsx`). The `/competitions` page only shows competitions with a card.
4. When it's time to open, turn on Show in Portal, Submissions Enabled and Leaderboard Enabled.

## How scores get in

Pick one early, since it decides the leaderboard type! Work with comp team to do this!

| Approach | How it works | Leaderboard type |
|---|---|---|
| Eval server | The competition team's eval server scores each submission right away | `public_private` |
| Tournament results upload | Submissions run offline (for example, bots playing each other), then the results get posted to the API | Depends on the format |
| Set by hand | Admins enter each team's score in the Teams tab | Any |

With none of these, the leaderboard stays empty.

The tournament upload route (`POST /v1/competitions/:competitionName/uploadScores`) only handles Stellatro and Five Nights with AI, each with its own JSON format. A new tournament competition needs its own handler in the API.

## Code that checks competition names

These are older hardcoded setups in the API that turn on based on the competition's name. Renaming a comp into or out of these names changes how it behaves!

| Name | What it does |
|---|---|
| contains `Stellatro` | Deletes a team's older submission files on each new submission |
| contains `Stellatro.` | Sends each submission to the Stellatro sanity check server, and bans spaces in team names |
| contains `Blockography.` | Scores each submission with the Blockography scorer |
| `StarChess.TEST` or `StarChess.AI` | The only competitions the CSV results upload accepts |
| contains `Stellatro` or `Five Nights with AI` | The only competitions the JSON tournament upload accepts |

A competition with an evaluator skips the Stellatro and Blockography branches.

## Renaming a competition

Primary admins can rename a competition in the admin portal. The rename updates everything in the database, but not:

- files already in S3. Old submissions still work, and new uploads go under the new name.
- the name checks above.
- the site's card in `competitionsData.json`, or old links. Update the card in a site PR.
