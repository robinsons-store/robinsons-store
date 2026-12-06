# Dev and production: two environments, and how a change crosses between them

Status: ACCEPTED, 2026-10-30. Owner: the developer. Approver: Ravi Kiran.

**Both environments exist. Production is the live site on the store's database; dev is the
`develop` branch, deployed by the same Vercel project to its own address, on a separate
database holding a copy of production's data [V-run, Supabase list_projects, Vercel
create_project_env and create_deployment, GitHub create_branch, 2026-10-30; the copy
V-run 2026-12-05].** One GitHub
secret is still missing, so a database script merged to `develop` is not yet applied to dev
by itself (step 2 below), and one more is needed before promotion can see the dev site
(step 7). Asked
for on 2026-07-31: build to a dev site first, test there, and promote to
production only when Ravi says yes.

## The shape

```mermaid
flowchart LR
  PR["A pull request"] -- "merge" --> DEV["develop branch"]
  DEV -- "deploys" --> DSITE["Dev site + dev database"]
  DEV -- "a person runs Promote" --> MAIN["main branch"]
  MAIN -- "deploys" --> LIVE["app.robinsonsgeneralstore.ca + live database"]
```

Plain flow: a change merges into `develop`, shows up on the dev site against a copy of production's data, and
reaches the live site only when a person runs the promotion workflow.

| | Production | Dev |
|---|---|---|
| Branch | `main` | `develop` |
| Site | `app.robinsonsgeneralstore.ca` | `robinsons-store-git-develop-robinsons-store1.vercel.app`, or `dev.robinsonsgeneralstore.ca` once its DNS record exists |
| Vercel | Project `robinsons-store`, Production environment | **The same project**, Preview environment |
| Database | Supabase project `robinsons-store` (ref `mhcjreqvvhnrtgwtuwvr`) | Supabase project `robinsons-store-dev` (ref `wqxcmchxkdhigacvxgad`), Canada Central, same organization |
| Data | The store's | A copy of production, on purpose: the same 151 vendors (identical names) and 77 invoices across 2 stores on 2026-12-05 [V-run, Supabase execute_sql on both projects]. It was first loaded from `schema.sql`, `seed.sql`, `seed_dev.sql` and `run-order.txt` (46 vendors on 2026-10-30), then replaced by the copy. It is a snapshot: rows entered on the live site after the copy are not on dev |
| Scripts | `supabase/run-order.txt`, on a push to `main` | The same list, on a push to `develop`, via `SUPABASE_DB_URL_DEV` |
| Daily email cron | Runs | Does not: Vercel runs crons on production deployments only |
| Login | Enforced (`auth_setup.sql` applied, `NEXT_PUBLIC_REQUIRE_AUTH` on) | Login applies: dev's policies are the signed-in ones from `auth_setup.sql` (vendor reads need a login) [V-run, pg_policies on dev, 2026-12-05], and Preview has `NEXT_PUBLIC_REQUIRE_AUTH` set [V-run, Vercel env list, 2026-12-05; value encrypted, not read] |
| State | BUILT | PARTIAL: steps 2 and 6 below are open |

## Three decisions, and why

**One Vercel project, not two.** The dev site is the Preview environment of the existing
project, with its own database settings. A second project would mean a second set of
variables to keep in step, and it would run the daily email cron against dev, because crons
follow a project's production branch. This replaces the 2026-07-31 plan of a second project.

**A separate Supabase project, not a test store in the live database.** Test rows in the same
tables as the real ledger, and a bad migration hitting both at once, is exactly what dev
exists to prevent. A free second project costs nothing and keeps the two apart.

**Every preview uses the dev database, not only `develop`.** A pull request preview could
write to the store's real vendors and invoices until 2026-10-30. Now Preview points at dev
for every branch, so the live database is reachable only from the live site.

Approval is a person running **Actions, Promote develop to production**
[R `.github/workflows/promote.yml:1-24`]. It opens a `develop` to `main` pull request, starts
CI on that pull request's head commit, waits for it, and merges with that commit pinned, only
if CI passed, `develop` already holds everything on `main`, and `main` is unchanged since CI
started. Anything else leaves the pull
request open and turns the run red, so production has not changed
[R `.github/workflows/promote.yml:119-168`]. After the merge it starts CI on `main`, and Apply
database scripts when the promotion touched `supabase/`, because a merge made with the
workflow's own token may start neither [R `.github/workflows/promote.yml:170-187`] [J-open:
kill condition in ADR-002 context item 3]. Nothing on a schedule can start it. Jira, which once
carried QA and Approved statuses, is off since 2026-08-12.

