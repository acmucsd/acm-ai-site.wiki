# Admin Portal

The admin portal at `/admin/portal` is where we set up competitions, manage teams and manage other admins, and admins can reach it from the user menu. The code is in [`src/pages/AdminPortalPage/`](https://github.com/acmucsd/acm-ai-site/tree/main/src/pages/AdminPortalPage).

## Who can do what

There are two roles, stored as flags on the user: `admin` and `primaryAdmin`. Changes take effect right away (no need to log out and back in).

| Action | Admin | Primary admin |
|---|---|---|
| Open the admin portal | Yes | Yes |
| Create a competition, change its settings and description | Yes | Yes |
| Rename a competition | No | Yes |
| Manage teams: view submissions, set scores, disqualify | Yes | Yes |
| Upload results | Yes | Yes |
| See the admin list, search usernames and emails | Yes | Yes |
| Promote someone to admin or primary admin | No | Yes |
| Remove an admin | No | Yes |

A primary admin can't remove themselves, so there's always one left. To demote a primary admin to a regular admin, remove them and promote them again.

### The first primary admin

Promoting someone needs a primary admin, so the very first one has to be set directly in MongoDB. Make sure to set BOTH flags, because most admin routes only check `admin`:

```
db.users.updateOne({username: "someone"}, {$set: {admin: true, primaryAdmin: true}})
```

## Competitions tab

### Update Competition

Pick a competition to load its settings. Primary admins also see a rename box, but please read [Renaming a competition](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#renaming-a-competition) before using it!

These settings save together with Update Settings:

| Setting | What it does |
|---|---|
| Submissions Enabled | Whether submissions are accepted. This is the ONLY thing that closes submissions (the dates aren't checked) |
| Show Private Scores | Switches a `public_private` leaderboard to private scores. Turn it on when the competition ends |
| Leaderboard Enabled | Shows or hides the leaderboard on the site. The API still serves it |
| Show in Portal | Makes this the competition on `/portal` and takes the others out |
| Leaderboard Type | See [Leaderboard types](https://github.com/acmucsd/acm-ai-site/wiki/Leaderboard#leaderboard-types) |
| Min / Max Team Size | Max is enforced when joining a team. Min isn't enforced |
| Submission Cooldown | Seconds between a team's submissions. Default 60 |
| Start / End Date | Shown on the site. No new teams after the end date |
| Submission File Name | Glob pattern the file name must match, for example `submission.csv` or `*.zip` |
| Divisions | Optional. Teams pick one when they're created |
| Evaluator | Which eval server scores submissions. See [Connecting an Eval Server](https://github.com/acmucsd/acm-ai-site/wiki/Connecting-an-Eval-Server) |

The description is Markdown and saves separately with Set New Description. A preview shows under the text box.

### Create Competition

Fill in the name, description, dates, submission file name and leaderboard type. Show in Portal and Evaluator aren't on this form, so set them afterwards under Update Competition. Leave Truth CSV blank (nothing uses it).

## Teams tab

Manage Teams lists a competition's teams with their members, latest score, submission count and status. Expand a team to see each submission's result and eval server message.

- Set Score adds a new score to the team's history by hand (the old ones stay). For `wld` competitions it sets only the score, not wins, losses or draws.
- Disqualify hides a team from the leaderboard, and Reinstate brings it back.

Upload Competition Results takes a CSV with the header `teamName,score,wins,draws,losses,timeStamp`. Only the StarChess comps accept it, so other tournament results go through `uploadScores` instead (see [How scores get in](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#how-scores-get-in)).

## Users tab

Primary admins can promote any user to admin or primary admin, and remove admins. Find Usernames searches usernames and emails, for participants who forgot their username.
