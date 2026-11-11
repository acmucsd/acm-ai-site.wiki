# Competitions Portal

The portal at `/portal` is where participants register for our current competition, make or join a team, and submit. Leaderboards have their own page, [Leaderboard](https://github.com/acmucsd/acm-ai-site/wiki/Leaderboard).

The code is in [`src/pages/Competitions/CompetitionPortalPage/`](https://github.com/acmucsd/acm-ai-site/tree/main/src/pages/Competitions/CompetitionPortalPage) on the site, and in the API's [competitions](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/competitions/index.ts) and [teams](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/teams/index.ts) routers. All of the page's state lives in the `CompetitionPortal` component and gets passed down as props, with no caching.

## Which competition it shows

The portal shows the one competition with Show in Portal on. Turning it on for one competition turns it off for the rest. With none on, the site shows a "We will be back soon" page.

## Pages

| URL | Page | Folder in `src/pages/` |
|---|---|---|
| `/competitions` | List of past and current competitions | `CompetitionsPage` |
| `/competitions/:name` | Landing page with the description and Register and Leaderboard buttons | `Competitions/CompetitionLandingPage` |
| `/portal` | The portal | `Competitions/CompetitionPortalPage` |
| `/competitions/:name/upload` | Submission upload | `Competitions/CompetitionUploadPage` |
| `/competitions/:name/leaderboard` | Leaderboard on its own page | `Competitions/CompetitionLeaderboardPage` |

The cards on `/competitions` come from `src/pages/CompetitionsPage/competitionsData.json`, not the database, so we add a card by hand for each new competition.

## Registering and teams

Participants have to be logged in. The landing page shows a Register button while submissions are enabled, and the portal prompts unregistered users too.

A registered user with no team can create one, picking a division if the competition has them, or join one from the Find Teams tab with its join code. Members find the code under the Invite button. Teams can't be created after the end date. Team names are unique across all competitions, so a name from a past competition can't be reused.

## Submitting

The Upload button on the My Team tab goes to `/competitions/:name/upload`. The file name must match the competition's `submissionFileName` glob, like `submission.csv` or `*.zip`, and the file must be 80 MB or smaller.

Submissions are rejected while Submissions Enabled is off or the team's cooldown hasn't passed. The cooldown (`submissionCooldown`, in seconds, default 60) counts from the team's last submission, failed ones included. The start and end dates don't close submissions, so remember to turn off Submissions Enabled at the deadline!

If the competition has an evaluator, the file goes to that eval server and the score comes back in the same request. See [Connecting an Eval Server](https://github.com/acmucsd/acm-ai-site/wiki/Connecting-an-Eval-Server). The API then saves the submission and uploads the file to S3. Some older comps have hardcoded setups here (see [Code that checks competition names](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#code-that-checks-competition-names)).

Afterwards the participant lands back on the portal, where the My Team tab shows the latest result and the eval server's message.