**Promotion also asks the dev site.** Before opening the pull request it calls the dev
site's `/api/health` at `DEV_URL`, and refuses if the site is unhealthy or `DEV_URL` is unset
[R `.github/workflows/promote.yml`, `.github/scripts/branch-flow.mjs`]. Until step 7 exists
every promotion refuses here, because the dev site answers with Vercel's login page.

**CI runs on `develop` as on `main`:** every pull request into it and every push to it starts
a run by itself [R `.github/workflows/ci.yml:3-7`]. Before 2026-10-30 neither did, so pull
requests into `develop` merged with no checks unless someone started CI by hand.

## What crosses, and what does not

- **Code crosses** from `develop` to `main` by the promotion pull request.
- **Schema crosses as scripts.** Once `SUPABASE_DB_URL_DEV` is set, the same `run-order.txt`
  runs on dev first and production second [R `.github/workflows/migrate.yml:66-106`].
  Before promoting any SQL, a person confirms that the dev script run succeeded.
- **Data crosses one way only, by hand: production to dev.** Dev holds a copy of
  production's data, taken on purpose. Nothing copies dev back to production, and the
  pipeline copies nothing either way. `run-order.txt` may never name a seed file, and CI
  enforces that, so `seed_dev.sql`'s invented rows cannot reach any database through the
  pipeline.
- **The guard.** Before any script runs on dev, `.github/scripts/distinct-databases.mjs`
  stops the run if the dev connection string points at the production project.

## Turning it on

| # | What | Who | State |
|---|---|---|---|
| 1 | Project `robinsons-store-dev` in Canada Central, loaded with `schema.sql`, `seed.sql`, `seed_dev.sql` and the `run-order.txt` list, from `main` at `4dfc97c` | The developer | BUILT 2026-10-30. In the store's existing organization, not a second one: only one is reachable from here. Free costs nothing; on Pro a second project adds compute (about $10 a month) [J-open, kill condition: the Pro upgrade quote shows otherwise] |
| 2 | Repository secret `SUPABASE_DB_URL_DEV`: the dev project's **session pooler** URI on port 5432 (docs/SUPABASE_SETUP.md). Needs the dev database password: Supabase, `robinsons-store-dev`, Project settings, Database, Reset database password | admin@ | TARGET. Until it exists, a merge to `develop` reports the dev script step as `skipped` |
| 3 | Vercel Preview gets the dev database: `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` for Preview hold the dev values; the production values are Production only | The developer | BUILT 2026-10-30. No `SUPABASE_SERVICE_ROLE_KEY` for Preview, so the Team page cannot create logins on dev; add it from the dev project's API settings if that is needed |
| 4 | Branch `develop` from `main`. The Slack autopilot now targets it, and promotion to `main` is Actions, Promote develop to production | The developer | BUILT 2026-10-30 |
| 5 | Repository variable `DEV_URL` = `https://robinsons-store-git-develop-robinsons-store1.vercel.app` | The developer | BUILT 2026-10-30 [V-run, `gh variable list`] |
| 6 | Let Ravi open the dev site. Preview addresses need a Vercel login on the team; or add `dev.robinsonsgeneralstore.ca` to the project for branch `develop` and ask Vianet for its CNAME by phone, since custom domains skip the login | Ravi Kiran | TARGET |
| 7 | Repository secret `VERCEL_AUTOMATION_BYPASS_SECRET`: Vercel, project `robinsons-store`, Settings, Deployment Protection, Protection Bypass for Automation, Add; paste the value as the secret. Promote, Dev site watch and migrate on `develop` send it to get past the login wall | admin@ | PARTIAL: the Vercel bypass exists and lets a request past the login wall [V-run, curl with and without the header, 2026-12-05]; the GitHub secret is not set |
| 8 | Settings, Actions, General, Workflow permissions: "Allow GitHub Actions to create and approve pull requests". Promote and Bring develop level with main open pull requests with the workflow token | A repository admin | Unknown: not readable with Write access [V-run, `gh api .../actions/permissions/workflow` 403, 2026-10-30] |

**Keep `develop` level with `main`.** Anything merged straight to `main` must also reach
`develop`, and so must every promotion's merge commit: the promotion refuses to merge until
`main` is inside `develop`, because otherwise CI on `develop` would not have checked what
lands on `main`. **Bring develop level with main** does this on every push to `main`, after
every promotion, and every six hours: it opens a `main` to `develop` pull request, merges it
when it merges cleanly, and leaves a conflict open for a person
[R `.github/workflows/sync-develop.yml`].

