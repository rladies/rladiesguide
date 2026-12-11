---
title: "Cross-Repo Build Architecture"
linkTitle: "Build Architecture"
weight: 10
aliases:
  - /organization/tech/build-architecture/
---

The RLadies+ website build is the most interconnected piece of our infrastructure.
Two repos feed into it, and a failure in one place can silently break the chain.
This page maps out how everything fits together.

Every cross-repo step authenticates as [Jinx]({{% relref "/global-team/jinx" %}}), our GitHub App.
There are no personal access tokens and no SSH deploy keys left in this pipeline — if you are adding a step that needs to reach another repo, mint a Jinx token rather than introducing a credential of your own.

## The build pipeline

When someone submits a new directory entry or opens a content PR, the path to the live website looks like this:

1. **Airtable** receives a new submission (directory entry), or a contributor opens a PR
2. **Source repos** (`directory` or `awesome-rladies-creations`) process the data and create or update a PR
3. The source repo **triggers a preview build** on `rladies.github.io` via `workflow_dispatch`
4. **`rladies.github.io`** checks out `directory`, builds the Hugo site, and deploys a preview to Netlify
5. The preview build **posts a comment** back to the originating PR with the preview link
6. Once the PR merges, the next **scheduled production build** picks up the changes

## What connects to what

```text
directory                            rladies.github.io
  airtable-update.yml ──dispatch──▶  build-preview.yaml
  retrigger-website.yml ─dispatch──▶   │
                                       ├── checks out directory
awesome-rladies-creations              ├── deploys to Netlify
  trigger-website.yaml ──dispatch──▶   └── comments on source PR
```

Each arrow is a short-lived Jinx installation token, minted in the job that needs it by `actions/create-github-app-token` and expiring within the hour.

## Credentials involved

| Connection                             | Credential                           | Stored in                          | Type                   |
| -------------------------------------- | ------------------------------------ | ---------------------------------- | ---------------------- |
| Source repo dispatches build           | `JINX_APP_ID` + `JINX_PRIVATE_KEY`   | Org secrets                        | GitHub App (ephemeral) |
| Website checks out `directory`         | `JINX_APP_ID` + `JINX_PRIVATE_KEY`   | Org secrets                        | GitHub App (ephemeral) |
| Website comments on source PR          | `JINX_APP_ID` + `JINX_PRIVATE_KEY`   | Org secrets                        | GitHub App (ephemeral) |
| Website deploys preview to Netlify     | `NETLIFY_AUTH_TOKEN`                 | `rladies.github.io`                | External API token     |
| Website identifies Netlify site        | `NETLIFY_SITE_ID`                    | `rladies.github.io`                | Site ID                |
| Directory and team data read from Airtable | `AIRTABLE_API_KEY`               | `directory`, `rladies.github.io`   | External PAT           |
| Production publishes to `gh-pages`     | built-in `GITHUB_TOKEN`              | —                                  | Ephemeral, per-run     |

The only long-lived credentials left are for services outside GitHub — Netlify and Airtable — because neither can authenticate as a GitHub App.
Both are stored as repo-level secrets and are listed on the [Jinx developer page]({{% relref "/global-team/jinx/for-developers" %}}) alongside the rest of our secret inventory.

## Production vs. preview builds

**Production** (`build-production.yaml`) runs on every push to `main` and on a 12-hour schedule (`45 */12 * * *`).
It checks out the latest `main` from `directory`, builds the full Hugo site, and publishes to the `gh-pages` branch, which GitHub Pages serves at `rladies.org`.

**Preview** (`build-preview.yaml`) is triggered on demand by the source repos, and on PRs against the website repo itself.
It downloads the PR's `entries` artifact (updated directory records), builds the site with those changes, and deploys to Netlify at a temporary preview URL.
It then posts a comment on the source PR with the preview link.

Production does not pull content from `awesome-rladies-creations`; that repo only triggers preview builds.

## When things break

The usual failure is a permissions one rather than an expired credential: the Jinx app is missing a permission the new step needs, and the API call returns `HTTP 403`.
The source repo's workflow fails at the "trigger build" step, but no one gets notified unless they check the Actions tab.
The fix is to widen the app's permissions — see [What Jinx is allowed to touch]({{% relref "/global-team/jinx/for-developers" %}}) — not to add a separate token.

If the Jinx app is uninstalled from a repo, or the org secrets are rotated without updating both halves, every cross-repo step in that repo fails at the token-minting step.
This affects preview _and_ production builds.

## Netlify

We use two separate Netlify setups:

- **Website previews** — `rladies.github.io` deploys preview builds to Netlify using `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` (stored as repo-level secrets).
  The preview URL is posted back to the originating PR.
- **RLadies+ Guide** — `rladiesguide` is hosted on Netlify at `guide.rladies.org`.
  The `.github` org repo has a `RLADIESGUIDE` secret containing a Netlify deploy hook URL that triggers a rebuild whenever the org-level repo is updated.

Note that the production website is _not_ on Netlify — it is served by GitHub Pages from the `gh-pages` branch.
