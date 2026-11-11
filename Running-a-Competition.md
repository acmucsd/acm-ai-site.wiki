# Running a Competition

This is our checklist for the site side of a competition, from setup to clean-up. Many steps use the [Admin Portal](https://github.com/acmucsd/acm-ai-site/wiki/Admin-Portal). This is mainly intended for the dev team, so the competition team's work (dataset/eval server/starter kit) is separate from this!

## Do weeks before! "Start early and start often"

- [ ] Pick the name. See [Adding a Competition](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#pick-the-name-carefully).
- [ ] Decide how scores get in (eval server, tournament upload or by hand). This decides the leaderboard type.
- [ ] Create the competition in the admin portal. Set the dates, team sizes, cooldown, submission file name and divisions.
- [ ] Write the description. It's Markdown that shows on the landing page.
- [ ] Merge a site PR with the competition card, icon, profile page text and interest form link.
- [ ] If there's an eval server, add it to `EVALUATORS`, redeploy the API, and select it for the competition.
- [ ] Make sure to TEST the whole flow with a test competition. Register, make a team, have another account join it, submit, see leaderboard.

## Opening (Exciting!)

- [ ] Turn on Show in Portal. This removes whatever competition was in the portal before.
- [ ] Turn on Submissions Enabled.
- [ ] Turn on Leaderboard Enabled.
- [ ] Check `/portal` and the landing page while logged out and logged in.

## During

- Manage Teams in the Teams tab shows each team's submissions and the evaluator's messages. Check this if there are issues with teams having failed submissions.
- Set Score fixes a team's score by hand if needed. It adds a new score (does not edit old ones).
- Disqualify hides a team from the leaderboard.
- Find Usernames in the Users tab looks up participants who forgot their username.
- Fix bugs ASAP as they come up! Hopefully there aren't any bugs.

## Closing

- [ ] Turn off Submissions Enabled at the deadline. **IMPORTANT: The end date does NOT close submissions on its own.**
- [ ] For tournament competitions, run the tournament and upload the results.
- [ ] For `public_private` competitions, turn on Show Private Scores. The leaderboard switches to the private score, which decides the final ranking.
- [ ] Check the final leaderboard against the eval server or tournament results to make sure nothing has gone wrong!

## After (Congratulations!)

- [ ] Leave the competition in the portal for a bit, or turn off Show in Portal to show the "We will be back soon" page.
- [ ] Update the competition card with final stats! 
- [ ] Fix anything on this checklist that was missing or wrong, so it's better for next time!
