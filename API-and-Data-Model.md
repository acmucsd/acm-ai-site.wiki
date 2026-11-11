# API and Data Model

This is a reference for the competition parts of our API. For setup, see [Local Development Setup](https://github.com/acmucsd/acm-ai-site/wiki/Local-Development-Setup).

The API is Express with Mongoose, and everything is under `/v1`. Routes are in [`src/routes/v1/`](https://github.com/acmucsd/acm-ai-api/tree/master/src/routes/v1) and models in [`src/models/`](https://github.com/acmucsd/acm-ai-api/tree/master/src/models).

## Auth

`POST /v1/auth/login` returns a JWT that lasts a week. The site sends it as `Authorization: Bearer <token>`. Routes use `requireAuth` (must be logged in), `optionalAuth` (works either way, returns more when logged in) or `requireAdmin`. Some admin and primary admin checks are done inside the route instead. See [Admin Portal](https://github.com/acmucsd/acm-ai-site/wiki/Admin-Portal#who-can-do-what) for the roles.

## Data model

Competitions are linked to everything else by their name (`competitionName`, a string), not by an ID. Users are linked by `username`.

| Model | What it holds |
|---|---|
| `User` | Login, email, profile, and the `admin` and `primaryAdmin` flags |
| `ModelingCompetition` | One competition and all its settings. See [Admin Portal](https://github.com/acmucsd/acm-ai-site/wiki/Admin-Portal#update-competition) |
| `competitionUser` | A user's registration for a competition, and their team |
| `competitionTeam` | A team: members, join code, division, score histories, submission list, disqualified flag |
| `competitionEntry` | One submission: team, S3 path, status, scores, eval server result |

How they connect:

- A `competitionUser` points to its team by ObjectId.
- A team lists its members by username and its submissions by entry ObjectId (`submitHistory`).
- An entry points to its team by ObjectId.

A few things that might trip you up:

- Team names are unique across all competitions, not per competition.
- Scores are arrays that grow with each new score. See [Leaderboard](https://github.com/acmucsd/acm-ai-site/wiki/Leaderboard#where-scores-come-from) for which ones each leaderboard type uses.
- Entry `status` is a number: 0 uploading, 1 uploaded, 2 verified (scored), 3 failed.

## Routes

Each router lists its routes with their auth checks next to them:

- [Competitions](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/competitions/index.ts), under `/v1/competitions`. Competition details, portal, leaderboard, registering, submitting, admin settings and results uploads.
- [Teams](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/teams/index.ts), mounted at both `/v1/teams` and `/v1/competitions/teams`. The site uses both, so search for both when you're looking for a call.
- [Users](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/users/index.ts), under `/v1/users`. Accounts, profiles, password reset and the admin role routes.
