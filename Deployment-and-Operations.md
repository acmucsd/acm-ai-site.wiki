# Deployment and Operations

Server access details (SSH/AWS logins) aren't on this public wiki, so check the API repo's README or ask your director.

## Site

We host the site on Netlify at [ai.acmucsd.com](https://ai.acmucsd.com), and merging to `main` deploys it. Build settings and the `REACT_APP_*` variables live in the Netlify dashboard, not the repo. `REACT_APP_API` should be `https://api.ai.acmucsd.com`.

The repo has no GitHub Actions, so nothing checks a PR before it merges. Make sure to run `npm run build` locally before merging anything big!

## API

Our API runs in Docker on an AWS EC2 instance, served at `api.ai.acmucsd.com`. Traefik sits in front of it and handles HTTPS with Let's Encrypt. Both are defined in `docker-compose.prod.yml`.

Every push to `master` runs the "Build and Deploy" GitHub Action (`.github/workflows/aws.yml`):

1. It builds the Docker image and pushes it to Docker Hub as `acmucsd/acm-ai-api:latest`.
2. It writes the production `.env` from the repo's GitHub secrets and copies it and the compose file to the server.
3. On the server it prunes old images, pulls the new one and recreates the containers.

Merging to `master` deploys straight to production, so be careful! To change an environment variable, such as `EVALUATORS` for a new eval server, update the GitHub secret and rerun the action.

## Database

The production database's connection string is the `MONGO_CONNECTION_STRING` GitHub secret. A GitHub Action (`mongodump.yml`) backs it up every day. Ask your director if you need to restore from a backup.