**Check it worked:** the dev site lists the same vendors as the live site, up to the date
of the copy. After step 2,
Actions, Apply database scripts, on `develop`: the gate prints a non-zero length for the dev
secret and the guard passes. After step 7, Actions, Dev site watch, Run workflow: green,
with "All 8 checks passed".

## What could still go wrong

- **Fixed 2026-10-30: dev scripts falling through to production.** migrate chose its
  connection as `develop && DEV || PROD`. In a workflow expression an empty value counts as
  false, so with `SUPABASE_DB_URL_DEV` unset a push to `develop` touching `supabase/` got the
  production string, and the guard passed it (no dev string to compare). The choice is now
  made in the shell, and an empty dev string skips the run. The health step had the same
  shape and would have reported the live site as dev's.
- **The dev site pointed at the live database.** A copy-paste mistake in Vercel's Preview
  variables. The Preview `NEXT_PUBLIC_SUPABASE_URL` must end in `wqxcmchxkdhigacvxgad`, the
  Production one in `mhcjreqvvhnrtgwtuwvr`.
- **Schemas drifting.** The pipeline runs the same list on both, but a script run by hand in
  one and not the other drifts them. `/api/health` on each site catches it.
- **Real data on dev.** Dev holds the store's real vendors, invoices and payments, so it
  needs the same care as production: every preview reads it, so login on dev matters as
  much as on the live site. Dev's vendor policy allows signed-in users only
  [V-run, pg_policies on dev, 2026-12-05].
- **A stale copy.** Dev is a snapshot. A bug that depends on data entered after the copy
  still reaches production first; refresh the copy when that matters.

## How this maps to the rest of the docs

Accounts and every secret: docs/HANDOVER.md. Script order and the connection string:
docs/SUPABASE_SETUP.md. The automation that targets `develop`: docs/LOOP_ENGINEERING.md and
docs/SLACK_AUTOPILOT.md. Services and plans: docs/PLATFORM.md.

**Basis: 11 claims checked this session (2026-10-30), 11 confirmed, 0 killed, 4 sources.**
Confirmed: the dev project exists in Canada Central and is healthy; the load counts; every
public table has RLS on dev; the `documents` bucket exists on dev; the column-by-column match
with production apart from `app_user.auth_id`; the Preview variables point at dev and the
Production ones are Production only; `develop` exists at `4dfc97c`; the first `develop`
deployment was assigned `robinsons-store-git-develop-robinsons-store1.vercel.app` in `yul1`;
the promotion workflow is started by hand only; migrate picks `SUPABASE_DB_URL_DEV` on
`develop` and runs the guard first [R `.github/workflows/migrate.yml:66-106`]. Not checked:
Vercel's crons-on-production-only rule and the Pro compute charge for a second project, both
`[J-open]`. Sources: Supabase API, Vercel API, GitHub API, this repository.
Added the same day, with CI on `develop` and the promotion's merge step: 4 claims checked, 4
confirmed (the trigger lists, the merge step's guards and order, the post-merge dispatches,
and that no `claude/great-johnson-CFSbi` branch exists [V-run, `git ls-remote --heads origin`,
2026-10-30]); the merge step was run against a stubbed `gh` in eight cases (docs/VERIFICATION.md).
Still `[J-open]`: that a merge made with the workflow's token starts no push workflow.

**Basis, second pass (2026-11-01): 6 claims checked, 6 confirmed, 0 killed, 4 sources.**
Confirmed: the dev site's built bundle carries the dev project's URL and its health check
passes all 8 checks [V-run, Vercel web_fetch_vercel_url, 2026-10-30]; the dev REST API returns
the `DEV` vendors with the Preview anon key [V-run, curl, 2026-10-30]; the dev URL answers an
unauthenticated request with a redirect to Vercel's login [V-run, curl 302]; the repository
has no `SUPABASE_DB_URL_DEV` or `VERCEL_AUTOMATION_BYPASS_SECRET` [V-run, `gh secret list`,
2026-11-01]; `develop` lacks 2 commits that `main` has [V-run, `git rev-list`, 2026-11-01];
the sync, database and dev-gate rules pass their cases [V-run, `node
.github/scripts/branch-flow.test.mjs`]. Not checked: the new workflows have not run on GitHub.
