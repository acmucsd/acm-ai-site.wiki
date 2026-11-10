# Editing this Wiki

Anyone on the dev team can edit this wiki, so please help us keep it up to date! There isn't really a review process for this wiki and everything just goes live immediately, so make sure what you write matches the code before you save.

## Keep pages true and updated

- If your PR changes routes, settings, environment variables or setup steps, please update the page it affects before you merge.
- Delete anything that's wrong or no longer used.
- When a new member joins, have them follow [Local Development Setup](https://github.com/acmucsd/acm-ai-site/wiki/Local-Development-Setup). If they run into to trouble setting up, you can add to that page!

## What belongs in this wiki?

| Kind of information | Where it goes |
|---|---|
| Setup, running a competition, using the admin portal | This wiki |
| Behavior or limits a reader needs to finish a task | The wiki page for that feature |
| Bugs and missing features | Issues tracker (and let the team know) |
| Field lists, ID formats, exact routes | Keep it in the code! |
| Change logs and history | Git history and PR descriptions |

## Style

- Assume the reader is new to the codebase
- Describe how things work now, but don't use words like "currently", "new" and "soon" because those are too relative.
- Put file names, routes, settings fields and commands in `code`.
- Link to a file or folder instead of citing line numbers
- Link to another page on the wiki when relevant. Try not to repeat too much information

## Consistency

Make sure to keep the wording consistent! Try to use the same words so everyone has a shared vocabulary. Here are four examples of common words (there are a lot more than this):

| Term | Meaning |
|---|---|
| Submission | One uploaded file. The API stores it as an entry (`competitionEntry`) |
| Eval server | The competition team's scoring service |
| Evaluator | The competition setting that picks an eval server |
| Division | A team category, stored as `teamGroups` |
