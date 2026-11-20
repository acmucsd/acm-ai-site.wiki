# Connecting an Eval Server

For each competition, the comp team will build an eval server (scoring service), and our API sends it each submission and gets a score back. This page is the contract between the two, so please build your eval server to match it! The API side is in [`src/evaluators.ts`](https://github.com/acmucsd/acm-ai-api/blob/master/src/evaluators.ts) and the `newScore` route in the [competitions router](https://github.com/acmucsd/acm-ai-api/blob/master/src/routes/v1/competitions/index.ts).

The contract covers scoring one submission at a time, which fits competitions where a file can be scored on its own, like a predictions CSV. For tournament-style competitions where submissions play each other, see [Adding a Competition](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#how-scores-get-in).

Here's one successful submission:

```mermaid
sequenceDiagram
    participant Site
    participant API
    participant Eval as Eval server
    participant DB as MongoDB and S3
    Site->>API: Upload file
    API->>API: Check login, team, cooldown and file
    API->>Eval: POST /score with the file
    Eval-->>API: Status and scores
    API->>DB: Save entry and file, add scores if SCORED
    API-->>Site: Result without the private score
```

If the eval server errors or doesn't reply, the participant gets an error and theres no saving in the DB.

## Configuring the API

The API reads its eval servers from the `EVALUATORS` environment variable. It should be a JSON object keyed by name:

```
EVALUATORS={"fnwai": {"url": "https://eval.example.com", "secret": "..."}}
```

In production this comes from the `EVALUATORS` GitHub secret on the API repo, so changing it means redeploying after updating the secret. Leave the trailing slash off the URL.

Then pick the evaluator for the competition in the admin portal (Competitions tab, Update Competition, Evaluator). The dropdown lists the names from `EVALUATORS`.

## What the API sends

```
POST {url}/score
Authorization: Bearer {secret}
x-participant-id: {team ID}
Content-Type: application/octet-stream

<the raw file>
```

The team ID is the team's MongoDB ObjectId as a hex string. The body is ONLY the uploaded file. The API waits up to 30 seconds.

Before sending, the API has already checked the participant's login, registration, team, cooldown, file name pattern and the 80 MB limit (see [Competitions Portal](https://github.com/acmucsd/acm-ai-site/wiki/Competitions-Portal#submitting)).

## What the API expects back

A 2xx response with this JSON:

```json
{
  "status": "SCORED",
  "public_score": 0.82,
  "private_score": 0.79,
  "error_code": null,
  "error_detail": null,
  "submissions_remaining_today": 4
}
```

| Field | Type | Meaning |
|---|---|---|
| `status` | `"SCORED"` or `"FAILED"` | Anything other than `SCORED` counts as failed |
| `public_score`, `private_score` | number or null | Scores to add to the team's history |
| `error_code`, `error_detail` | string or null | Shown to the participant when the file fails |
| `submissions_remaining_today` | number | Passed back to the site |

An invalid file should come back as a 2xx with `"status": "FAILED"` and a readable `error_detail`, so the participant sees what was wrong. Use error statuses only for the cases below.

## Errors the API understands

| Eval server returns | Participant sees |
|---|---|
| 429 with `{"error": {"resets_at": "..."}}` | "Daily submission limit reached. Resets at ..." |
| `{"error": {"code": "competition_closed"}}` | "Submissions are closed." (403) |
| Any other non-2xx, no response, a timeout or non-JSON | "Scoring service unavailable. Try again shortly." (500) |

A 429 MUST include `error.resets_at`, otherwise the API errors and the participant gets a confusing message.

When the eval server returns an error, the API does not save anything about their submission. The participant can retry right away.

## What the API does with the result

The API saves a `competitionEntry` and uploads the file to S3, whatever the result. Then:

- If the status is `SCORED`, it appends `public_score` and `private_score` to the team's `publicScoreHistory` and `privateScoreHistory`. It does not write `scoreHistory`, so the competition must use the `public_private` leaderboard type.
- The entry stores the public score as `score`, the private score as `trueScore`, plus the status, `error_code` and either `"Public score: X"` or `error_detail` as its message.
- The participant gets the entry back without the private score.

## Limits

The API's own cooldown (`submissionCooldown`, per team) applies whether or not there is an eval server. Daily limits are up to the eval server, keyed on `x-participant-id`, and reported with a 429.

The API doesn't check the competition's dates on submission, so an eval server that should stop accepting files at a certain time should return `competition_closed`. Turning off Submissions Enabled in the admin portal also works!

