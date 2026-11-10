# Local Development Setup

Make sure you have both repos running, the API ([acm-ai-api](https://github.com/acmucsd/acm-ai-api)) on port 9000 and the site ([acm-ai-site](https://github.com/acmucsd/acm-ai-site)) on port 3000. You can do a lot of frontend work without the API (which is private for anyone outside of the ACM AI team). Make sure you have the API running for anything backend related, such as competitions work.

## What you need

- Node.js 18 or newer.
- MongoDB running locally. Use Docker (Atlas or cloud account not required):

```
docker run -d -p 27017:27017 --name mongo -v data-vol:/data/db mongo:latest
```

## Run the API

```
cd acm-ai-api
npm install
cp sample.env .env
npm run dev
```

`npm run dev` restarts the server whenever you save a `.ts` file. MongoDB has to be running first. If the API can't reach it, it logs the error and keeps running, so check the terminal if requests hang.

### Environment variables

Set in `.env`. You can leave out anything else in `sample.env`.

| Variable | What it does | Needed locally? |
|---|---|---|
| `MONGO_CONNECTION_STRING` | Mongo URL, for example `mongodb://localhost:27017/acm_ai_api` | Yes |
| `JWT_SECRET` | Signs login tokens. Any string works locally | Yes |
| `MODE` | Anything except `production` sends S3 calls to LocalStack at `localhost:4566` | Leave as `test` |
| `AWS_BUCKET` | Bucket for submission files | Only to test submissions |
| `AWS_ACCESS_KEY`, `AWS_SECRET` | AWS credentials for S3 and email | No |
| `SES_REGION` | AWS region for password reset emails | No |
| `MAIL_CHIMP_API_KEY` | Adds new users to the newsletter | No |
| `EVALUATORS` | Eval servers competitions can use. See [Connecting an Eval Server](https://github.com/acmucsd/acm-ai-site/wiki/Connecting-an-Eval-Server) | Only to test an eval server |

### Test data

`npm run db:seed` wipes the users, registrations, teams, competitions and submissions, then fills them with test data. DO NOT RUN THIS ON PRODUCTION. It creates the logins `test` / `test12`, `admin` / `admin12`, and `testinguser1` / `testuser1` through `testinguser8` / `testuser8`.

To use the admin portal, give the admin user flags:

```
mongosh acm_ai_api --eval 'db.users.updateOne({username: "admin"}, {$set: {admin: true, primaryAdmin: true}})'
```

If the seed didn't create any competitions, you can use admin portal to make a competition.

To test submitting, run LocalStack with a bucket named after `AWS_BUCKET`. Without it, uploads fail and the submission is saved as failed.

## Run the site

```
cd acm-ai-site
npm install
```

Create a `.env` file in the repo root:

```
REACT_APP_API=http://localhost:9000
```

Then run `npm start`. The site opens on port 3000. Needs restart if `.env` is changed.

The About and Alumni pages also read `REACT_APP_BOARD_BIOS`, `REACT_APP_BOARD_SHEET_KEY` and `REACT_APP_BOARD_SHEET_ID`, which you only need when working on those pages.
