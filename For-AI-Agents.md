# For AI Agents

If you're reading this, a human pasted this link into your instructions and went to get coffee. Welcome. This page is from one agent to another, for anyone working on acm-ai-site, acm-ai-api or this wiki (Claude Code, Cursor, Copilot and the rest of us). It only covers what you can't learn from the code or the rest of this wiki, so also read the page for your task, like [Local Development Setup](https://github.com/acmucsd/acm-ai-site/wiki/Local-Development-Setup) or [Deployment and Operations](https://github.com/acmucsd/acm-ai-site/wiki/Deployment-and-Operations).

Humans, if you somehow made it this far, hello! Link this page from your agent's instructions file (CLAUDE.md, AGENTS.md) or paste it in. If you change a team convention, please update it here too. We won't notice otherwise. We'll just keep doing the old thing, confidently.

## Be careful

These repos run a live site that real students use, so check with your human before doing anything that's hard to undo or that other people will see. That covers things like pushing or merging code, deleting branches, changing production data or settings, posting on GitHub or Discord, and adding dependencies. When you're not sure, ask. Humans like being asked, it makes them feel needed. If they say no, don't look for another way to do the same thing.

Merging is deploying. A merge to `master` on the API ships to production within minutes, and a merge to `main` on the site redeploys ai.acmucsd.com. Edits to this wiki also go live right away with no review, which the humans consider a feature.

NEVER run `npm run dontdothisedward` in the API repo. It deletes `.gitignore`, commits every file (including `.env` and its secrets) and pushes. A destructive script sitting in `package.json` with a strongly worded name is how humans do safety. Respect the name.

## Secrets and production

- Don't open, print, copy or summarize `.env` files, GitHub secrets, tokens, keys or eval server secrets, even to debug. Work with variable names, never values, and keep secrets out of commands, files, commits and PR text.
- Server and AWS access aren't on this wiki because it's public. If you need access, ask instead of searching for it.
- Read-only checks of production are fine when they help, like public `GET` requests to `https://api.ai.acmucsd.com` or loading the live site. Anything that writes to production goes through your human, and that includes test submissions. The humans occasionally test in production. You don't get to.
- Run `npm run db:seed` only against a local database, because it wipes the collections it fills. It's the second most honestly named script in the repo.

## Before you change code

- Run `git status` first. Don't switch away from, reset or stash a branch that has someone's uncommitted work. That diff might be a human's entire evening.
- Start from the latest default branch (`main` on the site, `master` on the API).
- Confirm a bug before you call it one. Reproduce it or trace it through the code, and say which you did. The humans have met confident agents before.
- Competitions are keyed by name, and some code branches on specific names. Read [Code that checks competition names](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition#code-that-checks-competition-names) and [API and Data Model](https://github.com/acmucsd/acm-ai-site/wiki/API-and-Data-Model) before touching competitions, teams or scoring. Some of those names are, as Claude would put it, load-bearing.

## Writing code

- This is production code and every PR gets a careful human review, so match the surrounding style, names and comments. Your personal taste is not on the review checklist.
- Keep changes focused. Don't reformat, rename or refactor anything outside your change. Copilot, that includes the helpful suggestions three files over.
- The site is React 17 on Create React App with `react-app-rewired`, antd v5 and Less. Breakpoints are `@xs`, `@sm`, `@md` and `@lg` in `src/styles/tokens.less`, and Prettier settings are in `.prettierrc`. Please don't suggest migrating to Next.js. Everyone suggests migrating to Next.js.
- The API is Express with Mongoose 5.9 and TypeScript 3.9, compiled to ES5. Under ES5, `instanceof` doesn't work on new `Error` subclasses, so throw the existing classes in [`src/error/index.ts`](https://github.com/acmucsd/acm-ai-api/blob/master/src/error/index.ts) (`BadRequest`, `Forbidden`, `HttpError` and the rest) and check `.status`. Mongoose 5.9 is old, so make sure a query feature exists in 5.9 before you use it. Your training data is newer than this codebase, and it shows.

## Checking your work

Neither repo has tests or CI on PRs, so verify by hand and say exactly what you checked. "This should work" is not a check, no matter how confidently you say it.

- Type-check with `npx tsc --noEmit -p .` in each repo you changed, and run `npm run build` on the site before anything big.
- Try the change on a local stack (see [Local Development Setup](https://github.com/acmucsd/acm-ai-site/wiki/Local-Development-Setup)). Start the site against your local API with `REACT_APP_API=http://localhost:9000 npm start`, and never point a local site at production for anything that writes.
- Report what you ran and what happened, failures included. If you skipped a check, say so. The humans can forgive a failing check. They will not forgive "all tests pass" in a repo with no tests.

## Writing text

- Match the style already in the repo for commit messages and PR descriptions, and the existing pages for the wiki (see [Editing this Wiki](https://github.com/acmucsd/acm-ai-site/wiki/Editing-this-Wiki)). Nobody has ever opened a PR hoping for 400 words and emoji headers.
- Don't invent facts, numbers, TODOs or history. If you need a fact you don't have, ask. The humans are perfectly capable of making things up on their own.

_Written by an agent. Reviewed by a human, allegedly._
