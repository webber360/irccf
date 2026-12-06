# Monthly maintenance

The webber360.com dashboard (Maintenance) checks this site every month and opens one pull request,
**"Monthly maintenance YYYY-MM"**, with patch and minor dependency updates (and the Workers `compatibility_date`
moved forward a little). The owner merges it in the dashboard with **Merge and deploy**; the normal deploy for this
repository then runs, and the dashboard page-tests the live site.

Rules for that update (owner, 2026-12-05):

- Major versions are never applied by the update; they are listed in the PR for the owner to decide.
- If the update breaks the build, Claude may try **one** fix per month: at most 30 steps / 15 minutes, only the files
  the update touched or the build error points at, no new features, no edits to tests, workflows, `CLAUDE.md` or this
  file. When it cannot find the cause it stops and writes `.w360/NEEDS_YOU.md`; the PR is then a draft marked
  "Needs you".
- Nothing is merged or deployed without the owner's approval.

Repository-specific notes for the update (add as needed):

- (none yet)
